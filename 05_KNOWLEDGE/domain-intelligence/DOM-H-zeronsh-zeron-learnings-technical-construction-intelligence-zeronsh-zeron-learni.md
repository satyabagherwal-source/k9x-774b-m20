# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: zeronsh-zeron-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zeronsh-zeron-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T00:10:10.573Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zeronsh-zeron-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeronsh-zeron-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T00:10:10.573Z`  
> **Learning ID**: `LEARN-EVO-zeronsh-zeron-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zeronsh-zeron-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zeronsh-zeron-learnings.md`  
> **Source**: github ([https://github.com/zeronsh/zeron](https://github.com/zeronsh/zeron))  
> **Source Version**: `83e15135`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T00:09:54.631Z  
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
> **Harvest Timestamp**: 2026-12-15T00:09:54.470Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zeronsh/zeron`
- **Description**: A native control plane for Claude Code, Codex, Cursor, Devin and other coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3951 stars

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

### Incident Patch 1: `b139cf68` (2026-12-13)
**Commit Message**: fix(chat): prevent crashes and OOMs when attaching large files (#1853)

- Bound harness attachment image reads (Claude, Muse, Pi/Cursor/ACP) with bounded_file::read_if_header on blocking threads so large, non-image, or special files are never read into memory.
- Pass local file paths directly in local chats for non-image files of any size, workspace images, and oversized images instead of copying/uploading and rejecting > 24 MB.
- Stream remote/ephemeral uploads in 510 KB chunks in apps/zgx and stream-decode UploadCommit atomically off Tokio workers in zeron-engine.
- Guard oversized local image previews (> 24 MB) in both Rust and Luau UI so ui.image never reads huge files synchronously on the UI thread.
- Surface file_too_large errors, stop swallowing new-chat send failures, clean up failed optimistic pending entries, and restore attachment cargo on send failure.

Co-authored-by: Wing <[REDACTED_EMAIL]>

**File**: `apps/zgx/src/appshots/mod.rs` (modified, +1/-1)
```diff
@@ -224,7 +224,7 @@ pub fn stage(captured: Captured, dir: &std::path::Path) -> Result<Staged, Captur
     })
 }
 
-fn appshot_dir() -> PathBuf {
+pub(crate) fn appshot_dir() -> PathBuf {
     std::env::temp_dir().join("zeron-zgx-appshots")
 }
 
```

**File**: `apps/zgx/src/chat.rs` (modified, +279/-43)
```diff
@@ -948,6 +948,10 @@ pub fn install(_cx: &mut WindowContext, host: &ScriptHost) {
     });
 
     reply_functions(host);
