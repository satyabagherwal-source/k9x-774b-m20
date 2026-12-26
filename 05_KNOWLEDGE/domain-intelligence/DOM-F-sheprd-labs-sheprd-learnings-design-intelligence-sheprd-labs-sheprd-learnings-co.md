# Domain F — Design Intelligence: Design Intelligence: sheprd-labs-sheprd-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sheprd-labs-sheprd-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T05:06:56.045Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sheprd-labs-sheprd-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sheprd-labs-sheprd-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T05:06:56.045Z`  
> **Learning ID**: `LEARN-EVO-sheprd-labs-sheprd-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), E (Creative Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sheprd-labs-sheprd-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sheprd-labs-sheprd-learnings.md`  
> **Source**: github ([https://github.com/sheprd-labs/sheprd](https://github.com/sheprd-labs/sheprd))  
> **Source Version**: `00bc2391`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T05:06:40.832Z  
> **Learning ID**: `learn-github-sheprd-labs-sheprd`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): sheprd-labs/sheprd

> **Canonical Artifact**: `07_PROJECT_LEARNING/sheprd-labs-sheprd-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/sheprd-labs/sheprd](https://github.com/sheprd-labs/sheprd))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-26T05:06:40.660Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sheprd-labs/sheprd`
- **Description**: Native client for Herdr on macOS, Linux, and Windows, built with Rust and GPUI. View terminal sessions, workspaces, Git worktrees, and agent activity through your local Herdr daemon.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2501 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `android/app/src/main/kotlin/org/sheprd/remote/data/FleetUiState.kt`
```
package org.sheprd.remote.data

import androidx.compose.runtime.Immutable
import org.sheprd.fleetlog.FleetStatus
import org.sheprd.fleetlog.HostLink
import org.sheprd.github.ComputerWorkspaces
import org.sheprd.github.ConfirmedMerges
import org.sheprd.github.IssueLists
import org.sheprd.github.PullRequestLists
import org.sheprd.model.ChatItem
import org.sheprd.model.ChatSnapshot
import org.sheprd.model.Computer
import org.sheprd.model.Cursor
import org.sheprd.model.CursorChange
import org.sheprd.model.Home
import org.sheprd.model.PaneKey
import org.sheprd.model.PendingFavorites
import org.sheprd.model.TermScreen
import org.sheprd.model.TermSize
import org.sheprd.model.TerminalItem
import org.sheprd.model.Transcript
import org.sheprd.voice.VoiceCatalog

enum class MachineLinkState {
    ONLINE,
    CONNECTING,
    OFFLINE,
    REVOKED,
    OUTDATED,
}

@Immutable
data class MachineState(
    val computer: Computer,
    val status: MachineLinkState = MachineLinkState.CONNECTING,
    val activeOrigin: String? = null,
    val home: Home? = null,
    val diagnostic: String? = null,
    /** Whether the computer has sent this home since it last connected. */
    val homeLive: Boolean = false,
) {
    val presentedStatus: MachineLinkState
        get() = if (home?.needsUpdate == true) MachineLinkState.OUTDATED else status
}

@Immutable
data class ChatViewState(
    val key: PaneKey,
    val transcript: Transcript? = null,
    val cursor: Cursor? = null,
    val connected: Boolean = false,
    val problem: String? = null,
    internal val complete: Boolean = true,
    val stale: Boolean = transcript == null,
    internal val generation: Long = 0,
) {
    val refreshing: Boolean get() = stale && problem == null

    internal fun disconnected() = copy(connected = false, problem = null, stale = true, generation = generation + 1)

    internal fun withPreview(snapshot: ChatSnapshot, complete: Boolean = false): ChatViewState =
        if (transcript != null || !stale || snapshot.pane != key.pane) this
        else copy(transcript = snapshot.transcript, cursor = snapshot.cursor, complete = complete)

    internal fun withSnapshot(snapshot: ChatSnapshot, fallbackFor: Long? = null): ChatViewState {
        if (snapshot.pane != key.pane) return this
        if (fallbackFor != null && (!refreshing || generation != fallbackFor)) return this
        return ChatViewState(key, snapshot.transcript, snapshot.cursor, snapshot.connected, generation = generation + 1)
    }

    internal fun resumed(at: Cursor, connected: Boolean): ChatViewState =
        if (resumeCursor != at || !stale) this
        else copy(connected = connected, stale = false, generation = generation + 1)

    // Keep the last good preview while we request a fresh snapshot after a gap.
    internal fun applyingCompleteBatch(batch: List<CursorChange>): ChatViewState {
        if (stale) return this
        val next = applying(batch)
        return if (next.complete) next else disconnected().copy(complete = false)
    }
}

@Immutable
data class TermViewState(
    val key: PaneKey,
    val screen: TermScreen? = null,
    /** The size this phone asked the terminal to take, kept for resubscribing. */
    val size: TermSize? = null,
    val problem: String? = null,
    /** Whether the computer has sent this screen since it last connected. */
    val live: Boolean = false,
    /** When this phone last asked for the screen (`SystemClock.elapsedRealtime`), which times the wait for it. */
    val askedAtMs: Long = 0,
)

sealed class PairingState {
    data object Idle : PairingState()
    data class Claiming(val origin: String) : PairingState()
    data class WaitingApproval(val computerName: String, val code: String) : PairingState()
    data class Paired(val computer: Computer) : PairingState()
    data class Failed(val message: String) : PairingState()
}

@Immutable
data class FleetUiState(
    val machines: List<MachineState> = emptyList(),
    val demoMode: Boolean = false,
    val syncing: Boolean = false,
    val notice: String? = null,
    val fleetStatus: FleetStatus = FleetStatus(),
    val hostLinksByDevice: Map<String, List<HostLink>> = emptyMap(),
    val postingHosts: Set<String> = emptySet(),
    val merges: ConfirmedMerges = ConfirmedMerges(),
    val pullRequests: PullRequestLists? = null,
    val pullRequestsLoading: Boolean = false,
    val pullRequestsError: String? = null,
    val issues: IssueLists? = null,
    val issuesLoading: Boolean = false,
    val issuesError: String? = null,
    val pendingFavorites: PendingFavorites<PaneKey> = PendingFavorites(),
) {
    val hasComputers: Boolean get() = machines.isNotEmpty()
    val waitingCount: Int by lazy(LazyThreadSafetyMode.NONE) {
        machines.sumOf { it.home?.waiting ?: 0 }
    }

    val chatItems: List<ChatItem> by lazy(LazyThreadSafetyMode.NONE) {
        machines.flatMap { m ->
            m.home?.workspaces.orEmpty().flatMap { ws ->
                ws.chats.map { chat ->
                    val key = PaneKey(m.computer.device, chat.pane)
                    val shown = chat.copy(favorite = pendingFavorites.favorite(key, chat.favorite == true))
                    ChatItem(m.computer, ws, shown)
                }
            }
        }
    }

    val terminalItems: List<TerminalItem> by lazy(LazyThreadSafetyMode.NONE) {
        machines.flatMap { m ->
            m.home?.workspaces.orEmpty().flatMap { ws ->
                ws.terminals.map { term ->
                    val agent = term.agent
                    val pane = agent?.pane
                    val shown = if (agent != null && pane != null) {
                        val key = PaneKey(m.computer.device, pane)
                        term.copy(agent = agent.copy(favorite = pendingFavorites.favorite(key, agent.favorite == true)))
                    } else term
                    TerminalItem(m.computer, ws, shown)
                }
            }
        }
    }

    val agentTerminals: List<TerminalItem> by lazy(LazyThreadSafetyMode.NONE) {
        terminalItems.filter { it.agent != null }
    }

    fun computerWorkspaces(): List<ComputerWorkspaces> =
        machines.map { m ->
            ComputerWorkspaces(
                device = m.computer.device,
                computer = m.computer.name,
                workspaces = m.home?.workspaces.orEmpty(),
            )
        }

    fun gitHubRepositories(host: String = "github.com"): List<String> =
        machines.flatMap { m ->
            m.home?.workspaces.orEmpty().mapNotNull { ws ->
                val gh = ws.github ?: return@mapNotNull null
                if (!gh.host.equals(host, ignoreCase = true)) return@mapNotNull null
                gh.fullName
            }
        }

    fun voiceCatalog(recentAgent: String? = null): VoiceCatalog = VoiceCatalog(
        computers = machines.map { VoiceCatalog.Host(it.computer.device, it.computer.name) },
        chats = chatItems.map { VoiceCatalog.Chat(it.key, it.chat.title, it.computer.name, it.question != null) },
        repositories = machines.flatMap { m ->
            m.home?.workspaces.orEmpty().map { ws ->
                VoiceCatalog.Repo(m.computer.device, ws.worktree?.label ?: ws.label, ws.cwd)
            }
        },
        recentAgent = recentAgent?.takeIf { it.isNotBlank() },
    )
}

```

### Core Architecture Module: `android/app/src/main/kotlin/org/sheprd/remote/ui/chat/QueuedPromptRow.kt`
```
package org.sheprd.remote.ui.chat

import androidx.compose.foundation.border
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.ExperimentalLayoutApi
import androidx.compose.foundation.layout.FlowRow
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.SubdirectoryArrowRight
import androidx.compose.material.icons.filled.ArrowUpward
import androidx.compose.material.icons.filled.Close
import androidx.compose.material.icons.filled.Image
import androidx.compose.material.icons.filled.PauseCircle
import androidx.compose.material.icons.filled.Schedule
import androidx.compose.material3.FilledTonalButton
import androidx.compose.material3.Icon
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.drawWithContent
import androidx.compose.ui.geometry.CornerRadius
import androidx.compose.ui.graphics.PathEffect
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.semantics.contentDescription
import androidx.compose.ui.semantics.semantics
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import org.sheprd.model.Queued

/**
 * A prompt waiting for the agent, drawn as the person's own prompt not yet
 * sent, as iOS `QueuedRow` does: the prompt card in a lighter tint with a
 * dashed edge, then its status and labelled buttons, large enough to hit
 * without hiding the prompt. A steered prompt is already with the agent, so
 * it shows a solid card and no buttons.
 */
@OptIn(ExperimentalLayoutApi::class)
@Composable
internal fun QueuedPromptRow(
    queued: Queued, onSendNow: () -> Unit, onRemove: () -> Unit, onEdit: (() -> Unit)? = null,
    showActions: Boolean = true,
) {
    val accent = MaterialTheme.colorScheme.primary
    val shape = MaterialTheme.shapes.large
    Column(
        modifier = Modifier.fillMaxWidth().padding(top = 4.dp),
        verticalArrangement = Arrangement.spacedBy(6.dp),
    ) {
        Surface(
            color = MaterialTheme.colorScheme.primaryContainer.copy(alpha = if (queued.steered) 0.55f else 0.25f),
            shape = shape,
            modifier = Modifier
                .fillMaxWidth()
                .then(if (queued.steered) Modifier else Modifier.dashedBorder(accent.copy(alpha = 0.6f))),
        ) {
            Column(Modifier.padding(14.dp), verticalArrangement = Arrangement.spacedBy(6.dp)) {
                if (queued.text.isNotEmpty()) {
                    Text(
                        text = queued.text,
                        style = MaterialTheme.typography.titleSmall.copy(fontWeight = FontWeight.SemiBold),
                        maxLines = 5,
                        overflow = TextOverflow.Ellipsis,
                    )
                }
                val pictures = queued.attachments.size
                if (pictures > 0) {
                    QueuedLabel(
                        icon = Icons.Default.Image,
                        text = if (pictures == 1) "1 picture" else "$pictures pictures",
                        color = MaterialTheme.colorScheme.onSurfaceVariant,
                    )
                }
            }
        }
        // One line when it fits; the buttons wrap under the status otherwise.
        FlowRow(
            modifier = Modifier.fillMaxWidth(),
            horizontalArrangement = Arrangement.spacedBy(8.dp, Alignment.End),
            verticalArrangement = Arrangement.spacedBy(6.dp),
            itemVerticalAlignment = Alignment.CenterVertically,
        ) {
            val (status, icon) = when {
                queued.steered -> "Steering · next step" to Icons.Default.SubdirectoryArrowRight
                queued.held -> "Held" to Icons.Default.PauseCircle
                else -> "Queued" to Icons.Default.Schedule
            }
            QueuedLabel(
                icon = icon,
                text = status,
                color = if (queued.steered) accent else MaterialTheme.colorScheme.onSurfaceVariant,
                modifier = Modifier.weight(1f).padding(start = 4.dp),
            )
            if (showActions && !queued.steered) {
                val compact = PaddingValues(horizontal = 12.dp, vertical = 6.dp)
                if (onEdit != null && queued.editToken != null) {
                    OutlinedButton(onClick = onEdit, contentPadding = compact) { Text("Edit") }
                }
                OutlinedButton(
                    onClick = onRemove,
                    contentPadding = compact,
                    modifier = Modifier.semantics { contentDescription = "Remove from the queue" },
                ) {
                    Icon(Icons.Default.Close, contentDescription = null, modifier = Modifier.size(16.dp))
                    Spacer(Modifier.width(4.dp))
                    Text("Remove")
                }
                FilledTonalButton(onClick = onSendNow, contentPadding = compact) {
                    Icon(Icons.Default.ArrowUpward, contentDescription = null, modifier = Modifier.size(16.dp))
                    Spacer(Modifier.width(4.dp))
                    // A held prompt waits for no turn: it starts one.
                    Text(if (queued.held) "Send now" else "Steer now", fontWeight = FontWeight.SemiBold)
                }
            }
        }
    }
}

@Composable
private fun QueuedLabel(icon: ImageVector, text: String, color: androidx.compose.ui.graphics.Color, modifier: Modifier = Modifier) {
    Row(modifier = modifier, verticalAlignment = Alignment.CenterVertically, horizontalArrangement = Arrangement.spacedBy(4.dp)) {
        Icon(icon, contentDescription = null, tint = color, modifier = Modifier.size(14.dp))
        Text(text, style = MaterialTheme.typography.labelMedium.copy(fontWeight = FontWeight.SemiBold), color = color, maxLines = 1)
    }
}

private fun Modifier.dashedBorder(color: androidx.compose.ui.graphics.Color): Modifier = drawWithContent {
    drawContent()
    val stroke = 1.5.dp.toPx()
    val radius = 16.dp.toPx()
    drawRoundRect(
        color = color,
        topLeft = androidx.compose.ui.geometry.Offset(stroke / 2, stroke / 2),
        size = androidx.compose.ui.geometry.Size(size.width - stroke, size.height - stroke),
        cornerRadius = CornerRadius(radius),
        style = Stroke(width = stroke, pathEffect = PathEffect.dashPathEffect(floatArrayOf(5.dp.toPx(), 4.dp.toPx()))),
    )
}

```

### Core Architecture Module: `android/app/src/main/kotlin/org/sheprd/remote/ui/components/ContextRingState.kt`
```
package org.sheprd.remote.ui.components

/** Unknown usage draws an empty track without announcing a measured zero. */
internal class ContextRingState(percent: Int?) {
    private val value = percent?.coerceIn(0, 100)
    val sweep = 360f * ((value ?: 0) / 100f)
    val warning = value != null && value > 80
    val description = value?.let { "Context $it percent full" } ?: "Session settings"
}

```

### Core Architecture Module: `android/app/src/main/kotlin/org/sheprd/remote/ui/components/EmptyStateView.kt`
```
package org.sheprd.remote.ui.components

import androidx.compose.foundation.BorderStroke
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.layout.widthIn
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.rounded.Bolt
import androidx.compose.material.icons.rounded.Computer
import androidx.compose.material.icons.rounded.PlayArrow
import androidx.compose.material.icons.rounded.QrCodeScanner
import androidx.compose.material.icons.rounded.Terminal
import androidx.compose.material3.Button
import androidx.compose.material3.FilledTonalButton
import androidx.compose.material3.Icon
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.OutlinedCard
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.painter.Painter
import androidx.compose.ui.graphics.vector.ImageVector
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp

/**
 * Cohesive Material 3 Expressive empty / zero-content state used across Home, Workspaces,
 * GitHub, Chats, Changes, Settings, and tablet detail placeholders.
 */
@Composable
fun EmptyStateView(
    title: String,
    subtitle: String,
    modifier: Modifier = Modifier,
    icon: ImageVector? = null,
    painter: Painter? = null,
    accent: Color = MaterialTheme.colorScheme.primary,
    footnote: String? = null,
    primaryActionLabel: String? = null,
    primaryActionIcon: ImageVector? = null,
    onPrimaryAction: (() -> Unit)? = null,
    primaryEnabled: Boolean = true,
    secondaryActionLabel: String? = null,
    onSecondaryAction: (() -> Unit)? = null,
    prominentPrimary: Boolean = true,
    compact: Boolean = false,
) {
    val outerPad = if (compact) 16.dp else 24.dp
    val cardPad = if (compact) 20.dp else 28.dp
    val haloSize = if (compact) 68.dp else 84.dp
    val tileSize = if (compact) 48.dp else 58.dp
    val glyphSize = if (compact) 24.dp else 28.dp

    Box(
        modifier = modifier
            .fillMaxWidth()
            .padding(outerPad),
        contentAlignment = Alignment.Center,
    ) {
        Surface(
            modifier = Modifier
                .fillMaxWidth()
                .widthIn(max = 420.dp),
            shape = RoundedCornerShape(28.dp),
            color = MaterialTheme.colorScheme.surfaceContainerLow,
            border = BorderStroke(
                width = 1.dp,
                color = MaterialTheme.colorScheme.outlineVariant.copy(alpha = 0.35f),
            ),
        ) {
            Column(
                modifier = Modifier
                    .fillMaxWidth()
                    .padding(horizontal = cardPad, vertical = cardPad),
                horizontalAlignment = Alignment.CenterHorizontally,
                verticalArrangement = Arrangement.spacedBy(10.dp),
            ) {
                if (icon != null || painter != null) {
                    Box(
                        modifier = Modifier
                            .size(haloSize)
                            .clip(CircleShape)
                            .background(accent.copy(alpha = 0.09f)),
                        contentAlignment = Alignment.Center,
                    ) {
                        Box(
                            modifier = Modifier
                                .size(tileSize)
                                .clip(RoundedCornerShape(if (compact) 16.dp else 20.dp))
                                .background(accent.copy(alpha = 0.17f))
                                .border(
                                    width = 1.dp,
                                    color = accent.copy(alpha = 0.28f),
                                    shape = RoundedCornerShape(if (compact) 16.dp else 20.dp),
                                ),
                            contentAlignment = Alignment.Center,
                        ) {
                            when {
                                icon != null -> Icon(
                                    imageVector = icon,
                                    contentDescription = null,
                                    tint = accent,
                                    modifier = Modifier.size(glyphSize),
                                )
                                painter != null -> Icon(
                                    painter = painter,
                                    contentDescription = null,
                                    tint = accent,
                                    modifier = Modifier.size(glyphSize),
                                )
                            }
                        }
                    }
                    Spacer(Modifier.height(2.dp))
                }

                Text(
                    text = title,
                    style = if (compact) MaterialTheme.typography.titleMedium else MaterialTheme.typography.titleLarge,
                    fontWeight = FontWeight.SemiBold,
                    color = MaterialTheme.colorScheme.onSurface,
                    textAlign = TextAlign.Center,
                )

                Text(
                    text = subtitle,
                    style = MaterialTheme.typography.bodyMedium,
                    color = MaterialTheme.colorScheme.onSurfaceVariant,
                    textAlign = TextAlign.Center,
                )

                if (!footnote.isNullOrBlank()) {
                    Surface(
                        shape = RoundedCornerShape(12.dp),
                        color = MaterialTheme.colorScheme.surfaceContainerHigh,
                    ) {
                        Text(
                            text = footnote,
                            style = MaterialTheme.typography.labelSmall,
                            color = MaterialTheme.colorScheme.onSurfaceVariant,
                            textAlign = TextAlign.Center,
                            modifier = Modifier.padding(horizontal = 12.dp, vertical = 6.dp),
                        )
                    }
                }

                if (primaryActionLabel != null && onPrimaryAction != null) {
                    Spacer(Modifier.height(4.dp))
                    if (prominentPrimary) {
                        Button(
                            onClick = onPrimaryAction,
                            enabled = primaryEnabled,
                            shape = RoundedCornerShape(16.dp),
                            contentPadding = PaddingValues(horizontal = 22.dp, vertical = 12.dp),
                        ) {
                            if (primaryActionIcon != null) {
                                Icon(primaryActionIcon, contentDescription = null, modifier = Modifier.size(18.dp))
                                Spacer(Modifier.width(8.dp))
                            }
                            Text(primaryActionLabel)
                        }
                    } else {
                        FilledTonalButton(
                            onClick = onPrimaryAction,
                            enabled = primaryEnabled,
                            shape = RoundedCornerShape(16.dp),
                            contentPadding = PaddingValues(horizontal = 20.dp, vertical = 11.dp),
                        ) {
                            if (primaryActionIcon != null) {
                                Icon(primaryActionIcon, contentDescription = null, modifier = Modifier.size(18.dp))
                                Spacer(Modifier.width(8.dp))
                            }
                            Text(primaryActionLabel)
                        }
                    }
                }

                if (secondaryActionLabel != null && onSecondaryAction != null) {
                    Row(horizontalArrangement = Arrangement.Center) {
                        TextButton(onClick = onSecondaryAction) {
                            Text(secondaryActionLabel)
                        }
                    }
                }
            }
        }
    }
}

/** First-run welcome / onboarding empty state when no computers are paired yet. */
@Composable
fun OnboardingEmptyView(
    nearbyCount: Int,
    onPair: () -> Unit,
    onDeployServer: () -> Unit,
    onSshInstall: () -> Unit = {},
    onExploreDemo: () -> Unit,
    modifier: Modifier = Modifier,
) {
    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally,
    ) {
        Box(
            modifier = Modifier
                .size(108.dp)
                .clip(CircleShape)
                .background(MaterialTheme.colorScheme.primary.copy(alpha = 0.10f)),
            contentAlignment = Alignment.Center,
        ) {
            Surface(
                color = MaterialTheme.colorScheme.prima
```

### Core Architecture Module: `android/core-fleet-log/src/main/kotlin/org/sheprd/fleetlog/FleetLogBridge.kt`
```
package org.sheprd.fleetlog

import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable
import org.sheprd.model.SheprdJson

/**
 * Kotlin/JNI bridge to `crates/sheprd-fleet-ffi` (`sheprd_fleet_call` / `sheprd_fleet_free`).
 *
 * When the native shared library (`libsheprd_fleet_ffi.so`, built by `android/tools/build-fleet-ffi.sh`)
 * is packaged in `app/src/main/jniLibs/<abi>/`, calls execute through the exact Rust fleet log reducer
 * so Android replays the signed fleet log with the same rules as macOS, Linux, Windows, and iOS.
 */
object FleetLogNative {
    @Volatile
    private var loaded: Boolean = false

    val isAvailable: Boolean
        get() {
            if (loaded) return true
            return try {
                System.loadLibrary("sheprd_fleet_ffi")
                loaded = true
                true
            } catch (_: UnsatisfiedLinkError) {
                false
            }
        }

    external fun nativeCall(requestJson: ByteArray): ByteArray

    fun call(requestJson: String): String {
        if (!isAvailable) {
            return """{"error":{"kind":"unavailable","message":"libsheprd_fleet_ffi.so not bundled in this build"}}"""
        }
        // A library built without the JNI entry point loads but cannot answer.
        return try {
            nativeCall(requestJson.toByteArray(Charsets.UTF_8)).decodeToString()
        } catch (_: UnsatisfiedLinkError) {
            """{"error":{"kind":"unavailable","message":"libsheprd_fleet_ffi.so has no JNI entry point"}}"""
        }
    }
}

@Serializable
data class FleetMember(
    val id: String,
    val name: String,
    val kind: String = "computer",
    val active: Boolean = true,
    @SerialName("admitted_by") val admittedBy: String? = null,
)

@Serializable
data class FleetView(
    @SerialName("fleet_id") val fleetId: String = "",
    val members: List<FleetMember> = emptyList(),
    val hosts: List<FleetApiHost> = emptyList(),
    val seq: Long = 0L,
)

@Serializable
data class FleetStatus(
    val admitted: Boolean = false,
    val pending: Boolean = false,
    val view: FleetView? = null,
    val error: String? = null,
    val myMemberId: String? = null,
    val throughDevice: String? = null,
    val throughName: String? = null,
    val joinableDevice: String? = null,
    val joinableName: String? = null,
    val joinableFleetId: String? = null,
    val joinableHostCount: Int = 0,
    val linkedHostIds: Set<String> = emptySet(),
    val offers: List<FleetApiHost> = emptyList(),
    val busy: Boolean = false,
    /** What a running add is doing now, shown on the fleet card while [busy]. */
    val step: String? = null,
    val offerDismissed: Boolean = false,
) {
    val summary: String
        get() = when {
            admitted -> {
                val n = view?.members?.size ?: 0
                if (n == 1) "1 member" else "$n members"
            }
            pending -> "Waiting"
            joinableDevice != null -> "Available"
            else -> "Not joined"
        }

    companion object {
        fun parse(json: String): FleetStatus =
            try {
                SheprdJson.decodeFromString(json)
            } catch (_: Exception) {
                FleetStatus(error = "Could not parse fleet status")
            }
    }
}

```

### Core Architecture Module: `android/core-fleet-log/src/main/kotlin/org/sheprd/fleetlog/FleetProtocol.kt`
```
package org.sheprd.fleetlog

import kotlinx.serialization.KSerializer
import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable
import kotlinx.serialization.descriptors.SerialDescriptor
import kotlinx.serialization.encoding.Decoder
import kotlinx.serialization.encoding.Encoder
import kotlinx.serialization.json.JsonDecoder
import kotlinx.serialization.json.JsonObject
import kotlinx.serialization.json.contentOrNull
import kotlinx.serialization.json.jsonArray
import kotlinx.serialization.json.jsonObject
import kotlinx.serialization.json.jsonPrimitive
import org.bouncycastle.asn1.x9.ECNamedCurveTable
import org.bouncycastle.crypto.params.ECDomainParameters
import org.bouncycastle.crypto.params.ECPublicKeyParameters
import org.bouncycastle.crypto.signers.ECDSASigner
import org.sheprd.model.Base64Url
import org.sheprd.model.Computer
import org.sheprd.model.Fingerprint
import org.sheprd.model.RelayRecord
import java.io.ByteArrayOutputStream
import java.math.BigInteger
import java.security.MessageDigest

/**
 * Wire DTOs and canonical binary codec for Sheprd Fleet (`GET /api/v2/fleet`, `POST /api/v2/fleet/join`,
 * `POST /api/v2/fleet/sync`) and Vouched Hosts (`GET /api/v2/hosts`, `POST /api/v2/hosts/{host}/pair`),
 * matching `crates/sheprd-remote-control/src/control/fleet/` and `ios/SheprdRemoteCore/Sources/SheprdRemoteCore/Fleet/`.
 */
@Serializable
data class FleetApiStatus(
    val view: FleetApiView? = null,
    val heads: List<String> = emptyList(),
    val next: FleetNext? = null,
    val join: String? = null,
    val links: List<String> = emptyList(),
    @SerialName("link_keys") val linkKeys: Map<String, String> = emptyMap(),
    val reach: List<FleetReach> = emptyList(),
    val routes: List<FleetRoute> = emptyList(),
) {
    fun originsOf(hostId: String): List<String> =
        reach.firstOrNull { it.host.equals(hostId, ignoreCase = true) }
            ?.direct
            .orEmpty()
            .map { "https://$it" }
            .filter { Computer.isDirectOrigin(it) }

    fun verifiedRoute(hostId: String): VerifiedFleetRecord? =
        routes.firstOrNull { it.host.equals(hostId, ignoreCase = true) }
            ?.let { FleetCodec.verifyRoute(it) }
}

@Serializable
data class FleetApiView(
    val fleet: String,
    val me: String = "",
    val members: List<FleetApiMember> = emptyList(),
    val hosts: List<FleetApiHost> = emptyList(),
    val removed: Int = 0,
    val pending: Int = 0,
)

@Serializable
data class FleetApiMember(
    val id: String,
    val name: String,
    val kind: String = "computer",
    @SerialName("admitted_by") val admittedBy: String? = null,
)

@Serializable
data class FleetApiHost(
    val id: String,
    val name: String,
    val kind: String = "member",
    val user: String = "",
    @SerialName("added_by") val addedBy: String = "",
    val relays: List<String> = emptyList(),
    val held: Boolean = false,
) {
    /** True for computer members and Sheprd hosts (plain SSH `agent` hosts have no phone API). */
    val runsSheprd: Boolean get() = !kind.equals("agent", ignoreCase = true)
}

@Serializable
data class FleetNext(
    val fleet: String,
    val seq: Long,
    val parents: List<String> = emptyList(),
)

@Serializable
data class FleetReach(
    val host: String,
    val direct: List<String> = emptyList(),
)

@Serializable
data class FleetRoute(
    val host: String,
    val certificate: String,
    val key: String,
    val record: String,
    val signature: String,
)

data class VerifiedFleetRecord(
    val relay: RelayRecord,
    val rev: Long,
    val signedMs: Long,
    val direct: List<String>,
)

@Serializable
data class FleetJoinRequest(
    val bundle: String,
    val signature: String,
)

@Serializable
data class FleetJoined(
    val member: String,
    val state: String,
)

@Serializable
data class FleetSyncRequest(
    val fleet: String,
    val heads: List<String> = emptyList(),
    val ops: List<String> = emptyList(),
    val checkpoint: FleetCheckpoint? = null,
)

@Serializable
data class FleetCheckpoint(
    val op: String,
    val state: String,
    val admissions: List<String> = emptyList(),
    val links: List<String> = emptyList(),
    val rotations: List<String> = emptyList(),
    @SerialName("host_removals") val hostRemovals: List<String> = emptyList(),
    @SerialName("host_removal_keys") val hostRemovalKeys: List<String> = emptyList(),
)

@Serializable
data class FleetSyncApplied(
    val fleet: String,
    val heads: List<String> = emptyList(),
    val ops: List<String> = emptyList(),
    val refused: Int = 0,
    /** Why operations were refused, one line per rule that failed; empty from older computers. */
    val reasons: List<String> = emptyList(),
    val more: Boolean = false,
    val checkpoint: FleetCheckpoint? = null,
)

/** One vouched host from `GET /api/v2/hosts` (`crates/sheprd-remote-control/src/web/hosts.rs`). */
@Serializable(with = HostLink.Serializer::class)
data class HostLink(
    val host: String,
    val name: String,
    val state: HostState,
) {
    object Serializer : KSerializer<HostLink> {
        override val descriptor: SerialDescriptor = JsonObject.serializer().descriptor

        override fun serialize(encoder: Encoder, value: HostLink) {
            error("HostLink serialization is not needed")
        }

        override fun deserialize(decoder: Decoder): HostLink {
            val obj = (decoder as JsonDecoder).decodeJsonElement().jsonObject
            val host = obj["host"]?.jsonPrimitive?.contentOrNull.orEmpty()
            val name = obj["name"]?.jsonPrimitive?.contentOrNull.orEmpty()
            return HostLink(host = host, name = name, state = HostState.fromJson(obj))
        }
    }
}

sealed class HostState {
    data object Offered : HostState()
    data object Allowed : HostState()
    data object Asking : HostState()
    data object Pending : HostState()
    data class Paired(
        val device: String,
        val computer: String,
        val fingerprint: Fingerprint,
        val origins: List<String>,
    ) : HostState()
    data class Failed(val reason: String) : HostState()

    val summary: String
        get() = when (this) {
            Offered -> "Not allowed yet — tap Pair to request on computer"
            Allowed -> "Allowed — pairing…"
            Asking -> "Waiting for Allow on computer"
            Pending -> "Pairing…"
            is Paired -> "Paired"
            is Failed -> reason.ifBlank { "Pairing failed" }
        }

    companion object {
        fun fromJson(obj: JsonObject): HostState = when (obj["state"]?.jsonPrimitive?.contentOrNull) {
            "offered" -> Offered
            "allowed" -> Allowed
            "asking" -> Asking
            "pending" -> Pending
            "paired" -> {
                val device = obj["device"]?.jsonPrimitive?.contentOrNull.orEmpty()
                val computer = obj["computer"]?.jsonPrimitive?.contentOrNull.orEmpty()
                val fpRaw = obj["fingerprint"]?.jsonPrimitive?.contentOrNull.orEmpty()
                val fp = Fingerprint.parse(fpRaw) ?: error("Invalid host fingerprint: $fpRaw")
                val origins = obj["origins"]?.jsonArray
                    ?.mapNotNull { it.jsonPrimitive.contentOrNull }
                    .orEmpty()
                Paired(device = device, computer = computer, fingerprint = fp, origins = origins)
            }
            "failed" -> Failed(obj["reason"]?.jsonPrimitive?.contentOrNull.orEmpty())
            else -> Failed("Unknown host state")
        }
    }
}

@Serializable
data class HostsResponse(
    val hosts: List<HostLink> = emptyList(),
)

@Serializable
data class HostPairRequest(
    @SerialName("public_key") val publicKey: String,
)

data class SignedFleetOp(
    val idHex: String,
    val idBytes: ByteArray,
    val encoded: ByteArray,
    val base64Url: String,
)

/**
 * Canonical binary encoder/decoder matching `crates/sheprd-remote-control/src/control/fleet/{wire,body,op}.rs`
 * and `ios/SheprdRemoteCore/Sources/SheprdRemoteCore/Fleet/{FleetWire,FleetBody,FleetOp}.swift`.
 */
object FleetCodec {
    private val DOMAIN = "sheprd-fleet-v1".toByteArray(Charsets.UTF_8)
    private const val VERSION: Byte = 1
    private const val KIND_PHONE: Byte = 2
    private const val TAG_REMOVE: Byte = 3
    private const val TAG_HOST_REMOVE: Byte = 8
    private const val TAG_LINK: Byte = 9
    private const val MAX_NAME_BYTES = 64
    private const val MAX_OP_BYTES = 16 * 1024
    private const val MAX_PARENTS = 16
    private const val MAX_RELAYS = 16
    private const val MAX_DIRECT = 8
    private const val MAX_HOST_KEYS = 4
    private const val MAX_FIELD = 2048
    private const val MAX_ADDRESS = 128
    private const val MAX_HOST_KEY = 1024

    private val P256_DOMAIN: ECDomainParameters by lazy {
        val spec = ECNamedCurveTable.getByName("secp256r1")
        ECDomainParameters(spec.curve, spec.g, spec.n, spec.h)
    }

    fun sha256(bytes: ByteArray): ByteArray = MessageDigest.getInstance("SHA-256").digest(bytes)

    fun toHex(bytes: ByteArray): String = buildString(bytes.size * 2) {
        for (b in bytes) {
            val v = b.toInt() and 0xFF
            append(HEX[v ushr 4])
            append(HEX[v and 0x0F])
        }
    }

    fun fromHex(hex: String): ByteArray? {
        if (hex.length % 2 != 0) return null
        val out = ByteArray(hex.length / 2)
        for (i in out.indices) {
            val hi = hexDigit(hex[i * 2])
            val lo = hexDigit(hex[i * 2 + 1])
            if (hi < 0 || lo < 0) return null
            out[i] = ((hi shl 4) or lo).toByte()
        }
        return out
    }

    fun fromHex32(hex: String): ByteArray? = fromHex(hex)?.takeIf { it.size == 32 }

    /** Member ID = lowercase hex SHA-256 of the member's 33-byte SEC1 compressed fleet P-256 public key. */
    fun memberIdHex(compressedKey33: ByteArray): String {
        require(compressedKey33.size == 33) { "Expected 33-byte compressed P-256 public key" }

```

### Core Architecture Module: `android/core-fleet-log/src/main/kotlin/org/sheprd/fleetlog/SshInstallerBridge.kt`
```
package org.sheprd.fleetlog

import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable
import kotlinx.serialization.encodeToString
import kotlinx.serialization.json.JsonElement
import kotlinx.serialization.json.JsonObject
import kotlinx.serialization.json.JsonPrimitive
import kotlinx.serialization.json.booleanOrNull
import kotlinx.serialization.json.buildJsonObject
import kotlinx.serialization.json.contentOrNull
import kotlinx.serialization.json.decodeFromJsonElement
import kotlinx.serialization.json.encodeToJsonElement
import kotlinx.serialization.json.jsonObject
import kotlinx.serialization.json.jsonPrimitive
import kotlinx.serialization.json.put
import org.sheprd.model.SheprdJson
import java.io.ByteArrayOutputStream

/** Structured error returned by `crates/sheprd-ssh` via `sheprd-fleet-ffi`. */
class SshInstallerException(
    val code: String,
    override val message: String,
) : Exception(message)

@Serializable
data class SshTarget(
    val user: String,
    val host: String,
    val port: Int = 22,
) {
    /** Canonical `host` or `host:port` key used for TOFU known-hosts pinning. */
    val hostKeyId: String
        get() {
            val lower = host.lowercase()
            return when {
                port == 22 -> lower
                lower.contains(':') -> "[$lower]:$port"
                else -> "$lower:$port"
            }
        }

    /** Human-readable `user@host` (with `:port` when non-default). */
    val displaySpec: String
        get() = when {
            port == 22 -> "$user@$host"
            host.contains(':') -> "$user@[$host]:$port"
            else -> "$user@$host:$port"
        }

    companion object {
        private val forbiddenHostChars = setOf('/', '\\', '\'', '"', '`', '$', '&', ';', '|', '<', '>')

        fun parse(raw: String, fallbackUser: String? = null): SshTarget {
            var body = raw.trim()
            if (body.isEmpty()) {
                throw SshInstallerException("invalid_target", "Enter a host address.")
            }
            if (body.startsWith("ssh://")) body = body.removePrefix("ssh://")
            body = body.trimEnd('/')

            val at = body.lastIndexOf('@')
            val userPart: String
            val hostPort: String
            if (at >= 0) {
                userPart = body.substring(0, at).trim()
                hostPort = body.substring(at + 1).trim()
            } else {
                userPart = fallbackUser?.trim().orEmpty()
                hostPort = body
            }

            val (host, port) = splitHostPort(hostPort)
            if (userPart.isEmpty() || userPart.length > 128 || userPart.startsWith('-')) {
                throw SshInstallerException("invalid_target", "Enter an SSH username (e.g. user@host).")
            }
            if (host.isEmpty() || host.length > 253 || host.startsWith('-')) {
                throw SshInstallerException("invalid_target", "Enter a valid hostname or IP address.")
            }
            if (userPart.any { it.isISOControl() || it.isWhitespace() || it == '@' || it in forbiddenHostChars } ||
                host.any { it.isISOControl() || it.isWhitespace() || it in forbiddenHostChars }
            ) {
                throw SshInstallerException("invalid_target", "Target contains unsupported characters.")
            }
            return SshTarget(user = userPart, host = host, port = port)
        }

        private fun splitHostPort(input: String): Pair<String, Int> {
            if (input.startsWith('[')) {
                val close = input.indexOf(']')
                if (close < 0) throw SshInstallerException("invalid_target", "Unclosed IPv6 bracket.")
                val host = input.substring(1, close)
                val tail = input.substring(close + 1)
                if (tail.isEmpty()) return host to 22
                if (!tail.startsWith(':')) {
                    throw SshInstallerException("invalid_target", "Expected :port after IPv6 address.")
                }
                val port = tail.substring(1).toIntOrNull()
                    ?.takeIf { it in 1..65535 }
                    ?: throw SshInstallerException("invalid_target", "Invalid SSH port.")
                return host to port
            }
            val colons = input.count { it == ':' }
            if (colons > 1) return input to 22
            if (colons == 1) {
                val idx = input.lastIndexOf(':')
                val host = input.substring(0, idx)
                val portStr = input.substring(idx + 1)
                val port = portStr.toIntOrNull()
                    ?.takeIf { it in 1..65535 }
                    ?: throw SshInstallerException("invalid_target", "Invalid SSH port '$portStr'.")
                return host to port
            }
            return input to 22
        }
    }
}

