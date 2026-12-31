# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: xiaochangxu-avbox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xiaochangxu-avbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T12:01:30.307Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xiaochangxu-avbox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xiaochangxu-avbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T12:01:30.307Z`  
> **Learning ID**: `LEARN-EVO-xiaochangxu-avbox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xiaochangxu-avbox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xiaochangxu-avbox-learnings.md`  
> **Source**: github ([https://github.com/XiaochangXu/AVBox](https://github.com/XiaochangXu/AVBox))  
> **Source Version**: `5e94cd5c`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T12:00:30.119Z  
> **Learning ID**: `learn-github-xiaochangxu-avbox`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): XiaochangXu/AVBox

> **Canonical Artifact**: `07_PROJECT_LEARNING/xiaochangxu-avbox-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/XiaochangXu/AVBox](https://github.com/XiaochangXu/AVBox))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T12:00:30.115Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `XiaochangXu/AVBox`
- **Description**: 使用 Material Design 3 和 COUI 全新设计的多平台 TVBox
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1040 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.tools/playstate_gate.py`
```
#!/usr/bin/env python3
"""PlayState 单一真源门（playstate_gate）。

口径（PlayState 单一状态真源，旧 int 状态面清零）：
- 判定域 = 与其余门禁一致的全判定域（`app/src/main`、`app/src/python`、`shared/*/src/*Main`），
  避免旧 int 面从 shared 回流；历史脚本只扫 `app/src/main`，此处扩大为全域。
- 五类旧 int 面模式零命中：`AppPlayerView.STATE_`、`currentPlayState`、`curPlayState`、
  `fromLegacy` / `toLegacy`、`OnStateChangeListener`（注释与字符串内不计）；
- 存量已归零：任一命中即 FAIL，不设基线。

用法：
  python .tools/playstate_gate.py            # 校验（exit 0 = PASS）
  python .tools/playstate_gate.py --detail   # 逐条打印命中行
"""

import argparse
import re
import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent))
import _source  # noqa: E402

PATTERNS = [
    ("AppPlayerView.STATE_", re.compile(r"AppPlayerView\s*\.\s*STATE_")),
    ("currentPlayState", re.compile(r"\bcurrentPlayState\b")),
    ("curPlayState", re.compile(r"\bcurPlayState\b")),
    ("fromLegacy|toLegacy", re.compile(r"\b(?:fromLegacy|toLegacy)\b")),
    ("OnStateChangeListener", re.compile(r"\bOnStateChangeListener\b")),
]


def main():
    parser = argparse.ArgumentParser(description="PlayState 单一真源门")
    parser.add_argument("--detail", action="store_true", help="逐条打印命中行")
    args = parser.parse_args()

    hits = 0
    for path in _source.iter_source_files():
        projection = _source.code_projection(path.read_text(encoding="utf-8", errors="replace"))
        for lineno, line in enumerate(projection.splitlines(), 1):
            for name, pattern in PATTERNS:
                if pattern.search(line):
                    hits += 1
                    if args.detail:
                        print(f"  {_source.rel(path)}:{lineno}  [{name}]  {line.strip()}")

    print(f"playstate_gate: hits={hits}")
    if hits:
        print("FAIL")
        return 1
    print("PASS")
    return 0


if __name__ == "__main__":
    sys.exit(main())

```

### Core Architecture Module: `app/src/main/assets/js/lib/utils.js`
```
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
```

### Core Architecture Module: `app/src/main/kotlin/com/github/avbox/osc/api/SearchSourcesState.kt`
```
package com.github.avbox.osc.api

import com.github.avbox.osc.api.ApiConfig
import com.github.avbox.osc.bean.SourceBean
import com.github.avbox.osc.data.settings.SearchSettingsStore
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow

object SearchSourcesState {

    data class Ui(
        val sources: List<SourceBean>,
        val pickedKeys: Set<String>,
    )

    private val _state = MutableStateFlow(build())

    val state: StateFlow<Ui> = _state.asStateFlow()

    fun refresh() {
        _state.value = build()
    }

    fun applySelection(next: Set<String>) {
        val searchable = ApiConfig.get().getSourceBeanList()
            .filter(SourceBean::isSearchable)
            .map { it.key.orEmpty() }
            .toSet()
        SearchSettingsStore.putSourcesForSearch(ConfigRepository.vodUrl(), next, searchable)
        refresh()
    }

    private fun build(): Ui {
        val sources = ApiConfig.get().getSourceBeanList().filter(SourceBean::isSearchable)
        val keys = sources.map { it.key.orEmpty() }.toSet()
        val stored = SearchSettingsStore.currentSelection(ConfigRepository.vodUrl())
        val picked = when {
            stored == null -> keys
            stored.isEmpty() -> emptySet()
            else -> stored.filter { it in keys }.toSet().ifEmpty { keys }
        }
        return Ui(sources, picked)
    }
}

```

### Core Architecture Module: `app/src/main/kotlin/com/github/avbox/osc/api/WarmQueue.kt`
```
package com.github.avbox.osc.api

import android.text.TextUtils

import com.github.avbox.osc.bean.SourceBean
import com.github.avbox.osc.util.AppLog

import java.util.HashSet
import java.util.concurrent.ExecutionException
import java.util.concurrent.ExecutorService
import java.util.concurrent.Executors
import java.util.concurrent.Future
import java.util.concurrent.TimeUnit
import java.util.concurrent.TimeoutException
import java.util.concurrent.atomic.AtomicInteger

class WarmQueue(private val owner: ApiConfig, private val spiderLoader: SpiderLoader) {

    private companion object {
        private const val WARM_ITEM_TIMEOUT_MS = 10_000L
    }

    private val warmExecutor: ExecutorService = Executors.newSingleThreadExecutor { r -> Thread(r, "spider-warm") }
    private val warmItemExecutor: ExecutorService = Executors.newCachedThreadPool { r -> Thread(r, "spider-warm-item") }
    private val configGeneration = AtomicInteger()

    fun bumpGeneration() {
        configGeneration.incrementAndGet()
    }

    fun warmSearchSpiders(sources: List<SourceBean?>, home: SourceBean?) {
        val sharedSpiderApis: MutableSet<String> = HashSet()
        val spiderApis: MutableSet<String> = HashSet()
        for (source in sources) {
            if (source == null || source.type != 3) continue
            val spiderApiKey = source.jar + "|" + source.api
            if (!spiderApis.add(spiderApiKey)) sharedSpiderApis.add(spiderApiKey)
        }
        val generation = configGeneration.get()
        warmExecutor.execute(Runnable {
            AppLog.i("echo-warm-spider start")
            var eligibleCount = 0
            for (source in sources) {
                if (generation != configGeneration.get()) {
                    AppLog.i("echo-warm-spider stop: config changed")
                    break
                }
                if (source == null || source.type != 3 || !source.isSearchable()) continue
                if (home != null && TextUtils.equals(home.key, source.key)) continue
                if (sharedSpiderApis.contains(source.jar + "|" + source.api)) continue
                if (eligibleCount >= 10) break
                eligibleCount++
                val warmKey = source.key + "|" + source.api + "|" + source.jar + "|" + source.ext
                if (!spiderLoader.markWarmed(warmKey)) continue
                AppLog.i("echo-warm-spider load:" + warmKey)
                if (!warmOneSource(source, warmKey, generation)) break
            }
        })
    }

    private fun warmOneSource(source: SourceBean, warmKey: String, generation: Int): Boolean {
        val task: Future<*> = warmItemExecutor.submit(Runnable {
            if (generation != configGeneration.get()) {
                AppLog.i("echo-warm-spider drop:" + warmKey)
                return@Runnable
            }
            owner.getCSP(source)
        })
        try {
            task.get(WARM_ITEM_TIMEOUT_MS, TimeUnit.MILLISECONDS)
            return true
        } catch (e: TimeoutException) {
            AppLog.e("echo-warm-spider timeout:" + warmKey)
            return true
        } catch (e: InterruptedException) {
            Thread.currentThread().interrupt()
            return false
        } catch (e: ExecutionException) {
            AppLog.e("echo-warm-search-spider-error " + source.key + ":" + e.message)
            return true
        }
    }
}

```

### Core Architecture Module: `app/src/main/kotlin/com/github/avbox/osc/io/FileUtils.kt`
```
package com.github.avbox.osc.io

import android.text.TextUtils
import android.util.Base64

import com.github.catvod.net.OkHttp
import com.github.avbox.osc.util.AppContextHolder
import com.github.avbox.osc.util.AppLog
import com.github.avbox.osc.util.LocalAddress
import com.github.avbox.osc.util.MD5
import com.github.avbox.osc.util.StringUtils
import com.github.avbox.osc.util.UserAgentPool
import com.github.avbox.shared.core.PlatformEnv
import com.google.gson.Gson
import com.google.gson.JsonObject

import org.json.JSONObject

import java.io.BufferedInputStream
import java.io.BufferedOutputStream
import java.io.BufferedReader
import java.io.File
import java.io.FileInputStream
import java.io.FileOutputStream
import java.io.IOException
import java.io.InputStream
import java.io.InputStreamReader
import java.io.OutputStream
import java.nio.charset.Charset
import java.util.Arrays
import java.util.Collections
import java.util.Locale
import java.util.concurrent.ConcurrentHashMap
import java.util.regex.Matcher
import java.util.regex.Pattern

object FileUtils {

    @JvmStatic
    fun writeSimple(data: ByteArray, dst: File): Boolean {
        try {
            if (dst.exists())
                dst.delete()
            val bos = BufferedOutputStream(FileOutputStream(dst))
            bos.write(data)
            bos.close()
            return true
        } catch (e: IOException) {
            AppLog.e("FileUtils", e)
        }
        return false
    }

    @JvmStatic
    fun readSimple(src: File): ByteArray? {
        try {
            val bis = BufferedInputStream(FileInputStream(src))
            val len = bis.available()
            val data = ByteArray(len)
            bis.read(data)
            bis.close()
            return data
        } catch (e: IOException) {
            AppLog.e("FileUtils", e)
        }
        return null
    }

    @JvmStatic
    @Throws(IOException::class)
    fun copyFile(source: File, dest: File) {
        var ins: InputStream? = null
        var os: OutputStream? = null
        try {
            ins = FileInputStream(source)
            os = FileOutputStream(dest)
            val buffer = ByteArray(1024)
            var length: Int
            while (ins.read(buffer).also { length = it } > 0) {
                os.write(buffer, 0, length)
            }
        } finally {
            ins?.close()
            os?.close()
        }
    }

    @JvmStatic
    fun recursiveDelete(file: File) {
        if (!file.exists())
            return
        if (file.isDirectory) {
            for (f in file.listFiles().orEmpty()) {
                recursiveDelete(f)
            }
        }
        file.delete()
    }

    @JvmStatic
    fun rootPath(): String {
        return PlatformEnv.current().files.externalStorageRoot
    }

    @JvmStatic
    fun getLocal(path: String): File {
        return File(path.replace("file:/", rootPath()))
    }

    @JvmStatic
    fun getCacheDir(): File {
        return File(PlatformEnv.current().files.cacheDir)
    }

    @JvmStatic
    fun cachePath(): String {
        return getCacheDir().absolutePath
    }

    @JvmStatic
    fun spiderJarDir(): File {
        val dir = File(cachePath(), "csp")
        if (!dir.exists()) dir.mkdirs()
        return dir
    }

    @JvmStatic
    fun getFilePath(): String {
        return PlatformEnv.current().files.filesDir
    }

    @JvmStatic
    fun cleanDirectory(dir: File) {
        if (!dir.exists()) return
        val files = dir.listFiles()
        if (files == null || files.isEmpty()) return
        for (one in files) {
            try {
                deleteFile(one)
            } catch (e: Exception) {
                AppLog.e("FileUtils", e)
            }
        }
    }

    @JvmStatic
    fun isWeekAgo(file: File): Boolean {
        val oneWeekMillis = 3L * 24 * 60 * 60 * 1000
        val timeDiff = System.currentTimeMillis() - file.lastModified()
        return timeDiff > oneWeekMillis
    }

    @JvmStatic
    fun deleteFile(file: File) {
        if (!file.exists()) return
        if (file.isFile) {
            deleteSingle(file)
            return
        }
        if (file.isDirectory) {
            val files = file.listFiles()
            if (files == null || files.isEmpty()) {
                deleteSingle(file)
                return
            }
            for (one in files) {
                deleteFile(one)
            }
        }
        return
    }

    private fun deleteFileTree(file: File) {
        if (!file.exists()) return
        if (file.isDirectory) {
            val files = file.listFiles()
            if (files != null) {
                for (one in files) {
                    deleteFileTree(one)
                }
            }
        }
        deleteSingle(file)
    }

    private fun deleteSingle(file: File) {
        if (!file.canWrite()) file.setWritable(true)
        if (!file.delete()) {
            AppLog.i("clearCache: cannot delete " + file.absolutePath)
        }
    }

    @JvmStatic
    fun repairBogusNativeLibs(): Int {
        try {
            return repairBogusNativeLibs(File(getFilePath()))
        } catch (e: Throwable) {
            AppLog.i("native-lib-repair failed: " + e.message)
            return 0
        }
    }

    @JvmStatic
    fun repairBogusNativeLibs(root: File): Int {
        try {
            return repairBogusNativeLibs(root, 0)
        } catch (e: Throwable) {
            AppLog.i("native-lib-repair failed: " + e.message)
            return 0
        }
    }

    private val ELF_MAGIC = byteArrayOf(0x7F, 'E'.code.toByte(), 'L'.code.toByte(), 'F'.code.toByte())

    private const val REPAIR_MAX_DEPTH = 3

    private fun repairBogusNativeLibs(dir: File?, depth: Int): Int {
        if (dir == null || depth > REPAIR_MAX_DEPTH) return 0
        val files = dir.listFiles() ?: return 0
        var repaired = 0
        for (file in files) {
            if (file.isDirectory) {
                repaired += repairBogusNativeLibs(file, depth + 1)
                continue
            }
            if (!looksLikeNativeLib(file.name)) continue
            if (hasElfMagic(file)) continue
            val size = file.length()
            deleteSingle(file)
            if (!file.exists()) {
                repaired++
                AppLog.i("native-lib-repair removed bogus " + file.absolutePath + " size=" + size)
            }
        }
        return repaired
    }

    private fun looksLikeNativeLib(name: String?): Boolean {
        if (name == null || name.isEmpty()) return false
        val lower = name.lowercase()
        return lower.endsWith(".so") || lower.startsWith(".lib")
    }

    private fun hasElfMagic(file: File): Boolean {
        try {
            FileInputStream(file).use { ins ->
                val magic = ByteArray(ELF_MAGIC.size)
                if (ins.read(magic) != ELF_MAGIC.size) return false
                for (i in ELF_MAGIC.indices) {
                    if (magic[i] != ELF_MAGIC[i]) return false
                }
                return true
            }
        } catch (e: Throwable) {
            return false
        }
    }

    @JvmStatic
    fun cleanPlayerCache() {
        val thunderCachePath = cachePath() + "/thunder/"
        val thunderCacheDir = File(thunderCachePath)
        try {
            if (thunderCacheDir.exists()) cleanDirectory(thunderCacheDir)
        } catch (e: Exception) {
            AppLog.e("FileUtils", e)
        }
    }

    private const val EXTERNAL_CACHE_KEEP_DIR = "config"

    // Coil 磁盘缓存目录：必须先经 VodImages.clearDiskCache() 走 Coil API 清空，再删目录会让
    // 运行中的 DiskLruCache journal 与实际文件失配。
    private const val IMAGE_CACHE_DIR = "image"

    // 统计上视为"元数据"的文件：Coil / OkHttp 的 DiskLruCache journal、ART 启动时写的 proc_auxv。
    // 它们清完也会留在原地，算进体积会让「清除缓存」看起来没清干净。
    private val CACHE_METADATA_FILES = setOf("journal", "proc_auxv")

    @JvmStatic
    fun cacheSize(): Long {
        var size = directorySize(getCacheDir(), null)
        val externalCacheDir = PlatformEnv.current().files.externalCacheDir
        if (externalCacheDir != null && externalCacheDir != cachePath()) {
            size += directorySize(File(externalCacheDir), EXTERNAL_CACHE_KEEP_DIR)
        }
        return size
    }

    private fun directorySize(dir: File?, skipChildName: String?): Long {
        if (dir == null || !dir.exists()) return 0
        if (dir.isFile) return dir.length()
        val files = dir.listFiles() ?: return 0
        var size = 0L
        for (one in files) {
            if (skipChildName != null && skipChildName == one.name) continue
            if (!one.isDirectory && one.name in CACHE_METADATA_FILES) continue
            size += if (one.isDirectory) directorySize(one, null) else one.length()
        }
        return size
    }

    @JvmStatic
    fun formatCacheSize(bytes: Long): String {
        if (bytes <= 0) return "0KB"
        if (bytes < 1024L * 1024L) return Math.max(1L, bytes / 1024).toString() + "KB"
        if (bytes < 1024L * 1024L * 1024L) return String.format(Locale.US, "%.1fMB", bytes / 1024.0 / 1024)
        return String.format(Locale.US, "%.2fGB", bytes / 1024.0 / 1024 / 1024)
    }

    private const val EXO_CACHE_DIR_NAME = "exo-video-cache"

    private const val PENDING_EXO_CLEAR_FLAG = "clear_exo_cache.pending"

    @JvmStatic
    fun clearCache() {
        val cacheDir = getCacheDir()
        val innerFiles = cacheDir.listFiles()
        if (innerFiles != null) {
            for (one in innerFiles) {
                if (IMAGE_CACHE_DIR == one.name) continue
                try {
                    deleteFileTree(one)
                } catch (e: Exception) {
                    AppLog.e("FileUtils", e)
                }
            }
        }
        val externalCachePath = PlatformEnv.current().files.externalCacheDir
        if (externalCachePath == null) return
        val files = File(externalCachePath).listFiles() ?: return
        for (one in files) {
            if (EXTERNAL_CACHE_KEEP_DIR =
```

### Core Architecture Module: `app/src/main/kotlin/com/github/avbox/osc/player/PlaybackAttemptState.kt`
```
package com.github.avbox.osc.player

data class PlaybackAttemptState(
    val allowSwitchPlayer: Boolean = true,
    val hasAutoSwitchedPlayer: Boolean = false,
    val autoSwitchedPlayerType: Int = -1,
    val hasAutoSwitchedDecode: Boolean = false,
    val hasAutoSwitchedAudioTrack: Boolean = false,
    val autoSwitchedDecodeOld: String? = null,
    val autoSwitchedDecodeKey: String = "exo",
    val hasRetriedAfterStart: Boolean = false,
    val usedPreloadedResult: Boolean = false,
    val hasRetriedSameUrlOnBoot: Boolean = false,
    val hasRefreshedOnFormatError: Boolean = false,
    val refreshKeepsProgress: Boolean = false,
    val playbackStarted: Boolean = false,
    val playTimeoutBasePosition: Long = 0,
    val triedLineFlags: Set<String> = emptySet(),
    val lastRetryTime: Long = 0,
    val userPickedLine: Boolean = false,
    val allowAutoSwitchLine: Boolean = true,
    val switchIntent: SwitchIntent = SwitchIntent.NONE,
    val switchStopPending: Boolean = false,
    val pendingInheritKey: String? = null,
    val pendingInheritProgress: Long = 0,
    val switchingPlayback: Boolean = false,
    val castPrepareOnly: Boolean = false,
    val isoSession: Boolean = false,
    val hasRefreshedOnIsoHttpError: Boolean = false,
    val isoBandwidthSwitchTried: Boolean = false,
    val localProxySession: Boolean = false,
    val slowOpenExtended: Boolean = false,
    val lastHttpStatus: Int = 0,
    val castAborted: Boolean = false,
    val skipEndPending: Boolean = true,
) {

    enum class SwitchIntent { NONE, REUSE, REBUILD }

    data class Transition<T>(val state: PlaybackAttemptState, val value: T)

    fun beginSession(): PlaybackAttemptState = copy(
        playbackStarted = false,
        switchStopPending = false,
        autoSwitchedDecodeOld = null,
        castAborted = false,
        hasRefreshedOnFormatError = false,
        refreshKeepsProgress = false,
        isoBandwidthSwitchTried = false,
        localProxySession = false,
        slowOpenExtended = false,
        lastHttpStatus = 0,
    )

    fun beginNewPlay(): PlaybackAttemptState = copy(
        playbackStarted = false,
        playTimeoutBasePosition = 0,
        allowSwitchPlayer = true,
        hasAutoSwitchedPlayer = false,
        hasAutoSwitchedDecode = false,
        hasAutoSwitchedAudioTrack = false,
        hasRetriedAfterStart = false,
        hasRetriedSameUrlOnBoot = false,
        usedPreloadedResult = false,
        isoSession = false,
        hasRefreshedOnIsoHttpError = false,
        localProxySession = false,
        slowOpenExtended = false,
        lastHttpStatus = 0,
    )

    fun userSelfRescue(): PlaybackAttemptState = copy(
        hasAutoSwitchedPlayer = false,
        hasRetriedAfterStart = false,
        hasRetriedSameUrlOnBoot = false,
        hasRefreshedOnFormatError = false,
        hasRefreshedOnIsoHttpError = false,
        isoBandwidthSwitchTried = false,
    )

    fun stoppedForSourceSwitch(): PlaybackAttemptState = copy(
        playbackStarted = false,
        playTimeoutBasePosition = 0,
        switchIntent = SwitchIntent.NONE,
        switchStopPending = true,
    )

    fun resetAutoRetryLadder(): PlaybackAttemptState = copy(
        allowSwitchPlayer = true,
        hasAutoSwitchedPlayer = false,
        hasAutoSwitchedAudioTrack = false,
        hasRetriedSameUrlOnBoot = false,
        hasRefreshedOnFormatError = false,
        hasRefreshedOnIsoHttpError = false,
        triedLineFlags = emptySet(),
    )

    fun onLineSwitched(): PlaybackAttemptState = copy(
        allowSwitchPlayer = true,
        hasAutoSwitchedPlayer = false,
        hasRefreshedOnFormatError = false,
        hasRefreshedOnIsoHttpError = false,
        slowOpenExtended = false,
        switchIntent = if (switchIntent == SwitchIntent.REBUILD) SwitchIntent.REBUILD else SwitchIntent.REUSE,
    )

    fun consumeRefreshKeepsProgress(): Transition<Boolean> =
        Transition(copy(refreshKeepsProgress = false), refreshKeepsProgress)

    fun linesExhausted(): PlaybackAttemptState = copy(triedLineFlags = emptySet())

    fun consumeSkipEnd(): PlaybackAttemptState = copy(skipEndPending = false)

    fun withTriedLine(flag: String): PlaybackAttemptState = copy(triedLineFlags = triedLineFlags + flag)

    fun setReuseIntent(reuse: Boolean): PlaybackAttemptState {
        if (reuse) {
            return if (switchIntent == SwitchIntent.NONE) copy(switchIntent = SwitchIntent.REUSE) else this
        }
        return if (switchIntent == SwitchIntent.REUSE) copy(switchIntent = SwitchIntent.NONE) else this
    }

    fun setReleaseIntent(release: Boolean): PlaybackAttemptState {
        if (release) return copy(switchIntent = SwitchIntent.REBUILD)
        return if (switchIntent == SwitchIntent.REBUILD) copy(switchIntent = SwitchIntent.NONE) else this
    }

    fun consumeReuseIntent(): Transition<Boolean> =
        Transition(copy(switchIntent = SwitchIntent.NONE), switchIntent == SwitchIntent.REUSE)

    fun clearSessionFlags(): PlaybackAttemptState = copy(switchingPlayback = false)

    fun abortCastSession(): PlaybackAttemptState = copy(castPrepareOnly = false, castAborted = true)

    fun clearCastAbort(): Transition<Boolean> {
        if (!castAborted) return Transition(this, false)
        return Transition(copy(castAborted = false), true)
    }
}

```

### Core Architecture Module: `app/src/main/kotlin/com/github/avbox/osc/player/PlaybackEngine.kt`
```
package com.github.avbox.osc.player

import android.content.Context
import android.os.Handler
import android.os.Looper
import android.webkit.WebView
import com.github.avbox.osc.bean.VodInfo
import androidx.appcompat.view.ContextThemeWrapper
import com.github.avbox.osc.R
import com.github.avbox.osc.player.core.KernelPlayer
import com.github.avbox.osc.player.core.PlayerDecodeKind
import com.github.avbox.osc.player.core.VideoCodecInfo
import com.github.avbox.osc.player.core.VideoCodecObserver
import com.github.avbox.osc.player.host.EngineSurfaceRenderViewFactory
import com.github.avbox.osc.player.host.EngineTextureRenderViewFactory
import com.github.avbox.osc.player.core.PlayState
import com.github.avbox.osc.data.settings.PlaybackSettingsStore
import com.github.avbox.osc.player.usecase.PlayerSwitchUseCase
import com.github.avbox.osc.util.KVKeys
import com.github.avbox.osc.util.KV
import com.github.avbox.osc.util.AppLog
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.cancel
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import org.json.JSONObject
import java.lang.ref.WeakReference
import java.util.HashMap

class PlaybackEngine(context: Context) : PlaybackHostApi, VideoCodecObserver {

    private val appContext: Context = context.applicationContext

    private val _videoCodec = MutableStateFlow(VideoCodecInfo())

    val videoCodec: StateFlow<VideoCodecInfo> = _videoCodec.asStateFlow()

    override val codecInfo: VideoCodecInfo
        get() = _videoCodec.value

    override fun onCodecInitialized(name: String, kind: PlayerDecodeKind) {
        _videoCodec.update {
            it.copy(decoderName = name, kind = kind, generation = it.generation + 1)
        }
    }

    override fun onCodecReleased() {
        _videoCodec.update { VideoCodecInfo(generation = it.generation + 1) }
    }

    private val videoView: PlayerKernelView

    private val controller: PlaybackController = PlaybackController()

    private val headlessView: HeadlessView = HeadlessView()

    private val main: Handler = Handler(Looper.getMainLooper())

    private val stateScope = CoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)

    private val progressSampler: PlaybackProgressSampler = PlaybackProgressSampler(object : PlaybackProgressSampler.Host {
        override fun playerView(): PlayerKernelView = videoView

        override fun playbackController(): PlaybackController = controller

        override fun isLive(): Boolean = liveMode
    })

    private val progressSink: BasePlayerView.ProgressSink = object : BasePlayerView.ProgressSink {
        override fun saveProgress(url: String?, progress: Long) {
            progressSampler.onSinkSave(url, progress)
            if (controller.webPlayUrl() != null && progress > 0) {
                controller.markPlaybackStarted()
                activeView().hideTipOnUiThread()
            }
        }

        override suspend fun getSavedProgress(url: String?): Long {
            return controller.getSavedProgress(url)
        }
    }

    private var pageRef: WeakReference<PlaybackPage>? = null
    private var handoverRef: WeakReference<PlaybackPage>? = null
    private var released: Boolean = false

    private var liveMode: Boolean = false
    private var serviceLostKept: Boolean = false
    private var serviceLostWasPlaying: Boolean = false

    private val idleRelease: Runnable = Runnable {
        if (released || liveMode || attachedPage() != null) return@Runnable
        AppLog.i(TAG + " idle release: no host for " + (IDLE_RELEASE_DELAY_MS / 1000) + "s")
        release()
        PlaybackService.onEngineReleased(this@PlaybackEngine)
    }

    init {
        AppLog.i(TAG + " engine create")
        videoView = createPlayerView()
        controller.attachViewBridge(headlessView)
        controller.initFetch()
        controller.initPreload()
    }

    fun player(): PlayerKernelView = videoView

    fun controller(): PlaybackController = controller

    fun attachedPage(): PlaybackPage? = pageRef?.get()

    fun handoverPage(): PlaybackPage? = handoverRef?.get()

    fun headlessBridge(): PlaybackViewBridge = headlessView

    private fun createPlayerView(): PlayerKernelView {
        val ctx = ContextThemeWrapper(appContext, R.style.AppTheme_NoActionBar)
        val view = PlayerKernelView(ctx)
        view.videoCodecObserver = this
        view.setRenderViewFactory(
            if (PlaybackSettingsStore.current.playRender == 1) {
                EngineSurfaceRenderViewFactory.create()
            } else {
                EngineTextureRenderViewFactory.create()
            }
        )
        view.setExoDiskCacheEnabled(true)
        view.setProgressSink(progressSink)
        stateScope.launch {
            view.playStateFlow.collect { playState -> onPlayStateChanged(playState) }
        }
        return view
    }

    private fun onPlayStateChanged(playState: PlayState) {
        if (released) return
        progressSampler.onPlayStateChanged(playState)
        if (playState == PlayState.ERROR) {
            AppLog.i(
                "echo-player error: kernel="
                    + (videoView.mediaPlayer?.javaClass?.simpleName ?: "null")
                    + " pos=" + videoView.currentPosition
                    + " started=" + controller.isPlaybackStarted()
                    + " url=" + controller.webPlayUrl()
            )
        }
        if (playState == PlayState.PLAYING) {
            if (controller.isConfirmedAudioOnly()) {
                videoView.hideVideoFrameCover()
            } else {
                videoView.showVideoFrame()
            }
        }
        if (liveMode) return
        if (playState == PlayState.PLAYING) {
            controller.ensureAudioOnlyRender()
            controller.onPlayerStateForPreload(playState)
        }
        if (playState == PlayState.BUFFERING || playState == PlayState.BUFFERED) {
            controller.onPlayerStateForPreload(playState)
        }
        if (controller.webPlayUrl() != null && controller.isStartedPlayState(playState)) {
            controller.markPlaybackStarted()
            if (!released && !videoView.isVideoFrameCleared()) {
                activeView().hideTipOnUiThread()
            }
        }
        if (controller.handlePlayStateForMusicSession(playState)) {
            return
        }
        val page = attachedPage()
        if (page != null && !page.isAudioOnlyPage()) {
            if (playState == PlayState.COMPLETED) {
                controller.onPlaybackCompleted()
                return
            }
            if (playState == PlayState.ERROR) controller.onKernelPlayError()
        }
    }

    fun enterLiveState(): Boolean {
        if (released || liveMode) return false
        val page = attachedPage()
        if (page != null) detach(page)
        handoverRef = null
        controller.stopMusicSessionForFailedPlayback()
        PlaybackService.forceStopSession(appContext)
        liveMode = true
        serviceLostKept = false
        serviceLostWasPlaying = false
        liveFlag = true
        cancelIdleRelease()
        AppLog.i(TAG + " re-enter live state (after vod takeover)")
        controller.clearSession()
        controller.clearStartedContent()
        videoView.setProgressSink(null)
        videoView.setExoDiskCacheEnabled(false)
        videoView.release()
        return true
    }

    fun enterLive() {
        if (released) return
        progressSampler.flushNow()
        controller.clearSession()
        controller.clearStartedContent()
        AppLog.i(TAG + " enter live mode")
        val page = attachedPage()
        if (page != null) detach(page)
        handoverRef = null
        liveMode = true
        serviceLostKept = false
        serviceLostWasPlaying = false
        liveFlag = true
        cancelIdleRelease()
        releasePlayer()
        videoView.setProgressSink(null)
        videoView.setExoDiskCacheEnabled(false)
        videoView.clearArtwork()
        videoView.showVideoFrame()
        controller.stopMusicSessionForFailedPlayback()
        PlaybackService.forceStopSession(appContext)
    }

    fun exitLive() {
        if (released) return
        if (!liveMode) {
            AppLog.i(TAG + " exit live skipped: player taken over by vod page")
            return
        }
        videoView.release()
        exitLiveState()
        videoView.releaseController()
        AppLog.i(TAG + " live stream released")
        scheduleIdleRelease()
    }

    private fun scheduleIdleRelease() {
        main.removeCallbacks(idleRelease)
        if (released) return
        if (PrewarmPolicy.idleReleaseDelayMs(prewarmEnabled(), IDLE_RELEASE_DELAY_MS) == PrewarmPolicy.NO_IDLE_RELEASE) {
            AppLog.i(TAG + " idle release suppressed: kernel prewarm on")
            return
        }
        main.postDelayed(idleRelease, IDLE_RELEASE_DELAY_MS)
    }

    private fun cancelIdleRelease() {
        main.removeCallbacks(idleRelease)
    }

    private var liveFlag: Boolean
        get() = KV.get(KVKeys.PLAYER_IS_LIVE, false)
        set(value) {
            KV.put(KVKeys.PLAYER_IS_LIVE, value)
        }

    private fun exitLiveState() {
        if (released || !liveMode) return
        liveMode = false
        liveFlag = false
        AppLog.i(TAG + " exit live mode")
        videoView.setProgressSink(progressSink)
        videoView.setExoDiskCacheEnabled(true)
    }

    fun isLiveMode(): Boolean = liveMode

    fun isReleased(): Boolean = released

    /** 用户配置的渲染类型：1=SurfaceView，其余=TextureView（与 KernelConfigApplier.applyConfig 一致）。 */
    private fun configuredRenderType(): Int = PlaybackSettingsStore.current.playRender

    fun attach(page: PlaybackPage) {
        if (released) return
        if (liveMode)
```

### Core Architecture Module: `app/src/main/kotlin/com/github/avbox/osc/player/core/HttpHeaders.kt`
```
package com.github.avbox.osc.player.core

import android.text.TextUtils

object HttpHeaders {

    const val HEADER_FORMAT = "TVBox-Format"

    const val HEADER_ISO = "TVBox-Iso"

    @JvmStatic
    fun toRequestHeaders(headers: Map<String, String>?): HashMap<String, String> {
        val requestHeaders = HashMap<String, String>()
        if (headers == null) {
            return requestHeaders
        }
        for (entry in headers.entries) {
            val key = entry.key
            val value = entry.value
            if (TextUtils.isEmpty(key) || TextUtils.isEmpty(value)) {
                continue
            }
            if (HEADER_FORMAT.equals(key, ignoreCase = true)) {
                continue
            }
            if (HEADER_ISO.equals(key, ignoreCase = true)) {
                continue
            }
            requestHeaders[key] = value.trim { it <= ' ' }
        }
        return requestHeaders
    }
}

```

### Core Architecture Module: `app/src/main/kotlin/com/github/avbox/osc/player/core/KernelPlayer.kt`
```
package com.github.avbox.osc.player.core

import android.view.Surface
import android.view.SurfaceHolder
import kotlinx.coroutines.flow.StateFlow

abstract class KernelPlayer {

    interface Listener {
        fun onError()
        fun onCompletion()
        fun onInfo(what: Int, extra: Int)
        fun onPrepared()
        fun onVideoSizeChanged(width: Int, height: Int)
        fun onKernelPlayStateChanged() {}
    }

    @JvmField
    var playerEventListener: Listener? = null

    @Volatile
    private var initialPosition: Long = 0

    @Volatile
    private var startPositionApplied: Boolean = false

    abstract fun initPlayer()

    abstract fun setDataSource(path: String, headers: Map<String, String>?)

    abstract fun start(): Boolean

    abstract fun pause(): Boolean

    abstract fun stop(): Boolean

    open fun abortStart() {}

    abstract fun prepareAsync()

    fun setStartPosition(position: Long) {
        initialPosition = maxOf(0L, position)
        startPositionApplied = false
    }

    protected val startPosition: Long
        get() = initialPosition

    protected fun markStartPositionApplied() {
        startPositionApplied = true
    }

    fun isStartPositionApplied(): Boolean = startPositionApplied

    abstract fun reset()

    open fun keepRenderViewOnReset(): Boolean = false

    open fun resetTrackSelection() {}

    open fun getTrackInfo(): TrackInfo = TrackInfo()

    open fun setTrack(track: TrackInfoBean?) {}

    abstract val isPlaying: Boolean

    abstract val playState: PlayState

    abstract val stateFlow: StateFlow<PlayState>

    abstract fun seekTo(time: Long)

    abstract fun release()

    abstract val currentPosition: Long

    abstract val duration: Long

    abstract val bufferedPercentage: Int

    abstract fun setSurface(surface: Surface?)

    abstract fun setDisplay(holder: SurfaceHolder?)

    open fun clearDisplay() {
        setSurface(null)
    }

    abstract fun detachVideoSurface()

    abstract fun setVolume(leftVolume: Float, rightVolume: Float)

    abstract fun setLooping(isLooping: Boolean)

    abstract fun setOptions()

    abstract fun setSpeed(speed: Float)

    abstract val speed: Float

    abstract val tcpSpeed: Long

    companion object {

        const val MEDIA_INFO_RENDERING_START = 3

        const val MEDIA_INFO_BUFFERING_START = 701

        const val MEDIA_INFO_BUFFERING_END = 702

        const val MEDIA_INFO_VIDEO_ROTATION_CHANGED = 10001
    }
}

```

### Core Architecture Module: `app/src/main/kotlin/com/github/avbox/osc/player/core/OkHttpDataSource.kt`
```
package com.github.avbox.osc.player.core

import android.net.Uri
import androidx.media3.common.C
import androidx.media3.common.PlaybackException
import androidx.media3.common.util.Util
import androidx.media3.datasource.BaseDataSource
import androidx.media3.datasource.DataSourceException
import androidx.media3.datasource.DataSpec
import androidx.media3.datasource.HttpDataSource
import androidx.media3.datasource.HttpUtil
import androidx.media3.datasource.TransferListener
import com.google.common.base.Predicate
import okhttp3.CacheControl
import okhttp3.Call
import okhttp3.Callback
import okhttp3.HttpUrl.Companion.toHttpUrlOrNull
import okhttp3.MediaType
import okhttp3.Request
import okhttp3.RequestBody.Companion.toRequestBody
import okhttp3.Response
import java.io.IOException
import java.io.InputStream
import java.io.InterruptedIOException
import java.util.Collections
import java.util.HashMap
import java.util.concurrent.CountDownLatch

class OkHttpDataSource private constructor(
    private val callFactory: Call.Factory,
    private val userAgent: String?,
    private val cacheControl: CacheControl?,
    private val defaultRequestProperties: HttpDataSource.RequestProperties?,
    private var contentTypePredicate: Predicate<String>?,
) : BaseDataSource(true), HttpDataSource {

    class Factory(private val callFactory: Call.Factory) : HttpDataSource.BaseFactory() {

        private var userAgent: String? = null
        private var transferListener: TransferListener? = null
        private var cacheControl: CacheControl? = null
        private var contentTypePredicate: Predicate<String>? = null

        fun setUserAgent(userAgent: String?): Factory = apply { this.userAgent = userAgent }

        override fun createDataSourceInternal(
            defaultRequestProperties: HttpDataSource.RequestProperties,
        ): HttpDataSource {
            val dataSource = OkHttpDataSource(callFactory, userAgent, cacheControl, defaultRequestProperties, contentTypePredicate)
            transferListener?.let { dataSource.addTransferListener(it) }
            return dataSource
        }
    }

    private val requestProperties = HttpDataSource.RequestProperties()

    private var dataSpec: DataSpec? = null
    private var response: Response? = null
    private var responseByteStream: InputStream? = null
    private var opened = false
    private var bytesToRead = 0L
    private var bytesRead = 0L

    override fun getUri(): Uri? = response?.request?.url?.let { Uri.parse(it.toString()) }

    override fun getResponseCode(): Int = response?.code ?: -1

    override fun getResponseHeaders(): Map<String, List<String>> =
        response?.headers?.toMultimap() ?: Collections.emptyMap()

    override fun setRequestProperty(name: String, value: String) {
        requestProperties.set(name, value)
    }

    override fun clearRequestProperty(name: String) {
        requestProperties.remove(name)
    }

    override fun clearAllRequestProperties() {
        requestProperties.clear()
    }

    override fun open(dataSpec: DataSpec): Long {
        this.dataSpec = dataSpec
        bytesRead = 0
        bytesToRead = 0
        transferInitializing(dataSpec)

        val request = makeRequest(dataSpec)
        val response: Response
        val responseBody: okhttp3.ResponseBody
        val call = callFactory.newCall(request)
        try {
            response = executeCall(call)
            this.response = response
            responseBody = response.body
            responseByteStream = responseBody.byteStream()
        } catch (e: IOException) {
            throw HttpDataSource.HttpDataSourceException.createForIOException(
                e,
                dataSpec,
                HttpDataSource.HttpDataSourceException.TYPE_OPEN,
            )
        }

        val responseCode = response.code
        if (!response.isSuccessful) {
            if (responseCode == 416) {
                val documentSize = HttpUtil.getDocumentSize(response.headers["Content-Range"])
                if (dataSpec.position == documentSize) {
                    opened = true
                    transferStarted(dataSpec)
                    return if (dataSpec.length != C.LENGTH_UNSET.toLong()) dataSpec.length else 0
                }
            }

            val errorResponseBody: ByteArray = try {
                Util.toByteArray(requireNotNull(responseByteStream))
            } catch (e: IOException) {
                Util.EMPTY_BYTE_ARRAY
            }
            val headers = response.headers.toMultimap()
            closeConnectionQuietly()
            val cause: IOException? =
                if (responseCode == 416) DataSourceException(PlaybackException.ERROR_CODE_IO_READ_POSITION_OUT_OF_RANGE) else null
            throw HttpDataSource.InvalidResponseCodeException(
                responseCode,
                response.message,
                cause,
                headers,
                dataSpec,
                errorResponseBody,
            )
        }

        val mediaType: MediaType? = responseBody.contentType()
        val contentType = mediaType?.toString() ?: ""
        val predicate = contentTypePredicate
        if (predicate != null && !predicate.apply(contentType)) {
            closeConnectionQuietly()
            throw HttpDataSource.InvalidContentTypeException(contentType, dataSpec)
        }

        val bytesToSkip = if (responseCode == 200 && dataSpec.position != 0L) dataSpec.position else 0L
        if (dataSpec.length != C.LENGTH_UNSET.toLong()) {
            bytesToRead = dataSpec.length
        } else {
            val contentLength = responseBody.contentLength()
            bytesToRead = if (contentLength != -1L) contentLength - bytesToSkip else C.LENGTH_UNSET.toLong()
        }

        opened = true
        transferStarted(dataSpec)

        try {
            skipFully(bytesToSkip, dataSpec)
        } catch (e: HttpDataSource.HttpDataSourceException) {
            closeConnectionQuietly()
            throw e
        }
        return bytesToRead
    }

    override fun read(buffer: ByteArray, offset: Int, length: Int): Int {
        return try {
            val read = readInternal(buffer, offset, length)
            SlowOpenSignal.note(read)
            read
        } catch (e: IOException) {
            throw HttpDataSource.HttpDataSourceException.createForIOException(
                e,
                requireNotNull(dataSpec),
                HttpDataSource.HttpDataSourceException.TYPE_READ,
            )
        }
    }

    override fun close() {
        if (opened) {
            opened = false
            transferEnded()
            closeConnectionQuietly()
        }
    }

    private fun makeRequest(dataSpec: DataSpec): Request {
        val position = dataSpec.position
        val length = dataSpec.length

        val url = dataSpec.uri.toString().toHttpUrlOrNull()
            ?: throw HttpDataSource.HttpDataSourceException(
                "Malformed URL",
                dataSpec,
                PlaybackException.ERROR_CODE_FAILED_RUNTIME_CHECK,
                HttpDataSource.HttpDataSourceException.TYPE_OPEN,
            )

        val builder = Request.Builder().url(url)
        if (cacheControl != null) {
            builder.cacheControl(cacheControl)
        }

        val headers = HashMap<String, String>()
        defaultRequestProperties?.snapshot?.let { headers.putAll(it) }
        headers.putAll(requestProperties.snapshot)
        headers.putAll(dataSpec.httpRequestHeaders)
        for ((key, value) in headers) {
            builder.header(key, value)
        }

        HttpUtil.buildRangeRequestHeader(position, length)?.let { builder.addHeader("Range", it) }
        if (userAgent != null) {
            builder.addHeader("User-Agent", userAgent)
        }
        if (!dataSpec.isFlagSet(DataSpec.FLAG_ALLOW_GZIP)) {
            builder.addHeader("Accept-Encoding", "identity")
        }

        val httpBody: ByteArray? = dataSpec.httpBody
        val requestBody = when {
            httpBody != null -> httpBody.toRequestBody(null)
            dataSpec.httpMethod == DataSpec.HTTP_METHOD_POST -> Util.EMPTY_BYTE_ARRAY.toRequestBody(null)
            else -> null
        }
        builder.method(dataSpec.httpMethodString, requestBody)
        return builder.build()
    }

    private fun executeCall(call: Call): Response {
        val responseHolder = arrayOfNulls<Response>(1)
        val errorHolder = arrayOfNulls<IOException>(1)
        val latch = CountDownLatch(1)
        call.enqueue(object : Callback {
            override fun onFailure(call: Call, e: IOException) {
                errorHolder[0] = e
                latch.countDown()
            }

            override fun onResponse(call: Call, response: Response) {
                responseHolder[0] = response
                latch.countDown()
            }
        })

        var interrupted = false
        while (true) {
            try {
                latch.await()
                break
            } catch (e: InterruptedException) {
                interrupted = true
                call.cancel()
            }
        }
        if (interrupted) {
            throw InterruptedIOException()
        }
        errorHolder[0]?.let { throw it }
        return requireNotNull(responseHolder[0])
    }

    private fun skipFully(bytesToSkip: Long, dataSpec: DataSpec) {
        if (bytesToSkip == 0L) {
            return
        }
        var remaining = bytesToSkip
        val skipBuffer = ByteArray(4096)
        try {
            while (remaining > 0) {
                val readLength = minOf(remaining, skipBuffer.size.toLong()).toInt()
                val read = requireNotNull(responseByteStream).read(skipBuffer, 0, readLength)
                if (Thread.currentThread().isInterrupted) {
                    throw InterruptedIOException()
                }
                if (read == -1) {
                    throw HttpDataSource.HttpDataSourceExceptio
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #64** (2026-12-30): **[Bug] 不支持index.js.md5格式的猫源**
  *Symptoms*: ### 运行平台  Android  ### 问题所属模块  播放源添加、编辑或导入  ### 应用版本  1.4.7  ### 安装来源  GitHub Releases  ### 设备型号  一加acepro  ### 操作系统及版本  安卓15  ### 是否与特定播放源有关？  否，使用不同播放源均可复现  ### 是否进行过同类应用控制变量测试？  是，其他同类应用也能复现  ### 播放源格式  None  ### 媒体格式或播放协议  None  ### 问题描述  不支持index.js.md5格式的猫源啊？添加猫源接口，提示配置加载识别。  很奇怪，同样是基于avbox开发的cattv就支持。  测试的猫源接口例如： https://9280.kstore.vip/cat/index.js.md5  ### 复现步骤  rt  ### 预期行为  rt  ### 实际行为  rt  ### 问题复现频率  每次都能复现  ### 截图或录屏  _No response_  ### 错误日志  _No response_  ### 补充信息  _No response_
  **Post-Mortem & Fix Analysis**:
  > 安卓不支持猫源，没有nodejs

- **Issue #61** (2026-12-26): **需求，在线浏览记录同步**
  *Symptoms*: ### 运行平台  Android  ### 问题所属模块  安装、启动或更新  ### 应用版本  安卓17  ### 安装来源  GitHub Releases  ### 设备型号  _No response_  ### 操作系统及版本  安卓17  ### 是否与特定播放源有关？  不涉及播放源  ### 是否进行过同类应用控制变量测试？  不适用  ### 播放源格式  None  ### 媒体格式或播放协议  None  ### 问题描述  不同设备之间现在记录播放记录是不同步的，期望能够出现一个账号登录，能够同步播放记录，同步播放源与系统配置等  ### 复现步骤  新的需求  ### 预期行为  新的需求  ### 实际行为  新的需求  ### 问题复现频率  每次都能复现  ### 截图或录屏  _No response_  ### 错误日志  _No response_  ### 补充信息  _No response_
  **Post-Mortem & Fix Analysis**:
  > 找茬的吧，不做😅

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

### Incident Patch 1: `5e94cd5c` (2026-12-30)
**Commit Message**: chore(dependabot): 暂停依赖自动更新 (#65)

临时重命名 Dependabot 配置文件，保留原内容以便恢复。


Agent-Logs-Url: https://github.com/copilot/tasks/5f45ce6b-bc59-4019-8a59-c3dbe9a23524

Co-authored-by: copilot-swe-agent[bot] <[REDACTED_EMAIL]>



---

### Incident Patch 2: `6c5723af` (2026-12-30)
**Commit Message**: docs(player): 删除已过期的进度诊断日志说明

**File**: `docs/播放服务.md` (modified, +0/-1)
```diff
@@ -160,7 +160,6 @@
   - 代际条件：武装代际等于内核代际，判据在 `ProgressUiGate.accept(phase, armedGen, kernelGen)`。内核 `contentGen` 在 `BasePlayerView.setUrl` 每次自增，武装值在 `adoptCurrentContent()` 里从内核原子拷贝，不另维护第二份计数。
   - 调用点与收益：`adoptCurrentContent()` 只在起播桥和接管分支两个协议点调用。门放在读取处（消费者拿不到值就不写 UI），这样内容切换途中不会拿旧集时长触发 `playNext(true)` 或写回旧缓冲百分比。
   - 失败出口：三条自动失败出口（`handleResolvePlayUrlFailed` / `handleSwitchLinePlayTimeout` / `autoRetry`）不经过 `adoptCurrentContent`，相位停在 `LOADING`，靠下一次起播复位。
-  - 诊断日志看 `echo-progress-tick` 的 `accepted/phase/armed/kernelGen` 字段。
 - 防回缩与清零规则：`applyPlayState(IDLE)` **不清零** UI 的 `position` / `duration`，清零收口在 `onNewPlayStarted`。`onProgressTick` 只在 `durationMs > 0` 时写 `state.duration`，在 `positionMs > 0 || durationMs > 0` 时写 `state.position`。这样兜底是因为内核 `replay()` 在相位已是 ACTIVE 的窗口内 `reset()` 会产生 0 值，门本身区分不了，必须靠 `> 0` 判据兜住。进度条清零、恢复点续播与快照读取都依赖这套判据。
 - 同内容还是跨内容的判定统一在 `PlaybackStarter.play()`。`reset=true` 一律按跨内容处理，否则用 `ProgressSampling.sameContentRestart(startedPlaybackKey, currentSession?.playbackKey())` 判定。两键都已知且相等才算同内容，由 `PlaybackProgressSamplerTest` 锁定。跨内容（换集、换源、换线）调 `onNewPlayStarted(false)` 清零并进入 `LOADING`；同内容重起播不清零、不进 `LOADING`、不重置清晰度标签。`startedPlaybackKey` 在 `setData` 换片、单独释放内核、换源或进直播时都会清空。seek 相关入口同样必须先拿到非空快照才执行，包括 `onSeekPreview` / `onSeekFinished` / `onSeekStep`、手势滑动 seek 的预览与提交、`markTimeStart` / `markTimeEnd`。
 
```

#### Recent Merged Pull Requests:
- **PR #65** (2026-12-30): chore(dependabot): 暂停依赖自动更新 (@XiaochangXu)
- **PR #62** (closed): build(deps): bump gradle-wrapper from 9.9.3 to 9.9.4 (@dependabot[bot])
- **PR #57** (2026-11-17): deps(deps): bump org.robolectric:robolectric from 4.17 to 4.18 (@dependabot[bot])
- **PR #56** (2026-11-17): deps(deps): bump com.google.devtools.ksp from 2.3.13 to 2.3.14 in the ksp group (@dependabot[bot])
- **PR #55** (2026-11-16): deps(deps): bump gradle-wrapper from 9.8.2 to 9.9.1 (@dependabot[bot])
- **PR #54** (2026-11-09): deps(deps): bump org.jsoup:jsoup from 1.23.2 to 1.24.1 in the misc group (@dependabot[bot])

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
