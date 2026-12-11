# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: maotoumao-musicfree-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "maotoumao-musicfree-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T15:37:45.299Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-maotoumao-musicfree-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maotoumao-musicfree-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T15:37:45.299Z`  
> **Learning ID**: `LEARN-EVO-maotoumao-musicfree-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from maotoumao-musicfree-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/maotoumao-musicfree-learnings.md`  
> **Source**: github ([https://github.com/maotoumao/MusicFree](https://github.com/maotoumao/MusicFree))  
> **Source Version**: `d9e3ccae`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T15:37:38.504Z  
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
> **Harvest Timestamp**: 2026-12-11T15:37:38.499Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `maotoumao/MusicFree`
- **Description**: 插件化、定制化、无广告的免费音乐播放器
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json
- **Stars / Engagement**: 29586 stars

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
import android.graphics.Bitmap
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
 * 强调色只留给播放键实心圆；accentOutlined = 底色与强调色太接近，播放圆加白描边
 * onDark = 进度条用深底版本、占位封面用深色版本
 */
internal data class WidgetPalette(
    @ColorInt val background: Int?,
    val primary: ColorSpec,
    val secondary: ColorSpec,
    val onDark: Boolean,
    val accentOutlined: Boolean,
    val onCoverTint: Boolean = false,
) {
    /** 资源色配色：颜色全写在布局里，低版本不远程设置，交给桌面按自己的深浅配置解析 */
    val usesLayoutColors: Boolean get() = background == null

    companion object {
        private val SYSTEM = WidgetPalette(
            background = null,
            primary = ColorSpec.Res(R.color.widget_text_primary),
            secondary = ColorSpec.Res(R.color.widget_text_secondary),
            onDark = false,
            accentOutlined = false,
        )

        /** 封面取色但当前没有封面：固定深色，不随系统深浅 */
        private val DARK = WidgetPalette(
            background = DARK_BACKGROUND,
            primary = ColorSpec.Fixed(CoverTint.PRIMARY_TEXT),
            secondary = ColorSpec.Fixed(DARK_SECONDARY),
            onDark = true,
            accentOutlined = false,
        )

        /** 封面取色：底色已压暗到白字与浅灰字都达标 */
        private fun cover(@ColorInt tint: Int) = WidgetPalette(
            background = tint,
            primary = ColorSpec.Fixed(CoverTint.PRIMARY_TEXT),
            secondary = ColorSpec.Fixed(CoverTint.SECONDARY_TEXT),
            onDark = true,
            accentOutlined = CoverTint.accentNeedsOutline(tint),
            onCoverTint = true,
        )

        fun of(style: WidgetBackgroundStyle, @ColorInt coverTint: Int?, hasCover: Boolean): WidgetPalette =
            when (style) {
                WidgetBackgroundStyle.SYSTEM -> SYSTEM
                WidgetBackgroundStyle.COVER -> if (hasCover && coverTint != null) cover(coverTint) else DARK
            }

        private const val DARK_BACKGROUND = 0xFF1A1A1E.toInt()
        private const val DARK_SECONDARY = 0xFFA8A8B2.toInt()
    }
}

/**
 * 把一次状态画成四种小部件的 RemoteViews；Android 12+ 按尺寸断点给多套，低版本按实例最小尺寸给一套
 * 哪些元素显示只看尺寸与字号（[WidgetLayoutPlanner]），文字缺项时留空行占位，切歌时版面不动
 */
internal class WidgetRenderer(private val ctx: Context) {

    private val planner = WidgetLayoutPlanner(::emDp)
    private val isS = Build.VERSION.SDK_INT >= Build.VERSION_CODES.S

    /** 送达返回 true；桌面进程挂了等失败返回 false，调用方据此决定要不要重发 */
    fun update(
        manager: AppWidgetManager,
        kind: WidgetKind,
        ids: IntArray,
        p: WidgetPresentation,
        controllable: Boolean,
        cover: Bitmap?,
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
        cover: Bitmap?,
        palette: WidgetPalette,
        key: TrackKey?,
    ): RemoteViews {
        val v = RemoteViews(ctx.packageName, layoutOf(kind, palette))
        applyBackground(v, palette)
        applyCover(v, kind, plan, widthDp, heightDp, cover, palette)
        applyTexts(v, kind, plan, p, palette)
        applyControls(v, kind, plan, p, palette, hasCover = cover != null)
        applyProgress(v, kind, plan, p, palette)
        applyClicks(v, kind, p, controllable, key)
        return v
    }

    private fun applyBackground(v: RemoteViews, palette: WidgetPalette) {
        val color = palette.background
        if (color == null) {
            v.setViewVisibility(R.id.bg_tinted, View.GONE)
        } else {
            v.setViewVisibility(R.id.bg_tinted, View.VISIBLE)
            tintImage(v, R.id.bg_tinted, ColorSpec.Fixed(color))
        }
    }

    private fun applyCover(
        v: RemoteViews,
        kind: WidgetKind,
        plan: WidgetLayoutPlan,
        widthDp: Float,
        heightDp: Float,
        cover: Bitmap?,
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
        if (cover != null) {
            v.setViewVisibility(R.id.cover, View.VISIBLE)
            v.setViewVisibility(R.id.cover_placeholder, View.GONE)
            // 低版本没有系统裁圆角：2×2 按实例宽高比裁好再给
            val bitmap = if (kind == WidgetKind.SQUARE && !isS) {
                CoverBitmaps.fillRounded(cover, widthDp, heightDp, SQUARE_RADIUS_DP)
            } else {
                cover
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
            textColor(v, R.id.subtitle, palette.secondary)
        }
    }

    /**
     * 中部两行位置恒定：当前句盒子固定两行、内容贴底，单行时紧挨下一句
     * 无词 / 间奏时当前句换成回退行「歌手 · 专辑」（布局里写的次要色）、下一句留空；空状态收起顶部行，中部放「主句 + 提示」
     */
    private fun applyLyric(v: RemoteViews, plan: WidgetLayoutPlan, p: WidgetPresentation, palette: WidgetPalette) {
        v.setViewVisibility(R.id.top_row, if (p.isEmpty) View.GONE else View.VISIBLE)
        // 空状态主句只占一行，「主句 + 提示」整体在中部居中
        val lines = if (p.isEmpty) 1 else plan.lyricLines
        v.setViewVisibility(R.id.lyric_area, if (lines > 0) View.VISIBLE else View.INVISIBLE)
        if (lines == 0) return
        val current = if (p.isEmpty) ctx.getString(R.string.app_widget_empty_title) else p.lyricCurrent
        val next = if (p.isEmpty) ctx.getString(R.string.app_widget_empty_hint) else p.lyricNext
        val fallback = !p.isEmpty && !p.hasLyric
        val shownId = if (fallback) R.id.lyric_fallback else R.id.lyric
        v.setViewVisibility(R.id.lyric, if (fallback) View.GONE else View.VISIBLE)
        v.set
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
import android.media.audiofx.Equalizer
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
     * 均衡器：绑到 init 时定死的 audioSessionId，单实例；建失败则 sticky 降级(eqUnavailable)。
     * band 配置的真相源 = 活着的 Equalizer 本体(固定 session 不重建不丢)，故无需影子配置。
     */
    private var audioSessionId = C.AUDIO_SESSION_ID_UNSET
    private var equalizer: Equalizer? = null
    private var eqEnabled = false
    private var eqUnavailable = false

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
        override fun onDisconnect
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

    override fun eqGetBands(promise: Promise) {
        AudioEngine.eqGetBands { bands ->
            val arr = Arguments.createArray()
            bands.forEach { b ->
                val m = Arguments.createMap()
                m.putInt("index", b.index)
                m.putInt("centerFreq", b.centerFreq)
                m.putInt("gain", b.gain)
                m.putInt("minGain", b.minGain)
                m.putInt("maxGain", b.maxGain)
                arr.pushMap(m)
            }
            promise.resolve(arr)
        }
    }

    override fun eqSetBandGain(index: Double, millibel: Double, promise: Promise) {
        // 非法参数截断后可能写错频段却报成功：直接 reject
        if (!index.isFinite() || index < 0 || index % 1.0 != 0.0 || !millibel.isFinite()) {
            promise.reject(ERR_EQ_ARG, "invalid equalizer band $index / gain $millibel")
            return
        }
        // 没写成（不支持 / 序号越界 / 设备抛错）就 reject：JS 据此知道原生曲线可能与界面不一致
        AudioEngine.eqSetBandGain(index.toInt(), millibel.toInt()) { written ->
            if (written) promise.resolve(null) else promise.reject(ERR_EQ_WRITE, "equalizer band $index not written")
        }
    }

    override fun eqSetEnabled(enabled: Boolean, promise: Promise) {
        AudioEngine.eqSetEnabled(enabled) { promise.resolve(null) }
    }

    override fun eqGetPresets(promise: Promise) {
        AudioEngine.eqGetPresets { presets ->
            val arr = Arguments.createArray()
            presets.forEach { arr.pushString(it) }
            promise.resolve(arr)
        }
    }

    override fun eqUsePreset(name: String, promise: Promise) {
        AudioEngine.eqUsePreset(name) { promise.resolve(null) }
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
        m.putString("message", message)
        emitOnError(m)
    }

    override fun onResolveSource(requestId: Int, item: AudioEngine.SlotItem) {
        val m = Arguments.creat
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

### Core Architecture Module: `ios/MusicFree/audio/MFAudioEngine.h`
```
//
//  MFAudioEngine.h
//  MusicFree —— 自研 Audio 播放引擎（iOS，对齐 Android AudioEngine.kt）
//
//  ============================ iOS Audio SDK 设计概览 ============================
//  分层：NativeAudioEngine(纯桥/marshalling/emit) → MFAudioEngine(单例引擎) →
//        MFResourceLoader(per-asset 惰性解析+抓取) / MFMediaCache(range 磁盘缓存)。
//  契约与 Android 共享同一 codegen spec（NativeAudioEngine.ts），适配层 audioEngine.ts 与 harness 复用。
//
//  关键模型：
//   - 两槽 pull：AVQueuePlayer 持 [curr,next]，slots 为单一真相源；AUTO 到底靠
//     AVPlayerItemDidPlayToEndTime，next/prev 走 JS（onRemote）。
//   - 惰性解析：所有槽 = 自定义 scheme musicfree://resolve/<cacheKey> 的 AVURLAsset + resource loader；
//     loader 首次数据请求才 emit onResolveSource、等 provideSource（25s 超时），URL 始终新鲜。
//   - progressive：loader 自抓 range 字节（headers 自管）+ MFMediaCache cache-first 落盘。
//   - hls：loader 解析后 302 重定向真清单，交 AVPlayer 原生 HLS（不缓存；请求头只随重定向的清单请求带出）。
//   - 本地文件（file://）：loader 按请求偏移直接读文件，不经网络与字节缓存。
//   - remote/nowplaying/打断：MPRemoteCommandCenter + MPNowPlayingInfoCenter + AVAudioSession 通知。
//
//  与 Android 的差异（同契约、内部不同）：resolve 异步非阻塞（无 CountDownLatch）；HLS 靠重定向而非
//  ResolvingDataSource；缓存自建（无 SimpleCache 等价物）；EQ / DASH 首版 defer（EQ 返空降级、dash unsupported）。
//
//  已知限制：HLS 分片请求不保证携带请求头；源站不支持 Range 时 seek 超出已缓冲范围会从头加载；
//  AVFoundation 错误只细分格式不识别 / 解码失败，其余归 E_SOURCE。
//
//  纯引擎：不依赖 codegen 类型，全走 Obj-C 基础类型，由 NativeAudioEngine 纯桥做 marshalling。
//

#import <Foundation/Foundation.h>

NS_ASSUME_NONNULL_BEGIN

/// 槽的瘦身份 + 展示信息（对应 JS 的 AudioItem；完整 musicItem 留在 JS）
@interface MFSlotItem : NSObject
/// 插件来源标识，与 itemId 合成唯一身份
@property(nonatomic, copy) NSString *platform;
/// 曲目在该插件内的唯一 id（Obj-C 里 id 是保留字，故用 itemId）
@property(nonatomic, copy) NSString *itemId;
/// 本次 load 的 occurrence 号（JS 分配、每次 setAudio/setNext 换新号）；引擎不透明、只存并在事件回带；缺省 -1
@property(nonatomic, assign) int64_t slotId;
/// 字节分桶键；缺省用 platform_itemId
@property(nonatomic, copy) NSString *cacheKey;
/// StreamType：progressive(缺省) / hls / dash
@property(nonatomic, copy, nullable) NSString *streamType;
@property(nonatomic, copy, nullable) NSString *title;
@property(nonatomic, copy, nullable) NSString *artist;
@property(nonatomic, copy, nullable) NSString *album;
/// 封面 URL 或本地路径
@property(nonatomic, copy, nullable) NSString *artwork;
/// 时长（秒）
@property(nonatomic, nullable) NSNumber *duration;
@end

/// 引擎 → 纯桥 的事件回调（纯桥转成 codegen JS 事件 emitOnXxx）
@protocol MFAudioEngineListener <NSObject>
/// PlaybackState 语义字符串（idle/loading/buffering/playing/paused/stopped/error）
- (void)onStateChange:(NSString *)state;
- (void)onProgressDeliveryId:(NSInteger)deliveryId position:(double)position duration:(double)duration buffered:(double)buffered slotId:(int64_t)slotId;
/// 一首自然播完（仅 AUTO 过渡发）；ended=刚播完、promoted=引擎无缝晋升的新当前曲（队列到底为 nil）
- (void)onAudioEnd:(MFSlotItem *)ended promoted:(nullable MFSlotItem *)promoted;
/// 某媒体项首次真正出声（按 slotId 去重，resume 不发）
- (void)onStarted:(MFSlotItem *)item;
/// 某槽解析/播放失败；slot='current'|'next'，code=E_RESOLVE|E_SOURCE|E_DECODE|E_UNSUPPORTED|E_UNKNOWN
- (void)onErrorItem:(nullable MFSlotItem *)item slot:(NSString *)slot code:(NSString *)code message:(NSString *)message;
/// 远程控制（通知/锁屏/耳机）；command=next|prev|stop|duck；duck 时带 paused/permanent
- (void)onRemoteCommand:(NSString *)command paused:(nullable NSNumber *)paused permanent:(nullable NSNumber *)permanent;
/// 请 JS 解析某槽音源（惰性触发）；JS 跑 resolver 后调 provideSource 回填
- (void)onResolveSourceRequestId:(NSInteger)requestId item:(MFSlotItem *)item;
@end

/// 惰性解析结果：url=nil 视为失败 / 取消；cacheByKey=NO 时该资源不读写字节缓存
typedef void (^MFResolveCompletion)(NSString *_Nullable url,
                                    NSDictionary<NSString *, NSString *> *headers,
                                    BOOL cacheByKey);

/// 自研 Audio 播放引擎（进程单例）
@interface MFAudioEngine : NSObject

+ (instancetype)shared;

/// 事件回调持有者（纯桥）；弱引用避免与单例互锁
@property(nonatomic, weak, nullable) id<MFAudioEngineListener> listener;

#pragma mark - 生命周期 / 配置

/// JS setup：建 AVAudioSession、进度间隔、缓存配置
- (void)setupCacheEnabled:(BOOL)cacheEnabled
             maxCacheBytes:(long long)maxCacheBytes
    progressIntervalMs:(double)progressIntervalMs
         mixWithOthers:(BOOL)mixWithOthers;

/// JS 已消费一条进度事件；仅当前 deliveryId 生效，随后放行等待中的最新样本
- (void)acknowledgeProgressDeliveryId:(NSInteger)deliveryId;

- (NSString *)engineVersion;

#pragma mark - 两槽

/// 原子设两槽：curr + next(可空)；autoPlay 决定是否立即播
/// keepIntent=YES 时忽略 autoPlay，在同一次主线程操作里沿用此刻的播放意图；此刻处于停止态则不重建，completion(NO)
- (void)setAudio:(MFSlotItem *)item
        autoPlay:(BOOL)autoPlay
            next:(nullable MFSlotItem *)next
      keepIntent:(BOOL)keepIntent
      completion:(void (^)(BOOL applied))completion;
/// 设/清次曲槽
- (void)setNext:(nullable MFSlotItem *)next;

#pragma mark - 播放控制

- (void)play;
- (void)pause;
- (void)stop;
- (void)seekToSeconds:(double)seconds;
- (void)setRate:(double)rate;
- (void)rateWithCompletion:(void (^)(double rate))completion;
- (void)setVolume:(double)volume;
- (void)setMixWithOthers:(BOOL)enabled;
- (void)progress:(void (^)(double position, double duration, double buffered))completion;
- (void)stateWithCompletion:(void (^)(NSString *state))completion;
/// 当前播放意图（停止态为 NO），与先前命令同序在主线程读取
- (void)playWhenReadyWithCompletion:(void (^)(BOOL playWhenReady))completion;
- (void)updateMetaPlatform:(nullable NSString *)platform
                    itemId:(nullable NSString *)itemId
                     title:(nullable NSString *)title
                    artist:(nullable NSString *)artist
                   artwork:(nullable NSString *)artwork;
- (void)reset;

#pragma mark - 惰性解析编排（供 MFResourceLoader 回调）

/// loader 需要某 cacheKey 的真实源时调用：引擎 emit onResolveSource + 25s 超时，
/// 结果经 provideSource 回填后调 completion（url=nil 视为失败/取消）
- (void)resolveCacheKey:(NSString *)cacheKey completion:(MFResolveCompletion)completion;

/// JS resolver 回填（纯桥转发）；cacheByKey=NO 表示该资源与 cacheKey 不精确对应，绕过字节缓存
- (void)provideSourceRequestId:(NSInteger)requestId
                           url:(nullable NSString *)url
                       headers:(NSDictionary<NSString *, NSString *> *)headers
                    cacheByKey:(BOOL)cacheByKey;

/// 当前缓存开关（供 loader 每次抓取时读最新值，支持运行时切）
- (BOOL)cacheEnabledNow;

#pragma mark - 缓存 API

- (void)cacheSize:(void (^)(long long bytes))completion;
- (void)clearCache:(void (^)(void))completion;
- (void)removeCacheKey:(NSString *)cacheKey completion:(void (^)(void))completion;

@end

NS_ASSUME_NONNULL_END

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #754** (2026-12-09): **软件启动很慢**
  *Symptoms*: ### 提交前确认 / Before submitting  - [x] 已阅读 Q&A / I have read the FAQ (https://musicfree.catcat.work/qa/mobile.html) - [x] 问题与具体插件无关 / The problem is not caused by a specific plugin - [x] 已搜索过现有 issue，没有重复 / I searched existing issues and found no duplicate  ### 软件版本 / App version  0.6.2  ### 系统与设备 / OS and device  Android 16  Flyme 12.7.0.0A  魅族20pro  ### 问题描述 / What happened  软件启动慢  ### 复现步骤 / Steps to reproduce  我每次点开软件都得等很长时间才能进来  ### 错误报告 / Error report  ```text  ```  ### 截图或录屏 / Screenshots or recordings  _No response_

- **Issue #740** (2026-12-07): **雷电模拟器14安装完成x86_64最新版，启动错误**
  *Symptoms*: ### 提交前确认 / Before submitting  - [x] 已阅读 Q&A / I have read the FAQ (https://musicfree.catcat.work/qa/mobile.html) - [x] 问题与具体插件无关 / The problem is not caused by a specific plugin - [x] 已搜索过现有 issue，没有重复 / I searched existing issues and found no duplicate  ### 软件版本 / App version  1.0.1  ### 系统与设备 / OS and device  雷电模拟器 Android14  ### 问题描述 / What happened  雷电模拟器14安装完成x86_64最新版，启动错误  ### 复现步骤 / Steps to reproduce  雷电模拟器14安装完成x86_64最新版，打开就提示错误，无法启动  ### 错误报告 / Error report  ```text MusicFree 错误报告 版本 1.0.1 (400011) · android 14 · BKQ-AN10 设备标识 未知 时间 2026-12-07T01:31:56.373Z 页面 未知 来源 渲染异常  TypeError: Cannot read property 'checkIfDue' of undefined  --- 调用栈（请保持原样，改动会导致无法定位）--- TypeError: Cannot read property 'checkIfDue' of undefined     at anonymous (address at index.android.bundle:1:3703480)     at commitHookEffectListMount (address at index.android.bundle:1:1206569)     at commitPassiveMountOnFiber (address at index.android.bundle:1:1219650)     at recursivelyTraversePassiveMountEffects (address at index.android.bundle:1:1218621)     at commitPassiveMountOnFiber (address at index.android.bundle:1:1219677)     at recursivelyTraversePassiveMountEffects (address at index.android.bundle:1:1218621)     at commitPassiveMountOnFiber (address at index.android.bundle:1:1219625)     at recursivelyTraversePassiveMountEffects (address at index.android.bundle:1:1218621)     at commitPassiveMountOnFiber (address at index.android.bundle:1:1219677)     at recursivelyTraversePassiveMountEffects (a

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

### Incident Patch 1: `a218b759` (2026-12-11)
**Commit Message**: fix: Android 与 iOS 播放缓存按链接分桶 (#747)

* fix(player): 播放缓存按链接分桶，修复试听版缓存刷不掉和新旧文件拼接

* fix(player): iOS 播放缓存同样按链接分桶

* docs(changelog): 补播放缓存按链接分桶的修复条目

---------

Co-authored-by: maotoumao[bot] <[REDACTED_EMAIL]>

**File**: `android/app/src/main/java/fun/upup/musicfree/audio/AudioEngine.kt` (modified, +34/-6)
```diff
@@ -822,13 +822,22 @@ object AudioEngine {
     }
 
     /**
-     * 移除某 cacheKey 的缓存（progressive-only）。先 runOnMain 串在 configureCache 之后，再后台线程删(best-effort)；无论如何 cb 必回。
+     * 移除某 cacheKey 的缓存（progressive-only）：该 cacheKey 下各链接的桶（见 byteCacheKey），连同旧版只按 cacheKey 存的桶。
+     * 先 runOnMain 串在 configureCache 之后，再后台线程删(best-effort)；无论如何 cb 必回。
      * 注意：HLS/DASH 不落盘缓存（见 upstreamFor），无需清理。
      */
     fun removeCache(cacheKey: String, cb: () -> Unit) = runOnMain {
         cacheExecutor.execute {
             try {
-                simpleCache?.removeResource(cacheKey)
+                simpleCache?.let { c ->
+                    val prefix = cacheKey + BYTE_CACHE_KEY_SEPARATOR
+                    HashSet(c.keys).filter { it == cacheKey || it.startsWith(prefix) }.forEach { k ->
+                        try {
+                            c.removeResource(k)
+                        } catch (_: Exception) {
+                        }
+                    }
+                }
             } catch (_: Exception) {
             } finally {
                 cb()
@@ -1217,10 +1226,10 @@ object AudioEngine {
         // 类型不靠 URI 推断（占位 URI 无扩展名），按 streamType 显式选工厂，都包同一 resolving
         return when (item.streamType) {
             null, "progressive" ->
-                // progressive 单文件：整首归一个稳定 cacheKey（不按易变 resolved URL），作 customCacheKey 喂 SimpleCache
+                // progressive 单文件：字节缓存键在 resolver 里按 cacheKey + 解析出的链接摘要定（见 byteCacheKey）
                 ProgressiveMediaSource.Factory(resolving)
                     .setLoadErrorHandlingPolicy(loadErrorPolicy)
-                    .createMediaSource(placeholder.setCustomCacheKey(item.cacheKey).build())
+                    .createMediaSource(placeholder.build())
             "hls" ->
                 // HLS：占位 URI 解析一次拿到真实 .m3u8（resolver 用其 getUri 的已解析地址作分片相对基址）；
                 // 不落盘缓存，分片经 resolver 放行只做同 host header 隔离
@@ -1268,12 +1277,29 @@ object AudioEngine {
             dataSpec.buildUpon()
                 .setUri(resolvedUri)
                 .setHttpRequestHeaders(mergeHeaders(resolved.headers, dataSpec.httpRequestHeaders))
-                // 不精确的资源绕过字节缓存：按 cacheKey 会把不同文件拼进同一桶，按 URL 又会被同 URL 不同鉴权串用
-                .apply { if (!resolved.cacheByKey) setCustomData(RoutingDataSource.BYPASS_CACHE) }
+                // 精确的资源按 cacheKey + 链接分桶；不精确的（音质回退 / 相似歌）绕过字节缓存
+                .apply {
+                    if (resolved.cacheByKey) {
+                        setKey(byteCacheKey(cacheKey, resolved.url))
+                    } else {
+                        setCustomData(RoutingDataSource.BYPASS_CACHE)
+                    }
+                }
                 .build()
         }
     }
 
+    /**
+     * 字节缓存键 = cacheKey + 解析出的链接的摘要。只按 cacheKey 分桶时，插件换了链接（试听版换成完整版、换了来源）
+     * 也会读到旧文件的字节：整首缓存过就一直播旧的，只缓存了一段就把新旧两个文件拼在一起。带上链接后换链接即换桶，
+     * 旧桶交给 LRU 淘汰；同一链接在插件声明的有效期内重复播放仍命中缓存。带 cacheKey 防不同歌共用同一链接时串桶；
+     * 链接只存 SHA-256，免得带签名的完整链接写进缓存索引库
+     */
+    private fun byteCacheKey(cacheKey: String, url: String): String {
+        val digest = MessageDigest.getInstance("SHA-256").digest(url.toByteArray(Charsets.UTF_8))
+        return cacheKey + BYTE_CACHE_KEY_SEPARATOR + digest.joinToString("") { "%02x".format(it) }
+    }
+
     /** item headers 作 base，dataSpec 自带 headers 覆盖（一般为空）。 */
     private fun mergeHeaders(
         base: Map<String, String>,
@@ -1419,6 +1445,8 @@ object AudioEngine {
     /** 播放字节缓存目录（cacheDir 下）；改名即让旧缓存整体失效，旧名记进 LEGACY_AUDIO_CACHE_DIR 以便清理 */
     private const val AUDIO_CACHE_DIR = "audio-v2"
     private const val LEGACY_AUDIO_CACHE_DIR = "audio"
+    /** 字节缓存键里 cacheKey 与链接摘要之间的分隔符；cacheKey 是 JSON 编码、不含裸换行，按「cacheKey + 分隔符」前缀可找回同一首的所有桶 */
+    private const val BYTE_CACHE_KEY_SEPARATOR = "\n"
     private const val REMOTE_SKIP_WAKE_LOCK_TIMEOUT_MS = 10_000L
     private val NATIVE_PAUSE_REASONS = setOf(
         Player.PLAY_WHEN_READY_CHANGE_REASON_AUDIO_FOCUS_LOSS,
```

**File**: `changelog.md` (modified, +2/-0)
```diff
@@ -15,6 +15,7 @@
 - 修复部分模拟器上全新安装 1.0.1 后应用无法启动的问题（#740）
 - 修复逐字歌词中无时间戳的译文或音译遇到空行时错位的问题
 - 修复网络慢时安装插件或同步订阅失败、重试也失败的问题（#731）
+- 修复部分歌曲一直只播 30 秒试听或重播时提前切歌的问题
 
 ### 开发者
 
@@ -31,6 +32,7 @@
 - The app failed to launch after a fresh install of 1.0.1 on some emulators (#740)
 - Untimed translations or romanizations became misaligned at blank lines in word-by-word lyrics
 - Plugin installs or subscription syncs failed on slow connections, even after retrying (#731)
+- Some songs only played a 30-second preview or skipped to the next track early on replay
 
 ### Developers
 
```

**File**: `ios/MusicFree/audio/MFAudioEngine.mm` (modified, +1/-1)
```diff
@@ -526,7 +526,7 @@ - (void)clearCache:(void (^)(void))completion {
 }
 - (void)removeCacheKey:(NSString *)cacheKey completion:(void (^)(void))completion {
     [self runOnMain:^{
-        if (self.cache) [self.cache removeKey:cacheKey completion:^{ completion(); }];
+        if (self.cache) [self.cache removeCacheKey:cacheKey completion:^{ completion(); }];
         else completion();
     }];
 }
```

**File**: `ios/MusicFree/audio/MFMediaCache.h` (modified, +7/-1)
```diff
@@ -28,9 +28,15 @@ NS_ASSUME_NONNULL_BEGIN
 /// 某 offset 起的数据入盘 + 合并 range 元数据；触发 LRU 淘汰
 - (void)storeData:(NSData *)data forKey:(NSString *)key atOffset:(long long)offset;
 
+/// 字节缓存键 = cacheKey + 换行 + 链接的 SHA-256（与 Android 的 byteCacheKey 一致）。只按 cacheKey 存时，
+/// 插件换了链接（试听版换成完整版、换了来源）也会读到旧文件的字节；带上链接后换链接即换桶，旧桶交给 LRU 淘汰。
+/// 链接只存摘要，免得带签名的完整链接写进 .meta
++ (NSString *)byteKeyForCacheKey:(NSString *)cacheKey url:(NSString *)url;
+
 - (long long)totalBytes;
 - (void)clearWithCompletion:(nullable void (^)(void))completion;
-- (void)removeKey:(NSString *)key completion:(nullable void (^)(void))completion;
+/// 删掉某 cacheKey 的所有桶：各链接的桶，连同旧版只按 cacheKey 存的桶
+- (void)removeCacheKey:(NSString *)cacheKey completion:(nullable void (^)(void))completion;
 
 @end
 
```

**File**: `ios/MusicFree/audio/MFMediaCache.mm` (modified, +20/-2)
```diff
@@ -276,8 +276,26 @@ - (void)clearWithCompletion:(nullable void (^)(void))completion {
     });
 }
 
-- (void)removeKey:(NSString *)key completion:(nullable void (^)(void))completion {
-    dispatch_async(self.queue, ^{ [self removeKeyLocked:key]; if (completion) completion(); });
++ (NSString *)byteKeyForCacheKey:(NSString *)cacheKey url:(NSString *)url {
+    NSData *d = [url dataUsingEncoding:NSUTF8StringEncoding] ?: [NSData data];
+    unsigned char out[CC_SHA256_DIGEST_LENGTH];
+    CC_SHA256(d.bytes, (CC_LONG)d.length, out);
+    NSMutableString *s = [NSMutableString stringWithCapacity:cacheKey.length + 1 + CC_SHA256_DIGEST_LENGTH * 2];
+    [s appendString:cacheKey];
+    [s appendString:@"\n"];
+    for (int i = 0; i < CC_SHA256_DIGEST_LENGTH; i++) [s appendFormat:@"%02x", out[i]];
+    return s;
+}
+
+- (void)removeCacheKey:(NSString *)cacheKey completion:(nullable void (^)(void))completion {
+    dispatch_async(self.queue, ^{
+        // cacheKey 是 JSON 编码、不含裸换行，按「cacheKey + 换行」前缀找回同一首的所有桶
+        NSString *prefix = [cacheKey stringByAppendingString:@"\n"];
+        for (NSString *k in self.entries.allKeys) {
+            if ([k isEqualToString:cacheKey] || [k hasPrefix:prefix]) [self removeKeyLocked:k];
+        }
+        if (completion) completion();
+    });
 }
 
 - (void)removeKeyLocked:(NSString *)key {
```

**File**: `ios/MusicFree/audio/MFResourceLoader.mm` (modified, +7/-4)
```diff
@@ -26,6 +26,8 @@ @interface MFResourceLoader () <NSURLSessionDataDelegate>
 @property(nonatomic, copy) NSDictionary<NSString *, NSString *> *resolvedHeaders;
 /// 解析结果是否允许按 cacheKey 读写字节缓存
 @property(nonatomic, assign) BOOL resolvedCacheByKey;
+/// 字节缓存实际用的键：cacheKey + 解析出的链接摘要（见 MFMediaCache byteKeyForCacheKey:url:）
+@property(nonatomic, copy, nullable) NSString *byteCacheKey;
 
 @property(nonatomic, strong) NSMutableArray<AVAssetResourceLoadingRequest *> *waitingForResolve;
 /// 正在按偏移读本地文件的请求（失效时统一结算）
@@ -167,6 +169,7 @@ - (void)handleResolvedURL:(nullable NSString *)urlStr
     self.resolvedURL = url;
     self.resolvedHeaders = headers ?: @{};
     self.resolvedCacheByKey = cacheByKey;
+    self.byteCacheKey = [MFMediaCache byteKeyForCacheKey:self.cacheKey url:url.absoluteString];
     NSArray *waiting = [self.waitingForResolve copy];
     [self.waitingForResolve removeAllObjects];
     for (AVAssetResourceLoadingRequest *req in waiting) [self routeRequest:req];
@@ -384,7 +387,7 @@ - (void)startTaskForRequest:(AVAssetResourceLoadingRequest *)request {
         if (dr && !dr.requestsAllDataToEndOfResource) {
             long long start = dr.currentOffset;
             NSInteger len = (NSInteger)(dr.requestedOffset + dr.requestedLength - dr.currentOffset);
-            NSData *cached = len > 0 ? [self.cache cachedDataForKey:self.cacheKey offset:start length:len] : nil;
+            NSData *cached = len > 0 ? [self.cache cachedDataForKey:self.byteCacheKey offset:start length:len] : nil;
             if (cached) {
                 if (request.contentInformationRequest) [self fillContentInfoFromCache:request.contentInformationRequest];
                 [dr respondWithData:cached];
@@ -421,7 +424,7 @@ - (void)startTaskForRequest:(AVAssetResourceLoadingRequest *)request {
 /// 缓存命中时填 contentInformationRequest
 - (BOOL)fillContentInfoFromCache:(AVAssetResourceLoadingContentInformationRequest *)info {
     long long len = 0; NSString *type = nil;
-    if ([self.cache contentInfoForKey:self.cacheKey length:&len type:&type]) {
+    if ([self.cache contentInfoForKey:self.byteCacheKey length:&len type:&type]) {
         if (type) info.contentType = type;
         if (len > 0) info.contentLength = len;
         info.byteRangeAccessSupported = YES;
@@ -473,7 +476,7 @@ - (void)URLSession:(NSURLSession *)session
         if (request.contentInformationRequest) {
             [self fillContentInfo:request.contentInformationRequest fromResponse:response];
             if (canCache) {
-                [self.cache storeContentInfoForKey:self.cacheKey
+                [self.cache storeContentInfoForKey:self.byteCacheKey
                                             length:request.contentInformationRequest.contentLength
                                               type:request.contentInformationRequest.contentType];
             }
@@ -495,7 +498,7 @@ - (void)URLSession:(NSURLSession *)session
         if ([self.taskToCacheable[@(dataTask.taskIdentifier)] boolValue] && self.cache) {
             NSNumber *off = self.taskToWriteOffset[@(dataTask.taskIdentifier)];
             if (off) {
-                [self.cache storeData:data forKey:self.cacheKey atOffset:off.longLongValue];
+                [self.cache storeData:data forKey:self.byteCacheKey atOffset:off.longLongValue];
                 self.taskToWriteOffset[@(dataTask.taskIdentifier)] = @(off.longLongValue + (long long)data.length);
             }
         }
```

**File**: `src/core/player/sourceCache.ts` (modified, +1/-1)
```diff
@@ -21,7 +21,7 @@ export interface ResolvedSource {
 
 /**
  * 音源缓存键：platform + id + quality
- * 同一首歌不同音质分开缓存；也直接作为 AudioItem.cacheKey 交给原生（progressive 兼作 SimpleCache 分桶键）
+ * 同一首歌不同音质分开缓存；也直接作为 AudioItem.cacheKey 交给原生（progressive 的字节缓存再按解析出的链接细分）
  * 与 mediaKey 一样用 JSON 编码防撞键
  */
 export function sourceCacheKey(ref: MediaRef, quality: QualityKey): string {
```

---

### Incident Patch 2: `d9e3ccae` (2026-12-11)
**Commit Message**: fix: 修复播放问题并优化歌词字号 (#756)

* fix(player): 插件条目展示字段类型不对时，点歌没反应、播完一首就停 (#746, #751)

* fix(lyric): 平板、车机等大屏上歌词字号随屏幕放大 (#750)

* feat(floatingLyric): 桌面歌词卡字号档位扩到 32 (#750)

* docs(readme): 截图去掉状态栏里被放大的通知图标

---------

Co-authored-by: maotoumao[bot] <[REDACTED_EMAIL]>
Co-authored-by: 猫头猫 <[REDACTED_EMAIL]>

**File**: `changelog.md` (modified, +6/-0)
```diff
@@ -9,12 +9,15 @@
 ### 变更
 
 - 更新说明在条目左侧显示分类标签，条目间距也加大了。
+- 调整了桌面歌词卡的字号上限，歌词可以调得更大了（#750）
 
 ### 修复
 
 - 修复部分模拟器上全新安装 1.0.1 后应用无法启动的问题（#740）
 - 修复逐字歌词中无时间戳的译文或音译遇到空行时错位的问题
 - 修复网络慢时安装插件或同步订阅失败、重试也失败的问题（#731）
+- 修复播放队列里有些歌点了没反应、播完一首就停住的问题（#746、#751）
+- 修复平板、车机等大屏上歌词字号调到最大也看不清的问题（#750）
 - 修复部分歌曲一直只播 30 秒试听或重播时提前切歌的问题
 
 ### 开发者
@@ -26,12 +29,15 @@
 ### Changed
 
 - Update notes show category tags on the left and leave more space between entries.
+- The desktop lyrics card now has larger font size options (#750)
 
 ### Fixed
 
 - The app failed to launch after a fresh install of 1.0.1 on some emulators (#740)
 - Untimed translations or romanizations became misaligned at blank lines in word-by-word lyrics
 - Plugin installs or subscription syncs failed on slow connections, even after retrying (#731)
+- Some queued songs did not play when tapped, and playback stopped before the next song (#746, #751)
+- Lyrics were too small even at max size on tablets, car displays, and other large screens (#750)
 - Some songs only played a 30-second preview or skipped to the next track early on replay
 
 ### Developers
```

**File**: `src/core/config/index.test.ts` (modified, +2/-2)
```diff
@@ -257,14 +257,14 @@ describe('配置值域校验', () => {
 
     it('桌面歌词字号：类型是 number，故区间内的小数也合法（档位表只约束 UI 取值）', () => {
         expect(config.isValid('floatingLyric.desktop.fontSize', 12)).toBe(true);
-        expect(config.isValid('floatingLyric.desktop.fontSize', 24)).toBe(true);
+        expect(config.isValid('floatingLyric.desktop.fontSize', 32)).toBe(true);
         expect(config.isValid('floatingLyric.desktop.fontSize', 17.5)).toBe(
             true,
         );
         expect(config.isValid('floatingLyric.desktop.fontSize', 11.5)).toBe(
             false,
         );
-        expect(config.isValid('floatingLyric.desktop.fontSize', 24.5)).toBe(
+        expect(config.isValid('floatingLyric.desktop.fontSize', 32.5)).toBe(
             false,
         );
     });
```

**File**: `src/core/config/types.ts` (modified, +1/-1)
```diff
@@ -290,7 +290,7 @@ export const configRules = {
     'floatingLyric.mode': oneOf('desktop', 'statusBar'),
     'floatingLyric.textColor': stringMatching(/^#[0-9a-f]{6}([0-9a-f]{2})?$/i),
     // 值域比档位表宽：档位是 UI 的取值手段，能正常渲染的范围由此把关（原生另有 clamp）
-    'floatingLyric.desktop.fontSize': numberInRange(12, 24),
+    'floatingLyric.desktop.fontSize': numberInRange(12, 32),
     'floatingLyric.desktop.backgroundOpacity': numberInRange(0, 0.9),
     'floatingLyric.desktop.positionY': isUnitInterval,
     'floatingLyric.desktop.locked': isBoolean,
```

**File**: `src/core/floatingLyric/index.ts` (modified, +5/-2)
```diff
@@ -36,8 +36,11 @@ const FLOATING_LYRIC_KEYS = [
     'lyric.showTranslation',
 ] as const satisfies readonly ConfigKey[];
 
-/** 桌面歌词卡字号档位（dp，严格递增）：档位表是产品策略，原生只按当前值的下标取相邻项；设置面板共用同一份 */
-export const DESKTOP_FONT_SIZE_STEPS = [14, 16, 18, 21, 24] as const;
+/**
+ * 桌面歌词卡字号档位（dp，严格递增）：档位表是产品策略，原生只按当前值的下标取相邻项；设置面板共用同一份
+ * 上限 32：0.x 悬浮歌词在常见手机上最大约 31（#750 反馈范围变窄）
+ */
+export const DESKTOP_FONT_SIZE_STEPS = [14, 16, 18, 21, 24, 28, 32] as const;
 
 /** 状态栏条字号档位（dp，严格递增）：单行且贴顶，整体比卡片小一档 */
 export const STATUS_BAR_FONT_SIZE_STEPS = [12, 13, 14, 16, 18] as const;
```

**File**: `src/core/player/nativeDisplay.ts` (added, +28/-0)
```diff
@@ -0,0 +1,28 @@
+/**
+ * 交给原生音频引擎的展示字段（通知栏 / 锁屏 / 车机）
+ *
+ * 原生按固定类型读这些字段（Android toSlotItem 用 getString / getDouble），类型不对会拒掉整次 setAudio / setNext，
+ * JS 侧表现为点歌没反应、播完一首就停（#746、#751）。插件条目和 0.x 迁移来的歌单都不保证这些字段的类型，
+ * 这里把类型不对的字段丢掉：只影响通知栏显示，不改队列 / 歌单里存的数据
+ */
+import { isFiniteNumber, isString } from '@/utils/guards';
+
+import type { AudioItem } from '@/native/audioEngine';
+import type { MusicItem } from '@/types';
+
+/** 原生 AudioItem 上的展示字段 */
+type NativeDisplayFields = Pick<
+    AudioItem,
+    'title' | 'artist' | 'album' | 'artwork' | 'duration'
+>;
+
+/** 取 item 的展示字段，string 字段不是字符串、duration 不是有限数的一律丢掉 */
+export function nativeDisplayFields(item: MusicItem): NativeDisplayFields {
+    return {
+        title: isString(item.title) ? item.title : undefined,
+        artist: isString(item.artist) ? item.artist : undefined,
+        album: isString(item.album) ? item.album : undefined,
+        artwork: isString(item.artwork) ? item.artwork : undefined,
+        duration: isFiniteNumber(item.duration) ? item.duration : undefined,
+    };
+}
```

**File**: `src/core/player/slots.nativeDisplay.test.ts` (added, +299/-0)
```diff
@@ -0,0 +1,299 @@
+/**
+ * #746 / #751 回归：队列里有展示字段类型不对的歌（插件条目、0.x 迁移来的歌单）时，下发给原生的只有合法字段，
+ * 点歌、自然续播、补充元数据都不再被原生拒掉
+ * 假原生按 Android NativeAudioEngineModule.toSlotItem 的规则校验类型：string 字段必须是字符串、duration 必须是数字，
+ * 否则以 E_BAD_ITEM 拒绝整次调用
+ */
+const mockNative = { playWhenReady: false, stopped: false, state: 'idle' };
+
+function mockRejectIfMalformed(item: unknown): void {
+    if (item === null || item === undefined) {
+        return;
+    }
+    const m = item as Record<string, unknown>;
+    const ok = (key: string, type: 'string' | 'number') =>
+        m[key] === undefined || m[key] === null || typeof m[key] === type;
+    const valid =
+        typeof m.platform === 'string' &&
+        typeof m.id === 'string' &&
+        ['cacheKey', 'streamType', 'title', 'artist', 'album', 'artwork'].every(
+            key => ok(key, 'string'),
+        ) &&
+        ok('duration', 'number') &&
+        ok('slotId', 'number');
+    if (!valid) {
+        throw Object.assign(new Error('malformed item'), {
+            code: 'E_BAD_ITEM',
+        });
+    }
+}
+
+jest.mock('@/infra/device', () => ({ os: 'android' }));
+jest.mock('@/native/audioEngine', () => ({
+    audioEngine: {
+        setup: jest.fn(async () => undefined),
+        setAudio: jest.fn(
+            async (item: unknown, autoPlay: boolean, next: unknown) => {
+                mockRejectIfMalformed(item);
+                mockRejectIfMalformed(next);
+                mockNative.playWhenReady = autoPlay;
+                mockNative.stopped = false;
+                mockNative.state = autoPlay ? 'playing' : 'paused';
+            },
+        ),
+        setNext: jest.fn(async (next: unknown) => {
+            mockRejectIfMalformed(next);
+        }),
+        updateMeta: jest.fn(async (item: unknown) => {
+            mockRejectIfMalformed(item);
+        }),
+        reset: jest.fn(async () => undefined),
+        play: jest.fn(async () => undefined),
+        pause: jest.fn(async () => undefined),
+        stop: jest.fn(async () => undefined),
+        getPlayWhenReady: jest.fn(
+            async () => mockNative.playWhenReady && !mockNative.stopped,
+        ),
+        getState: jest.fn(async () => mockNative.state),
+        seekTo: jest.fn(async () => undefined),
+        setRate: jest.fn(async () => undefined),
+        setSourceResolver: jest.fn(() => () => undefined),
+        onAudioEnd: jest.fn(() => () => undefined),
+        onStarted: jest.fn(() => () => undefined),
+        onError: jest.fn(() => () => undefined),
+        onEmbeddedArtwork: jest.fn(() => () => undefined),
+        onRemote: jest.fn(() => () => undefined),
+        onStateChange: jest.fn(() => () => undefined),
+        onProgress: jest.fn(() => () => undefined),
+    },
+    AudioErrorCode: {
+        Source: 'E_SOURCE',
+        Unsupported: 'E_UNSUPPORTED',
+        Resolve: 'E_RESOLVE',
+        Decode: 'E_DECODE',
+        Unknown: 'E_UNKNOWN',
+    },
+    isStoppedRejection: (e: unknown) =>
+        (e as { code?: unknown } | null)?.code === 'E_STOPPED',
+    PlaybackState: {
+        Idle: 'idle',
+        Playing: 'playing',
+        Paused: 'paused',
+        Stopped: 'stopped',
+    },
+    RemoteCommand: {
+        Next: 'next',
+        Prev: 'prev',
+        Stop: 'stop',
+        Play: 'play',
+        Pause: 'pause',
+    },
+    StreamType: { Progressive: 'progressive', Hls: 'hls', Dash: 'dash' },
+}));
+jest.mock('@/infra/timer', () => ({
+    delay: () => new Promise<void>(() => undefined),
+}));
+// slots → sourceCache → infra/storage 全是原生依赖；slots 只用到其中一个纯函数
+jest.mock('./sourceCache', () => ({
+    sourceCacheKey: (item: { platform: string; id: string }, quality: string) =>
+        `${item.platform}:${item.id}:${quality}`,
+}));
+
+import { audioEngine } from '@/native/audioEngine';
+
+import { nativeDisplayFields } from './nativeDisplay';
+import { PlayQueue } from './queue';
+import { SlotController } from './slots';
+import { RepeatMode } from './types';
+
+import type { SlotHooks } from './slots';
+import type { SourceResolver } from './sourceResolver';
+import type { AudioItem } from '@/native/audioEngine';
+import type { MusicItem } from '@/types';
+
+const engine = audioEngine as jest.Mocked<typeof audioEngine>;
+
+/** 构造一首歌；extra 可以塞类型不对的字段，模拟插件 / 0.x 迁移来的脏数据 */
+const track = (id: string, extra: Record<string, unknown> = {}): MusicItem =>
+    ({ platform: 'demo', id, title: `曲 ${id}`, ...extra } as MusicItem);
+
+function makeController(items: MusicItem[]) {
+    const queue = new PlayQueue();
+    queue.replace(items);
+    const hooks: SlotHooks = {
+        getRepeatMode: () => RepeatMode.Queue,
+        getPreferredQuality: () => 'standard',
+        stopOnError: () => false,
+        onCurrentChange: jest.fn(),
+        onPlaybackStarted: jest.fn(),
+        onEmbeddedArtwork: jest.fn(),
+        onStateChange: jest.fn(),
+        onProgress: jest.fn(),
+        onPauseAfterCurrentChange: jest.fn(),
+        onError: jest.fn(),
+   
```

**File**: `src/core/player/slots.ts` (modified, +5/-12)
```diff
@@ -16,6 +16,7 @@ import {
 } from '@/native/audioEngine';
 import { isLocalPlatform, isSameMediaRef, mediaKey } from '@/utils/media';
 
+import { nativeDisplayFields } from './nativeDisplay';
 import { sourceCacheKey, type SourceCache } from './sourceCache';
 import {
     RepeatMode,
@@ -399,13 +400,8 @@ export class SlotController {
             }
             // 原地更新展示字段、保 Slot 对象引用：错误恢复 / 自动跳歌按引用比较判 occurrence，替换对象会误判 stale
             // 不动 duration：时长归引擎实测（onProgress），不由 getMusicInfo 覆盖，避免双源漂移
-            cur.audioItem = {
-                ...cur.audioItem,
-                title: item.title,
-                artist: item.artist,
-                album: item.album,
-                artwork: item.artwork,
-            };
+            const { title, artist, album, artwork } = nativeDisplayFields(item);
+            cur.audioItem = { ...cur.audioItem, title, artist, album, artwork };
             cur.item = item;
             await audioEngine.updateMeta(cur.audioItem);
         });
@@ -1051,11 +1047,8 @@ export class SlotController {
                 slotId,
                 cacheKey,
                 streamType: this.#cache.getStreamType(cacheKey),
-                title: item.title,
-                artist: item.artist,
-                album: item.album,
-                artwork: item.artwork,
-                duration: item.duration,
+                // 类型不对的展示字段会让原生拒掉整次下发，只给合法的（#746）
+                ...nativeDisplayFields(item),
                 // 本地歌的内嵌封面走本地插件那条 TagLib 链路，原生不必再解一份落缓存
                 extractEmbeddedArtwork: !isLocalPlatform(item.platform),
             },
```

**File**: `src/pages/musicDetail/components/Backdrop.tsx` (modified, +5/-2)
```diff
@@ -21,6 +21,9 @@ interface BackdropProps {
 export const Backdrop = memo(function BackdropBase({ artwork }: BackdropProps) {
     const colors = useColors();
     const veil = colors.coverVeil;
+    // 插件给的封面不保证是字符串（#746）：不是非空字符串就不铺，免得图片组件遇到怪对象抛错
+    const uri =
+        typeof artwork === 'string' && artwork.trim() ? artwork : undefined;
     // LinearGradient 的 colors 要求「至少两项」的元组，故显式解构成定长。
     // 标注成四元组不是多余：`locations` 是整条转发过去的，而 LinearGradient 两个 prop
     // 的类型都是 `readonly [T, T, ...T[]]`，任意 ≥2 的长度都过——往 token 里加第 5 档
@@ -39,9 +42,9 @@ export const Backdrop = memo(function BackdropBase({ artwork }: BackdropProps) {
     ] as const;
     return (
         <View style={StyleSheet.absoluteFill} pointerEvents="none">
-            {artwork ? (
+            {uri ? (
                 <Image
-                    source={artwork}
+                    source={uri}
                     style={styles.art}
                     contentFit="cover"
                     blurRadius={BACKDROP_BLUR}
```

#### Recent Merged Pull Requests:
- **PR #756** (2026-12-11): fix: 修复播放问题并优化歌词字号 (@maotoumao[bot])
- **PR #747** (2026-12-11): fix: Android 与 iOS 播放缓存按链接分桶 (@maotoumao[bot])
- **PR #745** (2026-12-08): fix: 放宽插件源码与订阅请求超时 (@maotoumao[bot])
- **PR #743** (2026-12-07): fix: 外部存储不可写时回退内部目录 (@maotoumao[bot])
- **PR #741** (2026-12-07): docs(agents): changelog 条目沿用 0.x 更新日志的口吻 (@maotoumao[bot])
- **PR #739** (2026-12-07): fix(lyric): 结构化歌词的纯文本顶层译文 / 音译里，空行也占一行 (@maotoumao[bot])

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

## X. Android 与 iOS 播放缓存按链接分桶

**RULE**:
When implementing operations in `android/app/src/main/java/fun/upup/musicfree/audio/AudioEngine.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in maotoumao/MusicFree. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a218b759`: Android 与 iOS 播放缓存按链接分桶. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `android/app/src/main/java/fun/upup/musicfree/audio/AudioEngine.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
     * 移除某 cacheKey 的缓存（progressive-only）：该 cacheKey 下各链接的桶（见 byteCacheKey），连同旧版只按 cacheKey 存的桶。
     * 先 runOnMain 串在 configureCache 之后，再后台线程删(best-effort)；无论如何 cb 必回。
                simpleCache?.let { c ->
                    val prefix = cacheKey + BYTE_CACHE_KEY_SEPARATOR
                    HashSet(c.keys).filter { it == cacheKey || it.startsWith(prefix) }.forEach { k ->
                        try {
                            c.removeResource(k)
                        } catch (_: Exception) {
                        }
                    }
                }
                // progressive 单文件：字节缓存键在 resolver 里按 cacheKey + 解析出的链接摘要定（见 byteCacheKey）
                    .createMediaSource(placeholder.build())
                // 精确的资源按 cacheKey + 链接分桶；不精确的（音质回退 / 相似歌）绕过字节缓存
                .apply {
                    if (resolved.cacheByKey) {
                        setKey(byteCacheKey(cacheKey, resolved.url))
                    } else {
                        setCustomData(RoutingDataSource.BYPASS_CACHE)
                    }
                }
    /**
     * 字节缓存键 = cacheKey + 解析出的链接的摘要。只按 cacheKey 分桶时，插件换了链接（试听版换成完整版、换了来源）
     * 也会读到旧文件的字节：整首缓存过就一直播旧的，只缓存了一段就把新旧两个文件拼在一起。
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
     * 移除某 cacheKey 的缓存（progressive-only）。先 runOnMain 串在 configureCache 之后，再后台线程删(best-effort)；无论如何 cb 必回。
                simpleCache?.removeResource(cacheKey)
                // progressive 单文件：整首归一个稳定 cacheKey（不按易变 resolved URL），作 customCacheKey 喂 SimpleCache
                    .createMediaSource(placeholder.setCustomCacheKey(item.cacheKey).build())
                // 不精确的资源绕过字节缓存：按 cacheKey 会把不同文件拼进同一桶，按 URL 又会被同 URL 不同鉴权串用
                .apply { if (!resolved.cacheByKey) setCustomData(RoutingDataSource.BYPASS_CACHE) }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a218b759` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
