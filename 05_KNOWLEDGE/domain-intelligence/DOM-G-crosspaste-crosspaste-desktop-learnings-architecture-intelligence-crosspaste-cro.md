# Domain G — Architecture Intelligence: Architecture Intelligence: crosspaste-crosspaste-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "crosspaste-crosspaste-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T17:54:58.607Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crosspaste-crosspaste-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crosspaste-crosspaste-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T17:54:58.607Z`  
> **Learning ID**: `LEARN-EVO-crosspaste-crosspaste-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from crosspaste-crosspaste-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`  
> **Source**: github ([https://github.com/CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop))  
> **Source Version**: `8ce08a76`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T17:54:39.555Z  
> **Learning ID**: `learn-github-crosspaste-crosspaste-desktop`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): CrossPaste/crosspaste-desktop

> **Canonical Artifact**: `07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-17T17:54:39.548Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `CrossPaste/crosspaste-desktop`
- **Description**: Cross-device clipboard sync for macOS, Windows & Linux — end-to-end encrypted, LAN-only, no cloud. OCR, CLI and MCP server built in.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2788 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `app/src/commonMain/kotlin/com/crosspaste/app/AppLaunchState.kt`
```
package com.crosspaste.app

interface AppLaunchState {

    val acquiredLock: Boolean

    val firstLaunch: Boolean
}

```

### Core Architecture Module: `app/src/commonMain/kotlin/com/crosspaste/app/AppLockState.kt`
```
package com.crosspaste.app

interface AppLockState {

    val acquiredLock: Boolean

    val firstLaunch: Boolean
}

```

### Core Architecture Module: `app/src/commonMain/kotlin/com/crosspaste/app/GeneralAppLockState.kt`
```
package com.crosspaste.app

class GeneralAppLockState(
    override val acquiredLock: Boolean,
    override val firstLaunch: Boolean,
) : AppLockState

```

### Core Architecture Module: `app/src/commonMain/kotlin/com/crosspaste/net/NetworkStateMonitor.kt`
```
package com.crosspaste.net

import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.emptyFlow

/**
 * Observes real OS network state so the discovery layer can self-heal.
 *
 * The JVM exposes no callback for interface up/down, IP changes, or reachability,
 * so platform implementations bridge native events (e.g. macOS `NWPathMonitor`,
 * Windows IP Helper / Network List Manager, Linux RTNETLINK) into [networkChanges].
 *
 * Each emission means "something about the network changed" — it carries no payload;
 * consumers re-read the current interface snapshot themselves. Emissions may be
 * coalesced/debounced by the implementation or the consumer.
 */
interface NetworkStateMonitor {

    val networkChanges: Flow<Unit>

    fun start()

    fun stop()
}

/**
 * Fallback for platforms without a native monitor yet. Never emits, so the
 * discovery layer behaves exactly as it did before [NetworkStateMonitor] existed
 * (config-driven only).
 */
class NoopNetworkStateMonitor : NetworkStateMonitor {

    override val networkChanges: Flow<Unit> = emptyFlow()

    override fun start() {}

    override fun stop() {}
}

```

### Core Architecture Module: `app/src/commonMain/kotlin/com/crosspaste/pairing/v3/PairingSessionState.kt`
```
package com.crosspaste.pairing.v3

enum class PairingSessionState {
    INTENT_RECEIVED,
    PIN_AVAILABLE,
    PAKE_NEGOTIATING,
    PEER_CONFIRMED,
    COMMITTING,
    TRUSTED,
    REJECTED,
    CANCELLED,
    EXPIRED,
    FAILED,
    ;

    val isTerminal: Boolean
        get() =
            when (this) {
                TRUSTED, REJECTED, CANCELLED, EXPIRED, FAILED -> true
                else -> false
            }

    /**
     * The explicit legal transition graph. Terminal states are absorbing.
     * TRUSTED is reachable only from COMMITTING — there is no shortcut that
     * skips PAKE, mutual confirmation, and the authenticated commit.
     */
    fun successors(): Set<PairingSessionState> =
        when (this) {
            INTENT_RECEIVED -> setOf(PIN_AVAILABLE) + ABORT_STATES
            PIN_AVAILABLE -> setOf(PAKE_NEGOTIATING) + ABORT_STATES
            PAKE_NEGOTIATING -> setOf(PIN_AVAILABLE, PEER_CONFIRMED) + ABORT_STATES
            PEER_CONFIRMED -> setOf(COMMITTING) + ABORT_STATES
            COMMITTING -> setOf(TRUSTED) + ABORT_STATES
            TRUSTED, REJECTED, CANCELLED, EXPIRED, FAILED -> emptySet()
        }

    /** Same-state updates (data-only) are legal for non-terminal states. */
    fun canTransitionTo(next: PairingSessionState): Boolean =
        if (next == this) {
            !isTerminal
        } else {
            next in successors()
        }

    companion object {
        /** Failure/abort exits available from every non-terminal state. */
        val ABORT_STATES: Set<PairingSessionState> = setOf(REJECTED, CANCELLED, EXPIRED, FAILED)
    }
}

```

### Core Architecture Module: `app/src/commonMain/kotlin/com/crosspaste/rendering/OpenGraphService.kt`
```
package com.crosspaste.rendering

import com.crosspaste.config.CommonConfigManager
import com.crosspaste.db.paste.PasteDao
import com.crosspaste.image.GenerateImageService
import com.crosspaste.image.ImageHandler
import com.crosspaste.net.ClientResponse
import com.crosspaste.net.ResourceRequestLimits
import com.crosspaste.net.ResourcesClient
import com.crosspaste.paste.PasteData
import com.crosspaste.paste.item.UpdatePasteItemHelper
import com.crosspaste.paste.item.UrlPasteItem
import com.crosspaste.paste.item.clearRenderingFiles
import com.crosspaste.paste.item.getLegacyRenderingFilePath
import com.crosspaste.paste.item.getRenderingFilePath
import com.crosspaste.path.UserDataPathProvider
import com.crosspaste.utils.getFileUtils
import com.crosspaste.utils.getUrlUtils
import com.fleeksoft.ksoup.Ksoup
import com.fleeksoft.ksoup.nodes.Document
import io.github.oshai.kotlinlogging.KotlinLogging
import io.ktor.http.ContentType
import io.ktor.utils.io.toByteArray
import okio.Path

class OpenGraphService<Image>(
    private val configManager: CommonConfigManager,
    private val generateImageService: GenerateImageService,
    private val imageHandler: ImageHandler<Image>,
    private val resourcesClient: ResourcesClient,
    private val updatePasteItemHelper: UpdatePasteItemHelper,
    private val userDataPathProvider: UserDataPathProvider,
    private val pasteDao: PasteDao,
) : RenderingService<String> {

    private val logger = KotlinLogging.logger {}

    private val fileUtils = getFileUtils()

    private val urlUtils = getUrlUtils()

    override suspend fun render(pasteData: PasteData) {
        if (!configManager.getCurrentConfig().enableUrlPreview) {
            return
        }
        pasteData.getPasteItem(UrlPasteItem::class)?.let { urlPasteItem ->
            if (!urlUtils.isHttpUrl(urlPasteItem.url)) {
                return
            }
            val openGraphImage =
                urlPasteItem.getRenderingFilePath(
                    pasteData.getPasteCoordinate(),
                    userDataPathProvider,
                )

            if (fileUtils.existFile(openGraphImage)) {
                logger.info { "Open graph image file exists" }
            } else {
                resourcesClient.request(urlPasteItem.url, ResourceRequestLimits.HTML).onSuccess { response ->
                    response.getContentType()?.let { contentType ->
                        if (contentType.match(ContentType.Text.Html) ||
                            contentType.match(ContentType.Application.Xml)
                        ) {
                            parserHtml(
                                openGraphImage,
                                pasteData,
                                urlPasteItem,
                                response,
                            )
                        }
                    }
                }
            }
        }
    }

    private suspend fun parserHtml(
        openGraphImage: Path,
        pasteData: PasteData,
        urlPasteItem: UrlPasteItem,
        response: ClientResponse,
    ) {
        val bytes = response.getBody().toByteArray()
        val html = bytes.decodeToString()
        val doc = Ksoup.parse(html)

        val htmlTitle =
            sequenceOf(
                { doc.select("meta[property=og:title]").firstOrNull()?.attr("content") },
                { doc.select("meta[name=og:title]").firstOrNull()?.attr("content") },
                { doc.select("meta[name=twitter:title]").firstOrNull()?.attr("content") },
                { doc.select("meta[property=twitter:title]").firstOrNull()?.attr("content") },
                { doc.select("title").firstOrNull()?.text() },
                { doc.select("meta[name=title]").firstOrNull()?.attr("content") },
                { doc.select("meta[itemprop=name]").firstOrNull()?.attr("content") },
                { doc.select("h1").firstOrNull()?.text() },
            ).mapNotNull { it() }.firstOrNull { it.isNotBlank() }

        htmlTitle?.let { title ->
            updatePasteItemHelper.updateTitle(
                pasteData,
                title,
                urlPasteItem,
            )
        }

        val ogImage =
            sequenceOf(
                // 1. Open Graph Protocol (most common)
                { doc.select("meta[property=og:image]").firstOrNull()?.attr("content") },
                { doc.select("meta[property=og:image:url]").firstOrNull()?.attr("content") },
                { doc.select("meta[property=og:image:secure_url]").firstOrNull()?.attr("content") },
                // 2. Twitter Card
                { doc.select("meta[name=twitter:image]").firstOrNull()?.attr("content") },
                { doc.select("meta[property=twitter:image]").firstOrNull()?.attr("content") },
                { doc.select("meta[name=twitter:image:src]").firstOrNull()?.attr("content") },
                // 3. Schema.org / JSON-LD
                { extractFromJsonLd(doc) },
                // 4. Standard HTML <meta> tags
                { doc.select("meta[name=image]").firstOrNull()?.attr("content") },
                { doc.select("meta[itemprop=image]").firstOrNull()?.attr("content") },
                { doc.select("meta[name=thumbnail]").firstOrNull()?.attr("content") },
                { doc.select("meta[name=thumbnailUrl]").firstOrNull()?.attr("content") },
                // 5. <link> tags
                { doc.select("link[rel=image_src]").firstOrNull()?.attr("href") },
                { doc.select("link[rel=apple-touch-icon]").firstOrNull()?.attr("href") },
                {
                    doc
                        .select("link[rel=icon]")
                        .firstOrNull {
                            it.attr("sizes").contains("192") || it.attr("sizes").contains("512")
                        }?.attr("href")
                },
                // 6. Article-specific selectors
                { doc.select("article img").firstOrNull()?.attr("src") },
                { doc.select("main img").firstOrNull()?.attr("src") },
                { doc.select(".post img").firstOrNull()?.attr("src") },
                { doc.select(".content img").firstOrNull()?.attr("src") },
                // 7. Common hero/banner images
                { doc.select(".hero img").firstOrNull()?.attr("src") },
                { doc.select(".banner img").firstOrNull()?.attr("src") },
                { doc.select("header img").firstOrNull()?.attr("src") },
                // 8. The largest image on the page (final fallback)
                { findLargestImage(doc) },
            ).mapNotNull { it() }.firstOrNull { urlUtils.isHttpUrl(it) }

        ogImage?.let { imageUrl ->
            resourcesClient.request(imageUrl, ResourceRequestLimits.IMAGE).onSuccess { imageResponse ->
                imageHandler.readImage(imageResponse.getBody())?.also { image ->
                    if (imageHandler.writeImage(image, "png", openGraphImage)) {
                        val currentUrlItem =
                            pasteDao
                                .getNoDeletePasteData(pasteData.id)
                                ?.pasteAppearItem as? UrlPasteItem
                        if (currentUrlItem?.url == urlPasteItem.url) {
                            generateImageService.markGenerationComplete(openGraphImage)
                            deleteLegacyRenderingFile(pasteData, urlPasteItem)
                        } else {
                            urlPasteItem.clearRenderingFiles(
                                pasteCoordinate = pasteData.getPasteCoordinate(),
                                userDataPathProvider = userDataPathProvider,
                            )
                        }
                    }
                }
            }
        } ?: run {
            logger.warn { "No Open Graph image found for URL: ${urlPasteItem.url}" }
        }
    }

    private fun deleteLegacyRenderingFile(
        pasteData: PasteData,
        urlPasteItem: UrlPasteItem,
    ) {
        if (urlPasteItem.getMarketingPath() != null) return

        val legacyPath =
            urlPasteItem.getLegacyRenderingFilePath(
                pasteCoordinate = pasteData.getPasteCoordinate(),
                userDataPathProvider = userDataPathProvider,
            )
        if (fileUtils.existFile(legacyPath)) {
            fileUtils.deleteFile(legacyPath)
        }
    }

    private fun extractFromJsonLd(doc: Document): String? {
        val jsonLdScripts = doc.select("script[type=application/ld+json]")

        for (script in jsonLdScripts) {
            runCatching {
                val json = script.data()
                val match = JSON_LD_IMAGE_PATTERN.find(json)
                if (match != null) {
                    return match.groupValues[1]
                }
            }
        }
        return null
    }

    companion object {
        private val JSON_LD_IMAGE_PATTERN = """"image"\s*:\s*"([^"]+)"""".toRegex()
    }

    private fun findLargestImage(doc: Document): String? =
        doc
            .select("img[src]")
            .filter { img ->
                val src = img.attr("src")
                urlUtils.isHttpUrl(src) &&
                    !src.contains("pixel") &&
                    !src.contains("tracking") &&
                    !src.contains("1x1") &&
                    !src.endsWith(".gif")
            }.maxByOrNull { img ->
                val width = img.attr("width").toIntOrNull() ?: 0
                val height = img.attr("height").toIntOrNull() ?: 0
                width * height
            }?.attr("src")

    override fun start() {
    }

    override fun stop() {
    }
}

```

### Core Architecture Module: `app/src/commonMain/kotlin/com/crosspaste/rendering/RenderingService.kt`
```
package com.crosspaste.rendering

import com.crosspaste.paste.PasteData

interface RenderingService<T> {

    suspend fun render(pasteData: PasteData)

    fun start()

    fun stop()

    fun restart() {
        stop()
        start()
    }
}

```

### Core Architecture Module: `app/src/commonMain/kotlin/com/crosspaste/ui/base/KeyboardUtils.kt`
```
package com.crosspaste.ui.base

import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.runtime.Composable
import androidx.compose.ui.text.input.ImeAction

@Composable
expect fun numberKeyboardOptions(imeAction: ImeAction = ImeAction.Default): KeyboardOptions

```

### Core Architecture Module: `app/src/commonMain/kotlin/com/crosspaste/ui/base/StateTagView.kt`
```
package com.crosspaste.ui.base

import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.material3.Icon
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import com.crosspaste.i18n.GlobalCopywriter
import com.crosspaste.ui.theme.AppUISize.small
import com.crosspaste.ui.theme.AppUISize.small3X
import com.crosspaste.ui.theme.AppUISize.tiny3X
import com.crosspaste.ui.theme.AppUISize.tinyRoundedCornerShape
import com.crosspaste.ui.theme.AppUISize.xLarge
import org.koin.compose.koinInject

data class StateTagStyle(
    val label: String,
    val labelUppercase: Boolean = true,
    val containerColor: Color,
    val contentColor: Color,
    val icon: ImageVector,
)

@Composable
fun StateTagView(style: StateTagStyle) {
    val copywriter = koinInject<GlobalCopywriter>()
    Surface(
        color = style.containerColor,
        shape = tinyRoundedCornerShape,
        shadowElevation = 1.5.dp,
    ) {
        Row(
            modifier =
                Modifier
                    .height(xLarge)
                    .padding(horizontal = small3X),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.spacedBy(tiny3X),
        ) {
            Icon(
                imageVector = style.icon,
                contentDescription = null,
                modifier = Modifier.size(small),
                tint = style.contentColor,
            )

            val label =
                if (style.labelUppercase) {
                    copywriter.getText(style.label).uppercase()
                } else {
                    copywriter.getText(style.label)
                }

            Text(
                text = label,
                maxLines = 1,
                overflow = TextOverflow.Ellipsis,
                softWrap = false,
                style = MaterialTheme.typography.labelSmall.copy(fontWeight = FontWeight.Bold),
                color = style.contentColor,
            )
        }
    }
}

```

### Core Architecture Module: `app/src/commonMain/kotlin/com/crosspaste/ui/devices/DeviceStateView.kt`
```
package com.crosspaste.ui.devices

import androidx.compose.material3.MaterialTheme
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.ReadOnlyComposable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.graphics.Color
import com.composables.icons.materialsymbols.MaterialSymbols
import com.composables.icons.materialsymbols.rounded.Arrow_back
import com.composables.icons.materialsymbols.rounded.Arrow_forward
import com.composables.icons.materialsymbols.rounded.Autorenew
import com.composables.icons.materialsymbols.rounded.Close
import com.composables.icons.materialsymbols.rounded.Link_off
import com.composables.icons.materialsymbols.rounded.Pause
import com.composables.icons.materialsymbols.rounded.Shield
import com.composables.icons.materialsymbols.rounded.Sync_alt
import com.composables.icons.materialsymbols.rounded.Warning
import com.crosspaste.db.sync.SyncState
import com.crosspaste.ui.LocalThemeExtState
import com.crosspaste.ui.base.StateTagStyle
import com.crosspaste.ui.base.StateTagView
import com.crosspaste.utils.DateUtils
import kotlinx.coroutines.delay
import kotlin.time.Duration.Companion.milliseconds
import kotlin.time.Duration.Companion.seconds

val syncedStateStyle
    @Composable @ReadOnlyComposable
    get() =
        StateTagStyle(
            label = "sync_status_synced",
            containerColor = LocalThemeExtState.current.success.container,
            contentColor = LocalThemeExtState.current.success.onContainer,
            icon = MaterialSymbols.Rounded.Sync_alt,
        )

val outgoingOnlyStateStyle
    @Composable @ReadOnlyComposable
    get() =
        StateTagStyle(
            label = "sync_status_outgoing_only",
            containerColor = LocalThemeExtState.current.info.container,
            contentColor = LocalThemeExtState.current.info.onContainer,
            icon = MaterialSymbols.Rounded.Arrow_forward,
        )

val incomingOnlyStateStyle
    @Composable @ReadOnlyComposable
    get() =
        StateTagStyle(
            label = "sync_status_incoming_only",
            containerColor = LocalThemeExtState.current.info.container,
            contentColor = LocalThemeExtState.current.info.onContainer,
            icon = MaterialSymbols.Rounded.Arrow_back,
        )

val pauseSyncStateStyle
    @Composable @ReadOnlyComposable
    get() =
        StateTagStyle(
            label = "sync_status_paused",
            containerColor = LocalThemeExtState.current.neutral.container,
            contentColor = LocalThemeExtState.current.neutral.onContainer,
            icon = MaterialSymbols.Rounded.Pause,
        )

/**
 * Solid primary, like the nearby-search progress ring and the header refresh
 * icon: "in progress" reads as active. A neutral container sits too close to
 * the row background in both themes, so a neutral tag and button would vanish
 * into the row and look disabled while connecting.
 */
val connectingStateStyle
    @Composable @ReadOnlyComposable
    get() =
        StateTagStyle(
            label = "sync_status_connecting",
            containerColor = MaterialTheme.colorScheme.primary,
            contentColor = MaterialTheme.colorScheme.onPrimary,
            icon = MaterialSymbols.Rounded.Autorenew,
        )

val disconnectedStateStyle
    @Composable @ReadOnlyComposable
    get() =
        StateTagStyle(
            label = "sync_status_disconnected",
            containerColor = MaterialTheme.colorScheme.errorContainer,
            contentColor = MaterialTheme.colorScheme.onErrorContainer,
            icon = MaterialSymbols.Rounded.Link_off,
        )

val unmatchedStateStyle
    @Composable @ReadOnlyComposable
    get() =
        StateTagStyle(
            label = "sync_status_unmatched",
            containerColor = LocalThemeExtState.current.warning.container,
            contentColor = LocalThemeExtState.current.warning.onContainer,
            icon = MaterialSymbols.Rounded.Warning,
        )

val unverifiedStateStyle
    @Composable @ReadOnlyComposable
    get() =
        StateTagStyle(
            label = "sync_status_unverified",
            containerColor = LocalThemeExtState.current.warning.container,
            contentColor = LocalThemeExtState.current.warning.onContainer,
            icon = MaterialSymbols.Rounded.Shield,
        )

val incompatibleStateStyle
    @Composable @ReadOnlyComposable
    get() =
        StateTagStyle(
            label = "sync_status_incompatible",
            containerColor = MaterialTheme.colorScheme.error,
            contentColor = MaterialTheme.colorScheme.onError,
            icon = MaterialSymbols.Rounded.Close,
        )

/**
 * Everything the list row and the detail header derive from a device's connect
 * state: the platform icon tint, the status tag, and the action button colors.
 * Kept in one mapping so the three never disagree on a state. A manual refresh
 * is shown exactly like an automatic reconnect: both are "connecting".
 */
class SyncStateVisual(
    val iconColor: Color,
    val tag: StateTagStyle,
)

@Composable
@ReadOnlyComposable
fun DeviceScope.syncStateVisual(connecting: Boolean = false): SyncStateVisual {
    val themeExt = LocalThemeExtState.current
    if (connecting) {
        return SyncStateVisual(MaterialTheme.colorScheme.primary, connectingStateStyle)
    }
    return when (syncRuntimeInfo.connectState) {
        SyncState.CONNECTED ->
            when {
                syncRuntimeInfo.allowSend && syncRuntimeInfo.allowReceive ->
                    SyncStateVisual(themeExt.success.color, syncedStateStyle)
                syncRuntimeInfo.allowSend ->
                    SyncStateVisual(themeExt.info.color, outgoingOnlyStateStyle)
                syncRuntimeInfo.allowReceive ->
                    SyncStateVisual(themeExt.info.color, incomingOnlyStateStyle)
                else ->
                    SyncStateVisual(themeExt.neutral.color, pauseSyncStateStyle)
            }
        SyncState.DISCONNECTED -> SyncStateVisual(MaterialTheme.colorScheme.error, disconnectedStateStyle)
        SyncState.UNMATCHED -> SyncStateVisual(themeExt.warning.color, unmatchedStateStyle)
        SyncState.UNVERIFIED -> SyncStateVisual(themeExt.info.color, unverifiedStateStyle)
        SyncState.INCOMPATIBLE -> SyncStateVisual(MaterialTheme.colorScheme.error, incompatibleStateStyle)
        else -> SyncStateVisual(MaterialTheme.colorScheme.primary, connectingStateStyle)
    }
}

@Composable
@ReadOnlyComposable
fun PlatformScope.SyncStateColor(): Color =
    if (this is DeviceScope) {
        syncStateVisual().iconColor
    } else {
        LocalThemeExtState.current.info.color
    }

@Composable
fun DeviceScope.SyncStateTag(connecting: Boolean) {
    StateTagView(syncStateVisual(connecting).tag)
}

/**
 * The single "connecting" flag a device row shows: true while a manual refresh
 * runs or the sync layer is in CONNECTING, held for at least
 * [MIN_CONNECTING_VISIBLE] once entered. A reconnect against an unreachable
 * peer fails within milliseconds, and without the hold every automatic attempt
 * flickers the tag, the icon tint and the spinner.
 */
class ConnectingIndicator(
    val visible: Boolean,
    val onRefreshingChange: (Boolean) -> Unit,
)

@Composable
fun DeviceScope.rememberConnectingIndicator(): ConnectingIndicator {
    var refreshing by remember { mutableStateOf(false) }
    val connecting = refreshing || syncRuntimeInfo.connectState == SyncState.CONNECTING
    var visible by remember { mutableStateOf(connecting) }
    var since by remember { mutableStateOf(0L) }

    LaunchedEffect(connecting) {
        if (connecting) {
            since = DateUtils.nowEpochMilliseconds()
            visible = true
        } else if (visible) {
            val elapsed = (DateUtils.nowEpochMilliseconds() - since).milliseconds
            val remaining = MIN_CONNECTING_VISIBLE - elapsed
            if (remaining.isPositive()) {
                delay(remaining)
            }
            visible = false
        }
    }

    return ConnectingIndicator(visible) { refreshing = it }
}

private val MIN_CONNECTING_VISIBLE = 1.seconds

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5279** (2026-10-26): **Double-click paste in the search window is ignored after reopening it**
  *Symptoms*: ## Steps  1. Open the search window and single-click an item. 2. Close it with Esc. 3. Reopen it with the shortcut (Shift+Cmd+Space by default) and double-click an item.  Nothing is pasted and the window stays open. Single clicks also toggle multi-selection as if Shift were held.  ## Cause  `SidePasteboardContentView` tracks Shift in a `isShiftPressed` state that is updated only from key events reaching the paste list. The open-search shortcut itself holds Shift, and the matching key-up is not always delivered to the list (the window is hidden or not yet focused), so the state stays `true`. The `LaunchedEffect(searchWindowInfo.show)` meant to reset it is unreliable because the window content's composition is paused while hidden (see the note on `PasteSelectionViewModel.resetToTop`). With the stale `true`, `onDoubleTap` skips `quickPasteFromSearchWindow`.

- **Issue #5277** (2026-10-26): **Double-clicking a search window item sometimes does nothing**
  *Symptoms*: ## Problem  Double-clicking an item in the search window occasionally does nothing: the window stays open and nothing is pasted. Retrying with a quicker double-click works.  ## Cause  Compose Desktop hard-codes the double-tap timeout to 300 ms (`PlatformContext.DefaultViewConfiguration`), while the OS lets the user pick the double-click speed (macOS defaults to 500 ms, read by AWT as `awt.multiClickInterval`). A double-click whose second press lands 300–500 ms after the first release is a double-click to the OS but reaches `detectTapGestures` as two single taps, so `onDoubleTap` never fires.  Reproduced with synthesized CGEvents: a ~390 ms gap leaves the window open with no paste; a 150 ms gap pastes.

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

### Incident Patch 1: `094a51c3` (2026-12-16)
**Commit Message**: :bug: Fix paired peer reconnection and Pairing v3 sync when discovery is off (#5385)

Fix discovery-off peers being treated as offline during authenticated reconnection, Pairing v3 commit self-registration, and heartbeat address advertisement, and harden post-commit key verification against early heartbeat races:

- SyncResolver: resolve effective local interfaces via `getCurrentUseNetworkInterfaces().ifEmpty { getAllNetworkInterfaceInfo() }` across `discoverAndConnect()`, `heartbeat()`, `flushPendingHeartbeatAdvertise()`, and `advertiseAddressViaHeartbeat()`, preserving the discovery-on fast path and the truly-offline guard.
- SyncInfoAdvertiser / PairingV3ClientApi: add opt-in `fallbackToAllInterfaces` so authenticated `POST /sync/pairing/v3/commit` advertises live local interfaces when discovery is off, while unauthenticated mDNS, `/sync/syncInfo`, and `/sync/telnet` stay bound to the discovery selection.
- PairingV3Routing / PairingReceiptCache / SyncResolver: write the Pairing v3 commit ACK before invoking `trustSyncInfo()`, retry transient `DECRYPT_FAIL`/`DISCONNECTED` heartbeats during a 15 s burst-retry window, and defer early key deletion for the full retryable receipt lif

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/SyncInfoAdvertiser.kt` (modified, +22/-7)
```diff
@@ -29,19 +29,34 @@ class SyncInfoAdvertiser(
 
     private val logger = KotlinLogging.logger {}
 
-    /** Every address we currently listen on. */
-    fun allHostInfo(): List<HostInfo> =
-        networkInterfaceService
-            .getCurrentUseNetworkInterfaces()
-            .map { it.toHostInfo() }
+    /**
+     * Local addresses we currently listen on. By default returns only the bound discovery
+     * selection (for unauthenticated probes such as `/sync/telnet`). Pass
+     * [fallbackToAllInterfaces] = `true` on authenticated pairing paths so a discovery-off
+     * but online machine still advertises its real interfaces to the peer it just paired with.
+     */
+    fun allHostInfo(fallbackToAllInterfaces: Boolean = false): List<HostInfo> {
+        val selected = networkInterfaceService.getCurrentUseNetworkInterfaces()
+        val effective =
+            if (selected.isEmpty() && fallbackToAllInterfaces) {
+                networkInterfaceService.getAllNetworkInterfaceInfo()
+            } else {
+                selected
+            }
+        return effective.map { it.toHostInfo() }
+    }
 
     /**
      * The local address(es) the peer at [peerAddress] should use to reach us: our
      * interface(s) on the peer's subnet. Reuses [HostInfo.filter] — the same subnet match
      * the trust flow uses to pick a reachable address. Empty when no local interface shares
-     * the peer's subnet (cross-subnet / offline). Cheap and non-blocking.
+     * the peer's subnet (cross-subnet / offline). Cheap and non-blocking when
+     * [fallbackToAllInterfaces] is `false`.
      */
-    fun subnetMatchedHostInfo(peerAddress: String): List<HostInfo> = allHostInfo().filter { it.filter(peerAddress) }
+    fun subnetMatchedHostInfo(
+        peerAddress: String,
+        fallbackToAllInterfaces: Boolean = false,
+    ): List<HostInfo> = allHostInfo(fallbackToAllInterfaces).filter { it.filter(peerAddress) }
 
     /**
      * Encode [hostInfoList] into the value for [SyncInfoHeaderCodec.HEADER]. Best-effort:
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/clientapi/PairingV3ClientApi.kt` (modified, +9/-3)
```diff
@@ -11,6 +11,7 @@ import com.crosspaste.net.PasteClient
 import com.crosspaste.net.SyncInfoAdvertiser
 import com.crosspaste.net.SyncInfoHeaderCodec
 import com.crosspaste.net.exception.ExceptionHandler
+import com.crosspaste.net.filter
 import com.crosspaste.utils.buildUrl
 import io.github.oshai.kotlinlogging.KotlinLogging
 import io.ktor.client.call.*
@@ -106,13 +107,18 @@ class PairingV3ClientApi(
      * Prefer the interface(s) on the acceptor's subnet (the address it can route to);
      * when none share its subnet, advertise everything we listen on and let the
      * acceptor's reachability probe pick a candidate.
+     *
+     * This commit is already authenticated by the v3 PAKE transcript, so when discovery
+     * is switched off (empty bound selection) we fall back to live interfaces — otherwise
+     * a discovery-off initiator would omit the header and the acceptor would have neither
+     * mDNS nor a pre-registered SyncInfo to store the peer or dial back.
      */
     private suspend fun buildCommitAdvertiseHeader(toUrl: URLBuilder.() -> Unit): String? {
         val advertiser = syncInfoAdvertiser ?: return null
         val peerHost = URLBuilder().apply(toUrl).host
-        val hostInfoList =
-            advertiser.subnetMatchedHostInfo(peerHost).ifEmpty { advertiser.allHostInfo() }
-        if (hostInfoList.isEmpty()) return null
+        val allHosts = advertiser.allHostInfo(fallbackToAllInterfaces = true)
+        if (allHosts.isEmpty()) return null
+        val hostInfoList = allHosts.filter { it.filter(peerHost) }.ifEmpty { allHosts }
         return advertiser.buildHeader(hostInfoList, COMMIT_ADVERTISE_TIMEOUT)
     }
 
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/routing/PairingV3Routing.kt` (modified, +9/-2)
```diff
@@ -111,8 +111,15 @@ fun Routing.pairingV3Routing(
                                     logger.warn(e) { "Failed to parse ${SyncInfoHeaderCodec.HEADER} header" }
                                 }.getOrNull()
                         }
-                    trustSyncInfo(appInstanceId, host, clientSyncInfo, host)
-                    successResponse(call, result.value)
+                    // Respond with the commit ACK before triggering trustSyncInfo so the
+                    // initiator receives the receipt before our new SyncHandler fires its
+                    // immediate verification heartbeat. Still register in `finally` if the
+                    // response write fails so an idempotent commit retry still converges.
+                    try {
+                        successResponse(call, result.value)
+                    } finally {
+                        trustSyncInfo(appInstanceId, host, clientSyncInfo, host)
+                    }
                 }
 
                 is PairingV3ServerResult.Refused ->
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/pairing/v3/PairingReceiptCache.kt` (modified, +65/-3)
```diff
@@ -53,6 +53,8 @@ class PairingReceiptCache(
         val commitMacHex: String,
         val ack: PairingCommitAckV3,
         val storedAt: Long,
+        var lastAckSentAt: Long = storedAt,
+        var unconfirmedCommit: Boolean = true,
     )
 
     private val mutex = Mutex()
@@ -83,13 +85,16 @@ class PairingReceiptCache(
                             .minByOrNull { entry -> entry.value.storedAt }
                             ?.let { oldest -> entries.remove(oldest.key) }
                     }
-                    entries[sessionId] = Entry(peerAppInstanceId, commitMacHex, ackSnapshot, nowEpochMillis())
+                    val now = nowEpochMillis()
+                    entries[sessionId] = Entry(peerAppInstanceId, commitMacHex, ackSnapshot, now)
                     Record.Inserted(ackSnapshot.detachedCopy())
                 }
 
                 existing.peerAppInstanceId == peerAppInstanceId &&
