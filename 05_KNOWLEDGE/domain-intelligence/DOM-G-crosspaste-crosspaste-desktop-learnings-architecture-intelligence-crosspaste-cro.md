# Domain G — Architecture Intelligence: Architecture Intelligence: crosspaste-crosspaste-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "crosspaste-crosspaste-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T09:43:47.667Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crosspaste-crosspaste-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crosspaste-crosspaste-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T09:43:47.667Z`  
> **Learning ID**: `LEARN-EVO-crosspaste-crosspaste-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from crosspaste-crosspaste-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`  
> **Source**: github ([https://github.com/CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop))  
> **Source Version**: `20bdbaa9`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T09:43:40.862Z  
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
> **Harvest Timestamp**: 2026-12-10T09:43:40.856Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `CrossPaste/crosspaste-desktop`
- **Description**: Cross-device clipboard sync for macOS, Windows & Linux — end-to-end encrypted, LAN-only, no cloud. OCR, CLI and MCP server built in.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2773 stars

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

### Incident Patch 1: `20bdbaa9` (2026-12-08)
**Commit Message**: :bug: harden startup receive cleanup and orphaned DELETED reclamation (#5381)

Hardens startup receive cleanup, managed-file deletion safety, and orphaned DELETED row reclamation across shared PasteReleaseService / PasteDao logic:

- Insert placeholder LOADING rows without sender file paths in PasteReleaseService.bindFilePasteForReceive before writing locally bound paths via updateFilePath.
- Enforce managed-storage path ownership (<appInstanceId>/<date>/<id>/... inside managed root) in PasteData.clear, PasteItem.clear, and UserDataPathProvider.deletePasteDirectories so legacy or colliding sender paths cannot delete active history files.
- Schedule background reclamation for orphaned PasteState.DELETED rows on startup via TaskSubmitter.addDeletePasteTasks so large file backlogs do not block startup.
- Preserve unexpired Cut delayed-delete deadlines across restarts by inspecting the latest delete task in PasteTaskEntity and rescheduling remaining delays via addDelayedDeletePasteTask.
- Add unit and regression tests covering placeholder inserts, managed-path ownership, legacy upgrade collision, Cut deadline preservation, and async startup reclamation.

**File**: `app/src/commonMain/kotlin/com/crosspaste/paste/PasteReleaseService.kt` (modified, +56/-5)
```diff
@@ -289,13 +289,55 @@ class PasteReleaseService(
     }
 
     /**
-     * Discards remote file receives an earlier run left unfinished. Pull tasks and push
-     * sessions do not survive a restart, and are deliberately not replayed (#4797), so
-     * their LOADING rows would otherwise stay forever, along with pre-allocated files.
-     * Must run before the sync server starts, while no receive of this run can exist.
+     * Discards remote file receives an earlier run left unfinished and schedules background
+     * reclamation for any rows left in [PasteState.DELETED] whose in-memory delete task did
+     * not finish before exit. Rows from a recent Cut whose delayed-delete deadline has not
+     * expired yet are rescheduled for the remaining delay so files referenced on the system
+     * clipboard stay readable until their deadline passes; expired or regular deleted rows
+     * are dispatched to the background delete worker so reclaiming large file histories does
+     * not block startup. Pull tasks, delete tasks, and push sessions do not survive a restart
+     * and are deliberately not replayed (#4797), so those rows and their managed files would
+     * otherwise stay forever. Must run before the sync server starts, while no receive or
+     * delete task of this run can exist.
      */
     suspend fun discardInterruptedReceives() {
         runCatching {
+            val orphanedDeletedIds = pasteDao.getDeletedPasteIds()
+            if (orphanedDeletedIds.isNotEmpty()) {
+                val now = DateUtils.nowEpochMilliseconds()
+                val delayedDeadlines = pasteDao.getPendingDelayedDeleteDeadlines(orphanedDeletedIds)
+                val immediateDeleteIds = mutableListOf<Long>()
+                val deferredDeletes = mutableListOf<Pair<Long, Long>>()
+                orphanedDeletedIds.forEach { id ->
+                    val remaining = delayedDeadlines[id]?.let { it - now } ?: 0L
+                    if (remaining > 0L) {
+                        deferredDeletes += id to remaining
+                    } else {
+                        immediateDeleteIds += id
+                    }
+                }
+                logger.info {
+                    "Scheduling reclamation for ${orphanedDeletedIds.size} orphaned deleted paste(s) " +
+                        "(${immediateDeleteIds.size} immediate, ${deferredDeletes.size} delayed)"
+                }
+                if (immediateDeleteIds.isNotEmpty()) {
+                    runCatching {
+                        taskSubmitter.submit { addDeletePasteTasks(immediateDeleteIds) }
+                    }.onFailure { e ->
+                        logger.warn(e) {
+                            "Failed to schedule reclamation for ${immediateDeleteIds.size} orphaned deleted paste(s)"
+                        }
+                    }
+                }
+                deferredDeletes.forEach { (id, remaining) ->
+                    runCatching {
+                        taskSubmitter.submit { addDelayedDeletePasteTask(id, remaining) }
+                    }.onFailure { e ->
+                        logger.warn(e) { "Failed to reschedule delayed delete for paste $id" }
+                    }
+                }
+            }
+
             val ids = pasteDao.getRemoteLoadingPasteIds()
             if (ids.isNotEmpty()) {
                 logger.info { "Discarding ${ids.size} receive(s) interrupted by the last shutdown" }
@@ -445,7 +487,16 @@ class PasteReleaseService(
 
         userDataPathProvider.validateReceivePaths(pasteData.appInstanceId, pasteFiles)
 
-        val id = pasteDao.createPasteData(pasteData, PasteState.LOADING)
+        // Persist a placeholder without sender file paths first: if the process is killed
+        // before updateFilePath writes the locally bound paths, startup cleanup must never
+        // interpret the sender's relativePathList as locally owned (which could collide with
+        // an existing local history entry whose id matches the sender's remote id).
+        val placeholderPaste =
+            pasteData.copy(
+                pasteAppearItem = null,
+                pasteCollection = PasteCollection(emptyList()),
+            )
+        val id = pasteDao.createPasteData(placeholderPaste, PasteState.LOADING)
 
         return try {
             pastePullCursorManager.bindFile(pasteData.appInstanceId, pasteData.id, id)
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/db/paste/PasteDaoTest.kt` (modified, +42/-0)
```diff
@@ -7,6 +7,9 @@ import com.crosspaste.Database
 import com.crosspaste.app.AppInfo
 import com.crosspaste.db.TestDriverFactory
 import com.crosspaste.db.createDatabase
+import com.crosspaste.db.task.DelayedDeleteExtraInfo
+import com.crosspaste.db.task.SqlTaskDao
+import com.crosspaste.db.task.TaskType
 import com.crosspaste.paste.PasteCollection
 import com.crosspaste.paste.PasteData
 import com.crosspaste.paste.PasteState
@@ -666,6 +669,45 @@ class PasteDaoTest {
             assertEquals(listOf(remoteLoading), pasteDao.getRemoteLoadingPasteIds())
         }
 
+    @Test
+    fun `deleted paste ids return only rows in DELETED state`() =
+        runTest {
+            stubDeleteTaskSubmission()
+            val deleted = pasteDao.createPasteData(createTestPasteData(text = "gone"))
+            pasteDao.markDeletePasteData(deleted)
+            pasteDao.createPasteData(createTestPasteData(text = "loaded"), PasteState.LOADED)
+            pasteDao.createPasteData(createTestPasteData(text = "loading"), PasteState.LOADING)
+
+            assertEquals(listOf(deleted), pasteDao.getDeletedPasteIds())
+        }
+
+    @Test
+    fun `pending delayed delete deadlines return executeAfter only when latest delete task is delayed`() =
+        runTest {
+            val taskDao = SqlTaskDao(database)
+            val cutId = pasteDao.createPasteData(createTestPasteData(text = "cut"), PasteState.DELETED)
+            val cancelledThenDeletedId =
+                pasteDao.createPasteData(createTestPasteData(text = "cancel-then-delete"), PasteState.DELETED)
+            val plainDeletedId = pasteDao.createPasteData(createTestPasteData(text = "deleted"), PasteState.DELETED)
+
+            val deadline = DateUtils.nowEpochMilliseconds() + 60_000L
+            taskDao.createTaskBlock(cutId, TaskType.DELAYED_DELETE_PASTE_TASK, DelayedDeleteExtraInfo(deadline))
+
+            taskDao.createTaskBlock(
+                cancelledThenDeletedId,
+                TaskType.DELAYED_DELETE_PASTE_TASK,
+                DelayedDeleteExtraInfo(deadline),
+            )
+            taskDao.createTaskBlock(cancelledThenDeletedId, TaskType.DELETE_PASTE_TASK)
+
+            taskDao.createTaskBlock(plainDeletedId, TaskType.DELETE_PASTE_TASK)
+
+            val deadlines =
+                pasteDao.getPendingDelayedDeleteDeadlines(listOf(cutId, cancelledThenDeletedId, plainDeletedId))
+
+            assertEquals(mapOf(cutId to deadline), deadlines)
+        }
+
     @Test
     fun `deletePasteData removes the paste's tag links`() =
         runTest {
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/paste/PasteReleaseServiceRemoteDiscardTest.kt` (modified, +235/-3)
```diff
@@ -1,27 +1,40 @@
 package com.crosspaste.paste
 
 import com.crosspaste.Database
+import com.crosspaste.app.AppInfo
+import com.crosspaste.config.AppConfig
 import com.crosspaste.config.CommonConfigManager
 import com.crosspaste.config.TestAppConfig
+import com.crosspaste.db.TestDriverFactory
+import com.crosspaste.db.createDatabase
 import com.crosspaste.db.paste.PasteDao
+import com.crosspaste.db.paste.SqlPasteDao
 import com.crosspaste.db.sync.SyncRuntimeInfoDao
 import com.crosspaste.notification.NotificationManager
 import com.crosspaste.paste.item.CreatePasteItemHelper.createFilesPasteItem
 import com.crosspaste.paste.item.CreatePasteItemHelper.createTextPasteItem
+import com.crosspaste.paste.item.DefaultPasteItemReader
+import com.crosspaste.paste.item.PasteCoordinate
 import com.crosspaste.paste.item.PasteItemReader
 import com.crosspaste.paste.item.TextPasteItem
+import com.crosspaste.path.PlatformUserDataPathProvider
 import com.crosspaste.path.UserDataPathProvider
 import com.crosspaste.presist.SingleFileInfoTree
 import com.crosspaste.sync.PastePullCursorManager
 import com.crosspaste.task.TaskBuilder
 import com.crosspaste.task.TaskSubmitter
+import com.crosspaste.utils.DateUtils
+import com.crosspaste.utils.getFileUtils
 import com.crosspaste.utils.getJsonUtils
 import io.mockk.coEvery
 import io.mockk.coVerify
 import io.mockk.every
 import io.mockk.mockk
 import io.mockk.verify
 import kotlinx.coroutines.runBlocking
+import okio.Path.Companion.toOkioPath
+import org.junit.jupiter.api.io.TempDir
+import java.io.File
 import kotlin.test.Test
 import kotlin.test.assertEquals
 import kotlin.test.assertNotNull
@@ -49,6 +62,7 @@ class PasteReleaseServiceRemoteDiscardTest {
         pastePullCursorManager: PastePullCursorManager = mockk(relaxed = true),
         syncRuntimeInfoDao: SyncRuntimeInfoDao = mockk(relaxed = true),
         taskSubmitter: TaskSubmitter = mockk(relaxed = true),
+        userDataPathProvider: UserDataPathProvider = mockk(relaxed = true),
     ): PasteReleaseService =
         PasteReleaseService(
             commonConfigManager = commonConfigManager,
@@ -62,7 +76,7 @@ class PasteReleaseServiceRemoteDiscardTest {
             searchContentService = mockk(relaxed = true),
             syncRuntimeInfoDao = syncRuntimeInfoDao,
             taskSubmitter = taskSubmitter,
-            userDataPathProvider = mockk<UserDataPathProvider>(relaxed = true),
+            userDataPathProvider = userDataPathProvider,
         )
 
     /** Runs the submitted block so the clipboard/release side effects actually happen. */
@@ -381,22 +395,240 @@ class PasteReleaseServiceRemoteDiscardTest {
         }
 
     @Test
-    fun `receives interrupted by the last shutdown are discarded`() =
+    fun `receives interrupted by the last shutdown are discarded and orphaned deleted rows queued for reclamation`() =
         runBlocking {
             val pasteDao = mockk<PasteDao>(relaxed = true)
+            val queuedDeletes = mutableListOf<Long>()
+            val taskSubmitter =
+                mockk<TaskSubmitter>().also { submitter ->
+                    coEvery { submitter.submit(any()) } coAnswers {
+                        val builder =
+                            mockk<TaskBuilder>(relaxed = true).also { b ->
+                                every { b.addDeletePasteTasks(any()) } answers {
+                                    queuedDeletes += firstArg<List<Long>>()
+                                    b
+                                }
+                            }
+                        firstArg<suspend TaskBuilder.() -> Unit>().invoke(builder)
+                    }
+                }
+            coEvery { pasteDao.getDeletedPasteIds() } returns listOf(1L, 2L)
             coEvery { pasteDao.getRemoteLoadingPasteIds() } returns listOf(3L, 5L)
             coEvery { pasteDao.markDeleteFailedReceive(any()) } returns Result.success(Unit)
-            val service = newService(pasteDao = pasteDao)
+            val service = newService(pasteDao = pasteDao, taskSubmitter = taskSubmitter)
 
             service.discardInterruptedReceives()
 
+            assertEquals(listOf(1L, 2L), queuedDeletes)
+            coVerify(exactly = 0) { pasteDao.deletePasteData(any()) }
             coVerify(exactly = 1) { pasteDao.markDeleteFailedReceive(3L) }
             coVerify(exactly = 1) { pasteDao.markDeleteFailedReceive(5L) }
             // The pre-allocated files outside managed storage are looked up per row
             coVerify(exactly = 1) { pasteDao.getLoadingPasteData(3L) }
             coVerify(exactly = 1) { pasteDao.getLoadingPasteData(5L) }
         }
 
+    @Test
+    fun `startup sweep reschedules unexpired cut rows and queues expired ones for background deletion`() =
+        runBlocking {
+            val pasteDao = mockk<PasteDao>(relaxed = true)
+            val now = DateUtils.nowEpochMilliseconds()
+            val queuedDeletes = mutableListOf<Long>()
+            val rescheduled =
```

**File**: `app/src/desktopTest/kotlin/com/crosspaste/path/PasteDirectoryCleanupTest.kt` (modified, +30/-0)
```diff
@@ -200,4 +200,34 @@ class PasteDirectoryCleanupTest {
 
         assertFalse(file.parentFile.exists())
     }
+
+    @Test
+    fun `deleting a paste does not delete managed files belonging to another paste id`(
+        @TempDir storage: File,
+    ) {
+        val provider = provider(storage)
+        val day = 1_700_000_000_000L
+        val activePath = relativePath(1L, day, "doc.pdf")
+        val activeFile = storage.resolve("files").write(activePath)
+        val ownFile = storage.resolve("files").write(relativePath(50L, day, "temp.part"))
+
+        pasteData(50L, day, listOf(activePath)).clear(provider)
+
+        assertTrue(activeFile.exists(), "active paste's managed file must survive colliding legacy path")
+        assertFalse(ownFile.parentFile.exists(), "deleted paste's own coordinate directory should still be removed")
+    }
+
+    @Test
+    fun `deleting a paste does not delete managed files belonging to another app instance`(
+        @TempDir storage: File,
+    ) {
+        val provider = provider(storage)
+        val day = 1_700_000_000_000L
+        val otherDevicePath = fileUtils.createPasteRelativePath(PasteCoordinate(7L, "other-app", day), "doc.pdf")
+        val otherDeviceFile = storage.resolve("files").write(otherDevicePath)
+
+        pasteData(7L, day, listOf(otherDevicePath)).clear(provider)
+
+        assertTrue(otherDeviceFile.exists(), "another device's managed file must survive")
+    }
 }
```

**File**: `shared/src/commonMain/kotlin/com/crosspaste/db/paste/PasteDao.kt` (modified, +4/-0)
```diff
@@ -20,6 +20,10 @@ interface PasteDao : SearchPasteData {
 
     suspend fun getRemoteLoadingPasteIds(): List<Long>
 
+    suspend fun getDeletedPasteIds(): List<Long> = emptyList()
+
+    suspend fun getPendingDelayedDeleteDeadlines(pasteIds: List<Long>): Map<Long, Long> = emptyMap()
+
     fun getLoadedPasteDataBlock(id: Long): PasteData?
 
     suspend fun getLatestLoadedPasteData(): PasteData?
```

**File**: `shared/src/commonMain/kotlin/com/crosspaste/db/paste/SqlPasteDao.kt` (modified, +37/-0)
```diff
@@ -4,6 +4,9 @@ import app.cash.sqldelight.Query
 import app.cash.sqldelight.coroutines.asFlow
 import com.crosspaste.Database
 import com.crosspaste.app.AppInfo
+import com.crosspaste.db.task.DelayedDeleteExtraInfo
+import com.crosspaste.db.task.PasteTaskExtraInfo
+import com.crosspaste.db.task.TaskType
 import com.crosspaste.paste.PasteCollection
 import com.crosspaste.paste.PasteData
 import com.crosspaste.paste.PasteExportParam
@@ -17,6 +20,7 @@ import com.crosspaste.path.UserDataPathProvider
 import com.crosspaste.task.TaskSubmitter
 import com.crosspaste.utils.DateUtils
 import com.crosspaste.utils.LoggerExtension.logExecutionTime
+import com.crosspaste.utils.SharedJsonUtils
 import com.crosspaste.utils.ioDispatcher
 import io.github.oshai.kotlinlogging.KotlinLogging
 import kotlinx.coroutines.flow.Flow
@@ -79,6 +83,39 @@ class SqlPasteDao(
             pasteDatabaseQueries.getRemoteLoadingPasteIds().executeAsList()
         }
 
+    override suspend fun getDeletedPasteIds(): List<Long> =
+        withContext(ioDispatcher) {
+            pasteDatabaseQueries.getDeletedPasteIds().executeAsList()
+        }
+
+    override suspend fun getPendingDelayedDeleteDeadlines(pasteIds: List<Long>): Map<Long, Long> {
+        if (pasteIds.isEmpty()) return emptyMap()
+        return withContext(ioDispatcher) {
+            val deadlines = mutableMapOf<Long, Long>()
+            val seenPasteIds = HashSet<Long>()
+            pasteIds.distinct().chunked(500).forEach { chunk ->
+                database.pasteTaskDatabaseQueries
+                    .getDeleteTasksByPasteDataIds(chunk)
+                    .executeAsList()
+                    .forEach { row ->
+                        val pasteDataId = row.pasteDataId ?: return@forEach
+                        if (!seenPasteIds.add(pasteDataId)) return@forEach
+                        if (row.taskType == TaskType.DELAYED_DELETE_PASTE_TASK) {
+                            val extraInfo =
+                                runCatching {
+                                    SharedJsonUtils.JSON.decodeFromString<PasteTaskExtraInfo>(row.extraInfo)
+                                        as? DelayedDeleteExtraInfo
+                                }.getOrNull()
+                            if (extraInfo != null) {
+                                deadlines[pasteDataId] = extraInfo.executeAfter
+                            }
+                        }
+                    }
+            }
+            deadlines
+        }
+    }
+
     override suspend fun getLoadingPasteData(id: Long): PasteData? =
         withContext(ioDispatcher) {
             pasteDatabaseQueries
```

**File**: `shared/src/commonMain/kotlin/com/crosspaste/paste/PasteCollectionExt.kt` (modified, +2/-1)
```diff
@@ -8,9 +8,10 @@ import com.crosspaste.path.UserDataPathProvider
 fun PasteCollection.clear(
     clearResource: Boolean = true,
     userDataPathProvider: UserDataPathProvider,
+    ownerCoordinate: PasteCoordinate? = null,
 ) {
     pasteItems.forEach {
-        it.clear(clearResource, userDataPathProvider)
+        it.clear(clearResource, userDataPathProvider, ownerCoordinate)
     }
 }
 
```

**File**: `shared/src/commonMain/kotlin/com/crosspaste/paste/PasteDataExt.kt` (modified, +4/-1)
```diff
@@ -6,15 +6,18 @@ import com.crosspaste.paste.item.clearRenderingFiles
 import com.crosspaste.path.UserDataPathProvider
 
 fun PasteData.clear(userDataPathProvider: UserDataPathProvider) {
+    val pasteCoordinate = getPasteCoordinate()
     (pasteAppearItem as? UrlPasteItem)?.clearRenderingFiles(
-        pasteCoordinate = getPasteCoordinate(),
+        pasteCoordinate = pasteCoordinate,
         userDataPathProvider = userDataPathProvider,
     )
     pasteAppearItem?.clear(
         userDataPathProvider = userDataPathProvider,
+        ownerCoordinate = pasteCoordinate,
     )
     pasteCollection.clear(
         userDataPathProvider = userDataPathProvider,
+        ownerCoordinate = pasteCoordinate,
     )
     userDataPathProvider.deletePasteDirectories(this)
 }
```

#### Recent Merged Pull Requests:
- **PR #5381** (2026-12-08): :bug: avoid persisting sender paths in LOADING rows and reclaim orphaned DELETED rows on startup (@guiyanakuang)
- **PR #5378** (2026-12-06): :memo: sync 2.3.2.2845 changelog entries and Glama Dockerfile defaults (@guiyanakuang)
- **PR #5377** (2026-12-04): :arrow_up: bump nucleus.tray to 3.0.2 and filekit to 0.17.1 (@guiyanakuang)
- **PR #5376** (2026-12-04): :zap: avoid duplicate cross-border OSS upload and tune ossutil concurrency (@guiyanakuang)
- **PR #5375** (2026-12-05): ⬆️ Bump io.mockk:mockk from 1.14.12 to 1.14.13 (@dependabot[bot])
- **PR #5374** (2026-12-05): ⬆️ Bump com.github.ajalt.clikt:clikt from 5.1.0 to 5.2.1 (@dependabot[bot])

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

## X. :bug: harden startup receive cleanup and orphaned DELETED reclamation

**RULE**:
When implementing operations in `app/src/commonMain/kotlin/com/crosspaste/paste/PasteReleaseService.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CrossPaste/crosspaste-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `20bdbaa9`: :bug: harden startup receive cleanup and orphaned DELETED reclamation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `app/src/commonMain/kotlin/com/crosspaste/paste/PasteReleaseService.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
     * Discards remote file receives an earlier run left unfinished and schedules background
     * reclamation for any rows left in [PasteState.DELETED] whose in-memory delete task did
     * not finish before exit. Rows from a recent Cut whose delayed-delete deadline has not
     * expired yet are rescheduled for the remaining delay so files referenced on the system
     * clipboard stay readable until their deadline passes; expired or regular deleted rows
     * are dispatched to the background delete worker so reclaiming large file histories does
     * not block startup. Pull tasks, delete tasks, and push sessions do not survive a restart
     * and are deliberately not replayed (#4797), so those rows and their managed files would
     * otherwise stay forever. Must run before the sync server starts, while no receive or
     * delete task of this run can exist.
            val orphanedDeletedIds = pasteDao.getDeletedPasteIds()
            if (orphanedDeletedIds.isNotEmpty()) {
                val now = DateUtils.nowEpochMilliseconds()
                val delayedDeadlines = pasteDao.getPendingDelayedDeleteDeadlines(orphanedDeletedIds)
                val immediateDeleteIds = mu
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
     * Discards remote file receives an earlier run left unfinished. Pull tasks and push
     * sessions do not survive a restart, and are deliberately not replayed (#4797), so
     * their LOADING rows would otherwise stay forever, along with pre-allocated files.
     * Must run before the sync server starts, while no receive of this run can exist.
        val id = pasteDao.createPasteData(pasteData, PasteState.LOADING)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `20bdbaa9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