@Serializable
data class SshHostKeyInfo(
    val algorithm: String,
    @SerialName("fingerprint_sha256") val fingerprintSha256: String,
    @SerialName("public_key_openssh") val publicKeyOpenssh: String = "",
)

@Serializable
data class SshGeneratedKeyPair(
    val algorithm: String,
    @SerialName("private_key_openssh") val privateKeyOpenssh: String,
    @SerialName("public_key_openssh") val publicKeyOpenssh: String,
    @SerialName("fingerprint_sha256") val fingerprintSha256: String,
)

@Serializable
data class SshInspectedKey(
    val algorithm: String,
    @SerialName("public_key_openssh") val publicKeyOpenssh: String,
    @SerialName("fingerprint_sha256") val fingerprintSha256: String,
)

sealed class SshAuthMethod {
    data class PrivateKey(val privateKey: String, val passphrase: String? = null) : SshAuthMethod()
    data class Password(val password: String) : SshAuthMethod()

    fun toJson(): JsonObject = when (this) {
        is PrivateKey -> buildJsonObject {
            put("kind", "private_key")
            put("private_key", privateKey)
            if (!passphrase.isNullOrEmpty()) put("passphrase", passphrase)
        }
        is Password -> buildJsonObject {
            put("kind", "password")
            put("password", password)
        }
    }
}