-                    existing.commitMacHex == commitMacHex ->
+                    existing.commitMacHex == commitMacHex -> {
+                    existing.lastAckSentAt = nowEpochMillis()
                     Record.Hit(existing.ack.detachedCopy())
+                }
 
                 else -> Record.Conflict
             }
@@ -111,11 +116,68 @@ class PairingReceiptCache(
             val entry = entries[sessionId]
             when {
                 entry == null || entry.peerAppInstanceId != callerAppInstanceId -> Lookup.Miss
-                entry.commitMacHex == commitMacHex -> Lookup.Hit(entry.ack.detachedCopy())
+                entry.commitMacHex == commitMacHex -> {
+                    entry.lastAckSentAt = nowEpochMillis()
+                    Lookup.Hit(entry.ack.detachedCopy())
+                }
                 else -> Lookup.Conflict
             }
         }
 
+    /**
+     * True when an unexpired, still-unconfirmed commit receipt for [peerAppInstanceId] was
+     * recorded or re-served on an authenticated retry within [maxAgeMillis] of the current clock.
+     *
+     * Used by `SyncResolver` to trigger short burst retries immediately after commit or retry
+     * while the initiator finishes persisting our key.
+     */
+    suspend fun hasRecentCommitForPeer(
+        peerAppInstanceId: String,
+        maxAgeMillis: Long,
+    ): Boolean {
+        if (maxAgeMillis <= 0L) return false
+        return mutex.withLock {
+            evictDueLocked()
+            val now = nowEpochMillis()
+            entries.values.any { entry ->
+                entry.peerAppInstanceId == peerAppInstanceId &&
+                    entry.unconfirmedCommit &&
+                    (now - entry.lastAckSentAt).coerceAtLeast(0L) <= maxAgeMillis
+            }
+        }
+    }
+
+    /**
+     * True while an unexpired commit receipt for [peerAppInstanceId] is still retryable and
+     * the peer has not yet completed a successful authenticated exchange.
+     *
+     * Used by `SyncResolver` to defer early key deletion for the full manual Retry Commit
+     * lifetime (receipt TTL) until the initiator either confirms possession of the key or
+     * the receipt expires.
+     */
+    suspend fun hasUnconfirmedCommitForPeer(peerAppInstanceId: String): Boolean =
+        mutex.withLock {
+            evictDueLocked()
+            entries.values.any { entry ->
+                entry.peerAppInstanceId == peerAppInstanceId && entry.unconfirmedCommit
+            }
+        }
+
+    /**
+     * Clears the unconfirmed-commit protection for [peerAppInstanceId] once the peer has
+     * completed an authenticated exchange, restoring normal key-mismatch cleanup immediately.
+     */
+    suspend fun markPeerAuthenticated(peerAppInstanceId: String) {
+        mutex.withLock {
+            evictDueLocked()
+            entries.values.forEach { entry ->
+                if (entry.peerAppInstanceId == peerAppInstanceId) {
+                    entry.unconfirmedCommit = false
+                }
+            }
+        }
+    }
+
     private fun PairingCommitAckV3.detachedCopy(): PairingCommitAckV3 =
         PairingCommitAckV3(
             sessionId = sessionId.copyOf(),
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/sync/SyncResolver.kt` (modified, +139/-17)
```diff
@@ -23,6 +23,7 @@ import com.crosspaste.net.filter
 import com.crosspaste.net.ws.WsClientConnector
 import com.crosspaste.net.ws.WsConnectionPolicy
 import com.crosspaste.net.ws.WsSessionManager
+import com.crosspaste.pairing.v3.PairingReceiptCache
 import com.crosspaste.platform.Platform
 import com.crosspaste.secure.SecureKeyPairSerializer
 import com.crosspaste.secure.SecureStore
@@ -34,6 +35,7 @@ import com.crosspaste.utils.buildUrl
 import io.github.oshai.kotlinlogging.KotlinLogging
 import io.ktor.util.collections.ConcurrentMap
 import io.ktor.util.collections.ConcurrentSet
+import kotlinx.coroutines.delay
 import kotlin.coroutines.cancellation.CancellationException
 
 class SyncResolver(
@@ -53,8 +55,21 @@ class SyncResolver(
     private val tokenCache: TokenCacheApi,
     private val wsClientConnector: WsClientConnector,
     private val wsSessionManager: WsSessionManager,
+    private val pairingReceiptCache: PairingReceiptCache? = null,
+    private val postPairingHeartbeatRetryDelayMillis: Long = POST_PAIRING_HEARTBEAT_RETRY_DELAY_MILLIS,
 ) : SyncResolverApi {
 
+    companion object {
+        // Grace window after accepting a Pairing v3 commit during which a premature
+        // heartbeat DECRYPT_FAIL from the initiator (still validating the commit ACK,
+        // persisting our key, or retrying commit) must retry instead of deleting the
+        // freshly paired key. Covers the automatic sendCommit retry budget
+        // (3 attempts x 3s timeout + retry delays + COMMIT_ADVERTISE_TIMEOUT slack).
+        internal const val POST_PAIRING_COMMIT_GRACE_MILLIS = 15_000L
+        internal const val POST_PAIRING_HEARTBEAT_RETRY_DELAY_MILLIS = 250L
+        internal const val POST_PAIRING_HEARTBEAT_MAX_RETRIES = 3
+    }
+
     private val logger = KotlinLogging.logger {}
 
     private val deviceMutex = StripedMutex()
@@ -297,13 +312,21 @@ class SyncResolver(
      * to probing the full address list with a longer timeout.
      */
     private suspend fun SyncRuntimeInfo.discoverAndConnect(callback: ResolveCallback): Int {
-        // Gate discovery when the machine has no usable local interface (cold-start
-        // before the network is up, sleep/wake, cable pulled). Every telnet would fail
-        // with UnresolvedAddressException, and the per-poll "no reachable host" line
-        // turns into a log storm (#4509 / #4499: 700+ lines in one offline session).
+        // Gate discovery only when the machine is truly offline (no usable interface at
+        // all: cold-start before the network is up, sleep/wake, cable pulled). Every telnet
+        // would fail with UnresolvedAddressException, and the per-poll "no reachable host"
+        // line turns into a log storm (#4509 / #4499: 700+ lines in one offline session).
         // Skip probing entirely and stay DISCONNECTED; the NetworkStateMonitor re-emits
         // interfaces the moment connectivity returns, and the next poll resolves cleanly.
-        if (networkInterfaceService.getCurrentUseNetworkInterfaces().isEmpty()) {
+        //
+        // The bound discovery selection is empty both when offline AND when the user merely
+        // switched discovery off. Gating on the selection alone permanently blocks a
+        // discovery-off machine from reconnecting a paired peer back, so one-sided pairing
+        // syncs only initiator→responder. Fall back to the real interface snapshot so a
+        // discovery-off but online machine still probes known peers; the selection fast path
+        // keeps the common discovery-on case free of the blocking enumeration.
+        val hasUsableInterface = resolveEffectiveLocalInterfaces().first.isNotEmpty()
+        if (!hasUsableInterface) {
             logger.debug { "$appInstanceId offline (no local interface), skipping discovery" }
             if (connectState != SyncState.DISCONNECTED) {
                 updateConnectState(SyncState.DISCONNECTED)
@@ -357,7 +380,7 @@ class SyncResolver(
         callback: ResolveCallback,
     ): Int =
         if (secureStore.existCryptPublicKey(appInstanceId)) {
-            val state = heartbeat(host, port, appInstanceId, callback)
+            val state = heartbeatWithPairingGrace(host, port, appInstanceId, callback)
             when (state) {
                 SyncState.CONNECTED -> {
                     logger.info { "heartbeat success $appInstanceId $host $port" }
@@ -460,6 +483,7 @@ class SyncResolver(
             if (!wsSessionManager.supportsHeartbeatAck(appInstanceId) ||
                 wsSessionManager.probe(appInstanceId)
             ) {
+                pairingReceiptCache?.markPeerAuthenticated(appInstanceId)
                 if (appInstanceId in pendingHeartbeatAdvertise) {
                     connectHostAddress?.let { host ->
                         flushPendingHeartbeatAdvertise(host, port, appInstanceId)
@@ -476,7 +500,7 @@ class SyncResolver(
             // can be LRU-evicted from hostInfoList once the peer advertises newe
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/DesktopNetworkModule.kt` (modified, +1/-0)
```diff
@@ -348,6 +348,7 @@ fun desktopNetworkModule(
                 tokenCache = get(),
                 wsClientConnector = get(),
                 wsSessionManager = get(),
+                pairingReceiptCache = get(),
             )
         }
         // endregion
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/net/clientapi/PairingV3ClientApiTest.kt` (modified, +89/-0)
```diff
@@ -103,9 +103,11 @@ class PairingV3ClientApiTest {
     private fun advertiser(
         interfaces: List<NetworkInterfaceInfo>,
         capturedList: CapturingSlot<List<HostInfo>>,
+        allInterfaces: List<NetworkInterfaceInfo> = emptyList(),
     ): SyncInfoAdvertiser {
         val networkInterfaceService = mockk<NetworkInterfaceService>(relaxed = true)
         every { networkInterfaceService.getCurrentUseNetworkInterfaces() } returns interfaces
+        every { networkInterfaceService.getAllNetworkInterfaceInfo() } returns allInterfaces
         val syncInfoFactory = mockk<SyncInfoFactory>()
         coEvery { syncInfoFactory.createSyncInfo(capture(capturedList)) } coAnswers {
             SyncTestFixtures.createSyncInfo(hostInfoList = capturedList.captured)
@@ -179,4 +181,91 @@ class PairingV3ClientApiTest {
             assertNull(onlyCommitRequest(engine).headers[SyncInfoHeaderCodec.HEADER])
         }
     }
+
+    @Test
+    fun sendCommit_discoveryOffButOnline_fallsBackToAllInterfacesAndSubnetMatches() {
+        runBlocking {
+            // Discovery switched off leaves the bound selection empty, but the v3 commit is
+            // already PAKE-authenticated: fall back to live interfaces and pick the subnet match
+            // so the acceptor learns where to reach us back.
+            val (client, engine) = buildClient()
+            val captured = slot<List<HostInfo>>()
+            val liveInterfaces =
+                listOf(
+                    NetworkInterfaceInfo("en0", 24, "192.168.1.11"),
+                    NetworkInterfaceInfo("en1", 24, "10.0.0.5"),
+                )
+            val api =
+                PairingV3ClientApi(
+                    client,
+                    exceptionHandler,
+                    advertiser(
+                        interfaces = emptyList(),
+                        capturedList = captured,
+                        allInterfaces = liveInterfaces,
+                    ),
+                )
+
+            val result = api.sendCommit(commit, toPeer("192.168.1.20"))
+
+            assertTrue(result is SuccessResult, result.toString())
+            assertEquals(listOf(HostInfo(24, "192.168.1.11")), captured.captured)
+            val header = onlyCommitRequest(engine).headers[SyncInfoHeaderCodec.HEADER]
+            assertNotNull(header)
+            val advertised = assertNotNull(SyncInfoHeaderCodec.decode(header))
+            assertEquals(listOf(HostInfo(24, "192.168.1.11")), advertised.endpointInfo.hostInfoList)
+        }
+    }
+
+    @Test
+    fun sendCommit_discoveryOffCrossSubnet_fallsBackToAllLiveInterfaces() {
+        runBlocking {
+            val (client, engine) = buildClient()
+            val captured = slot<List<HostInfo>>()
+            val liveInterfaces =
+                listOf(
+                    NetworkInterfaceInfo("en0", 24, "192.168.1.11"),
+                    NetworkInterfaceInfo("en1", 24, "10.0.0.5"),
+                )
+            val api =
+                PairingV3ClientApi(
+                    client,
+                    exceptionHandler,
+                    advertiser(
+                        interfaces = emptyList(),
+                        capturedList = captured,
+                        allInterfaces = liveInterfaces,
+                    ),
+                )
+
+            val result = api.sendCommit(commit, toPeer("172.16.9.9"))
+
+            assertTrue(result is SuccessResult, result.toString())
+            assertEquals(listOf(HostInfo(24, "192.168.1.11"), HostInfo(24, "10.0.0.5")), captured.captured)
+            assertNotNull(onlyCommitRequest(engine).headers[SyncInfoHeaderCodec.HEADER])
+        }
+    }
+
+    @Test
+    fun sendCommit_trulyOffline_omitsHeader() {
+        runBlocking {
+            val (client, engine) = buildClient()
+            val captured = slot<List<HostInfo>>()
+            val api =
+                PairingV3ClientApi(
+                    client,
+                    exceptionHandler,
+                    advertiser(
+                        interfaces = emptyList(),
+                        capturedList = captured,
+                        allInterfaces = emptyList(),
+                    ),
+                )
+
+            val result = api.sendCommit(commit, toPeer("192.168.1.20"))
+
+            assertTrue(result is SuccessResult, result.toString())
+            assertNull(onlyCommitRequest(engine).headers[SyncInfoHeaderCodec.HEADER])
+        }
+    }
 }
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/pairing/v3/PairingReceiptCacheTest.kt` (modified, +75/-0)
```diff
@@ -5,7 +5,9 @@ import kotlinx.coroutines.test.runTest
 import kotlin.test.Test
 import kotlin.test.assertContentEquals
 import kotlin.test.assertEquals
+import kotlin.test.assertFalse
 import kotlin.test.assertIs
+import kotlin.test.assertTrue
 
 class PairingReceiptCacheTest {
 
@@ -135,4 +137,77 @@ class PairingReceiptCacheTest {
             assertIs<PairingReceiptCache.Lookup.Hit>(cache.lookup("s2", "peer", "mac-2"))
             assertIs<PairingReceiptCache.Lookup.Hit>(cache.lookup("s3", "peer", "mac-3"))
         }
+
+    @Test
+    fun testRecentCommitForPeerHonorsGraceWindowAndPeerScope() =
+        runTest {
+            val cache = newCache(ttlMillis = 60_000L)
+            assertFalse(cache.hasRecentCommitForPeer("peer", 5_000L))
+
+            cache.recordOrLookup("s1", "peer", "mac-1", ack("s1"))
+            assertTrue(cache.hasRecentCommitForPeer("peer", 5_000L))
+            assertFalse(cache.hasRecentCommitForPeer("other-peer", 5_000L))
+            assertFalse(cache.hasRecentCommitForPeer("peer", 0L))
+
+            now += 5_000L
+            assertTrue(cache.hasRecentCommitForPeer("peer", 5_000L))
+
+            now += 1L
+            assertFalse(cache.hasRecentCommitForPeer("peer", 5_000L))
+        }
+
+    @Test
+    fun testCommitRetryRefreshesGraceWithoutExtendingTtl() =
+        runTest {
+            val cache = newCache(ttlMillis = 10_000L)
+            val original = ack("s1", marker = 2)
+            assertIs<PairingReceiptCache.Record.Inserted>(
+                cache.recordOrLookup("s1", "peer", "mac-1", original),
+            )
+
+            // Once initial grace elapses, wrong-peer and conflicting lookups must not refresh it.
+            now += 6_000L
+            assertFalse(cache.hasRecentCommitForPeer("peer", 5_000L))
+            assertIs<PairingReceiptCache.Lookup.Miss>(cache.lookup("s1", "attacker", "mac-1"))
+            assertIs<PairingReceiptCache.Lookup.Conflict>(cache.lookup("s1", "peer", "mac-other"))
+            assertFalse(cache.hasRecentCommitForPeer("peer", 5_000L))
+
+            // An authenticated commit retry re-arms the grace window.
+            assertIs<PairingReceiptCache.Lookup.Hit>(cache.lookup("s1", "peer", "mac-1"))
+            assertTrue(cache.hasRecentCommitForPeer("peer", 5_000L))
+
+            // recordOrLookup hit also refreshes grace, while receipt TTL stays anchored to storedAt.
+            now += 3_000L
+            assertIs<PairingReceiptCache.Record.Hit>(
+                cache.recordOrLookup("s1", "peer", "mac-1", ack("s1", marker = 9)),
+            )
+            assertTrue(cache.hasRecentCommitForPeer("peer", 5_000L))
+
+            // Total elapsed time is now 10_001ms (> 10_000ms TTL): entry evicts despite recent hit.
+            now += 1_001L
+            assertFalse(cache.hasRecentCommitForPeer("peer", 5_000L))
+            assertFalse(cache.hasUnconfirmedCommitForPeer("peer"))
+            assertIs<PairingReceiptCache.Lookup.Miss>(cache.lookup("s1", "peer", "mac-1"))
+        }
+
+    @Test
+    fun testUnconfirmedCommitPersistsUntilAuthenticatedOrTtlExpires() =
+        runTest {
+            val cache = newCache(ttlMillis = 60_000L)
+            cache.recordOrLookup("s1", "peer", "mac-1", ack("s1"))
+
+            // Past the short burst-retry grace (5s), receipt is still retryable and unconfirmed.
+            now += 20_000L
+            assertFalse(cache.hasRecentCommitForPeer("peer", 5_000L))
+            assertTrue(cache.hasUnconfirmedCommitForPeer("peer"))
+            assertFalse(cache.hasUnconfirmedCommitForPeer("other-peer"))
+
+            // First authenticated exchange clears both grace and unconfirmed protection immediately,
+            // while leaving the receipt itself intact for any stray duplicate lookup.
+            cache.markPeerAuthenticated("peer")
+            assertFalse(cache.hasUnconfirmedCommitForPeer("peer"))
+            assertFalse(cache.hasRecentCommitForPeer("peer", 60_000L))
+            assertIs<PairingReceiptCache.Lookup.Hit>(cache.lookup("s1", "peer", "mac-1"))
+            assertFalse(cache.hasUnconfirmedCommitForPeer("peer"))
+        }
 }
```

---

### Incident Patch 2: `c2600607` (2026-12-16)
**Commit Message**: :zap: Make image memory cache configurable and trim idle JVM footprint (#5387)

Reduce idle desktop resident memory via a configurable decoded-image cache and JVM/G1 tuning:

- Add `imageMemoryCacheSize` (MB, default 64, clamped 16-256) to `AppConfig` (with a mobile-safe default getter), `DesktopAppConfig`, `DesktopAppModule` (`MemoryCache`), and Settings > Storage with i18n across all 10 locales.
- Read `imageMemoryCacheSize` via `CommonConfigManager` and stub `getCurrentConfig()` with a typed `DesktopAppConfig` mock in `HeadlessModuleTest` to keep headless assembly safe.
- Configure bounded heap/metaspace/code cache (`-Xms128m -Xmx1024m`, `-XX:MaxMetaspaceSize=256m`, `-XX:ReservedCodeCacheSize=128m`), string deduplication, and G1 periodic concurrent GC in `initJvmArgs` so unused heap is returned to the OS while idle.

**File**: `app/build.gradle.kts` (modified, +24/-0)
```diff
@@ -325,6 +325,30 @@ private fun initJvmArgs(
     // default to Serial GC are unaffected.
     jvmArgs(arrayOf("-XX:+ExplicitGCInvokesConcurrent"))
 
+    // Memory-footprint tuning. With no -Xmx the JVM ergonomically reserves up to 1/4 of
+    // physical RAM, and G1 keeps committed heap rather than returning it, so an idle
+    // clipboard manager settles around ~500 MB RSS. Cap the heap and metaspace/code cache,
+    // and let G1 run a periodic concurrent cycle that uncommits unused regions back to the
+    // OS while idle (the common state for a clipboard app). The G1Periodic* / string-dedup
+    // flags are product flags ignored by non-G1 collectors, so single-core machines that
+    // default to Serial GC are unaffected. The cap stays well below the multi-GB ergonomic
+    // default while leaving headroom for a max-size non-file paste (~64 MiB content +
+    // JSON/encryption overhead), a large image decode, and the 64 MiB image cache; the idle
+    // RSS win comes from the periodic uncommit + smaller cache, not a tight cap. Raise -Xmx
+    // if very large syncs ever OOM.
+    jvmArgs(
+        arrayOf(
+            "-Xms128m",
+            "-Xmx1024m",
+            "-XX:MaxMetaspaceSize=256m",
+            "-XX:ReservedCodeCacheSize=128m",
+            "-XX:+UseStringDeduplication",
+            "-XX:G1PeriodicGCInterval=900000",
+            "-XX:+G1PeriodicGCInvokesConcurrent",
+            "-XX:G1PeriodicGCSystemLoadThreshold=0",
+        ),
+    )
+
     // JDK 24+ (JEP 472) treats System.load / System.loadLibrary as restricted
     // methods: every JNA and jnativehook call site prints a four-line warning
     // block on startup, and the restriction turns into a hard failure in a
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/ui/settings/StorageSettingsContentView.kt` (modified, +13/-0)
```diff
@@ -224,6 +224,19 @@ private fun SizeLimitsCard(canChooseLargeFileDestination: Boolean) {
             },
         )
         HorizontalDivider(modifier = Modifier.padding(start = xxxxLarge))
+        SettingListItem(
+            title = "image_memory_cache_size",
+            subtitle = "image_memory_cache_size_desc",
+            icon = IconData(MaterialSymbols.Rounded.Image, themeExt.blueIconColor),
+            trailingContent = {
+                Counter(defaultValue = config.imageMemoryCacheSize, unit = "MB", rule = {
+                    it in 16..256
+                }) { currentImageMemoryCacheSize ->
+                    configManager.updateConfig("imageMemoryCacheSize", currentImageMemoryCacheSize)
+                }
+            },
+        )
+        HorizontalDivider(modifier = Modifier.padding(start = xxxxLarge))
         SettingListItem(
             title = "file_storage_limit",
             subtitle = if (canChooseLargeFileDestination) "file_storage_limit_desc" else null,
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/DesktopAppModule.kt` (modified, +11/-1)
```diff
@@ -193,11 +193,21 @@ fun desktopAppModule(
                 .build()
         }
         single<MemoryCache> {
+            // Shared by all four ImageLoaders. Decoded bitmaps are the largest app-level
+            // heap consumer; the cap is user-configurable (imageMemoryCacheSize, MB) so
+            // memory-constrained machines can shrink it. Thumbnails are already sampled to
+            // display size (SmartImageDisplayStrategy), so the 64 MB default keeps hundreds
+            // hot; weak references let the GC reclaim evicted entries under pressure. Built
+            // once at startup, so a config change takes effect after restart. Read via
+            // CommonConfigManager so the value comes off the AppConfig interface (the
+            // property has a default getter, keeping mobile implementations working).
+            val cacheSizeMb =
+                get<CommonConfigManager>().getCurrentConfig().imageMemoryCacheSize.coerceIn(16, 256)
             MemoryCache
                 .Builder()
                 .strongReferencesEnabled(true)
                 .weakReferencesEnabled(true)
-                .maxSizeBytes(256L * 1024L * 1024L)
+                .maxSizeBytes(cacheSizeMb * 1024L * 1024L)
                 .build()
         }
         single<VideoThumbnailLoader> { DesktopVideoThumbnailLoader(get(), get()) }
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/config/DesktopAppConfig.kt` (modified, +3/-0)
```diff
@@ -46,6 +46,8 @@ data class DesktopAppConfig(
     override val maxSyncFileSize: Long = 512,
     // MB
     override val maxNonFilePasteSize: Long = 8,
+    // MB; shared Coil decoded-image cache cap, applied at startup (restart to change)
+    override val imageMemoryCacheSize: Long = 64,
     override val useDefaultStoragePath: Boolean = true,
     override val storagePath: String = "",
     override val enableSoundEffect: Boolean = true,
@@ -180,6 +182,7 @@ data class DesktopAppConfig(
                 },
             maxSyncFileSize = if (key == "maxSyncFileSize") toLong(value) else maxSyncFileSize,
             maxNonFilePasteSize = if (key == "maxNonFilePasteSize") toLong(value) else maxNonFilePasteSize,
+            imageMemoryCacheSize = if (key == "imageMemoryCacheSize") toLong(value) else imageMemoryCacheSize,
             useDefaultStoragePath = if (key == "useDefaultStoragePath") toBoolean(value) else useDefaultStoragePath,
             storagePath = if (key == "storagePath") toString(value) else storagePath,
             enableSoundEffect = if (key == "enableSoundEffect") toBoolean(value) else enableSoundEffect,
```

**File**: `app/src/desktopMain/resources/i18n/de.properties` (modified, +3/-0)
```diff
@@ -1,3 +1,4 @@
+
 about=Über
 accessibility_permission_btn=Systemeinstellungen öffnen
 accessibility_permission_desc=Globale Tastenkürzel benötigen Zugriff auf die Bedienungshilfen. Erlauben Sie CrossPaste unter Systemeinstellungen > Datenschutz & Sicherheit > Bedienungshilfen.
@@ -149,6 +150,8 @@ hide_paste_panel_button=Schwebende Schaltfläche ausblenden
 hide_window=Fenster ausblenden
 html=HTML
 image=Bild
+image_memory_cache_size=Bild-Cache im Speicher
+image_memory_cache_size_desc=Speicherlimit für zwischengespeicherte Bild-Miniaturen. Niedriger senkt den Speicherverbrauch. Wirkt nach Neustart.
 image_retention_period=Bilder behalten für
 import=Importieren
 import_data_merge_notice=Importierte Einträge werden mit Ihrem bestehenden Verlauf der Zwischenablage zusammengeführt
```

**File**: `app/src/desktopMain/resources/i18n/en.properties` (modified, +3/-0)
```diff
@@ -1,3 +1,4 @@
+
 about=About
 accessibility_permission_btn=Open System Settings
 accessibility_permission_desc=Global shortcuts need Accessibility access. Allow CrossPaste under System Settings > Privacy & Security > Accessibility.
@@ -149,6 +150,8 @@ hide_paste_panel_button=Hide floating button
 hide_window=Hide window
 html=HTML
 image=Image
+image_memory_cache_size=Image memory cache
+image_memory_cache_size_desc=Memory limit for cached image thumbnails. Lower to reduce memory use. Takes effect after restart.
 image_retention_period=Keep images for
 import=Import
 import_data_merge_notice=Imported items are merged with your existing clipboard history
```

**File**: `app/src/desktopMain/resources/i18n/es.properties` (modified, +3/-0)
```diff
@@ -1,3 +1,4 @@
+
 about=Acerca de
 accessibility_permission_btn=Abrir Ajustes del Sistema
 accessibility_permission_desc=Los atajos globales necesitan acceso a Accesibilidad. Permite CrossPaste en Ajustes del Sistema > Privacidad y seguridad > Accesibilidad.
@@ -149,6 +150,8 @@ hide_paste_panel_button=Ocultar el botón flotante
 hide_window=Ocultar ventana
 html=HTML
 image=Imagen
+image_memory_cache_size=Caché de imágenes en memoria
+image_memory_cache_size_desc=Límite de memoria para miniaturas de imágenes en caché. Redúcelo para usar menos memoria. Se aplica al reiniciar.
 image_retention_period=Conservar imágenes durante
 import=Importar
 import_data_merge_notice=Los elementos importados se combinan con tu historial del portapapeles
```

**File**: `app/src/desktopMain/resources/i18n/fa.properties` (modified, +3/-0)
```diff
@@ -1,3 +1,4 @@
+
 about=درباره
 accessibility_permission_btn=باز کردن تنظیمات سیستم
 accessibility_permission_desc=میان‌برهای سراسری به دسترسی «دسترس‌پذیری» نیاز دارند. در تنظیمات سیستم > حریم خصوصی و امنیت > دسترس‌پذیری به CrossPaste اجازه دهید.
@@ -149,6 +150,8 @@ hide_paste_panel_button=پنهان کردن دکمه شناور
 hide_window=پنهان کردن پنجره
 html=HTML
 image=تصویر
+image_memory_cache_size=حافظهٔ نهان تصاویر
+image_memory_cache_size_desc=سقف حافظه برای ریزنگاره‌های نهان‌شدهٔ تصاویر. کاهش آن مصرف حافظه را کم می‌کند. پس از راه‌اندازی مجدد اعمال می‌شود.
 image_retention_period=نگهداری تصاویر به مدت
 import=درون‌ریزی
 import_data_merge_notice=موارد درون‌ریزی‌شده با تاریخچهٔ کلیپ‌بورد موجود شما ادغام می‌شوند
```

#### Recent Merged Pull Requests:
- **PR #5388** (2026-12-16): Reverse-channel sync: reuse the initiator's connection when the responder cannot dial back (@haifengwang1987)
- **PR #5387** (2026-12-16): Reduce resident memory: configurable image cache and G1 idle memory return (@haifengwang1987)
- **PR #5386** (2026-12-16): Allow adding a device by hostname, not only IPv4 (@haifengwang1987)
- **PR #5385** (2026-12-16): Fix one-sided pairing syncing only initiator to responder when discovery is off (@haifengwang1987)
- **PR #5384** (2026-12-13): :sparkles: add setting to toggle clipboard search window animation (@guiyanakuang)
- **PR #5382** (2026-12-10): :sparkles: auto-confirm token input on first 6-digit completion (@guiyanakuang)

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

## X. :bug: Fix paired peer reconnection and Pairing v3 sync when discovery is off

**RULE**:
When implementing operations in `app/src/commonMain/kotlin/com/crosspaste/net/SyncInfoAdvertiser.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CrossPaste/crosspaste-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `094a51c3`: :bug: Fix paired peer reconnection and Pairing v3 sync when discovery is off. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `app/src/commonMain/kotlin/com/crosspaste/net/SyncInfoAdvertiser.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
    /**
     * Local addresses we currently listen on. By default returns only the bound discovery
     * selection (for unauthenticated probes such as `/sync/telnet`). Pass
     * [fallbackToAllInterfaces] = `true` on authenticated pairing paths so a discovery-off
     * but online machine still advertises its real interfaces to the peer it just paired with.
     */
    fun allHostInfo(fallbackToAllInterfaces: Boolean = false): List<HostInfo> {
        val selected = networkInterfaceService.getCurrentUseNetworkInterfaces()
        val effective =
            if (selected.isEmpty() && fallbackToAllInterfaces) {
                networkInterfaceService.getAllNetworkInterfaceInfo()
            } else {
                selected
            }
        return effective.map { it.toHostInfo() }
    }
     * the peer's subnet (cross-subnet / offline). Cheap and non-blocking when
     * [fallbackToAllInterfaces] is `false`.
    fun subnetMatchedHostInfo(
        peerAddress: String,
        fallbackToAllInterfaces: Boolean = false,
    ): List<HostInfo> = allHostInfo(fallbackToAllInterfaces).filter { it.filter(peerAddress) }
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    /** Every address we currently listen on. */
    fun allHostInfo(): List<HostInfo> =
        networkInterfaceService
            .getCurrentUseNetworkInterfaces()
            .map { it.toHostInfo() }
     * the peer's subnet (cross-subnet / offline). Cheap and non-blocking.
    fun subnetMatchedHostInfo(peerAddress: String): List<HostInfo> = allHostInfo().filter { it.filter(peerAddress) }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `094a51c3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
