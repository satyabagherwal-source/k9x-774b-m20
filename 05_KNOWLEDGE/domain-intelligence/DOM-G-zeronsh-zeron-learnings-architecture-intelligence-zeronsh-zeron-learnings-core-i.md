# Domain G — Architecture Intelligence: Architecture Intelligence: zeronsh-zeron-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zeronsh-zeron-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T11:33:54.368Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zeronsh-zeron-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeronsh-zeron-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T11:33:54.368Z`  
> **Learning ID**: `LEARN-EVO-zeronsh-zeron-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), E (Creative Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zeronsh-zeron-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zeronsh-zeron-learnings.md`  
> **Source**: github ([https://github.com/zeronsh/zeron](https://github.com/zeronsh/zeron))  
> **Source Version**: `ce699da6`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T11:33:41.422Z  
> **Learning ID**: `learn-github-zeronsh-zeron`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): zeronsh/zeron

> **Canonical Artifact**: `07_PROJECT_LEARNING/zeronsh-zeron-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/zeronsh/zeron](https://github.com/zeronsh/zeron))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-09T11:33:41.416Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zeronsh/zeron`
- **Description**: A native control plane for Claude Code, Codex, Cursor, Devin and other coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3899 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/android/app/src/main/java/sh/zeron/android/core/AppModel.kt`
```
package sh.zeron.android.core

import android.app.Application
import android.net.ConnectivityManager
import android.net.Network
import android.net.NetworkCapabilities
import android.os.Build
import android.os.Handler
import android.os.Looper
import android.os.SystemClock
import android.provider.Settings
import android.util.Log
import kotlinx.coroutines.CompletableDeferred
import sh.zeron.android.design.Appearance
import sh.zeron.android.design.ThemeMode
import kotlinx.coroutines.MainScope
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.withTimeoutOrNull
import uniffi.zeron_core.ConnectivityState
import uniffi.zeron_core.ProjectView
import uniffi.zeron_core.SendState
import kotlinx.coroutines.flow.MutableSharedFlow
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharedFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch
import uniffi.zeron_core.AuthCallback
import uniffi.zeron_core.AuthOrg
import uniffi.zeron_core.ChatConfig
import uniffi.zeron_core.ClientEvent
import uniffi.zeron_core.ClientListener
import uniffi.zeron_core.Connectivity
import uniffi.zeron_core.CoreClient
import uniffi.zeron_core.CoreConfig
import uniffi.zeron_core.Credentials
import uniffi.zeron_core.DemoFixture
import uniffi.zeron_core.DemoOptions
import uniffi.zeron_core.NewSession
import uniffi.zeron_core.SandboxLevel
import uniffi.zeron_core.SendRequest
import uniffi.zeron_core.BusyPolicy
import uniffi.zeron_core.SessionRow
import uniffi.zeron_core.SessionTarget
import uniffi.zeron_core.StreamSpeed
import uniffi.zeron_core.TranscriptScale
import uniffi.zeron_core.WorkspaceSnapshot
import uniffi.zeron_core.WorktreeSpec
import uniffi.zeron_core.authExchangeCode
import uniffi.zeron_core.authListOrgs
import uniffi.zeron_core.authProductionEdgeUrl
import uniffi.zeron_core.authRefresh
import uniffi.zeron_core.parseAuthCallback
import uniffi.zeron_core.workosAuthorizeUrl
import java.io.File
import java.util.UUID

data class LaunchOptions(
    val demo: Boolean = false,
    val fast: Boolean = false,
    val longReply: Boolean = false,
    val big: Boolean = false,
    val huge: Boolean = false,
    val noProjects: Boolean = false,
    val signedOut: Boolean = false,
    val route: String? = null,
    val companion: String? = null,
    val terminalDemo: Boolean = false,
    val cloud: Boolean = false,
    val wallpaper: String? = null,
    val wallpaperEffect: String? = null,
    val voicePreview: Boolean = false,
    val voiceStage: Boolean = false,
    val remoteVoice: Boolean = false,
    val voiceSelfTest: Boolean = false,
    val dev: Pair<String, String>? = null,
    val edge: String? = null,
    val noRelayLayer: Boolean = false,
    val sendOnOpen: String? = null,
)

class AppModel(private val app: Application) {
    private val scope = MainScope()
    private val main = Handler(Looper.getMainLooper())
    val credentials = CredentialStore(app)
    val wallpaper = WallpaperStore(app)

    val voice: sh.zeron.android.voice.VoiceController by lazy {
        sh.zeron.android.voice.VoiceController(app, client, workspace)
    }

    private val _client = MutableStateFlow<CoreClient?>(null)
    val client: StateFlow<CoreClient?> = _client.asStateFlow()

    private val _workspace = MutableStateFlow<WorkspaceSnapshot?>(null)
    val workspace: StateFlow<WorkspaceSnapshot?> = _workspace.asStateFlow()

    private val _connectivity = MutableStateFlow<Connectivity?>(null)
    val connectivity: StateFlow<Connectivity?> = _connectivity.asStateFlow()

    private val _sessionEvents = MutableSharedFlow<String>(extraBufferCapacity = 256)
    val sessionEvents: SharedFlow<String> = _sessionEvents

    val orgChoice = MutableStateFlow<Pair<List<AuthOrg>, CompletableDeferred<AuthOrg?>>?>(null)
    val signInError = MutableStateFlow<String?>(null)

    val toasts = MutableSharedFlow<Toast>(extraBufferCapacity = 8)

    fun toast(message: String, action: String? = null, run: (() -> Unit)? = null) {
        toasts.tryEmit(Toast(message, action, run))
    }

    private val settings = app.getSharedPreferences("settings", 0)
    private val _appearance = MutableStateFlow(
        Appearance(
            runCatching { ThemeMode.valueOf(settings.getString("theme", "System")!!) }.getOrDefault(ThemeMode.System),
            settings.getBoolean("dynamicColor", false),
        ),
    )
    val appearance: StateFlow<Appearance> = _appearance.asStateFlow()

    fun setAppearance(value: Appearance) {
        _appearance.value = value
        settings.edit().putString("theme", value.mode.name).putBoolean("dynamicColor", value.dynamicColor).apply()
    }

    private val _groupByProject = MutableStateFlow(settings.getBoolean("groupByProject", false))
    val groupByProject: StateFlow<Boolean> = _groupByProject.asStateFlow()

    fun setGroupByProject(on: Boolean) {
        _groupByProject.value = on
        settings.edit().putBoolean("groupByProject", on).apply()
    }

    private val _collapsed = MutableStateFlow(settings.getStringSet("collapsedGroups", emptySet())!!.toSet())
    val collapsed: StateFlow<Set<String>> = _collapsed.asStateFlow()

    fun setGroupCollapsed(id: String, collapsed: Boolean) {
        _collapsed.value = if (collapsed) _collapsed.value + id else _collapsed.value - id
        settings.edit().putStringSet("collapsedGroups", _collapsed.value).apply()
    }

    val drafts = Drafts(app)

    private val persistsNewSession get() = !launch.demo
    private var volatileNewSessionText = ""

    var newSessionText: String
        get() = if (persistsNewSession) drafts.load(Drafts.NEW_SESSION) else volatileNewSessionText
        set(value) {
            if (persistsNewSession) drafts.save(Drafts.NEW_SESSION, value) else volatileNewSessionText = value
        }

    var newSessionImages: List<sh.zeron.android.ui.StagedImage> = emptyList()

    var lastDraft: NewSessionDraft = storedDraft()
        set(value) {
            field = value
            if (persistsNewSession) {
                settings.edit()
                    .putString("draft.project", value.projectId)
                    .putString("draft.host", value.hostId)
                    .putString("draft.harness", value.harness)
                    .putString("draft.model", value.model)
                    .putString("draft.effort", value.effort)
                    .putBoolean("draft.cloud", value.cloud)
                    .apply()
            }
        }

    private fun storedDraft() = NewSessionDraft(
        projectId = settings.getString("draft.project", null),
        hostId = settings.getString("draft.host", null),
        harness = settings.getString("draft.harness", null) ?: "claude-code",
        model = settings.getString("draft.model", null),
        effort = settings.getString("draft.effort", null),
        cloud = settings.getBoolean("draft.cloud", false),
    )

    var launch = LaunchOptions()
        private set

    val isDemo: Boolean get() = _client.value?.isDemo() == true
    private var refreshScheduled = false
    private var authState: String?
        get() = settings.getString("authState", null)
        set(value) = settings.edit().putString("authState", value).apply()

    private val listener = object : ClientListener {
        override fun onEvent(event: ClientEvent) {
            main.post { handle(event) }
        }
    }

    fun boot(options: LaunchOptions) {
        launch = options
        if (_client.value != null) return
        if (options.signedOut) credentials.clear()
        if (options.demo) lastDraft = NewSessionDraft()
        watchNetwork()
        options.wallpaper?.let { path ->
            if (path == "none") wallpaper.remove() else scope.launch { wallpaper.set(File(path)) }
        }
        options.wallpaperEffect?.let { name ->
            WallpaperStore.effects.firstOrNull { it.name.equals(name, ignoreCase = true) }?.let(wallpaper::setEffect)
        }
        if (options.remoteVoice) voice.forced = true
        if (options.voicePreview && voice.preview() && options.voiceStage) voice.requestStage()
        if (options.voiceSelfTest) voice.selfTest()
        val stored = credentials.stored()
        when {
            options.dev != null -> start(Credentials.Dev(options.dev.first, options.dev.second))
            options.demo || options.route != null && stored == null -> start(Credentials.Demo(demoOptions()))
            stored != null -> start(stored)
        }
        scope.launch {
            while (true) {
                delay(30_000)
                if (inForeground) refreshWorkspace()
            }
        }
    }

    fun demoOptions() = DemoOptions(
        fixture = if (launch.noProjects) DemoFixture.NO_PROJECTS else DemoFixture.STANDARD,
        transcriptScale = when {
            launch.huge -> TranscriptScale.Huge
            launch.big -> TranscriptScale.Big
            else -> TranscriptScale.Normal
        },
        streamSpeed = if (launch.fast) StreamSpeed.FAST else StreamSpeed.REALISTIC,
        longReply = launch.longReply,
    )

    private val coreDir get() = File(app.filesDir, "core")

    private fun claimCoreDir(credentials: Credentials) {
        val owner = when (credentials) {
            is Credentials.WorkOs -> "${credentials.userId}/${credentials.orgId}"
            is Credentials.Dev -> "${credentials.userId}/${credentials.orgId}"
            is Credentials.Demo -> return
        }
        val marker = File(coreDir, ".owner")
        if (runCatching { marker.readText() }.getOrNull() != owner) coreDir.deleteRecursively()
        coreDir.mkdirs()
        marker.writeText(owner)
    }

    private fun start(credentials: Credentials): Boolean {
        val demo = credentials is Credentials.Demo
        val dir = if (demo) File(app.filesDir, "demo") else coreDir
        if (!demo) claimCoreDir(credentials)
        dir.mkdirs()
    
```

### Core Architecture Module: `apps/android/app/src/main/java/sh/zeron/android/core/Cloud.kt`
```
package sh.zeron.android.core

import android.content.Context
import android.net.Uri
import androidx.browser.customtabs.CustomTabsIntent
import androidx.compose.runtime.Stable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Job
import kotlinx.coroutines.async
import kotlinx.coroutines.awaitAll
import kotlinx.coroutines.coroutineScope
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableSharedFlow
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.launch
import kotlinx.coroutines.withTimeoutOrNull
import uniffi.zeron_core.BillingInfo
import uniffi.zeron_core.CloudAccountInfo
import uniffi.zeron_core.CloudInfo
import uniffi.zeron_core.CloudSessionInfo
import uniffi.zeron_core.CloudUsageInfo
import uniffi.zeron_core.CoreClient
import uniffi.zeron_core.CoreException
import uniffi.zeron_core.GithubRepoInfo
import uniffi.zeron_core.VaultInfo
import java.text.NumberFormat
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale
import kotlin.coroutines.cancellation.CancellationException
import kotlin.math.floor

@Stable
class CloudStore(private val scope: CoroutineScope, private val client: () -> CoreClient?, private val workspaceChanged: () -> Unit) {
    data class Agent(
        val harness: String,
        val name: String,
        val login: String,
        val key: String,
        val signInTitle: String,
        val keyName: String,
    )

    data class Problem(val title: String, val detail: String, val billing: Boolean)

    var info by mutableStateOf<CloudInfo?>(null); private set
    var vault by mutableStateOf<VaultInfo?>(null); private set
    var repos by mutableStateOf<List<GithubRepoInfo>?>(null); private set
    var accounts by mutableStateOf<Map<String, List<CloudAccountInfo>>>(emptyMap()); private set
    var usage by mutableStateOf<Map<String, CloudUsageInfo>>(emptyMap()); private set
    var usageErrors by mutableStateOf<Map<String, String>>(emptyMap()); private set
    var billing by mutableStateOf<BillingInfo?>(null); private set
    var billingError by mutableStateOf<String?>(null); private set
    var sessions by mutableStateOf<List<CloudSessionInfo>>(emptyList()); private set
    var loading by mutableStateOf(false); private set
    var error by mutableStateOf<String?>(null); private set

    val available: Boolean get() = info?.available == true
    val credits: Double? get() = billing?.creditsTotal ?: info?.credits

    val outOfCredits: Boolean get() = (info?.credits ?: billing?.creditsTotal)?.let { it <= 0 } == true

    val problem: Problem?
        get() {
            val i = info ?: return null
            if (!i.available) return null
            if (i.state == "error") return Problem("Cloud ran into a problem", i.error ?: "Something went wrong with Cloud.", billing = false)
            if (outOfCredits) return Problem("Out of credits", "Cloud sessions can't start or wake until you add credits.", billing = true)
            return null
        }

    fun sessionError(chatId: String, device: String?): String? {
        val s = sessions.firstOrNull { it.chatId == chatId } ?: sessions.firstOrNull { it.deviceId == device } ?: return null
        return if (s.state == "error") s.error ?: "Its machine failed to start." else null
    }

    val githubAccount: String? get() = vault?.connections?.firstOrNull { it.provider == "github" && !it.needsReconnect }?.account
    val githubConnected: Boolean get() = vault?.connections?.any { it.provider == "github" && !it.needsReconnect } == true

    fun activeAccount(agent: Agent): CloudAccountInfo? =
        accounts[agent.login]?.firstOrNull { it.active } ?: accounts[agent.key]?.firstOrNull { it.active }

    fun hasAccount(agent: Agent): Boolean =
        !accounts[agent.login].isNullOrEmpty() || !accounts[agent.key].isNullOrEmpty() ||
            vault?.connections?.any { (it.provider == agent.login || it.provider == agent.key) && it.accounts > 0u } == true

    fun reaches(repo: String?): Boolean {
        if (!available || repo == null) return false
        return repos?.any { it.fullName.equals(repo, ignoreCase = true) } == true
    }

    private var refreshJob: Job? = null
    private var retryDelayMs = 30_000L
    private var sessionsReadAt = 0L

    fun refresh() {
        val c = client() ?: return
        if (refreshJob?.isActive == true) return
        loading = true
        refreshJob = scope.launch {
            try {
                var status = c.cloudStatus()
                if (status.available && status.state == "off") status = runCatching { c.cloudEnable() }.getOrDefault(status)
                if (client() !== c) return@launch
                info = status
                error = null
                if (!status.available) return@launch
                coroutineScope {
                    val v = async { runCatching { c.vaultStatus() }.getOrNull() }
                    val r = async { runCatching { c.githubRepos(null) }.getOrNull() }
                    val b = async { runCatching { c.billingStatus() }.getOrNull() }
                    val lists = readAccounts(c)
                    if (client() !== c) return@coroutineScope
                    vault = v.await()
                    repos = r.await() ?: emptyList()
                    billing = b.await()
                    accounts = lists
                }
                retryDelayMs = 30_000L
                refreshUsage()
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                if (client() !== c) return@launch
                error = message(e)
                val wait = retryDelayMs
                retryDelayMs = minOf(wait * 2, 300_000L)
                scope.launch {
                    delay(wait)
                    if (client() === c && (info == null || error != null)) refresh()
                }
            } finally {
                if (client() === c) loading = false
            }
        }
    }

    private suspend fun readAccounts(c: CoreClient): Map<String, List<CloudAccountInfo>> = coroutineScope {
        agents.flatMap { listOf(it.login, it.key) }
            .map { provider -> async { provider to (runCatching { c.vaultAccounts(provider) }.getOrNull() ?: emptyList()) } }
            .awaitAll()
            .toMap()
    }

    fun refreshSessions() {
        val c = client() ?: return
        if (!available && info != null) return
        val now = System.currentTimeMillis()
        if (now - sessionsReadAt < 8_000) return
        sessionsReadAt = now
        scope.launch {
            val list = runCatching { c.cloudSessions() }.getOrNull()
            val status = runCatching { c.cloudStatus() }.getOrNull()
            if (client() !== c) return@launch
            list?.let { sessions = it }
            status?.let { info = it }
        }
    }

    fun refreshAccounts() {
        val c = client() ?: return
        scope.launch {
            val lists = readAccounts(c)
            val v = runCatching { c.vaultStatus() }.getOrNull()
            if (client() !== c) return@launch
            accounts = lists
            v?.let { vault = it }
            refreshUsage()
        }
    }

    fun refreshUsage() {
        val c = client() ?: return
        val logins = agents.flatMap { agent -> accounts[agent.login].orEmpty().map { agent.login to it.slot } }
        scope.launch {
            val results = logins.map { (provider, slot) ->
                async { "$provider:$slot" to runCatching { c.vaultUsage(provider, slot) } }
            }.awaitAll()
            if (client() !== c) return@launch
            val u = usage.toMutableMap()
            val errors = usageErrors.toMutableMap()
            for ((key, result) in results) {
                result.onSuccess { u[key] = it; errors.remove(key) }.onFailure { errors[key] = message(it) }
            }
            usage = u
            usageErrors = errors
        }
    }

    suspend fun refreshGitHub() {
        val c = client() ?: return
        val v = runCatching { c.vaultStatus() }.getOrNull()
        val r = runCatching { c.githubRepos(null) }.getOrNull()
        if (client() !== c) return
        v?.let { vault = it }
        r?.let { repos = it }
    }

    suspend fun refreshBilling() {
        val c = client() ?: return
        val read = runCatching { c.billingStatus() }
        val status = runCatching { c.cloudStatus() }.getOrNull()
        if (client() !== c) return
        read.onSuccess { billing = it; billingError = null }.onFailure { billingError = message(it) }
        status?.let { info = it }
    }

    fun reset() {
        refreshJob?.cancel()
        refreshJob = null
        info = null
        vault = null
        repos = null
        accounts = emptyMap()
        usage = emptyMap()
        usageErrors = emptyMap()
        billing = null
        billingError = null
        retryDelayMs = 30_000L
        sessions = emptyList()
        sessionsReadAt = 0L
        error = null
        loading = false
    }

    suspend fun activate(account: CloudAccountInfo, provider: String) {
        val c = client() ?: return
        accounts = accounts + (provider to c.vaultActivate(provider, account.slot))
    }

    suspend fun remove(account: CloudAccountInfo, provider: String) {
        val c = client() ?: return
        accounts = accounts + (provider to c.vaultForget(provider, account.slot))
        refreshAccounts()
    }

    suspend fun saveKey(key: String, agent: Agent) {
        val c = client() ?: return
        c.vaultPutApiKey(agent.key, key)
        refreshAccounts()
    }

    suspend fun createProject(repo: String): String {
        val c = client() ?: throw CoreException.Closed()
        return c.createCloudProject(repo).also { workspaceChanged() }
    }

    companion object {
        val agents = listOf(
            
```

### Core Architecture Module: `apps/android/app/src/main/java/sh/zeron/android/core/CredentialStore.kt`
```
package sh.zeron.android.core

import android.content.Context
import android.security.keystore.KeyGenParameterSpec
import android.security.keystore.KeyProperties
import android.util.Base64
import java.security.KeyStore
import javax.crypto.Cipher
import javax.crypto.KeyGenerator
import javax.crypto.SecretKey
import javax.crypto.spec.GCMParameterSpec
import org.json.JSONObject
import uniffi.zeron_core.AuthTokens
import uniffi.zeron_core.Credentials

class CredentialStore(context: Context) {
    private val prefs = context.getSharedPreferences("credentials", Context.MODE_PRIVATE)

    private fun key(): SecretKey {
        val store = KeyStore.getInstance("AndroidKeyStore").apply { load(null) }
        (store.getKey(KEY_ALIAS, null) as? SecretKey)?.let { return it }
        val generator = KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
        generator.init(
            KeyGenParameterSpec.Builder(KEY_ALIAS, KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT)
                .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
                .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
                .build(),
        )
        return generator.generateKey()
    }

    private fun seal(plain: String): String {
        val cipher = Cipher.getInstance(TRANSFORMATION).apply { init(Cipher.ENCRYPT_MODE, key()) }
        val sealed = cipher.iv + cipher.doFinal(plain.toByteArray())
        return Base64.encodeToString(sealed, Base64.NO_WRAP)
    }

    private fun open(sealed: String): String? = runCatching {
        val bytes = Base64.decode(sealed, Base64.NO_WRAP)
        val cipher = Cipher.getInstance(TRANSFORMATION)
        cipher.init(Cipher.DECRYPT_MODE, key(), GCMParameterSpec(128, bytes, 0, 12))
        String(cipher.doFinal(bytes, 12, bytes.size - 12))
    }.getOrNull()

    private fun storedJson(): String? {
        prefs.getString("sealed", null)?.let { return open(it) }
        val legacy = prefs.getString("credentials", null) ?: return null
        prefs.edit().putString("sealed", seal(legacy)).remove("credentials").apply()
        return legacy
    }

    fun stored(): Credentials? {
        val json = storedJson()?.let { runCatching { JSONObject(it) }.getOrNull() } ?: return null
        return when (json.optString("kind")) {
            "workos" -> Credentials.WorkOs(
                json.getString("userId"),
                json.getString("orgId"),
                AuthTokens(json.getString("access"), json.getString("refresh")),
            )
            "dev" -> Credentials.Dev(json.getString("userId"), json.getString("orgId"))
            else -> null
        }
    }

    fun store(credentials: Credentials) {
        val json = when (credentials) {
            is Credentials.WorkOs -> JSONObject()
                .put("kind", "workos")
                .put("userId", credentials.userId)
                .put("orgId", credentials.orgId)
                .put("access", credentials.tokens.accessToken)
                .put("refresh", credentials.tokens.refreshToken)
            is Credentials.Dev -> JSONObject().put("kind", "dev").put("userId", credentials.userId).put("orgId", credentials.orgId)
            is Credentials.Demo -> return
        }
        prefs.edit().putString("sealed", seal(json.toString())).remove("credentials").apply()
    }

    fun updateTokens(tokens: AuthTokens) {
        val current = stored() as? Credentials.WorkOs ?: return
        store(Credentials.WorkOs(current.userId, current.orgId, tokens))
    }

    fun clear() {
        prefs.edit().clear().apply()
    }

    data class Profile(val name: String? = null, val email: String? = null, val orgName: String? = null)

    var profile: Profile
        get() = Profile(prefs.getString("name", null), prefs.getString("email", null), prefs.getString("orgName", null))
        set(value) {
            prefs.edit().putString("name", value.name).putString("email", value.email).putString("orgName", value.orgName).apply()
        }

    private companion object {
        const val KEY_ALIAS = "zeron-credentials"
        const val TRANSFORMATION = "AES/GCM/NoPadding"
    }
}

```

### Core Architecture Module: `apps/android/app/src/main/java/sh/zeron/android/core/DeliveryService.kt`
```
package sh.zeron.android.core

import android.app.Notification
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.Service
import android.content.Context
import android.content.Intent
import android.content.pm.ServiceInfo
import android.os.Build
import android.os.Handler
import android.os.IBinder
import android.os.Looper
import android.util.Log
import androidx.core.app.NotificationCompat
import androidx.core.app.ServiceCompat
import sh.zeron.android.R

class DeliveryService : Service() {
    private val main = Handler(Looper.getMainLooper())
    private val stop = Runnable { stopSelf() }

    override fun onBind(intent: Intent?): IBinder? = null

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        val type = if (Build.VERSION.SDK_INT >= 34) ServiceInfo.FOREGROUND_SERVICE_TYPE_SHORT_SERVICE else ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC
        try {
            ServiceCompat.startForeground(this, NOTIFICATION_ID, notification(), type)
        } catch (e: Exception) {
            Log.w("Zeron", "delivery hold refused", e)
            stopSelf()
            return START_NOT_STICKY
        }
        running = true
        main.removeCallbacks(stop)
        main.postDelayed(stop, intent?.getLongExtra(EXTRA_MS, DEFAULT_MS) ?: DEFAULT_MS)
        return START_NOT_STICKY
    }

    override fun onTimeout(startId: Int) = stopSelf()

    override fun onDestroy() {
        running = false
        main.removeCallbacks(stop)
        super.onDestroy()
    }

    private fun notification(): Notification {
        val manager = getSystemService(NotificationManager::class.java)
        if (manager.getNotificationChannel(CHANNEL) == null) {
            manager.createNotificationChannel(
                NotificationChannel(CHANNEL, "Message delivery", NotificationManager.IMPORTANCE_MIN).apply {
                    description = "Shown briefly while a message you just sent is delivered"
                    setShowBadge(false)
                },
            )
        }
        return NotificationCompat.Builder(this, CHANNEL)
            .setSmallIcon(R.drawable.zi_arrow_up)
            .setContentTitle("Sending your message…")
            .setPriority(NotificationCompat.PRIORITY_MIN)
            .setSilent(true)
            .setOngoing(true)
            .build()
    }

    companion object {
        private const val CHANNEL = "delivery"
        private const val NOTIFICATION_ID = 7101
        private const val EXTRA_MS = "ms"
        private const val DEFAULT_MS = 25_000L

        @Volatile private var running = false

        fun hold(context: Context, ms: Long) {
            val intent = Intent(context, DeliveryService::class.java).putExtra(EXTRA_MS, ms)
            try {
                context.startForegroundService(intent)
            } catch (e: Exception) {
                Log.w("Zeron", "delivery hold refused", e)
            }
        }

        fun release(context: Context) {
            if (running) context.stopService(Intent(context, DeliveryService::class.java))
        }
    }
}

```

### Core Architecture Module: `apps/android/app/src/main/java/sh/zeron/android/core/Drafts.kt`
```
package sh.zeron.android.core

import android.content.Context

class Drafts(context: Context) {
    private val prefs = context.getSharedPreferences("drafts", Context.MODE_PRIVATE)

    fun load(key: String): String = prefs.getString(key, null) ?: ""

    fun save(key: String, text: String) {
        val edit = prefs.edit()
        if (text.isBlank()) edit.remove(key) else edit.putString(key, text)
        edit.apply()
    }

    companion object {
        const val NEW_SESSION = "new-session"
    }
}

```

### Core Architecture Module: `apps/android/app/src/main/java/sh/zeron/android/core/Fonts.kt`
```
package sh.zeron.android.core

import android.content.res.AssetManager
import android.graphics.Paint
import android.graphics.Typeface
import uniffi.zeron_core.FaceData
import uniffi.zeron_core.FaceRole
import uniffi.zeron_core.PlatformMeasurer
import uniffi.zeron_core.TextSystem

object Fonts {
    val files: List<Pair<FaceRole, String>> = listOf(
        FaceRole.SANS to "Geist.ttf",
        FaceRole.SANS_MEDIUM to "Geist-Medium.ttf",
        FaceRole.SANS_SEMIBOLD to "Geist-SemiBold.ttf",
        FaceRole.SANS_BOLD to "Geist-Bold.ttf",
        FaceRole.SANS_ITALIC to "Geist-Italic.ttf",
        FaceRole.SANS_MEDIUM_ITALIC to "Geist-MediumItalic.ttf",
        FaceRole.SANS_SEMIBOLD_ITALIC to "Geist-SemiBoldItalic.ttf",
        FaceRole.SANS_BOLD_ITALIC to "Geist-BoldItalic.ttf",
        FaceRole.MONO to "GeistMono.ttf",
        FaceRole.MONO_MEDIUM to "GeistMono-Medium.ttf",
        FaceRole.MONO_SEMIBOLD to "GeistMono-SemiBold.ttf",
        FaceRole.MONO_ITALIC to "GeistMono-Italic.ttf",
    )

    private lateinit var faces: List<FaceData>
    private val typefaces = HashMap<FaceRole, Typeface>()

    fun init(assets: AssetManager) {
        if (::faces.isInitialized) return
        faces = files.mapNotNull { (role, file) ->
            runCatching {
                val bytes = assets.open(file).use { it.readBytes() }
                typefaces[role] = Typeface.createFromAsset(assets, file)
                FaceData(role, bytes)
            }.getOrNull()
        }
    }

    val faceData: List<FaceData> get() = faces

    fun typeface(face: FaceRole): Typeface = typefaces[face] ?: typefaces[FaceRole.SANS] ?: Typeface.DEFAULT

    fun paint(face: FaceRole, size: Float, ligatures: Boolean): Paint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
        typeface = typeface(face)
        textSize = size
        isSubpixelText = true
        isLinearText = true
        if (!ligatures) fontFeatureSettings = "'liga' 0, 'calt' 0"
    }
}

class AndroidMeasurer : PlatformMeasurer {
    private data class Key(val face: FaceRole, val centi: Int, val ligatures: Boolean)

    private val paints = ThreadLocal.withInitial { HashMap<Key, Paint>() }

    private fun paint(face: FaceRole, size: Float, ligatures: Boolean): Paint =
        paints.get()!!.getOrPut(Key(face, (size * 100).toInt(), ligatures)) { Fonts.paint(face, size, ligatures) }

    override fun measure(face: FaceRole, size: Float, ligatures: Boolean, text: String): Float =
        paint(face, size, ligatures).measureText(text)

    override fun measureRun(face: FaceRole, size: Float, ligatures: Boolean, text: String): List<Float> {
        val n = text.length
        if (n == 0) return emptyList()
        val perUnit = FloatArray(n)
        paint(face, size, ligatures).getTextRunAdvances(text.toCharArray(), 0, n, 0, n, false, perUnit, 0)
        val out = ArrayList<Float>(text.codePointCount(0, n))
        var i = 0
        while (i < n) {
            val w = Character.charCount(text.codePointAt(i))
            var sum = 0f
            for (k in i until minOf(n, i + w)) sum += perUnit[k]
            out.add(sum)
            i += w
        }
        return out
    }
}

object TextEngine {
    val shared: TextSystem by lazy { TextSystem(Fonts.faceData, AndroidMeasurer()) }
}

```

### Core Architecture Module: `apps/android/app/src/main/java/sh/zeron/android/core/NetworkPath.kt`
```
package sh.zeron.android.core

import android.net.Network
import android.net.NetworkCapabilities

fun networkShape(network: Network, capabilities: NetworkCapabilities): String {
    val transports = (0..TRANSPORT_MAX).filter(capabilities::hasTransport).joinToString(",")
    val metered = !capabilities.hasCapability(NetworkCapabilities.NET_CAPABILITY_NOT_METERED)
    return "$network/$transports" + if (metered) "!" else ""
}

private const val TRANSPORT_MAX = 15

class NetworkPathTracker(
    private val setOnline: (Boolean) -> Unit,
    private val pathChanged: () -> Unit,
) {
    private var shape: String? = null
    private var blocked = false

    val online: Boolean get() = shape != null && !blocked

    fun seed(shape: String?) {
        this.shape = shape
    }

    fun update(next: String?) {
        val was = online
        val last = shape
        shape = next
        if (next == null) blocked = false
        report(was, moved = last != null && next != null && last != next)
    }

    fun setBlocked(blocked: Boolean) {
        val was = online
        this.blocked = blocked
        report(was, moved = false)
    }

    private fun report(was: Boolean, moved: Boolean) {
        val now = online
        if (now != was) setOnline(now) else if (now && moved) pathChanged()
    }
}

```

### Core Architecture Module: `apps/android/app/src/main/java/sh/zeron/android/core/Terminals.kt`
```
package sh.zeron.android.core

import android.content.Context
import android.os.Handler
import android.os.Looper
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import kotlinx.coroutines.flow.MutableSharedFlow
import kotlinx.coroutines.flow.SharedFlow
import org.json.JSONArray
import org.json.JSONObject
import uniffi.zeron_core.CoreClient
import uniffi.zeron_core.CoreException
import uniffi.zeron_core.TerminalListener
import uniffi.zeron_core.TerminalPhase
import uniffi.zeron_core.TerminalRef
import uniffi.zeron_core.TerminalSession
import java.util.concurrent.CopyOnWriteArraySet
import java.util.concurrent.atomic.AtomicBoolean

class TerminalTab(val chatId: String, val session: TerminalSession, ordinal: Int) : TerminalListener {
    private val main = Handler(Looper.getMainLooper())
    private val scheduled = AtomicBoolean(false)
    private val observers = CopyOnWriteArraySet<() -> Unit>()

    var ordinal by mutableIntStateOf(ordinal)
    var phase by mutableStateOf<TerminalPhase>(TerminalPhase.Connecting)
        private set
    var title by mutableStateOf<String?>(null)
        private set
    internal var onPhaseChange: (() -> Unit)? = null
    var onBell: (() -> Unit)? = null

    val ref: TerminalRef get() = session.info()

    val name: String
        get() {
            title?.takeIf { it.isNotEmpty() }?.let { return it }
            val shell = ref.shell.ifEmpty { "Terminal" }
            return if (ordinal > 1) "$shell $ordinal" else shell
        }

    val folder: String get() = abbreviateHome(ref.cwd)

    val isLive: Boolean get() = phase !is TerminalPhase.Exited && phase !is TerminalPhase.Gone

    fun observe(handler: () -> Unit): () -> Unit {
        observers.add(handler)
        return { observers.remove(handler) }
    }

    override fun changed() {
        if (!scheduled.compareAndSet(false, true)) return
        main.post {
            scheduled.set(false)
            val p = session.phase()
            val t = session.title()
            if (p != phase || t != title) {
                phase = p
                title = t
                onPhaseChange?.invoke()
            }
            observers.forEach { it() }
        }
    }

    override fun bell() {
        main.post { onBell?.invoke() }
    }
}

fun abbreviateHome(cwd: String): String {
    for (home in listOf("/Users/", "/home/")) {
        if (cwd.startsWith(home)) {
            val rest = cwd.removePrefix(home)
            val slash = rest.indexOf('/')
            return if (slash >= 0) "~" + rest.substring(slash) else "~"
        }
    }
    return if (cwd == "/root") "~" else cwd
}

class TerminalStore(context: Context, private val client: () -> CoreClient?) {
    private val prefs = context.getSharedPreferences("terminals", 0)
    private val tabs = HashMap<String, MutableList<TerminalTab>>()
    private val restored = HashSet<String>()
    private val _changes = MutableSharedFlow<String>(extraBufferCapacity = 64)
    val changes: SharedFlow<String> = _changes
    var dark = false
        set(value) {
            field = value
            tabs.values.flatten().forEach { it.session.setDark(value) }
        }

    fun tabs(chatId: String): List<TerminalTab> {
        restore(chatId)
        return tabs[chatId].orEmpty().toList()
    }

    suspend fun open(chatId: String, cols: Int, rows: Int): TerminalTab {
        val client = client() ?: throw CoreException.Closed()
        restore(chatId)
        val ordinal = (tabs[chatId]?.maxOfOrNull { it.ordinal } ?: 0) + 1
        val relay = ListenerRelay()
        val session = client.openTerminal(chatId, cols.toUShort(), rows.toUShort(), relay)
        val tab = adopt(chatId, session, ordinal, relay)
        persist(chatId)
        _changes.tryEmit(chatId)
        return tab
    }

    fun close(tab: TerminalTab) {
        tab.session.end()
        forget(tab)
    }

    fun forget(tab: TerminalTab) {
        tab.session.detach()
        tabs[tab.chatId]?.remove(tab)
        persist(tab.chatId)
        _changes.tryEmit(tab.chatId)
    }

    private fun adopt(chatId: String, session: TerminalSession, ordinal: Int, relay: ListenerRelay): TerminalTab {
        val tab = TerminalTab(chatId, session, ordinal)
        relay.target = tab
        tab.onPhaseChange = {
            if (tab.phase is TerminalPhase.Gone) forget(tab) else _changes.tryEmit(chatId)
        }
        session.setDark(dark)
        tabs.getOrPut(chatId) { mutableListOf() }.add(tab)
        return tab
    }

    private fun restore(chatId: String) {
        val client = client() ?: return
        if (!restored.add(chatId)) return
        val saved = runCatching { JSONObject(prefs.getString("all", "{}")!!).optJSONArray(chatId) }.getOrNull() ?: return
        for (i in 0 until saved.length()) {
            val o = saved.optJSONObject(i) ?: continue
            val id = o.optString("id")
            val device = o.optString("device")
            if (id.isEmpty() || device.isEmpty()) continue
            val ref = TerminalRef(
                id = id,
                deviceId = device,
                cwd = o.optString("cwd"),
                shell = o.optString("shell", "zsh"),
                hostReplies = o.optBoolean("replies", true),
            )
            val relay = ListenerRelay()
            val session = client.attachTerminal(ref, 80u, 24u, relay)
            adopt(chatId, session, i + 1, relay)
        }
    }

    private fun persist(chatId: String) {
        val all = runCatching { JSONObject(prefs.getString("all", "{}")!!) }.getOrDefault(JSONObject())
        val list = JSONArray()
        for (tab in tabs[chatId].orEmpty()) {
            val r = tab.ref
            list.put(JSONObject().put("id", r.id).put("device", r.deviceId).put("cwd", r.cwd).put("shell", r.shell).put("replies", r.hostReplies))
        }
        if (list.length() == 0) all.remove(chatId) else all.put(chatId, list)
        prefs.edit().putString("all", all.toString()).apply()
    }

    fun signOut() {
        tabs.values.flatten().forEach { it.session.detach() }
        tabs.clear()
        restored.clear()
        prefs.edit().clear().apply()
    }

    private class ListenerRelay : TerminalListener {
        @Volatile var target: TerminalTab? = null
        override fun changed() { target?.changed() }
        override fun bell() { target?.bell() }
    }
}

```

### Core Architecture Module: `apps/android/app/src/main/java/sh/zeron/android/core/Wallpaper.kt`
```
package sh.zeron.android.core

import android.content.Context
import android.graphics.Bitmap
import android.graphics.BitmapFactory
import android.graphics.ImageDecoder
import android.net.Uri
import androidx.compose.ui.graphics.ImageBitmap
import androidx.compose.ui.graphics.asImageBitmap
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.withContext
import uniffi.zeron_core.WallpaperEffect
import uniffi.zeron_core.wallpaperRender
import uniffi.zeron_core.wallpaperSafeOpacity
import java.io.File
import java.nio.ByteBuffer
import kotlin.math.max
import kotlin.math.min
import kotlin.math.roundToInt

class WallpaperStore(private val context: Context) {
    data class State(val set: Boolean, val name: String?, val effect: WallpaperEffect, val generation: Int)

    class Render(val image: ImageBitmap, val opacity: Float)

    private val prefs = context.getSharedPreferences("wallpaper", 0)
    private val dir = File(context.filesDir, "wallpaper").apply { mkdirs() }
    private val file = File(dir, "wallpaper.jpg")
    private val cache = HashMap<String, Render>()

    private val _state = MutableStateFlow(read(0))
    val state: StateFlow<State> = _state.asStateFlow()

    private fun read(generation: Int) = State(
        set = file.exists(),
        name = prefs.getString("name", null),
        effect = runCatching { WallpaperEffect.valueOf(prefs.getString("effect", "NONE")!!) }.getOrDefault(WallpaperEffect.NONE),
        generation = generation,
    )

    private fun changed() {
        synchronized(cache) { cache.clear() }
        _state.value = read(_state.value.generation + 1)
    }

    suspend fun set(uri: Uri, name: String) = withContext(Dispatchers.IO) {
        runCatching {
            val bitmap = ImageDecoder.decodeBitmap(ImageDecoder.createSource(context.contentResolver, uri)) { decoder, info, _ ->
                val scale = min(1f, 1600f / max(info.size.width, info.size.height))
                if (scale < 1f) decoder.setTargetSize((info.size.width * scale).roundToInt(), (info.size.height * scale).roundToInt())
                decoder.allocator = ImageDecoder.ALLOCATOR_SOFTWARE
            }
            store(bitmap, name)
        }
    }

    suspend fun set(path: File) = withContext(Dispatchers.IO) {
        runCatching {
            val bounds = BitmapFactory.Options().apply { inJustDecodeBounds = true }
            BitmapFactory.decodeFile(path.path, bounds)
            var sample = 1
            while (max(bounds.outWidth, bounds.outHeight) / (sample * 2) >= 1600) sample *= 2
            val bitmap = BitmapFactory.decodeFile(path.path, BitmapFactory.Options().apply { inSampleSize = sample })!!
            store(bitmap, path.name)
        }
    }

    private suspend fun store(bitmap: Bitmap, name: String) {
        file.outputStream().use { bitmap.compress(Bitmap.CompressFormat.JPEG, 90, it) }
        prefs.edit().putString("name", name).apply()
        withContext(Dispatchers.Main) { changed() }
    }

    fun setEffect(effect: WallpaperEffect) {
        prefs.edit().putString("effect", effect.name).apply()
        changed()
    }

    fun remove() {
        file.delete()
        prefs.edit().remove("name").apply()
        changed()
    }

    suspend fun render(dark: Boolean): Render? {
        val s = _state.value
        if (!s.set) return null
        val key = "${s.effect}-$dark"
        synchronized(cache) { cache[key] }?.let { return it }
        return withContext(Dispatchers.Default) {
            runCatching {
                val source = BitmapFactory.decodeFile(file.path) ?: return@runCatching null
                val scale = min(1f, 1200f / max(source.width, source.height))
                val w = max(1, (source.width * scale).roundToInt())
                val h = max(1, (source.height * scale).roundToInt())
                val sized = Bitmap.createScaledBitmap(source, w, h, true).copy(Bitmap.Config.ARGB_8888, false)
                val buffer = ByteBuffer.allocate(w * h * 4)
                sized.copyPixelsToBuffer(buffer)
                val out = wallpaperRender(buffer.array(), w.toUInt(), h.toUInt(), s.effect, !dark)
                val text = (if (dark) 0xE8E8EA else 0x27272C).toUInt()
                val secondary = (if (dark) 0xA9A9AE else 0x62626A).toUInt()
                val background = (if (dark) 0x060606 else 0xF3F3F5).toUInt()
                val primary = wallpaperSafeOpacity(out, w.toUInt(), h.toUInt(), text, background, 0.6f, 4.5f, 1f)
                val muted = wallpaperSafeOpacity(out, w.toUInt(), h.toUInt(), secondary, background, 0.6f, 3f, 1f)
                val rendered = Bitmap.createBitmap(w, h, Bitmap.Config.ARGB_8888)
                rendered.copyPixelsFromBuffer(ByteBuffer.wrap(out))
                Render(rendered.asImageBitmap(), min(primary, muted))
            }.getOrNull()
        }?.also { r -> if (_state.value.generation == s.generation) synchronized(cache) { cache[key] = r } }
    }

    companion object {
        val effects = listOf(WallpaperEffect.NONE, WallpaperEffect.DITHER, WallpaperEffect.ASCII, WallpaperEffect.HALFTONE, WallpaperEffect.SCANLINES)

        fun label(e: WallpaperEffect) = when (e) {
            WallpaperEffect.NONE -> "None"
            WallpaperEffect.DITHER -> "Dither"
            WallpaperEffect.ASCII -> "ASCII"
            WallpaperEffect.HALFTONE -> "Halftone"
            WallpaperEffect.SCANLINES -> "Scanlines"
        }

        fun detail(e: WallpaperEffect) = when (e) {
            WallpaperEffect.NONE -> "Shows the original artwork."
            WallpaperEffect.DITHER -> "Rebuilds the artwork with a dithered color palette."
            WallpaperEffect.ASCII -> "Recreates the artwork with colored characters."
            WallpaperEffect.HALFTONE -> "Recreates the artwork with colored print dots."
            WallpaperEffect.SCANLINES -> "Adds a pronounced horizontal display-line texture."
        }
    }
}

```

### Core Architecture Module: `apps/android/app/src/main/java/sh/zeron/android/transcript/TranscriptState.kt`
```
package sh.zeron.android.transcript

import android.os.Handler
import android.os.Looper
import androidx.compose.runtime.Stable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableFloatStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import sh.zeron.android.core.TextEngine
import uniffi.zeron_core.LayoutFrame
import uniffi.zeron_core.LayoutListener
import uniffi.zeron_core.RowKind
import uniffi.zeron_core.TranscriptView
import java.util.concurrent.atomic.AtomicBoolean
import kotlin.math.max

@Stable
class TranscriptState {
    private val main = Handler(Looper.getMainLooper())
    private val pending = AtomicBoolean(false)

    val engine: TranscriptView = TranscriptView(TextEngine.shared, object : LayoutListener {
        override fun frameReady(revision: ULong) {
            if (pending.compareAndSet(false, true)) main.post {
                pending.set(false)
                if (!closed) apply(engine.frame())
            }
        }
    })

    var frame by mutableStateOf<LayoutFrame?>(null)
        private set
    var offset by mutableFloatStateOf(0f)
    var viewport by mutableFloatStateOf(0f)
    var bottomInset by mutableFloatStateOf(12f)
    var following by mutableStateOf(true)
    var dragging by mutableStateOf(false)
    val fonts = StyleFonts()
    internal val knownKeys = HashSet<ULong>()
    internal var settled = false

    private val cache = object : LinkedHashMap<Triple<ULong, ULong, Float>, RowModel>(64, 0.75f, true) {
        override fun removeEldestEntry(eldest: MutableMap.MutableEntry<Triple<ULong, ULong, Float>, RowModel>?) = size > 400
    }

    private var closed = false
    private var width = 0f
    private var scale = 0f

    var uploadProgress by mutableStateOf<Double?>(null)

    private class OwnTurn(val key: ULong?, val before: Set<ULong>)
    private var ownTurn by mutableStateOf<OwnTurn?>(null)
    private var queuedTurn: Set<ULong>? = null

    fun beginOwnTurn() {
        queuedTurn = null
        ownTurn = OwnTurn(null, recentUserKeys())
        following = true
    }

    fun expectQueuedTurn() {
        if (queuedTurn == null) queuedTurn = recentUserKeys()
        following = true
    }

    private fun newUserRow(f: LayoutFrame, before: Set<ULong>): ULong? {
        val n = f.rowCount().toInt()
        for (i in (n - 1) downTo max(0, n - 12)) {
            val p = f.placement(i.toUInt()) ?: continue
            if (p.kind == RowKind.USER && p.key !in before) return p.key
        }
        return null
    }

    private val runwayHeight: Float?
        get() {
            val turn = ownTurn ?: return null
            val f = frame ?: return null
            val key = turn.key ?: return null
            val p = f.indexOf(key)?.let { f.placement(it) } ?: return null
            val natural = f.totalHeight() + bottomInset
            val minimum = p.y + viewport
            return if (natural >= minimum - 0.5f) null else minimum
        }

    val runwayActive: Boolean get() = runwayHeight != null

    val contentHeight: Float get() = max((frame?.totalHeight() ?: 0f) + bottomInset, runwayHeight ?: 0f)
    val maxOffset: Float get() = max(0f, contentHeight - viewport)
    val distanceFromBottom: Float get() = maxOffset - offset

    fun setViewport(widthDp: Float, heightDp: Float, textScale: Float) {
        viewport = heightDp
        if (widthDp != width || textScale != scale) {
            width = widthDp
            scale = textScale
            engine.setViewport(widthDp, textScale)
        }
    }

    fun apply(new: LayoutFrame) {
        val old = frame
        val first = old == null || old.rowCount() == 0u
        var anchor: Pair<ULong, Float>? = null
        if (!following && old != null) {
            old.indexAt(max(0f, offset))?.let { i ->
                old.placement(i)?.let { p -> anchor = p.key to (offset - p.y) }
            }
        }
        queuedTurn?.let { before ->
            newUserRow(new, before)?.let { key ->
                queuedTurn = null
                ownTurn = OwnTurn(key, before)
                following = true
            }
        }
        ownTurn?.let { turn -> if (turn.key == null) newUserRow(new, turn.before)?.let { ownTurn = OwnTurn(it, turn.before) } }
        motion = motionFor(old, new)
        frame = new
        if (first && new.rowCount() > 0u) {
            for (i in 0u until new.rowCount()) new.placement(i)?.let { knownKeys.add(it.key) }
            offset = maxOffset
            settled = true
        } else if (!following) {
            anchor?.let { (key, delta) ->
                new.indexOf(key)?.let { i -> new.placement(i)?.let { p -> offset = (p.y + delta).coerceIn(0f, maxOffset) } }
            }
        }
    }

    class Motion(val id: Int, val from: Map<ULong, Pair<Float, Float>>, val durationMs: Int, val expo: Boolean)

    var motion by mutableStateOf<Motion?>(null)
        private set
    private var motionId = 0
    private var pendingFold: ULong? = null

    private fun motionFor(old: LayoutFrame?, new: LayoutFrame): Motion? {
        if (old == null || old.rowCount() == 0u || old.width() != new.width()) return null
        fun height(f: LayoutFrame, key: ULong) = f.indexOf(key)?.let { f.placement(it)?.height }
        val band = old.rowsIn(offset - viewport, offset + viewport * 2)
        val fold = pendingFold
        val kind = when {
            fold != null && height(old, fold) != null && height(old, fold) != height(new, fold) -> {
                pendingFold = null
                140 to false
            }
            band.any { it.kind == RowKind.TOOLS && (height(new, it.key) ?: 0f) > it.height } -> 360 to true
            else -> return null
        }
        return Motion(++motionId, band.associate { it.key to (it.y to it.height) }, kind.first, kind.second)
    }

    fun model(frame: LayoutFrame, index: UInt, key: ULong, version: ULong): RowModel? {
        val k = Triple(key, version, frame.width())
        cache[k]?.let { return it }
        val display = frame.display(index) ?: return null
        return RowModel(display).also { cache[k] = it }
    }

    fun scrollBy(delta: Float): Float {
        val before = offset
        offset = (offset + delta).coerceIn(0f, maxOffset)
        if (!following && !dragging && delta > 0 && distanceFromBottom < 70f) following = true
        return offset - before
    }

    fun scrollToBottom() {
        following = true
    }

    fun released() {
        following = false
    }

    fun toggle(key: ULong) {
        pendingFold = key
        engine.toggle(key)
    }

    fun toggleDetail(row: ULong, detail: ULong, open: Boolean) {
        pendingFold = row
        engine.toggleDetail(row, detail, open)
    }

    fun recentUserKeys(): Set<ULong> {
        val f = frame ?: return emptySet()
        val n = f.rowCount().toInt()
        val out = HashSet<ULong>()
        for (i in (n - 1) downTo max(0, n - 24)) f.placement(i.toUInt())?.let { if (it.kind == RowKind.USER) out.add(it.key) }
        return out
    }

    fun setVisualSource(client: uniffi.zeron_core.CoreClient, deviceId: String, pixelScale: Float) =
        engine.setVisualSource(client, deviceId, pixelScale)

    fun close() {
        closed = true
        engine.shutdown()
        engine.close()
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1369** (2026-11-12): **Engine: the headless engine holds up to 1.75 GB of GPU memory (Metal/Vision loaded)**
  *Symptoms*: The background engine (`Zeron Engine`) has no UI, but it holds hundreds of MB of GPU memory. On the installed 0.3.0 app after 70 minutes, `footprint` showed:  | Category | Dirty | Reclaimable | |---|---|---| | IOAccelerator (GPU) | **819 MB** | 4,562 MB | | Rust heap (`MALLOC_*`) | about 20 MB | | | Phys footprint | 851 MB (peak **1,753 MB**) | |  `ps` RSS read 5.3 GB.  **What's loaded:** `vmmap` shows Metal, MetalPerformanceShaders (incl. MPSNeuralNetwork), Vision, CoreImage, QuartzCore, AppKit, IOSurface and SensitiveContentAnalysisML loaded at runtime. `otool -L` on the binary links none of them. Every engine process has some of this, even `Zeron Engine mcp` (13 MB IOAccelerator); the long-lived main engine grows it.  **Leads, unverified:** - `crates/notify` posts banners through `NSUserNotification` and swizzles `-[NSBundle bundleIdentifier]` to pose as the app. - The `zeron-engine` bin lives in `apps/zeron`, which depends on `zeron-ui`.  **Status:** under investigation (root cause, growth trigger, before/after numbers). The fix follows once the cause is proven.  **Done when:** an idle and a busy engine both show IOAccelerator at about 0 under `footprint`.  🤖 Generated with [Claude Code](https://claude.com/claude-code) 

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

### Incident Patch 1: `e86b4b07` (2026-12-09)
**Commit Message**: fix(edge): harden DeviceRoom DO load, CF internal DO errors, and error fingerprinting (#1790)

* fix(edge): harden DeviceRoom load, CF DO internal errors, and error fingerprinting

1. DeviceRoom & DO overload hardening (err_d218d14190dd8d0b):
   - Match Cloudflare's account-level DO overload message ("too much load on
     Durable Objects") in isOverloadedDurableObjectError even when `.overloaded`
     is absent, and exclude all overload errors from transient retries.
   - Cut hot-path DO storage & alarm writes in DeviceRoom with zero idle cost:
     move `nudgeInflight` out of WebSocket hibernation attachments (eliminating
     per-ack attachment writes and avoiding the 2KB attachment cap), cache
     `owner`/`purged` in memory, skip unconditional `UPDATE pending_nudges` on
     wake, index `(queued_at, chat_id)`, coalesce nudge retry `setAlarm` calls
     behind an epoch-fenced chain, cancel alarms when drained or when the last
     host disconnects/purges, and stop scheduling spurious 5s alarms for legacy
     hosts when all nudges were already delivered and acknowledged.
   - Ensure remaining DO boundaries (Cloud `plan-usage`, Vault runner GitHub
     `CLOUD_ACCOUNTS` lookups, 

**File**: `edge/migrations/0011_reclassify_cf_do_internal_warnings.sql` (added, +80/-0)
```diff
@@ -0,0 +1,80 @@
+-- Reclassify existing Edge Durable Object opaque Cloudflare internal error
+-- issues (`Error: internal error; reference = <ref>`) from `error` to `warning`
+-- for strictly DO-only routes (excluding Vault service bindings and
+-- mixed-binding routes such as `/auth/me*`, `/auth/orgs*`, `/cards/:username`,
+-- `/c/:username*`, and `/@:username*` that also call R2, Cache API, WorkOS,
+-- Browser Rendering, or D1). Historical `error_events` rows remain unchanged.
+--
+-- Rollout note: `edge/scripts/card-assets.mjs` applies pending D1 migrations
+-- before `wrangler deploy`. Post-deploy classified DO errors use the distinct
+-- `CloudflareInternalDurableObjectError` message prefix (so they never collide
+-- with unclassified non-DO errors on mixed-binding routes). `error_backfills`
+-- tracks a single bounded, PK-cursored post-cutover pass in
+-- `runErrorRetentionCron` (`ready_after` starts NULL at migration time and is
+-- armed to cutover observation + 1 hour only once the newly deployed Worker is
+-- executing scheduled triggers, so a failed or delayed deploy never consumes
+-- the grace period; once eligible, <= 500 rows are examined per invocation and
+-- the backfill stops permanently once `done_at` is set) so any pure-DO issue
+-- recorded by an older Worker during the deploy window is repaired
+-- automatically with zero recurring scan cost afterward.
+CREATE TABLE IF NOT EXISTS error_backfills (
+  name TEXT PRIMARY KEY,
+  cursor_id TEXT NOT NULL DEFAULT '',
+  ready_after INTEGER,
+  done_at INTEGER
+);
+
+INSERT INTO error_backfills (name, cursor_id, ready_after, done_at)
+VALUES ('cf_do_internal_warnings_v1', '', NULL, NULL)
+ON CONFLICT(name) DO NOTHING;
+
+UPDATE error_issues
+SET severity = 'warning'
+WHERE id IN (
+  SELECT id FROM (
+    SELECT
+      id,
+      substr(fingerprint, 19, length(fingerprint) - 59) AS loc
+    FROM error_issues
+    WHERE kind = 'worker_error'
+      AND source = 'edge'
+      AND severity = 'error'
+      AND length(fingerprint) > 59
+      AND substr(fingerprint, 1, 18) = 'worker_error|edge|'
+      AND substr(fingerprint, -41) = '|Error: internal error; reference = <ref>'
+  )
+  WHERE instr(loc, ' ') > 0
+    AND (
+      loc IN (
+        'GET /admin/users',
+        'GET /admin/organizations',
+        'GET /admin/badges',
+        'POST /admin/badges',
+        'POST /admin/badges/grant',
+        'POST /admin/badges/revoke',
+        'GET /username',
+        'GET /username/check',
+        'POST /stripe/webhook'
+      )
+      OR substr(loc, instr(loc, ' ') + 1) IN (
+        '/plugin-keys',
+        '/plugin-keys/:key',
+        '/onboarding',
+        '/tail/:id',
+        '/stats/:id',
+        '/diff/:id',
+        '/snapshot/:id',
+        '/append/:id',
+        '/cloud/:orgId'
+      )
+      OR substr(loc, instr(loc, ' ') + 1) GLOB '/chat2/:id/*'
+      OR substr(loc, instr(loc, ' ') + 1) GLOB '/device/:id/*'
+      OR substr(loc, instr(loc, ' ') + 1) GLOB '/device/cloud-:id/*'
+      OR substr(loc, instr(loc, ' ') + 1) GLOB '/registry/:orgId/*'
+      OR substr(loc, instr(loc, ' ') + 1) GLOB '/session/:id/*'
+      OR substr(loc, instr(loc, ' ') + 1) GLOB '/workspace/:orgId/*'
+      OR substr(loc, instr(loc, ' ') + 1) GLOB '/preview/:orgId/*'
+      OR substr(loc, instr(loc, ' ') + 1) GLOB '/cloud/:orgId/*'
+      OR substr(loc, instr(loc, ' ') + 1) GLOB '/runner/*'
+    )
+);
```

**File**: `edge/src/auth-routes.ts` (modified, +10/-2)
```diff
@@ -1,7 +1,13 @@
 import { bearerFromRequest, verifyToken } from "./auth";
 import { forgetCard } from "./card-cache";
 import type { Env } from "./env";
-import { captureWorkerError, OverloadedDurableObjectError, purgeUserErrors, TransientDurableObjectError } from "./errors";
+import {
+  captureWorkerError,
+  CloudflareInternalDurableObjectError,
+  OverloadedDurableObjectError,
+  purgeUserErrors,
+  TransientDurableObjectError
+} from "./errors";
 import { cleanImage } from "./image-check";
 import { nameProblem, orgNameProblem } from "./names";
 import { MAX_LIVE_STEP_UPS, STEP_UP_TTL_MS, newStepUpToken, stepUpHash, stepUpRequired } from "./step-up";
@@ -393,7 +399,9 @@ const putImage = async (
             path: url.pathname,
             host: url.hostname,
             severity:
-              rollbackErr instanceof TransientDurableObjectError || rollbackErr instanceof OverloadedDurableObjectError
+              rollbackErr instanceof TransientDurableObjectError ||
+              rollbackErr instanceof OverloadedDurableObjectError ||
+              rollbackErr instanceof CloudflareInternalDurableObjectError
                 ? "warning"
                 : "error"
           })
```

**File**: `edge/src/cloud/routes.ts` (modified, +38/-2)
```diff
@@ -1,5 +1,13 @@
 import type { Verified } from "../auth";
 import type { Env } from "../env";
+import {
+  CloudflareInternalDurableObjectError,
+  isCloudflareInternalDurableObjectError,
+  isOverloadedDurableObjectError,
+  OverloadedDurableObjectError,
+  TransientDurableObjectError
+} from "../errors";
+import { callDurableObjectRpc } from "../forward";
 import { json, jsonError, readJsonBody } from "../http";
 import { isRunnerReach } from "../registry-runner";
 import type { CloudResult, RepoInput } from "./cloud-account";
@@ -97,6 +105,12 @@ const rpc = async <T>(run: () => Promise<CloudResult<T>>): Promise<Response> =>
   try {
     return reply(await run());
   } catch (e) {
+    if (isOverloadedDurableObjectError(e)) {
+      throw new OverloadedDurableObjectError(e);
+    }
+    if (isCloudflareInternalDurableObjectError(e)) {
+      throw new CloudflareInternalDurableObjectError(e, { safeToRetry: false, afterRetry: false });
+    }
     console.error("cloud rpc failed", String(e));
     return jsonError(503, "unavailable", "Cloud is temporarily unavailable; try again.");
   }
@@ -133,6 +147,12 @@ export const handleBillingPublicRoute = async (
     const result = await accountStub(env.CLOUD_ACCOUNTS, event.account.orgId, event.account.userId).applyBillingEvent(event);
     return json({ received: true, applied: result.applied });
   } catch (e) {
+    if (isOverloadedDurableObjectError(e)) {
+      throw new OverloadedDurableObjectError(e);
+    }
+    if (isCloudflareInternalDurableObjectError(e)) {
+      throw new CloudflareInternalDurableObjectError(e, { safeToRetry: false, afterRetry: false });
+    }
     console.error("billing: applying a webhook failed", event.eventId, String(e));
     return jsonError(503, "unavailable", "Try again.");
   }
@@ -367,15 +387,31 @@ export const handleCloudRoute = async (
     if (!ns) return json({ models: cloudModels({}), catalogs: {} });
     let published: PublishedCatalogs = { latest: {}, byAccount: {} };
     try {
-      published = await accountStub(ns, orgId, auth.userId).publishedModels(caller);
+      published = await callDurableObjectRpc(
+        () => accountStub(ns, orgId, auth.userId),
+        (s) => s.publishedModels(caller),
+        { safeToRetry: true }
+      );
     } catch (e) {
+      if (
+        e instanceof OverloadedDurableObjectError ||
+        e instanceof CloudflareInternalDurableObjectError ||
+        e instanceof TransientDurableObjectError
+      ) {
+        throw e;
+      }
       console.error("cloud models: published catalogs unreadable", String(e));
     }
     return json({ models: cloudModels(published.latest), catalogs: accountCatalogs(published.byAccount) });
   }
   if (rest.length === 1 && rest[0] === "plan-usage" && request.method === "GET") {
     if (!ns) return json({ usage: {} });
-    return json({ usage: await accountStub(ns, orgId, auth.userId).reportedUsage(caller) });
+    const usage = await callDurableObjectRpc(
+      () => accountStub(ns, orgId, auth.userId),
+      (s) => s.reportedUsage(caller),
+      { safeToRetry: true }
+    );
+    return json({ usage });
   }
   if (rest.length === 1 && rest[0] === "models" && request.method === "POST") {
     if (!ns) return unavailable();
```

**File**: `edge/src/device-link.ts` (modified, +2/-1)
```diff
@@ -49,14 +49,15 @@ export const dialDeviceRoom = async (
 ): Promise<Response> => {
   const role = url.searchParams.get("role") === "host" ? "host" : "client";
   const connId = url.searchParams.get("connId") ?? crypto.randomUUID();
+  const nudgeAck = role === "host" && url.searchParams.get("nudgeAck") === "1" ? "&nudgeAck=1" : "";
   const caller = role === "client" ? await callerDevice(env, auth, url, deviceId, connId) : undefined;
   return forward(
     env.DEVICE_ROOMS,
     `d2/${deviceId}`,
     request,
     auth,
     "/ws",
-    `?role=${role}&connId=${encodeURIComponent(connId)}`,
+    `?role=${role}&connId=${encodeURIComponent(connId)}${nudgeAck}`,
     undefined,
     caller,
     runnerEpoch
```

**File**: `edge/src/device-nudges.ts` (modified, +54/-14)
```diff
@@ -1,36 +1,76 @@
 export const NUDGE_PAGE = 64;
 export const NUDGE_CAP = 4096;
-export type PendingNudge = { chat_id: string; token: string };
+export type PendingNudge = { chat_id: string; token: string; queued_at?: number };
 
 export function ensureNudges(sql: SqlStorage): void {
-  sql.exec("CREATE TABLE IF NOT EXISTS pending_nudges (chat_id TEXT PRIMARY KEY, queued_at INTEGER NOT NULL)");
+  sql.exec(
+    "CREATE TABLE IF NOT EXISTS pending_nudges (chat_id TEXT PRIMARY KEY, queued_at INTEGER NOT NULL, token TEXT NOT NULL DEFAULT '')"
+  );
   const columns = [...sql.exec("PRAGMA table_info(pending_nudges)")];
   if (!columns.some((c) => c.name === "token")) {
     sql.exec("ALTER TABLE pending_nudges ADD COLUMN token TEXT NOT NULL DEFAULT ''");
+    sql.exec("UPDATE pending_nudges SET token=lower(hex(randomblob(16))) WHERE token=''");
   }
-  sql.exec("UPDATE pending_nudges SET token=lower(hex(randomblob(16))) WHERE token=''");
+  sql.exec("CREATE INDEX IF NOT EXISTS pending_nudges_order ON pending_nudges (queued_at, chat_id)");
   sql.exec("CREATE TABLE IF NOT EXISTS nudge_reconcile (id INTEGER PRIMARY KEY CHECK(id=1), token TEXT NOT NULL)");
 }
 
-export function enqueueNudge(sql: SqlStorage, chatId: string): boolean {
+export function enqueueNudge(sql: SqlStorage, chatId: string, token = crypto.randomUUID()): boolean {
   const exists = [...sql.exec("SELECT 1 FROM pending_nudges WHERE chat_id=?", chatId)].length > 0;
-  const count = [...sql.exec("SELECT count(*) AS n FROM pending_nudges")][0].n as number;
-  if (!exists && count >= NUDGE_CAP) {
-    sql.exec("INSERT INTO nudge_reconcile VALUES (1,?) ON CONFLICT(id) DO UPDATE SET token=excluded.token", crypto.randomUUID());
-    return false;
+  if (!exists) {
+    const count = [...sql.exec("SELECT count(*) AS n FROM pending_nudges")][0].n as number;
+    if (count >= NUDGE_CAP) {
+      sql.exec("INSERT INTO nudge_reconcile VALUES (1,?) ON CONFLICT(id) DO UPDATE SET token=excluded.token", token);
+      return false;
+    }
   }
-  sql.exec("INSERT INTO pending_nudges(chat_id,queued_at,token) VALUES (?,?,?) ON CONFLICT(chat_id) DO UPDATE SET queued_at=excluded.queued_at,token=excluded.token",
-    chatId, Date.now(), crypto.randomUUID());
+  sql.exec(
+    "INSERT INTO pending_nudges(chat_id,queued_at,token) VALUES (?,?,?) ON CONFLICT(chat_id) DO UPDATE SET queued_at=excluded.queued_at,token=excluded.token",
+    chatId,
+    Date.now(),
+    token
+  );
   return true;
 }
 
 export function pendingNudges(sql: SqlStorage): PendingNudge[] {
   const reconcile = [...sql.exec("SELECT '*' AS chat_id,token FROM nudge_reconcile")];
-  const rows = [...sql.exec("SELECT chat_id,token FROM pending_nudges ORDER BY queued_at,chat_id LIMIT ?", NUDGE_PAGE * 2)];
+  const rows = [
+    ...sql.exec("SELECT chat_id,token,queued_at FROM pending_nudges ORDER BY queued_at,chat_id LIMIT ?", NUDGE_PAGE * 2)
+  ];
   return [...reconcile, ...rows] as PendingNudge[];
 }
 
-export function acknowledgeNudge(sql: SqlStorage, chatId: string, token: string): void {
-  if (chatId === "*") sql.exec("DELETE FROM nudge_reconcile WHERE id=1 AND token=?", token);
-  else sql.exec("DELETE FROM pending_nudges WHERE chat_id=? AND token=?", chatId, token);
+export function pendingNudgeForChat(sql: SqlStorage, chatId: string): PendingNudge | undefined {
+  const rows =
+    chatId === "*"
+      ? [...sql.exec("SELECT '*' AS chat_id,token FROM nudge_reconcile")]
+      : [...sql.exec("SELECT chat_id,token,queued_at FROM pending_nudges WHERE chat_id=?", chatId)];
+  return rows[0] as PendingNudge | undefined;
+}
+
+export function pendingTailNudgesAfter(
+  sql: SqlStorage,
+  queuedAt: number,
+  chatId: string,
+  limit: number
+): Array<{ chat_id: string; token: string; queued_at: number }> {
+  if (limit <= 0) return [];
+  return [
+    ...sql.exec(
+      "SELECT chat_id,token,queued_at FROM pending_nudges WHERE queued_at > ? OR (queued_at = ? AND chat_id > ?) ORDER BY queued_at,chat_id LIMIT ?",
+      queuedAt,
+      queuedAt,
+      chatId,
+      limit
+    )
+  ] as Array<{ chat_id: string; token: string; queued_at: number }>;
+}
+
+export function acknowledgeNudge(sql: SqlStorage, chatId: string, token: string): boolean {
+  const cursor =
+    chatId === "*"
+      ? sql.exec("DELETE FROM nudge_reconcile WHERE id=1 AND token=? RETURNING 1", token)
+      : sql.exec("DELETE FROM pending_nudges WHERE chat_id=? AND token=? RETURNING 1", chatId, token);
+  return [...cursor].length > 0;
 }
```

**File**: `edge/src/device-room.ts` (modified, +622/-46)
```diff
@@ -1,8 +1,17 @@
-import { ensureNudges, enqueueNudge, pendingNudges, acknowledgeNudge, NUDGE_PAGE } from "./device-nudges";
+import {
+  ensureNudges,
+  enqueueNudge,
+  pendingNudges,
+  pendingNudgeForChat,
+  pendingTailNudgesAfter,
+  acknowledgeNudge,
+  NUDGE_PAGE,
+  type PendingNudge
+} from "./device-nudges";
 import { BytesReader, BytesWriter } from "loro-protocol";
 import { createBlobStore, getJsonBlob, putJsonBlob, type BlobStore } from "./blobs";
 import { AUTH_USER_HEADER, CALLER_DEVICE_HEADER, type Env } from "./env";
-import { isPurged, PURGE_PATH, purgedResponse, wipeRoom } from "./room-purge";
+import { isPurged, PURGE_PATH, PURGED_CLOSE_CODE, purgedResponse, wipeRoom } from "./room-purge";
 import { RUNNER_DROP_PATH, admittedRunner, applyDrop, parseDrop, revoked, runnerDroppedKey, type RunnerDrop } from "./runner-revocation";
 
 export interface DeviceFrameHeader {
@@ -33,13 +42,15 @@ interface SocketState {
   userId: string;
   role: "host" | "client";
   connId: string;
+  socketId?: string;
   callerDevice?: string;
   runner?: RunnerDrop;
   joinedAt?: number;
   nudgeAck?: boolean;
-  nudgeInflight?: string[];
 }
 
+const socketKey = (state: SocketState): string => state.socketId ?? state.connId;
+
 const HOST_TAG = "host";
 const clientTag = (connId: string) => `client:${connId}`;
 
@@ -49,11 +60,53 @@ const RELAY_KIND = " relay";
 
 export const NUDGE_KIND = "nudge";
 const NUDGE_ACK_KIND = "nudgeAck";
+const NUDGE_RETRY_MS = 5000;
+export const FRESH_NUDGE_RESERVE = 8;
+export const MAX_FAST_NUDGE_RETRIES = 6;
+export const NUDGE_SLOW_BACKOFF_BASE_MS = 30_000;
+export const NUDGE_MAX_BACKOFF_MS = 15 * 60_000;
+const MAX_STORED_NUDGE_RETRIES = 12;
+const NUDGE_RETRIES_META_KEY = "nudge_retries";
+const NUDGE_TAIL_CURSOR_META_KEY = "nudge_tail_cursor";
 const CHAT_ID_RE = /^[A-Za-z0-9_-]{1,64}$/;
 
+interface RetryTailCursor {
+  queuedAt: number;
+  chatId: string;
+}
+
+interface InflightNudge {
+  token: string;
+  sentAt: number;
+}
+
+const compareTailCursor = (a: RetryTailCursor, b: RetryTailCursor): number =>
+  a.queuedAt !== b.queuedAt ? a.queuedAt - b.queuedAt : a.chatId < b.chatId ? -1 : a.chatId > b.chatId ? 1 : 0;
+
+/** Retry interval for unacknowledged nudges: 5s for the first
+ * `MAX_FAST_NUDGE_RETRIES` attempts, then exponential backoff starting at 30s
+ * and capped at 15 minutes so a stalled host never sustains a hot 5s loop while
+ * durable wakes can still recover automatically once host admission recovers. */
+export const nudgeRetryDelayMs = (retries: number): number => {
+  if (retries < MAX_FAST_NUDGE_RETRIES) return NUDGE_RETRY_MS;
+  const step = Math.min(retries - MAX_FAST_NUDGE_RETRIES, 6);
+  return Math.min(NUDGE_SLOW_BACKOFF_BASE_MS * 2 ** step, NUDGE_MAX_BACKOFF_MS);
+};
+
 export class DeviceRoom implements DurableObject {
   private readonly ctx: DurableObjectState;
   private readonly blobs: BlobStore;
+  private readonly nudgeInflight = new Map<string, Map<string, InflightNudge>>();
+  private readonly hostLastSeenAt = new Map<string, number>();
+  private currentHostSocketId?: string;
+  private owner?: string | null;
+  private purged?: boolean;
+  private purgeFlight?: Promise<void>;
+  private alarmAt?: number | null;
+  private alarmEpoch = 0;
+  private alarmChain?: Promise<void>;
+  private nudgeRetries?: number;
+  private retryTailCursor?: RetryTailCursor | null;
 
   constructor(ctx: DurableObjectState, env: Env) {
     this.ctx = ctx;
@@ -79,37 +132,279 @@ export class DeviceRoom implements DurableObject {
     );
   }
 
+  private checkPurged(): boolean {
+    if (this.purged === undefined) {
+      this.purged = isPurged(this.ctx.storage.sql);
+    }
+    return this.purged;
+  }
+
+  private getOwner(): string | undefined {
+    if (this.owner === undefined) {
+      this.owner = this.getMeta("owner") ?? null;
+    }
+    return this.owner ?? undefined;
+  }
+
+  private setOwner(userId: string): void {
+    this.setMeta("owner", userId);
+    this.owner = userId;
+  }
+
+  private enqueueAlarmOp(
+    target: number | null,
+    opts?: { preserveEarlier?: boolean; propagateError?: boolean }
+  ): Promise<void> {
+    if (this.purged || this.purgeFlight) return Promise.resolve();
+    const epoch = ++this.alarmEpoch;
+    const preserveEarlier = Boolean(opts?.preserveEarlier);
+    const propagateError = Boolean(opts?.propagateError);
+    // On a cold room (`this.alarmAt === undefined`), leave `this.alarmAt`
+    // undefined until `run()` reads `storage.getAlarm()` inside the serialized
+    // chain so concurrent callers cannot mistake an unverified optimistic
+    // deadline for a known persisted alarm.
+    if (target === null || !preserveEarlier || this.alarmAt !== undefined) {
+      this.alarmAt = target;
+    }
+    let opErr: unknown;
+    const run = async (): Promise<void> => {
+      if (this.alarmEpoch !== epoch || this.purged || this.purgeFlight) return;
+      try {
+        if (target === null) {
+          aw
```

**File**: `edge/src/errors.test.ts` (modified, +563/-1)
```diff
@@ -1,18 +1,26 @@
+import { readFileSync } from "node:fs";
+import { dirname, join } from "node:path";
+import { fileURLToPath } from "node:url";
 import { describe, expect, it } from "vitest";
 import { isAdminAllowed, isSuperadmin, signCookiePayload, verifyCookiePayload } from "./admin-auth";
 import {
   buildFtsQuery,
+  CloudflareInternalDurableObjectError,
   computeFingerprint,
+  isCloudflareInternalDurableObjectError,
   isOverloadedDurableObjectError,
+  isPureDurableObjectOpaqueIssue,
   isTransientDurableObjectError,
+  normalizeEvent,
   normalizeLocationForFingerprint,
   normalizeMessageForFingerprint,
   OverloadedDurableObjectError,
   primaryLocationFromStack,
+  RECLASSIFY_CF_DO_INTERNAL_SQL,
   scrubText,
   TransientDurableObjectError
 } from "./errors";
-import { callDurableObjectRpc, forward } from "./forward";
+import { callDurableObjectRpc, fetchDurableObject, forward } from "./forward";
 
 describe("error scrubbing & fingerprinting", () => {
   it("scrubs home directory usernames and bearer/api tokens", () => {
@@ -42,9 +50,79 @@ describe("error scrubbing & fingerprinting", () => {
 
     const refA = normalizeMessageForFingerprint("Error: internal error; reference = 9f8e7d6c5b4a3210");
     const refB = normalizeMessageForFingerprint("Error: internal error; reference = 1122334455667788");
+    const refBase36A = normalizeMessageForFingerprint("Error: internal error; reference = 5gv4ugs0g21fothdr04lt3ll");
+    const refBase36B = normalizeMessageForFingerprint("Error: internal error; reference = lur0uquc26t47jp96fnqec4j");
+    const refBase36C = normalizeMessageForFingerprint("Error: internal error; reference = fsm4902qo7ine53f5pq3kg4t");
     expect(refA).toBe(refB);
+    expect(refA).toBe(refBase36A);
+    expect(refA).toBe(refBase36B);
+    expect(refA).toBe(refBase36C);
     expect(refA).toBe("Error: internal error; reference = <ref>");
 
+    // Subagent composite chat IDs (<uuid>--sub--<toolCallId>) collapse with root UUIDs in messages:
+    const subA = normalizeMessageForFingerprint(
+      "chat2: durable outbox write failed (chat=c0efd061-f914-4c73-a10d-fcdda477f1d5--sub--toolu_01VrpPLgNfXkppgphT1Q3Ffp, err=sqlite: database is locked)"
+    );
+    const subB = normalizeMessageForFingerprint(
+      "chat2: durable outbox write failed (chat=b28c8740-aa09-48c1-b506-3a602cc3bdda--sub--toolu_012NRN7xLg97Kj9CYMRNGbm6, err=sqlite: database is locked)"
+    );
+    const subRoot = normalizeMessageForFingerprint(
+      "chat2: durable outbox write failed (chat=4478a633-c924-478f-8629-17254dc659d6, err=sqlite: database is locked)"
+    );
+    expect(subA).toBe(subB);
+    expect(subA).toBe(subRoot);
+    expect(subA).toBe("chat2: durable outbox write failed (chat=<uuid>, err=sqlite: database is locked)");
+
+    // 64-pass layout oscillation node ID lists collapse into ONE issue while distinct causes remain separate:
+    const layoutA = normalizeMessageForFingerprint(
+      "layout allocation did not settle after 64 passes; check size-dependent view mutations (still moving: @163 @256 @298 @433 @441 @575 @859 @968); the layout stays as it is until something changes it"
+    );
+    const layoutB = normalizeMessageForFingerprint(
+      "layout allocation did not settle after 64 passes; check size-dependent view mutations (still moving: @340 @1765 @3855 @3869 @3876 @4574); the layout stays as it is until something changes it"
+    );
+    const layoutOther = normalizeMessageForFingerprint(
+      "layout allocation did not settle after 64 passes; check size-dependent view mutations (layout callbacks kept asking for more layout); the layout stays as it is until something changes it"
+    );
+    expect(layoutA).toBe(layoutB);
+    expect(layoutA).toBe(
+      "layout allocation did not settle after 64 passes; check size-dependent view mutations (still moving: <nodes>); the layout stays as it is until something changes it"
+    );
+    expect(layoutOther).not.toBe(layoutA);
+
+    // Malformed unterminated "(still moving: ..." diagnostic stays bounded in linear time (no ReDoS backtracking):
+    const malformedStillMoving = `layout allocation did not settle after 64 passes (still moving:${" ".repeat(3500)}@123 @456`;
+    const started = performance.now();
+    const malformedNorm = normalizeMessageForFingerprint(malformedStillMoving);
+    expect(performance.now() - started).toBeLessThan(100);
+    expect(malformedNorm).toContain("(still moving:");
+
+    // Plugin .loaded/<plugin>/<hex-hash>/ paths normalize across Unix and Windows (including all-digit hex hashes):
+    const pluginUnixA = normalizeMessageForFingerprint(
+      "/home/<redacted>/.zeron/plugins/.loaded/greenlight/9c46d4d7adcf05ba/init.luau: No such file or directory (os error 2)"
+    );
+    const pluginUnixB = normalizeMessageForFingerprint(
+      "/home/<redacted>/.zeron/plugins/.loaded/greenlight/1234567890123456/init.luau: No such file or directory (os error 2)"
+    );
+    const pluginOther = normalizeM
```

**File**: `edge/src/errors.ts` (modified, +457/-90)
```diff
@@ -126,14 +126,23 @@ export const scrubText = (input: string): string =>
     .replace(/\b(sk_(?:live|test)_[A-Za-z0-9]{12,}|gh[pousr]_[A-Za-z0-9]{12,}|eyJ[A-Za-z0-9_-]{16,}\.[A-Za-z0-9_-]{16,}\.[A-Za-z0-9_-]{10,})\b/g, "<redacted>");
 
 const UUID_RE = /[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}/gi;
+const SUBAGENT_UUID_RE =
+  /[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}(?:--sub--[A-Za-z0-9_-]+)+/gi;
+const STILL_MOVING_NODES_RE = /\(still moving:[ \t]*@\d+(?:[ \t]+@\d+)*[ \t]*\)/gi;
+const LOADED_PLUGIN_HASH_RE =
+  /((?:^|[/\\])\.loaded[/\\][^/\\\s:"'`<>]+[/\\])[0-9a-f]{8,64}(?=[/\\:\s"'`<>)]|$)/gi;
 
-/** Normalize volatile tokens (UUIDs, hex pointers, timestamps, Cloudflare
- * reference ids, large ints, temp paths) so recurring instances of the same
- * crash group into one issue. */
+/** Normalize volatile tokens (UUIDs, subagent chat IDs, hex pointers,
+ * timestamps, Cloudflare reference ids, plugin snapshot hashes, layout node
+ * lists, large ints, temp paths) so recurring instances of the same crash
+ * group into one issue. */
 export const normalizeMessageForFingerprint = (message: string): string => {
   const firstLine = message.split(/\r?\n/, 1)[0] ?? "";
   return firstLine
     .replace(/;\s*reference\s*=\s*[A-Za-z0-9_-]+(?:\.[A-Za-z0-9_-]+)*/gi, "; reference = <ref>")
+    .replace(STILL_MOVING_NODES_RE, "(still moving: <nodes>)")
+    .replace(LOADED_PLUGIN_HASH_RE, "$1<hash>")
+    .replace(SUBAGENT_UUID_RE, "<uuid>")
     .replace(UUID_RE, "<uuid>")
     .replace(/\b0x[0-9a-f]+\b/gi, "<hex>")
     .replace(/\b\d{4}-\d{2}-\d{2}[T ]\d{2}:\d{2}:\d{2}(?:\.\d+)?Z?\b/g, "<ts>")
@@ -176,14 +185,15 @@ const ROUTE_PATTERNS: ReadonlyArray<readonly [RegExp, string]> = [
  * errors on `/device/cloud-<uuid>/status`, `/preview/<orgId>/ws`, etc. group
  * into a single issue per route template. */
 export const normalizeRoutePathForFingerprint = (path: string): string => {
-  const segments = path.split("/").filter(Boolean);
+  const clean = path.split(/[?#]/, 1)[0] ?? "";
+  const segments = clean.split("/").filter(Boolean);
   const canonical = segments.length === 0 ? "/" : `/${segments.join("/")}`;
   for (const [pattern, replacement] of ROUTE_PATTERNS) {
     if (pattern.test(canonical)) {
-      return canonical.replace(pattern, replacement).replace(UUID_RE, "<uuid>");
+      return canonical.replace(pattern, replacement).replace(SUBAGENT_UUID_RE, "<uuid>").replace(UUID_RE, "<uuid>");
     }
   }
-  return canonical.replace(UUID_RE, "<uuid>");
+  return canonical.replace(SUBAGENT_UUID_RE, "<uuid>").replace(UUID_RE, "<uuid>");
 };
 
 /** Normalize a source frame or HTTP route location for issue fingerprinting. */
@@ -194,14 +204,26 @@ export const normalizeLocationForFingerprint = (location: string): string => {
   if (methodPath) {
     return `${methodPath[1]!.toUpperCase()} ${normalizeRoutePathForFingerprint(methodPath[2]!)}`;
   }
+  const loadedIdx = trimmed.search(/(?:^|[/\\])\.loaded[/\\]/i);
+  if (loadedIdx !== -1) {
+    const fromLoaded = trimmed.slice(loadedIdx).replace(/^[/\\]+/, "").replace(/\\/g, "/");
+    return fromLoaded
+      .replace(LOADED_PLUGIN_HASH_RE, "$1<hash>")
+      .replace(/:\d+:\d+$/, (m) => m.replace(/:\d+$/, ""))
+      .replace(SUBAGENT_UUID_RE, "<uuid>")
+      .replace(UUID_RE, "<uuid>")
+      .trim();
+  }
   const looksLikeSourceFrame =
-    /^.*\/(apps|crates|ui|edge)\//.test(trimmed) || /\.(?:rs|luau|[cm]?[jt]sx?):\d+(?::\d+)?$/.test(trimmed);
+    /^.*\/(apps|crates|ui|edge)\//.test(trimmed) ||
+    /\.(?:rs|luau|[cm]?[jt]sx?)(?::\d+(?::\d+)?)?$/.test(trimmed);
   if (!looksLikeSourceFrame && /^\/\S*$/.test(trimmed)) {
     return normalizeRoutePathForFingerprint(trimmed);
   }
   return trimmed
     .replace(/^.*\/(apps|crates|ui|edge)\//, "$1/")
     .replace(/:\d+:\d+$/, (m) => m.replace(/:\d+$/, ""))
+    .replace(SUBAGENT_UUID_RE, "<uuid>")
     .replace(UUID_RE, "<uuid>")
     .trim();
 };
@@ -212,7 +234,7 @@ export const normalizeLocationForFingerprint = (location: string): string => {
  * only be consulted at a Durable Object call boundary (never as a blanket
  * top-level router catch). */
 export const isTransientDurableObjectError = (err: unknown): boolean => {
-  if (err && typeof err === "object" && (err as { overloaded?: unknown }).overloaded === true) {
+  if (isOverloadedDurableObjectError(err)) {
     return false;
   }
   const raw = err instanceof Error ? err.message : typeof err === "string" ? err : "";
@@ -229,18 +251,32 @@ export const isTransientDurableObjectError = (err: unknown): boolean => {
 };
 
 /** Tagged error thrown strictly at a Durable Object call boundary when a
- * Cloudflare DO disconnect / deploy reset occurs. `safeToRetry` is true ONLY
- * for operations with defined idempotent replay semantics (e.g. GET/HEAD),
- * never for writes whose commit state is unknown. `afterRetry` is true when
- * our own fresh-stub retry also failed (indicating a prolonged outage). */
+ * Cloudflar
```

---

### Incident Patch 2: `6fcf8547` (2026-12-08)
**Commit Message**: Fix ChatRoom DO overload and SQLite outbox lock starvation (#1780)

* Fix ChatRoom DO overload and SQLite outbox lock starvation

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* Address sync review: separate ws/http backoff, atomic sync slot, and sleep-flush gate

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* Drain incremental_vacuum pragma rows and fence pre-reset R2 backups

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

---------

Co-authored-by: Wing <[REDACTED_EMAIL]>
Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

**File**: `crates/client/src/live/room.rs` (modified, +84/-24)
```diff
@@ -1316,16 +1316,43 @@ impl ChatHttp {
                 .await
                 .map_err(http_err)?;
             if !response.status().is_success() {
-                return Err(SyncError::Protocol(format!(
-                    "chat pull http {}",
-                    response.status()
-                )));
+                return Err(zeron_sync::http_status_error(
+                    "chat pull",
+                    response.status(),
+                    response.headers(),
+                ));
             }
             Ok(response.bytes().await.map_err(http_err)?.to_vec())
         })
     }
 }
 
+async fn push_row_http<F, Fut>(url: &str, bytes: Vec<u8>, get_token: F) -> Result<String, SyncError>
+where
+    F: FnOnce() -> Fut,
+    Fut: std::future::Future<Output = Result<String, SyncError>>,
+{
+    let _permit = zeron_sync::budget::shared()
+        .http(zeron_sync::budget::Priority::Interactive)
+        .await?;
+    let token = get_token().await?;
+    let response = crate::auth::http()
+        .post(url)
+        .bearer_auth(token)
+        .body(bytes)
+        .send()
+        .await
+        .map_err(http_err)?;
+    if !response.status().is_success() {
+        return Err(zeron_sync::http_status_error(
+            "chat push",
+            response.status(),
+            response.headers(),
+        ));
+    }
+    response.text().await.map_err(http_err)
+}
+
 impl ChatTransport for ChatHttp {
     fn fetch_rows(&self, after: u64) -> BoxFuture<'static, Result<Vec<u8>, SyncError>> {
         let reader = if self.relay { PullReader::Relay } else { PullReader::Stored };
@@ -1348,26 +1375,9 @@ impl ChatTransport for ChatHttp {
             urls::chat_push(&self.edge, &self.chat_id, &batch_id, &self.device_id),
             urls::encode(&lock(&self.host))
         );
-        Box::pin(async move {
-            let _permit = zeron_sync::budget::shared()
-                .http(zeron_sync::budget::Priority::Interactive)
-                .await?;
-            let token = bearer.get().await?;
-            let response = crate::auth::http()
-                .post(url)
-                .bearer_auth(token)
-                .body(bytes)
-                .send()
-                .await
-                .map_err(http_err)?;
-            if !response.status().is_success() {
-                return Err(SyncError::Protocol(format!(
-                    "chat push http {}",
-                    response.status()
-                )));
-            }
-            response.text().await.map_err(http_err)
-        })
+        Box::pin(
+            async move { push_row_http(&url, bytes, || async move { bearer.get().await }).await },
+        )
     }
 }
 
@@ -3838,4 +3848,54 @@ mod tests {
         assert_eq!(fetched, replacement);
         assert_eq!(seen_ranges.lock().unwrap().as_slice(), &[None, None]);
     }
+
+    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
+    async fn chat_http_push_maps_overloaded_503_and_429_retry_after_to_throttled() {
+        use tokio::io::{AsyncReadExt as _, AsyncWriteExt as _};
+
+        let listener = tokio::net::TcpListener::bind("127.0.0.1:0").await.unwrap();
+        let addr = listener.local_addr().unwrap();
+        let server = tokio::spawn(async move {
+            let replies = [
+                "HTTP/1.1 503 Service Unavailable\r\ncontent-type: application/json\r\nretry-after: 5\r\ncontent-length: 22\r\nconnection: close\r\n\r\n{\"error\":\"overloaded\"}",
+                "HTTP/1.1 429 Too Many Requests\r\ncontent-type: application/json\r\nretry-after: 7\r\ncontent-length: 17\r\nconnection: close\r\n\r\n{\"error\":\"quota\"}",
+            ];
+            for reply in replies {
+                let (mut stream, _) = listener.accept().await.unwrap();
+                let mut buf = vec![0u8; 4096];
+                let _ = stream.read(&mut buf).await;
+                let _ = stream.write_all(reply.as_bytes()).await;
+                let _ = stream.shutdown().await;
+            }
+        });
+
+        let url = format!("http://{addr}/chat2/chat-overload/rows?batchId=b1&device=dev-1");
+        let err503 = push_row_http(&url, vec![1, 2, 3], || async {
+            Ok("test-token".to_owned())
+        })
+        .await
+        .unwrap_err();
+        assert!(matches!(
+            err503,
+            SyncError::Throttled {
+                retry_after: Some(d),
+                ..
+            } if d == Duration::from_secs(5)
+        ));
+
+        let err429 = push_row_http(&url, vec![4, 5, 6], || async {
+            Ok("test-token".to_owned())
+        })
+        .await
+        .unwrap_err();
+        assert!(matches!(
+            err429,
+            SyncError::Throttled {
+                retry_after: Some(d),
+                ..
+            } if d == Duration::from_secs(7)
+        ));
+
+        server.await.unwrap();
+    }
 }
```

**File**: `crates/engine/src/chat2_host.rs` (modified, +10/-8)
```diff
@@ -542,10 +542,11 @@ impl EdgeChatTransport {
                 .await
                 .map_err(|e| SyncError::WebSocket(describe_http_error(e)))?;
             if !res.status().is_success() {
-                return Err(SyncError::Protocol(format!(
-                    "chat pull http {}",
-                    res.status()
-                )));
+                return Err(zeron_sync::http_status_error(
+                    "chat pull",
+                    res.status(),
+                    res.headers(),
+                ));
             }
             let bytes = res
                 .bytes()
@@ -592,10 +593,11 @@ impl zeron_sync::chat_client::ChatTransport for EdgeChatTransport {
                 .await
                 .map_err(|e| SyncError::WebSocket(describe_http_error(e)))?;
             if !res.status().is_success() {
-                return Err(SyncError::Protocol(format!(
-                    "chat push http {}",
-                    res.status()
-                )));
+                return Err(zeron_sync::http_status_error(
+                    "chat push",
+                    res.status(),
+                    res.headers(),
+                ));
             }
             res.text()
                 .await
```

**File**: `crates/sync/src/chat_client.rs` (modified, +137/-19)
```diff
@@ -20,6 +20,9 @@ const OFFLINE_PARK_RECHECK: Duration = Duration::from_secs(30);
 const PROBE_QUIET_DEFAULT: Duration = Duration::from_secs(900);
 const CHECKPOINT_FETCH_DEADLINE: Duration = Duration::from_secs(300);
 const QUOTA_RETRY: Duration = Duration::from_secs(5);
+const HTTP_THROTTLE_BASE: Duration = Duration::from_secs(5);
+const HTTP_THROTTLE_MIN: Duration = Duration::from_secs(1);
+const HTTP_THROTTLE_CAP: Duration = Duration::from_secs(60);
 pub const MAX_PUSH_BYTES: usize = 1024 * 1024 - 4096;
 
 #[derive(Clone, Copy, Debug)]
@@ -174,6 +177,20 @@ impl BinConnector for WsBinConnector {
             tracing::debug!("chat2 dial: connecting");
             let ws = crate::dial::connect_ws(&url).await.map_err(|e| {
                 crate::budget::shared().observe_error(&e);
+                if let tokio_tungstenite::tungstenite::Error::Http(resp) = &e {
+                    let code = resp.status().as_u16();
+                    if code == 429 || code == 503 {
+                        let retry_after = resp
+                            .headers()
+                            .get("retry-after")
+                            .and_then(|v| v.to_str().ok())
+                            .and_then(crate::types::parse_retry_after);
+                        return SyncError::Throttled {
+                            message: format!("ws http {code}"),
+                            retry_after,
+                        };
+                    }
+                }
                 SyncError::WebSocket(e.to_string())
             })?;
             drop(dial_permit);
@@ -480,6 +497,20 @@ pub struct ChatClient {
     relay: Option<crate::chat_relay::RelayHandle>,
 }
 
+#[derive(Default)]
+struct ThrottleBackoff {
+    until: Option<tokio::time::Instant>,
+    streak: u32,
+}
+
+struct SyncBusyGuard(Arc<std::sync::atomic::AtomicBool>);
+
+impl Drop for SyncBusyGuard {
+    fn drop(&mut self) {
+        self.0.store(false, std::sync::atomic::Ordering::Release);
+    }
+}
+
 #[derive(Default)]
 struct Flags {
     connected: std::sync::atomic::AtomicBool,
@@ -490,11 +521,56 @@ struct Flags {
     dial_seq: std::sync::atomic::AtomicU64,
     failed_dials: std::sync::atomic::AtomicU64,
     failing_since: Mutex<Option<tokio::time::Instant>>,
+    ws_backoff: Mutex<ThrottleBackoff>,
+    http_backoff: Mutex<ThrottleBackoff>,
     room_answer: std::sync::atomic::AtomicU8,
     socketless: std::sync::atomic::AtomicBool,
     room_relay_dirty: std::sync::atomic::AtomicBool,
 }
 
+fn note_throttle(backoff: &Mutex<ThrottleBackoff>, retry_after: Option<Duration>) -> Duration {
+    let mut state = lock(backoff);
+    let base = retry_after
+        .map(|d| d.clamp(HTTP_THROTTLE_MIN, HTTP_THROTTLE_CAP))
+        .unwrap_or(HTTP_THROTTLE_BASE);
+    let factor = 1u32.checked_shl(state.streak.min(4)).unwrap_or(u32::MAX);
+    let wait = base
+        .checked_mul(factor)
+        .unwrap_or(HTTP_THROTTLE_CAP)
+        .min(HTTP_THROTTLE_CAP);
+    state.streak = state.streak.saturating_add(1);
+    state.until = Some(tokio::time::Instant::now() + wait);
+    wait
+}
+
+fn clear_throttle(backoff: &Mutex<ThrottleBackoff>) {
+    let mut state = lock(backoff);
+    state.streak = 0;
+    state.until = None;
+}
+
+fn throttle_remaining(backoff: &Mutex<ThrottleBackoff>) -> Duration {
+    lock(backoff)
+        .until
+        .map(|until| until.saturating_duration_since(tokio::time::Instant::now()))
+        .unwrap_or(Duration::ZERO)
+}
+
+fn try_claim_offline_sync(
+    sync_busy: &Arc<std::sync::atomic::AtomicBool>,
+    flags: &Flags,
+) -> Option<SyncBusyGuard> {
+    use std::sync::atomic::Ordering::AcqRel;
+    if sync_busy.swap(true, AcqRel) {
+        return None;
+    }
+    let guard = SyncBusyGuard(sync_busy.clone());
+    if throttle_remaining(&flags.http_backoff) > Duration::ZERO {
+        return None;
+    }
+    Some(guard)
+}
+
 const FALLBACK_AFTER_FAILED_DIALS: u64 = 3;
 const FALLBACK_AFTER_FAILING_FOR: Duration = Duration::from_secs(30);
 const QUEUE_HOLD_WHILE_DIALING: Duration = Duration::from_secs(5);
@@ -1138,7 +1214,17 @@ impl Actor {
                         let _ = ready.send(Err(err));
                         return;
                     }
-                    tracing::warn!(error = %err, attempt, "chat2 dial failed; backing off");
+                    if let SyncError::Throttled { retry_after, .. } = &err {
+                        let wait = note_throttle(&self.flags.ws_backoff, *retry_after);
+                        tracing::warn!(
+                            error = %err,
+                            wait_ms = wait.as_millis() as u64,
+                            attempt,
+                            "chat2 dial throttled; backing off"
+                        );
+                    } else {
+                        tracing::warn!(error = %err, attempt, "chat2 dial failed; backing off");
+                    }
                     self.flags.failed_dials.fetch_add(1, std::sync::atomic::Orderin
```

**File**: `crates/sync/src/chat_client/tests.rs` (modified, +415/-0)
```diff
@@ -3768,3 +3768,418 @@ async fn take_undurable_on_teardown_waits_for_in_flight_rejection_handoff() {
         client.shutdown().await;
     }
 }
+
+#[test]
+fn http_status_error_classifies_overload_and_rate_limit_with_retry_after() {
+    let mut headers = reqwest::header::HeaderMap::new();
+    headers.insert(reqwest::header::RETRY_AFTER, "5".parse().unwrap());
+    let err = crate::http_status_error(
+        "chat push",
+        reqwest::StatusCode::SERVICE_UNAVAILABLE,
+        &headers,
+    );
+    assert!(matches!(
+        err,
+        SyncError::Throttled {
+            retry_after: Some(d),
+            ..
+        } if d == Duration::from_secs(5)
+    ));
+
+    headers.insert(reqwest::header::RETRY_AFTER, " 12 ".parse().unwrap());
+    let rate = crate::http_status_error(
+        "chat push",
+        reqwest::StatusCode::TOO_MANY_REQUESTS,
+        &headers,
+    );
+    assert!(matches!(
+        rate,
+        SyncError::Throttled {
+            retry_after: Some(d),
+            ..
+        } if d == Duration::from_secs(12)
+    ));
+
+    let empty = reqwest::header::HeaderMap::new();
+    let no_header = crate::http_status_error(
+        "chat push",
+        reqwest::StatusCode::SERVICE_UNAVAILABLE,
+        &empty,
+    );
+    assert!(matches!(
+        no_header,
+        SyncError::Throttled {
+            retry_after: None,
+            ..
+        }
+    ));
+
+    let internal = crate::http_status_error(
+        "chat push",
+        reqwest::StatusCode::INTERNAL_SERVER_ERROR,
+        &headers,
+    );
+    assert!(matches!(internal, SyncError::Protocol(_)));
+}
+
+struct ThrottledPushTransport {
+    pushes: Arc<std::sync::atomic::AtomicUsize>,
+    pulls: Arc<std::sync::atomic::AtomicUsize>,
+    fail_times: usize,
+    retry_after: Option<Duration>,
+}
+
+impl ChatTransport for ThrottledPushTransport {
+    fn fetch_rows(&self, _after: u64) -> BoxFuture<'static, Result<Vec<u8>, SyncError>> {
+        self.pulls.fetch_add(1, std::sync::atomic::Ordering::SeqCst);
+        Box::pin(async { Ok(Vec::new()) })
+    }
+
+    fn push(
+        &self,
+        batch_id: String,
+        _bytes: Vec<u8>,
+    ) -> BoxFuture<'static, Result<String, SyncError>> {
+        let attempt = self
+            .pushes
+            .fetch_add(1, std::sync::atomic::Ordering::SeqCst);
+        let fail = attempt < self.fail_times;
+        let retry_after = self.retry_after;
+        Box::pin(async move {
+            if fail {
+                Err(SyncError::Throttled {
+                    message: "chat push http 503 Service Unavailable".into(),
+                    retry_after,
+                })
+            } else {
+                Ok(serde_json::json!({ "batchId": batch_id, "seq": 1, "dup": false }).to_string())
+            }
+        })
+    }
+}
+
+struct SeededPushSink(Vec<(String, Vec<u8>)>);
+
+impl ChatDocSink for SeededPushSink {
+    fn pending_updates(&self) -> Result<Vec<(String, Vec<u8>)>, String> {
+        Ok(self.0.clone())
+    }
+    fn apply_row(&self, _bytes: &[u8], _cursor: u64) -> RowImportOutcome {
+        RowImportOutcome::Applied
+    }
+    fn apply_checkpoint(&self, _bytes: &[u8], _cursor: u64) -> Result<(), String> {
+        Ok(())
+    }
+    fn contains_frontier(&self, _frontier: &[u8]) -> bool {
+        true
+    }
+    fn advance_cursor(&self, _cursor: u64) {}
+}
+
+#[tokio::test(start_paused = true)]
+async fn throttled_http_push_backs_off_exponentially_respecting_retry_after_and_skips_pull() {
+    use std::sync::atomic::Ordering::SeqCst;
+
+    let sink = Arc::new(SeededPushSink(vec![("b1".into(), vec![1, 2, 3])]));
+    let (fetch, _) = fetcher(b"");
+    let pushes = Arc::new(std::sync::atomic::AtomicUsize::new(0));
+    let pulls = Arc::new(std::sync::atomic::AtomicUsize::new(0));
+    let transport = Arc::new(ThrottledPushTransport {
+        pushes: pushes.clone(),
+        pulls: pulls.clone(),
+        fail_times: 2,
+        retry_after: Some(Duration::from_secs(5)),
+    });
+    let client = ChatClient::connect_full(
+        connector(Vec::new()),
+        sink,
+        fetch,
+        "dev-a",
+        0,
+        ChatTuning::default(),
+        Some(transport),
+        None,
+    )
+    .await
+    .unwrap();
+
+    tokio::time::sleep(Duration::from_secs(4)).await;
+    assert_eq!(pushes.load(SeqCst), 1);
+    assert_eq!(pulls.load(SeqCst), 0);
+
+    tokio::time::sleep(Duration::from_secs(12)).await;
+    assert_eq!(pushes.load(SeqCst), 2);
+    assert_eq!(pulls.load(SeqCst), 0);
+
+    tokio::time::sleep(Duration::from_secs(24)).await;
+    assert_eq!(pushes.load(SeqCst), 3);
+    assert!(pulls.load(SeqCst) >= 1);
+    assert_eq!(client.stats().pending_pushes, 0);
+
+    client.shutdown().await;
+}
+
+struct ThrottledConnector {
+    dials: Arc<std::sync::atomic::AtomicUsize>,
+    retry_after: Option<Duration>,
+}
+
+impl BinConnector for ThrottledConnector {
+    fn connect(&self) -> BoxFuture<'static, Result<BinPipe, SyncError>>
```

**File**: `crates/sync/src/lib.rs` (modified, +3/-1)
```diff
@@ -23,4 +23,6 @@ pub use registry::{
 };
 pub use store::{DocsStore, PendingSidecarCorrection, StoreError};
 pub use store_recovery::{Recovery as StoreRecovery, corruption_seen, marker_path as store_check_marker, request_check as request_store_check};
-pub use types::{RoomStatsSnapshot, StaticUrl, SyncError, UrlProvider};
+pub use types::{
+    RoomStatsSnapshot, StaticUrl, SyncError, UrlProvider, http_status_error, parse_retry_after,
+};
```

**File**: `crates/sync/src/store.rs` (modified, +502/-63)
```diff
@@ -135,6 +135,9 @@ const VACUUM_MIN_FREE_BYTES: i64 = 32 * 1024 * 1024;
 const VACUUM_MIN_FREE_DENOMINATOR: i64 = 4;
 
 const MAINTENANCE_BUSY_TIMEOUT: Duration = Duration::from_millis(250);
+const MAINTENANCE_YIELD_BUSY_TIMEOUT: Duration = Duration::from_millis(50);
+const SLEEP_FLUSH_MAINTENANCE_WAIT: Duration = Duration::from_secs(5);
+const INCREMENTAL_VACUUM_PAGES: i64 = 256;
 
 fn is_sqlite_busy(err: &rusqlite::Error) -> bool {
     matches!(
@@ -238,25 +241,38 @@ fn sqlite_busy_err() -> rusqlite::Error {
 fn retry_locked_conn<T>(
     mutex: &TimedMutex<Connection>,
     deadline: Duration,
+    before_lock: impl Fn(),
+    after_lock_yield: impl Fn() -> bool,
+    busy_cap: impl Fn() -> Option<Duration>,
+    on_busy: impl Fn(),
     op: &mut impl FnMut(&mut Connection) -> rusqlite::Result<T>,
 ) -> Result<T, StoreError> {
     let deadline_at = Instant::now() + deadline;
     let mut backoff = BUSY_RETRY_INITIAL_BACKOFF;
     let mut last_busy: Option<rusqlite::Error> = None;
+    let mut yielded = false;
     loop {
+        before_lock();
         let Some(mut conn) = mutex.try_lock_until(deadline_at) else {
             return Err(last_busy.unwrap_or_else(sqlite_busy_err).into());
         };
+        if !yielded && after_lock_yield() {
+            yielded = true;
+            drop(conn);
+            continue;
+        }
         let remaining = deadline_at.saturating_duration_since(Instant::now());
         if remaining.is_zero() {
             return Err(last_busy.unwrap_or_else(sqlite_busy_err).into());
         }
-        let guard = BusyTimeoutRestore::bounded(&mut conn, remaining);
+        let attempt_cap = busy_cap().map_or(remaining, |cap| remaining.min(cap));
+        let guard = BusyTimeoutRestore::bounded(&mut conn, attempt_cap);
         match op(guard.conn) {
             Ok(value) => return Ok(value),
             Err(err) if is_sqlite_busy(&err) => {
                 drop(guard);
                 drop(conn);
+                on_busy();
                 let left = deadline_at.saturating_duration_since(Instant::now());
                 if left <= backoff {
                     return Err(err.into());
@@ -279,13 +295,6 @@ struct BusyTimeoutRestore<'a> {
 }
 
 impl<'a> BusyTimeoutRestore<'a> {
-    fn always(conn: &'a mut Connection) -> Self {
-        Self {
-            conn,
-            restore_to: Some(STORE_BUSY_TIMEOUT),
-        }
-    }
-
     fn bounded(conn: &'a mut Connection, remaining: Duration) -> Self {
         if remaining >= STORE_BUSY_TIMEOUT {
             return Self {
@@ -322,21 +331,86 @@ impl Drop for BusyTimeoutRestore<'_> {
     }
 }
 
-struct OutboxWaiterGuard<'a>(&'a (Mutex<usize>, Condvar));
+struct OutboxGate {
+    waiters: usize,
+    sleep_flushes: usize,
+    maintenance: Option<rusqlite::InterruptHandle>,
+}
+
+struct OutboxWaiterGuard<'a>(&'a (Mutex<OutboxGate>, Condvar));
 
 impl<'a> OutboxWaiterGuard<'a> {
-    fn enter(gate: &'a (Mutex<usize>, Condvar)) -> Self {
-        let mut count = gate.0.lock().unwrap_or_else(PoisonError::into_inner);
-        *count += 1;
+    fn enter(gate: &'a (Mutex<OutboxGate>, Condvar)) -> Self {
+        let mut state = gate.0.lock().unwrap_or_else(PoisonError::into_inner);
+        state.waiters += 1;
+        if let Some(handle) = &state.maintenance {
+            handle.interrupt();
+        }
         Self(gate)
     }
 }
 
 impl Drop for OutboxWaiterGuard<'_> {
     fn drop(&mut self) {
-        let mut count = self.0.0.lock().unwrap_or_else(PoisonError::into_inner);
-        *count = count.saturating_sub(1);
-        if *count == 0 {
+        let mut state = self.0.0.lock().unwrap_or_else(PoisonError::into_inner);
+        state.waiters = state.waiters.saturating_sub(1);
+        if state.waiters == 0 {
+            self.0.1.notify_all();
+        }
+    }
+}
+
+struct MaintenanceGuard<'a>(&'a (Mutex<OutboxGate>, Condvar));
+
+impl<'a> MaintenanceGuard<'a> {
+    fn try_enter(gate: &'a (Mutex<OutboxGate>, Condvar), conn: &Connection) -> Option<Self> {
+        let mut state = gate.0.lock().unwrap_or_else(PoisonError::into_inner);
+        if state.waiters > 0 || state.sleep_flushes > 0 || state.maintenance.is_some() {
+            return None;
+        }
+        state.maintenance = Some(conn.get_interrupt_handle());
+        Some(Self(gate))
+    }
+}
+
+impl Drop for MaintenanceGuard<'_> {
+    fn drop(&mut self) {
+        let mut state = self.0.0.lock().unwrap_or_else(PoisonError::into_inner);
+        state.maintenance = None;
+        self.0.1.notify_all();
+    }
+}
+
+struct SleepFlushGuard<'a>(&'a (Mutex<OutboxGate>, Condvar));
+
+impl<'a> SleepFlushGuard<'a> {
+    fn enter(gate: &'a (Mutex<OutboxGate>, Condvar)) -> Self {
+        let mut state = gate.0.lock().unwrap_or_else(PoisonError::into_inner);
+        state.sleep_flushes += 1;
+        let deadline = Instant::now() + SLEEP_FLUSH_MAINTENANCE_WAIT;
+        while let Some(handle) = &state.maintenance {
+            handle.interrupt();
+  
```

**File**: `crates/sync/src/types.rs` (modified, +34/-0)
```diff
@@ -14,6 +14,11 @@ pub enum SyncError {
     Auth(String),
     #[error("temporarily unavailable: {0}")]
     TemporarilyUnavailable(String),
+    #[error("throttled: {message}")]
+    Throttled {
+        message: String,
+        retry_after: Option<std::time::Duration>,
+    },
     /// The server read the request and refused what it carries (HTTP 400
     /// or 413): sending the same thing again gets the same answer. Holds
     /// the response body.
@@ -23,6 +28,35 @@ pub enum SyncError {
     Closed,
 }
 
+pub fn parse_retry_after(raw: &str) -> Option<std::time::Duration> {
+    raw.trim()
+        .parse::<u64>()
+        .ok()
+        .map(std::time::Duration::from_secs)
+}
+
+pub fn http_status_error(
+    label: &str,
+    status: reqwest::StatusCode,
+    headers: &reqwest::header::HeaderMap,
+) -> SyncError {
+    let message = format!("{label} http {status}");
+    if status == reqwest::StatusCode::TOO_MANY_REQUESTS
+        || status == reqwest::StatusCode::SERVICE_UNAVAILABLE
+    {
+        let retry_after = headers
+            .get(reqwest::header::RETRY_AFTER)
+            .and_then(|v| v.to_str().ok())
+            .and_then(parse_retry_after);
+        SyncError::Throttled {
+            message,
+            retry_after,
+        }
+    } else {
+        SyncError::Protocol(message)
+    }
+}
+
 pub trait UrlProvider: Send + Sync + 'static {
     fn url(&self) -> BoxFuture<'static, Result<String, SyncError>>;
 }
```

**File**: `edge/src/auth-routes.ts` (modified, +5/-2)
```diff
@@ -1,7 +1,7 @@
 import { bearerFromRequest, verifyToken } from "./auth";
 import { forgetCard } from "./card-cache";
 import type { Env } from "./env";
-import { captureWorkerError, purgeUserErrors, TransientDurableObjectError } from "./errors";
+import { captureWorkerError, OverloadedDurableObjectError, purgeUserErrors, TransientDurableObjectError } from "./errors";
 import { cleanImage } from "./image-check";
 import { nameProblem, orgNameProblem } from "./names";
 import { MAX_LIVE_STEP_UPS, STEP_UP_TTL_MS, newStepUpToken, stepUpHash, stepUpRequired } from "./step-up";
@@ -392,7 +392,10 @@ const putImage = async (
             method: request.method,
             path: url.pathname,
             host: url.hostname,
-            severity: rollbackErr instanceof TransientDurableObjectError ? "warning" : "error"
+            severity:
+              rollbackErr instanceof TransientDurableObjectError || rollbackErr instanceof OverloadedDurableObjectError
+                ? "warning"
+                : "error"
           })
         );
       }
```

---

### Incident Patch 3: `2b7044f8` (2026-12-09)
**Commit Message**: fix(zgx): resolve v0.3.27 Desktop Luau UI crashes and 64-pass layout oscillations (#1793)

* fix(zgx): resolve v0.3.27 Luau UI stability bugs (literal braces, userdata state, tooltips, file tree, layout oscillation)

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* fix(zgx): normalize Dropdown MessageUd before search/keying and strengthen resize/fold regressions

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* fix(zgx): re-evaluate latched visibility chunks/runs on scroll or viewport change and test Transcript run virtualization

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* fix(zgx): recheck latched chunks after resize during reset window and exclude detached FileTree nodes from drag exports

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

---------

Co-authored-by: Wing <[REDACTED_EMAIL]>
Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

**File**: `apps/zgx/tests/v0327_luau_stability.rs` (added, +220/-0)
```diff
@@ -0,0 +1,220 @@
+use std::path::PathBuf;
+
+use zgx_script::{ScriptHost, Value, testing::TestApp};
+
+fn ui_dir() -> PathBuf {
+    std::env::var_os("ZERON_ZGX_TEST_UI")
+        .map(PathBuf::from)
+        .unwrap_or_else(|| PathBuf::from(env!("CARGO_MANIFEST_DIR")).join("ui"))
+}
+
+fn mount_fixture() -> TestApp {
+    let app = TestApp::new(|runtime| {
+        let host = ScriptHost::new(runtime, ui_dir().join("v0327_luau_stability_fixture.luau"));
+        host.window_size(runtime.signal((1000., 1200.)));
+        host
+    });
+    app.ui.scene.borrow_mut().resize(1000., 1200.);
+    app.frames(30);
+    assert_eq!(app.error(), None, "v0327_luau_stability_fixture failed on mount");
+    app
+}
+
+#[test]
+fn literal_braces_and_long_roll_text_never_crash() {
+    let mut app = mount_fixture();
+
+    // Exact telemetry payload pattern from err_14c0f558f51680d1
+    let python_cmd = "Working 1m 11s: Ran cd /repo && python -c \"mod+=f'\\t{k} = {art[k]},\\n'\"";
+    app.host.set_state("v0327_roll_text", Value::from(python_cmd)).unwrap();
+    app.frames(20);
+    assert_eq!(app.error(), None, "RollText crashed on Python f-string braces");
+
+    let json_braces = r#"JSON {"user": "{uid}", "fmt": "{:?}"} and ${SHELL_VAR}"#;
+    app.host.set_state("v0327_brace_text", Value::from(json_braces)).unwrap();
+    app.host.set_state("v0327_roll_text", Value::from(json_braces)).unwrap();
+    app.frames(25);
+    assert_eq!(app.error(), None, "dynamic text components crashed on JSON/shell braces");
+
+    let tree = app.tree();
+    assert!(
+        tree.contains(r#"JSON {\"user\": \"{uid}\", \"fmt\": \"{:?}\"} and ${SHELL_VAR}"#),
+        "literal brace text was missing or mangled in tree:\n{tree}"
+    );
+    assert!(
+        tree.contains("Body with {unknown_var} and {:?}"),
+        "Banner body literal brace text missing:\n{tree}"
+    );
+    assert!(
+        tree.contains("Static tip with {k} and {art[k]}"),
+        "Tooltip literal brace text missing:\n{tree}"
+    );
+
+    // 1,500-char transition should bypass per-glyph roll animation cleanly (no time budget crash)
+    let long_cmd = format!(
+        "Working 2m 05s: --format '{{k}}={{art[k]}}' {}",
+        "echo segment_payload ".repeat(70)
+    );
+    assert!(long_cmd.len() > 1400);
+    app.host.set_state("v0327_roll_text", Value::from(long_cmd.as_str())).unwrap();
+    app.frames(20);
+    assert_eq!(app.error(), None, "long RollText transition exceeded budget or errored");
+    assert!(
+        app.tree().contains("--format '{k}={art[k]}'"),
+        "long RollText did not settle to final literal string"
+    );
+}
+
+#[test]
+fn userdata_messages_and_function_tooltips_mount_cleanly() {
+    let mut app = mount_fixture();
+
+    // Open Dropdown containing MessageUd fields in items computed state and search it
+    app.host.set_state("v0327_dropdown_open", Value::Num(1.)).unwrap();
+    app.frames(20);
+    assert_eq!(app.error(), None, "Dropdown with MessageUd item fields errored");
+    let tree = app.tree();
+    assert!(tree.contains("English"), "Dropdown localized label missing:\n{tree}");
+    assert!(tree.contains("Choice {k}"), "Dropdown literal brace item missing:\n{tree}");
+    assert!(tree.contains("Desc ${var}"), "Dropdown literal brace description missing:\n{tree}");
+
+    // Typing a query must normalize localized items before string.lower / key generation
+    app.type_text(r#"role:textbox "Filter messages…""#, "eng");
+    app.frames(20);
+    assert_eq!(app.error(), None, "searching Dropdown with MessageUd items errored");
+    let filtered = app.tree();
+    assert!(filtered.contains("English"), "filtered Dropdown should keep matching localized item:\n{filtered}");
+    assert!(!filtered.contains("Choice {k}"), "filtered Dropdown should exclude non-matching item:\n{filtered}");
+    app.keys("Escape");
+    app.frames(15);
+
+    // Open CommandPalette with MessageUd title in breadcrumb computed state
+    app.host.set_state("v0327_palette_open", Value::Bool(true)).unwrap();
+    app.frames(20);
+    assert_eq!(app.error(), None, "CommandPalette with MessageUd title errored");
+    let tree = app.tree();
+    assert!(tree.contains("Command {k}"), "CommandPalette literal brace item missing:\n{tree}");
+}
+
+#[test]
+fn file_tree_survives_deleted_and_detached_nodes() {
+    let app = mount_fixture();
+
+    for action in ["delete_alpha", "detach_parent_mid_render", "delete_nested"] {
+        app.host.set_state("v0327_tree_action", Value::from(action)).unwrap();
+        app.frames(20);
+        assert_eq!(app.error(), None, "FileTree errored after {action}");
+    }
+}
+
+#[test]
+fn composer_transcript_and_markdown_do_not_oscillate_across_resizes() {
+    let mut app = mount_fixture();
+
+    // Verify Composer starts unfolded at wide width
+    let wide_access_w = app.bounds(r#"#sec-composer >> role:button "Access""#).width;
+    assert!(
+        wide_access_w > 60.0,
+        "Composer Access chip should start u
```

**File**: `apps/zgx/ui/ds/badge.luau` (modified, +5/-3)
```diff
@@ -2,6 +2,7 @@ local Icon = require("@self/icon")
 local control = require("@self/control")
 local locale = require("@self/locale")
 local FadeText = require("@self/fade_text")
+local Tooltip = require("@self/tooltip")
 
 local M = {}
 
@@ -20,7 +21,7 @@ export type Props = {
 	dot: boolean?,
 	tabular: boolean?,
 	mono: boolean?,
-	tooltip: string?,
+	tooltip: (string | Message | Node | (() -> string) | false)?,
 	class: string?,
 	tooltip_delay: number?,
 	max_w: number?,
@@ -110,6 +111,7 @@ function M.Badge(props: Props): Node
 		else
 			table.insert(children, ui.text {
 				text,
+				literal = true,
 				text_size = size.text,
 				weight = "$font.weight.medium",
 				tabular = props.tabular,
@@ -139,7 +141,7 @@ function M.Badge(props: Props): Node
 		border_color = if look == "outline" then ink else nil,
 		class = props.class,
 		max_w = props.max_w,
-		tooltip = props.tooltip,
+		tooltip = Tooltip.of(props.tooltip),
 		tooltip_delay = props.tooltip_delay,
 		label = props.label,
 		table.unpack(children),
@@ -219,7 +221,7 @@ function M.Tag(props: TagProps): Node
 		end,
 		if props.hue then ui.div { w = 8, h = 8, rounded = "$radius.full", shrink = 0, bg = `$palette.{props.hue}.500` } else nil,
 		if props.icon then ui.div { shrink = 0, y = -0.5, Icon { name = props.icon, size = if sm then 12 else 14 } } else nil,
-		ui.text { props[1], text_size = if sm then "$font.size.xs" else "$font.size.sm", weight = "$font.weight.medium" },
+		ui.text { props[1], literal = true, text_size = if sm then "$font.size.xs" else "$font.size.sm", weight = "$font.weight.medium" },
 		remove,
 	}
 end
```

**File**: `apps/zgx/ui/ds/banner.luau` (modified, +3/-1)
```diff
@@ -79,6 +79,7 @@ function M.Callout(props: Props): Node
 		gap = "$zeron.space.hair",
 		ui.text {
 			props.title,
+			literal = true,
 			text_size = "$font.size.md",
 			line_height = "$font.line.md",
 			weight = "$font.weight.medium",
@@ -88,6 +89,7 @@ function M.Callout(props: Props): Node
 		if props.body
 			then ui.text {
 				props.body,
+				literal = true,
 				text_size = "$font.size.md",
 				line_height = "$font.line.md",
 				color = "$text.secondary",
@@ -140,7 +142,7 @@ function M.Banner(props: Props): Node
 			min_w = 0,
 			gap = "$space.2",
 			items = "center",
-			ui.text { props.title, shrink = 0, text_size = "$font.size.md", weight = "$font.weight.medium", color = "$text.primary" },
+			ui.text { props.title, literal = true, shrink = 0, text_size = "$font.size.md", weight = "$font.weight.medium", color = "$text.primary" },
 			if props.body
 				then FadeText { props.body, grow = 1, text_size = "$font.size.md", color = "$text.secondary" }
 				else nil,
```

**File**: `apps/zgx/ui/ds/button.luau` (modified, +9/-1)
```diff
@@ -82,11 +82,19 @@ local INK: { [string]: string } = {
 local SPIN: { [string]: number } = { sm = 12, md = 14, lg = 16 }
 
 local status = require("@self/status")
+local Tooltip = require("@self/tooltip")
+local icon_button = require("@self/icon_button")
 
 return function(props: Props): Node
 	local p = table.clone(props) :: any
 	p.variants = recipe { tone = props.tone, size = props.size, shape = props.shape, icon = props.icon }
-	p.tone, p.size, p.shape, p.icon, p.busy = nil, nil, nil, nil, nil
+	p.tone, p.size, p.shape, p.icon, p.busy, p.tooltip_side = nil, nil, nil, nil, nil, nil
+	if props.tooltip ~= nil then
+		p.tooltip = Tooltip.of(props.tooltip)
+	end
+	if p.tooltip and (props :: any).tooltip_side ~= nil and p.tooltip_placement == nil then
+		p.tooltip_placement = icon_button.placement((props :: any).tooltip_side)
+	end
 	local given = props.busy
 	if given == nil then
 		return ui.button(p)
```

**File**: `apps/zgx/ui/ds/chart.luau` (modified, +1/-1)
```diff
@@ -311,7 +311,7 @@ return ui.component(function(props: Props): Node
 					return if hovered:get() > 0 and h > 0 then h else nil
 				end,
 				on_resize = function(size: { w: number, h: number })
-					if hovered:peek() == 0 then
+					if hovered:peek() == 0 and math.abs(resting:peek() - size.h) >= 0.5 then
 						resting:set(size.h)
 					end
 				end,
```

**File**: `apps/zgx/ui/ds/checkbox.luau` (modified, +2/-0)
```diff
@@ -115,6 +115,7 @@ local Checkbox = ui.component(function(props: Props): Node
 			grow = 1,
 			ui.text {
 				label,
+				literal = true,
 				text_size = "$font.size.md",
 				line_height = "$font.line.md",
 				color = "$text.primary",
@@ -123,6 +124,7 @@ local Checkbox = ui.component(function(props: Props): Node
 			if props.description
 				then ui.text {
 					props.description,
+					literal = true,
 					text_size = "$font.size.sm",
 					line_height = "$font.line.sm",
 					color = "$text.tertiary",
```

**File**: `apps/zgx/ui/ds/code_editor.luau` (modified, +5/-2)
```diff
@@ -2676,10 +2676,13 @@ return ui.component(function(props: Props): Node
 			w_full = true,
 			h_full = true,
 			on_resize = function(size, el)
-				if size.h ~= room:peek().h then
+				local prev = room:peek()
+				if math.abs(size.h - prev.h) >= 0.5 then
 					point_at(nil)
 				end
-				room:set({ w = size.w, h = size.h })
+				if math.abs(size.w - prev.w) >= 0.5 or math.abs(size.h - prev.h) >= 0.5 then
+					room:set({ w = size.w, h = size.h })
+				end
 				viewport_el = el
 			end,
 			ui.div {
```

**File**: `apps/zgx/ui/ds/command_palette.luau` (modified, +11/-10)
```diff
@@ -1254,7 +1254,7 @@ local Body = ui.component(function(props: Props & { recent_state: State<{ string
 			end,
 			ui.text {
 				function(): string
-					return props.root.title or ""
+					return control.text(props.root.title) or ""
 				end,
 				literal = true,
 				pl = "$zeron.space.tight",
@@ -1269,7 +1269,7 @@ local Body = ui.component(function(props: Props & { recent_state: State<{ string
 			local d = depth:get()
 			if scoped or d > 1 then
 				for i = if scoped then 2 else 1, d do
-					table.insert(out, stack[i].page.title)
+					table.insert(out, control.text(stack[i].page.title) or "")
 				end
 			end
 			return out
@@ -1323,7 +1323,7 @@ local Body = ui.component(function(props: Props & { recent_state: State<{ string
 			label = locale.t("ds.command_palette.search"),
 			placeholder = function(): string
 				depth:get()
-				return page().placeholder or locale.s("ds.command_palette.placeholder")
+				return control.text(page().placeholder) or locale.s("ds.command_palette.placeholder")
 			end,
 			placeholder_color = "$text.tertiary",
 			grow = 1,
@@ -1450,7 +1450,7 @@ local Body = ui.component(function(props: Props & { recent_state: State<{ string
 		if not said then
 			return nil
 		end
-		return ui.text { said, shrink = 0, text_size = "$font.size.xs", color = "$text.tertiary", tabular = true }
+		return ui.text { said, literal = true, shrink = 0, text_size = "$font.size.xs", color = "$text.tertiary", tabular = true }
 	end
 	local function tag(text: string): Node
 		return ui.row {
@@ -1460,7 +1460,7 @@ local Body = ui.component(function(props: Props & { recent_state: State<{ string
 			items = "center",
 			rounded = "$radius.sm",
 			bg = "$zeron.secondary.bg",
-			ui.text { text, text_size = "$font.size.xs", color = "$text.tertiary" },
+			ui.text { text, literal = true, text_size = "$font.size.xs", color = "$text.tertiary" },
 		}
 	end
 	local function live(id: string, key: string, text: string, style: TextStyle): Node
@@ -1610,7 +1610,7 @@ local Body = ui.component(function(props: Props & { recent_state: State<{ string
 				table.insert(content, glyph(item))
 				table.insert(content, live(item.id, "label", item.label, { text_size = "$font.size.md", color = "$text.primary", grow = 1 }))
 				if item.hint then
-					table.insert(content, ui.text { item.hint, shrink = 0, text_size = "$font.size.sm", color = "$text.tertiary" })
+					table.insert(content, ui.text { item.hint, literal = true, shrink = 0, text_size = "$font.size.sm", color = "$text.tertiary" })
 				end
 				if item.shortcut then
 					table.insert(content, Kbd { keys = item.shortcut, tone = "quiet" })
@@ -1718,7 +1718,7 @@ local Body = ui.component(function(props: Props & { recent_state: State<{ string
 		elseif d > 1 then
 			return {
 				title = locale.s("ds.command_palette.empty.no_matches"),
-				hint = locale.s("ds.command_palette.empty.nothing_in_page", { title = p.title, q = q }),
+				hint = locale.s("ds.command_palette.empty.nothing_in_page", { title = control.text(p.title) or "", q = q }),
 			}
 		end
 		return {
@@ -1749,8 +1749,9 @@ local Body = ui.component(function(props: Props & { recent_state: State<{ string
 		},
 		ui.text {
 			function(): string
-				return string.upper(note().title)
+				return string.upper(control.text(note().title) or "")
 			end,
+			literal = true,
 			font = "$font.mono",
 			text_size = "$font.size.xs",
 			letter_spacing = 1,
@@ -1760,7 +1761,7 @@ local Body = ui.component(function(props: Props & { recent_state: State<{ string
 			return note().hint ~= nil
 		end, Text {
 			function(): string
-				return note().hint or ""
+				return control.text(note().hint) or ""
 			end,
 			style = "caption",
 			tone = "tertiary",
@@ -1806,7 +1807,7 @@ local Body = ui.component(function(props: Props & { recent_state: State<{ string
 			items = "center",
 			shrink = 0,
 			keys,
-			ui.text { what, text_size = "$font.size.xs", color = if strong then "$text.secondary" else "$text.tertiary" },
+			ui.text { what, literal = true, text_size = "$font.size.xs", color = if strong then "$text.secondary" else "$text.tertiary" },
 		}
 	end
 	local footer = ui.row {
```

#### Recent Merged Pull Requests:
- **PR #1805** (2026-12-09): fix(zgx): stop markdown tables from getting extra blank vertical space (zeronsh/zgx#2667) (@zeronsh[bot])
- **PR #1803** (2026-12-09): engine: allow remote AddAgentApiKey from peers without a registered signing key (@wingleeio)
- **PR #1801** (2026-12-09): Edge tests: the large-checkpoint backup test gets 120 s (@wingleeio)
- **PR #1798** (2026-12-09): Zeron 0.3.28 (@wingleeio)
- **PR #1795** (2026-12-09): Pin zgx with high-refresh smooth scrolling fixes (zeronsh/zgx#2644) (@wingleeio)
- **PR #1793** (2026-12-09): fix(zgx): resolve v0.3.27 Desktop Luau UI crashes and 64-pass layout oscillations (@zeronsh[bot])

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

## X. edge): harden DeviceRoom DO load, CF internal DO errors, and error fingerprintin

**RULE**:
When implementing operations in `edge/migrations/0011_reclassify_cf_do_internal_warnings.sql`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zeronsh/zeron. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e86b4b07`: edge): harden DeviceRoom DO load, CF internal DO errors, and error fingerprinting. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `edge/migrations/0011_reclassify_cf_do_internal_warnings.sql`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
-- Reclassify existing Edge Durable Object opaque Cloudflare internal error
-- issues (`Error: internal error; reference = <ref>`) from `error` to `warning`
-- for strictly DO-only routes (excluding Vault service bindings and
-- mixed-binding routes such as `/auth/me*`, `/auth/orgs*`, `/cards/:username`,
-- `/c/:username*`, and `/@:username*` that also call R2, Cache API, WorkOS,
-- Browser Rendering, or D1). Historical `error_events` rows remain unchanged.
--
-- Rollout note: `edge/scripts/card-assets.mjs` applies pending D1 migrations
-- before `wrangler deploy`. Post-deploy classified DO errors use the distinct
-- `CloudflareInternalDurableObjectError` message prefix (so they never collide
-- with unclassified non-DO errors on mixed-binding routes). `error_backfills`
-- tracks a single bounded, PK-cursored post-cutover pass in
-- `runErrorRetentionCron` (`ready_after` starts NULL at migration time and is
-- armed to cutover observation + 1 hour only once the newly deployed Worker is
-- executing scheduled triggers, so a failed or delayed deploy never consumes
-- the grace period; once eligible, <= 500 rows are examined per invocation and
-- the backfill stops permanently once `d
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e86b4b07` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
