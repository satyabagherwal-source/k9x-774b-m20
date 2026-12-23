# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: maotoumao-musicfree-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "maotoumao-musicfree-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T14:43:37.360Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-maotoumao-musicfree-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maotoumao-musicfree-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T14:43:37.360Z`  
> **Learning ID**: `LEARN-EVO-maotoumao-musicfree-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from maotoumao-musicfree-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/maotoumao-musicfree-learnings.md`  
> **Source**: github ([https://github.com/maotoumao/MusicFree](https://github.com/maotoumao/MusicFree))  
> **Source Version**: `e9ae6fe5`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T14:43:26.963Z  
> **Learning ID**: `learn-github-maotoumao-musicfree`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): maotoumao/MusicFree

> **Canonical Artifact**: `07_PROJECT_LEARNING/maotoumao-musicfree-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/maotoumao/MusicFree](https://github.com/maotoumao/MusicFree))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T14:43:26.957Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `maotoumao/MusicFree`
- **Description**: 插件化、定制化、无广告的免费音乐播放器
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json
- **Stars / Engagement**: 30296 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `android/app/src/main/java/fun/upup/musicfree/appWidget/WidgetRenderer.kt`
```
package `fun`.upup.musicfree.appWidget

import android.appwidget.AppWidgetManager
import android.content.Context
import android.content.res.ColorStateList
import android.os.Build
import android.provider.Settings
import android.util.Log
import android.util.SizeF
import android.util.TypedValue
import android.view.Gravity
import android.view.View
import android.widget.RemoteViews
import androidx.annotation.ColorInt
import androidx.annotation.ColorRes
import androidx.annotation.DrawableRes
import androidx.annotation.IdRes
import androidx.annotation.LayoutRes
import `fun`.upup.musicfree.R

/** 颜色来源：资源色交给桌面按深浅模式现解析，固定色用于封面取色等与深浅无关的配色 */
internal sealed interface ColorSpec {
    data class Res(@ColorRes val id: Int) : ColorSpec
    data class Fixed(@ColorInt val color: Int) : ColorSpec
}

/**
 * 一套配色：background 为 null 时用布局自带的随系统深浅底色（浅色带细描边），否则铺这个纯色
 * 播放键圆底：随系统深浅时黑白反转，固定深色底时用白圆 + 底色图标
 * onDark = 进度条用深底版本、占位封面用深色版本
 * backgroundAlpha 只作用于底色（2×2 整块是封面，不用它）
 */
internal data class WidgetPalette(
    @ColorInt val background: Int?,
    val primary: ColorSpec,
    val secondary: ColorSpec,
    val onDark: Boolean,
    val backgroundAlpha: Int = OPAQUE,
) {
    /** 资源色配色：颜色全写在布局里，低版本不远程设置，交给桌面按自己的深浅配置解析 */
    val usesLayoutColors: Boolean get() = background == null

    companion object {
        private val SYSTEM = WidgetPalette(
            background = null,
            primary = ColorSpec.Res(R.color.widget_text_primary),
            secondary = ColorSpec.Res(R.color.widget_text_secondary),
            onDark = false,
        )

        /** 封面取色但当前没有封面：固定深色，不随系统深浅 */
        private val DARK = WidgetPalette(
            background = DARK_BACKGROUND,
            primary = ColorSpec.Fixed(CoverTint.PRIMARY_TEXT),
            secondary = ColorSpec.Fixed(DARK_SECONDARY),
            onDark = true,
        )

        /** 封面取色：底色已压暗到白字与浅灰字都达标 */
        private fun cover(@ColorInt tint: Int) = WidgetPalette(
            background = tint,
            primary = ColorSpec.Fixed(CoverTint.PRIMARY_TEXT),
            secondary = ColorSpec.Fixed(CoverTint.SECONDARY_TEXT),
            onDark = true,
        )

        fun of(
            style: WidgetBackgroundStyle,
            @ColorInt coverTint: Int?,
            hasCover: Boolean,
            opacityPercent: Int,
        ): WidgetPalette {
            val opaque = when (style) {
                WidgetBackgroundStyle.SYSTEM -> SYSTEM
                WidgetBackgroundStyle.COVER -> if (hasCover && coverTint != null) cover(coverTint) else DARK
            }
            if (opacityPercent >= WidgetBackgroundOpacity.MAX) return opaque
            // 透出壁纸后次要色的对比度不够（70% 时最差约 2.5），改用主文字色
            return opaque.copy(secondary = opaque.primary, backgroundAlpha = OPAQUE * opacityPercent / 100)
        }

        private const val OPAQUE = 255
        private const val DARK_BACKGROUND = 0xFF1A1A1E.toInt()
        private const val DARK_SECONDARY = 0xFFA8A8B2.toInt()
    }
}

/**
 * 把一次状态画成四种小部件的 RemoteViews；Android 12+ 按尺寸断点给多套，低版本按实例最小尺寸给一套
 * 哪些元素显示只看尺寸与字号（[WidgetLayoutPlanner]），文字缺项时留空行占位，切歌时版面不动
 */
internal class WidgetRenderer(private val ctx: Context) {

    private val isS = Build.VERSION.SDK_INT >= Build.VERSION_CODES.S
    private val planner = WidgetLayoutPlanner(canResize = isS, emDp = ::emDp)

    /** 送达返回 true；桌面进程挂了等失败返回 false，调用方据此决定要不要重发 */
    fun update(
        manager: AppWidgetManager,
        kind: WidgetKind,
        ids: IntArray,
        p: WidgetPresentation,
        controllable: Boolean,
        cover: PlaybackWidgets.CoverImages?,
        palette: WidgetPalette,
        key: TrackKey?,
    ): Boolean = try {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            val sized = breakpointsOf(kind).associate { (w, h) ->
                SizeF(w, h) to build(kind, planner.plan(kind, w, h), w, h, p, controllable, cover, palette, key)
            }
            manager.updateAppWidget(ids, RemoteViews(sized))
        } else {
            // 低版本没有按尺寸切换：取该实例报告的最小宽高（竖屏宽 × 横屏高）作保守估计
            for (id in ids) {
                val options = manager.getAppWidgetOptions(id)
                val (fallbackW, fallbackH) = breakpointsOf(kind).first()
                val w = options.getInt(AppWidgetManager.OPTION_APPWIDGET_MIN_WIDTH).takeIf { it > 0 }?.toFloat() ?: fallbackW
                val h = options.getInt(AppWidgetManager.OPTION_APPWIDGET_MIN_HEIGHT).takeIf { it > 0 }?.toFloat() ?: fallbackH
                manager.updateAppWidget(id, build(kind, planner.plan(kind, w, h), w, h, p, controllable, cover, palette, key))
            }
        }
        true
    } catch (e: RuntimeException) {
        Log.w(TAG, "updateAppWidget failed for $kind", e)
        false
    }

    private fun build(
        kind: WidgetKind,
        plan: WidgetLayoutPlan,
        widthDp: Float,
        heightDp: Float,
        p: WidgetPresentation,
        controllable: Boolean,
        cover: PlaybackWidgets.CoverImages?,
        palette: WidgetPalette,
        key: TrackKey?,
    ): RemoteViews {
        val v = RemoteViews(ctx.packageName, layoutOf(kind, palette, plan.wide))
        applyBackground(v, kind, palette)
        applyCover(v, kind, plan, widthDp, heightDp, cover, palette)
        applyTexts(v, kind, plan, p, palette)
        applyControls(v, kind, plan, p, palette)
        applyProgress(v, kind, plan, p, palette)
        applyClicks(v, kind, p, controllable, key)
        return v
    }

    private fun applyBackground(v: RemoteViews, kind: WidgetKind, palette: WidgetPalette) {
        val color = palette.background
        if (color == null) {
            v.setViewVisibility(R.id.bg_tinted, View.GONE)
        } else {
            v.setViewVisibility(R.id.bg_tinted, View.VISIBLE)
            tintImage(v, R.id.bg_tinted, ColorSpec.Fixed(color))
        }
        if (kind == WidgetKind.SQUARE) return
        // 固定色底要独自决定透出多少壁纸，下面那层随系统的底色收起
        v.setViewVisibility(R.id.bg_system, if (color == null) View.VISIBLE else View.GONE)
        v.setInt(R.id.bg_system, "setImageAlpha", palette.backgroundAlpha)
        v.setInt(R.id.bg_tinted, "setImageAlpha", palette.backgroundAlpha)
    }

    private fun applyCover(
        v: RemoteViews,
        kind: WidgetKind,
        plan: WidgetLayoutPlan,
        widthDp: Float,
        heightDp: Float,
        cover: PlaybackWidgets.CoverImages?,
        palette: WidgetPalette,
    ) {
        if (kind != WidgetKind.SQUARE) {
            // 低版本改不了封面尺寸，按布局里的原尺寸判断放不放得下
            val fits = plan.showCover && (isS || plan.coverSizeDp >= layoutCoverDp(kind))
            v.setViewVisibility(R.id.cover_frame, if (fits) View.VISIBLE else View.GONE)
            if (!fits) return
            if (isS) {
                v.setViewLayoutWidth(R.id.cover_frame, plan.coverSizeDp.toFloat(), TypedValue.COMPLEX_UNIT_DIP)
                v.setViewLayoutHeight(R.id.cover_frame, plan.coverSizeDp.toFloat(), TypedValue.COMPLEX_UNIT_DIP)
            }
        }
        if (plan.wide) {
            v.setViewLayoutHeight(R.id.content, plan.coverSizeDp.toFloat(), TypedValue.COMPLEX_UNIT_DIP)
            v.setInt(
                R.id.cover_frame,
                "setBackgroundResource",
                if (palette.onDark) R.drawable.widget_cover_frame_dark else R.drawable.widget_cover_frame,
            )
        }
        if (cover != null) {
            v.setViewVisibility(R.id.cover, View.VISIBLE)
            v.setViewVisibility(R.id.cover_placeholder, View.GONE)
            // 低版本没有系统裁圆角：2×2 按实例宽高比裁好再给
            val bitmap = when {
                kind == WidgetKind.SQUARE && !isS ->
                    CoverBitmaps.fillRounded(cover.raw, widthDp, heightDp, SQUARE_RADIUS_DP)
                kind == WidgetKind.SQUARE || plan.wide -> cover.raw
                else -> cover.thumb
            }
            v.setImageViewBitmap(R.id.cover, bitmap)
        } else {
            v.setViewVisibility(R.id.cover, View.GONE)
            v.setViewVisibility(R.id.cover_placeholder, View.VISIBLE)
            v.setImageViewResource(R.id.cover_placeholder, placeholderOf(kind, palette.onDark))
        }
        if (kind == WidgetKind.SQUARE) {
            v.setViewVisibility(R.id.cover_glyph, if (cover == null && plan.showGlyph) View.VISIBLE else View.GONE)
            v.setImageViewResource(
                R.id.cover_glyph,
                if (palette.onDark) R.drawable.widget_placeholder_glyph_dark else R.drawable.widget_placeholder_glyph,
            )
        }
    }

    private fun applyTexts(v: RemoteViews, kind: WidgetKind, plan: WidgetLayoutPlan, p: WidgetPresentation, palette: WidgetPalette) {
        if (kind == WidgetKind.LYRIC) {
            applyLyric(v, plan, p, palette)
            if (p.isEmpty) return
        }
        val title = if (p.isEmpty) ctx.getString(R.string.app_widget_empty_title) else p.title
        val secondLine = when {
            p.isEmpty -> ctx.getString(R.string.app_widget_empty_hint)
            kind == WidgetKind.SQUARE || kind == WidgetKind.LYRIC -> p.artist
            else -> p.subtitle
        }
        v.setTextViewText(R.id.title, title.ifEmpty { BLANK_LINE })
        v.setTextViewTextSize(R.id.title, TypedValue.COMPLEX_UNIT_SP, plan.titleSp)
        // 缺歌手 / 专辑时留一行空白占位：行数只由尺寸决定，标题不因内容上下移动
        v.setTextViewText(R.id.subtitle, secondLine.ifEmpty { BLANK_LINE })
        // 方块空状态只留主句：提示行在 2 格宽里放不全，整块点按本就打开 App
        val showSecondLine = plan.showSubtitle && !(p.isEmpty && kind == WidgetKind.SQUARE)
        v.setViewVisibility(R.id.subtitle, if (showSecondLine) View.VISIBLE else View.GONE)
        if (kind == WidgetKind.STANDARD) {
            // 空状态没有控制行：内容整体纵向居中；有曲时上排顶对齐、余量放在两排之间
            v.setInt(R.id.content, "setGravity", if (p.isEmpty) Gravity.CENTER_VERTICAL else Gravity.TOP)
            v.setViewVisibility(R.id.row_gap, if (p.isEmpty) View.GONE else View.VISIBLE)
        }
        // 2×2 的压条是固定深色，文字色写死在布局里
        if (kind != WidgetKind.SQUARE) {
            textColor(v, R.id.title, palette.primary)
 
```

### Core Architecture Module: `android/app/src/main/java/fun/upup/musicfree/audio/AudioEngine.kt`
```
package `fun`.upup.musicfree.audio

import android.app.PendingIntent
import android.content.ComponentName
import android.content.Context
import android.content.Intent
import android.content.res.Configuration
import android.graphics.Bitmap
import android.graphics.Canvas
import android.media.AudioManager
import android.net.Uri
import android.os.Handler
import android.os.Looper
import android.os.PowerManager
import android.os.SystemClock
import androidx.annotation.OptIn
import androidx.core.content.ContextCompat
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.common.MediaMetadata
import androidx.media3.common.PlaybackException
import androidx.media3.common.PlaybackParameters
import androidx.media3.common.Player
import androidx.media3.common.util.BitmapLoader
import androidx.media3.common.util.UnstableApi
import androidx.media3.common.util.Util
import androidx.media3.database.StandaloneDatabaseProvider
import androidx.media3.datasource.DataSource
import androidx.media3.datasource.DataSourceBitmapLoader
import androidx.media3.datasource.DefaultDataSource
import androidx.media3.datasource.ResolvingDataSource
import androidx.media3.datasource.cache.LeastRecentlyUsedCacheEvictor
import androidx.media3.datasource.cache.SimpleCache
import androidx.media3.datasource.okhttp.OkHttpDataSource
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.exoplayer.dash.DashMediaSource
import androidx.media3.exoplayer.hls.HlsMediaSource
import androidx.media3.exoplayer.source.MediaSource
import androidx.media3.exoplayer.source.ProgressiveMediaSource
import androidx.media3.exoplayer.upstream.DefaultLoadErrorHandlingPolicy
import androidx.media3.exoplayer.upstream.LoadErrorHandlingPolicy
import androidx.media3.session.CacheBitmapLoader
import androidx.media3.session.MediaController
import androidx.media3.session.MediaLibraryService.MediaLibrarySession
import androidx.media3.session.SessionToken
import com.google.common.util.concurrent.Futures
import com.google.common.util.concurrent.ListenableFuture
import com.google.common.util.concurrent.MoreExecutors
import `fun`.upup.musicfree.MainActivity
import `fun`.upup.musicfree.R
import `fun`.upup.musicfree.appWidget.PlaybackWidgets
import `fun`.upup.musicfree.appWidget.TrackKey
import `fun`.upup.musicfree.appWidget.WidgetCommand
import `fun`.upup.musicfree.audio.fx.FxRenderersFactory
import java.io.File
import java.io.IOException
import java.security.MessageDigest
import java.util.Locale
import java.util.concurrent.CancellationException
import java.util.concurrent.ConcurrentHashMap
import java.util.concurrent.CountDownLatch
import java.util.concurrent.ExecutorService
import java.util.concurrent.Executors
import java.util.concurrent.TimeUnit
import java.util.concurrent.atomic.AtomicBoolean
import java.util.concurrent.atomic.AtomicInteger
import java.util.concurrent.atomic.AtomicReference
import okhttp3.OkHttpClient

internal class LatestOnlyMailbox<T> {
    data class Delivery<T>(val id: Int, val value: T)

    private var nextId = 0
    private var inFlight: Delivery<T>? = null
    private var pending: T? = null

    fun offer(value: T): Delivery<T>? {
        if (inFlight != null) {
            pending = value
            return null
        }
        return deliver(value)
    }

    fun acknowledge(id: Int): Delivery<T>? {
        if (inFlight?.id != id) return null
        inFlight = null
        val latest = pending ?: return null
        pending = null
        return deliver(latest)
    }

    fun reset() {
        inFlight = null
        pending = null
    }

    private fun deliver(value: T): Delivery<T> {
        nextId = if (nextId == Int.MAX_VALUE) 1 else nextId + 1
        return Delivery(nextId, value).also { inFlight = it }
    }
}

/** 进程级单例播放引擎：ExoPlayer + 媒体库会话，所有 player 操作在主线程。 */
@OptIn(UnstableApi::class)
object AudioEngine {

    /** 引擎向外（TurboModule）回传的事件。 */
    interface Listener {
        fun onStateChanged(state: String)
        fun onProgress(deliveryId: Int, positionSec: Double, durationSec: Double, bufferedSec: Double, slotId: Long)
        fun onError(item: SlotItem?, slot: String, code: String, message: String)
        /** 一首自然播完（AUTO 过渡）；ended=刚播完、promoted=引擎无缝晋升的新当前曲（队列到底为 null）。 */
        fun onAudioEnd(ended: SlotItem, promoted: SlotItem?)
        /** 某媒体项首次真正出声（按 slotId 去重，resume 不发）。 */
        fun onStarted(item: SlotItem)
        /** 从码流元数据里解出了当前项的内嵌封面并已落成缓存文件；只在该项没带 artwork 时发、每次 load 最多一次。 */
        fun onEmbeddedArtwork(item: SlotItem, uri: String)
        /** 请 JS 解析某槽音源；JS 解析完调 provideSource(requestId) 回填。 */
        fun onResolveSource(requestId: Int, item: SlotItem)
        /** 远程控制（通知/锁屏/蓝牙）：next/prev/stop 交 JS（队列 SoT 在 JS）；play/pause 为原生已执行的意图变化，供 JS 同步。 */
        fun onRemote(command: String)
        /** 通知栏自定义按钮被点击；原生不解释含义，由 JS 按当前状态决策。 */
        fun onCustomNotificationButton(button: String)
    }

    /** 槽的瘦身份 + 展示信息（对应 JS 的 AudioItem，完整 musicItem 留在 JS）。 */
    data class SlotItem(
        val platform: String,
        val id: String,
        /** 本次 load 的 occurrence 号（JS 分配、每次 setAudio/setNext 换新号）；原生不透明、只存并在事件回带；缺省 -1 */
        val slotId: Long,
        val cacheKey: String,
        val streamType: String?,
        val title: String?,
        val artist: String?,
        val album: String?,
        val artwork: String?,
        val duration: Double?,
        /** 是否从码流元数据提取内嵌封面回传 JS；本地歌为 false（其封面另有 TagLib 链路） */
        val extractEmbeddedArtwork: Boolean = true,
    )

    /** cacheByKey=false：实际资源与槽的 cacheKey 不精确对应，绕过字节缓存直连 */
    private data class ResolvedSource(val url: String, val headers: Map<String, String>, val cacheByKey: Boolean)

    private class PendingResolve(val cacheKey: String) {
        val latch = CountDownLatch(1)
        val completed = AtomicBoolean(false)
        @Volatile var result: ResolvedSource? = null
    }

    /** resolver 阶段真失败标记（拿不到源），归 E_RESOLVE。item=失败那次 load 的快照（含其 slotId），供 onError 精确归属、即使已不在 live 槽也不误写成当前曲。 */
    private class ResolveException(message: String, val item: SlotItem? = null) : IOException(message)

    /** resolver 因换源/取消/stale 而中止（非真失败），onPlayerError 遇到则忽略不上报。 */
    private class CancelledResolveException(message: String) : IOException(message)

    private val mainHandler = Handler(Looper.getMainLooper())
    private var player: ExoPlayer? = null
    private var mixWithOthers = false
    private var castActive = false
    private var session: MediaLibrarySession? = null

    /** resolver 在 loader 后台线程读，write 在主线程，需 volatile 保可见性。 */
    @Volatile private var listener: Listener? = null
    private var progressIntervalMs: Long = DEFAULT_PROGRESS_MS

    /** stop() 与自然到底都进 STATE_IDLE/ENDED，用它区分 idle(未加载) 与 stopped(停止)。 */
    private var stopped = false

    /** 当前 item 首次 READY 前为 true，用于区分 loading(首缓冲) 与 buffering(播放中卡顿)。 */
    private var loading = false

    /** 播放错误激活中，直到 setMediaUrl/play(prepare)/stop/reset 主动清除。 */
    private var errored = false

    /** 已发过 onStarted 的 slotId（一次 load 只发一次；resume 同 slotId 不重发；slotId 单调递增故无需 reset）。 */
    private var startedSlotId: Long = Long.MIN_VALUE
    /** 已回传过内嵌封面的 load occurrence：updateMeta 换 MediaItem 元数据会再触发 onMediaMetadataChanged，别重复发 */
    private var embeddedArtworkSlotId: Long = Long.MIN_VALUE

    /** 上次已发出的状态，去重避免同值重复 emit（一次 play 会触发多个回调）。 */
    private var lastState: String? = null

    /** 进度循环是否在跑；仅播放中 + 停播后的尾巴窗口内跑。 */
    private var ticking = false

    private data class ProgressSample(
        val positionSec: Double,
        val durationSec: Double,
        val bufferedSec: Double,
        val slotId: Long,
    )

    private val progressMailbox = LatestOnlyMailbox<ProgressSample>()

    /** 停播后再拖一段才停发进度的截止时刻（uptime）。 */
    private var tailUntilMs = 0L

    /**
     * 两槽的单一真相源（index0=curr，index1=next）；不可变 list + volatile 原子替换。
     * resolver 按 cacheKey 判有效——只要 cacheKey 还在某个槽里就算有效（同一首歌，不看 SlotItem 实例，
     * 故 updateMeta / 重复 set 同一首不会误取消在途解析）；换成别的歌或清空即作废。
     */
    @Volatile private var slots: List<SlotItem> = emptyList()

    /** 在途解析请求：requestId → 阻塞句柄。 */
    private val pending = ConcurrentHashMap<Int, PendingResolve>()
    private val requestSeq = AtomicInteger(0)

    /** appContext / OkHttp http 工厂 / 缓存单例 / 边下边播开关；缓存维护在后台线程。 */
    private var appContext: Context? = null
    private var httpFactory: DataSource.Factory? = null
    @Volatile private var simpleCache: SimpleCache? = null
    @Volatile private var cacheEnabled = false
    private val cacheExecutor: ExecutorService = Executors.newSingleThreadExecutor()
    private var cacheDatabaseProvider: StandaloneDatabaseProvider? = null
    private var legacyCachePurgeScheduled = false

    /**
     * 远程上/下一首的往返保活：暂停态 ExoPlayer 已放掉自己的唤醒锁，蓝牙按键分发也不持锁，
     * 「主线程 → JS → setAudio」途中 CPU 可能休眠。到达时持锁，靠超时自然释放（连按时后一次续期，
     * 不在 setAudio 出口手动放，免得放掉后一次往返仍需要的锁）；停止 / 清空 / 释放时提前放掉
     */
    private var remoteSkipWakeLock: PowerManager.WakeLock? = null

    val mediaSession: MediaLibrarySession?
        get() = session

    /**
     * 进程内 keep-alive controller：绑定 MusicFreeAudioService 钉住其生命周期。
     * MediaSessionService 是 bound service，无 controller 绑定则后台会被销毁；播放转前台时的自启意图会因落到新实例
     * (UID 不符) 被判 stale 而撤掉通知（暂停走普通 notify 不受影响 → 表现为「暂停有、播放没」）。
     * 由 setup() 的 ensureServiceBound 建、进程存活期持有；仅 onTaskRemoved 暂停态退出时主动解绑
     */
    private var keepAliveController: ListenableFuture<MediaController>? = null

    /** 主动解绑标记：置真时 onDisconnected 不自动重绑，区分意外断连（自愈重绑）与主动释放（退出） */
    private var keepAliveReleasing = false

    /** keep-alive controller 断连回调：清代际；非主动释放且引擎在世则重绑（EMUI 单杀 service 的自愈） */
    private val keepAliveControllerListener: MediaController.Listener = object : MediaController.Listener {
        override fun onDisconnected(controller: MediaController) {
            keepAliveController = null
            if (!keepAliveReleasing && player != null) ensureServiceBound()
        }
    }

    fun setListener(l: Listener?) = runOnMain {
        listener = l
      
```

### Core Architecture Module: `android/app/src/main/java/fun/upup/musicfree/audio/NativeAudioEngineModule.kt`
```
package `fun`.upup.musicfree.audio

import com.facebook.react.bridge.Arguments
import com.facebook.react.bridge.Promise
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.bridge.ReadableMap
import com.facebook.react.bridge.WritableMap
import com.facebook.react.module.annotations.ReactModule
import `fun`.upup.musicfree.audio.fx.AudioFx
import `fun`.upup.musicfree.audiofx.FxNative
import `fun`.upup.musicfree.specs.NativeAudioEngineSpec

/** NativeAudioEngineSpec 由 codegen 生成，首次 build 后才存在。命令委托 AudioEngine，事件转发到 JS。 */
@ReactModule(name = NativeAudioEngineModule.NAME)
class NativeAudioEngineModule(private val reactContext: ReactApplicationContext) :
    NativeAudioEngineSpec(reactContext), AudioEngine.Listener {

    override fun getEngineVersion(): String = "$ENGINE_NAME/$ENGINE_VERSION"

    override fun setup(options: ReadableMap, promise: Promise) {
        AudioEngine.setListener(this)
        AudioEngine.init(reactContext)
        AudioEngine.setMixWithOthers(
            options.hasKey("mixWithOthers") && options.getBoolean("mixWithOthers"),
        )
        if (options.hasKey("progressIntervalMs")) {
            val raw = options.getDouble("progressIntervalMs")
            if (raw.isFinite()) AudioEngine.setProgressIntervalMs(raw.toLong())
        }
        // 缓存配置（边下边播）
        val cacheEnabled = options.hasKey("cacheEnabled") && options.getBoolean("cacheEnabled")
        val maxCacheBytes =
            if (options.hasKey("maxCacheBytes")) options.getDouble("maxCacheBytes").toLong() else 0L
        AudioEngine.configureCache(cacheEnabled, maxCacheBytes)
        // 建进程内 keep-alive controller 绑定播放服务，钉住其生命周期
        // （避免后台被销毁 → 播放转前台时自启意图 stale → 通知被撤；见 AudioEngine.ensureServiceBound）
        AudioEngine.ensureServiceBound()
        promise.resolve(null)
    }

    override fun ackProgress(deliveryId: Double) {
        if (deliveryId.isFinite()) AudioEngine.acknowledgeProgress(deliveryId.toInt())
    }

    override fun provideSource(requestId: Double, source: ReadableMap?) {
        val id = requestId.toInt()
        try {
            if (source == null) {
                AudioEngine.provideSource(id, null, emptyMap())
                return
            }
            val url = source.getString("url")
            val headers = source.getMap("headers")?.let { readStringMap(it) } ?: emptyMap()
            val cacheByKey = !source.hasKey("cacheByKey") || source.isNull("cacheByKey") || source.getBoolean("cacheByKey")
            AudioEngine.provideSource(id, url, headers, cacheByKey)
        } catch (e: RuntimeException) {
            // malformed source(类型不对)收敛成一次正常解析失败，别让 native 异常 + loader 空等超时
            AudioEngine.provideSource(id, null, emptyMap())
        }
    }

    override fun setAudio(
        item: ReadableMap,
        autoPlay: Boolean,
        next: ReadableMap?,
        keepIntent: Boolean,
        promise: Promise,
    ) {
        val slot = toSlotItem(item)
        if (slot == null) {
            promise.reject(ERR_BAD_ITEM, "item requires platform + id")
            return
        }
        val nextSlot = if (next != null) {
            toSlotItem(next) ?: run {
                promise.reject(ERR_BAD_ITEM, "next requires platform + id")
                return
            }
        } else {
            null
        }
        if (!keepIntent) {
            AudioEngine.setAudio(slot, autoPlay, nextSlot)
            promise.resolve(null)
            return
        }
        // 沿用意图的重建要等主线程判定：原生已处于停止态时拒绝，JS 据此回滚并保持停止
        AudioEngine.setAudio(slot, autoPlay, nextSlot, true) { applied ->
            if (applied) promise.resolve(null) else promise.reject(ERR_STOPPED, "engine is stopped; rebuild skipped")
        }
    }

    override fun setNext(next: ReadableMap?, promise: Promise) {
        if (next == null) {
            AudioEngine.setNext(null) // 显式清空 next
            promise.resolve(null)
            return
        }
        val slot = toSlotItem(next)
        if (slot == null) {
            promise.reject(ERR_BAD_ITEM, "next requires platform + id")
            return
        }
        AudioEngine.setNext(slot)
        promise.resolve(null)
    }

    override fun play(promise: Promise) {
        AudioEngine.play()
        promise.resolve(null)
    }

    override fun pause(promise: Promise) {
        AudioEngine.pause()
        promise.resolve(null)
    }

    override fun stop(promise: Promise) {
        AudioEngine.stop()
        promise.resolve(null)
    }

    override fun seekTo(seconds: Double, promise: Promise) {
        AudioEngine.seekTo(seconds)
        promise.resolve(null)
    }

    override fun setRate(rate: Double, promise: Promise) {
        AudioEngine.setRate(rate.toFloat())
        promise.resolve(null)
    }

    override fun getRate(promise: Promise) {
        AudioEngine.getRate { promise.resolve(it.toDouble()) }
    }

    override fun setVolume(volume: Double, promise: Promise) {
        AudioEngine.setVolume(volume.toFloat())
        promise.resolve(null)
    }

    override fun setMixWithOthers(enabled: Boolean) {
        AudioEngine.setMixWithOthers(enabled)
    }

    override fun getProgress(promise: Promise) {
        AudioEngine.getProgress { pos, dur, buf ->
            val m = Arguments.createMap()
            m.putDouble("position", pos)
            m.putDouble("duration", dur)
            m.putDouble("buffered", buf)
            promise.resolve(m)
        }
    }

    override fun getState(promise: Promise) {
        AudioEngine.getState { promise.resolve(it) }
    }

    override fun getPlayWhenReady(promise: Promise) {
        AudioEngine.getPlayWhenReady { promise.resolve(it) }
    }

    override fun updateMeta(item: ReadableMap, promise: Promise) {
        // 只更新展示信息；platform+id 是身份，仅当与当前曲一致才应用(防竞态：为已切走的旧曲发的更新贴错到新曲)
        AudioEngine.updateMeta(
            item.getString("platform"),
            item.getString("id"),
            item.getString("title"),
            item.getString("artist"),
            item.getString("artwork"),
        )
        promise.resolve(null)
    }

    override fun reset(promise: Promise) {
        AudioEngine.reset()
        promise.resolve(null)
    }

    /** 缺省的字段=该按钮不显示；state/title 缺失视为不显示（原生不猜默认值）。 */
    override fun setCustomNotificationButtons(buttons: ReadableMap) {
        val specs = listOf(
            CustomNotificationButtons.BUTTON_FAVORITE,
            CustomNotificationButtons.BUTTON_LYRIC,
        ).mapNotNull { button ->
            val m = buttons.getMap(button) ?: return@mapNotNull null
            val state = m.getString("state") ?: return@mapNotNull null
            val title = m.getString("title") ?: return@mapNotNull null
            CustomNotificationButtons.Spec(button, state, title)
        }
        AudioEngine.setCustomNotificationButtons(specs)
    }

    override fun getCacheSize(promise: Promise) {
        AudioEngine.getCacheSize { promise.resolve(it) }
    }

    override fun clearCache(promise: Promise) {
        AudioEngine.clearCache { promise.resolve(null) }
    }

    override fun removeCache(item: ReadableMap, promise: Promise) {
        val slot = toSlotItem(item)
        if (slot == null) {
            promise.reject(ERR_BAD_ITEM, "item requires platform + id")
            return
        }
        AudioEngine.removeCache(slot.cacheKey) { promise.resolve(null) }
    }

    override fun fxSetChain(chainJson: String, promise: Promise) {
        if (!AudioFx.available) {
            promise.reject(ERR_FX_UNAVAILABLE, "audio effect library unavailable")
            return
        }
        AudioFx.setChain(chainJson) { error ->
            when (error) {
                null -> promise.resolve(null)
                FxNative.UNLICENSED -> promise.reject(ERR_FX_UNLICENSED, "unofficial package: audio effects disabled")
                else -> promise.reject(ERR_FX_CHAIN, error)
            }
        }
    }

    override fun fxSetParam(nodeId: String, param: String, value: Double) {
        AudioFx.setParam(nodeId, param, value)
    }

    override fun fxGetBuiltins(promise: Promise) {
        if (!AudioFx.available) {
            promise.reject(ERR_FX_UNAVAILABLE, "audio effect library unavailable")
            return
        }
        AudioFx.getBuiltins { json, error ->
            when {
                json != null -> promise.resolve(json)
                error == FxNative.UNLICENSED -> promise.reject(ERR_FX_UNLICENSED, "unofficial package: audio effects disabled")
                else -> promise.reject(ERR_FX_BUILTINS, error)
            }
        }
    }

    override fun fxGetStats(promise: Promise) {
        val s = AudioFx.takeStats()
        val m = Arguments.createMap()
        m.putBoolean("active", s.active)
        m.putInt("sampleRate", s.sampleRate)
        m.putInt("channels", s.channels)
        m.putDouble("framesProcessed", s.framesProcessed.toDouble())
        m.putDouble("inputPeak", s.inputPeak)
        m.putDouble("outputPeak", s.outputPeak)
        m.putDouble("inputRms", s.inputRms)
        m.putDouble("outputRms", s.outputRms)
        promise.resolve(m)
    }

    override fun onStateChanged(state: String) {
        val m = Arguments.createMap()
        m.putString("state", state)
        emitOnStateChange(m)
    }

    override fun onProgress(deliveryId: Int, positionSec: Double, durationSec: Double, bufferedSec: Double, slotId: Long) {
        val m = Arguments.createMap()
        m.putDouble("deliveryId", deliveryId.toDouble())
        m.putDouble("position", positionSec)
        m.putDouble("duration", durationSec)
        m.putDouble("buffered", bufferedSec)
        m.putDouble("slotId", slotId.toDouble())
        emitOnProgress(m)
    }

    override fun onError(item: AudioEngine.SlotItem?, slot: String, code: String, message: String) {
        val m = Arguments.createMap()
        item?.let { m.putMap("item", slotItemToMap(it)) }
        m.putString("slot", slot)
        m.putString("code", code)
        m.putSt
```

### Core Architecture Module: `android/app/src/main/java/fun/upup/musicfree/audio/fx/FxRenderersFactory.kt`
```
package `fun`.upup.musicfree.audio.fx

import android.content.Context
import android.os.Handler
import androidx.annotation.OptIn
import androidx.media3.common.Format
import androidx.media3.common.MimeTypes
import androidx.media3.common.util.UnstableApi
import androidx.media3.exoplayer.DefaultRenderersFactory
import androidx.media3.exoplayer.Renderer
import androidx.media3.exoplayer.audio.AudioRendererEventListener
import androidx.media3.exoplayer.audio.AudioSink
import androidx.media3.exoplayer.audio.DefaultAudioSink
import androidx.media3.exoplayer.audio.ForwardingAudioSink
import androidx.media3.exoplayer.audio.MediaCodecAudioRenderer
import androidx.media3.exoplayer.mediacodec.MediaCodecSelector
import `fun`.upup.musicfree.audio.output.AudioOutputSwitch

/**
 * 在默认 AudioSink 的处理链里插入音效处理器；其余参数与 DefaultRenderersFactory 默认实现一致
 * float 输出必须保持关闭（默认即关闭）：Media3 1.10.1 中 float 输出 + 高精度输入会跳过整条自定义处理链
 * 外面再包一层 [FxAttachTrackingSink]：处理器在直通 / 卸载（空管线）时收不到任何回调，接入标记由 sink 清除
 * 音频解码 renderer 不接系统响度控制（LoudnessCodecController）：Media3 在 API 35+ 默认接入，部分机型切歌释放解码器时
 * 平台 removeMediaCodec 抛 IllegalArgumentException，播放线程报错停下且解码器泄漏（#763）；音量由自己的响度补偿负责
 */
@OptIn(UnstableApi::class)
internal class FxRenderersFactory(context: Context) : DefaultRenderersFactory(context) {
    override fun buildAudioSink(
        context: Context,
        enableFloatOutput: Boolean,
        enableAudioOutputPlaybackParams: Boolean,
    ): AudioSink {
        val builder = DefaultAudioSink.Builder(context)
            .setEnableFloatOutput(enableFloatOutput)
            .setEnableAudioOutputPlaybackParameters(enableAudioOutputPlaybackParams)
        // 原生音效库缺失时不挂处理器，sink 与默认实现完全一致
        AudioFx.newProcessor()?.let { builder.setAudioProcessors(arrayOf(it)) }
        return FxAttachTrackingSink(builder.build().also(AudioOutputSwitch::attach))
    }

    override fun buildAudioRenderers(
        context: Context,
        extensionRendererMode: Int,
        mediaCodecSelector: MediaCodecSelector,
        enableDecoderFallback: Boolean,
        audioSink: AudioSink,
        eventHandler: Handler,
        eventListener: AudioRendererEventListener,
        out: ArrayList<Renderer>,
    ) {
        super.buildAudioRenderers(
            context, extensionRendererMode, mediaCodecSelector, enableDecoderFallback,
            audioSink, eventHandler, eventListener, out,
        )
        // 默认实现只放一个 MediaCodecAudioRenderer（扩展 renderer 按反射另插），原位换成不带响度控制器的同参实例
        val index = out.indexOfFirst { it is MediaCodecAudioRenderer }
        if (index < 0) return
        out[index] = MediaCodecAudioRenderer(
            context, codecAdapterFactory, mediaCodecSelector, enableDecoderFallback,
            eventHandler, eventListener, audioSink, /* loudnessCodecController = */ null,
        )
    }
}

/** 非 PCM 输入（直通 / 卸载走空处理管线）或 sink 释放时清除接入标记；PCM 的接入由处理器在 flush 时置位 */
@OptIn(UnstableApi::class)
private class FxAttachTrackingSink(sink: AudioSink) : ForwardingAudioSink(sink) {
    override fun configure(inputFormat: Format, specifiedBufferSize: Int, outputChannels: IntArray?) {
        if (inputFormat.sampleMimeType != MimeTypes.AUDIO_RAW) AudioFx.pipelineAttached = false
        super.configure(inputFormat, specifiedBufferSize, outputChannels)
    }

    override fun release() {
        AudioFx.pipelineAttached = false
        super.release()
    }
}

```

### Core Architecture Module: `android/app/src/main/java/fun/upup/musicfree/download/DownloadEngine.kt`
```
package `fun`.upup.musicfree.download

import android.content.Context
import android.media.MediaScannerConnection
import android.os.SystemClock
import android.system.ErrnoException
import android.system.Os
import android.system.OsConstants
import `fun`.upup.musicfree.audiotags.AudioTagStore
import `fun`.upup.musicfree.audiotags.CoverEdit
import `fun`.upup.musicfree.audiotags.TagStatus
import `fun`.upup.musicfree.audiotags.TagWritePatch
import java.io.EOFException
import java.io.File
import java.io.IOException
import java.io.InterruptedIOException
import java.io.RandomAccessFile
import java.net.ConnectException
import java.net.ProtocolException
import java.net.SocketException
import java.net.UnknownHostException
import java.util.concurrent.ConcurrentHashMap
import java.util.concurrent.Executors
import java.util.concurrent.Semaphore
import java.util.concurrent.TimeUnit
import java.util.concurrent.atomic.AtomicBoolean
import java.util.concurrent.atomic.AtomicReference
import javax.net.ssl.SSLException
import javax.net.ssl.SSLHandshakeException
import javax.net.ssl.SSLPeerUnverifiedException
import okhttp3.Call
import okhttp3.OkHttpClient
import okhttp3.Request

/**
 * 自研下载引擎（进程级单例）
 *
 * OkHttp 将响应流写入 `.part`，已有分片则按 Range 续传，完成后按冲突策略发布：fail 遇到占用即报 targetExists，overwrite 原子替换，rename 自增后缀避让
 * 并发由 JS 控制，原生以固定线程池和有界容量作为安全兜底
 *
 * 每个任务登记持有一个原子 [Phase]：正常流程为 `Active → Finalizing → Done`；暂停流程为 `Active → Pausing →（worker 退出后）Paused`，恢复为 `Paused → Active`
 * `Pausing` 表示已请求暂停但 worker 尚未退出；`Paused` 表示 worker 已退出且任务静止，只有进入 `Paused` 后才允许 resume，避免新旧 worker 并发写同一 `.part`
 * `Outcome` 是终态 payload，与状态一次 CAS 写入 `Done(outcome)`，无「结束但结果未定」空窗
 * 文件清理、注销、容量归还与唯一终态事件都在 [finishTerminal]（由 `terminated` 守卫保证只执行一次），emit 在清理之后，确保 JS 收到终态时 taskId 与路径已释放
 * 资源分层：容量 permit、`reservedPaths` 与 active 登记随任务存活，仅在终态释放；前台服务名额由 worker 的 `releaseFgs` 单独管理，worker 运行时占用，暂停释放、恢复重获
 * 事件经 Listener 回传 module，再转为 emitOnXxx；emit 异常与传输终态严格隔离
 *
 * 已实现：传输、Range 续传（含起点与完整性校验）、暂停 / 恢复、节流进度、容器嗅探、按冲突策略发布（fail 报 targetExists、overwrite 原子替换、rename 自增后缀避让）、内嵌 tag（复用 audiotags 的 TagLib 写入引擎）、取消、前台服务保活和有界容量
 * 未实现：`.part.meta`、If-Range（续传无法确认服务端资源未变）、活动任务跨进程重连（进程重启后由 JS 把失联任务退回排队，重新 start 时按已有 `.part` 长度续传）
 */
object DownloadEngine {

    /** 引擎回传给 module 的事件；module 负责转成 emitOnXxx */
    interface Listener {
        fun onBegin(taskId: String, attemptId: Int, disposition: String, totalBytes: Long)
        fun onProgress(taskId: String, attemptId: Int, downloadedBytes: Long, totalBytes: Long)
        fun onFinalizing(taskId: String, attemptId: Int)
        fun onComplete(
            taskId: String, attemptId: Int, contentKey: String,
            path: String, extension: String, sizeBytes: Long, taggedOk: Boolean,
        )
        fun onError(
            taskId: String, attemptId: Int, code: String, phase: String,
            httpStatus: Int, retryable: Boolean, partialRetained: Boolean, message: String,
        )
        fun onCanceled(taskId: String, attemptId: Int)
        /** 原生自主暂停（前台服务超时）；JS 主动 pause 不经此回调 */
        fun onPaused(taskId: String, attemptId: Int)
    }

    /** start 超出原生硬容量时抛出，由 module 映射为 `capacity` reject */
    class CapacityException : RuntimeException()

    /** 同 taskId、同 `.part` 路径或同最终文件名已在下载中，由 module 映射为 `invalidRequest` reject */
    class AlreadyActiveException : RuntimeException()

    /** 前台服务启动被系统限制时抛出，由 module 映射为 `systemLimit` reject */
    class ForegroundStartException(cause: Throwable) : RuntimeException(cause)

    /** 下载完成后写入的 tag；fields 原样包含标准字段和自定义 key MF_MUSICITEM（JS 已脱敏），封面按 URL 拉取 */
    class DownloadTags(
        val fields: Map<String, List<String>>,
        val coverUrl: String?,
        val coverHeaders: Map<String, String>,
    )

    /** 最终文件名已被磁盘文件占用时的处置：fail 报 targetExists，overwrite 原子替换，rename 自增后缀避让 */
    enum class ConflictStrategy { FAIL, OVERWRITE, RENAME }

    /** attempt 的单个原子相位；`Done` 原子携带终态 payload，杜绝状态与结果分离的空窗 */
    private sealed interface Phase {
        object Active : Phase
        /** 已请求暂停，但 worker 尚未退出；此时禁止 resume */
        object Pausing : Phase
        /** worker 已退出且任务静止；仅此相位允许 resume */
        object Paused : Phase
        object Finalizing : Phase
        data class Done(val outcome: Outcome) : Phase
    }

    /** 终态 payload：与状态通过一次 CAS 一并写入 `Done(outcome)`，收尾后发出对应事件 */
    private sealed interface Outcome {
        data class Completed(val path: String, val ext: String, val size: Long, val taggedOk: Boolean) : Outcome
        data class Failed(
            val code: String, val phase: String, val httpStatus: Int,
            val retryable: Boolean, val partialRetained: Boolean, val message: String,
        ) : Outcome
        object Canceled : Outcome
    }

    /** 错误分类结果：错误码与是否可重试，按操作边界判定，不由调用方从 code 推测 */
    private data class ErrorClass(val code: String, val retryable: Boolean)

    /** Content-Range 解析结果（total 为 `*` 时未知） */
    private data class ContentRange(val start: Long, val end: Long, val total: Long?)

    private enum class MoveResult { SUCCESS, TARGET_EXISTS }

    /** 传输并发硬上限（安全网；业务并发由 JS 控制，只 start ≤ basic.maxDownload） */
    private const val MAX_CONCURRENT = 6

    /** 原生同时跟踪的 attempt 硬容量；超出以 capacity 拒绝，防止 JS 失控堆积 */
    private const val MAX_ACTIVE = 64

    private const val BUFFER_SIZE = 64 * 1024

    /** 封面响应的读取上限为 2 MiB；超限、空响应或读取失败时跳过封面，音频文件仍可完成发布 */
    private const val COVER_MAX_BYTES = 2L * 1024 * 1024

    /** rename 候选后缀的最大序号（基名加 (1)…(MAX_RENAME_SUFFIX)）；全部占用时以 targetExists 失败，避免无限探测 */
    private const val MAX_RENAME_SUFFIX = 9999

    /** `.part` 临时文件后缀；start 构造与 cleanupOrphans 反解 stagingKey 共用，防止两处漂移 */
    private const val PART_SUFFIX = ".part"

    /** 本应用 `.part` 的文件名形态：stagingKey = SHA256 hex（64 位小写）+ 后缀 */
    private val OUR_PART_NAME = Regex("^[0-9a-f]{64}\\.part$")

    /** 调用方不得覆盖的引擎自有 header；剥离 Range 与 Accept-Encoding，避免写入偏移错误 */
    private val ENGINE_OWNED_HEADERS = setOf("range", "accept-encoding")

    private val client = OkHttpClient.Builder()
        .connectTimeout(15, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .retryOnConnectionFailure(true)
        .build()
    private val pool = Executors.newFixedThreadPool(MAX_CONCURRENT)
    private val active = ConcurrentHashMap<String, DownloadTask>()

    /** 已占用路径 key（`.part` 物理路径或不含扩展名的最终名）→ 持有该占用的 attempt；按 attempt 引用删除，避免同 taskId 的 ABA 误删 */
    private val reservedPaths = ConcurrentHashMap<String, DownloadTask>()

    /** 有界容量许可；副作用前 tryAcquire，收尾时 release 一次 */
    private val capacity = Semaphore(MAX_ACTIVE)

    /** 前台服务保活：liveWorkers 计数与 start/stop 都在 fgsLock 下，杜绝交错 */
    private val fgsLock = Any()
    private var liveWorkers = 0
    /** 已发出启动命令且未发出停止命令；与 liveWorkers 分离，因为服务超时会在 worker 尚未退出时就停止服务，此后新 worker 必须重启服务而非搭便车 */
    private var serviceRunning = false

    @Volatile private var appContext: Context? = null
    @Volatile private var receiptStore: ReceiptStore? = null
    @Volatile private var progressIntervalMs = 1000L
    private val listenerRef = AtomicReference<Listener?>(null)

    /** 下载任务的运行态；跨多次 attempt 代次存活（每次 resume 更新 attemptId / url / headers） */
    private class DownloadTask(
        val taskId: String,
        /** 当前 worker 代次；resume 时严格递增，并与事件一起读取 */
        @Volatile var attemptId: Int,
        val contentKey: String,
        /** resume 更新的请求地址；worker 读取时必须可见 */
        @Volatile var url: String,
        /** resume 更新的请求 headers；worker 读取时必须可见 */
        @Volatile var headers: Map<String, String>,
        val destDir: String,
        val stagingKey: String,
        val finalName: String,
        val partFile: File,
        val partKey: String,
        val nameKey: String,
        val tags: DownloadTags?,
        val conflictStrategy: ConflictStrategy,
    ) {
        val phase = AtomicReference<Phase>(Phase.Active)
        /** 终态收尾守卫：cancel-paused 与 worker finally 可能同时收尾，CAS 赢家唯一执行 */
        val terminated = AtomicBoolean(false)
        @Volatile var call: Call? = null
        @Volatile var downloaded = 0L
        @Volatile var total = -1L
        @Volatile var lastEmitMs = 0L
        /** rename 发布时实际占用的最终路径 key，供收尾释放；其余策略沿用 start 预占的 nameKey */
        @Volatile var committedNameKey: String? = null
    }

    /** getActiveTasks 的快照行（替代位置数组，字段随契约变更有编译期保护） */
    data class ActiveSnapshot(
        val taskId: String,
        val attemptId: Int,
        val state: String,
        val downloadedBytes: Long,
        val totalBytes: Long,
    )

    fun init(context: Context) {
        val app = context.applicationContext
        if (appContext == null) appContext = app
        if (receiptStore == null) receiptStore = ReceiptStore(app)
        MusicFreeDownloadService.ensureChannel(app)
    }

    fun setListener(listener: Listener) {
        listenerRef.set(listener)
    }

    /** 仅当当前 listener 仍是该实例时清除（热重载后新 listener 不被旧 module 误清） */
    fun clearListener(listener: Listener) {
        listenerRef.compareAndSet(listener, null)
    }

    fun setProgressIntervalMs(ms: Long) {
        if (ms in 250..10_000) progressIntervalMs = ms
    }

    /** 当前活动尝试快照 */
    fun snapshotActive(): List<ActiveSnapshot> = active.values.mapNotNull { a ->
        val label = when (a.phase.get()) {
            Phase.Active -> "downloading"
            // pausing 与 paused 必须分开：前者 worker 还在跑（仍占传输名额、仍会发事件），
            // 后者才是静止可续的。两者合并上报会让 JS 把还在跑的任务当成已停，丢掉它后续的事件
            Phase.Pausing -> "pausing"
            Phase.Paused -> "paused"
            Phase.Finalizing -> "finalizing"
            else -> return@mapNotNull null
        }
        ActiveSnapshot(a.taskId, a.attemptId, label, a.downloaded, a.total)
    }

    /** 未入账的完成回执（App 重连时 JS 重放入账） */
    fun unackedReceipts(): List<ReceiptStore.Receipt> = receiptStore?.list().orEmpty()

    /** JS 入账后清除对应回执 */
    fun ackCompletion(taskId: String) {
        receiptStore?.remove(taskId)
    }

    /**
     * 清理 downloadRoot 下的孤儿 `.part`：文件名形态是我们自己的、去 PART_SUFFIX 得到的
     * stagingKey 又不在存活集合中，才删
     * 完成回执存在 app 私有 filesDir（见 ReceiptStore）、有 ackCompletion 独立生命周期，
     * 本来就不在这个目录下，不会被误删
     *
     
```

### Core Architecture Module: `android/app/src/main/java/fun/upup/musicfree/download/NativeDownloadEngineModule.kt`
```
package `fun`.upup.musicfree.download

import com.facebook.react.bridge.Arguments
import com.facebook.react.bridge.Promise
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.bridge.ReadableArray
import com.facebook.react.bridge.ReadableMap
import com.facebook.react.module.annotations.ReactModule
import `fun`.upup.musicfree.specs.NativeDownloadEngineSpec
import java.io.File
import java.util.concurrent.ExecutorService
import java.util.concurrent.Executors
import okhttp3.HttpUrl.Companion.toHttpUrlOrNull

/**
 * 下载引擎 TurboModule：将命令委托给 DownloadEngine，并把 Listener 事件转为 emitOnXxx 回传 JS
 * NativeDownloadEngineSpec 由 codegen 生成
 */
@ReactModule(name = NativeDownloadEngineModule.NAME)
class NativeDownloadEngineModule(private val reactContext: ReactApplicationContext) :
    NativeDownloadEngineSpec(reactContext), DownloadEngine.Listener {

    /** 维护类磁盘操作（孤儿清理）的后台单线程；避免在桥线程做目录扫描 / 删除阻塞 JS */
    private val maintenanceExecutor: ExecutorService = Executors.newSingleThreadExecutor()

    override fun getName(): String = NAME

    override fun setup(options: ReadableMap, promise: Promise) {
        DownloadEngine.init(reactContext)
        DownloadEngine.setListener(this)
        if (options.hasKey("progressIntervalMs")) {
            val raw = options.getDouble("progressIntervalMs")
            if (raw.isFinite()) DownloadEngine.setProgressIntervalMs(raw.toLong())
        }
        promise.resolve(null)
    }

    override fun invalidate() {
        // 仅清自身，避免热重载后覆盖新实例注册的 listener
        DownloadEngine.clearListener(this)
        maintenanceExecutor.shutdown()
        super.invalidate()
    }

    override fun start(request: ReadableMap, promise: Promise) {
        try {
            val taskId = request.getString("taskId")
            val contentKey = request.getString("contentKey")
            val url = request.getString("url")
            val destDir = request.getString("destDir")
            val stagingKey = request.getString("stagingKey")
            val finalName = request.getString("finalName")
            if (taskId.isNullOrEmpty() || contentKey.isNullOrEmpty() || url.isNullOrEmpty() ||
                destDir.isNullOrEmpty() || stagingKey.isNullOrEmpty() || finalName.isNullOrEmpty()
            ) {
                return promise.reject("invalidRequest", "missing required field")
            }
            if (!request.hasKey("attemptId")) return promise.reject("invalidRequest", "attemptId required")
            // getInt 实为 Double.toInt() 会静默截断 → 用 getDouble 严格校验有限、整数、非负、在 Int 范围
            val attemptIdRaw = request.getDouble("attemptId")
            if (!attemptIdRaw.isFinite() || attemptIdRaw < 0.0 ||
                attemptIdRaw > Int.MAX_VALUE.toDouble() || attemptIdRaw != kotlin.math.floor(attemptIdRaw)
            ) {
                return promise.reject("invalidRequest", "attemptId must be a non-negative integer")
            }
            val attemptId = attemptIdRaw.toInt()
            if (url.toHttpUrlOrNull() == null) return promise.reject("invalidRequest", "url must be a valid http(s) url")
            if (!File(destDir).isAbsolute) return promise.reject("invalidRequest", "destDir must be absolute")
            if (!isSafeName(taskId) || !isSafeName(stagingKey) || !isSafeName(finalName)) {
                return promise.reject("invalidRequest", "unsafe file name")
            }
            val headers = request.getMap("headers")?.let { readStringMap(it) } ?: emptyMap()
            val tags = parseTags(request.getMap("tags"))
            val conflictStrategy = parseConflictStrategy(request.getString("conflictStrategy"))

            val existingBytes = DownloadEngine.start(
                taskId, attemptId, contentKey, url, headers, destDir, stagingKey, finalName, tags, conflictStrategy,
            )
            promise.resolve(
                Arguments.createMap().apply {
                    putString("taskId", taskId)
                    putInt("attemptId", attemptId)
                    putDouble("existingBytes", existingBytes.toDouble())
                },
            )
        } catch (e: DownloadEngine.AlreadyActiveException) {
            promise.reject("invalidRequest", "task already active")
        } catch (e: DownloadEngine.CapacityException) {
            promise.reject("capacity", "too many active downloads")
        } catch (e: DownloadEngine.ForegroundStartException) {
            promise.reject("systemLimit", "cannot start foreground service in background")
        } catch (e: RuntimeException) {
            promise.reject("invalidRequest", e.message ?: "bad request")
        }
    }

    /** 将暂停请求委托给引擎；暂停完成由引擎状态与事件异步确认 */
    override fun pause(taskId: String, promise: Promise) {
        DownloadEngine.pause(taskId)
        promise.resolve(null)
    }

    override fun cancel(taskId: String, promise: Promise) {
        DownloadEngine.cancel(taskId)
        promise.resolve(null)
    }

    override fun getActiveTasks(promise: Promise) {
        val arr = Arguments.createArray()
        for (row in DownloadEngine.snapshotActive()) {
            arr.pushMap(Arguments.createMap().apply {
                putString("taskId", row.taskId)
                putInt("attemptId", row.attemptId)
                putString("state", row.state)
                putDouble("downloadedBytes", row.downloadedBytes.toDouble())
                putDouble("totalBytes", row.totalBytes.toDouble())
            })
        }
        promise.resolve(arr)
    }

    override fun getUnackedCompletions(promise: Promise) {
        val arr = Arguments.createArray()
        for (r in DownloadEngine.unackedReceipts()) {
            arr.pushMap(Arguments.createMap().apply {
                putString("taskId", r.taskId)
                putString("contentKey", r.contentKey)
                putString("path", r.path)
                putString("extension", r.extension)
                putDouble("sizeBytes", r.sizeBytes.toDouble())
                putBoolean("taggedOk", r.taggedOk)
            })
        }
        promise.resolve(arr)
    }

    override fun ackCompletion(taskId: String) {
        DownloadEngine.ackCompletion(taskId)
    }

    override fun setNotificationContext(context: ReadableMap) {
        // A4：处理聚合通知计数和本地化文案；native 不持有译文
    }

    override fun cleanupOrphans(downloadRoot: String, liveStagingKeys: ReadableArray, promise: Promise) {
        if (!File(downloadRoot).isAbsolute) {
            return promise.reject("invalidRequest", "downloadRoot must be absolute")
        }
        // 在桥线程读出 ReadableArray（跨线程访问不安全），再把目录扫描 / 删除丢后台单线程，避免阻塞 JS
        val keys = HashSet<String>(liveStagingKeys.size())
        for (i in 0 until liveStagingKeys.size()) {
            liveStagingKeys.getString(i)?.let { keys.add(it) }
        }
        maintenanceExecutor.execute {
            val unresolved = try {
                DownloadEngine.cleanupOrphans(downloadRoot, keys)
            } catch (_: Throwable) {
                // 整趟没跑成：按「一条都没清掉」回报，调用方自己决定要不要信这个目录
                1
            }
            promise.resolve(unresolved.toDouble())
        }
    }

    // —— 将 DownloadEngine.Listener 事件转发为 JS 事件 ——

    override fun onBegin(taskId: String, attemptId: Int, disposition: String, totalBytes: Long) {
        emitOnBegin(Arguments.createMap().apply {
            putString("taskId", taskId)
            putInt("attemptId", attemptId)
            putString("disposition", disposition)
            putDouble("totalBytes", totalBytes.toDouble())
        })
    }

    override fun onProgress(taskId: String, attemptId: Int, downloadedBytes: Long, totalBytes: Long) {
        emitOnProgress(Arguments.createMap().apply {
            putString("taskId", taskId)
            putInt("attemptId", attemptId)
            putDouble("downloadedBytes", downloadedBytes.toDouble())
            putDouble("totalBytes", totalBytes.toDouble())
        })
    }

    override fun onFinalizing(taskId: String, attemptId: Int) {
        emitOnFinalizing(Arguments.createMap().apply {
            putString("taskId", taskId)
            putInt("attemptId", attemptId)
        })
    }

    override fun onComplete(
        taskId: String, attemptId: Int, contentKey: String,
        path: String, extension: String, sizeBytes: Long, taggedOk: Boolean,
    ) {
        emitOnComplete(Arguments.createMap().apply {
            putString("taskId", taskId)
            putInt("attemptId", attemptId)
            putString("contentKey", contentKey)
            putString("path", path)
            putString("extension", extension)
            putDouble("sizeBytes", sizeBytes.toDouble())
            putBoolean("taggedOk", taggedOk)
        })
    }

    override fun onError(
        taskId: String, attemptId: Int, code: String, phase: String,
        httpStatus: Int, retryable: Boolean, partialRetained: Boolean, message: String,
    ) {
        emitOnError(Arguments.createMap().apply {
            putString("taskId", taskId)
            putInt("attemptId", attemptId)
            putString("code", code)
            putString("phase", phase)
            putInt("httpStatus", httpStatus)
            putBoolean("retryable", retryable)
            putBoolean("partialRetained", partialRetained)
            putString("message", message)
        })
    }

    override fun onCanceled(taskId: String, attemptId: Int) {
        emitOnCanceled(Arguments.createMap().apply {
            putString("taskId", taskId)
            putInt("attemptId", attemptId)
        })
    }

    override fun onPaused(taskId: String, attemptId: Int) {
        emitOnPaused(Arguments.createMap().apply {
            putString("taskId", taskId)
            putInt("attemptId", attemptId)
        })
    }

    private fun readStringMap(map: ReadableMap): Map<String, String> {
        val out = HashMap<String, String>()
        val it = map.keySetIterator()
        while (it.hasNextKey()) {
            val key = it.nextKey()
            // header 值必须是字符串；非字符串直接拒绝，不静默丢弃
          
```

### Core Architecture Module: `cpp/taglib-engine/TagEngine.cpp`
```
#include "TagEngine.h"

#include <audioproperties.h>
#include <fileref.h>
#include <tbytevector.h>
#include <tfilestream.h>
#include <tlist.h>
#include <tpropertymap.h>
#include <tstring.h>
#include <tstringlist.h>
#include <tvariant.h>

#include <limits>

#ifdef _WIN32
#include <io.h>
#else
#include <unistd.h>
#endif

namespace musicfree::tags {

namespace {

void closeFd(int fd) {
#ifdef _WIN32
    _close(fd);
#else
    ::close(fd);
#endif
}

// fd RAII 兜底：FileStream 成功接管前若提前返回/抛异常则关闭 fd 防泄漏；
// 接管成功后调 release()，此后由 ~FileStream fclose 关闭
class FdGuard {
public:
    explicit FdGuard(int fd) : fd_(fd) {}
    ~FdGuard() {
        if (fd_ >= 0) {
            closeFd(fd_);
        }
    }
    void release() { fd_ = -1; }
    FdGuard(const FdGuard&) = delete;
    FdGuard& operator=(const FdGuard&) = delete;

private:
    int fd_;
};

std::string toUtf8(const TagLib::String& s) {
    return s.to8Bit(true);
}

TagLib::String fromUtf8(const std::string& s) {
    return TagLib::String(s, TagLib::String::UTF8);
}

// 拷出封面数据；无有效 data（缺 key / 空字节）返回 false
bool fillCover(const TagLib::VariantMap& pic, Cover& out) {
    const auto it = pic.find("data");
    if (it == pic.end()) {
        return false;
    }
    const TagLib::ByteVector data = it->second.toByteVector();
    if (data.isEmpty()) {
        return false;
    }
    out.data.assign(data.data(), data.data() + data.size());
    out.mime = toUtf8(pic.value("mimeType").toString());
    out.description = toUtf8(pic.value("description").toString());
    return true;
}

}  // namespace

ReadResult readTags(int fd) {
    ReadResult r;
    FdGuard guard(fd);
    TagLib::FileStream stream(fd, /*openReadOnly*/ true);
    if (!stream.isOpen()) {
        r.err = ErrorCode::NotOpen;
        return r;
    }
    guard.release();
    TagLib::FileRef f(&stream);  // readAudioProperties 默认 true
    if (f.isNull()) {
        r.err = ErrorCode::Unsupported;
        return r;
    }
    const TagLib::PropertyMap props = f.properties();
    for (const auto& kv : props) {
        std::vector<std::string> values;
        values.reserve(kv.second.size());
        for (const auto& v : kv.second) {
            values.push_back(toUtf8(v));
        }
        r.snapshot.fields.emplace(toUtf8(kv.first), std::move(values));
    }
    if (const TagLib::AudioProperties* ap = f.audioProperties()) {
        r.snapshot.audio.durationMs = ap->lengthInMilliseconds();
        r.snapshot.audio.bitrateKbps = ap->bitrate();
        r.snapshot.audio.sampleRateHz = ap->sampleRate();
        r.snapshot.audio.channels = ap->channels();
    }
    r.snapshot.hasCoverArt = f.complexPropertyKeys().contains("PICTURE");
    r.err = ErrorCode::Ok;
    return r;
}

CoverResult readPrimaryCover(int fd) {
    CoverResult r;
    FdGuard guard(fd);
    TagLib::FileStream stream(fd, /*openReadOnly*/ true);
    if (!stream.isOpen()) {
        r.err = ErrorCode::NotOpen;
        return r;
    }
    guard.release();
    TagLib::FileRef f(&stream, /*readAudioProperties*/ false);
    if (f.isNull()) {
        r.err = ErrorCode::Unsupported;
        return r;
    }
    const TagLib::List<TagLib::VariantMap> pics = f.complexProperties("PICTURE");
    if (pics.isEmpty()) {
        r.err = ErrorCode::Ok;  // present=false
        return r;
    }
    const TagLib::VariantMap* chosen = &pics.front();
    for (const auto& pic : pics) {
        if (pic.value("pictureType").toString() == "Front Cover") {
            chosen = &pic;
            break;
        }
    }
    r.present = fillCover(*chosen, r.cover);
    r.err = ErrorCode::Ok;
    return r;
}

ErrorCode writeTags(int fd,
                    const std::map<std::string, std::vector<std::string>>& setFields,
                    const std::vector<std::string>& removeFields,
                    CoverOp coverOp,
                    const uint8_t* cover, std::size_t coverLen, const char* coverMime) {
    FdGuard guard(fd);

    // 入参校验（fd 由 guard 兜底关闭）
    if (coverOp == CoverOp::Replace) {
        if (cover == nullptr || coverLen == 0 ||
            coverLen > std::numeric_limits<unsigned int>::max()) {
            return ErrorCode::InvalidArg;
        }
    } else if (coverOp != CoverOp::Unchanged && coverOp != CoverOp::Remove) {
        return ErrorCode::InvalidArg;
    }

    const bool hasTextPatch = !setFields.empty() || !removeFields.empty();
    const bool hasCoverPatch = coverOp != CoverOp::Unchanged;
    if (!hasTextPatch && !hasCoverPatch) {
        return ErrorCode::Ok;  // 空操作：不打开、不重写
    }

    TagLib::FileStream stream(fd, /*openReadOnly*/ false);
    if (!stream.isOpen()) {
        return ErrorCode::NotOpen;
    }
    guard.release();
    TagLib::FileRef f(&stream, /*readAudioProperties*/ false);
    if (f.isNull()) {
        return ErrorCode::Unsupported;
    }

    bool rejected = false;

    if (hasTextPatch) {
        TagLib::PropertyMap props = f.properties();
        for (const auto& key : removeFields) {
            props.erase(fromUtf8(key));
        }
        for (const auto& kv : setFields) {
            TagLib::StringList list;
            for (const auto& v : kv.second) {
                list.append(fromUtf8(v));
            }
            props.replace(fromUtf8(kv.first), list);
        }
        const TagLib::PropertyMap unsupported = f.setProperties(props);
        if (!unsupported.isEmpty()) {
            rejected = true;
        }
    }

    if (coverOp == CoverOp::Remove) {
        if (!f.setComplexProperties("PICTURE", TagLib::List<TagLib::VariantMap>())) {
            rejected = true;
        }
    } else if (coverOp == CoverOp::Replace) {
        TagLib::VariantMap pic;
        pic.insert("data",
                   TagLib::Variant(TagLib::ByteVector(
                       reinterpret_cast<const char*>(cover),
                       static_cast<unsigned int>(coverLen))));
        pic.insert("mimeType", TagLib::Variant(fromUtf8(coverMime ? coverMime : "")));
        pic.insert("pictureType", TagLib::Variant(TagLib::String("Front Cover")));
        TagLib::List<TagLib::VariantMap> pics;
        pics.append(pic);
        if (!f.setComplexProperties("PICTURE", pics)) {
            rejected = true;
        }
    }

    if (!f.save()) {
        return ErrorCode::Io;
    }
    return rejected ? ErrorCode::FieldsRejected : ErrorCode::Ok;
}

}  // namespace musicfree::tags

```

### Core Architecture Module: `cpp/taglib-engine/TagEngine.h`
```
#pragma once

#include <cstddef>
#include <cstdint>
#include <map>
#include <string>
#include <vector>

namespace musicfree::tags {

enum class ErrorCode {
    Ok = 0,
    NotOpen = 1,         // fd 无法打开 / stream 未就绪
    Unsupported = 2,     // 非受支持或无法解析的音频文件
    FieldsRejected = 3,  // 已写入受支持的子集，但部分字段/封面被该格式拒绝
    Io = 4,              // 保存失败
    InvalidArg = 5,      // 入参非法（如非法封面数据）
};

/** 音频技术属性，单位随名；固定宽度以免跨 ABI 布局歧义 */
struct AudioProps {
    int64_t durationMs = 0;
    int64_t bitrateKbps = 0;
    int64_t sampleRateHz = 0;
    int32_t channels = 0;
};

/** 一次读取的 tag 快照；fields 为大写 key、UTF-8 多值 */
struct TagSnapshot {
    std::map<std::string, std::vector<std::string>> fields;
    AudioProps audio;
    bool hasCoverArt = false;
};

struct ReadResult {
    ErrorCode err = ErrorCode::Ok;
    TagSnapshot snapshot;
};

/** 单张封面 */
struct Cover {
    std::vector<uint8_t> data;
    std::string mime;
    std::string description;
};

struct CoverResult {
    ErrorCode err = ErrorCode::Ok;
    bool present = false;
    Cover cover;
};

/** 封面写操作 */
enum class CoverOp {
    Unchanged = 0,
    Remove = 1,
    Replace = 2,
};

// fd 契约：内部用 TagLib FileStream 接管 fd（fdopen），正常路径由 ~FileStream fclose 关闭；
// 调用方 detach 后不得再 close。fdopen 失败 / 提前返回 / 抛异常时由内部 RAII 兜底关闭 fd

/** 只读打开，读 tag 与技术属性 */
ReadResult readTags(int fd);

/** 只读打开，取主封面（Front Cover 优先，否则第一张） */
CoverResult readPrimaryCover(int fd);

/**
 * 读写打开（fd 须 O_RDWR），按需写文本字段与封面后 save
 * 空 patch（无字段改动且 coverOp==Unchanged）为 no-op，不重写文件
 */
ErrorCode writeTags(int fd,
                    const std::map<std::string, std::vector<std::string>>& setFields,
                    const std::vector<std::string>& removeFields,
                    CoverOp coverOp,
                    const uint8_t* cover, std::size_t coverLen, const char* coverMime);

}  // namespace musicfree::tags

```

### Core Architecture Module: `cpp/taglib-engine/apple/config.h`
```
/* TagLib config.h for Apple toolchains (CMake generates this file on other platforms) */

#ifndef TAGLIB_CONFIG_H
#define TAGLIB_CONFIG_H

#define HAVE_GCC_BYTESWAP 1
#define HAVE_ZLIB 1

#endif

```

### Core Architecture Module: `cpp/taglib-engine/apple/taglib_config.h`
```
/* TagLib taglib_config.h for Apple toolchains; format set mirrors CMakeLists.txt */

#ifndef TAGLIB_TAGLIB_CONFIG_H
#define TAGLIB_TAGLIB_CONFIG_H

#define TAGLIB_WITH_APE 1
#define TAGLIB_WITH_ASF 1
#define TAGLIB_WITH_MP4 1
#define TAGLIB_WITH_RIFF 1
#define TAGLIB_WITH_VORBIS 1

#endif

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #787** (2026-12-22): **没有禁止更新的功能，每次打开都弹出更新的提示，很烦人 #1**
  *Symptoms*: ### 提交前确认 / Before submitting  - [x] 已阅读 Q&A / I have read the FAQ (https://musicfree.catcat.work/qa/mobile.html) - [x] 问题与具体插件无关 / The problem is not caused by a specific plugin - [x] 已搜索过现有 issue，没有重复 / I searched existing issues and found no duplicate  ### 软件版本 / App version  1.0.0  ### 系统与设备 / OS and device  Android  ### 问题描述 / What happened  没有禁止更新的功能，每次打开都弹出更新的提示，很烦人   ### 复现步骤 / Steps to reproduce  没有禁止更新的功能，每次打开都弹出更新的提示，很烦人 #132   ### 错误报告 / Error report  ```text  ```  ### 截图或录屏 / Screenshots or recordings  _No response_
  **Post-Mortem & Fix Analysis**:
  > 没有禁止更新的功能，每次打开都弹出更新的提示，很烦人 #1
  > 不打算加永久关闭更新提示的选项。新版本经常有播放问题的修复和插件兼容的调整，一直停在旧版本容易碰到已经修好的问题。  不想升级的话，可以在更新弹窗里勾上「跳过此版本」，下个版本发布前都不会再弹。

- **Issue #784** (2026-12-21): **为什么会显示已关闭移动网络播放，无线网反而可以**
  *Symptoms*: ### 提交前确认 / Before submitting  - [x] 已阅读 Q&A / I have read the FAQ (https://musicfree.catcat.work/qa/mobile.html) - [x] 问题与具体插件无关 / The problem is not caused by a specific plugin - [x] 已搜索过现有 issue，没有重复 / I searched existing issues and found no duplicate  ### 软件版本 / App version  1.0.2  ### 系统与设备 / OS and device  xiaomi 14  ### 问题描述 / What happened  为什么会显示已关闭移动网络播放，无线网反而可以  ### 复现步骤 / Steps to reproduce  打开 播放 已关闭移动网络播放  ### 错误报告 / Error report  ```text  ```  ### 截图或录屏 / Screenshots or recordings  _No response_
  **Post-Mortem & Fix Analysis**:
  > 这是因为「使用移动网络播放」没有开启，可以在设置中打开后再使用移动网络播放。  已优化提示，增加了「去设置」入口，相关改动已合入 master，尚未发布。感谢反馈！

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

### Incident Patch 1: `33746a96` (2026-12-23)
**Commit Message**: fix(audioEffect): 修复暂停调节与旋钮回跳 (#796)

Co-authored-by: maotoumao[bot] <[REDACTED_EMAIL]>

**File**: `changelog.md` (modified, +10/-0)
```diff
@@ -17,6 +17,11 @@
 
 - 优化了关闭移动网络播放后的提示，可以直接跳到设置开启（#784）
 
+### 修复
+
+- 修复暂停时调整均衡器或音效，继续播放后听到的效果和设置不符的问题
+- 修复按住音效参数的滑块不动再松手，数值跳回旧值的问题
+
 ### Added
 
 - Option to turn off the text shadow for status bar lyrics (#783)
@@ -28,6 +33,11 @@
 
 - Clearer message when mobile data playback is off, with a button to open Settings (#784)
 
+### Fixed
+
+- Playback could resume with the wrong EQ or effects after changes made while paused
+- Effect sliders could jump back to an old value when released after a long press
+
 ## [1.0.2] - 2026-12-20
 
 ### 新增
```

**File**: `src/app/container.ts` (modified, +6/-3)
```diff
@@ -17,7 +17,7 @@ import { LocalMusic, provideLocalMusic } from '@/core/localMusic';
 import { Lyric, provideLyric } from '@/core/lyric';
 import { MediaLibrary, provideMediaLibrary } from '@/core/mediaLibrary';
 import { MediaMeta, provideMediaMeta } from '@/core/mediaMeta';
-import { Player, providePlayer } from '@/core/player';
+import { PlaybackState, Player, providePlayer } from '@/core/player';
 import { Playlist, providePlaylist } from '@/core/playlist';
 import { PluginManager, providePluginManager } from '@/core/plugin';
 import { provideSessionLyric, SessionLyric } from '@/core/sessionLyric';
@@ -108,8 +108,11 @@ export function assembleContainer(): void {
     });
     provideLocalMusic(localMusic);
 
-    // —— 音效：仅依赖 config（持久化选择与音效包索引）；setup() 由 bootstrap 于 player.setup 后调 ——
-    const audioEffect = new AudioEffect({ config });
+    // —— 音效：依赖 config（持久化选择与音效包索引）+ player（是否在播放）；setup() 由 bootstrap 于 player.setup 后调 ——
+    const audioEffect = new AudioEffect({
+        config,
+        isPlaying: () => player.getPlaybackState() === PlaybackState.Playing,
+    });
     provideAudioEffect(audioEffect);
 
     // —— 投放：config 记上次设备；播放链路在原生，不依赖 player ——
```

**File**: `src/core/audioEffect/engine.ts` (modified, +9/-2)
```diff
@@ -40,8 +40,14 @@ class EngineLink {
     /** 引擎能力；undefined = 清单还没取到（导入前会再取一次） */
     #support: EngineSupport | undefined;
 
-    /** @param onStatus 状态变化时回调（pending → ready / 不可用；进入不可用后不再变） */
-    constructor(onStatus: (status: EngineStatus) => void) {
+    /**
+     * @param isPlaying 当前是否正在播放（决定拖动时发参数还是整链，见 EngineSync）
+     * @param onStatus 状态变化时回调（pending → ready / 不可用；进入不可用后不再变）
+     */
+    constructor(
+        isPlaying: () => boolean,
+        onStatus: (status: EngineStatus) => void,
+    ) {
         this.#onStatus = onStatus;
         this.#sync = new EngineSync({
             setChain: json =>
@@ -51,6 +57,7 @@ class EngineLink {
                 }),
             setParam: (node, param, value) =>
                 audioEngine.fxSetParam(node, param, value),
+            isPlaying,
         });
     }
 
```

**File**: `src/core/audioEffect/engineSync.sharedHeadroom.test.ts` (modified, +47/-4)
```diff
@@ -3,7 +3,7 @@
  * 积压的增益余量参数不能落到新链上：
  * - 关态链的共用余量用独立 id _sharedHeadroom
  * - 开态链的余量 id 带中间节点结构的哈希（_headroom.<hash>），结构变了 id 跟着变，引擎按 id 找不到就丢
- * 积压的均衡段参数仍会落到新链同 id 节点（引擎层既有欠账），这里不测
+ * 以上防的是暂停前一刻才发出、还没被取走的参数；暂停之后的拖动改走整链，不再往队列里发
  */
 import { EngineSync } from './engineSync';
 import { builtinEffectPreset, parseBuiltinList } from './spec/builtins';
@@ -33,11 +33,12 @@ function chainWith(
     );
 }
 
-function setup() {
+function setup(playing = true) {
     const engine = new PausedEngine();
     const sync = new EngineSync({
         setChain: json => engine.setChain(json),
         setParam: (node, param, value) => engine.setParam(node, param, value),
+        isPlaying: () => playing,
     });
     return { engine, sync };
 }
@@ -98,7 +99,7 @@ describe('EngineSync：新链不被积压的 _headroom 参数改写', () => {
         const base = [0, 0, 0, -1, 0, 0, 0, 0, 0, 0];
         sync.push(chainWith(base));
         await sync.idle();
-        // 暂停中拖动：参数差（含 _headroom.<hash>.db）进了引擎队列
+        // 暂停前一刻拖动：参数差（含 _headroom.<hash>.db）还在引擎队列里
         sync.preview(chainWith([0, 0, 0, 12, 0, 0, 0, 0, 0, 0]));
         const queued = engine.queue.map(([node]) => node);
         expect(queued.some(isHeadroomNodeId)).toBe(true);
@@ -117,7 +118,7 @@ describe('EngineSync：新链不被积压的 _headroom 参数改写', () => {
         const dragged = [0, 0, 0, 12, 0, 0, 0, 0, 0, 0];
         sync.push(chainWith([0, 0, 0, 1, 0, 0, 0, 0, 0, 0]));
         await sync.idle();
-        // 暂停中拖动：增益余量参数进了引擎队列
+        // 暂停前一刻拖动：增益余量参数还在引擎队列里
         sync.preview(chainWith(dragged));
         const queuedHeadroom = engine.queue.filter(([node]) =>
             isHeadroomNodeId(node),
@@ -157,3 +158,45 @@ describe('EngineSync：新链不被积压的 _headroom 参数改写', () => {
         },
     );
 });
+
+describe('EngineSync：没在播放时拖动走整链', () => {
+    const band3 = (gain: number) => [0, 0, 0, gain, 0, 0, 0, 0, 0, 0];
+
+    it('提升 2 → 拖均衡 → 提升 3 → 拖均衡 → 提升 2：余量与均衡段都是最后的值', async () => {
+        const { engine, sync } = setup(false);
+        sync.push(chainWith(band3(1), undefined, 2));
+        await sync.idle();
+        for (const [gain, boost] of [
+            [12, 2],
+            [12, 3],
+            [4, 3],
+            [4, 2],
+        ] as const) {
+            sync.preview(chainWith(band3(gain), undefined, boost));
+            await sync.idle();
+        }
+        expect(engine.queue).toEqual([]);
+        engine.resume();
+        expect(engine.chain).toEqual(chainWith(band3(4), undefined, 2));
+    });
+
+    it('连续拖动合并成最新一份；再换音效并改同一段，恢复后是新值', async () => {
+        const { engine, sync } = setup(false);
+        const setChain = jest.spyOn(engine, 'setChain');
+        sync.push(chainWith(band3(1)));
+        await sync.idle();
+        for (let i = 0; i < 300; i += 1) {
+            sync.preview(chainWith(band3((i % 24) - 12)));
+        }
+        await sync.idle();
+        // 第一份在途，其余只补发最新一份
+        expect(setChain).toHaveBeenCalledTimes(3);
+        expect(engine.chain).toEqual(chainWith(band3((299 % 24) - 12)));
+        const target = chainWith(band3(3), 'builtin/fx.concert');
+        sync.push(target);
+        await sync.idle();
+        expect(engine.queue).toEqual([]);
+        engine.resume();
+        expect(engine.chain).toEqual(target);
+    });
+});
```

**File**: `src/core/audioEffect/engineSync.test.ts` (modified, +6/-1)
```diff
@@ -28,7 +28,11 @@ function setup() {
             }),
     );
     const setParam = jest.fn();
-    const sync = new EngineSync({ setChain, setParam });
+    const sync = new EngineSync({
+        setChain,
+        setParam,
+        isPlaying: () => true,
+    });
     const settle = async () => {
         // 逐个放行在途的整链；放行后让出几拍，让补发（若有）挂上新的 resolver
         for (;;) {
@@ -143,6 +147,7 @@ describe('EngineSync', () => {
                 throw new Error('no native');
             },
             setParam: () => undefined,
+            isPlaying: () => true,
         });
         expect(() => sync.push(chainWith(BASE))).not.toThrow();
         await expect(sync.idle()).resolves.toBeUndefined();
```

**File**: `src/core/audioEffect/engineSync.ts` (modified, +7/-4)
```diff
@@ -3,8 +3,9 @@
  *
  * - 整链（fxSetChain）同一时刻只有一次在途；在途期间的新链只记最新一份，完成后补发（合并，不排队）
  * - 拖动（preview）只在「原生已确认的链」与目标链结构相同时，把两者的参数差逐个 fxSetParam 发出去
- *   （均衡段、旋钮驱动的参数、增益余量一起跟着走）；有整链在途、结构变了、原生状态未知时退化为整链同步——
- *   fxSetParam 与 fxSetChain 在原生两条线程上，先后不保证，在途时直发参数可能落到旧链上
+ *   （均衡段、旋钮驱动的参数、增益余量一起跟着走）；有整链在途、结构变了、原生状态未知时退化为整链同步
+ * - 没在播放时拖动也走整链：引擎此时不会持续取参数，直发的会一直排队，恢复播放后落到之后换上的链上、把新值改掉，
+ *   排满了还会丢掉后来的值；整链只留最新一份，没有这个问题
  * - 失败：原生状态当作未知；同一份链不自动重试（避免坏链死循环），下一次变化再发
  * - stop：引擎确认不可用（未授权 / 缺库）后调用，此后什么都不发
  */
@@ -15,6 +16,8 @@ import type { EffectChain } from './spec/types';
 interface EngineSyncDeps {
     setChain(chainJson: string): Promise<void>;
     setParam(nodeId: string, param: string, value: number): void;
+    /** 播放状态是否为 Playing（引擎通常在持续取走直发的参数） */
+    isPlaying(): boolean;
 }
 
 class EngineSync {
@@ -49,14 +52,14 @@ class EngineSync {
         this.#send(chain, json);
     }
 
-    /** 拖动：结构没变就只发参数差；否则整链同步 */
+    /** 拖动：播放中且结构没变就只发参数差；否则整链同步 */
     preview(chain: EffectChain): void {
         if (this.#stopped) {
             return;
         }
         const applied = this.#applied;
         const updates =
-            !this.#inflight && applied
+            !this.#inflight && applied && this.#deps.isPlaying()
                 ? diffChainParams(applied.chain, chain)
                 : undefined;
         if (!updates) {
```

**File**: `src/core/audioEffect/eqGestureCancel.test.ts` (modified, +4/-1)
```diff
@@ -56,7 +56,10 @@ async function start(initial: Record<string, unknown> = {}) {
     jest.resetModules();
     fakes = require('./testFakes');
     const { AudioEffect } = require('./index') as typeof import('./index');
-    fx = new AudioEffect({ config: makeConfig(initial) });
+    fx = new AudioEffect({
+        config: makeConfig(initial),
+        isPlaying: () => true,
+    });
     await fx.setup();
     await fx.whenSynced();
 }
```

**File**: `src/core/audioEffect/index.lifecycle.test.ts` (modified, +1/-1)
```diff
@@ -70,7 +70,7 @@ function load(initial: Record<string, unknown> = {}, cfg?: TestConfig) {
     atomStore = require('@/utils/atomStore').atomStore;
     const { AudioEffect } = require('./index') as typeof import('./index');
     config = cfg ?? makeConfig(initial);
-    fx = new AudioEffect({ config });
+    fx = new AudioEffect({ config, isPlaying: () => true });
 }
 
 async function start(initial: Record<string, unknown> = {}) {
```

#### Recent Merged Pull Requests:
- **PR #796** (2026-12-23): fix(audioEffect): 修复暂停调节与旋钮回跳 (@maotoumao[bot])
- **PR #795** (2026-12-23): feat(widget): 调整小部件样式和背景不透明度 (@maotoumao[bot])
- **PR #793** (2026-12-23): ci(release): 测试版不归档更新日志 (@maotoumao[bot])
- **PR #791** (2026-12-23): feat(floatingLyric): 优化状态栏歌词位置和阴影 (@maotoumao[bot])
- **PR #790** (2026-12-23): feat(audioEffect): 新增音量提升 (@maotoumao[bot])
- **PR #785** (2026-12-21): feat(player): 关闭移动网络播放后的提示加「去设置」按钮 (@maotoumao[bot])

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

## X. audioEffect): 修复暂停调节与旋钮回跳

**RULE**:
When implementing operations in `changelog.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in maotoumao/MusicFree. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `33746a96`: audioEffect): 修复暂停调节与旋钮回跳. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
### 修复

- 修复暂停时调整均衡器或音效，继续播放后听到的效果和设置不符的问题
- 修复按住音效参数的滑块不动再松手，数值跳回旧值的问题

### Fixed

- Playback could resume with the wrong EQ or effects after changes made while paused
- Effect sliders could jump back to an old value when released after a long press

```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `33746a96` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
