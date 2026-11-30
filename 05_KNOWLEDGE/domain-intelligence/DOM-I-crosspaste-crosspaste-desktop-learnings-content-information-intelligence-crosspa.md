# Domain I — Content & Information Intelligence: Content & Information Intelligence: crosspaste-crosspaste-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "crosspaste-crosspaste-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T22:06:33.829Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crosspaste-crosspaste-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crosspaste-crosspaste-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T22:06:33.829Z`  
> **Learning ID**: `LEARN-EVO-crosspaste-crosspaste-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), G (Architecture Intelligence), J (Search & Distribution Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from crosspaste-crosspaste-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`  
> **Source**: github ([https://github.com/CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop))  
> **Source Version**: `69bdec83`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T22:05:00.227Z  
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
> **Harvest Timestamp**: 2026-11-30T22:05:00.221Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `CrossPaste/crosspaste-desktop`
- **Description**: Cross-device clipboard sync for macOS, Windows & Linux — end-to-end encrypted, LAN-only, no cloud. OCR, CLI and MCP server built in.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2752 stars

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

### Incident Patch 1: `69bdec83` (2026-11-30)
**Commit Message**: :lock: Harden pairing and pull routes (#5355)

Retire legacy server-side v2 pairing and unauthenticated remote token triggering, rate-limit QR bearer-token trust, and enforce encrypted pull requests when encrypted sync is enabled:

- Remove `POST /sync/trust/v2/{exchange,confirm,cancel}`, `GET /sync/showToken`, `PendingKeyExchangeStore`, `AppTokenApi.setSASToken`, and v2 acceptor paths in `CliPairingService`; degrade `resolveDesktopPairingBackend` fallback to v1 (QR-only) when `libcrypto` is unavailable.
- Rate-limit QR-only `POST /sync/trust` with an independent `PairingRateLimiter` (keyed by remote IP and global quota) and validate `cryptPublicKey` via `decodeCryptPublicKey` before persisting.
- Reject unencrypted `/pull/{file,pasteBatch,pasteBatchById,paste}` requests with `DECRYPT_FAIL` when `enableEncryptSync` is enabled locally.
- Emit self-describing `secure: 1` response headers in `ServerEncryptPluginFactory`, support response-header decryption in `ClientDecryptPlugin`, propagate encrypted bodies via `proceedWith` in `ClientEncryptPlugin`, and transparently retry + cache per-peer encryption in `PullClientApi` on `DECRYPT_FAIL`.

**File**: `app/src/commonMain/kotlin/com/crosspaste/app/AppTokenApi.kt` (modified, +0/-2)
```diff
@@ -26,8 +26,6 @@ interface AppTokenApi {
      */
     fun sameToken(token: Int): Boolean
 
-    fun setSASToken(sas: Int)
-
     fun startRefresh(showToken: Boolean)
 
     fun stopRefresh(hideToken: Boolean)
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/app/AppTokenService.kt` (modified, +4/-19)
```diff
@@ -20,9 +20,9 @@ abstract class AppTokenService : AppTokenApi {
 
     private val scope = namedScope(ioDispatcher, "AppTokenService")
 
-    // Every state mutation (verifier set, refresh counter, overlay visibility,
-    // SAS mode) runs on one consumer coroutine in submission order. Verifier
-    // acquire/release commands update ownership and its counter together.
+    // Every state mutation (verifier set, refresh counter, overlay visibility)
+    // runs on one consumer coroutine in submission order. Verifier acquire and
+    // release commands update ownership and its counter together.
     private val commands = Channel<() -> Unit>(Channel.UNLIMITED)
 
     private val _refreshProgress = MutableStateFlow(0f)
@@ -44,10 +44,6 @@ abstract class AppTokenService : AppTokenApi {
 
     override val pendingVerifiers: StateFlow<Set<String>> = _pendingVerifiers.asStateFlow()
 
-    // Written only on the command consumer coroutine; also read by the refresh
-    // loop (a stale read at worst regenerates one random token — benign).
-    private var _sasMode = false
-
     private val _token = MutableStateFlow(randomToken())
 
     override val token: StateFlow<CharArray> = _token.asStateFlow()
@@ -97,14 +93,6 @@ abstract class AppTokenService : AppTokenApi {
                 .concatToString()
                 .toInt()
 
-    override fun setSASToken(sas: Int) {
-        submit {
-            val padded = sas.toString().padStart(6, '0')
-            _token.value = padded.toCharArray()
-            _sasMode = true
-        }
-    }
-
     override fun startRefresh(showToken: Boolean) {
         submit {
             if (showToken) {
@@ -186,14 +174,11 @@ abstract class AppTokenService : AppTokenApi {
         if (refreshCounter == 0) {
             _refresh.value = false
             _showToken.value = false
-            _sasMode = false
         }
     }
 
     private fun refreshToken() {
-        if (!_sasMode) {
-            _token.value = randomToken()
-        }
+        _token.value = randomToken()
         _refreshProgress.value = 0.0f
     }
 
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/DefaultServerModule.kt` (modified, +4/-20)
```diff
@@ -22,6 +22,7 @@ import com.crosspaste.net.ws.WS_MAX_FRAME_SIZE
 import com.crosspaste.net.ws.WsMessageHandler
 import com.crosspaste.net.ws.WsSessionManager
 import com.crosspaste.pairing.v3.PairingProtocolV3Service
+import com.crosspaste.pairing.v3.PairingRateLimiter
 import com.crosspaste.pairing.v3.PairingVersionCoordinator
 import com.crosspaste.pairing.v3.WindowOpenSource
 import com.crosspaste.paste.CacheManager
@@ -31,7 +32,6 @@ import com.crosspaste.path.UserDataPathProvider
 import com.crosspaste.secure.SecureKeyPairSerializer
 import com.crosspaste.secure.SecureStore
 import com.crosspaste.sync.NearbyDeviceManager
-import com.crosspaste.sync.PendingKeyExchangeStore
 import com.crosspaste.sync.PushSessionManager
 import com.crosspaste.utils.failResponse
 import com.crosspaste.utils.getJsonUtils
@@ -55,7 +55,6 @@ open class DefaultServerModule(
     private val networkInterfaceService: NetworkInterfaceService,
     private val pairingProtocolV3Service: PairingProtocolV3Service,
     private val pairingVersionCoordinator: PairingVersionCoordinator,
-    private val pendingKeyExchangeStore: PendingKeyExchangeStore,
     private val pasteboardService: PasteboardService,
     private val pasteDao: PasteDao,
     private val pasteReleaseService: PasteReleaseService,
@@ -74,6 +73,8 @@ open class DefaultServerModule(
 
     private val logger = KotlinLogging.logger {}
 
+    private val qrTrustRateLimiter = PairingRateLimiter()
+
     override fun installModules(): Application.() -> Unit =
         {
             install(ContentNegotiation) {
@@ -116,22 +117,20 @@ open class DefaultServerModule(
                     exceptionHandler,
                     nearbyDeviceManager,
                     networkInterfaceService,
-                    pendingKeyExchangeStore,
                     secureKeyPairSerializer,
                     secureStore,
                     syncApi,
                     syncInfoFactory,
                     syncRoutingApi,
                     ::trustSyncInfo,
-                    ::releasePendingKeyExchange,
                     pairingVersionCoordinator,
                     pairingProtocolV3Service::hasActiveSession,
                     { pairingProtocolV3Service.acceptanceWindow.open(WindowOpenSource.REMOTE) },
+                    qrTrustRateLimiter = qrTrustRateLimiter,
                 )
                 pairingV3Routing(
                     pairingProtocolV3Service,
                     pairingVersionCoordinator,
-                    ::releasePendingKeyExchange,
                     ::trustSyncInfo,
                 )
                 pasteRouting(
@@ -166,21 +165,6 @@ open class DefaultServerModule(
             }
         }
 
-    /**
-     * The single release path for a peer's pending v2 key exchange. Every
-     * stored exchange owns exactly one token-refresh count and one pending
-     * verifier; whoever removes the entry must release both, so all routes
-     * (confirm success/expiry, client cancel, v3 takeover) funnel through here.
-     */
-    private fun releasePendingKeyExchange(appInstanceId: String) {
-        if (pendingKeyExchangeStore.remove(appInstanceId)) {
-            // releaseVerifier decrements only when the verifier is still
-            // pending, so a UI reap that already released this peer (device
-            // went offline) cannot be double-counted here.
-            appTokenApi.releaseVerifier(appInstanceId)
-        }
-    }
-
     private fun trustSyncInfo(
         appInstanceId: String,
         host: String?,
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/clientapi/PullClientApi.kt` (modified, +119/-72)
```diff
@@ -11,6 +11,7 @@ import io.github.oshai.kotlinlogging.KotlinLogging
 import io.ktor.client.call.*
 import io.ktor.client.statement.*
 import io.ktor.http.*
+import io.ktor.util.collections.ConcurrentSet
 import io.ktor.util.reflect.*
 
 class PullClientApi(
@@ -21,20 +22,44 @@ class PullClientApi(
 
     private val logger = KotlinLogging.logger {}
 
+    // Peers that rejected an unencrypted pull with DECRYPT_FAIL because their
+    // local enableEncryptSync setting requires encrypted transport. Caching per
+    // peer avoids an extra plaintext round-trip on subsequent pulls/file chunks.
+    private val encryptedPeers: MutableSet<String> = ConcurrentSet()
+
+    private fun shouldEncrypt(targetAppInstanceId: String): Boolean =
+        configManager.getCurrentConfig().enableEncryptSync || targetAppInstanceId in encryptedPeers
+
+    private suspend inline fun requestWithEncryptFallback(
+        targetAppInstanceId: String,
+        execute: (Boolean) -> ClientApiResult,
+    ): ClientApiResult {
+        val encrypted = shouldEncrypt(targetAppInstanceId)
+        val first = execute(encrypted)
+        if (!encrypted &&
+            first is FailureResult &&
+            first.exception.match(StandardErrorCode.DECRYPT_FAIL)
+        ) {
+            encryptedPeers.add(targetAppInstanceId)
+            return execute(true)
+        }
+        return first
+    }
+
     suspend fun pullFile(
         pullFileRequest: PullFileRequest,
         targetAppInstanceId: String,
         toUrl: URLBuilder.() -> Unit,
     ): ClientApiResult =
         safeApiCall(logger, exceptionHandler) {
-            val response =
+            suspend fun send(encrypted: Boolean): HttpResponse =
                 pasteClient.post(
                     message = pullFileRequest,
                     messageType = typeInfo<PullFileRequest>(),
                     timeout = 50000L,
                     headersBuilder = {
                         append("targetAppInstanceId", targetAppInstanceId)
-                        if (configManager.getCurrentConfig().enableEncryptSync) {
+                        if (encrypted) {
                             append("secure", "1")
                         }
                     },
@@ -44,7 +69,18 @@ class PullClientApi(
                         buildUrl("pull", "file")
                     },
                 )
-            result(response, "file", pullFileRequest)
+
+            val encrypted = shouldEncrypt(targetAppInstanceId)
+            val response = send(encrypted)
+            if (response.status.value == 200) {
+                return@safeApiCall result(response, "file", pullFileRequest)
+            }
+            val failResponse = runCatching { response.body<FailResponse>() }.getOrNull()
+            if (!encrypted && failResponse?.errorCode == StandardErrorCode.DECRYPT_FAIL.toErrorCode().code) {
+                encryptedPeers.add(targetAppInstanceId)
+                return@safeApiCall result(send(true), "file", pullFileRequest)
+            }
+            failureResult(response.status.value, failResponse, "file", pullFileRequest)
         }
 
     suspend fun pullIcon(
@@ -68,21 +104,23 @@ class PullClientApi(
         targetAppInstanceId: String,
         toUrl: URLBuilder.() -> Unit,
     ): ClientApiResult =
-        request(logger, exceptionHandler, request = {
-            pasteClient.get(
-                headersBuilder = {
-                    append("targetAppInstanceId", targetAppInstanceId)
-                    if (configManager.getCurrentConfig().enableEncryptSync) {
-                        append("secure", "1")
-                    }
-                },
-                urlBuilder = {
-                    toUrl()
-                    buildUrl("pull", "paste")
-                },
-            )
-        }) { response ->
-            response.body<PasteData>().copy(remote = true)
+        requestWithEncryptFallback(targetAppInstanceId) { encrypted ->
+            request(logger, exceptionHandler, request = {
+                pasteClient.get(
+                    headersBuilder = {
+                        append("targetAppInstanceId", targetAppInstanceId)
+                        if (encrypted) {
+                            append("secure", "1")
+                        }
+                    },
+                    urlBuilder = {
+                        toUrl()
+                        buildUrl("pull", "paste")
+                    },
+                )
+            }) { response ->
+                response.body<PasteData>().copy(remote = true)
+            }
         }
 
     suspend fun pullPasteBatch(
@@ -91,25 +129,27 @@ class PullClientApi(
         limit: Long,
         toUrl: URLBuilder.() -> Unit,
     ): ClientApiResult =
-        request(logger, exceptionHandler, request = {
-            pasteClient.get(
-                headersBuilder = {
-                    append("targetAppInstanceId", targetAppInstanceId)
-                    if (configManager.g
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/plugin/ClientDecryptPlugin.kt` (modified, +45/-42)
```diff
@@ -27,52 +27,55 @@ class ClientDecryptPlugin(
         scope: HttpClient,
     ) {
         scope.receivePipeline.intercept(HttpReceivePipeline.Before) {
-            val headers = it.call.request.headers
-            headers["targetAppInstanceId"]?.let { appInstanceId ->
-                headers["secure"]?.let { _ ->
-                    if (!it.call.response.status
-                            .isSuccess()
-                    ) {
-                        return@intercept
-                    }
-                    logger.debug { "client decrypt $appInstanceId" }
-                    val byteReadChannel: ByteReadChannel = it.bodyAsChannel()
+            val requestHeaders = it.call.request.headers
+            requestHeaders["targetAppInstanceId"]?.let { appInstanceId ->
+                val isEncryptedResponse =
+                    it.headers["secure"] == "1" || requestHeaders["secure"] != null
+                if (!isEncryptedResponse) {
+                    return@let
+                }
+                if (!it.call.response.status
+                        .isSuccess()
+                ) {
+                    return@intercept
+                }
+                logger.debug { "client decrypt $appInstanceId" }
+                val byteReadChannel: ByteReadChannel = it.bodyAsChannel()
 
-                    val contentType = it.call.response.contentType()
+                val contentType = it.call.response.contentType()
 
-                    val processor = secureStore.getMessageProcessor(appInstanceId)
+                val processor = secureStore.getMessageProcessor(appInstanceId)
 
-                    if (contentType?.match(ContentType.Application.Json) == true) {
-                        val decrypt = decryptJsonResponse(byteReadChannel, decrypt = processor::decrypt)
+                if (contentType?.match(ContentType.Application.Json) == true) {
+                    val decrypt = decryptJsonResponse(byteReadChannel, decrypt = processor::decrypt)
 
-                        // Create a new ByteReadChannel to contain the decrypted content
-                        val newChannel = ByteReadChannel(decrypt)
-                        val responseData =
-                            HttpResponseData(
-                                it.status,
-                                it.requestTime,
-                                updateContentLength(it.headers, decrypt.size.toString()),
-                                it.version,
-                                newChannel,
-                                it.coroutineContext,
-                            )
-                        proceedWith(DefaultHttpResponse(it.call, responseData))
-                    } else if (contentType?.match(ContentType.Application.OctetStream) == true) {
-                        val byteArray =
-                            decryptChunkedResponse(byteReadChannel, decrypt = processor::decrypt)
-                        val contentLength = byteArray.size.toString()
-                        val newChannel = ByteReadChannel(byteArray)
-                        val responseData =
-                            HttpResponseData(
-                                it.status,
-                                it.requestTime,
-                                updateContentLength(it.headers, contentLength),
-                                it.version,
-                                newChannel,
-                                it.coroutineContext,
-                            )
-                        proceedWith(DefaultHttpResponse(it.call, responseData))
-                    }
+                    // Create a new ByteReadChannel to contain the decrypted content
+                    val newChannel = ByteReadChannel(decrypt)
+                    val responseData =
+                        HttpResponseData(
+                            it.status,
+                            it.requestTime,
+                            updateContentLength(it.headers, decrypt.size.toString()),
+                            it.version,
+                            newChannel,
+                            it.coroutineContext,
+                        )
+                    proceedWith(DefaultHttpResponse(it.call, responseData))
+                } else if (contentType?.match(ContentType.Application.OctetStream) == true) {
+                    val byteArray =
+                        decryptChunkedResponse(byteReadChannel, decrypt = processor::decrypt)
+                    val contentLength = byteArray.size.toString()
+                    val newChannel = ByteReadChannel(byteArray)
+                    val responseData =
+                        HttpResponseData(
+                            it.status,
+                            it.requestTime,
+                            updateContentLength(it.headers, contentLength),
+                            it.version,
+                            newChannel,
+                            it.coroutineContext,
+                  
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/plugin/ClientEncryptPlugin.kt` (modified, +3/-1)
```diff
@@ -37,8 +37,10 @@ class ClientEncryptPlugin(
                             val processor = secureStore.getMessageProcessor(targetAppInstanceId)
                             val bytes = body.bytes()
                             val ciphertextMessageBytes = processor.encrypt(bytes)
-                            context.body =
+                            val encryptedContent =
                                 ByteArrayContent(ciphertextMessageBytes, contentType = ContentType.Application.Json)
+                            context.body = encryptedContent
+                            proceedWith(encryptedContent)
                         }
                         is OutgoingContent.NoContent -> {
                             // GET / DELETE etc.: the `secure` header only tells the server to
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/plugin/ServerEncryptPluginFactory.kt` (modified, +11/-4)
```diff
@@ -36,8 +36,12 @@ class ServerEncryptPluginFactory(
                         }
                         logger.debug { "server encrypt $appInstanceId" }
                         val processor = secureStore.getMessageProcessor(appInstanceId)
-                        transformBodyTo(body) { bytes ->
-                            processor.encrypt(bytes)
+                        val encrypted =
+                            transformBodyTo(body) { bytes ->
+                                processor.encrypt(bytes)
+                            }
+                        if (encrypted && call.response.headers["secure"] == null) {
+                            call.response.headers.append("secure", "1")
                         }
                     }
                 }
@@ -57,7 +61,7 @@ object EncryptResponse :
         suspend fun transformBodyTo(
             body: OutgoingContent,
             encrypt: suspend (ByteArray) -> ByteArray,
-        ) {
+        ): Boolean =
             when (body) {
                 is OutgoingContent.ByteArrayContent -> {
                     val bytes = body.bytes()
@@ -67,6 +71,7 @@ object EncryptResponse :
                             contentType = body.contentType,
                             status = body.status,
                         )
+                    true
                 }
 
                 is OutgoingContent.ReadChannelContent -> {
@@ -79,6 +84,7 @@ object EncryptResponse :
                             contentType = body.contentType,
                             status = body.status,
                         )
+                    true
                 }
 
                 is OutgoingContent.WriteChannelContent -> {
@@ -123,13 +129,14 @@ object EncryptResponse :
                             status = body.status,
                         )
                     context.subject = content
+                    true
                 }
 
                 else -> {
                     context.subject = body
+                    false
                 }
             }
-        }
     }
 
     override fun install(
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/routing/PairingV3Routing.kt` (modified, +1/-7)
```diff
@@ -36,7 +36,6 @@ private suspend inline fun <reified T : Any> ApplicationCall.receivePairingV3OrN
 fun Routing.pairingV3Routing(
     pairingProtocolV3Service: PairingProtocolV3Service,
     pairingVersionCoordinator: PairingVersionCoordinator,
-    releasePendingKeyExchange: (String) -> Unit,
     trustSyncInfo: (String, String?, SyncInfo?, String?) -> Unit,
 ) {
     post("/sync/pairing/v3/intent") {
@@ -56,12 +55,7 @@ fun Routing.pairingV3Routing(
                 // blowing the initiator's 3s request timeout (#4874).
                 val remoteAddress = runCatching { call.request.origin.remoteAddress }.getOrNull()
                 when (val result = pairingProtocolV3Service.handleIntent(intent, appInstanceId, remoteAddress)) {
-                    is PairingV3ServerResult.Ok -> {
-                        // The v3 takeover consumes the peer's v2 pending exchange;
-                        // release its refresh count and verifier with it.
-                        releasePendingKeyExchange(appInstanceId)
-                        successResponse(call, result.value)
-                    }
+                    is PairingV3ServerResult.Ok -> successResponse(call, result.value)
 
                     is PairingV3ServerResult.Refused ->
                         failResponse(call, result.code.toStandardErrorCode().toErrorCode())
```

#### Recent Merged Pull Requests:
- **PR #5355** (2026-11-30): :lock: Remove legacy v2 pairing routes and /sync/showToken, rate-limit QR trust, and enforce encrypted pull (@guiyanakuang)
- **PR #5353** (2026-11-28): :bug: Avoid blocking outbound heartbeats when local server port is not ready (@guiyanakuang)
- **PR #5352** (2026-11-28): :bug: recognize RustDesk clipboard owner marker and macOS pasteboard source metadata (#5351) (@guiyanakuang)
- **PR #5350** (2026-11-28): :bug: Record observed peer source IP on authenticated sync requests (@guiyanakuang)
- **PR #5348** (2026-11-26): ⬆️ Bump ch.qos.logback:logback-classic from 1.6.6 to 1.6.8 (@dependabot[bot])
- **PR #5347** (2026-11-26): ⬆️ Bump com.helger:ph-css from 8.4.0 to 8.4.1 (@dependabot[bot])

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