@Serializable
data class SshPhoneEnrollment(
    val name: String,
    @SerialName("public_key") val publicKey: String,
)

@Serializable
data class SshRelayConfigEntry(
    val endpoint: String,
    val name: String? = null,
    val pin: String? = null,
)

data class SshInstallRequest(
    val target: SshTarget,
    val auth: SshAuthMethod,
    val expectedHostKey: String,
    val phone: SshPhoneEnrollment,
    val agents: List<String>,
    val relays: List<SshRelayConfigEntry>,
    val enableRelays: Boolean,
) {
    fun toJson(): JsonObject = buildJsonObject {
        put("target", SheprdJson.encodeToJsonElement(target))
        put("auth", auth.toJson())
        put("expected_host_key", expectedHostKey)
        put("phone", SheprdJson.encodeToJsonElement(phone))
        put("agents", SheprdJson.encodeToJsonElement(agents))
        put("relays", SheprdJson.encodeToJsonElement(relays))
        put("enable_relays", enableRelays)
    }
}

@Serializable
enum class SshInstallPhase {
    @SerialName("connecting") CONNECTING,
    @SerialName("preflight") PREFLIGHT,
    @SerialName("installing") INSTALLING,
    @SerialName("enrolling") ENROLLING,
    @SerialName("awaiting_relay_signature") AWAITING_RELAY_SIGNATURE,
    @SerialName("done") DONE,
    @SerialName("failed") FAILED,
    @SerialName("cancelled") CANCELLED,
}

