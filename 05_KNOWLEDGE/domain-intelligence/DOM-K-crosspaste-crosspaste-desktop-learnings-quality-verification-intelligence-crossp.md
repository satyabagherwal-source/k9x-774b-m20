# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: crosspaste-crosspaste-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "crosspaste-crosspaste-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T18:11:36.217Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crosspaste-crosspaste-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crosspaste-crosspaste-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T18:11:36.217Z`  
> **Learning ID**: `LEARN-EVO-crosspaste-crosspaste-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from crosspaste-crosspaste-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`  
> **Source**: github ([https://github.com/CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop))  
> **Source Version**: `75656821`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T18:11:19.490Z  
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
> **Harvest Timestamp**: 2026-12-04T18:11:19.483Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `CrossPaste/crosspaste-desktop`
- **Description**: Cross-device clipboard sync for macOS, Windows & Linux — end-to-end encrypted, LAN-only, no cloud. OCR, CLI and MCP server built in.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2760 stars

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

### Incident Patch 1: `fe20bcad` (2026-12-04)
**Commit Message**: :bug: preserve earlier poll deadline and retry promptly on fastReconnect failure (#5369)

Preserve any already-scheduled earlier (or already-due) polling deadline during `GeneralSyncHandler.fastReconnect()` and fall back to the first short retry step when the immediate `ForceResolve` still lands in `DISCONNECTED`.

- Add `resetBackoffPreservingEarlierDeadline()` and `failPreservingEarlierDeadline()` to `SyncPollingManager`, preserving any scheduled deadline (`existing > 0L`) that is earlier than the new deadline while leaving `reset()` / `fail()` unchanged.
- Add trailing defaulted `onReconnectFailure` to `ResolveCallback`, invoked by `SyncResolver` when `SyncEvent.ForceResolve` ends in `DISCONNECTED`, without changing `markPollFailure` behavior for manual `forceResolve()` refreshes.
- Wire `GeneralSyncHandler.fastReconnect()` to use `resetBackoffPreservingEarlierDeadline()` and `failPreservingEarlierDeadline()`.
- Add virtual-clock and callback regression tests in `SyncPollingManagerTest`, `GeneralSyncHandlerTest`, and `SyncResolverTest`.

**File**: `app/src/commonMain/kotlin/com/crosspaste/sync/GeneralSyncHandler.kt` (modified, +20/-7)
```diff
@@ -60,11 +60,15 @@ class GeneralSyncHandler(
             }
     }
 
-    private fun createCallback(onComplete: () -> Unit = {}): ResolveCallback =
+    private fun createCallback(
+        onComplete: () -> Unit = {},
+        onReconnectFailure: suspend () -> Unit = {},
+    ): ResolveCallback =
         ResolveCallback(
             updateVersionRelation = ::updateVersionRelation,
             markPollFailure = {},
             onComplete = onComplete,
+            onReconnectFailure = onReconnectFailure,
         )
 
     // @VisibleForTesting
@@ -183,12 +187,21 @@ class GeneralSyncHandler(
     }
 
     override suspend fun fastReconnect() {
-        // A paired-but-DISCONNECTED peer just proved reachable via mDNS serviceResolved.
-        // Treat that reachability edge as a fresh start: clear the connection-failure
-        // backoff so the polling fallback retries promptly if this immediate attempt
-        // races the peer's server coming up, then drive an immediate reconnect.
-        syncPollingManager.reset()
-        forceResolve()
+        // A paired-but-DISCONNECTED peer just proved reachable via mDNS serviceResolved
+        // or a user-initiated reconnect (QR scan / manual IP entry). Clear the failure
+        // backoff without pushing any already-scheduled earlier poll further out, and
+        // if this immediate attempt still lands in DISCONNECTED (e.g. racing the peer's
+        // server coming up), fall back to the first short retry step while preserving
+        // any earlier scheduled deadline.
+        syncPollingManager.resetBackoffPreservingEarlierDeadline()
+        emitEvent(
+            SyncEvent.ForceResolve(
+                currentSyncRuntimeInfo,
+                createCallback(
+                    onReconnectFailure = { syncPollingManager.failPreservingEarlierDeadline() },
+                ),
+            ),
+        )
     }
 
     override suspend fun updateAllowSend(allowSend: Boolean) {
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/sync/ResolveCallback.kt` (modified, +1/-0)
```diff
@@ -6,4 +6,5 @@ data class ResolveCallback(
     val updateVersionRelation: (VersionRelation) -> Unit,
     val markPollFailure: suspend () -> Unit = {},
     val onComplete: () -> Unit = {},
+    val onReconnectFailure: suspend () -> Unit = {},
 )
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/sync/SyncPollingManager.kt` (modified, +36/-3)
```diff
@@ -50,6 +50,18 @@ class SyncPollingManager(
         }
     }
 
+    /**
+     * Clears the failure count for a fast-reconnect attempt without pushing an
+     * already-scheduled earlier poll further into the future.
+     */
+    suspend fun resetBackoffPreservingEarlierDeadline() {
+        stateMutex.withLock {
+            failTimeRef.value = 0
+            stateVersionRef.update { it + 1 }
+            updateNextExecutionTimeInternal(preserveEarlierDeadline = true)
+        }
+    }
+
     suspend fun fail() {
         stateMutex.withLock {
             failTimeRef.update { it + 1 }
@@ -59,7 +71,20 @@ class SyncPollingManager(
         }
     }
 
-    private fun updateNextExecutionTimeInternal() {
+    /**
+     * Advances to the next backoff step after a failed fast-reconnect attempt,
+     * keeping whichever is earlier between the newly computed backoff deadline
+     * and any already-scheduled future poll.
+     */
+    suspend fun failPreservingEarlierDeadline() {
+        stateMutex.withLock {
+            failTimeRef.update { it + 1 }
+            stateVersionRef.update { it + 1 }
+            updateNextExecutionTimeInternal(preserveEarlierDeadline = true)
+        }
+    }
+
+    private fun updateNextExecutionTimeInternal(preserveEarlierDeadline: Boolean = false) {
         val currentFailTime = failTimeRef.value
         val delayTime =
             if (currentFailTime > 0) {
@@ -69,8 +94,16 @@ class SyncPollingManager(
                 DEFAULT_POLL_INTERVAL
             }
 
-        val newTime = now() + delayTime
-        nextExecutionTime.value = newTime
+        val currentNow = now()
+        val newTime = currentNow + delayTime
+        val existing = nextExecutionTime.value
+        val updatedTime =
+            if (preserveEarlierDeadline && existing > 0L) {
+                min(existing, newTime)
+            } else {
+                newTime
+            }
+        nextExecutionTime.value = updatedTime
     }
 
     fun startPollingResolve(action: suspend () -> Unit): Job =
```

**File**: `app/src/commonMain/kotlin/com/crosspaste/sync/SyncResolver.kt` (modified, +5/-3)
```diff
@@ -118,7 +118,9 @@ class SyncResolver(
                     }
 
                     is SyncEvent.ForceResolve -> {
-                        syncRuntimeInfo.forceResolve(event.callback)
+                        if (syncRuntimeInfo.forceResolve(event.callback) == SyncState.DISCONNECTED) {
+                            event.callback.onReconnectFailure()
+                        }
                     }
 
                     is SyncEvent.TrustByBearerToken -> {
@@ -508,15 +510,15 @@ class SyncResolver(
         } ?: discoverAndConnect(callback)
     }
 
-    private suspend fun SyncRuntimeInfo.forceResolve(callback: ResolveCallback) {
+    private suspend fun SyncRuntimeInfo.forceResolve(callback: ResolveCallback): Int {
         logger.info { "Force resolve $appInstanceId" }
         // Invalidate the heartbeat advertisement cache so explicit refreshes, fast reconnects,
         // and WebSocket drop recoveries re-send one authenticated SyncInfo heartbeat (allowing
         // cross-subnet/VPN peers to learn a changed source IP even when the subnet-matched list
         // stays empty).
         lastHeartbeatAdvertised.remove(appInstanceId)
         refreshSyncInfo(appInstanceId, hostInfoList)
-        resolve(callback)
+        return resolve(callback)
     }
 
     /**
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/sync/GeneralSyncHandlerTest.kt` (modified, +49/-0)
```diff
@@ -624,4 +624,53 @@ class GeneralSyncHandlerTest {
             assertEquals(before, after)
             childScope.cancel()
         }
+
+    @Test
+    fun fastReconnectCallback_onReconnectFailure_incrementsFailCount() =
+        runTest {
+            val emitter = TestEmitter()
+            val childScope = CoroutineScope(coroutineContext + Job())
+            val syncRuntimeInfo = createSyncRuntimeInfo(connectState = SyncState.DISCONNECTED)
+
+            val handler = GeneralSyncHandler(syncRuntimeInfo, emitter.emitEvent, childScope)
+            advanceTimeBy(SMALL_ADVANCE_MS)
+
+            repeat(3) { handler.createPollingCallback().markPollFailure() }
+            emitter.events.clear()
+
+            handler.fastReconnect()
+            advanceTimeBy(SMALL_ADVANCE_MS)
+
+            assertEquals(0, handler.syncPollingManager.currentFailCount)
+            val forceEvent = emitter.events.filterIsInstance<SyncEvent.ForceResolve>().single()
+
+            // Ordinary poll-failure hook stays a no-op; fast-reconnect failure hook advances to step 1.
+            forceEvent.callback.markPollFailure()
+            assertEquals(0, handler.syncPollingManager.currentFailCount)
+
+            forceEvent.callback.onReconnectFailure()
+            assertEquals(1, handler.syncPollingManager.currentFailCount)
+            childScope.cancel()
+        }
+
+    @Test
+    fun forceResolveCallback_onReconnectFailure_isNoOp() =
+        runTest {
+            val emitter = TestEmitter()
+            val childScope = CoroutineScope(coroutineContext + Job())
+            val syncRuntimeInfo = createConnectedSyncRuntimeInfo()
+
+            val handler = GeneralSyncHandler(syncRuntimeInfo, emitter.emitEvent, childScope)
+            advanceTimeBy(SMALL_ADVANCE_MS)
+
+            handler.forceResolve()
+            advanceTimeBy(SMALL_ADVANCE_MS)
+
+            val forceEvent = emitter.events.filterIsInstance<SyncEvent.ForceResolve>().single()
+            val before = handler.syncPollingManager.currentFailCount
+            forceEvent.callback.onReconnectFailure()
+
+            assertEquals(before, handler.syncPollingManager.currentFailCount)
+            childScope.cancel()
+        }
 }
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/sync/SyncPollingManagerTest.kt` (modified, +107/-0)
```diff
@@ -206,4 +206,111 @@ class SyncPollingManagerTest {
             assertEquals(1, h.actionCount, "Action must not run again after cancellation")
             h.scope.cancel()
         }
+
+    @Test
+    fun resetBackoffPreservingEarlierDeadline_keepsEarlierScheduledPoll() =
+        runTest {
+            val h = Harness(this)
+            repeat(7) { h.manager.fail() }
+            h.manager.startPollingResolve { h.actionCount++ }
+            runCurrent()
+            // 60.5s backoff active; advance until 5s remain before the next poll.
+            advanceTimeBy(55_500)
+            runCurrent()
+
+            h.manager.resetBackoffPreservingEarlierDeadline()
+
+            assertEquals(0, h.manager.currentFailCount)
+            assertFiresAt(h, 5_000)
+            h.scope.cancel()
+        }
+
+    @Test
+    fun resetBackoffPreservingEarlierDeadline_capsLongerBackoffToDefaultInterval() =
+        runTest {
+            val h = Harness(this)
+            repeat(7) { h.manager.fail() }
+            h.manager.startPollingResolve { h.actionCount++ }
+            runCurrent()
+
+            // Existing deadline is 60.5s out; resetting caps it to the 60s default.
+            h.manager.resetBackoffPreservingEarlierDeadline()
+
+            assertEquals(0, h.manager.currentFailCount)
+            assertFiresAt(h, 60_000)
+            h.scope.cancel()
+        }
+
+    @Test
+    fun failPreservingEarlierDeadline_pullsFarDeadlineForwardToFirstBackoff() =
+        runTest {
+            val h = Harness(this)
+            h.manager.startPollingResolve { h.actionCount++ }
+            runCurrent()
+            advanceTimeBy(10_000)
+            runCurrent()
+
+            // 50s left on default schedule; a failed fast reconnect pulls retry forward to 1.5s.
+            h.manager.failPreservingEarlierDeadline()
+
+            assertEquals(1, h.manager.currentFailCount)
+            assertFiresAt(h, 1_500)
+            h.scope.cancel()
+        }
+
+    @Test
+    fun failPreservingEarlierDeadline_keepsEvenEarlierScheduledPoll() =
+        runTest {
+            val h = Harness(this)
+            h.manager.startPollingResolve { h.actionCount++ }
+            runCurrent()
+            // Only 500ms remain before the next poll.
+            advanceTimeBy(59_500)
+            runCurrent()
+
+            h.manager.failPreservingEarlierDeadline()
+
+            assertEquals(1, h.manager.currentFailCount)
+            assertFiresAt(h, 500)
+            h.scope.cancel()
+        }
+
+    @Test
+    fun resetBackoffPreservingEarlierDeadline_whenPollAlreadyDue_stillExecutesImmediately() =
+        runTest {
+            val h = Harness(this)
+            repeat(3) { h.manager.fail() }
+            h.manager.startPollingResolve { h.actionCount++ }
+            runCurrent()
+            // Advance exactly to the 4.5s due timestamp without resuming the task scheduled at 4.5s.
+            advanceTimeBy(4_500)
+            assertEquals(0, h.actionCount)
+
+            h.manager.resetBackoffPreservingEarlierDeadline()
+            runCurrent()
+
+            assertEquals(0, h.manager.currentFailCount)
+            assertEquals(1, h.actionCount, "Due poll must not be deferred by fast-reconnect reset")
+            assertFiresAt(h, 60_000)
+            h.scope.cancel()
+        }
+
+    @Test
+    fun failPreservingEarlierDeadline_whenPollAlreadyDue_stillExecutesImmediately() =
+        runTest {
+            val h = Harness(this)
+            h.manager.startPollingResolve { h.actionCount++ }
+            runCurrent()
+            // Advance exactly to the 60s due timestamp without resuming the task scheduled at 60s.
+            advanceTimeBy(60_000)
+            assertEquals(0, h.actionCount)
+
+            h.manager.failPreservingEarlierDeadline()
+            runCurrent()
+
+            assertEquals(1, h.manager.currentFailCount)
+            assertEquals(1, h.actionCount, "Due poll must not be deferred by fast-reconnect failure")
+            assertFiresAt(h, 1_500)
+            h.scope.cancel()
+        }
 }
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/sync/SyncResolverTest.kt` (modified, +48/-0)
```diff
@@ -2060,6 +2060,54 @@ class SyncResolverTest {
             assertEquals(0, counter.calls)
         }
 
+    @Test
+    fun forceResolve_unreachable_invokesOnReconnectFailureWithoutMarkingPollFailure() =
+        runTest {
+            val deps = TestDeps()
+            val resolver = deps.createResolver()
+            val syncRuntimeInfo = createSyncRuntimeInfo()
+            deps.stubDbRead(syncRuntimeInfo)
+            deps.stubUnreachable()
+
+            var pollFailures = 0
+            var reconnectFailures = 0
+            val callback =
+                ResolveCallback(
+                    updateVersionRelation = {},
+                    markPollFailure = { pollFailures++ },
+                    onReconnectFailure = { reconnectFailures++ },
+                )
+            resolver.emitEvent(SyncEvent.ForceResolve(syncRuntimeInfo, callback))
+
+            assertEquals(0, pollFailures)
+            assertEquals(1, reconnectFailures)
+        }
+
+    @Test
+    fun forceResolve_reconnects_doesNotInvokeOnReconnectFailure() =
+        runTest {
+            val deps = TestDeps()
+            val resolver = deps.createResolver()
+            val syncRuntimeInfo = createSyncRuntimeInfo()
+            deps.stubDbRead(syncRuntimeInfo)
+            coEvery { deps.telnetHelper.telnet(any(), any(), any()) } returns null
+            coEvery { deps.telnetHelper.switchHost(any(), any(), any(), any()) } returns
+                Pair(HostInfo(24, "192.168.1.100"), TelnetResult(VersionRelation.EQUAL_TO, null))
+            coEvery { deps.secureStore.existCryptPublicKey(any()) } returns true
+            coEvery { deps.syncClientApi.heartbeat(any(), any(), any()) } returns
+                SuccessResult(VersionRelation.EQUAL_TO)
+
+            var reconnectFailures = 0
+            val callback =
+                ResolveCallback(
+                    updateVersionRelation = {},
+                    onReconnectFailure = { reconnectFailures++ },
+                )
+            resolver.emitEvent(SyncEvent.ForceResolve(syncRuntimeInfo, callback))
+
+            assertEquals(0, reconnectFailures)
+        }
+
     // ========== F. resolveExtension ==========
 
     @Test
```

---

### Incident Patch 2: `3dd79bf1` (2026-12-03)
**Commit Message**: fix(macos): preserve full HiDPI screenshot resolution when reading clipboard (#5367)

Fixes #5366

Read raw image bytes directly from macOS NSPasteboard instead of relying on
OpenJDK/JBR AWT's CImage conversion, which decodes 144 DPI HiDPI screenshots
at their logical point size (half width and height).

- Add native getPasteboardData(expectedChangeCount, typeName) bridge in
  MacosApi.swift, MacosApi.kt, and MacAppUtils.kt with before/after changeCount
  verification.
- Wrap macOS image clipboard snapshots in MacosPasteboardService with a native
  InputStream flavor ahead of DataFlavor.imageFlavor under the same
  "image/x-java-image" identity, preserving other flavors and falling back to
  AWT on decode failure.
- Normalize embedded ICC profiles (including PNG iCCP chunks such as Display P3)
  to sRGB and apply EXIF orientation in DesktopImageHandler while leaving
  untagged grayscale PNGs untouched.
- Add unit and macOS integration tests covering HiDPI PNG/TIFF capture,
  Display P3 color conversion, EXIF rotation, and untagged 8/16-bit grayscale.

**File**: `app/src/desktopMain/kotlin/com/crosspaste/image/DesktopImageHandler.kt` (modified, +229/-3)
```diff
@@ -19,8 +19,22 @@ import io.ktor.utils.io.jvm.javaio.toInputStream
 import kotlinx.io.Source
 import kotlinx.io.asInputStream
 import okio.Path
+import org.w3c.dom.Node
+import java.awt.Transparency
+import java.awt.color.ColorSpace
+import java.awt.color.ICC_ColorSpace
+import java.awt.color.ICC_Profile
+import java.awt.geom.AffineTransform
 import java.awt.image.BufferedImage
+import java.awt.image.ColorConvertOp
+import java.awt.image.ComponentColorModel
+import java.awt.image.DataBuffer
+import java.io.ByteArrayInputStream
+import java.io.ByteArrayOutputStream
+import java.util.zip.Inflater
 import javax.imageio.ImageIO
+import javax.imageio.metadata.IIOMetadata
+import javax.imageio.metadata.IIOMetadataNode
 
 private typealias SizeExtractor = (Metadata) -> IntSize?
 
@@ -116,19 +130,231 @@ object DesktopImageHandler : ImageHandler<BufferedImage> {
 
     override suspend fun readImage(imagePath: Path): BufferedImage? =
         runCatching {
-            ImageIO.read(imagePath.toFile())
+            decodeNormalizedImage(imagePath.toFile().readBytes())
         }.getOrNull()
 
     override suspend fun readImage(source: Source): BufferedImage? =
         runCatching {
-            ImageIO.read(source.asInputStream())
+            decodeNormalizedImage(source.asInputStream().readBytes())
         }.getOrNull()
 
     override suspend fun readImage(byteReadChannel: ByteReadChannel): BufferedImage? =
         runCatching {
-            ImageIO.read(byteReadChannel.toInputStream())
+            decodeNormalizedImage(byteReadChannel.toInputStream().readBytes())
         }.getOrNull()
 
+    private const val PNG_METADATA_FORMAT = "javax_imageio_png_1.0"
+    private const val MAX_ICC_PROFILE_BYTES = 8 * 1024 * 1024
+
+    /**
+     * Decodes [bytes] via ImageIO while preserving visual fidelity across formats
+     * whose metadata (embedded ICC profiles such as Display P3, and EXIF orientation)
+     * would otherwise be lost when re-encoding via [writeImage].
+     */
+    internal fun decodeNormalizedImage(bytes: ByteArray): BufferedImage? {
+        if (bytes.isEmpty()) return null
+        val (decoded, embeddedPngIcc) = readWithOptionalPngIcc(bytes) ?: return null
+        val srgb = convertToSrgb(decoded, embeddedPngIcc)
+        val orientation = readExifOrientation(bytes)
+        return applyExifOrientation(srgb, orientation)
+    }
+
+    private fun readWithOptionalPngIcc(bytes: ByteArray): Pair<BufferedImage, ColorSpace?>? {
+        ImageIO.createImageInputStream(ByteArrayInputStream(bytes))?.use { iis ->
+            val readers = ImageIO.getImageReaders(iis)
+            if (!readers.hasNext()) return null
+            val reader = readers.next()
+            return try {
+                reader.setInput(iis, true, false)
+                val image = reader.read(0) ?: return null
+                // JDK's PNGImageReader ignores the PNG iCCP chunk and tags the
+                // resulting BufferedImage with a default color space (CS_sRGB or CS_GRAY),
+                // so recover the embedded ICC profile from PNG metadata when present.
+                val embeddedPngIcc =
+                    if (image.colorModel.colorSpace.isDefaultUntaggedColorSpace()) {
+                        runCatching {
+                            extractPngIccProfile(reader.getImageMetadata(0))?.let { iccBytes ->
+                                ICC_ColorSpace(ICC_Profile.getInstance(iccBytes))
+                            }
+                        }.getOrNull()
+                    } else {
+                        null
+                    }
+                image to embeddedPngIcc
+            } finally {
+                reader.dispose()
+            }
+        }
+        return null
+    }
+
+    private fun extractPngIccProfile(metadata: IIOMetadata?): ByteArray? {
+        if (metadata == null || PNG_METADATA_FORMAT !in metadata.metadataFormatNames) return null
+        val root = metadata.getAsTree(PNG_METADATA_FORMAT)
+        val iccpNode = findMetadataNode(root, "iCCP") ?: return null
+        val compressed = iccpNode.userObject as? ByteArray ?: return null
+        return inflateBounded(compressed, MAX_ICC_PROFILE_BYTES)
+    }
+
+    private fun findMetadataNode(
+        node: Node,
+        targetName: String,
+    ): IIOMetadataNode? {
+        if (node.nodeName == targetName && node is IIOMetadataNode) {
+            return node
+        }
+        val children = node.childNodes
+        for (i in 0 until children.length) {
+            findMetadataNode(children.item(i), targetName)?.let { return it }
+        }
+        return null
+    }
+
+    private fun inflateBounded(
+        compressed: ByteArray,
+        maxBytes: Int,
+    ): ByteArray? {
+        val inflater = Inflater()
+        return try {
+            inflater.setInput(compressed)
+            val out = ByteArrayOutputStream()
+            val buffer = ByteArray(4096)
+            while (!inflater.finished()) {
+              
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/paste/MacosPasteboardService.kt` (modified, +112/-6)
```diff
@@ -5,6 +5,7 @@ import com.crosspaste.app.DesktopAppWindowManager
 import com.crosspaste.config.CommonConfigManager
 import com.crosspaste.notification.NotificationManager
 import com.crosspaste.paste.item.PasteItem
+import com.crosspaste.paste.plugin.type.DesktopImageTypePlugin
 import com.crosspaste.platform.macos.MacAppUtils
 import com.crosspaste.sound.SoundService
 import com.crosspaste.utils.getControlUtils
@@ -20,6 +21,7 @@ import java.awt.Toolkit
 import java.awt.datatransfer.Clipboard
 import java.awt.datatransfer.DataFlavor
 import java.awt.datatransfer.Transferable
+import java.io.ByteArrayInputStream
 import java.io.File
 import java.net.URL
 import kotlin.time.Duration.Companion.milliseconds
@@ -134,12 +136,23 @@ class MacosPasteboardService(
 
         val contents =
             readUnchangedSnapshot(expectedChangeCount, MacAppUtils::getPasteboardChangeCount, logger) {
-                controlUtils.exponentialBackoffUntilValid(
-                    initTime = 20L,
-                    maxTime = 1000L,
-                    isValidResult = ::isValidContents,
-                ) {
-                    getPasteboardContentsBySafe()
+                val awtContents =
+                    controlUtils.exponentialBackoffUntilValid(
+                        initTime = 20L,
+                        maxTime = 1000L,
+                        isValidResult = ::isValidContents,
+                    ) {
+                        getPasteboardContentsBySafe()
+                    } ?: return@readUnchangedSnapshot null
+                if (awtContents == ownerTransferable) {
+                    return@readUnchangedSnapshot awtContents
+                }
+                wrapWithNativeImage(awtContents, types) { typeName ->
+                    runCatching {
+                        MacAppUtils.getPasteboardData(expectedChangeCount, typeName)
+                    }.onFailure { e ->
+                        logger.warn(e) { "Failed to read native macOS pasteboard data for type $typeName" }
+                    }.getOrNull()
                 }
             }
         if (contents == null || contents == ownerTransferable) return
@@ -210,6 +223,56 @@ class MacosPasteboardService(
     }
 
     companion object {
+        private const val MACOS_FILE_URL_TYPE = "public.file-url"
+
+        // Use DesktopImageTypePlugin.X_JAVA_IMAGE ("image/x-java-image") rather than
+        // DataFlavor.imageFlavor.humanPresentableName (which is "Image" with a capital I,
+        // whereas macOS CClipboard reports "image/x-java-image"). Sharing the same
+        // humanPresentableName groups the native InputStream flavor and the AWT Image
+        // fallback under one itemIndex so only a single ImagesPasteItem is created.
+        private fun nativeImageFlavor(mimeType: String): DataFlavor =
+            DataFlavor("$mimeType;class=java.io.InputStream", DesktopImageTypePlugin.X_JAVA_IMAGE)
+
+        // Ordered best-first: prefer lossless compressed PNG, then JPEG, then
+        // uncompressed/multi-format TIFF.
+        internal val NATIVE_IMAGE_TYPES: List<Pair<String, DataFlavor>> =
+            listOf(
+                "public.png" to nativeImageFlavor("image/png"),
+                "Apple PNG pasteboard type" to nativeImageFlavor("image/png"),
+                "public.jpeg" to nativeImageFlavor("image/jpeg"),
+                "public.tiff" to nativeImageFlavor("image/tiff"),
+                "NeXT TIFF v4.0 pasteboard type" to nativeImageFlavor("image/tiff"),
+            )
+
+        /**
+         * Wraps [awtContents] with raw image bytes read directly from `NSPasteboard`
+         * ahead of [DataFlavor.imageFlavor]. On macOS, OpenJDK/JBR's `CImage` decodes
+         * 144 DPI HiDPI screenshots at their logical point size (half width and height),
+         * whereas feeding the raw PNG/JPEG/TIFF bytes through `ImageIO` preserves the
+         * full physical pixel dimensions. If decoding the raw bytes ever fails, the
+         * consumer falls back to the original AWT [DataFlavor.imageFlavor].
+         */
+        internal fun wrapWithNativeImage(
+            awtContents: Transferable,
+            types: Set<String>,
+            readPasteboardData: (String) -> ByteArray?,
+        ): Transferable {
+            if (MACOS_FILE_URL_TYPE in types || awtContents.isDataFlavorSupported(DataFlavor.javaFileListFlavor)) {
+                return awtContents
+            }
+            if (!awtContents.isDataFlavorSupported(DataFlavor.imageFlavor)) {
+                return awtContents
+            }
+            for ((typeName, flavor) in NATIVE_IMAGE_TYPES) {
+                if (typeName !in types) continue
+                val bytes = readPasteboardData(typeName)
+                if (bytes != null && bytes.isNotEmpty()) {
+                    return MacosNativeImageTransferable(awtContents, flavor, bytes)
+                }
+            }
+            return awtContents
+        }
+
         internal data class NativeFi
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/platform/macos/MacAppUtils.kt` (modified, +14/-0)
```diff
@@ -3,6 +3,7 @@ package com.crosspaste.platform.macos
 import com.crosspaste.platform.macos.api.MacosApi
 import com.crosspaste.platform.macos.api.MacosApi.Companion.INSTANCE
 import com.sun.jna.Pointer
+import com.sun.jna.ptr.IntByReference
 import java.awt.Rectangle
 
 object MacAppUtils {
@@ -82,6 +83,19 @@ object MacAppUtils {
         return raw.split('\n').filterTo(LinkedHashSet()) { it.isNotEmpty() }
     }
 
+    /**
+     * Reads raw bytes for [typeName] from the general pasteboard when its change
+     * count still equals [expectedChangeCount], or null when unavailable or moved.
+     */
+    fun getPasteboardData(
+        expectedChangeCount: Int,
+        typeName: String,
+    ): ByteArray? {
+        val length = IntByReference()
+        val ptr = INSTANCE.getPasteboardData(expectedChangeCount, typeName, length)
+        return MacosApi.getByteArray(ptr, length.value)
+    }
+
     fun getPasteboardSourceAppInfo(expectedChangeCount: Int): String? =
         MacosApi.getString(INSTANCE.getPasteboardSourceAppInfo(expectedChangeCount))
 
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/platform/macos/api/MacosApi.kt` (modified, +19/-0)
```diff
@@ -4,13 +4,20 @@ import com.sun.jna.Callback
 import com.sun.jna.Library
 import com.sun.jna.Native
 import com.sun.jna.Pointer
+import com.sun.jna.ptr.IntByReference
 
 interface MacosApi : Library {
 
     fun getPasteboardChangeCount(): Int
 
     fun getPasteboardTypes(expectedChangeCount: Int): Pointer?
 
+    fun getPasteboardData(
+        expectedChangeCount: Int,
+        typeName: String,
+        outLength: IntByReference,
+    ): Pointer?
+
     fun getPasteboardSourceAppInfo(expectedChangeCount: Int): Pointer?
 
     fun writeFilesToPasteboard(
@@ -149,6 +156,18 @@ interface MacosApi : Library {
                 Native.free(Pointer.nativeValue(pointer))
             }
         }
+
+        fun getByteArray(
+            ptr: Pointer?,
+            length: Int,
+        ): ByteArray? {
+            val pointer = ptr ?: return null
+            return try {
+                if (length <= 0) null else pointer.getByteArray(0, length)
+            } finally {
+                Native.free(Pointer.nativeValue(pointer))
+            }
+        }
     }
 }
 
```

**File**: `app/src/desktopMain/swift/MacosApi.swift` (modified, +24/-0)
```diff
@@ -36,6 +36,30 @@ public func getPasteboardTypes(expectedChangeCount: Int) -> UnsafePointer<CChar>
     return UnsafePointer<CChar>(strdup(types.joined(separator: "\n")))
 }
 
+// Reads raw bytes for the requested NSPasteboard type while verifying that
+// the pasteboard changeCount matches expectedChangeCount both before and
+// after reading. Returns a malloc'd buffer (caller frees via free) and writes
+// its byte length to outLength, or returns nil when unavailable.
+@_cdecl("getPasteboardData")
+public func getPasteboardData(
+    expectedChangeCount: Int32,
+    typeName: UnsafePointer<CChar>,
+    outLength: UnsafeMutablePointer<Int32>
+) -> UnsafeMutableRawPointer? {
+    outLength.pointee = 0
+    let pasteboard = NSPasteboard.general
+    let expected = Int(expectedChangeCount)
+    guard pasteboard.changeCount == expected else { return nil }
+    let pbType = NSPasteboard.PasteboardType(String(cString: typeName))
+    guard let data = pasteboard.data(forType: pbType) else { return nil }
+    guard pasteboard.changeCount == expected else { return nil }
+    guard !data.isEmpty, data.count <= Int(Int32.max) else { return nil }
+    guard let buffer = malloc(data.count) else { return nil }
+    data.copyBytes(to: buffer.assumingMemoryBound(to: UInt8.self), count: data.count)
+    outLength.pointee = Int32(data.count)
+    return buffer
+}
+
 // MARK: - Lazy file pasteboard support (NSPasteboardItemDataProvider)
 
 private var provideDataCallCount: Int32 = 0
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/paste/MacosNativePasteboardTest.kt` (modified, +238/-0)
```diff
@@ -1,22 +1,35 @@
 package com.crosspaste.paste
 
+import com.crosspaste.image.DesktopImageHandler
+import com.crosspaste.paste.plugin.type.DesktopImageTypePlugin
 import com.crosspaste.platform.macos.MacAppUtils
 import com.crosspaste.platform.macos.api.FileResolverCallback
 import com.crosspaste.platform.macos.api.MacosApi
 import com.crosspaste.test.IntegrationTest
 import com.sun.jna.Pointer
+import kotlinx.coroutines.runBlocking
+import kotlinx.io.asSource
+import kotlinx.io.buffered
+import okio.Path.Companion.toOkioPath
 import org.junit.jupiter.api.AfterAll
 import org.junit.jupiter.api.BeforeAll
 import org.junit.jupiter.api.condition.EnabledIf
 import org.junit.jupiter.api.condition.EnabledOnOs
 import org.junit.jupiter.api.condition.OS
+import java.awt.Color
 import java.awt.GraphicsEnvironment
+import java.awt.Image
 import java.awt.Toolkit
 import java.awt.datatransfer.DataFlavor
 import java.awt.datatransfer.StringSelection
+import java.awt.image.BufferedImage
 import java.io.File
+import java.io.InputStream
+import javax.imageio.ImageIO
 import javax.swing.SwingUtilities
+import kotlin.math.abs
 import kotlin.test.Test
+import kotlin.test.assertContentEquals
 import kotlin.test.assertEquals
 import kotlin.test.assertFalse
 import kotlin.test.assertNotNull
@@ -585,4 +598,229 @@ class MacosNativePasteboardTest {
             cleanupClipboard()
         }
     }
+
+    @Test
+    fun `getPasteboardData preserves full physical resolution for 144 DPI HiDPI PNG on NSPasteboard`() {
+        val tempPng = File.createTempFile("native-pb-hidpi-", ".png")
+        try {
+            val source = BufferedImage(400, 200, BufferedImage.TYPE_INT_ARGB)
+            assertTrue(ImageIO.write(source, "png", tempPng))
+            assertEquals(
+                0,
+                ProcessBuilder("sips", "-s", "dpiWidth", "144", "-s", "dpiHeight", "144", tempPng.absolutePath)
+                    .start()
+                    .waitFor(),
+                "sips should tag PNG as 144 DPI",
+            )
+            val expectedBytes = tempPng.readBytes()
+
+            val writeProcess =
+                ProcessBuilder(
+                    "osascript",
+                    "-l",
+                    "JavaScript",
+                    "-e",
+                    """
+                    ObjC.import("AppKit");
+                    var data = $.NSData.dataWithContentsOfFile(${jsQuoted(tempPng.absolutePath)});
+                    var pb = $.NSPasteboard.generalPasteboard;
+                    pb.clearContents;
+                    pb.setDataForType(data, $("public.png"));
+                    """.trimIndent(),
+                ).start()
+            assertEquals(0, writeProcess.waitFor(), "osascript should write 144 DPI PNG to NSPasteboard")
+
+            val changeCount = MacAppUtils.getPasteboardChangeCount()
+            val types = assertNotNull(MacAppUtils.getPasteboardTypes(changeCount))
+            assertTrue("public.png" in types)
+
+            // Confirm stale changeCount returns null and matching changeCount returns exact bytes
+            assertNull(MacAppUtils.getPasteboardData(changeCount - 1, "public.png"))
+            val rawBytes = assertNotNull(MacAppUtils.getPasteboardData(changeCount, "public.png"))
+            assertContentEquals(expectedBytes, rawBytes)
+
+            val awtContents = assertNotNull(systemClipboard.getContents(null))
+            val awtImage = awtContents.getTransferData(DataFlavor.imageFlavor) as Image
+            assertEquals(200, awtImage.getWidth(null), "AWT CImage downscales 144 DPI PNG to logical width")
+            assertEquals(100, awtImage.getHeight(null), "AWT CImage downscales 144 DPI PNG to logical height")
+
+            val wrapped =
+                MacosPasteboardService.wrapWithNativeImage(awtContents, types) { typeName ->
+                    MacAppUtils.getPasteboardData(changeCount, typeName)
+                }
+            val nativeFlavor = wrapped.transferDataFlavors.first { it.isRepresentationClassInputStream }
+            val awtFlavor = wrapped.transferDataFlavors.first { it == DataFlavor.imageFlavor }
+            assertEquals(DesktopImageTypePlugin.X_JAVA_IMAGE, nativeFlavor.humanPresentableName)
+            assertEquals(awtFlavor.humanPresentableName, nativeFlavor.humanPresentableName)
+            val decoded = ImageIO.read(wrapped.getTransferData(nativeFlavor) as InputStream)
+            assertEquals(400, decoded.width)
+            assertEquals(200, decoded.height)
+        } finally {
+            tempPng.delete()
+            cleanupClipboard()
+        }
+    }
+
+    @Test
+    fun `getPasteboardData preserves full physical resolution for 144 DPI HiDPI TIFF on NSPasteboard`() {
+        val tempPng = File.createTempFile("native-pb-hidpi-tiff-", ".png")
+        try {
+            val source = BufferedImage(400, 200, BufferedImage.TYPE_INT_ARGB)
+            assertTrue(ImageIO.write(source, "png", tempPng))
+            assertEqual
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/paste/MacosPasteboardNativeImageTest.kt` (added, +611/-0)
```diff
@@ -0,0 +1,611 @@
+package com.crosspaste.paste
+
+import com.crosspaste.app.AppFileType
+import com.crosspaste.app.AppInfo
+import com.crosspaste.db.paste.PasteDao
+import com.crosspaste.image.DesktopImageHandler
+import com.crosspaste.paste.item.ImagesPasteItem
+import com.crosspaste.paste.item.PasteItem
+import com.crosspaste.paste.item.getFilePaths
+import com.crosspaste.paste.plugin.type.DesktopImageTypePlugin
+import com.crosspaste.path.UserDataPathProvider
+import com.crosspaste.platform.Platform
+import com.crosspaste.utils.getJsonUtils
+import io.mockk.coEvery
+import io.mockk.every
+import io.mockk.mockk
+import kotlinx.coroutines.test.runTest
+import okio.Path.Companion.toOkioPath
+import java.awt.Color
+import java.awt.color.ColorSpace
+import java.awt.color.ICC_Profile
+import java.awt.datatransfer.DataFlavor
+import java.awt.datatransfer.Transferable
+import java.awt.datatransfer.UnsupportedFlavorException
+import java.awt.image.BufferedImage
+import java.io.ByteArrayOutputStream
+import java.io.File
+import java.io.InputStream
+import java.util.zip.Deflater
+import javax.imageio.IIOImage
+import javax.imageio.ImageIO
+import javax.imageio.ImageTypeSpecifier
+import javax.imageio.metadata.IIOMetadataNode
+import kotlin.io.path.createTempDirectory
+import kotlin.math.abs
+import kotlin.test.Test
+import kotlin.test.assertContentEquals
+import kotlin.test.assertEquals
+import kotlin.test.assertNotNull
+import kotlin.test.assertSame
+import kotlin.test.assertTrue
+
+class MacosPasteboardNativeImageTest {
+
+    // Guard against PasteItem/JsonUtils circular class initialization
+    private val jsonUtils = getJsonUtils()
+
+    // Matches the DataFlavor macOS CClipboard exposes: equals DataFlavor.imageFlavor
+    // (same MIME + representationClass) while reporting humanPresentableName = "image/x-java-image".
+    private val macosAwtImageFlavor =
+        DataFlavor("image/x-java-image;class=java.awt.Image", DesktopImageTypePlugin.X_JAVA_IMAGE)
+
+    private fun simpleTransferable(vararg entries: Pair<DataFlavor, Any>): Transferable {
+        val map = linkedMapOf(*entries)
+        val flavors = map.keys.toTypedArray()
+        return object : Transferable {
+            override fun getTransferDataFlavors(): Array<DataFlavor> = flavors.clone()
+
+            override fun isDataFlavorSupported(flavor: DataFlavor): Boolean = map.containsKey(flavor)
+
+            override fun getTransferData(flavor: DataFlavor): Any =
+                map[flavor] ?: throw UnsupportedFlavorException(flavor)
+        }
+    }
+
+    private fun encodePng(
+        width: Int,
+        height: Int,
+    ): ByteArray {
+        val image = BufferedImage(width, height, BufferedImage.TYPE_INT_ARGB)
+        val out = ByteArrayOutputStream()
+        assertTrue(ImageIO.write(image, "png", out))
+        return out.toByteArray()
+    }
+
+    @Test
+    fun `prefers public png ahead of awt image flavor while keeping single image identity and other flavors`() {
+        val htmlFlavor = DataFlavor("text/html;class=java.lang.String", "text/html")
+        val pngBytes = encodePng(400, 200)
+        val awtImage = BufferedImage(200, 100, BufferedImage.TYPE_INT_ARGB)
+        val delegate =
+            simpleTransferable(
+                htmlFlavor to "<img src=\"https://example.com/shot.png\">",
+                macosAwtImageFlavor to awtImage,
+            )
+        val queried = mutableListOf<String>()
+
+        val wrapped =
+            MacosPasteboardService.wrapWithNativeImage(
+                awtContents = delegate,
+                types = setOf("public.html", "public.tiff", "public.png"),
+            ) { typeName ->
+                queried.add(typeName)
+                if (typeName == "public.png") pngBytes else byteArrayOf(1, 2, 3)
+            }
+
+        assertEquals(listOf("public.png"), queried)
+
+        val flavors = wrapped.transferDataFlavors
+        assertEquals(3, flavors.size)
+        assertEquals(htmlFlavor, flavors[0])
+        assertEquals(DesktopImageTypePlugin.X_JAVA_IMAGE, flavors[1].humanPresentableName)
+        assertTrue(flavors[1].isRepresentationClassInputStream)
+        assertEquals(DataFlavor.imageFlavor, flavors[2])
+        assertEquals(DesktopImageTypePlugin.X_JAVA_IMAGE, flavors[2].humanPresentableName)
+
+        // Native stream flavor can be read repeatedly
+        val read1 = (wrapped.getTransferData(flavors[1]) as InputStream).readBytes()
+        val read2 = (wrapped.getTransferData(flavors[1]) as InputStream).readBytes()
+        assertContentEquals(pngBytes, read1)
+        assertContentEquals(pngBytes, read2)
+        assertSame(awtImage, wrapped.getTransferData(DataFlavor.imageFlavor))
+    }
+
+    @Test
+    fun `falls back to public tiff when public png is absent or unreadable`() {
+        val tiffBytes = byteArrayOf(0x4D, 0x4D, 0x00, 0x2A)
+        val delegate = simpleTransferable(DataFlavor.imageFlavor to BufferedImage(10, 10, BufferedImage.TYPE_INT_ARG
```

---

### Incident Patch 3: `24fcd680` (2026-12-02)
**Commit Message**: :bug: write macOS file pastes directly via native NSPasteboard (#5361)

Write pure file-list pastes on macOS directly via NSPasteboard.clearContents() + writeObjects(_:) instead of AWT's CClipboard.setContentsNative, avoiding the legacy declareTypes + writeObjects mismatch that left an empty pasteboardItems[0] without public.file-url and a declared-but-empty text/uri-list type.

Serialize native file writes and AWT writes/fallbacks with a shared lock in MacosPasteboardService and NSLock in MacosApi.swift so concurrent writes cannot interleave and merge separate file payloads.

Fixes #5360

**File**: `app/src/desktopMain/kotlin/com/crosspaste/paste/MacosPasteboardService.kt` (modified, +110/-0)
```diff
@@ -4,6 +4,7 @@ import com.crosspaste.app.AppName
 import com.crosspaste.app.DesktopAppWindowManager
 import com.crosspaste.config.CommonConfigManager
 import com.crosspaste.notification.NotificationManager
+import com.crosspaste.paste.item.PasteItem
 import com.crosspaste.platform.macos.MacAppUtils
 import com.crosspaste.sound.SoundService
 import com.crosspaste.utils.getControlUtils
@@ -17,7 +18,10 @@ import kotlinx.coroutines.isActive
 import kotlinx.coroutines.launch
 import java.awt.Toolkit
 import java.awt.datatransfer.Clipboard
+import java.awt.datatransfer.DataFlavor
 import java.awt.datatransfer.Transferable
+import java.io.File
+import java.net.URL
 import kotlin.time.Duration.Companion.milliseconds
 
 class MacosPasteboardService(
@@ -47,6 +51,11 @@ class MacosPasteboardService(
 
     private var job: Job? = null
 
+    // Serializes in-process writes across both the native NSPasteboard path and
+    // AWT's Clipboard.setContents so clearContents() + writeObjects() cannot
+    // interleave and merge two separate pastes onto the clipboard.
+    private val writeLock = Any()
+
     init {
         startRemotePasteboardListener()
     }
@@ -156,6 +165,30 @@ class MacosPasteboardService(
         return if (firstChange && source == AppName) null else source
     }
 
+    override fun writePasteboard(
+        pasteItem: PasteItem,
+        transferable: DesktopWriteTransferable,
+    ) {
+        write(transferable)
+    }
+
+    override fun writePasteboard(
+        pasteData: PasteData,
+        transferable: DesktopWriteTransferable,
+    ) {
+        write(transferable)
+    }
+
+    private fun write(transferable: DesktopWriteTransferable) {
+        writeSerialized(
+            lock = writeLock,
+            transferable = transferable,
+            logger = logger,
+            writeNativeFiles = MacAppUtils::writeFilePathsToPasteboard,
+            writeAwt = { systemClipboard.setContents(it, this) },
+        )
+    }
+
     override fun lostOwnership(
         clipboard: Clipboard?,
         contents: Transferable?,
@@ -177,6 +210,83 @@ class MacosPasteboardService(
     }
 
     companion object {
+        internal data class NativeFileWriteRequest(
+            val paths: List<String>,
+            val plainText: String?,
+        )
+
+        private val NATIVE_FILE_WRITE_ALLOWED_FLAVORS: Set<DataFlavor> =
+            setOf(
+                DataFlavor.javaFileListFlavor,
+                DataFlavor.stringFlavor,
+                PasteDataFlavors.URI_LIST_FLAVOR,
+                PasteDataFlavors.URL_FLAVOR,
+                LocalOnlyFlavor,
+            )
+
+        /**
+         * Returns a native macOS `NSPasteboard` file-write request when [transferable]
+         * carries a non-empty file list and no rich non-file flavors (such as images,
+         * HTML, or RTF). Writing pure file pastes natively avoids OpenJDK/JBR
+         * `CClipboard`'s `declareTypes` + `writeObjects` mismatch, which leaves a
+         * ghost `pasteboardItems[0]` without `public.file-url` and an empty
+         * `text/uri-list` declaration that apps like Codex reject on `Cmd+V`.
+         */
+        internal fun extractNativeFileWriteRequest(transferable: DesktopWriteTransferable): NativeFileWriteRequest? {
+            val flavors = transferable.transferDataFlavors
+            if (DataFlavor.javaFileListFlavor !in flavors) return null
+            if (flavors.any { it !in NATIVE_FILE_WRITE_ALLOWED_FLAVORS }) return null
+            if (PasteDataFlavors.URL_FLAVOR in flavors) {
+                val url = transferable.getTransferData(PasteDataFlavors.URL_FLAVOR) as? URL
+                if (url != null && !url.protocol.equals("file", ignoreCase = true)) return null
+            }
+
+            val files =
+                (transferable.getTransferData(DataFlavor.javaFileListFlavor) as? List<*>)
+                    ?.filterIsInstance<File>()
+                    ?: return null
+            if (files.isEmpty()) return null
+
+            val plainText =
+                if (DataFlavor.stringFlavor in flavors) {
+                    transferable.getTransferData(DataFlavor.stringFlavor) as? String
+                } else {
+                    null
+                }
+
+            return NativeFileWriteRequest(
+                paths = files.map { it.absolutePath },
+                plainText = plainText,
+            )
+        }
+
+        internal fun writeSerialized(
+            lock: Any,
+            transferable: DesktopWriteTransferable,
+            logger: KLogger,
+            writeNativeFiles: (paths: List<String>, plainText: String?) -> Int,
+            writeAwt: (Transferable) -> Unit,
+        ) {
+            synchronized(lock) {
+                val fileRequest = extractNativeFileWriteRequest(transferable)
+                if (fileRequest != null) {
+                    val writeChangeCount =
+                        runCatching {
+                            writeNativeFiles(file
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/platform/macos/MacAppUtils.kt` (modified, +14/-0)
```diff
@@ -85,6 +85,20 @@ object MacAppUtils {
     fun getPasteboardSourceAppInfo(expectedChangeCount: Int): String? =
         MacosApi.getString(INSTANCE.getPasteboardSourceAppInfo(expectedChangeCount))
 
+    /**
+     * Writes [paths] directly to `NSPasteboard.general` as clean `NSPasteboardItem`
+     * entries carrying `public.file-url` (and optional `public.utf8-plain-text` on
+     * the first item) plus the `com.crosspaste` self-origin marker. Returns the new
+     * pasteboard change count on success, or -1 on failure.
+     */
+    fun writeFilePathsToPasteboard(
+        paths: List<String>,
+        plainText: String? = null,
+    ): Int {
+        if (paths.isEmpty()) return -1
+        return INSTANCE.writeFilePathsToPasteboard(paths.toTypedArray(), paths.size, plainText)
+    }
+
     fun isApplicationActive(): Boolean = INSTANCE.isApplicationActive() != 0
 
     fun isPointerOnStatusItem(): Boolean = INSTANCE.isPointerOnStatusItem() != 0
```

**File**: `app/src/desktopMain/kotlin/com/crosspaste/platform/macos/api/MacosApi.kt` (modified, +6/-0)
```diff
@@ -18,6 +18,12 @@ interface MacosApi : Library {
         resolver: FileResolverCallback,
     ): Int
 
+    fun writeFilePathsToPasteboard(
+        paths: Array<String>,
+        count: Int,
+        plainText: String?,
+    ): Int
+
     fun getProvideDataCallCount(): Int
 
     fun resetProvideDataCallCount()
```

**File**: `app/src/desktopMain/swift/MacosApi.swift` (modified, +51/-0)
```diff
@@ -40,6 +40,7 @@ public func getPasteboardTypes(expectedChangeCount: Int) -> UnsafePointer<CChar>
 
 private var provideDataCallCount: Int32 = 0
 private var activeProviders: [LazyFilePasteboardProvider] = []
+private let pasteboardWriteLock = NSLock()
 
 class LazyFilePasteboardProvider: NSObject, NSPasteboardItemDataProvider {
     private let pathProvider: () -> String?
@@ -69,6 +70,9 @@ public func writeFilesToPasteboard(
     guard count > 0 else { return -1 }
 
     let pasteboard = NSPasteboard.general
+    pasteboardWriteLock.lock()
+    defer { pasteboardWriteLock.unlock() }
+
     pasteboard.clearContents()
 
     activeProviders.removeAll()
@@ -99,6 +103,53 @@ public func writeFilesToPasteboard(
     return success ? pasteboard.changeCount : -1
 }
 
+// Writes file paths directly via NSPasteboard.clearContents() + writeObjects(_:)
+// so each file is a clean NSPasteboardItem with public.file-url on item[0..n-1].
+// Avoids OpenJDK/JBR CClipboard's declareTypes + writeObjects mix, which leaves
+// an empty legacy item[0] (without public.file-url) and a declared-but-empty
+// text/uri-list type ahead of the actual file URL item.
+@_cdecl("writeFilePathsToPasteboard")
+public func writeFilePathsToPasteboard(
+    paths: UnsafePointer<UnsafePointer<CChar>?>?,
+    count: Int32,
+    plainText: UnsafePointer<CChar>?
+) -> Int {
+    guard let paths = paths, count > 0 else { return -1 }
+
+    let crosspasteType = NSPasteboard.PasteboardType("com.crosspaste")
+    let text = plainText.map { String(cString: $0) }
+
+    var items: [NSPasteboardItem] = []
+    items.reserveCapacity(Int(count))
+
+    for i in 0..<Int(count) {
+        guard let cPath = paths[i] else { continue }
+        let path = String(cString: cPath)
+        guard !path.isEmpty else { continue }
+
+        let url = URL(fileURLWithPath: path)
+        let item = NSPasteboardItem()
+        item.setString(url.absoluteString, forType: .fileURL)
+        if items.isEmpty, let text = text {
+            item.setString(text, forType: .string)
+        }
+        item.setData(Data(), forType: crosspasteType)
+        items.append(item)
+    }
+
+    guard !items.isEmpty else { return -1 }
+
+    let pasteboard = NSPasteboard.general
+    pasteboardWriteLock.lock()
+    defer { pasteboardWriteLock.unlock() }
+
+    pasteboard.clearContents()
+    activeProviders.removeAll()
+
+    let success = pasteboard.writeObjects(items)
+    return success ? pasteboard.changeCount : -1
+}
+
 @_cdecl("getProvideDataCallCount")
 public func getProvideDataCallCount() -> Int32 {
     return provideDataCallCount
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/paste/MacosNativePasteboardTest.kt` (modified, +157/-0)
```diff
@@ -229,6 +229,163 @@ class MacosNativePasteboardTest {
         }
     }
 
+    @Test
+    fun `writeFilePathsToPasteboard writes single clean NSPasteboardItem with fileURL on item 0`() {
+        val tempDir =
+            kotlin.io.path
+                .createTempDirectory("native-pb file 测试")
+                .toFile()
+        val tempFile = File(tempDir, "sample archive (1).zip")
+        try {
+            tempFile.writeText("zip-bytes")
+            val changeCount = MacAppUtils.writeFilePathsToPasteboard(listOf(tempFile.absolutePath))
+            assertTrue(changeCount >= 0, "Expected valid changeCount, got $changeCount")
+
+            val types = assertNotNull(MacAppUtils.getPasteboardTypes(changeCount))
+            assertTrue(ClipboardConflictRules.MACOS_CROSSPASTE_TYPE in types)
+            assertTrue("public.file-url" in types)
+            assertFalse("text/uri-list" in types, "Must not declare an empty text/uri-list type")
+            assertFalse("public.utf8-plain-text" in types, "Must not invent plain text when omitted")
+
+            val inspectProcess =
+                ProcessBuilder(
+                    "osascript",
+                    "-l",
+                    "JavaScript",
+                    "-e",
+                    """
+                    ObjC.import("AppKit");
+                    var pb = $.NSPasteboard.generalPasteboard;
+                    var items = pb.pasteboardItems;
+                    var count = items.count;
+                    var firstUrl = count > 0 ? ObjC.unwrap(items.objectAtIndex(0).stringForType($("public.file-url"))) : "";
+                    count + "\n" + (firstUrl || "");
+                    """.trimIndent(),
+                ).start()
+            val inspectOutput =
+                inspectProcess.inputStream
+                    .bufferedReader()
+                    .readText()
+                    .trim()
+            assertEquals(0, inspectProcess.waitFor())
+            val lines = inspectOutput.lines()
+            assertEquals("1", lines[0], "Expected exactly 1 NSPasteboardItem, got: $inspectOutput")
+            assertTrue(
+                lines[1].startsWith("file:///") && lines[1].endsWith(".zip"),
+                "Expected item[0] to carry public.file-url directly, got: ${lines[1]}",
+            )
+
+            val contents = systemClipboard.getContents(null)
+            assertNotNull(contents)
+            assertTrue(contents.isDataFlavorSupported(DataFlavor.javaFileListFlavor))
+            @Suppress("UNCHECKED_CAST")
+            val files = contents.getTransferData(DataFlavor.javaFileListFlavor) as List<File>
+            assertEquals(1, files.size)
+            assertEquals(tempFile.canonicalPath, files[0].canonicalPath)
+        } finally {
+            tempFile.delete()
+            tempDir.delete()
+            cleanupClipboard()
+        }
+    }
+
+    @Test
+    fun `writeFilePathsToPasteboard writes multiple files and optional plain text`() {
+        val tempFiles =
+            listOf(
+                File.createTempFile("native-pb-multi-1", ".txt"),
+                File.createTempFile("native-pb-multi-2", ".pdf"),
+                File.createTempFile("native-pb-multi-3", ".zip"),
+            )
+        try {
+            tempFiles.forEach { it.writeText("content") }
+            val expectedText = tempFiles.joinToString("\n") { it.name }
+            val changeCount =
+                MacAppUtils.writeFilePathsToPasteboard(
+                    paths = tempFiles.map { it.absolutePath },
+                    plainText = expectedText,
+                )
+            assertTrue(changeCount >= 0)
+
+            val types = assertNotNull(MacAppUtils.getPasteboardTypes(changeCount))
+            assertTrue(ClipboardConflictRules.MACOS_CROSSPASTE_TYPE in types)
+            assertTrue("public.file-url" in types)
+            assertTrue("public.utf8-plain-text" in types)
+
+            val contents = systemClipboard.getContents(null)
+            assertNotNull(contents)
+            @Suppress("UNCHECKED_CAST")
+            val files = contents.getTransferData(DataFlavor.javaFileListFlavor) as List<File>
+            assertEquals(tempFiles.size, files.size)
+            tempFiles.forEachIndexed { i, expected ->
+                assertEquals(expected.canonicalPath, files[i].canonicalPath)
+            }
+            assertEquals(expectedText, contents.getTransferData(DataFlavor.stringFlavor))
+        } finally {
+            tempFiles.forEach { it.delete() }
+            cleanupClipboard()
+        }
+    }
+
+    @Test
+    fun `writeFilePathsToPasteboard returns -1 for empty list`() {
+        assertEquals(-1, MacAppUtils.writeFilePathsToPasteboard(emptyList()))
+    }
+
+    @Test
+    fun `concurrent writeFilePathsToPasteboard calls leave a single complete payload on NSPasteboard`() {
+        val fileA = File.createTempFile("native-pb-concurrent-a", ".zip")
+        val fileB = File.createTempFile("native-pb-co
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/paste/MacosPasteboardFileWriteTest.kt` (added, +310/-0)
```diff
@@ -0,0 +1,310 @@
+package com.crosspaste.paste
+
+import com.crosspaste.paste.MacosPasteboardService.Companion.extractNativeFileWriteRequest
+import com.crosspaste.paste.MacosPasteboardService.Companion.writeSerialized
+import io.github.oshai.kotlinlogging.KotlinLogging
+import java.awt.datatransfer.DataFlavor
+import java.awt.image.BufferedImage
+import java.io.ByteArrayInputStream
+import java.io.File
+import java.util.concurrent.CopyOnWriteArrayList
+import java.util.concurrent.CountDownLatch
+import java.util.concurrent.TimeUnit
+import java.util.concurrent.atomic.AtomicInteger
+import java.util.concurrent.atomic.AtomicReference
+import kotlin.concurrent.thread
+import kotlin.test.Test
+import kotlin.test.assertEquals
+import kotlin.test.assertNotNull
+import kotlin.test.assertNull
+import kotlin.test.assertTrue
+
+class MacosPasteboardFileWriteTest {
+
+    @Test
+    fun `extracts native file write request for primary-category file transferable`() {
+        val file = File("/tmp/archive.zip")
+        val transferable =
+            DesktopWriteTransferable(
+                linkedMapOf(
+                    DataFlavor.javaFileListFlavor to listOf(file),
+                    LocalOnlyFlavor to true,
+                ),
+            )
+
+        val request = assertNotNull(extractNativeFileWriteRequest(transferable))
+        assertEquals(listOf(file.absolutePath), request.paths)
+        assertNull(request.plainText)
+    }
+
+    @Test
+    fun `extracts native file write request with plain text for ALL-scope file transferable`() {
+        val file = File("/tmp/report.pdf")
+        val transferable =
+            DesktopWriteTransferable(
+                linkedMapOf(
+                    DataFlavor.javaFileListFlavor to listOf(file),
+                    PasteDataFlavors.URI_LIST_FLAVOR to ByteArrayInputStream(file.absolutePath.encodeToByteArray()),
+                    DataFlavor.stringFlavor to file.name,
+                    PasteDataFlavors.URL_FLAVOR to file.toURI().toURL(),
+                    LocalOnlyFlavor to true,
+                ),
+            )
+
+        val request = assertNotNull(extractNativeFileWriteRequest(transferable))
+        assertEquals(listOf(file.absolutePath), request.paths)
+        assertEquals("report.pdf", request.plainText)
+    }
+
+    @Test
+    fun `extracts multiple file paths in order`() {
+        val files = listOf(File("/tmp/a.txt"), File("/tmp/b.pdf"), File("/tmp/c.zip"))
+        val transferable =
+            DesktopWriteTransferable(
+                linkedMapOf(
+                    DataFlavor.javaFileListFlavor to files,
+                ),
+            )
+
+        val request = assertNotNull(extractNativeFileWriteRequest(transferable))
+        assertEquals(files.map { it.absolutePath }, request.paths)
+        assertNull(request.plainText)
+    }
+
+    @Test
+    fun `returns null when image flavor is also present`() {
+        val file = File("/tmp/photo.png")
+        val transferable =
+            DesktopWriteTransferable(
+                linkedMapOf(
+                    DataFlavor.imageFlavor to BufferedImage(1, 1, BufferedImage.TYPE_INT_ARGB),
+                    DataFlavor.javaFileListFlavor to listOf(file),
+                    LocalOnlyFlavor to true,
+                ),
+            )
+
+        assertNull(extractNativeFileWriteRequest(transferable))
+    }
+
+    @Test
+    fun `returns null when html flavor is also present`() {
+        val file = File("/tmp/doc.txt")
+        val transferable =
+            DesktopWriteTransferable(
+                linkedMapOf(
+                    DataFlavor.allHtmlFlavor to "<p>doc</p>",
+                    DataFlavor.javaFileListFlavor to listOf(file),
+                ),
+            )
+
+        assertNull(extractNativeFileWriteRequest(transferable))
+    }
+
+    @Test
+    fun `returns null when non-file URL flavor is present`() {
+        val file = File("/tmp/doc.txt")
+        val transferable =
+            DesktopWriteTransferable(
+                linkedMapOf(
+                    DataFlavor.javaFileListFlavor to listOf(file),
+                    PasteDataFlavors.URL_FLAVOR to java.net.URI("https://example.com").toURL(),
+                    DataFlavor.stringFlavor to "https://example.com",
+                ),
+            )
+
+        assertNull(extractNativeFileWriteRequest(transferable))
+    }
+
+    @Test
+    fun `returns null for empty file list or non-file transferable`() {
+        val emptyFiles =
+            DesktopWriteTransferable(
+                linkedMapOf(
+                    DataFlavor.javaFileListFlavor to emptyList<File>(),
+                ),
+            )
+        val textOnly =
+            DesktopWriteTransferable(
+                linkedMapOf(
+                    DataFlavor.stringFlavor to "hello",
+                ),
+            )
+
+        assertNull(extractNativeFileWriteRequest(emptyFiles))
+        assertNull(extractNativeFileWriteRequest(t
```

#### Recent Merged Pull Requests:
- **PR #5377** (2026-12-04): :arrow_up: bump nucleus.tray to 3.0.2 and filekit to 0.17.1 (@guiyanakuang)
- **PR #5376** (2026-12-04): :zap: avoid duplicate cross-border OSS upload and tune ossutil concurrency (@guiyanakuang)
- **PR #5373** (2026-12-04): ⬆️ Bump ktor from 3.6.1 to 3.6.2 (@dependabot[bot])
- **PR #5372** (2026-12-04): :memo: update 2.3.2 changelog and whats-new with latest fixes (@guiyanakuang)
- **PR #5371** (2026-12-04): :bug: avoid removed v2 SAS negotiation and keep peer unverified on showToken 404 (@guiyanakuang)
- **PR #5369** (2026-12-04): :bug: preserve earlier poll deadline and retry promptly on fastReconnect failure (@guiyanakuang)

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

## X. :bug: preserve earlier poll deadline and retry promptly on fastReconnect failure

**RULE**:
When implementing operations in `app/src/commonMain/kotlin/com/crosspaste/sync/GeneralSyncHandler.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CrossPaste/crosspaste-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fe20bcad`: :bug: preserve earlier poll deadline and retry promptly on fastReconnect failure. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `app/src/commonMain/kotlin/com/crosspaste/sync/GeneralSyncHandler.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
    private fun createCallback(
        onComplete: () -> Unit = {},
        onReconnectFailure: suspend () -> Unit = {},
    ): ResolveCallback =
            onReconnectFailure = onReconnectFailure,
        // A paired-but-DISCONNECTED peer just proved reachable via mDNS serviceResolved
        // or a user-initiated reconnect (QR scan / manual IP entry). Clear the failure
        // backoff without pushing any already-scheduled earlier poll further out, and
        // if this immediate attempt still lands in DISCONNECTED (e.g. racing the peer's
        // server coming up), fall back to the first short retry step while preserving
        // any earlier scheduled deadline.
        syncPollingManager.resetBackoffPreservingEarlierDeadline()
        emitEvent(
            SyncEvent.ForceResolve(
                currentSyncRuntimeInfo,
                createCallback(
                    onReconnectFailure = { syncPollingManager.failPreservingEarlierDeadline() },
                ),
            ),
        )
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    private fun createCallback(onComplete: () -> Unit = {}): ResolveCallback =
        // A paired-but-DISCONNECTED peer just proved reachable via mDNS serviceResolved.
        // Treat that reachability edge as a fresh start: clear the connection-failure
        // backoff so the polling fallback retries promptly if this immediate attempt
        // races the peer's server coming up, then drive an immediate reconnect.
        syncPollingManager.reset()
        forceResolve()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fe20bcad` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
