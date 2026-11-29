# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: crosspaste-crosspaste-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "crosspaste-crosspaste-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T22:27:42.738Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crosspaste-crosspaste-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crosspaste-crosspaste-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T22:27:42.738Z`  
> **Learning ID**: `LEARN-EVO-crosspaste-crosspaste-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from crosspaste-crosspaste-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`  
> **Source**: github ([https://github.com/CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop))  
> **Source Version**: `a811d41b`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-29T22:27:29.161Z  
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
> **Harvest Timestamp**: 2026-11-29T22:27:29.156Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `CrossPaste/crosspaste-desktop`
- **Description**: Cross-device clipboard sync for macOS, Windows & Linux — end-to-end encrypted, LAN-only, no cloud. OCR, CLI and MCP server built in.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2749 stars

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

### Incident Patch 1: `a811d41b` (2026-11-28)
**Commit Message**: :bug: Avoid blocking outbound heartbeats when local server port is not ready (#5353)

Prevent outbound heartbeats from stalling while holding per-device `deviceMutex` when the local inbound server has not yet bound a listening port (`portFlow.value <= 0`), and ensure deferred address advertisements still flush once the port becomes ready even after an outbound WebSocket upgrade:

- Add non-blocking `EndpointInfoFactory.createEndpointInfoIfReady()` and `SyncInfoFactory.createSyncInfoIfReady()` that read `portFlow.value` directly and return `null` when `port <= 0`, keeping suspending `createSyncInfo()` intact for pairing handshakes and other callers requiring a bound port.
- Update `SyncResolver.heartbeat()` to fall back to plain `GET /sync/heartbeat` when the local port is not ready and track the peer in `pendingHeartbeatAdvertise`.
- Flush pending advertisements in `SyncResolver.verifyConnection()` on the healthy WebSocket path via `flushPendingHeartbeatAdvertise()` once `port > 0` without sending redundant `GET` requests while `port == 0` or tearing down healthy WebSockets on transient `POST` failures; clear pending state on successful advertisement, `MarkExit`, or `RemoveDevice`.

**File**: `app/src/commonMain/kotlin/com/crosspaste/app/EndpointInfoFactory.kt` (modified, +19/-2)
```diff
@@ -18,12 +18,29 @@ class EndpointInfoFactory(
 
     suspend fun createEndpointInfo(hostInfoList: List<HostInfo>): EndpointInfo {
         val port = pasteServer.value.portFlow.first { it > 0 }
-        return EndpointInfo(
+        return buildEndpointInfo(hostInfoList, port)
+    }
+
+    /**
+     * Non-blocking variant of [createEndpointInfo]. Returns null when the local
+     * server is not yet listening (`port <= 0`), avoiding indefinite suspension
+     * on callers that hold per-device locks (such as outbound heartbeats).
+     */
+    fun createEndpointInfoIfReady(hostInfoList: List<HostInfo>): EndpointInfo? {
+        val port = pasteServer.value.portFlow.value
+        if (port <= 0) return null
+        return buildEndpointInfo(hostInfoList, port)
+    }
+
+    private fun buildEndpointInfo(
+        hostInfoList: List<HostInfo>,
+        port: Int,
+    ): EndpointInfo =
+        EndpointInfo(
             deviceId = deviceId,
             deviceName = deviceName,
             platform = platform,
             hostInfoList = hostInfoList,
             port = port,
         )
-    }
 }
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/SyncInfoFactory.kt` (modified, +8/-0)
```diff
@@ -15,4 +15,12 @@ class SyncInfoFactory(
             appInfo = appInfo,
             endpointInfo = endpointInfoFactory.createEndpointInfo(hostInfoList),
         )
+
+    fun createSyncInfoIfReady(hostInfoList: List<HostInfo>): SyncInfo? =
+        endpointInfoFactory.createEndpointInfoIfReady(hostInfoList)?.let { endpointInfo ->
+            SyncInfo(
+                appInfo = appInfo,
+                endpointInfo = endpointInfo,
+            )
+        }
 }
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/sync/SyncResolver.kt` (modified, +56/-2)
```diff
@@ -33,6 +33,7 @@ import com.crosspaste.utils.StripedMutex
 import com.crosspaste.utils.buildUrl
 import io.github.oshai.kotlinlogging.KotlinLogging
 import io.ktor.util.collections.ConcurrentMap
+import io.ktor.util.collections.ConcurrentSet
 import kotlin.coroutines.cancellation.CancellationException
 
 class SyncResolver(
@@ -75,6 +76,12 @@ class SyncResolver(
     // MarkExit/RemoveDevice clear it on departure.
     private val lastHeartbeatAdvertised: MutableMap<String, HeartbeatAdvertiseKey> = ConcurrentMap()
 
+    // Peers whose heartbeat SyncInfo advertisement was deferred because the local inbound
+    // server had not bound a listening port yet (port <= 0). Tracked so verifyConnection()
+    // still flushes one authenticated POST once a port becomes ready, even if an outbound
+    // WebSocket upgraded after the fallback GET heartbeat and now short-circuits HTTP checks.
+    private val pendingHeartbeatAdvertise: MutableSet<String> = ConcurrentSet()
+
     private fun SyncEvent.appInstanceId(): String =
         when (this) {
             is SyncEvent.SyncRunTimeInfoEvent -> syncRuntimeInfo.appInstanceId
@@ -163,11 +170,13 @@ class SyncResolver(
                         // so the entry can't linger after a graceful exit (a reconnect starts
                         // with an empty marker and re-advertises, which is what we want).
                         lastHeartbeatAdvertised.remove(syncRuntimeInfo.appInstanceId)
+                        pendingHeartbeatAdvertise.remove(syncRuntimeInfo.appInstanceId)
                     }
 
                     is SyncEvent.RemoveDevice -> {
                         syncDeviceManager.removeDevice(syncRuntimeInfo)
                         lastHeartbeatAdvertised.remove(syncRuntimeInfo.appInstanceId)
+                        pendingHeartbeatAdvertise.remove(syncRuntimeInfo.appInstanceId)
                     }
                 }
             } else {
@@ -449,6 +458,11 @@ class SyncResolver(
             if (!wsSessionManager.supportsHeartbeatAck(appInstanceId) ||
                 wsSessionManager.probe(appInstanceId)
             ) {
+                if (appInstanceId in pendingHeartbeatAdvertise) {
+                    connectHostAddress?.let { host ->
+                        flushPendingHeartbeatAdvertise(host, port, appInstanceId)
+                    }
+                }
                 logger.debug { "WebSocket active for $appInstanceId, skipping HTTP heartbeat" }
                 return connectState
             }
@@ -605,7 +619,16 @@ class SyncResolver(
         val advertiseKey = buildHeartbeatAdvertiseKey(host, currentInterfaces, advertiseHostInfo)
         val advertiseSyncInfo =
             if (hasLocalInterface && lastHeartbeatAdvertised[targetAppInstanceId] != advertiseKey) {
-                syncInfoFactory.createSyncInfo(advertiseHostInfo)
+                // Non-blocking: if the local inbound server is not yet listening (e.g.
+                // during mobile foreground resume or after a bind failure), fall back to a
+                // plain GET heartbeat without stalling on portFlow while holding deviceMutex.
+                // Record the deferred target so a subsequent verifyConnection() pass flushes
+                // it once a listening port becomes available, even if WebSocket upgrades first.
+                syncInfoFactory.createSyncInfoIfReady(advertiseHostInfo).also { ready ->
+                    if (ready == null) {
+                        pendingHeartbeatAdvertise.add(targetAppInstanceId)
+                    }
+                }
             } else {
                 null
             }
@@ -620,7 +643,10 @@ class SyncResolver(
 
         if (result is SuccessResult) {
             // Mark delivered only on success, so a failed heartbeat re-advertises next time.
-            advertiseSyncInfo?.let { lastHeartbeatAdvertised[targetAppInstanceId] = advertiseKey }
+            advertiseSyncInfo?.let {
+                lastHeartbeatAdvertised[targetAppInstanceId] = advertiseKey
+                pendingHeartbeatAdvertise.remove(targetAppInstanceId)
+            }
         } else {
             // Forget on any failure so the next successful heartbeat (e.g. after a reconnect)
             // re-advertises our address to the peer.
@@ -874,6 +900,33 @@ class SyncResolver(
                 },
         )
 
+    private suspend fun flushPendingHeartbeatAdvertise(
+        host: String,
+        port: Int,
+        targetAppInstanceId: String,
+    ) {
+        val currentInterfaces = networkInterfaceService.getCurrentUseNetworkInterfaces()
+        if (currentInterfaces.isEmpty()) return
+        val advertiseHostInfo = subnetMatchedHostInfo(host, currentInterfaces)
+        val advertiseKey = buildHeartbeatAdvertiseKey(host, currentInterfaces, advertiseHostInfo)
+        if (lastHeartbeatAdvertised[targetAppInstanceId] == advertiseKey) {
+            pendingHeartbeatAdvertise.remove(targetAppInstanceId)
+            return
+        }
+ 
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/sync/SyncResolverTest.kt` (modified, +243/-12)
```diff
@@ -1,6 +1,7 @@
 package com.crosspaste.sync
 
 import com.crosspaste.app.AppInfo
+import com.crosspaste.app.EndpointInfoFactory
 import com.crosspaste.app.RatingPromptManager
 import com.crosspaste.db.sync.HostInfo
 import com.crosspaste.db.sync.SyncRuntimeInfo
@@ -13,6 +14,7 @@ import com.crosspaste.exception.StandardErrorCode
 import com.crosspaste.net.NetworkInterfaceInfo
 import com.crosspaste.net.NetworkInterfaceService
 import com.crosspaste.net.PasteBonjourService
+import com.crosspaste.net.Server
 import com.crosspaste.net.SyncInfoFactory
 import com.crosspaste.net.TelnetHelper
 import com.crosspaste.net.TelnetResult
@@ -34,12 +36,14 @@ import com.crosspaste.sync.SyncTestFixtures.createConnectingSyncRuntimeInfo
 import com.crosspaste.sync.SyncTestFixtures.createSyncRuntimeInfo
 import com.crosspaste.sync.SyncTestFixtures.createUnverifiedSyncRuntimeInfo
 import com.crosspaste.utils.CryptographyUtils
+import com.crosspaste.utils.DeviceUtils
 import io.mockk.coEvery
 import io.mockk.coVerify
 import io.mockk.every
 import io.mockk.mockk
 import io.mockk.slot
 import io.mockk.verify
+import kotlinx.coroutines.flow.MutableStateFlow
 import kotlinx.coroutines.test.runTest
 import kotlin.coroutines.cancellation.CancellationException
 import kotlin.test.Test
@@ -86,7 +90,7 @@ class SyncResolverTest {
             coEvery { syncRuntimeInfoDao.getSyncRuntimeInfo(syncRuntimeInfo.appInstanceId) } returns syncRuntimeInfo
         }
 
-        fun createResolver(): SyncResolver =
+        fun createResolver(syncInfoFactoryOverride: SyncInfoFactory = syncInfoFactory): SyncResolver =
             SyncResolver(
                 appInfo = appInfo,
                 localPlatform = localPlatform,
@@ -98,7 +102,7 @@ class SyncResolverTest {
                 secureStore = secureStore,
                 syncClientApi = syncClientApi,
                 syncDeviceManager = syncDeviceManager,
-                syncInfoFactory = syncInfoFactory,
+                syncInfoFactory = syncInfoFactoryOverride,
                 syncRuntimeInfoDao = syncRuntimeInfoDao,
                 telnetHelper = telnetHelper,
                 tokenCache = tokenCache,
@@ -668,7 +672,7 @@ class SyncResolverTest {
 
             deps.stubDbRead(syncRuntimeInfo)
             coEvery { deps.wsSessionManager.isConnected(any()) } returns false
-            coEvery { deps.syncInfoFactory.createSyncInfo(any()) } returns mockk<SyncInfo>(relaxed = true)
+            every { deps.syncInfoFactory.createSyncInfoIfReady(any()) } returns mockk<SyncInfo>(relaxed = true)
 
             val advertised = mutableListOf<SyncInfo?>()
             coEvery {
@@ -694,7 +698,7 @@ class SyncResolverTest {
 
             deps.stubDbRead(syncRuntimeInfo)
             coEvery { deps.wsSessionManager.isConnected(any()) } returns false
-            coEvery { deps.syncInfoFactory.createSyncInfo(any()) } returns mockk<SyncInfo>(relaxed = true)
+            every { deps.syncInfoFactory.createSyncInfoIfReady(any()) } returns mockk<SyncInfo>(relaxed = true)
 
             var localInterfaces = listOf(NetworkInterfaceInfo("en0", 24, "192.168.1.2"))
             every { deps.networkInterfaceService.getCurrentUseNetworkInterfaces() } answers { localInterfaces }
@@ -727,7 +731,7 @@ class SyncResolverTest {
 
             deps.stubDbRead(syncRuntimeInfo)
             coEvery { deps.wsSessionManager.isConnected(any()) } returns false
-            coEvery { deps.syncInfoFactory.createSyncInfo(emptyList()) } returns mockk<SyncInfo>(relaxed = true)
+            every { deps.syncInfoFactory.createSyncInfoIfReady(emptyList()) } returns mockk<SyncInfo>(relaxed = true)
             every { deps.networkInterfaceService.getCurrentUseNetworkInterfaces() } returns
                 listOf(NetworkInterfaceInfo("en0", 24, "192.168.1.2"))
 
@@ -742,7 +746,214 @@ class SyncResolverTest {
             assertEquals(2, advertised.size)
             assertNotNull(advertised[0], "first cross-subnet heartbeat should send authenticated SyncInfo once")
             assertNull(advertised[1], "subsequent steady-state cross-subnet heartbeat should fall back to GET")
-            coVerify(exactly = 1) { deps.syncInfoFactory.createSyncInfo(emptyList()) }
+            verify(exactly = 1) { deps.syncInfoFactory.createSyncInfoIfReady(emptyList()) }
+        }
+
+    @Test
+    fun verifyConnection_crossSubnetPeer_serverPortNotReady_sendsGetWithoutBlockingAndAdvertisesOnceReady() =
+        runTest {
+            // If the local inbound server has not bound a port yet (e.g. mobile foreground
+            // resume before server.start() finishes, or after a bind failure), outbound
+            // heartbeats must not suspend on portFlow while holding deviceMutex. They fall
+            // back to plain GET and defer the authenticated SyncInfo advertisement until
+            // a listening port is available.
+            val deps = TestDeps()
+            val portFlow = MutableStateFlow(0)
+            val realSyncInfoFactor
```

---

### Incident Patch 2: `a0956b3f` (2026-11-28)
**Commit Message**: :bug: recognize RustDesk clipboard marker and unify desktop clipboard conflict policy (#5352)

Fixes #5351.

- Simplify macOS native pasteboard API to expose raw `getPasteboardChangeCount()`, `getPasteboardTypes(expectedChangeCount)`, and `getPasteboardSourceAppInfo(expectedChangeCount)` (resolving `org.nspasteboard.source` bundle IDs), removing hardcoded conflict-software rules and magic integers from Swift.
- Introduce `ClipboardMetadata`, `ClipboardSyncPolicy` (`SyncAll`, `SkipPlatforms`, `LocalOnly`), declarative `ClipboardConflictRule` / `FormatConflictRule` (`SELF_ORIGIN`, `RUSTDESK`, `APPLE_UNIVERSAL_CLIPBOARD`, `APPLE_XCODE_SYNC`), and a unified `ClipboardCapturePolicy` shared across macOS, Windows, Linux Wayland, and Linux X11.
- Attribute `dyn.com.rustdesk.owner` writes to `RustDesk` so Source Exclusions apply even when RustDesk runs in the background, and keep them local-only on live outbound sync to prevent endless rewrite loops.
- Add unit tests for `ClipboardCapturePolicy` and `PasswordManagerHints`, plus macOS native pasteboard integration tests.

**File**: `app/src/desktopMain/kotlin/com/crosspaste/DesktopPasteComponentModule.kt` (modified, +15/-2)
```diff
@@ -7,6 +7,8 @@ import com.crosspaste.headless.HeadlessPasteboardService
 import com.crosspaste.i18n.GlobalCopywriter
 import com.crosspaste.image.GenerateImageService
 import com.crosspaste.image.ImageHandler
+import com.crosspaste.paste.ClipboardCapturePolicy
+import com.crosspaste.paste.ClipboardConflictRules
 import com.crosspaste.paste.CurrentPaste
 import com.crosspaste.paste.DefaultPasteSyncProcessManager
 import com.crosspaste.paste.DesktopCurrentPaste
@@ -90,6 +92,19 @@ fun desktopPasteComponentModule(headless: Boolean): Module =
         // region Pasteboard & transfer
         single<CurrentPaste> { DesktopCurrentPaste(lazy { get() }) }
         single<DesktopSourceExclusionService> { DesktopSourceExclusionService(get()) }
+        single<ClipboardCapturePolicy> {
+            val universalClipboardHint = UniversalClipboardHint(get(), get(), get())
+            ClipboardCapturePolicy(
+                sourceExclusionService = get(),
+                syncManager = get(),
+                conflictRules = ClipboardConflictRules.defaultRules,
+                conflictNotifiers =
+                    mapOf(
+                        ClipboardConflictRules.APPLE_UNIVERSAL_CLIPBOARD_ID to
+                            universalClipboardHint::onUniversalClipboardContent,
+                    ),
+            )
+        }
         single<PasteboardService> {
             if (headless) {
                 HeadlessPasteboardService(get(), get())
@@ -105,8 +120,6 @@ fun desktopPasteComponentModule(headless: Boolean): Module =
                     get(),
                     get(),
                     get(),
-                    get(),
-                    UniversalClipboardHint(get(), get(), get()),
                 )
             }
         }
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/app/DesktopAppWindowManager.kt` (modified, +7/-0)
```diff
@@ -485,6 +485,13 @@ abstract class DesktopAppWindowManager(
 
     abstract fun getCurrentActiveAppName(): String?
 
+    /**
+     * Resolves the app name declared directly on the pasteboard (e.g. macOS
+     * `org.nspasteboard.source`) when [expectedChangeCount] still matches the
+     * current pasteboard, or null when no explicit source metadata is present.
+     */
+    open fun getPasteboardSourceAppName(expectedChangeCount: Int): String? = null
+
     abstract fun getRunningAppNames(): List<String>
 
     /** File extensions (lower case, no dot) the "add app" picker offers on this platform. */
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/app/MacAppWindowManager.kt` (modified, +17/-8)
```diff
@@ -82,19 +82,28 @@ class MacAppWindowManager(
 
     override fun getCurrentActiveAppName(): String? =
         runCatching {
-            MacAppUtils.getCurrentActiveAppInfo()?.let {
-                createMacAppInfo(info = it)?.let { macAppInfo ->
-                    ioScope.launch {
-                        saveImagePathByApp(macAppInfo.bundleIdentifier, macAppInfo.localizedName)
-                    }
-                    macAppInfo.localizedName
-                }
-            }
+            MacAppUtils.getCurrentActiveAppInfo()?.let(::recordMacAppInfo)
         }.getOrElse { e ->
             logger.error(e) { "Failed to get current active app name" }
             null
         }
 
+    override fun getPasteboardSourceAppName(expectedChangeCount: Int): String? =
+        runCatching {
+            MacAppUtils.getPasteboardSourceAppInfo(expectedChangeCount)?.let(::recordMacAppInfo)
+        }.getOrElse { e ->
+            logger.error(e) { "Failed to get pasteboard source app name" }
+            null
+        }
+
+    private fun recordMacAppInfo(info: String): String? =
+        createMacAppInfo(info = info)?.let { macAppInfo ->
+            ioScope.launch {
+                saveImagePathByApp(macAppInfo.bundleIdentifier, macAppInfo.localizedName)
+            }
+            macAppInfo.localizedName
+        }
+
     override fun getRunningAppNames(): List<String> =
         runCatching {
             MacAppUtils
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/paste/AbstractPasteboardService.kt` (modified, +1/-1)
```diff
@@ -33,7 +33,7 @@ abstract class AbstractPasteboardService :
 
     abstract val currentPaste: CurrentPaste
 
-    abstract val sourceExclusionService: DesktopSourceExclusionService
+    abstract val capturePolicy: ClipboardCapturePolicy
 
     override val remotePasteboardChannel: Channel<suspend () -> Result<Unit?>> = Channel(Channel.CONFLATED)
 
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/paste/ClipboardCapturePolicy.kt` (added, +82/-0)
```diff
@@ -0,0 +1,82 @@
+package com.crosspaste.paste
+
+import com.crosspaste.sync.SyncManager
+
+/**
+ * Result of evaluating a clipboard change against [ClipboardCapturePolicy].
+ */
+sealed interface ClipboardCaptureDecision {
+    /** Do not read or persist the clipboard contents. */
+    data class Ignore(
+        val reason: String,
+    ) : ClipboardCaptureDecision
+
+    /** Proceed to read the clipboard and consume it with [sourceContext]. */
+    data class Capture(
+        val sourceContext: PasteSourceContext,
+        val matchedRuleId: String? = null,
+    ) : ClipboardCaptureDecision
+}
+
+/**
+ * Unified pre-read decision engine shared by macOS, Windows, Linux Wayland, and
+ * Linux X11 pasteboard services.
+ *
+ * Evaluation order is invariant across platforms:
+ * 1. [conflictRules] (all lock-free format checks): immediately drop self-origin
+ *    writes, or pick up an authoritative [ClipboardConflictAction.Capture]
+ *    (source override + [ClipboardSyncPolicy]).
+ * 2. Source resolution & [DesktopSourceExclusionService]: resolves
+ *    `sourceOverride ?: resolveExplicitSource() ?: resolveFallbackSource()`.
+ *    Running exclusion before [PasswordManagerHints] keeps excluded Windows apps
+ *    from even having `OpenClipboard` called for DWORD probes.
+ * 3. [PasswordManagerHints]: drop concealed/transient secrets on all platforms.
+ * 4. Optional [conflictNotifiers] (e.g. [UniversalClipboardHint]) and
+ *    [ClipboardSyncPolicy.toPasteSourceContext] assembly.
+ */
+class ClipboardCapturePolicy(
+    private val sourceExclusionService: DesktopSourceExclusionService,
+    private val syncManager: SyncManager,
+    private val conflictRules: List<ClipboardConflictRule> = ClipboardConflictRules.defaultRules,
+    private val conflictNotifiers: Map<String, suspend () -> Unit> = emptyMap(),
+) {
+
+    suspend fun evaluate(
+        metadata: ClipboardMetadata,
+        resolveExplicitSource: suspend () -> String? = { null },
+        resolveFallbackSource: suspend () -> String?,
+    ): ClipboardCaptureDecision {
+        var matchedRuleId: String? = null
+        var captureAction = ClipboardConflictAction.Capture()
+        for (rule in conflictRules) {
+            val action = rule.match(metadata) ?: continue
+            when (action) {
+                is ClipboardConflictAction.Ignore -> return ClipboardCaptureDecision.Ignore(action.reason)
+                is ClipboardConflictAction.Capture -> {
+                    matchedRuleId = rule.id
+                    captureAction = action
+                    break
+                }
+            }
+        }
+
+        val source =
+            captureAction.sourceOverride
+                ?: resolveExplicitSource()
+                ?: resolveFallbackSource()
+        if (sourceExclusionService.isExcluded(source)) {
+            return ClipboardCaptureDecision.Ignore("excluded_source:$source")
+        }
+
+        if (PasswordManagerHints.isConcealed(metadata)) {
+            return ClipboardCaptureDecision.Ignore("concealed")
+        }
+
+        matchedRuleId?.let { conflictNotifiers[it]?.invoke() }
+
+        return ClipboardCaptureDecision.Capture(
+            sourceContext = captureAction.syncPolicy.toPasteSourceContext(source, syncManager),
+            matchedRuleId = matchedRuleId,
+        )
+    }
+}
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/paste/ClipboardConflictRule.kt` (added, +198/-0)
```diff
@@ -0,0 +1,198 @@
+package com.crosspaste.paste
+
+import com.crosspaste.platform.Platform
+import com.crosspaste.sync.SyncManager
+
+/**
+ * Platform-independent metadata probed from the system clipboard before
+ * reading its payload.
+ *
+ *  - [types]: macOS pasteboard UTI types, or Linux Wayland MIME types / X11
+ *    `TARGETS`.
+ *  - [formatProbe]: Windows lock-free format probe (`IsClipboardFormatAvailable`
+ *    plus on-demand DWORD reads for password-manager hints).
+ */
+data class ClipboardMetadata(
+    val types: Set<String> = emptySet(),
+    val formatProbe: WindowsClipboardFormatProbe? = null,
+) {
+    fun hasFormat(name: String): Boolean = name in types || formatProbe?.isFormatAvailable(name) == true
+
+    fun hasAnyFormat(names: Collection<String>): Boolean = names.any(::hasFormat)
+}
+
+/**
+ * Outbound sync policy for a clipboard item captured on this device.
+ *
+ * Ties together [PasteSourceContext.targetAppInstanceIds] and
+ * [PasteSourceContext.remote] so platform pasteboard services never assemble
+ * them ad hoc. Like [SkipPlatforms] (Universal Clipboard / Xcode sync), these
+ * policies govern live outbound sync and do not alter core history-pull SQL.
+ */
+sealed interface ClipboardSyncPolicy {
+
+    /** Normal local copy: push live to all paired peers. */
+    data object SyncAll : ClipboardSyncPolicy
+
+    /**
+     * Content received over a platform-specific external sync channel (e.g.
+     * Apple Universal Clipboard or Xcode device sync): skip live sync to peers
+     * on matching platforms so we do not loop back through that channel, while
+     * still syncing to peers on other platforms.
+     */
+    data class SkipPlatforms(
+        val shouldSkip: (Platform) -> Boolean,
+    ) : ClipboardSyncPolicy
+
+    /**
+     * Content received over an OS-agnostic external sync channel (e.g. RustDesk
+     * or other remote-desktop / KVM tools): keep in local history and suppress
+     * live outbound sync (`remote = true`, empty sync target set) so it cannot
+     * echo back through the external channel.
+     */
+    data object LocalOnly : ClipboardSyncPolicy
+
+    fun toPasteSourceContext(
+        source: String?,
+        syncManager: SyncManager,
+    ): PasteSourceContext =
+        when (this) {
+            SyncAll ->
+                PasteSourceContext(
+                    source = source,
+                    remote = false,
+                    targetAppInstanceIds = null,
+                )
+            is SkipPlatforms ->
+                PasteSourceContext(
+                    source = source,
+                    remote = false,
+                    targetAppInstanceIds =
+                        syncManager
+                            .getSyncHandlers()
+                            .filterValues { handler -> !shouldSkip(handler.currentSyncRuntimeInfo.platform) }
+                            .keys,
+                )
+            LocalOnly ->
+                PasteSourceContext(
+                    source = source,
+                    remote = true,
+                    targetAppInstanceIds = emptySet(),
+                )
+        }
+}
+
+/**
+ * Action taken when a [ClipboardConflictRule] matches a clipboard change.
+ */
+sealed interface ClipboardConflictAction {
+    /** Drop immediately before resolving source or reading clipboard contents. */
+    data class Ignore(
+        val reason: String,
+    ) : ClipboardConflictAction
+
+    /**
+     * Proceed to source resolution, exclusion check, and capture under
+     * [syncPolicy]. When non-null, [sourceOverride] attributes the item
+     * directly to the writing tool instead of relying on the foreground window,
+     * allowing Source Exclusions to match background writers.
+     */
+    data class Capture(
+        val sourceOverride: String? = null,
+        val syncPolicy: ClipboardSyncPolicy = ClipboardSyncPolicy.SyncAll,
+    ) : ClipboardConflictAction
+}
+
+/**
+ * Extensible rule that classifies a clipboard write from its [ClipboardMetadata]
+ * before any payload is read.
+ *
+ * Adding support for another conflicting app or external clipboard-sync tool
+ * only requires adding a rule to [ClipboardConflictRules.defaultRules] — no
+ * platform service or native macOS Swift edits are needed.
+ */
+interface ClipboardConflictRule {
+    val id: String
+
+    fun match(metadata: ClipboardMetadata): ClipboardConflictAction?
+}
+
+/**
+ * Declarative [ClipboardConflictRule] that triggers when any format/type in
+ * [markerFormats] is present on the clipboard across macOS, Windows, or Linux.
+ */
+data class FormatConflictRule(
+    override val id: String,
+    val markerFormats: Set<String>,
+    val action: ClipboardConflictAction,
+) : ClipboardConflictRule {
+    override fun match(metadata: ClipboardMetadata): ClipboardConflictAction? =
+        if (metadata.hasAnyFormat(markerFormats)) action else null
+}
+
+/**
+ * Built-in clipboard conflict and external-sync rules shared acros
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/paste/DesktopPasteboardService.kt` (modified, +4/-9)
```diff
@@ -5,10 +5,10 @@ import com.crosspaste.config.CommonConfigManager
 import com.crosspaste.notification.NotificationManager
 import com.crosspaste.platform.Platform
 import com.crosspaste.sound.SoundService
-import com.crosspaste.sync.SyncManager
 
 fun getDesktopPasteboardService(
     appWindowManager: DesktopAppWindowManager,
+    capturePolicy: ClipboardCapturePolicy,
     configManager: CommonConfigManager,
     currentPaste: CurrentPaste,
     notificationManager: NotificationManager,
@@ -17,27 +17,23 @@ fun getDesktopPasteboardService(
     pasteReleaseService: PasteReleaseService,
     platform: Platform,
     soundService: SoundService,
-    sourceExclusionService: DesktopSourceExclusionService,
-    syncManager: SyncManager,
-    universalClipboardHint: UniversalClipboardHint,
 ): AbstractPasteboardService =
     if (platform.isMacos()) {
         MacosPasteboardService(
             appWindowManager,
+            capturePolicy,
             configManager,
             currentPaste,
             notificationManager,
             pasteConsumer,
             pasteProducer,
             pasteReleaseService,
             soundService,
-            sourceExclusionService,
-            syncManager,
-            universalClipboardHint,
         )
     } else if (platform.isWindows()) {
         WindowsPasteboardService(
             appWindowManager,
+            capturePolicy,
             configManager,
             currentPaste,
             notificationManager,
@@ -46,19 +42,18 @@ fun getDesktopPasteboardService(
             pasteReleaseService,
             platform,
             soundService,
-            sourceExclusionService,
         )
     } else if (platform.isLinux()) {
         LinuxPasteboardService(
             appWindowManager,
+            capturePolicy,
             configManager,
             currentPaste,
             notificationManager,
             pasteConsumer,
             pasteProducer,
             pasteReleaseService,
             soundService,
-            sourceExclusionService,
         )
     } else {
         throw IllegalStateException("Unsupported platform: ${platform.name}")
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/paste/LinuxPasteboardService.kt` (modified, +40/-37)
```diff
@@ -56,14 +56,14 @@ import java.nio.charset.Charset
  */
 class LinuxPasteboardService(
     override val appWindowManager: DesktopAppWindowManager,
+    override val capturePolicy: ClipboardCapturePolicy,
     override val configManager: CommonConfigManager,
     override val currentPaste: CurrentPaste,
     override val notificationManager: NotificationManager,
     override val pasteConsumer: TransferableConsumer,
     override val pasteProducer: TransferableProducer,
     override val pasteReleaseService: PasteReleaseService,
     override val soundService: SoundService,
-    override val sourceExclusionService: DesktopSourceExclusionService,
 ) : AbstractPasteboardService() {
 
     companion object {
@@ -159,28 +159,28 @@ class LinuxPasteboardService(
             logger.info { "notify change event (wayland)" }
             changeCount++
         }
-        if (mimeTypes.contains(PasteDataFlavors.CROSSPASTE_ORIGIN_MIME)) {
-            logger.debug { "Ignoring the bridged echo of our own clipboard write" }
-            return
-        }
-        if (PasswordManagerHints.isConcealedOnLinux(mimeTypes)) {
-            logger.debug { "Ignoring concealed clipboard content" }
-            return
-        }
-
-        val source =
-            if (selection.initial) {
-                null
-            } else {
-                controlUtils
-                    .ensureMinExecutionTime(delayTime = 20) {
-                        appWindowManager.getCurrentActiveAppName()
-                    }.getOrNull()
+        val decision =
+            capturePolicy.evaluate(
+                metadata = ClipboardMetadata(types = mimeTypes.toSet()),
+                resolveFallbackSource = {
+                    if (selection.initial) {
+                        null
+                    } else {
+                        controlUtils
+                            .ensureMinExecutionTime(delayTime = 20) {
+                                appWindowManager.getCurrentActiveAppName()
+                            }.getOrNull()
+                    }
+                },
+            )
+        val capture =
+            when (decision) {
+                is ClipboardCaptureDecision.Ignore -> {
+                    logger.debug { "Ignoring Wayland selection: ${decision.reason}" }
+                    return
+                }
+                is ClipboardCaptureDecision.Capture -> decision
             }
-        if (sourceExclusionService.isExcluded(source)) {
-            logger.debug { "Ignoring excluded source: $source" }
-            return
-        }
 
         val contents =
             WaylandClipboardSnapshot.create(mimeTypes) { mimeType -> monitor.read(selection, mimeType) }
@@ -198,7 +198,7 @@ class LinuxPasteboardService(
         scope.launch(CoroutineName("LinuxPasteboardServiceConsumer")) {
             pasteConsumer.consume(
                 DesktopReadTransferable(contents),
-                PasteSourceContext(source = source, remote = false),
+                capture.sourceContext,
             )
         }
     }
@@ -272,7 +272,7 @@ class LinuxPasteboardService(
         scope: CoroutineScope,
         firstChange: Boolean = false,
     ) {
-        val source =
+        val foregroundSource =
             if (firstChange) {
                 null
             } else {
@@ -282,27 +282,33 @@ class LinuxPasteboardService(
                     }.getOrNull()
             }
 
-        if (sourceExclusionService.isExcluded(source)) {
-            logger.debug { "Ignoring excluded source: $source" }
-            return
-        }
-
         // XFixes only says the selection owner changed, not that the owner can
         // already serve data. Under XWayland the bridge keeps failing conversions
         // ("Owner failed to convert data") for hundreds of ms after the notify,
         // so probe TARGETS directly and start the AWT read only once the owner
         // actually answers — the read below then almost always succeeds first try.
-        // The same TARGETS answer carries the password-manager hint, if any.
+        // The same TARGETS answer carries password-manager and external-sync hints.
         val targets = X11ClipboardReader.awaitClipboardTargets(CLIPBOARD_READY_TIMEOUT_MS)
         if (targets == null) {
             logger.warn {
                 "Clipboard owner not ready within ${CLIPBOARD_READY_TIMEOUT_MS}ms, reading anyway"
             }
-        } else if (PasswordManagerHints.isConcealedOnLinux(targets)) {
-            logger.debug { "Ignoring concealed clipboard content" }
-            return
         }
 
+        val decision =
+            capturePolicy.evaluate(
+                metadata = ClipboardMetadata(types = targets?.toSet().orEmpty()),
+                resolveFallbackSource = { foregroundSource },
+            )
+        val capture =
+            when (decision) {
+                is ClipboardCaptureDecision.Ignore -> {
+                    logger.debug { "Ignoring X11 clipboard chan
```

---

### Incident Patch 3: `3b73ec79` (2026-11-28)
**Commit Message**: :bug: Record observed peer source IP on authenticated sync requests (#5350)

Fixes #5349

Record the observed TCP source IP (`call.request.origin.remoteAddress`) on authenticated pairing and encrypted heartbeat requests so peers communicating across VPNs or different subnets (e.g. Tailscale) can learn each other's reachable return address without VPN-specific interface heuristics:

- Normalize non-loopback, non-unspecified IPv4 literals (unwrapping `::ffff:` IPv4-mapped IPv6) via `NetUtils.normalizeRoutableIpv4`.
- Forward `origin.remoteAddress` from `/sync/pairing/v3/commit`, `/sync/trust`, `/sync/trust/v2/confirm`, and `/sync/heartbeat/syncInfo` into `GeneralSyncManager.trustSyncInfo`, adding it as a candidate `HostInfo` for normal reachability verification (without forcing `CONNECTED`) and triggering `fastReconnect()` when a `DISCONNECTED` peer learns a new candidate address.
- In `SyncResolver.heartbeat`, send one authenticated `POST /sync/heartbeat/syncInfo` on first contact, `forceResolve`, or local interface changes even when `subnetMatchedHostInfo` is empty, then return to plain `GET /sync/heartbeat`.
- Have `AddDeviceDialog` call `SyncManager.updateSyncInfoAndReconnect` so

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/DefaultServerModule.kt` (modified, +2/-1)
```diff
@@ -185,6 +185,7 @@ open class DefaultServerModule(
         appInstanceId: String,
         host: String?,
         preRegisteredSyncInfo: SyncInfo?,
+        observedRemoteAddress: String?,
     ) {
         // The pre-registered SyncInfo comes from a client-supplied header; the trust
         // decision was made for the AUTHENTICATED appInstanceId, so a header carrying
@@ -204,7 +205,7 @@ open class DefaultServerModule(
                 }
                 ?: verifiedPreRegistered
         if (syncInfo != null) {
-            syncRoutingApi.trustSyncInfo(syncInfo, host)
+            syncRoutingApi.trustSyncInfo(syncInfo, host, observedRemoteAddress)
         } else {
             logger.warn { "trustSyncInfo: $appInstanceId not found in nearby devices or preRegistered" }
         }
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/routing/PairingV3Routing.kt` (modified, +2/-2)
```diff
@@ -37,7 +37,7 @@ fun Routing.pairingV3Routing(
     pairingProtocolV3Service: PairingProtocolV3Service,
     pairingVersionCoordinator: PairingVersionCoordinator,
     releasePendingKeyExchange: (String) -> Unit,
-    trustSyncInfo: (String, String?, SyncInfo?) -> Unit,
+    trustSyncInfo: (String, String?, SyncInfo?, String?) -> Unit,
 ) {
     post("/sync/pairing/v3/intent") {
         getAppInstanceId(call)?.let { appInstanceId ->
@@ -117,7 +117,7 @@ fun Routing.pairingV3Routing(
                                     logger.warn(e) { "Failed to parse ${SyncInfoHeaderCodec.HEADER} header" }
                                 }.getOrNull()
                         }
-                    trustSyncInfo(appInstanceId, host, clientSyncInfo)
+                    trustSyncInfo(appInstanceId, host, clientSyncInfo, host)
                     successResponse(call, result.value)
                 }
 
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/routing/SyncRouting.kt` (modified, +8/-4)
```diff
@@ -36,6 +36,7 @@ import com.crosspaste.utils.getAppInstanceId
 import com.crosspaste.utils.successResponse
 import io.github.oshai.kotlinlogging.KotlinLogging
 import io.ktor.server.application.*
+import io.ktor.server.plugins.*
 import io.ktor.server.request.*
 import io.ktor.server.routing.*
 
@@ -52,7 +53,7 @@ fun Routing.syncRouting(
     syncApi: SyncApi,
     syncInfoFactory: SyncInfoFactory,
     syncRoutingApi: SyncRoutingApi,
-    trustSyncInfo: (String, String?, SyncInfo?) -> Unit,
+    trustSyncInfo: (String, String?, SyncInfo?, String?) -> Unit,
     releasePendingKeyExchange: (String) -> Unit,
     pairingVersionCoordinator: PairingVersionCoordinator,
     // No-downgrade rule (pairing v3 design §17.2): while a v3 pairing session is
@@ -118,7 +119,8 @@ fun Routing.syncRouting(
                         appInfo = receivedSyncInfo.appInfo.copy(appInstanceId = appInstanceId),
                     )
                 val host = call.request.host()
-                syncRoutingApi.trustSyncInfo(syncInfo, host)
+                val remoteAddress = runCatching { call.request.origin.remoteAddress }.getOrNull()
+                syncRoutingApi.trustSyncInfo(syncInfo, host, remoteAddress)
                 logger.info { "$appInstanceId heartbeat to ${appInfo.appInstanceId} success" }
             }.onSuccess {
                 successResponse(call, syncApi.VERSION)
@@ -329,12 +331,13 @@ fun Routing.syncRouting(
                     )
                 }.onSuccess { trustResponse ->
                     val host = call.request.headers["crosspaste-host"]
+                    val remoteAddress = runCatching { call.request.origin.remoteAddress }.getOrNull()
                     val clientSyncInfo = call.clientSyncInfo()
                     // Atomic release: decrements the refresh count only if this
                     // verifier was still pending (a QR token-cache trust never
                     // requested /sync/showToken, so it has nothing to release).
                     appTokenApi.releaseVerifier(appInstanceId)
-                    trustSyncInfo(appInstanceId, host, clientSyncInfo)
+                    trustSyncInfo(appInstanceId, host, clientSyncInfo, remoteAddress)
                     successResponse(call, trustResponse)
                 }.onFailure { e ->
                     logger.error(e) { "Trust request failed for $appInstanceId" }
@@ -501,12 +504,13 @@ fun Routing.syncRouting(
                     )
                 }.onSuccess { response ->
                     val host = call.request.headers["crosspaste-host"]
+                    val remoteAddress = runCatching { call.request.origin.remoteAddress }.getOrNull()
                     val clientSyncInfo = call.clientSyncInfo()
                     // Consumes the pending exchange and unconditionally releases
                     // its refresh count + verifier — the stored entry, not the
                     // overlay's visibility, owns those resources.
                     releasePendingKeyExchange(appInstanceId)
-                    trustSyncInfo(appInstanceId, host, clientSyncInfo)
+                    trustSyncInfo(appInstanceId, host, clientSyncInfo, remoteAddress)
                     successResponse(call, response)
                 }.onFailure { e ->
                     logger.error(e) { "v2 confirm failed for $appInstanceId" }
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/net/routing/SyncRoutingApi.kt` (modified, +1/-0)
```diff
@@ -62,6 +62,7 @@ interface SyncRoutingApi {
     fun trustSyncInfo(
         syncInfo: SyncInfo,
         host: String?,
+        observedRemoteAddress: String? = null,
     )
 
     fun removeSyncHandler(appInstanceId: String)
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/sync/GeneralSyncManager.kt` (modified, +67/-4)
```diff
@@ -1,6 +1,7 @@
 package com.crosspaste.sync
 
 import com.crosspaste.db.sync.ConnectInfo
+import com.crosspaste.db.sync.HostInfo
 import com.crosspaste.db.sync.SyncRuntimeInfo
 import com.crosspaste.db.sync.SyncRuntimeInfoDao
 import com.crosspaste.db.sync.SyncState
@@ -13,6 +14,7 @@ import com.crosspaste.net.ws.WsSessionManager
 import com.crosspaste.pairing.v3.PairingCapabilityFlag
 import com.crosspaste.pairing.v3.PairingV3
 import com.crosspaste.utils.HostAndPort
+import com.crosspaste.utils.NetUtils
 import com.crosspaste.utils.buildUrl
 import com.crosspaste.utils.ioDispatcher
 import com.crosspaste.utils.mainDispatcher
@@ -443,9 +445,26 @@ class GeneralSyncManager(
         }
     }
 
+    override fun updateSyncInfoAndReconnect(syncInfo: SyncInfo) {
+        rememberPairingCredentialType(syncInfo)
+        realTimeSyncScope.launch {
+            val written =
+                writeSyncInfoUnlessRemoving(syncInfo) {
+                    syncRuntimeInfoDao.insertOrUpdateSyncInfo(syncInfo)
+                }
+            if (written) {
+                val handler = internalSyncHandlers[syncInfo.appInfo.appInstanceId]
+                if (handler != null && handler.currentSyncRuntimeInfo.connectState == SyncState.DISCONNECTED) {
+                    handler.fastReconnect()
+                }
+            }
+        }
+    }
+
     override fun trustSyncInfo(
         syncInfo: SyncInfo,
         host: String?,
+        observedRemoteAddress: String?,
     ) {
         rememberPairingCredentialType(syncInfo)
         realTimeSyncScope.launch {
@@ -455,22 +474,66 @@ class GeneralSyncManager(
                         ConnectInfo(it.networkPrefixLength, it.hostAddress)
                     }
                 }
-            writeSyncInfoUnlessRemoving(syncInfo) {
-                syncRuntimeInfoDao.insertOrUpdateSyncInfo(syncInfo, connectInfo)
+            val normalizedRemote = NetUtils.normalizeRoutableIpv4(observedRemoteAddress)
+            // When an authenticated peer connects over a VPN/cross-subnet link (e.g. Tailscale),
+            // its self-advertised addresses may only list its LAN interface or carry a /32 mask.
+            // Keep the observed TCP source IP as a candidate for normal reachability verification
+            // (never forcing CONNECTED directly, so an unroutable SNAT source simply fails probing).
+            val effectiveSyncInfo =
+                if (normalizedRemote != null &&
+                    !syncInfo.endpointInfo.platform.isExtension() &&
+                    syncInfo.endpointInfo.port > 0 &&
+                    syncInfo.endpointInfo.hostInfoList.none { it.hostAddress == normalizedRemote }
+                ) {
+                    val observedHost =
+                        HostInfo(
+                            networkPrefixLength = 32,
+                            hostAddress = normalizedRemote,
+                        )
+                    val mergedHosts =
+                        if (connectInfo == null) {
+                            listOf(observedHost) + syncInfo.endpointInfo.hostInfoList
+                        } else {
+                            syncInfo.endpointInfo.hostInfoList + observedHost
+                        }
+                    syncInfo.copy(
+                        endpointInfo = syncInfo.endpointInfo.copy(hostInfoList = mergedHosts),
+                    )
+                } else {
+                    syncInfo
+                }
+
+            val existingHandler = internalSyncHandlers[syncInfo.appInfo.appInstanceId]
+            val shouldFastReconnect =
+                existingHandler != null &&
+                    existingHandler.currentSyncRuntimeInfo.connectState == SyncState.DISCONNECTED &&
+                    connectInfo == null &&
+                    normalizedRemote != null &&
+                    effectiveSyncInfo.endpointInfo.hostInfoList.any { it.hostAddress == normalizedRemote } &&
+                    existingHandler.currentSyncRuntimeInfo.hostInfoList.none { it.hostAddress == normalizedRemote }
+
+            val written =
+                writeSyncInfoUnlessRemoving(effectiveSyncInfo) {
+                    syncRuntimeInfoDao.insertOrUpdateSyncInfo(effectiveSyncInfo, connectInfo)
+                }
+            if (written && shouldFastReconnect) {
+                existingHandler.fastReconnect()
             }
         }
     }
 
     private suspend fun writeSyncInfoUnlessRemoving(
         syncInfo: SyncInfo,
         write: suspend () -> Unit,
-    ) {
+    ): Boolean {
         val appInstanceId = syncInfo.appInfo.appInstanceId
-        syncInfoWriteMutex.withLock {
+        return syncInfoWriteMutex.withLock {
             if (appInstanceId in removingDevices) {
                 logger.info { "Drop SyncInfo write for $appInstanceId: removal in progress" }
+                false
             } else {
                 write()
+                true
             }
         }
     }
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/sync/MarketingSyncManager.kt` (modified, +1/-0)
```diff
@@ -141,6 +141,7 @@ class MarketingSyncManager : SyncManager {
     override fun trustSyncInfo(
         syncInfo: SyncInfo,
         host: String?,
+        observedRemoteAddress: String?,
     ) {
     }
 
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/sync/SyncManager.kt` (modified, +4/-0)
```diff
@@ -66,6 +66,10 @@ interface SyncManager : SyncRoutingApi {
     // abandons pairing before confirm. Routes to POST /sync/trust/v2/cancel.
     fun cancelPairing(appInstanceId: String)
 
+    fun updateSyncInfoAndReconnect(syncInfo: SyncInfo) {
+        updateSyncInfo(syncInfo)
+    }
+
     fun refresh(
         ids: List<String> = listOf(),
         callback: () -> Unit = {},
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/sync/SyncResolver.kt` (modified, +62/-19)
```diff
@@ -8,6 +8,7 @@ import com.crosspaste.db.sync.SyncRuntimeInfoDao
 import com.crosspaste.db.sync.SyncState
 import com.crosspaste.dto.secure.KeyExchangeResponse
 import com.crosspaste.exception.StandardErrorCode
+import com.crosspaste.net.NetworkInterfaceInfo
 import com.crosspaste.net.NetworkInterfaceService
 import com.crosspaste.net.PasteBonjourService
 import com.crosspaste.net.SyncInfoFactory
@@ -57,15 +58,22 @@ class SyncResolver(
 
     private val deviceMutex = StripedMutex()
 
-    // Last subnet-matched address set we advertised to each peer over the liveness heartbeat,
+    private data class HeartbeatAdvertiseKey(
+        val peerHost: String,
+        val advertisedHosts: List<HostInfo>,
+        val localAddresses: List<String>,
+    )
+
+    // Last advertisement snapshot delivered to each peer over the liveness heartbeat,
     // keyed by appInstanceId. We piggyback our address onto the heartbeat so a peer learns our
     // (possibly changed) return address without waiting for the next mDNS round (#4509), but
     // only when it actually changed — re-posting every cycle would re-run the peer's
-    // trustSyncInfo (a DB write) on every heartbeat. A real IP change recomputes a different
-    // list, so the next heartbeat re-advertises; any non-success drops the entry so a
-    // reconnect re-advertises too. Cleared on MarkExit/RemoveDevice so a gracefully-departed
-    // device leaves nothing behind (no heartbeat would ever come to evict it otherwise).
-    private val lastHeartbeatAdvertised: MutableMap<String, List<HostInfo>> = ConcurrentMap()
+    // trustSyncInfo (a DB write) on every heartbeat. For cross-subnet/VPN peers where
+    // advertisedHosts is empty, localAddresses tracks all local interface IPs (including
+    // unselected VPN adapters) and forceResolve clears the entry so VPN route changes or
+    // WS reconnects re-advertise once. Any non-success drops the entry too, and
+    // MarkExit/RemoveDevice clear it on departure.
+    private val lastHeartbeatAdvertised: MutableMap<String, HeartbeatAdvertiseKey> = ConcurrentMap()
 
     private fun SyncEvent.appInstanceId(): String =
         when (this) {
@@ -488,6 +496,11 @@ class SyncResolver(
 
     private suspend fun SyncRuntimeInfo.forceResolve(callback: ResolveCallback) {
         logger.info { "Force resolve $appInstanceId" }
+        // Invalidate the heartbeat advertisement cache so explicit refreshes, fast reconnects,
+        // and WebSocket drop recoveries re-send one authenticated SyncInfo heartbeat (allowing
+        // cross-subnet/VPN peers to learn a changed source IP even when the subnet-matched list
+        // stays empty).
+        lastHeartbeatAdvertised.remove(appInstanceId)
         refreshSyncInfo(appInstanceId, hostInfoList)
         resolve(callback)
     }
@@ -580,13 +593,18 @@ class SyncResolver(
     ): Int {
         val hostAndPort = HostAndPort(host, port)
 
-        // Piggyback our current return address onto the heartbeat (#4509). Advertise only the
-        // local interface(s) on the peer's subnet — the address it can actually route to — and
-        // only when it differs from what we last delivered, so a steady connection tells each
-        // peer exactly once and then sends plain GET heartbeats.
-        val advertiseHostInfo = subnetMatchedHostInfo(host)
+        // Piggyback our current return address onto the heartbeat (#4509). Advertise the
+        // local interface(s) on the peer's subnet — and on first contact / reconnect with a
+        // cross-subnet or VPN peer (where subnetMatchedHostInfo is empty), still send one
+        // authenticated POST /sync/heartbeat/syncInfo so the peer can observe our real TCP
+        // source address and connect back. Once delivered, steady-state heartbeats drop back
+        // to plain GET until the advertised list changes or the connection fails.
+        val currentInterfaces = networkInterfaceService.getCurrentUseNetworkInterfaces()
+        val hasLocalInterface = currentInterfaces.isNotEmpty()
+        val advertiseHostInfo = subnetMatchedHostInfo(host, currentInterfaces)
+        val advertiseKey = buildHeartbeatAdvertiseKey(host, currentInterfaces, advertiseHostInfo)
         val advertiseSyncInfo =
-            if (advertiseHostInfo.isNotEmpty() && lastHeartbeatAdvertised[targetAppInstanceId] != advertiseHostInfo) {
+            if (hasLocalInterface && lastHeartbeatAdvertised[targetAppInstanceId] != advertiseKey) {
                 syncInfoFactory.createSyncInfo(advertiseHostInfo)
             } else {
                 null
@@ -602,7 +620,7 @@ class SyncResolver(
 
         if (result is SuccessResult) {
             // Mark delivered only on success, so a failed heartbeat re-advertises next time.
-            advertiseSyncInfo?.let { lastHeartbeatAdvertised[targetAppInstanceId] = advertiseHostInfo }
+            advertiseSyncInfo?.let { lastHeartbeatAdvertised[targetAppInstanceId] = advertiseKey }
         } else {
     
```

#### Recent Merged Pull Requests:
- **PR #5353** (2026-11-28): :bug: Avoid blocking outbound heartbeats when local server port is not ready (@guiyanakuang)
- **PR #5352** (2026-11-28): :bug: recognize RustDesk clipboard owner marker and macOS pasteboard source metadata (#5351) (@guiyanakuang)
- **PR #5350** (2026-11-28): :bug: Record observed peer source IP on authenticated sync requests (@guiyanakuang)
- **PR #5348** (2026-11-26): ⬆️ Bump ch.qos.logback:logback-classic from 1.6.6 to 1.6.8 (@dependabot[bot])
- **PR #5347** (2026-11-26): ⬆️ Bump com.helger:ph-css from 8.4.0 to 8.4.1 (@dependabot[bot])
- **PR #5346** (2026-11-23): :bug: Add WS pause gating, inbound business queue budget, and extension heartbeat_ack support (@guiyanakuang)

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

## X. :bug: Avoid blocking outbound heartbeats when local server port is not ready

**RULE**:
When implementing operations in `app/src/commonMain/kotlin/com/crosspaste/app/EndpointInfoFactory.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CrossPaste/crosspaste-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a811d41b`: :bug: Avoid blocking outbound heartbeats when local server port is not ready. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `app/src/commonMain/kotlin/com/crosspaste/app/EndpointInfoFactory.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
        return buildEndpointInfo(hostInfoList, port)
    }

    /**
     * Non-blocking variant of [createEndpointInfo]. Returns null when the local
     * server is not yet listening (`port <= 0`), avoiding indefinite suspension
     * on callers that hold per-device locks (such as outbound heartbeats).
     */
    fun createEndpointInfoIfReady(hostInfoList: List<HostInfo>): EndpointInfo? {
        val port = pasteServer.value.portFlow.value
        if (port <= 0) return null
        return buildEndpointInfo(hostInfoList, port)
    }

    private fun buildEndpointInfo(
        hostInfoList: List<HostInfo>,
        port: Int,
    ): EndpointInfo =
        EndpointInfo(
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
        return EndpointInfo(
    }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a811d41b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