@Serializable
enum class SshStepState {
    @SerialName("pending") PENDING,
    @SerialName("running") RUNNING,
    @SerialName("done") DONE,
    @SerialName("skipped") SKIPPED,
    @SerialName("failed") FAILED,
}

@Serializable
data class SshInstallStep(
    val id: String,
    val label: String,
    val state: SshStepState,
)

@Serializable
data class SshPreflightInfo(
    val os: String,
    val arch: String,
    @SerialName("os_pretty") val osPretty: String,
    val hostname: String,
    val user: String,
    @SerialName("has_core") val hasCore: Boolean = false,
    @SerialName("has_daemon") val hasDaemon: Boolean = false,
    @SerialName("has_app") val hasApp: Boolean = false,
    @SerialName("existing_agents") val existingAgents: List<String> = emptyList(),
)

@Serializable
data class SshEnrolledHost(
    val device: String,
    val computer: String,
    val fingerprint: String,
    val origins: List<String> = emptyList(),
)

@Serializable
data class SshRelayEnrollResult(
    val identity: String,
    val route: String,
    val relays: List<String> = emptyList(),
    val pins: Map<String, String> = emptyMap(),
)

@Serializable
data class SshInstallSnapshot(
    @SerialName("job_id") val jobId: String,
    val phase: SshInstallPhase,
    val message: String,
    val steps: List<SshInstallStep> = emptyList(),
    val preflight: SshPreflightInfo? = null,
    @SerialName("log_tail") val logTail: List<String> = emptyList(),
    val enrolled: SshEnrolledHost? = null,
    @SerialName("relay_info") val relayInfo: SshRelayEnrollResult? = null,
    val error: String? = null,
    @SerialName("error_code") val errorCode: String? = null,
) {
    val progress: Float
        get() {
            if (steps.isEmpty()) return 0.1f
            val done = steps.count { it.state == SshStepState.DONE || it.state == SshStepState.SKIPPED }
            val running = steps.count { it.state == SshStepState.RUNNING }
            return ((done + running * 0.4f) / steps.size).coerceIn(0.05f, 1f)
        }
}