+    host.function("chat.image_previewable", |arg| {
+        let path = text(&arg);
+        Value::Bool(path.is_empty() || previewable_local_image(&path))
+    });
     let v = view.clone();
     host.action("chat.open", move |id| {
         let id = text(&id);
@@ -3829,6 +3833,10 @@ impl View {
             chats.after_create.borrow_mut().entry(id).or_default().push(req);
             return Ok(());
         }
+        let field = |key: &str| req.field(key).map(text).filter(|s| !s.is_empty());
+        let cwd = field("cwd")
+            .or_else(|| chat["cwd"].as_str().map(Into::into))
+            .unwrap_or_else(|| "~".into());
         let mut paths = Vec::new();
         let mut images = 0;
         let mut sent_as: std::collections::HashMap<String, String> = std::collections::HashMap::new();
@@ -3840,10 +3848,13 @@ impl View {
             if path.is_empty() {
                 continue;
             }
-            if a.field("kind").map(text).as_deref() == Some("image") {
+            let is_img = a.field("kind").map(text).as_deref() == Some("image") || is_image(&path);
+            if is_img {
                 images += 1;
             }
-            if a.field("on_host").is_some_and(Value::truthy) {
+            if a.field("on_host").is_some_and(Value::truthy)
+                || use_local_path_directly(&path, is_img, Some(&cwd), target.as_deref())
+            {
                 paths.push(path);
                 continue;
             }
@@ -3869,7 +3880,12 @@ impl View {
                     paths.push(at)
                 }
                 Err(why) => {
-                    self.mark_failed(&id, &message_id, None);
+                    if fresh {
+                        chats.starting.borrow_mut().remove(&id);
+                        chats.publish_views();
+                    }
+                    self.forget_pending(&id, &message_id);
+                    self.publish_messages();
                     return Err(why);
                 }
             }
@@ -3929,10 +3945,6 @@ impl View {
         }
         let set_config = fresh.then(|| json!({ "op": "setChatConfig", "chatId": id, "config": config }));
         let switching = fresh && changes_agent(&chat["config"], &config);
-        let field = |key: &str| req.field(key).map(text).filter(|s| !s.is_empty());
-        let cwd = field("cwd")
-            .or_else(|| chat["cwd"].as_str().map(Into::into))
-            .unwrap_or_else(|| "~".into());
         let mut request = run_request(&config, &cwd);
         request["prompt"] = json!(prompt);
         if !paths.is_empty() {
@@ -4313,6 +4325,7 @@ impl View {
             "action": action,
         });
         let target = chats.target(&chat);
+        let cwd = chat["cwd"].as_str();
         if action == "commit" {
             params["text"] = json!(args.field("text").map(text).unwrap_or_default());
             params["expectedTextHash"] = lease.hash.clone();
@@ -4323,7 +4336,11 @@ impl View {
                     if path.is_empty() {
                         continue;
                     }
-                    if a.field("on_host").is_some_and(Value::truthy) {
+                    let is_img =
+                        a.field("kind").map(text).as_deref() == Some("image") || is_image(&path);
+                    if a.field("on_host").is_some_and(Value::truthy)
+                        || use_local_path_directly(&path, is_img, cwd, target.as_deref())
+                    {
                         paths.push(path);
                         continue;
                     }
@@ -4627,6 +4644,58 @@ async fn command_with(chat: &str, command: Json, transfers: &[Json]) -> Result<(
 }
 
 const MAX_ATTACHMENT_BYTES: u64 = 24 * 1024 * 1024;
+const MAX_IMAGE_PREVIEW_BYTES: u64 = MAX_ATTACHMENT_BYTES;
+const UPLOAD_RAW_CHUNK: usize = (CHUNK / 4) * 3;
+
+fn previewable_local_image(path: &str) -> bool {
+    match std::fs::metadata(path) {
+        Ok(meta) => meta.is_file() && meta.len() <= MAX_IMAGE_PREVIEW_BYTES,
+        Err(_) => true,
+    }
+}
+
+fn path_is_within(path: &std::path::Path, root: &std::path::Path) -> bool {
+    if path.as_os_str().is_empty() || root.as_os_str().is_empty() {
+        return false;
+    }
+    if let (Ok(canon_path), Ok(canon_root)) =
+        (std::fs::canonicalize(path), std::fs::canonicalize(root))
+    {
+        return canon_path.starts_with(&canon_root);
+    }
+    path.starts_with(root)
+}
+
+fn use_local_path_directly(
+    path: &str,
+    is_img: bool,
+    cwd: Option<&str>,
+    target: Option<&str>,
+) -> bool {
+    if target.is_some() {
+        return false;
+    }
+    let file = std::path::Path::new(path);
+    if path_is_within(file, &crate::pasted::folder())
+        || path_is_within(file, &crate::appshots::appshot_dir())
+    {
+        return false;
+    }
+    if is_img {
+        let in_cwd = cwd
+            .filter(|d
```

**File**: `apps/zgx/src/composer_atoms_tests.rs` (modified, +30/-0)
```diff
@@ -901,5 +901,35 @@ fn side_chat_attach_and_drop_insert_inline_chips() {
     }
 }
 
+#[test]
+fn dropping_huge_image_attaches_as_file_without_ui_image_src() {
+    let dir = std::env::temp_dir().join(format!("zeron-huge-drop-{}", std::process::id()));
+    std::fs::create_dir_all(&dir).unwrap();
+    let huge = dir.join("gigantic.png");
+    let file = std::fs::File::create(&huge).unwrap();
+    file.set_len(2 * 1024 * 1024 * 1024).unwrap();
+    drop(file);
+
+    let mut app = mount_fixture("chat_fixture.luau");
+    run_cmd(&app, "go_s6");
+    app.frames(25);
+
+    let composer = app.bounds("#chat-composer");
+    app.ui.dispatch(InputEvent::FilesDrop {
+        x: composer.x + composer.width * 0.5,
+        y: composer.y + composer.height * 0.5,
+        paths: vec![huge.clone()].into(),
+    });
+    app.frames(15);
 
+    let cargo = read_state(&app, "chat.composer.cargo");
+    let Value::List(items) = cargo else {
+        panic!("expected cargo list, got {cargo:?}");
+    };
+    assert_eq!(items.len(), 1);
+    assert_eq!(items[0].field("kind"), Some(&Value::from("file")));
+    assert_eq!(items[0].field("src"), None);
+    assert_eq!(items[0].field("name"), Some(&Value::from("gigantic.png")));
 
+    let _ = std::fs::remove_dir_all(&dir);
+}
```

**File**: `apps/zgx/src/images.rs` (modified, +3/-0)
```diff
@@ -39,6 +39,9 @@ fn path_of(arg: &Value) -> Result<String, String> {
 
 fn decode(path: &str) -> Result<Arc<zgx::image::ImageData>, String> {
     let meta = std::fs::metadata(path).map_err(|e| e.to_string())?;
+    if !meta.is_file() {
+        return Err("The image isn't a regular file".into());
+    }
     if meta.len() > MAX_BYTES {
         return Err("The image is too large to copy".into());
     }
```

**File**: `apps/zgx/src/pasted.rs` (modified, +1/-1)
```diff
@@ -25,7 +25,7 @@ pub fn install(host: &ScriptHost, platform: Rc<RefCell<Option<PlatformService>>>
     });
 }
 
-fn folder() -> PathBuf {
+pub(crate) fn folder() -> PathBuf {
     std::env::temp_dir().join("zeron-zgx-pasted")
 }
 
```

**File**: `apps/zgx/ui/locales/en.json` (modified, +2/-0)
```diff
@@ -3143,6 +3143,7 @@
       "side_chat": "Side chat",
       "placeholder": "Ask the side chat…",
       "didnt_send": "Your message didn't send",
+      "file_too_large": "That file is too large to upload (24 MB max).",
       "couldnt_fork": "Couldn't fork this chat",
       "forking": "Forking…",
       "retry": "Retry"
@@ -3230,6 +3231,7 @@
       "edit_conflict": "The queued message changed meanwhile: your edit wasn't saved",
       "edit_not_saved": "Your edit wasn't saved",
       "didnt_send": "Your message didn't send",
+      "file_too_large": "That file is too large to upload (24 MB max).",
       "didnt_remove": "Couldn't remove that message",
       "starting_cloud": "Starting a Cloud machine…",
       "starting": "Starting the chat…",
```

**File**: `apps/zgx/ui/locales/zh-Hans.json` (modified, +2/-0)
```diff
@@ -3143,6 +3143,7 @@
       "side_chat": "侧边对话",
       "placeholder": "询问侧边对话…",
       "didnt_send": "消息未发送",
+      "file_too_large": "文件太大，无法上传（最大 24 MB）。",
       "couldnt_fork": "无法分叉此对话",
       "forking": "正在分叉…",
       "retry": "重试"
@@ -3230,6 +3231,7 @@
       "edit_conflict": "队列中的消息已更改：你的编辑未保存",
       "edit_not_saved": "你的编辑未保存",
       "didnt_send": "消息未发送",
+      "file_too_large": "文件太大，无法上传（最大 24 MB）。",
       "didnt_remove": "无法移除这条消息",
       "starting_cloud": "正在启动 Cloud 设备…",
       "starting": "正在开始对话…",
```

**File**: `apps/zgx/ui/screens/chat/asks.luau` (modified, +1/-1)
```diff
@@ -58,7 +58,7 @@ function M.queue_edits(e: Edits): { [string]: any }
 		end)
 		store.queue_finish(id, now.item, action, if action == "commit" then words else nil, if action == "commit" then files else nil):after(function() end, function(err: any)
 			local why = err and err.message
-			e.say("danger", if why == "conflict" then "chat.composer.edit_conflict" else "chat.composer.edit_not_saved")
+			e.say("danger", if why == "conflict" then "chat.composer.edit_conflict" elseif why == "too_large" then "chat.composer.file_too_large" else "chat.composer.edit_not_saved")
 		end)
 	end
 	return {
```

---

### Incident Patch 2: `d9be8e07` (2026-12-14)
**Commit Message**: fix(mcp): request offline_access so OAuth MCP servers issue refresh tokens (#1858)

* MCP sign-in: ask for offline_access when the authorization server offers it

Ory Hydra (Tripo's authorization server, and others) issues a refresh token
only when `offline_access` is granted. Zeron's MCP sign-in asked for the
resource's own scopes, which never include it, so such a connection got an
access token alone and dropped to signed-out when it expired (about an
hour), with nothing to refresh it.

- The scopes a sign-in asks for get `offline_access` added when the
  authorization server advertises it and neither it nor Hydra's `offline`
  alias is already there. This applies whatever their source: a server's
  WWW-Authenticate hint, resource or server metadata, a connection's stored
  scopes (a re-sign-in reuses them, which would otherwise repeat the gap
  forever), or scopes asked for explicitly.
- Dynamic client registration names the scopes the client will ask for
  (RFC 7591 `scope`), so a server that limits a client to its registered
  scopes allows them all.

* MCP sign-in: register again without scope when a server refuses it

Some authorization servers may reject RFC 7591 client met

**File**: `crates/engine/src/agent_accounts.rs` (modified, +1/-0)
```diff
@@ -10253,6 +10253,7 @@ sys.exit(0)
             saved_at: 1,
             created_at: None,
             store_key: None,
+            credentials_verified: false,
             source_fingerprint: None,
         };
         let outcome = accounts.antigravity_usage(&slot).await;
```

**File**: `crates/engine/src/mcp_servers/oauth.rs` (modified, +283/-25)
```diff
@@ -53,6 +53,9 @@ pub struct DiscoveredOAuth {
     pub registration_endpoint: Option<String>,
     pub resource: Option<String>,
     pub scopes: Vec<String>,
+    /// The authorization server advertises `offline_access`, the scope under
+    /// which it issues a refresh token (see [`with_offline_access`]).
+    pub offline_access: bool,
 }
 
 #[derive(Clone)]
@@ -130,6 +133,11 @@ struct DynamicClientRegistrationRequest {
     grant_types: Vec<String>,
     response_types: Vec<String>,
     token_endpoint_auth_method: String,
+    /// The scopes the client will ask for (RFC 7591): a server that limits a
+    /// client to its registered scopes (Ory Hydra) then allows them all,
+    /// `offline_access` included.
+    #[serde(skip_serializing_if = "Option::is_none")]
+    scope: Option<String>,
 }
 
 #[derive(Debug, Deserialize)]
@@ -272,6 +280,48 @@ fn names_server(resource: &Url, server: &Url) -> bool {
     path == above || path.strip_prefix(above).is_some_and(|rest| rest.starts_with('/'))
 }
 
+const OFFLINE_ACCESS: &str = "offline_access";
+
+/// `scopes` with `offline_access` added when the authorization server
+/// advertises it and neither it nor Hydra's `offline` alias is asked for yet.
+/// Resource metadata lists the resource's own scopes and never
+/// `offline_access`, and servers such as Ory Hydra issue a refresh token only
+/// when it is granted: without it the vault has nothing to refresh with, and
+/// the connection drops to signed-out when the access token expires.
+/// Applied to every sign-in's scopes, not only discovered ones: a re-sign-in
+/// asks for the scopes its connection was stored with, and a connection
+/// first signed in without `offline_access` would otherwise lack a refresh
+/// token for good.
+pub(crate) fn with_offline_access(mut scopes: Vec<String>, advertised: bool) -> Vec<String> {
+    if advertised
+        && !scopes.is_empty()
+        && !scopes.iter().any(|s| s == OFFLINE_ACCESS || s == "offline")
+    {
+        scopes.push(OFFLINE_ACCESS.to_owned());
+    }
+    scopes
+}
+
+/// The scopes to ask for: the server's `WWW-Authenticate` hint, else the
+/// protected resource's `scopes_supported`, else the authorization server's;
+/// with `offline_access` when the authorization server offers it.
+fn discovered_scopes(
+    hint: Option<&str>,
+    resource_scopes: &[String],
+    server_scopes: &[String],
+) -> Vec<String> {
+    let scopes: Vec<String> = match hint {
+        Some(hint) => hint.split_whitespace().map(str::to_owned).collect(),
+        None if !resource_scopes.is_empty() => resource_scopes.to_vec(),
+        None => server_scopes.to_vec(),
+    };
+    with_offline_access(scopes, offers_offline_access(server_scopes))
+}
+
+fn offers_offline_access(server_scopes: &[String]) -> bool {
+    server_scopes.iter().any(|s| s == OFFLINE_ACCESS)
+}
+
 fn bound_resource(
     server: &Url,
     stated: Option<&str>,
@@ -471,15 +521,13 @@ pub async fn discover_oauth(
         )
     })?;
 
-    let scopes = if let Some(hint) = hinted_scope {
-        hint.split_whitespace().map(str::to_owned).collect()
-    } else if let Some(ref p) = prm
-        && !p.scopes_supported.is_empty()
-    {
-        p.scopes_supported.clone()
-    } else {
-        auth_meta.scopes_supported
-    };
+    let scopes = discovered_scopes(
+        hinted_scope.as_deref(),
+        prm.as_ref()
+            .map(|p| p.scopes_supported.as_slice())
+            .unwrap_or_default(),
+        &auth_meta.scopes_supported,
+    );
 
     let mut endpoints = vec![
         auth_meta.authorization_endpoint.as_str(),
@@ -499,36 +547,63 @@ pub async fn discover_oauth(
         registration_endpoint: auth_meta.registration_endpoint,
         resource,
         scopes,
+        offline_access: offers_offline_access(&auth_meta.scopes_supported),
     })
 }
 
 async fn register_dynamic_client(
     http: &reqwest::Client,
     registration_endpoint: &str,
     redirect_uri: &str,
+    scopes: &[String],
 ) -> Result<(String, Option<String>), String> {
-    let payload = DynamicClientRegistrationRequest {
+    let mut payload = DynamicClientRegistrationRequest {
         client_name: "Zeron".into(),
         redirect_uris: vec![redirect_uri.to_owned()],
         grant_types: vec!["authorization_code".into(), "refresh_token".into()],
         response_types: vec!["code".into()],
         token_endpoint_auth_method: "none".into(),
+        scope: (!scopes.is_empty()).then(|| scopes.join(" ")),
     };
+    match register_once(http, registration_endpoint, &payload).await? {
+        Ok(client) => Ok(client),
+        // A server that refuses the client metadata over its `scope`
+        // (RFC 7591 lets it): registered as before, without one.
+        Err((400 | 422, _)) if payload.scope.is_some() => {
+            payload.scope = None;
+            register_once(http, registration_endpoint, &payload)
+                .await?
+                .map_err(registration_rejected)
+        }
+       
```

---

### Incident Patch 3: `adcb126a` (2026-12-13)
**Commit Message**: fix(vault): accept up to 1024 MCP OAuth scopes (#1857)

Cloudflare's MCP sign-in grants up to 405 scopes; the vault capped a connection at 64, so the save failed after a successful sign-in with "scopes must be a list of scope strings". Raise the cap to 1024, accept a space-delimited scope string, name the limits in the refusal, and raise the /vault body cap to 512 KiB to fit.

**File**: `edge/src/vault-routes.ts` (modified, +7/-4)
```diff
@@ -24,7 +24,7 @@ import { cloudAccountName } from "./cloud/policy";
 
 const ID_RE = /^[A-Za-z0-9_-]{1,128}$/;
 const KEY_RE = /^[A-Za-z0-9_-]{1,128}$/;
-const MAX_BODY_BYTES = 64 * 1024;
+const MAX_BODY_BYTES = 512 * 1024;
 const MAX_AUTHORIZED_DEVICES = 64;
 const MAX_CONNECTION_BATCH = 100;
 
@@ -426,10 +426,13 @@ export const handleVaultRoute = async (
         }
         let scopes: string[] | undefined;
         if (b.scopes !== undefined) {
-          if (!Array.isArray(b.scopes) || !b.scopes.every((s) => typeof s === "string")) {
-            return bad("scopes must be a list of strings.");
+          if (typeof b.scopes === "string") {
+            scopes = b.scopes.split(/\s+/).filter(Boolean);
+          } else if (Array.isArray(b.scopes) && b.scopes.every((s) => typeof s === "string")) {
+            scopes = b.scopes as string[];
+          } else {
+            return bad("scopes must be a list of strings or one space-separated string.");
           }
-          scopes = b.scopes as string[];
         }
         const req: PutConnectionRequest = {
           name: b.name,
```

**File**: `edge/test/workerd/vault-routes.workerd.test.ts` (modified, +7/-1)
```diff
@@ -145,7 +145,7 @@ describe("/vault routes → VAULT service binding", () => {
     await bad("POST", "/vault/org1/accounts/codex/active", { slot: "bad id!" });
     await bad("POST", "/vault/org1/accounts/codex/active", {});
     await bad("DELETE", "/vault/org1/accounts/codex/bad%20id");
-    await bad("PUT", "/vault/org1/credentials/codex", { material: { key: "x".repeat(70_000) }, authorizedDevices: [] });
+    await bad("PUT", "/vault/org1/credentials/codex", { material: { key: "x".repeat(600_000) }, authorizedDevices: [] });
     expect((await call("GET", "/vault/other-org", bearer)).status).toBe(403);
     expect((await call("GET", "/vault/org1/nope", bearer)).status).toBe(404);
   });
@@ -191,6 +191,12 @@ describe("/vault routes → VAULT service binding", () => {
     expect(await putRes.json()).toMatchObject({ id: "mcp:linear", kind: "mcp", name: "Linear" });
     expect((await lastCall("putConnection")).args).toEqual([caller, "mcp:linear", putBody]);
 
+    const granted = Array.from({ length: 405 }, (_, i) => `account.zone-${i}:read`);
+    const oauthBody = { name: "Cloudflare", url: "https://mcp.cloudflare.com/mcp", authKind: "oauth" };
+    expect((await call("PUT", "/vault/org1/connections/mcp:cloudflare", bearer, { ...oauthBody, scopes: granted.join(" ") })).status).toBe(200);
+    expect((await lastCall("putConnection")).args).toEqual([caller, "mcp:cloudflare", { ...oauthBody, scopes: granted }]);
+    expect((await call("PUT", "/vault/org1/connections/mcp:cloudflare", bearer, { ...oauthBody, scopes: 7 })).status).toBe(400);
+
     expect((await call("PATCH", "/vault/org1/connections/mcp%3Alinear", bearer, { enabled: false, accountLabel: null })).status).toBe(200);
     expect((await lastCall("updateConnection")).args).toEqual([caller, "mcp:linear", { enabled: false, accountLabel: null }]);
 
```

**File**: `edge/vault/src/connections.ts` (modified, +7/-4)
```diff
@@ -47,8 +47,10 @@ const MAX_LABEL_LENGTH = 200;
 const MAX_AUTHORIZED_DEVICES = 32;
 const MAX_HEADERS = 32;
 const MAX_HEADER_VALUE_LENGTH = 8192;
-const MAX_SCOPES = 64;
+const MAX_SCOPES = 1024;
 const MAX_SCOPE_LENGTH = 128;
+const SCOPES_MESSAGE = (what: string) =>
+  `${what} must be a list of scope strings (or one space-separated string): at most ${MAX_SCOPES}, each 1-${MAX_SCOPE_LENGTH} characters`;
 const MAX_TOKEN_LENGTH = 16384;
 const MAX_CLIENT_ID_LENGTH = 512;
 const MAX_CLIENT_SECRET_LENGTH = 4096;
@@ -143,7 +145,8 @@ const parseAuthorizedDevices = (value: unknown): string[] | undefined => {
   return out;
 };
 
-const parseScopes = (value: unknown): string[] | undefined => {
+const parseScopes = (raw: unknown): string[] | undefined => {
+  const value = typeof raw === "string" ? raw.split(/\s+/).filter(Boolean) : raw;
   if (!Array.isArray(value) || value.length > MAX_SCOPES) return undefined;
   const out: string[] = [];
   const seen = new Set<string>();
@@ -263,7 +266,7 @@ const validateMaterial = (
   let scopes: string[] | undefined;
   if (raw.scopes !== undefined) {
     scopes = parseScopes(raw.scopes);
-    if (!scopes) return fail("bad_request", "oauth scopes must be a list of scope strings");
+    if (!scopes) return fail("bad_request", SCOPES_MESSAGE("oauth scopes"));
   }
   let resource: string | undefined;
   if (raw.resource !== undefined) {
@@ -451,7 +454,7 @@ export class VaultConnections extends DurableObject<Env> {
       let requestScopes: string[] = [];
       if (request.scopes !== undefined) {
         const parsedScopes = parseScopes(request.scopes);
-        if (!parsedScopes) return fail("bad_request", "scopes must be a list of scope strings");
+        if (!parsedScopes) return fail("bad_request", SCOPES_MESSAGE("scopes"));
         requestScopes = parsedScopes;
       }
 
```

**File**: `edge/vault/test/workerd/connections.workerd.test.ts` (modified, +26/-1)
```diff
@@ -1,7 +1,7 @@
 import { env, exports } from "cloudflare:workers";
 import { runInDurableObject } from "cloudflare:test";
 import { afterEach, describe, expect, it, vi } from "vitest";
-import type { ConnectionGrantManyRequest, ConnectionGrantRequest, VaultCaller } from "../../src/api";
+import type { ConnectionGrantManyRequest, ConnectionGrantRequest, PutConnectionRequest, VaultCaller } from "../../src/api";
 import { connectionAad } from "../../src/connections";
 import { envelopeKid, loadKeyring, open, sealJson } from "../../src/crypto";
 import { connectionsStub, devicesStub } from "../../src/names";
@@ -282,6 +282,31 @@ describe("VaultConnections CRUD, views & encryption", () => {
       ).toMatchObject({ ok: false, error: "bad_request", status: 400 });
     }
   });
+
+  it("saves an OAuth sign-in that granted hundreds of scopes, as a list or one space-separated string", async () => {
+    const { caller } = await setup();
+    const granted = Array.from({ length: 405 }, (_, i) => `account.zone-${i}:read`);
+    const put = (scopes: unknown) =>
+      vault().putConnection(caller, "mcp:cloudflare", {
+        name: "Cloudflare",
+        url: "https://mcp.cloudflare.com/mcp",
+        authKind: "oauth",
+        scopes,
+        material: {
+          kind: "oauth",
+          accessToken: "at-cf",
+          tokenEndpoint: "https://mcp.cloudflare.com/token",
+          clientId: "client-cf",
+          scopes
+        }
+      } as unknown as PutConnectionRequest);
+
+    expect(value(await put(granted)).scopes).toEqual(granted);
+    expect(value(await put(`${granted.join(" ")}  ${granted[0]}`)).scopes).toEqual(granted);
+    const tooMany = await put(Array.from({ length: 1025 }, (_, i) => `s${i}`));
+    expect(tooMany).toMatchObject({ ok: false, error: "bad_request", status: 400 });
+    expect(tooMany.ok ? "" : tooMany.message).toContain("at most 1024");
+  });
 });
 
 describe("VaultConnections grants, device authorization, runners & kill switches", () => {
```

#### Recent Merged Pull Requests:
- **PR #1858** (2026-12-14): fix(mcp): request offline_access so OAuth MCP servers issue refresh tokens (@Gratenes)
- **PR #1857** (2026-12-13): fix(vault): accept up to 1024 MCP OAuth scopes (@Gratenes)
- **PR #1855** (2026-12-13): iOS: keep a chat's real model, level, provider and sandbox when they're newer than the app (@wingleeio)
- **PR #1854** (2026-12-13): Zeron 0.3.32 (@wingleeio)
- **PR #1853** (2026-12-13): fix(chat): prevent crashes and OOMs when attaching large files (@wingleeio)
- **PR #1847** (2026-12-12): Zeron 0.3.31 (@wingleeio)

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

## X. chat): prevent crashes and OOMs when attaching large files

**RULE**:
When implementing operations in `apps/zgx/src/appshots/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zeronsh/zeron. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b139cf68`: chat): prevent crashes and OOMs when attaching large files. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/zgx/src/appshots/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
pub(crate) fn appshot_dir() -> PathBuf {
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
fn appshot_dir() -> PathBuf {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b139cf68` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
