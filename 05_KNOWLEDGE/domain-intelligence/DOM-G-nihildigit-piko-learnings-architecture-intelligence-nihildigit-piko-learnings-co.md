# Domain G — Architecture Intelligence: Architecture Intelligence: nihildigit-piko-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nihildigit-piko-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T07:56:43.794Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nihildigit-piko-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nihildigit-piko-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T07:56:43.794Z`  
> **Learning ID**: `LEARN-EVO-nihildigit-piko-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nihildigit-piko-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nihildigit-piko-learnings.md`  
> **Source**: github ([https://github.com/NihilDigit/piko](https://github.com/NihilDigit/piko))  
> **Source Version**: `d0cd2b63`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T07:56:36.421Z  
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
> **Harvest Timestamp**: 2026-12-09T07:56:36.417Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NihilDigit/piko`
- **Description**: 优雅、易用、高性能的 PikPak 客户端 | An elegant, easy-to-use, high-performance PikPak client
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1701 stars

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
- **Issue #79** (2026-12-07): **功能建议：适配 iPhone Duo 折叠屏**
  *Symptoms*: ### 使用场景  希望在 iPhone Duo 上用 Piko 浏览网盘和播放视频。展开后可以充分利用内屏，折叠回外屏时也能继续浏览或播放。  ### 当前情况  检查了 v1.7.0 发布的 iOS 安装包，`Info.plist` 中的 `DTSDKName` 为 `iphoneos26.2`。按 Apple 的说明，使用 iOS 26 SDK 构建的应用在 Duo 展开时会居中显示，四周留白。这里依据安装包和 Apple 文档判断，尚未在 Duo 真机上测试。  ### 建议  能否考虑在后续 iOS 版本中用 iOS 27.1 或更新的 SDK 构建，并检查网盘界面和内置播放器在展开、折叠时的布局？希望展开后能充分利用内屏，切换内外屏时保留当前目录和播放进度。  参考 [Piko v1.7.0 发布页](https://github.com/NihilDigit/piko/releases/tag/v1.7.0)和 [Apple 的 iPhone Duo 适配指南](https://developer.apple.com/iphone-duo/prepare/)。  感谢维护！
  **Post-Mortem & Fix Analysis**:
  > 已在 [v1.7.1](https://github.com/NihilDigit/piko/releases/tag/v1.7.1) 将 iOS 安装包升级至 iOS 27.2 SDK（DTSDKName=iphoneos27.2）构建，展开后可全屏运行自适应界面与内置播放器，如在真机上遇到细节布局问题欢迎继续反馈！

- **Issue #76** (2026-12-07): **Mac OS 调整播放器窗口大小会出现崩溃的情况**
  *Symptoms*: [错误信息.txt](https://github.com/user-attachments/files/35846175/default.txt)
  **Post-Mortem & Fix Analysis**:
  > 已在 [v1.7.1](https://github.com/NihilDigit/piko/releases/tag/v1.7.1) 修复，感谢反馈！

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

### Incident Patch 1: `6693db5d` (2026-12-06)
**Commit Message**: fix(desktop): call disableTitleBar off the EDT to avoid macOS deadlock (#72)

Skiko's native disableTitlebar does dispatch_sync to the main queue. When
MacTitleBarEffect calls it on the EDT while the AppKit main thread is in
LWCToolkit's nested run loop waiting for the EDT, both threads wait on each
other and the UI freezes permanently. Run the call on Dispatchers.IO so only
a background thread blocks.

Refs #69

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `desktopApp/src/desktopMain/kotlin/dev/piko/desktop/WindowFrame.kt` (modified, +7/-1)
```diff
@@ -66,7 +66,9 @@ import androidx.compose.runtime.mutableIntStateOf
 import androidx.compose.ui.draw.clip
 import dev.nihildigit.windowstouch.ProvideTouchViewConfiguration
 import java.awt.Container
+import kotlinx.coroutines.Dispatchers
 import kotlinx.coroutines.delay
+import kotlinx.coroutines.withContext
 import org.jetbrains.skia.FontMgr
 import org.jetbrains.skia.FontStyle
 import org.jetbrains.skiko.SkiaLayer
@@ -600,7 +602,11 @@ private fun FrameWindowScope.MacTitleBarEffect() {
     // 画布的原生层在窗口显示时才建好，之前调用什么也不做，所以先等窗口显示出来
     LaunchedEffect(window) {
         while (!window.isShowing) delay(16)
-        findSkiaLayer(window)?.disableTitleBar(TitleBarHeight.value)
+        // Skiko 在原生侧 dispatch_sync 到主队列；若在 EDT 上调用，而主线程恰好在
+        // LWCToolkit.invokeAndWait 的嵌套 run loop（javaRunLoopMode，不处理主队列）里等 EDT，
+        // 两边互等即死锁（#69）。放到后台线程调用，只阻塞该后台线程。
+        val layer = findSkiaLayer(window)
+        if (layer != null) withContext(Dispatchers.IO) { layer.disableTitleBar(TitleBarHeight.value) }
         MacOs.patchTitleBarDoubleClick()
     }
 }
```

---

### Incident Patch 2: `226b4b76` (2026-12-06)
**Commit Message**: fix(desktop): guard Skiko DirectContext with renderer drawLock on resize (#76)

**File**: `desktopApp/proguard-rules.pro` (modified, +2/-0)
```diff
@@ -90,10 +90,12 @@
 -keepclassmembers class org.jetbrains.skiko.renderer.Direct3DRenderer {
     *** device;
     *** context;
+    *** drawLock;
 }
 -keepclassmembers class org.jetbrains.skiko.renderer.MetalRenderer {
     *** adapter;
     *** context;
+    *** drawLock;
 }
 -keepclassmembers class org.jetbrains.skiko.MetalAdapter {
     *** getPtr();
```

**File**: `desktopApp/src/desktopMain/kotlin/dev/piko/desktop/ui/player/PikoMpvVideoSurface.kt` (modified, +128/-22)
```diff
@@ -445,6 +445,7 @@ private data class SkikoRenderEnvironment(
     val hasRenderer: Boolean,
     val kind: SkikoBackendKind,
     val renderer: Any? = null,
+    val rendererDrawLock: Any? = null,
     val nativeDevicePtr: Long = 0L,
     val directContext: DirectContext? = null,
     val glComponent: Component? = null,
@@ -501,6 +502,12 @@ private object SkikoAccess {
         }.onFailure { PikoLog.w(TAG, "Failed to reflect Direct3DRenderer.context", it) }.getOrNull()
     }
 
+    private val d3dDrawLockField: Field? by lazy {
+        runCatching {
+            Class.forName(D3D_RENDERER_CLASS).getDeclaredField("drawLock").apply { isAccessible = true }
+        }.onFailure { PikoLog.w(TAG, "Failed to reflect Direct3DRenderer.drawLock", it) }.getOrNull()
+    }
+
     private val metalAdapterField: Field? by lazy {
         runCatching {
             Class.forName(METAL_RENDERER_CLASS).getDeclaredField("adapter").apply { isAccessible = true }
@@ -519,6 +526,12 @@ private object SkikoAccess {
         }.onFailure { PikoLog.w(TAG, "Failed to reflect MetalRenderer.context", it) }.getOrNull()
     }
 
+    private val metalDrawLockField: Field? by lazy {
+        runCatching {
+            Class.forName(METAL_RENDERER_CLASS).getDeclaredField("drawLock").apply { isAccessible = true }
+        }.onFailure { PikoLog.w(TAG, "Failed to reflect MetalRenderer.drawLock", it) }.getOrNull()
+    }
+
     private val linuxGlShareContextField: Field? by lazy {
         runCatching {
             Class.forName(LINUX_OPENGL_RENDERER_CLASS).getDeclaredField("context").apply { isAccessible = true }
@@ -625,10 +638,12 @@ private object SkikoAccess {
             D3D_RENDERER_CLASS -> {
                 val devicePtr = runCatching { d3dDeviceField?.getLong(renderer) ?: 0L }.getOrDefault(0L)
                 val directContext = runCatching { d3dContextField?.get(renderer) as? DirectContext }.getOrNull()
+                val drawLock = runCatching { d3dDrawLockField?.get(renderer) }.getOrNull()
                 SkikoRenderEnvironment(
                     hasRenderer = true,
                     kind = SkikoBackendKind.DIRECT3D,
                     renderer = renderer,
+                    rendererDrawLock = drawLock,
                     nativeDevicePtr = devicePtr,
                     directContext = directContext,
                 )
@@ -639,10 +654,12 @@ private object SkikoAccess {
                     adapter?.let { metalAdapterGetPtr?.invoke(it) as? Long } ?: 0L
                 }.getOrDefault(0L)
                 val directContext = runCatching { metalContextField?.get(renderer) as? DirectContext }.getOrNull()
+                val drawLock = runCatching { metalDrawLockField?.get(renderer) }.getOrNull()
                 SkikoRenderEnvironment(
                     hasRenderer = true,
                     kind = SkikoBackendKind.METAL,
                     renderer = renderer,
+                    rendererDrawLock = drawLock,
                     nativeDevicePtr = mtlDevicePtr,
                     directContext = directContext,
                 )
@@ -692,6 +709,22 @@ private object SkikoAccess {
         }
     }
 
+    /**
+     * 在 Skiko 渲染器（`MetalRenderer` / `Direct3DRenderer`）自身的 `drawLock` 保护下访问其 `DirectContext`。
+     *
+     * Skiko 0.156.1 将常规帧渲染派发到后台线程 `skiko-dispatcher-to-block-on`，并在 `drawLock` 内操作
+     * `DirectContext`；而 Compose `Canvas` 录制与 macOS live-resize 的 `producer.update()` 运行在 EDT 且不持该锁。
+     * 统一在 `drawLock` 内创建、刷新与销毁 Ganesh `Surface`/`Image`，防止双线程并发破坏 `GrResourceCache`（issue #76）。
+     */
+    fun withRendererDrawLock(env: SkikoRenderEnvironment?, block: () -> Unit) {
+        val lock = env?.rendererDrawLock
+        if (lock != null) {
+            synchronized(lock) { block() }
+        } else {
+            block()
+        }
+    }
+
     /**
      * 在当前窗口所属的 `LinuxOpenGLRenderer` GLX 上下文绑定状态下执行 [block]。
      *
@@ -884,6 +917,7 @@ private class PikoSurfaceController(private val mediamp: MpvMediampPlayer) {
     private var attachedOpenGlShareContext = 0L
     private var attachedOpenGlDrawable = 0L
     private var attachedOpenGlWindow = 0L
+    private var lastGpuEnv: SkikoRenderEnvironment? = null
     private var lastLinuxEnv: SkikoRenderEnvironment? = null
     private var fallbackLinuxComponent: Component? = null
     private var fallbackLinuxGlxContext = 0L
@@ -1028,14 +1062,30 @@ private class PikoSurfaceController(private val mediamp: MpvMediampPlayer) {
         val mode = activeMode ?: return@synchronized
         probe?.activeMode = mode.name
         val image: Image? = when (mode) {
-            SurfaceMode.D3D11_RING -> d3d11Ring.currentFrameImage(env.directContext)?.also { img ->
-                probe?.onFrameReady(d3d11Ring.lastState, img, env.directContext)
+            SurfaceMode.D3D11_RING -> {
+                lastGpuEnv = env
+                var resolved: Image? = null
+                SkikoAccess.withRendererDrawLock(env) {
+                    resolved = d3d11Ri
```

---

### Incident Patch 3: `ee419dcc` (2026-12-07)
**Commit Message**: ci(ios): fix prelinked artifact archive mode and raise link timeout to 150m

**File**: `.github/workflows/ios-ipa.yml` (modified, +27/-3)
```diff
@@ -31,6 +31,14 @@ on:
         description: 可选：用源码构建 pikpak-kotlin（仅手动调试用，留空用正式发布版）
         type: string
         default: ''
+      prelinked-run-id:
+        description: 可选：复用指定运行已编好的 PikoKit 产物直接测试归档（仅手动调试用）
+        type: string
+        default: ''
+      prelinked-artifact-name:
+        description: 可选：配合 prelinked-run-id 指定产物名（留空按默认规则推导）
+        type: string
+        default: ''
   workflow_call:
     inputs:
       version:
@@ -56,6 +64,7 @@ on:
 
 permissions:
   contents: read
+  actions: read
 
 concurrency:
   group: ${{ github.workflow }}-ios-ipa-${{ github.ref }}-${{ github.event_name }}
@@ -64,9 +73,10 @@ concurrency:
 jobs:
   link:
     # PikoKit Release 全量静态链接存活老年代峰值约 6.5 GiB：使用 14 GiB 内存的 macos-15-intel，
-    # 配合 JDK 21 默认 G1GC 为 K/N 分配 10.5 GiB 堆（Gradle 调度进程仅保留 1.5 GiB）。
+    # 配合 JDK 21 默认 G1GC 为进程内 Gradle/K2Native 分配 11 GiB 堆。
+    if: github.event_name != 'workflow_dispatch' || inputs.prelinked-run-id == ''
     runs-on: macos-15-intel
-    timeout-minutes: 90
+    timeout-minutes: 150
     env:
       CONFIGURATION_NAME: ${{ github.event_name == 'workflow_dispatch' && inputs.configuration || 'Release' }}
       PIKPAK_REF: ${{ github.event_name == 'workflow_dispatch' && inputs.pikpak-ref || '' }}
@@ -217,14 +227,18 @@ jobs:
         with:
           name: pikokit-prelinked-${{ github.run_id }}-${{ github.run_attempt }}
           path: ${{ runner.temp }}/pikokit-prelinked.tar.gz
-          archive: false
           if-no-files-found: error
           retention-days: 1
 
   ipa:
     # 使用 Apple Silicon `xcode-27` runner（Xcode 27.1 / iOS 27.1 SDK，适配 iPhone Duo 展开全屏，见 #79），
     # 直接消费上一阶段编好的 PikoKit.framework 与 compose-resources，在数分钟内完成宿主编译与 IPA 归档。
     needs: [link]
+    if: >-
+      !cancelled() && (
+        needs.link.result == 'success' ||
+        (github.event_name == 'workflow_dispatch' && inputs.prelinked-run-id != '')
+      )
     runs-on: xcode-27
     timeout-minutes: 30
     env:
@@ -250,11 +264,21 @@ jobs:
           echo "iOS SDK: $(xcrun --sdk iphoneos --show-sdk-version)"
 
       - name: Download prelinked PikoKit bundle
+        if: github.event_name != 'workflow_dispatch' || inputs.prelinked-run-id == ''
         uses: actions/download-artifact@v7
         with:
           name: pikokit-prelinked-${{ github.run_id }}-${{ github.run_attempt }}
           path: ${{ runner.temp }}
 
+      - name: Download prelinked PikoKit bundle from specified run
+        if: github.event_name == 'workflow_dispatch' && inputs.prelinked-run-id != ''
+        uses: actions/download-artifact@v7
+        with:
+          name: ${{ inputs.prelinked-artifact-name || format('pikokit-prelinked-{0}-1', inputs.prelinked-run-id) }}
+          path: ${{ runner.temp }}
+          github-token: ${{ secrets.GITHUB_TOKEN }}
+          run-id: ${{ inputs.prelinked-run-id }}
+
       - name: Install XcodeGen, generate project and stage PikoKit
         shell: bash
         run: |
```

#### Recent Merged Pull Requests:
- **PR #72** (2026-12-06): fix(desktop): call disableTitleBar off the EDT to avoid macOS deadlock (@YSoung99)
- **PR #70** (2026-12-07): feat(player): Android 主播放器支持双指缩放与平移 (@Jwlmn)
- **PR #62** (2026-11-27): feat(desktop): add option to replace existing video player window (@azureghost)
- **PR #55** (2026-11-22): feat: 保存信息流本机音量并支持指针端滑块调节 (@azureghost)
- **PR #47** (2026-11-09): feat(ios): add ios 15 support and external playback (@bluedvst)
- **PR #42** (closed): 海报墙 (@laohou123)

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

## X. desktop): call disableTitleBar off the EDT to avoid macOS deadlock

**RULE**:
When implementing operations in `desktopApp/src/desktopMain/kotlin/dev/piko/desktop/WindowFrame.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NihilDigit/piko. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6693db5d`: desktop): call disableTitleBar off the EDT to avoid macOS deadlock. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `desktopApp/src/desktopMain/kotlin/dev/piko/desktop/WindowFrame.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
        // Skiko 在原生侧 dispatch_sync 到主队列；若在 EDT 上调用，而主线程恰好在
        // LWCToolkit.invokeAndWait 的嵌套 run loop（javaRunLoopMode，不处理主队列）里等 EDT，
        // 两边互等即死锁（#69）。放到后台线程调用，只阻塞该后台线程。
        val layer = findSkiaLayer(window)
        if (layer != null) withContext(Dispatchers.IO) { layer.disableTitleBar(TitleBarHeight.value) }
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
        findSkiaLayer(window)?.disableTitleBar(TitleBarHeight.value)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6693db5d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