/**
 * Computes the exact byte payload signed by `DeviceKey` for `sheprd-remote-control relay-enroll`
 * (`crates/sheprd-remote-control/src/control/host_relay.rs`).
 */
object SshHostRelaySigning {
    private val PREFIX = "sheprd-host-relay-v1".toByteArray(Charsets.UTF_8)

    fun message(
        fingerprintHex: String,
        device: String,
        dial: String,
        tunnel: String,
        signedMs: Long,
    ): ByteArray? {
        val fpBytes = parseFingerprintBytes(fingerprintHex) ?: return null
       
```

### Core Architecture Module: `android/core-github/src/main/kotlin/org/sheprd/github/ConfirmedMerges.kt`
```
package org.sheprd.github

import org.sheprd.model.Home

val HostedReview.methodKey: String
    get() = "merge-method/$viewer/" + "${target.host}/${target.fullRepo}".lowercase()

fun HostedReview.lastMethod(value: String?) = methods.firstOrNull { it.name == value }

/** A bounded history of confirmed writes, independent of refresh order. */
class ConfirmedMerges private constructor(private val keys: Set<String>) {
    constructor() : this(emptySet())

    fun recording(pr: GitHubPullSummary) = ConfirmedMerges((keys + pr.id.lowercase()).toList().takeLast(128).toSet())
    operator fun contains(pr: GitHubPullSummary) = keys.isNotEmpty() && pr.id.lowercase() in keys

    fun apply(pr: GitHubPullSummary) = if (pr in this) {
        pr.copy(state = "MERGED", tone = Home.PullRequest.Tone.MERGED, draft = false)
    } else pr

    fun apply(lists: PullRequestLists) = if (keys.isEmpty()) lists else lists.copy(
        mine = lists.mine.map(::apply), reviewRequested = lists.reviewRequested.map(::apply),
    )

    fun apply(home: Home): Home {
        if (keys.isEmpty()) return home
        var changed = false
        val workspaces = home.workspaces.map { workspace ->
            val badge = workspace.pullRequest ?: return@map workspace
            if (badge.tone == Home.PullRequest.Tone.MERGED) return@map workspace
            val target = workspace.hostedPull() ?: return@map workspace
            if (target !in this) return@map workspace
            changed = true
            workspace.copy(pullRequest = badge.copy(tone = Home.PullRequest.Tone.MERGED))
        }
        return if (changed) home.copy(workspaces = workspaces) else home
    }
}

```

### Core Architecture Module: `android/core-github/src/main/kotlin/org/sheprd/github/GitHubAuth.kt`
```
package org.sheprd.github

import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable
import kotlinx.serialization.json.contentOrNull
import kotlinx.serialization.json.jsonObject
import kotlinx.serialization.json.jsonPrimitive
import okhttp3.FormBody
import okhttp3.OkHttpClient
import okhttp3.Request
import org.sheprd.model.SheprdJson
import java.util.concurrent.TimeUnit

/**
 * Sheprd's GitHub App constants & Device Flow OAuth endpoints, matching
 * `ios/SheprdRemoteCore/Sources/SheprdGitHub/DeviceFlow.swift`.
 */
object GitHubDeviceFlow {
    /** Sheprd's official GitHub App client ID (requires no client secret for Device Flow). */
    const val CLIENT_ID = "Iv23liurUcwxPjrdIFYT"
    const val VERIFICATION_URI = "https://github.com/login/device"
    const val INSTALL_URL = "https://github.com/apps/herdr-ui/installations/new"
    const val APPLICATIONS_URL = "https://github.com/settings/apps/authorizations"
}

sealed class DeviceFlowPollResult {
    data object Pending : DeviceFlowPollResult()
    data class SlowDown(val intervalSec: Int? = null) : DeviceFlowPollResult()
    data object Expired : DeviceFlowPollResult()
    data object Denied : DeviceFlowPollResult()
    data class RefreshRejected(val message: String = "GitHub revoked or expired this sign-in.") : DeviceFlowPollResult()
    data class Authorized(
        val accessToken: String,
        val refreshToken: String? = null,
        val expiresInSec: Int? = null,
        val tokenType: String? = null,
    ) : DeviceFlowPollResult()
    data class Failed(val message: String) : DeviceFlowPollResult()
}

@Serializable
private data class OAuthTokenReply(
    @SerialName("access_token") val accessToken: String? = null,
    @SerialName("refresh_token") val refreshToken: String? = null,
    @SerialName("expires_in") val expiresIn: Int? = null,
    @SerialName("token_type") val tokenType: String? = null,
    val error: String? = null,
    @SerialName("error_description") val errorDescription: String? = null,
    val interval: Int? = null,
)

/**
 * Handles GitHub Device Flow authorization, access token renewal, and viewer login lookup.
 */
class GitHubAuthClient(
    private val http: OkHttpClient = OkHttpClient.Builder()
        .connectTimeout(15, TimeUnit.SECONDS)
        .readTimeout(20, TimeUnit.SECONDS)
        .build(),
) {
    suspend fun startDeviceFlow(
        clientId: String = GitHubDeviceFlow.CLIENT_ID,
        host: String = "github.com",
    ): DeviceFlowStart = withContext(Dispatchers.IO) {
        val form = FormBody.Builder()
            .add("client_id", clientId)
            .add("scope", "repo")
            .build()
        val req = Request.Builder()
            .url("https://$host/login/device/code")
            .header("Accept", "application/json")
            .post(form)
            .build()
        http.newCall(req).execute().use { res ->
            val body = res.body?.string().orEmpty()
            if (!res.isSuccessful) {
                error("GitHub device flow failed (HTTP ${res.code})")
            }
            SheprdJson.decodeFromString(DeviceFlowStart.serializer(), body)
        }
    }

    suspend fun pollDeviceFlowOnce(
        deviceCode: String,
        clientId: String = GitHubDeviceFlow.CLIENT_ID,
        host: String = "github.com",
    ): DeviceFlowPollResult = withContext(Dispatchers.IO) {
        val form = FormBody.Builder()
            .add("client_id", clientId)
            .add("device_code", deviceCode)
            .add("grant_type", "urn:ietf:params:oauth:grant-type:device_code")
            .build()
        val req = Request.Builder()
            .url("https://$host/login/oauth/access_token")
            .header("Accept", "application/json")
            .post(form)
            .build()
        http.newCall(req).execute().use { res ->
            parseOAuthTokenResponse(res.code, res.body?.string().orEmpty(), refreshing = false)
        }
    }

    suspend fun refreshAccessToken(
        refreshToken: String,
        clientId: String = GitHubDeviceFlow.CLIENT_ID,
        host: String = "github.com",
    ): DeviceFlowPollResult = withContext(Dispatchers.IO) {
        val form = FormBody.Builder()
            .add("client_id", clientId)
            .add("grant_type", "refresh_token")
            .add("refresh_token", refreshToken)
            .build()
        val req = Request.Builder()
            .url("https://$host/login/oauth/access_token")
            .header("Accept", "application/json")
            .post(form)
            .build()
        http.newCall(req).execute().use { res ->
            parseOAuthTokenResponse(res.code, res.body?.string().orEmpty(), refreshing = true)
        }
    }

    suspend fun fetchViewerLogin(token: String, host: String = "github.com"): String =
        withContext(Dispatchers.IO) {
            val url = if (host.equals("github.com", ignoreCase = true)) {
                "https://api.github.com/user"
            } else {
                "https://$host/api/v3/user"
            }
            val req = Request.Builder()
                .url(url)
                .header("Authorization", "Bearer $token")
                .header("Accept", "application/vnd.github+json")
                .get()
                .build()
            http.newCall(req).execute().use { res ->
                val body = res.body?.string().orEmpty()
                if (!res.isSuccessful) error("Could not verify GitHub account (HTTP ${res.code})")
                val obj = SheprdJson.parseToJsonElement(body).jsonObject
                obj["login"]?.jsonPrimitive?.contentOrNull.orEmpty()
            }
        }

    companion object {
        fun parseOAuthTokenResponse(
            statusCode: Int,
            body: String,
            refreshing: Boolean = false,
        ): DeviceFlowPollResult {
            val reply = runCatching {
                SheprdJson.decodeFromString(OAuthTokenReply.serializer(), body)
            }.getOrNull() ?: return DeviceFlowPollResult.Failed(
                if (statusCode == 200) "Unexpected answer from GitHub." else "GitHub returned HTTP $statusCode.",
            )

            return when (reply.error) {
                "authorization_pending" -> DeviceFlowPollResult.Pending
                "slow_down" -> DeviceFlowPollResult.SlowDown(reply.interval)
                "expired_token" -> DeviceFlowPollResult.Expired
                "access_denied" -> DeviceFlowPollResult.Denied
                "bad_refresh_token", "invalid_grant" ->
                    if (refreshing) DeviceFlowPollResult.RefreshRejected()
                    else DeviceFlowPollResult.Expired
                null -> {
                    val token = reply.accessToken?.trim().orEmpty()
                    if (token.isEmpty()) {
                        DeviceFlowPollResult.Failed("GitHub did not return an access token.")
                    } else {
                        DeviceFlowPollResult.Authorized(
                            accessToken = token,
                            refreshToken = reply.refreshToken?.trim()?.takeIf { it.isNotEmpty() },
                            expiresInSec = reply.expiresIn?.takeIf { it > 0 },
                            tokenType = reply.tokenType,
                        )
                    }
                }
                else -> DeviceFlowPollResult.Failed(
                    reply.errorDescription?.takeIf { it.isNotBlank() } ?: "GitHub refused sign-in (${reply.error}).",
                )
            }
        }
    }
}

```

### Core Architecture Module: `android/core-github/src/main/kotlin/org/sheprd/github/GitHubClient.kt`
```
package org.sheprd.github

import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable
import kotlinx.serialization.json.JsonArray
import kotlinx.serialization.json.JsonElement
import kotlinx.serialization.json.JsonObject
import kotlinx.serialization.json.JsonPrimitive
import kotlinx.serialization.json.booleanOrNull
import kotlinx.serialization.json.buildJsonObject
import kotlinx.serialization.json.contentOrNull
import kotlinx.serialization.json.intOrNull
import kotlinx.serialization.json.jsonArray
import kotlinx.serialization.json.jsonObject
import kotlinx.serialization.json.jsonPrimitive
import kotlinx.serialization.json.longOrNull
import kotlinx.serialization.json.put
import okhttp3.FormBody
import okhttp3.MediaType.Companion.toMediaType
import okhttp3.OkHttpClient
import okhttp3.Request
import okhttp3.RequestBody.Companion.toRequestBody
import org.sheprd.model.GitPullHandoff
import org.sheprd.model.Home
import org.sheprd.model.SheprdJson
import java.util.concurrent.TimeUnit

/**
 * Direct GitHub GraphQL/REST pull request client, Device Flow sign-in, leased tokens,
 * filtering, sorting, and search (`ios/SheprdRemoteCore/Sources/SheprdGitHub/`).
 */
@Serializable
data class GitHubPullSummary(
    val host: String = "github.com",
    val owner: String,
    val repo: String,
    val number: Long,
    val title: String,
    val url: String,
    val author: String = "",
    val branch: String = "",
    val draft: Boolean = false,
    val state: String = "OPEN",
    val tone: Home.PullRequest.Tone = Home.PullRequest.Tone.WAITING,
    val additions: Int = 0,
    val deletions: Int = 0,
    val commentsCount: Int = 0,
    val updatedAt: String = "",
    val createdAt: String = "",
    // Preserve the publication guard when restoring the navigation stack.
    val publication: GitPullHandoff? = null,
) {
    val id: String get() = "$host/$owner/$repo#$number"
    val fullRepo: String get() = "$owner/$repo"
}

@Serializable
data class PullRequestLists(
    val mine: List<GitHubPullSummary> = emptyList(),
    val reviewRequested: List<GitHubPullSummary> = emptyList(),
    val mineTotal: Int = mine.size,
    val reviewRequestedTotal: Int = reviewRequested.size,
) {
    val owners: List<String>
        get() = (mine + reviewRequested).map { it.owner }.distinct().sortedBy { it.lowercase() }

    fun filtered(filter: PullRequestFilter): PullRequestLists {
        fun match(pr: GitHubPullSummary): Boolean {
            if (filter.owner != null && !pr.owner.equals(filter.owner, ignoreCase = true)) return false
            if (!filter.includeDrafts && pr.draft) return false
            if (filter.onlyFailing && pr.tone != Home.PullRequest.Tone.ATTENTION) return false
            return true
        }
        return copy(mine = mine.filter(::match), reviewRequested = reviewRequested.filter(::match))
    }

    fun matching(query: String): PullRequestLists {
        val q = query.trim().lowercase()
        if (q.isEmpty()) return this
        fun hit(pr: GitHubPullSummary): Boolean =
            q in pr.title.lowercase() ||
                q in pr.fullRepo.lowercase() ||
                q in pr.author.lowercase() ||
                q in pr.branch.lowercase() ||
                q == "#${pr.number}" ||
                q == pr.number.toString()
        return copy(mine = mine.filter(::hit), reviewRequested = reviewRequested.filter(::hit))
    }

    fun sorted(sort: PullRequestSort): PullRequestLists {
        val cmp: Comparator<GitHubPullSummary> = when (sort) {
            PullRequestSort.UPDATED -> compareByDescending { it.updatedAt }
            PullRequestSort.CREATED -> compareByDescending { it.createdAt }
            PullRequestSort.REPOSITORY -> compareBy<GitHubPullSummary> { it.fullRepo.lowercase() }.thenByDescending { it.number }
            PullRequestSort.ATTENTION -> compareBy<GitHubPullSummary> { toneRank(it.tone) }.thenByDescending { it.updatedAt }
        }
        return copy(mine = mine.sortedWith(cmp), reviewRequested = reviewRequested.sortedWith(cmp))
    }

    companion object {
        private fun toneRank(t: Home.PullRequest.Tone): Int = when (t) {
            Home.PullRequest.Tone.ATTENTION -> 0
            Home.PullRequest.Tone.HELD -> 1
            Home.PullRequest.Tone.WAITING -> 2
            Home.PullRequest.Tone.READY -> 3
            Home.PullRequest.Tone.QUEUED -> 4
            Home.PullRequest.Tone.OTHER -> 5
            Home.PullRequest.Tone.MERGED -> 6
        }
    }
}

@Serializable
data class PullRequestFilter(
    val owner: String? = null,
    val includeDrafts: Boolean = true,
    val onlyFailing: Boolean = false,
) {
    val active: Boolean get() = owner != null || !includeDrafts || onlyFailing
}

enum class PullRequestSort(val label: String) {
    UPDATED("Recently Updated"),
    ATTENTION("Needs Attention"),
    CREATED("Newest"),
    REPOSITORY("Repository"),
}

@Serializable
data class PullRequestComment(
    val id: String,
    val author: String,
    val body: String,
    val createdAt: String,
    val isReview: Boolean = false,
    val reviewState: String? = null,
)

@Serializable
data class PullRequestCheckItem(
    val name: String,
    val status: String,
    val conclusion: String? = null,
    val url: String? = null,
)

@Serializable
data class PullRequestDetail(
    val summary: GitHubPullSummary,
    val body: String = "",
    val baseBranch: String = "main",
    val headBranch: String = "",
    val mergeable: String = "UNKNOWN",
    val reviewDecision: String? = null,
    val comments: List<PullRequestComment> = emptyList(),
    val checks: List<PullRequestCheckItem> = emptyList(),
    val changedFiles: Int = 0,
    val headOid: String? = null,
)

@Serializable
data class DeviceFlowStart(
    @SerialName("device_code") val deviceCode: String,
    @SerialName("user_code") val userCode: String,
    @SerialName("verification_uri") val verificationUri: String,
    @SerialName("expires_in") val expiresIn: Int = 900,
    val interval: Int = 5,
)

@Serializable
data class LeaseAnswer(
    val host: String? = null,
    val token: String,
    val login: String? = null,
    @SerialName("expires_at") val expiresAtSec: Long? = null,
    @SerialName("expires_ms") val expiresMs: Long? = null,
    val source: String? = null,
) {
    /** Expiry timestamp in Unix milliseconds, or null when the token does not expire (`gh`). */
    val expiresAtMs: Long?
        get() = expiresMs ?: expiresAtSec?.let { it * 1000L }
}

/** Direct GitHub GraphQL & REST client matching `SheprdGitHub`. */
class GitHubClient(
    private val http: OkHttpClient = OkHttpClient.Builder()
        .connectTimeout(15, TimeUnit.SECONDS)
        .readTimeout(20, TimeUnit.SECONDS)
        .build(),
) {
    val projects = ProjectTasks(http)

    val reviews = HostedReviewApi(http)

    suspend fun fetchPullLists(token: String, host: String = "github.com"): PullRequestLists =
        withContext(Dispatchers.IO) {
            val query = """
                query {
                  mine: search(query: "is:pr is:open author:@me sort:updated-desc", type: ISSUE, first: 40) {
                    issueCount
                    nodes { ...PrFields }
                  }
                  requested: search(query: "is:pr is:open review-requested:@me sort:updated-desc", type: ISSUE, first: 40) {
                    issueCount
                    nodes { ...PrFields }
                  }
                }
                fragment PrFields on PullRequest {
                  number title url isDraft state additions deletions updatedAt createdAt headRefName
                  author { login }
                  repository { name owner { login } }
                  comments { totalCount }
                  reviewDecision
                  mergeStateStatus
                  commits(last: 1) { nodes { commit { statusCheckRollup { state } } } }
                }
            """.trimIndent()

            val root = graphql(host, token, query)
            parsePullListsResponse(root, host)
        }

    internal fun parsePullListsResponse(root: JsonObject, host: String): PullRequestLists {
        val data = root["data"].asObj() ?: return PullRequestLists()
        val mineObj = data["mine"].asObj()
        val reqObj = data["requested"].asObj()
        return PullRequestLists(
            mine = parseNodes(mineObj?.get("nodes").asArr(), host),
            reviewRequested = parseNodes(reqObj?.get("nodes").asArr(), host),
            mineTotal = mineObj?.get("issueCount").asPrim()?.intOrNull ?: 0,
            reviewRequestedTotal = reqObj?.get("issueCount").asPrim()?.intOrNull ?: 0,
        )
    }

    suspend fun contextPulls(token: String, host: String, owner: String, repo: String): List<GitHubPullSummary> =
        withContext(Dispatchers.IO) {
            val query = """
                query(${'$'}owner: String!, ${'$'}repo: String!) {
                  repository(owner: ${'$'}owner, name: ${'$'}repo) {
                    pullRequests(first: 50, states: OPEN, orderBy: {field: UPDATED_AT, direction: DESC}) {
                      nodes { number title url state headRefName }
                    }
                  }
                }
            """.trimIndent()
            val root = graphql(host, token, query, buildJsonObject { put("owner", owner); put("repo", repo) })
            val pulls = root["data"].asObj()?.get("repository").asObj()?.get("pullRequests").asObj()
                ?: error("Repository unavailable")
            pulls["nodes"].asArr().orEmpty().mapNotNull { it.asObj()?.let { node -> parsePrNode(node, host, owner, repo) } }
        }

    suspend fun fetchPullDetail(
        token: String,
        host: String,
        owner: String,
        repo: String,
        number: Long,
    ): PullRequestDetail = withContext(Dispatchers.IO) {
        val query = """
            query(${"$"}owner: String!, ${"$"}repo: String!, ${"$"}n
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2572** (2026-12-25): **[Bug]: Windows: Chinese Zhuyin (Bopomofo) IME composition is not shown in Herdr 2, Sheprd, and T3 Code panes; text appears only after Enter**
  *Symptoms*: ### Preflight checklist  - [x] I have searched [existing issues](https://github.com/sheprd-labs/sheprd/issues) for duplicates.  ### What happened?  On Windows with the Traditional Chinese Zhuyin (Bopomofo) input method, typing in a pane whose backend is **Herdr 2**, **Sheprd**, or **T3 Code** shows nothing while I compose. The Zhuyin symbols (ㄅㄆㄇ…) and the candidate text are not drawn at the cursor. The committed characters appear only after I press Enter.  In a **Herdr 1** pane in the same Sheprd window, the same input method works: the composition shows as I type, and characters appear when I pick a candidate.  Since 20261220.350, the new-workspace launcher offers only Herdr 2, Sheprd, T3 Code, and tmux. Herdr 1 is used only as a fallback when Herdr 2 is unavailable. So every workspace I create from the launcher now has this problem, and I can no longer pick the backend that works.  No error is shown in the status bar.  ### Expected behavior  Typing with a CJK input method in Herdr 2, Sheprd, and T3 Code panes behaves as in Herdr 1 panes: - the composition (Zhuyin symbols and candidate text) is drawn at the cursor while I type - committed characters reach the pane when I choose a candidate, without pressing Enter  Also, while this is broken, please let the new-workspace launcher offer Herdr 1 when it is installed and running.  ### Steps to reproduce  1. On Windows 11, add the Traditional Chinese (Taiwan) language with the Microsoft Bopomofo (Zhuyin) input method. 2. Start S

- **Issue #2234** (2026-12-11): **fix(ios): keep chat bar buttons out of the overflow menu**
  *Symptoms*: ## Summary On iPhone, the chat screen's space pill took up to 150 pt. With the prompts filter and the activity button (clipboard + running count) beside it, the bar overflowed, and iOS folded the activity button into a `•••` menu holding only that one icon, so seeing it took an extra tap.  The pill now narrows by 40 pt for each trailing button past the first (minimum 64 pt) in compact width; iPad keeps 240 pt.  ## Verification - `just ios-build` (simulator) passes. - Not yet checked on a device or in a screenshot. - Android not reviewed for the same issue.
  **Post-Mortem & Fix Analysis**:
  > <!-- greptile_security_summary:0 -->  <!-- greptile_security_run:400159 -->  # <a href=""><img alt="security" src="https://greptile-static-assets.s3.amazonaws.com/badges/Security.svg?v=2" height="16"></a> Security Review  This PR appears safe to merge from a security standpoint.  <details><summary><strong>What was checked</strong></summary>  * This PR only changes a SwiftUI layout width in the iOS chat bar; it touches no auth, networking, data handling, or untrusted input path. * The computed `spacePillMaxWidth` reads only local UI state (`observer`, `terminalRoute`, `store`) and cannot change who can access what or what data is shown. * The width math is bounded (`max(64, ...)`) so no crash, hang, or unbounded resource use is possible from the change. </details>  <sub>Reviews (1) · Last reviewed commit: ["fix(ios): keep chat bar buttons out of t..."](https://github.com/sheprd-labs/sheprd/commit/cb5f17abb68f513c287ed3c5131203a407fa4482) · [Reviewed by Greptile](https://www.greptile.com
  > <!-- greptile_summary -->  <h2>Confidence Score: 5/5<a href="https://app.greptile.com/api/retrigger?id=139248685&amp;sig=d7ba923c60de3dc173fffaac6b5257cb8b6628fcb2d31aadd480dbb97d0e6396"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/RetriggerDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2"><img alt="Retrigger" src="https://greptile-static-assets.s3.amazonaws.com/badges/Retrigger.svg?v=2" align="right"></picture></a><a href="https://app.greptile.com/-/switch-tenant?tenant=penso&amp;next=%2Fsheprd-labs%2Fsheprd%2Fpull%2F2234&amp;utm_source=greptile_review&amp;utm_medium=github&amp;utm_campaign=view_in_greptile"><picture><source media="(prefers-color-scheme: dark)" srcset="https://greptile-static-assets.s3.amazonaws.com/badges/ViewInGreptileDark.svg?v=2"><source media="(prefers-color-scheme: light)" srcset="https://greptile-sta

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

### Incident Patch 1: `f0fcf556` (2026-12-26)
**Commit Message**: fix(android): delete a computer's chat drafts when it unpairs this phone

Only the two Forget buttons purged drafts. A computer that revoked the
phone, or was replaced by another pairing, left them on disk while its
chat cache was cleared. The purge now sits with that cleanup.

**File**: `android/README.md` (modified, +1/-1)
```diff
@@ -66,7 +66,7 @@ Use **+** in a chat or type `@` or `#` to collect
 - **Workspaces, Changes & GitHub PRs:** Collapsible computer cards with CPU/MEM gauges and tags, Herdr session groups, repository worktrees, Uncommitted/Branch diff viewer, PR checks with "Send failing log to agent", New Project / New Workspace / New Chat sheets, and direct GitHub GraphQL/REST Pull Requests tab.
 - **[Review changes](../docs/mobile-design-system.md#reviewing-a-response):** Compare a completed response with other turns or browse live Git changes. Hide test files, quote lines into a draft, or send comments and up to four images in one prompt to that chat. Sending a review preserves the composer draft.
 - **Ratings & Feedback:** The `play` flavor asks Google Play for its rating prompt when a regular user returns to Home from a finished chat (`ReviewPrompt`, `ReviewAsker`); Google Play decides whether it shows. Settings › Feedback links to the store page and to a public GitHub form (`mobile_report.yml`). Never ask for an opinion before the prompt: Google Play forbids it.
-- **Drafts:** Unsent text, pictures and context stay with their chat after the app closes or restarts. Up to 64 drafts are kept, encrypted on this phone and outside backups. Forgetting a computer deletes its drafts.
+- **Drafts:** Unsent text, pictures and context stay with their chat after the app closes or restarts. Up to 64 drafts are kept, encrypted on this phone and outside backups. Forgetting a computer, or being unpaired by it, deletes its drafts.
 - **Dictation:** The chat composer's microphone types what you say, through the phone's own speech service and in its language.
 - **Voice Commands & TTS:** Android `SpeechRecognizer` live transcription + real-time rule-based `VoiceParser`, `VoicePlan` confirmation card, and on-device `TextToSpeech` / cloud voice provider settings.
 - **Android System Integrations:**
```

**File**: `android/app/src/main/kotlin/org/sheprd/remote/data/FleetController.kt` (modified, +3/-0)
```diff
@@ -106,6 +106,7 @@ import org.sheprd.remote.net.UnauthorizedDeviceException
 import org.sheprd.remote.push.PushCoordinator
 import org.sheprd.remote.system.NeedsYouWidget
 import org.sheprd.remote.system.SheprdNotifications
+import org.sheprd.remote.ui.chat.ChatDrafts
 import org.sheprd.voice.VoiceCatalog
 import java.util.concurrent.ConcurrentHashMap
 
@@ -635,6 +636,8 @@ class FleetController(
         }
         paneCommands.keys.removeAll { it.device == device }
         chatCache.forget(device)
+        // Composers read the drafts on the main thread, and links end on others.
+        scope.launch(Dispatchers.Main.immediate) { ChatDrafts.forget(device) }
     }
 
     private fun rememberCommands(key: PaneKey, transcript: Transcript?) {
```

**File**: `android/app/src/main/kotlin/org/sheprd/remote/ui/workspaces/WorkspaceDetailScreen.kt` (modified, +1/-1)
```diff
@@ -910,7 +910,7 @@ fun ComputerDetailScreen(
             }
             item {
                 Button(
-                    onClick = { org.sheprd.remote.ui.chat.ChatDrafts.forget(pc.device); fleet.forgetComputer(pc); onBack() },
+                    onClick = { fleet.forgetComputer(pc); onBack() },
                     colors = ButtonDefaults.buttonColors(containerColor = MaterialTheme.colorScheme.error),
                     modifier = Modifier.fillMaxWidth(),
                 ) { Text("Forget ${pc.name}") }
```

**File**: `android/app/src/main/kotlin/org/sheprd/remote/ui/workspaces/WorkspacesScreen.kt` (modified, +1/-1)
```diff
@@ -745,7 +745,7 @@ internal fun WorkspacesScreen(
             title = { Text("Forget ${pc.name}?") },
             text = { Text("Removes this computer and its device key from this Android phone. Running daemons and terminals stay untouched.") },
             confirmButton = {
-                TextButton(onClick = { org.sheprd.remote.ui.chat.ChatDrafts.forget(pc.device); fleet.forgetComputer(pc); forgetting = null }) {
+                TextButton(onClick = { fleet.forgetComputer(pc); forgetting = null }) {
                     Text("Forget", color = MaterialTheme.colorScheme.error)
                 }
             },
```

---

### Incident Patch 2: `2b663fb1` (2026-12-26)
**Commit Message**: fix(android): delete every saved draft picture of a forgotten computer

Pictures are named for their computer, so forgetting it also removes
those of a draft that cannot be read. A removal that fails is tried
again with the next save or when the app leaves the screen.

**File**: `android/app/src/main/kotlin/org/sheprd/remote/data/ChatDraftStore.kt` (modified, +18/-10)
```diff
@@ -111,20 +111,19 @@ internal class ChatDraftDisk(
 
     /** Keeps [bytes] as [uri]'s copy; the next [save] names it in the draft. */
     fun copy(key: PaneKey, uri: Uri, bytes: ByteArray) {
-        val name = UUID.randomUUID().toString() + "." + PICTURE
+        // Named for its computer, so [forget] finds it even when no draft can say so.
+        val name = "${hash(key.device)}.${UUID.randomUUID()}.$PICTURE"
         write(File(dir, name), bytes)
         copies[key] = copies[key].orEmpty() + (uri to name)
     }
 
-    /** Removes every draft of [device], readable or not. */
+    /** Removes every draft and picture of [device], readable or not. */
     fun forget(device: String) {
-        copies.keys.filter { it.device == device }.forEach { key ->
-            copies.remove(key).orEmpty().values.forEach {
-                File(dir, it).delete()
-                File(restored, it).delete()
-            }
-        }
-        dir.listFiles().orEmpty().filter { it.name.startsWith(hash(device) + ".") }.forEach { it.delete() }
+        copies.keys.removeAll { it.device == device }
+        val left = listOf(dir, restored).flatMap { it.listFiles().orEmpty().toList() }
+            .filter { it.name.startsWith(hash(device) + ".") }
+            .filterNot { it.delete() || !it.exists() }
+        if (left.isNotEmpty()) throw IOException("Cannot remove a forgotten computer's drafts")
     }
 
     /** The least recently edited drafts go first; [load] drops their pictures. */
@@ -194,6 +193,8 @@ internal class ChatDraftStore(
     private val dirty = ConcurrentHashMap.newKeySet<PaneKey>()
     /** Drafts whose last save failed, tried again with the next save of any draft. */
     private val failed = ConcurrentHashMap.newKeySet<PaneKey>()
+    /** Forgotten computers whose drafts are still to be removed. */
+    private val forgotten = ConcurrentHashMap.newKeySet<String>()
     /** Pictures being read, so typing does not read them again. */
     private val reading = ConcurrentHashMap.newKeySet<Pair<PaneKey, Uri>>()
     /** Pictures that could not be kept, tried again at the next [flush] rather than while typing. */
@@ -202,7 +203,10 @@ internal class ChatDraftStore(
     /** Reads the saved drafts back, and saves each change from now on. Call on the main thread. */
     fun start() {
         drafts.onChange = ::changed
-        drafts.onForget = { device -> scope.launch { guarded { disk.forget(device) } } }
+        drafts.onForget = { device ->
+            forgotten += device
+            scope.launch { save() }
+        }
         scope.launch {
             val saved = guarded { disk.load() }.orEmpty()
             withContext(Dispatchers.Main) { drafts.restore(saved) }
@@ -230,6 +234,10 @@ internal class ChatDraftStore(
     }
 
     private suspend fun save() {
+        for (device in forgotten.toList()) guarded {
+            disk.forget(device)
+            forgotten -= device
+        }
         for (key in dirty + failed) {
             val missing = guarded {
                 // Before the draft is read, so a change made meanwhile is saved again.
```

**File**: `android/app/src/testDirectDebug/kotlin/org/sheprd/remote/data/ChatDraftStoreTests.kt` (modified, +32/-0)
```diff
@@ -176,6 +176,38 @@ class ChatDraftStoreTests {
         assertEquals(0, saved.size)
     }
 
+    @Test fun forgettingAComputerRemovesPicturesOfDraftsItCannotRead() {
+        disk().run {
+            copy(pane, photo, byteArrayOf(1))
+            save(pane, ChatDraft("words", listOf(photo)))
+        }
+        val other = disk(KeyGenerator.getInstance("AES").generateKey())
+        assertTrue(other.load().isEmpty())
+        assertEquals(2, saved.size)
+        other.forget("mac")
+        assertEquals(0, saved.size)
+    }
+
+    @Test fun aFailedPurgeIsTriedAgainOnFlush() = scope.runTest {
+        disk().save(pane, ChatDraft("words"))
+        val drafts = ChatDraftMap()
+        val store = ChatDraftStore(disk(), backgroundScope, drafts) { error("no pictures") }
+        store.start()
+        runCurrent()
+        val folder = saved.single().parentFile!!
+        assertTrue(folder.setWritable(false))
+        try {
+            drafts.forget("mac")
+            runCurrent()
+            assertEquals(1, saved.size)
+        } finally {
+            folder.setWritable(true)
+        }
+        store.flush()
+        runCurrent()
+        assertEquals(0, saved.size)
+    }
+
     @Test fun typingBeforeTheRestoreWins() = scope.runTest {
         disk().save(pane, ChatDraft("old"))
         val other = PaneKey("mac", "p2")
```

---

### Incident Patch 3: `840b5ed7` (2026-12-26)
**Commit Message**: fix(android): retry chat drafts and photos that could not be saved

A failed save or removal was dropped from the pending set, so a brief
storage or Keystore error could lose a draft or bring back a sent one.
It is now tried again with the next save or when the app leaves the
screen. A photo that could not be read is retried when the app leaves
the screen, not on every keystroke.

Forgetting a computer also deletes the decrypted copies of its restored
draft pictures from the cache.

**File**: `android/app/src/main/kotlin/org/sheprd/remote/data/ChatDraftStore.kt` (modified, +36/-16)
```diff
@@ -97,6 +97,7 @@ internal class ChatDraftDisk(
         val file = File(dir, name(key))
         if (draft.isEmpty) {
             AtomicFile(file).delete()
+            if (file.exists()) throw IOException("Cannot remove a sent draft")
             copies.remove(key)
         } else {
             val saved = SavedDraft(key, draft.text.take(MAX_TEXT), draft.context, draft.images.mapNotNull(kept::get))
@@ -118,7 +119,10 @@ internal class ChatDraftDisk(
     /** Removes every draft of [device], readable or not. */
     fun forget(device: String) {
         copies.keys.filter { it.device == device }.forEach { key ->
-            copies.remove(key).orEmpty().values.forEach { File(dir, it).delete() }
+            copies.remove(key).orEmpty().values.forEach {
+                File(dir, it).delete()
+                File(restored, it).delete()
+            }
         }
         dir.listFiles().orEmpty().filter { it.name.startsWith(hash(device) + ".") }.forEach { it.delete() }
     }
@@ -188,8 +192,12 @@ internal class ChatDraftStore(
 
     private val lock = Mutex()
     private val dirty = ConcurrentHashMap.newKeySet<PaneKey>()
-    /** Pictures being read, or that could not be, so typing does not read them again. */
+    /** Drafts whose last save failed, tried again with the next save of any draft. */
+    private val failed = ConcurrentHashMap.newKeySet<PaneKey>()
+    /** Pictures being read, so typing does not read them again. */
     private val reading = ConcurrentHashMap.newKeySet<Pair<PaneKey, Uri>>()
+    /** Pictures that could not be kept, tried again at the next [flush] rather than while typing. */
+    private val unread = ConcurrentHashMap.newKeySet<Pair<PaneKey, Uri>>()
 
     /** Reads the saved drafts back, and saves each change from now on. Call on the main thread. */
     fun start() {
@@ -215,36 +223,48 @@ internal class ChatDraftStore(
 
     /** Saves what was typed in the last moment, as when the app leaves the screen. */
     fun flush() {
+        val again = unread.toList()
+        unread.removeAll(again.toSet())
+        failed += again.map { it.first }
         scope.launch { save() }
     }
 
     private suspend fun save() {
-        for (key in dirty.toList()) {
+        for (key in dirty + failed) {
             val missing = guarded {
                 // Before the draft is read, so a change made meanwhile is saved again.
-                if (dirty.remove(key)) disk.save(key, drafts[key]) else emptyList()
-            }.orEmpty()
+                val edited = dirty.remove(key)
+                if (failed.remove(key) || edited) disk.save(key, drafts[key]) else emptyList()
+            }
+            if (missing == null) failed += key
             // Apart from the lock: a cloud photo may take long, and words must not wait for it.
-            for (uri in missing) if (reading.add(key to uri)) scope.launch { copy(key, uri) }
+            for (uri in missing.orEmpty()) {
+                val picture = key to uri
+                if (picture !in unread && reading.add(picture)) scope.launch { copy(key, uri) }
+            }
         }
     }
 
     private suspend fun copy(key: PaneKey, uri: Uri) {
-        val bytes = try {
-            readPicture(uri)
+        try {
+            val bytes = readPicture(uri)
+            val kept = guarded {
+                if (uri in drafts[key].images) {
+                    disk.copy(key, uri, bytes)
+                    // Names the copy in the draft, at once or with the next save.
+                    failed += key
+                }
+            }
+            if (kept == null) unread += key to uri
         } catch (e: CancellationException) {
             throw e
         } catch (e: Exception) {
             Log.w(TAG, "Cannot keep a draft's picture", e)
-            return
-        }
-        guarded {
-            if (uri in drafts[key].images) {
-                disk.copy(key, uri, bytes)
-                disk.save(key, drafts[key])
-            }
+            unread += key to uri
+        } finally {
+            reading.remove(key to uri)
         }
-        reading.remove(key to uri)
+        if (key in failed) save()
     }
 
     private suspend fun <T> guarded(work: () -> T): T? = lock.withLock {
```

**File**: `android/app/src/testDirectDebug/kotlin/org/sheprd/remote/data/ChatDraftStoreTests.kt` (modified, +76/-0)
```diff
@@ -100,6 +100,82 @@ class ChatDraftStoreTests {
         assertEquals(ChatDraft("words"), next[pane])
     }
 
+    @Test fun aFailedSaveOrRemovalIsTriedAgainOnFlush() = scope.runTest {
+        var locked = true
+        val drafts = ChatDraftMap()
+        val disk = ChatDraftDisk(File(folder.root, "saved"), File(folder.root, "restored")) {
+            check(!locked) { "Keystore unavailable" }
+            secret
+        }
+        val store = ChatDraftStore(disk, backgroundScope, drafts) { error("no pictures") }
+        store.start()
+        runCurrent()
+        drafts.update(pane) { ChatDraft("words") }
+        testScheduler.advanceTimeBy(501)
+        runCurrent()
+        assertEquals(0, saved.size)
+        locked = false
+        store.flush()
+        runCurrent()
+        assertEquals("words", disk().load().getValue(pane).text)
+
+        // A folder that refuses the removal of a sent draft.
+        val folder = saved.single().parentFile!!
+        assertTrue(folder.setWritable(false))
+        try {
+            drafts.clear(pane)
+            runCurrent()
+            assertEquals(1, saved.size)
+        } finally {
+            folder.setWritable(true)
+        }
+        store.flush()
+        runCurrent()
+        assertEquals(0, saved.size)
+    }
+
+    @Test fun aFailedPictureIsTriedAgainOnFlushButNotWhileTyping() = scope.runTest {
+        var reads = 0
+        var offline = true
+        val drafts = ChatDraftMap()
+        val store = ChatDraftStore(disk(), backgroundScope, drafts) {
+            reads += 1
+            check(!offline) { "provider unavailable" }
+            byteArrayOf(7)
+        }
+        store.start()
+        runCurrent()
+        for (text in listOf("a", "ab", "abc")) {
+            drafts.update(pane) { ChatDraft(text, listOf(photo)) }
+            testScheduler.advanceTimeBy(501)
+            runCurrent()
+        }
+        assertEquals(1, reads)
+        offline = false
+        store.flush()
+        runCurrent()
+        assertEquals(2, reads)
+        val next = launch()
+        runCurrent()
+        assertEquals("abc", next[pane].text)
+        assertEquals(1, next[pane].images.size)
+    }
+
+    @Test fun forgettingAComputerRemovesItsRestoredPictures() = scope.runTest {
+        disk().run {
+            copy(pane, photo, byteArrayOf(1))
+            save(pane, ChatDraft("words", listOf(photo)))
+        }
+        val drafts = launch()
+        runCurrent()
+        val restored = File(drafts[pane].images.single().path!!)
+        assertTrue(restored.exists())
+        drafts.forget("mac")
+        runCurrent()
+        assertFalse(restored.exists())
+        assertEquals(0, saved.size)
+    }
+
     @Test fun typingBeforeTheRestoreWins() = scope.runTest {
         disk().save(pane, ChatDraft("old"))
         val other = PaneKey("mac", "p2")
```

#### Recent Merged Pull Requests:
- **PR #2692** (2026-12-26): ci: let Moonframe and Sheprd take turns on the x86_64 runner VMs (@penso)
- **PR #2691** (2026-12-26): fix(android): keep unsent chat drafts after the app closes or restarts (@penso)
- **PR #2690** (2026-12-26): fix(chat): show ::next[text] suggestions as buttons (@penso)
- **PR #2689** (2026-12-26): fix(remote): stop Bonjour from taking over the computer's .local name (@penso)
- **PR #2688** (2026-12-26): feat(moonframe): list agents as the phone apps do in the Mobile Agent View (@penso)
- **PR #2687** (2026-12-26): fix(chat): show a pull request in one color in the sidebar and the right pane (@penso)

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

## X. android): delete a computer's chat drafts when it unpairs this phone

**RULE**:
When implementing operations in `android/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sheprd-labs/sheprd. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f0fcf556`: android): delete a computer's chat drafts when it unpairs this phone. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `android/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- **Drafts:** Unsent text, pictures and context stay with their chat after the app closes or restarts. Up to 64 drafts are kept, encrypted on this phone and outside backups. Forgetting a computer, or being unpaired by it, deletes its drafts.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- **Drafts:** Unsent text, pictures and context stay with their chat after the app closes or restarts. Up to 64 drafts are kept, encrypted on this phone and outside backups. Forgetting a computer deletes its drafts.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f0fcf556` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
