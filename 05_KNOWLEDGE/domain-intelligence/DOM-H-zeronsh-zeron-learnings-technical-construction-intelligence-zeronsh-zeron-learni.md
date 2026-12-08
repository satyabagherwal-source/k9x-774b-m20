# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: zeronsh-zeron-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zeronsh-zeron-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T01:41:24.490Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zeronsh-zeron-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeronsh-zeron-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T01:41:24.490Z`  
> **Learning ID**: `LEARN-EVO-zeronsh-zeron-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zeronsh-zeron-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zeronsh-zeron-learnings.md`  
> **Source**: github ([https://github.com/zeronsh/zeron](https://github.com/zeronsh/zeron))  
> **Source Version**: `3c858810`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T01:41:01.103Z  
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
> **Harvest Timestamp**: 2026-12-08T01:41:00.960Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `zeronsh/zeron`
- **Description**: A native control plane for Claude Code, Codex, Cursor, Devin and other coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3889 stars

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

### Incident Patch 1: `f83adc17` (2026-12-07)
**Commit Message**: fix(engine,preview,sync): harden shutdown, chat2 outbox/row cap, fff-search lifecycle, and WebRTC telemetry (#1704)

* fix(engine,preview,sync): harden shutdown, chat2 outbox/row cap, fff-search lifecycle, and WebRTC telemetry

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* fix(review): address all 5 concurrency and checkpoint-routing findings from PR #1704 review

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* fix(review): preserve checkpoint obligations across relay retirement/retries and claim rescan cooldown atomically

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* fix(review): share checkpoint-obligation retry helper, bound SQLite retry deadline, gate mux::local on task registry, and serialize rescan submission

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* fix(review): recheck SQLite retry deadline after lock, serialize preview started state, and track throttled rescan watermark

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* fix(review): persist multi-chunk chat2 commits atomically before publishing a

**File**: `apps/zeron/src/crash.rs` (modified, +19/-0)
```diff
@@ -140,6 +140,9 @@ pub fn install_panic_hook() {
 }
 
 fn on_tracing_error(record: &ErrorLogRecord<'_>) {
+    if !zeron_cli::should_capture_error_log(record.target) {
+        return;
+    }
     if IN_PANIC_HOOK.with(Cell::get) {
         return;
     }
@@ -604,4 +607,20 @@ mod tests {
             "https://edge-staging.zeron.sh"
         );
     }
+
+    #[test]
+    fn filters_webrtc_ice_probe_errors_while_keeping_engine_errors() {
+        assert!(!zeron_cli::should_capture_error_log(
+            "webrtc::peer_connection::driver"
+        ));
+        assert!(!zeron_cli::should_capture_error_log(
+            "webrtc::peer_connection::transports::stun_gatherer"
+        ));
+        assert!(!zeron_cli::should_capture_error_log(
+            "rtc_sctp::association"
+        ));
+        assert!(zeron_cli::should_capture_error_log(
+            "zeron_engine::doc_host"
+        ));
+    }
 }
```

**File**: `crates/cli/src/lib.rs` (modified, +1/-1)
```diff
@@ -12,7 +12,7 @@ pub use env::{
 };
 pub use logging::{
     ErrorLogRecord, RotatingLog, init_logging, long_running_setup, open_log_file,
-    set_error_log_sink,
+    set_error_log_sink, should_capture_error_log,
 };
 
 #[derive(Parser)]
```

**File**: `crates/cli/src/logging.rs` (modified, +219/-24)
```diff
@@ -38,8 +38,13 @@ pub fn set_error_log_sink(sink: ErrorLogSink) {
 struct ErrorCaptureLayer;
 
 struct ErrorFieldVisitor {
+    is_log: bool,
     message: String,
     extra: String,
+    log_target: Option<String>,
+    log_module_path: Option<String>,
+    log_file: Option<String>,
+    log_line: Option<u32>,
 }
 
 impl ErrorFieldVisitor {
@@ -56,10 +61,28 @@ impl ErrorFieldVisitor {
 }
 
 impl tracing::field::Visit for ErrorFieldVisitor {
+    fn record_u64(&mut self, field: &tracing::field::Field, value: u64) {
+        if self.is_log && field.name() == "log.line" {
+            self.log_line = u32::try_from(value).ok();
+        } else {
+            self.push_extra(field.name(), format_args!("{value}"));
+        }
+    }
+
     fn record_debug(&mut self, field: &tracing::field::Field, value: &dyn std::fmt::Debug) {
         if field.name() == "message" {
             use std::fmt::Write as _;
             let _ = write!(self.message, "{value:?}");
+        } else if self.is_log && matches!(field.name(), "log.target" | "log.module_path" | "log.file" | "log.line") {
+            let formatted = format!("{value:?}");
+            let unquoted = formatted.trim_matches('"').to_string();
+            match field.name() {
+                "log.target" => self.log_target = Some(unquoted),
+                "log.module_path" => self.log_module_path = Some(unquoted),
+                "log.file" => self.log_file = Some(unquoted),
+                "log.line" => self.log_line = unquoted.parse().ok(),
+                _ => {}
+            }
         } else {
             self.push_extra(field.name(), format_args!("{value:?}"));
         }
@@ -68,6 +91,12 @@ impl tracing::field::Visit for ErrorFieldVisitor {
     fn record_str(&mut self, field: &tracing::field::Field, value: &str) {
         if field.name() == "message" {
             self.message.push_str(value);
+        } else if self.is_log && field.name() == "log.target" {
+            self.log_target = Some(value.to_string());
+        } else if self.is_log && field.name() == "log.module_path" {
+            self.log_module_path = Some(value.to_string());
+        } else if self.is_log && field.name() == "log.file" {
+            self.log_file = Some(value.to_string());
         } else {
             self.push_extra(field.name(), format_args!("{value}"));
         }
@@ -82,39 +111,82 @@ impl tracing::field::Visit for ErrorFieldVisitor {
     }
 }
 
+fn matches_target_prefix(target: &str, prefix: &str) -> bool {
+    target == prefix
+        || target
+            .strip_prefix(prefix)
+            .is_some_and(|rest| rest.starts_with("::"))
+}
+
+pub fn should_capture_error_log(target: &str) -> bool {
+    if matches_target_prefix(target, "zeron_cli::logging") {
+        return false;
+    }
+    if matches_target_prefix(target, "webrtc::peer_connection")
+        || matches_target_prefix(target, "rtc::peer_connection")
+        || matches_target_prefix(target, "rtc_ice")
+        || matches_target_prefix(target, "rtc_sctp")
+        || matches_target_prefix(target, "rtc_mdns")
+        || matches_target_prefix(target, "rtc_dtls")
+        || matches_target_prefix(target, "rtc_stun")
+        || matches_target_prefix(target, "rtc_turn")
+    {
+        return false;
+    }
+    true
+}
+
+fn capture_error_event(event: &tracing::Event<'_>, sink: impl FnOnce(&ErrorLogRecord<'_>)) {
+    let meta = event.metadata();
+    if *meta.level() != tracing::Level::ERROR {
+        return;
+    }
+    let is_log = meta.target() == "log";
+    if !is_log && !should_capture_error_log(meta.target()) {
+        return;
+    }
+    let mut visitor = ErrorFieldVisitor {
+        is_log,
+        message: String::new(),
+        extra: String::new(),
+        log_target: None,
+        log_module_path: None,
+        log_file: None,
+        log_line: None,
+    };
+    event.record(&mut visitor);
+    let target = visitor
+        .log_target
+        .as_deref()
+        .or(visitor.log_module_path.as_deref())
+        .unwrap_or_else(|| meta.target());
+    if !should_capture_error_log(target) {
+        return;
+    }
+    let combined = match (visitor.message.trim(), visitor.extra.trim()) {
+        ("", "") => return,
+        (msg, "") => msg.to_string(),
+        ("", extra) => extra.to_string(),
+        (msg, extra) => format!("{msg} ({extra})"),
+    };
+    sink(&ErrorLogRecord {
+        target,
+        file: visitor.log_file.as_deref().or_else(|| meta.file()),
+        line: visitor.log_line.or_else(|| meta.line()),
+        message: &combined,
+    });
+}
+
 impl<S: tracing::Subscriber> tracing_subscriber::Layer<S> for ErrorCaptureLayer {
     fn on_event(
         &self,
         event: &tracing::Event<'_>,
         _ctx: tracing_subscriber::layer::Context<'_, S>,
     ) {
-        let meta = event.metadata();
-        if *meta.level() != tracing::Level::ERROR {
-            return;
-        }
         let Some(sink) = ERROR_LOG_SINK.get() else {
            
```

**File**: `crates/client/src/live/urls.rs` (modified, +16/-0)
```diff
@@ -91,6 +91,22 @@ pub(crate) fn chat_checkpoint(edge: &str, chat_id: &str) -> String {
     )
 }
 
+pub(crate) fn chat_checkpoint_upload_part(edge: &str, chat_id: &str) -> String {
+    format!(
+        "{}/chat2/{}/checkpoint-upload-part",
+        edge.trim_end_matches('/'),
+        encode(chat_id)
+    )
+}
+
+pub(crate) fn chat_checkpoint_upload_commit(edge: &str, chat_id: &str) -> String {
+    format!(
+        "{}/chat2/{}/checkpoint-upload-commit",
+        edge.trim_end_matches('/'),
+        encode(chat_id)
+    )
+}
+
 #[derive(Debug, Clone, Copy, PartialEq, Eq)]
 pub(crate) enum PullReader {
     Stored,
```

**File**: `crates/doc/src/parts.rs` (modified, +105/-19)
```diff
@@ -8,6 +8,27 @@ use zeron_proto::{
 use crate::constants::MSG_INLINE_MAX;
 
 pub const TOOL_OUTPUT_SUMMARY_MAX: usize = 160;
+pub const TOOL_CALL_FIELD_MAX_BYTES: usize = 16 * 1024;
+pub const TOOL_TODO_MAX_ITEMS: usize = 200;
+pub const TOOL_TODO_TEXT_MAX_BYTES: usize = 1024;
+pub const ERROR_MESSAGE_MAX_BYTES: usize = 32 * 1024;
+
+pub fn cap_utf8_bytes(text: &str, max_bytes: usize) -> String {
+    if text.len() <= max_bytes {
+        return text.to_owned();
+    }
+    let ellipsis = '…';
+    let budget = max_bytes.saturating_sub(ellipsis.len_utf8());
+    let mut end = budget.min(text.len());
+    while end > 0 && !text.is_char_boundary(end) {
+        end -= 1;
+    }
+    let mut out = text[..end].to_owned();
+    if max_bytes >= ellipsis.len_utf8() {
+        out.push(ellipsis);
+    }
+    out
+}
 
 pub fn summarize_tool_output(text: &str) -> Option<String> {
     let kept: Vec<&str> = text
@@ -593,15 +614,15 @@ pub fn fold_event_into_parts(out: &mut Vec<MessagePart>, event: &AgentEvent) {
             let id = format!("e{}", out.len());
             out.push(MessagePart::Error {
                 id,
-                message: message.clone(),
+                message: cap_utf8_bytes(message, ERROR_MESSAGE_MAX_BYTES),
             });
         }
         AgentEvent::Done { error, .. } => {
             if let Some(message) = error {
                 let id = format!("e{}", out.len());
                 out.push(MessagePart::Error {
                     id,
-                    message: message.clone(),
+                    message: cap_utf8_bytes(message, ERROR_MESSAGE_MAX_BYTES),
                 });
             }
         }
@@ -707,8 +728,8 @@ pub fn sanitize_tool_call(call: &ToolCall) -> ToolCall {
             None
         };
         return ToolCall::Mcp {
-            server,
-            tool,
+            server: cap_utf8_bytes(&server, TOOL_CALL_FIELD_MAX_BYTES),
+            tool: cap_utf8_bytes(&tool, TOOL_CALL_FIELD_MAX_BYTES),
             input,
         };
     }
@@ -720,28 +741,28 @@ pub fn sanitize_tool_call(call: &ToolCall) -> ToolCall {
                 zeron_proto::delegation::ZeronCliInvocation::ToolCall { tool, .. } => {
                     ToolCall::Mcp {
                         server: "zeron".into(),
-                        tool,
+                        tool: cap_utf8_bytes(&tool, TOOL_CALL_FIELD_MAX_BYTES),
                         input: zeron_proto::delegation::badge(call),
                     }
                 }
                 zeron_proto::delegation::ZeronCliInvocation::ToolOther { subcommand } => {
                     ToolCall::Mcp {
                         server: "zeron".into(),
-                        tool: format!("tool.{subcommand}"),
+                        tool: cap_utf8_bytes(&format!("tool.{subcommand}"), TOOL_CALL_FIELD_MAX_BYTES),
                         input: None,
                     }
                 }
                 zeron_proto::delegation::ZeronCliInvocation::McpCall { server, tool } => {
                     ToolCall::Mcp {
-                        server,
-                        tool,
+                        server: cap_utf8_bytes(&server, TOOL_CALL_FIELD_MAX_BYTES),
+                        tool: cap_utf8_bytes(&tool, TOOL_CALL_FIELD_MAX_BYTES),
                         input: None,
                     }
                 }
                 zeron_proto::delegation::ZeronCliInvocation::McpOther { subcommand } => {
                     ToolCall::Mcp {
                         server: "mcp".into(),
-                        tool: subcommand,
+                        tool: cap_utf8_bytes(&subcommand, TOOL_CALL_FIELD_MAX_BYTES),
                         input: None,
                     }
                 }
@@ -750,35 +771,68 @@ pub fn sanitize_tool_call(call: &ToolCall) -> ToolCall {
                 },
             },
             Some(zeron_proto::delegation::ZeronCliCommand::Embedded(invs)) => ToolCall::Exec {
-                command: zeron_proto::delegation::redact_zeron_cli_command(&invs),
+                command: cap_utf8_bytes(
+                    &zeron_proto::delegation::redact_zeron_cli_command(&invs),
+                    TOOL_CALL_FIELD_MAX_BYTES,
+                ),
             },
             None => ToolCall::Exec {
-                command: command.clone(),
+                command: cap_utf8_bytes(command, TOOL_CALL_FIELD_MAX_BYTES),
             },
         },
+        ToolCall::ReadFile { path } => ToolCall::ReadFile {
+            path: cap_utf8_bytes(path, TOOL_CALL_FIELD_MAX_BYTES),
+        },
         ToolCall::WriteFile { path, .. } => ToolCall::WriteFile {
-            path: path.clone(),
+            path: cap_utf8_bytes(path, TOOL_CALL_FIELD_MAX_BYTES),
             content: None,
         },
         ToolCall::EditFile { path, .. } => ToolCall::EditFile {
-            path: path.clone(),
+            path: cap_utf8_bytes(path, TOOL_CALL_FIELD_MAX_BYTES),
             old_string: None,
             ne
```

**File**: `crates/doc/src/rebuild.rs` (modified, +65/-1)
```diff
@@ -1,6 +1,7 @@
 use crate::SessionCommandStatus;
 use crate::parts::{
-    MessagePart, SidecarPayload, diff_stat, sanitize_tool_call, summarize_tool_output,
+    COMMAND_TAIL_MAX_BYTES, ERROR_MESSAGE_MAX_BYTES, MessagePart, SidecarPayload, cap_utf8_bytes,
+    diff_stat, sanitize_tool_call, summarize_tool_output,
 };
 use crate::schema::{DocError, SessionDoc};
 
@@ -62,6 +63,12 @@ pub fn rebuild_thin_doc(source: &SessionDoc) -> Result<ThinRebuild, DocError> {
 }
 
 fn strip_part(chat_id: &str, part: &mut MessagePart) -> Option<SidecarPayload> {
+    if let MessagePart::Error { message, .. } = part {
+        if message.len() > ERROR_MESSAGE_MAX_BYTES {
+            *message = cap_utf8_bytes(message, ERROR_MESSAGE_MAX_BYTES);
+        }
+        return None;
+    }
     let MessagePart::Tool {
         id,
         call,
@@ -107,6 +114,7 @@ fn strip_part(chat_id: &str, part: &mut MessagePart) -> Option<SidecarPayload> {
         *diff_stats = None;
         return None;
     }
+    *call = sanitize_tool_call(call);
     let mut payload = SidecarPayload {
         part_id: id.clone(),
         output: None,
@@ -123,6 +131,10 @@ fn strip_part(chat_id: &str, part: &mut MessagePart) -> Option<SidecarPayload> {
             *output_ref = Some(format!("{chat_id}/{id}"));
             payload.output = Some(full);
         }
+    } else if let Some(existing) = output.as_deref()
+        && existing.len() > COMMAND_TAIL_MAX_BYTES
+    {
+        *output = summarize_tool_output(existing);
     }
     if let Some(full) = diff.take() {
         *diff_stats = Some(vec![diff_stat(&full)]);
@@ -295,6 +307,58 @@ mod tests {
         );
     }
 
+    #[test]
+    fn rebuild_sanitizes_heavy_non_private_tool_calls() {
+        let source = SessionDoc::init("chat-heavy").unwrap();
+        source
+            .push_message(&SessionMessageEntry {
+                id: "m1".into(),
+                role: MessageRole::Assistant,
+                parts: vec![MessagePart::Tool {
+                    id: "t1".into(),
+                    call: ToolCall::WriteFile {
+                        path: "/w/big.bin".into(),
+                        content: Some("a".repeat(2 * 1024 * 1024)),
+                    },
+                    is_error: false,
+                    resolved: true,
+                    output: None,
+                    diff: None,
+                    output_ref: None,
+                    output_bytes: None,
+                    diff_ref: None,
+                    diff_stats: None,
+                    subagent_ref: None,
+                    subagent_status: None,
+                    subagent_tail: None,
+                    preview_paths: Vec::new(),
+                    exit_code: None,
+                    output_truncated: false,
+                    output_lines: None,
+                    review: None,
+                    chats: Vec::new(),
+                    privacy_suppressed: false,
+                    execution_key: None,
+                }],
+                created_at: 10,
+                device_id: "dev-1".into(),
+                status: Some(MessageStatus::Complete),
+                continuation_of: None,
+                duration_ms: None,
+            })
+            .unwrap();
+        let rebuilt = rebuild_thin_doc(&source).unwrap();
+        let entries = rebuilt.doc.read_entries().unwrap();
+        assert!(matches!(
+            &entries[0].parts[0],
+            MessagePart::Tool {
+                call: ToolCall::WriteFile { content: None, .. },
+                ..
+            }
+        ));
+        assert!(rebuilt.doc.export_snapshot().unwrap().len() < 4096);
+    }
+
     #[test]
     fn rebuild_sanitizes_wrapped_zeron_cli_calls_and_drops_their_output() {
         let source = SessionDoc::init("chat-priv").unwrap();
```

**File**: `crates/doc/src/schema.rs` (modified, +4/-1)
```diff
@@ -1190,7 +1190,10 @@ impl SessionDoc {
                 &parts,
                 &MessagePart::Error {
                     id: part_id.to_string(),
-                    message: message.to_string(),
+                    message: crate::parts::cap_utf8_bytes(
+                        message,
+                        crate::parts::ERROR_MESSAGE_MAX_BYTES,
+                    ),
                 },
             )?;
             self.commit();
```

**File**: `crates/engine/src/chat2_checkpoint.rs` (modified, +194/-18)
```diff
@@ -15,6 +15,13 @@ pub(crate) enum CheckpointPost {
     Failed(String),
 }
 
+fn acked_upload_id(body: &str, expected: &str) -> bool {
+    serde_json::from_str::<serde_json::Value>(body)
+        .ok()
+        .and_then(|v| v.get("upload").and_then(|u| u.as_str()).map(|s| s == expected))
+        .unwrap_or(false)
+}
+
 #[allow(clippy::too_many_arguments)]
 pub(crate) async fn post_chat2_checkpoint(
     http: &reqwest::Client,
@@ -30,7 +37,7 @@ pub(crate) async fn post_chat2_checkpoint(
     let frontier = base64::engine::general_purpose::STANDARD.encode(frontier);
     let send = |request: reqwest::RequestBuilder| async move {
         match request.timeout(std::time::Duration::from_secs(300)).bearer_auth(bearer).send().await {
-            Ok(res) if res.status().is_success() => Ok(()),
+            Ok(res) if res.status().is_success() => Ok(res.text().await.unwrap_or_default()),
             Ok(res) => {
                 let status = res.status().as_u16();
                 Err(CheckpointPost::Rejected(status, res.text().await.unwrap_or_default()))
@@ -41,15 +48,31 @@ pub(crate) async fn post_chat2_checkpoint(
     let len = snapshot.len();
     if chat2_checkpoint_parts(len) == 1 {
         let url = format!("{base}/checkpoint?seqCovered={seq_covered}{commit_flags}");
-        return send(http.post(url).header("x-chat2-frontier", frontier).body(snapshot)).await;
+        send(http.post(url).header("x-chat2-frontier", frontier).body(snapshot)).await?;
+        return Ok(());
     }
+    let upload = uuid::Uuid::new_v4().to_string();
     let snapshot = bytes::Bytes::from(snapshot);
     for offset in (0..len).step_by(CHAT2_CHECKPOINT_PART_BYTES) {
         let part = snapshot.slice(offset..(offset + CHAT2_CHECKPOINT_PART_BYTES).min(len));
-        send(http.post(format!("{base}/checkpoint-part?offset={offset}")).body(part)).await?;
+        let body = send(
+            http.post(format!(
+                "{base}/checkpoint-upload-part?offset={offset}&upload={upload}"
+            ))
+            .body(part),
+        )
+        .await?;
+        if !acked_upload_id(&body, &upload) {
+            return Err(CheckpointPost::Failed(
+                "edge did not acknowledge multipart upload id".into(),
+            ));
+        }
     }
-    let url = format!("{base}/checkpoint?seqCovered={seq_covered}&staged={len}{commit_flags}");
-    send(http.post(url).header("x-chat2-frontier", frontier)).await
+    let url = format!(
+        "{base}/checkpoint-upload-commit?seqCovered={seq_covered}&staged={len}&upload={upload}{commit_flags}"
+    );
+    send(http.post(url).header("x-chat2-frontier", frontier)).await?;
+    Ok(())
 }
 
 #[derive(Debug, Clone, Copy, PartialEq, Eq)]
@@ -82,6 +105,43 @@ pub(crate) async fn post_heal_claim(
     }
 }
 
+pub(crate) async fn fetch_chat2_checkpoint_frontier(
+    http: &reqwest::Client,
+    edge_url: &str,
+    chat_id: &str,
+    bearer: &str,
+    after: u64,
+) -> Option<Vec<u8>> {
+    let url = format!(
+        "{}/chat2/{}/rows?after={after}&relay=1",
+        edge_url.trim_end_matches('/'),
+        chat_id
+    );
+    let res = http
+        .get(url)
+        .timeout(std::time::Duration::from_secs(15))
+        .bearer_auth(bearer)
+        .send()
+        .await
+        .ok()?;
+    if !res.status().is_success() {
+        return None;
+    }
+    let body = res.bytes().await.ok()?;
+    if body.len() < 4 {
+        return None;
+    }
+    let len = u32::from_le_bytes([body[0], body[1], body[2], body[3]]) as usize;
+    if 4 + len > body.len() {
+        return None;
+    }
+    let frame = zeron_sync::chat_frames::decode(&body[4..4 + len])?;
+    if frame.kind != zeron_sync::chat_frames::frame_type::STATE || frame.payload.is_empty() {
+        return None;
+    }
+    Some(frame.payload)
+}
+
 #[cfg(test)]
 mod tests {
     use super::*;
@@ -94,7 +154,14 @@ mod tests {
 
     type Heard = Arc<Mutex<Vec<(String, Vec<u8>)>>>;
 
-    async fn fake_edge(old: bool) -> (String, Heard) {
+    #[derive(Clone, Copy)]
+    enum EdgeMode {
+        Current,
+        NoParts,
+        LegacySharedSlot,
+    }
+
+    async fn fake_edge(mode: EdgeMode) -> (String, Heard) {
         let listener = tokio::net::TcpListener::bind("127.0.0.1:0").await.unwrap();
         let url = format!("http://{}", listener.local_addr().unwrap());
         let heard: Heard = Arc::default();
@@ -117,7 +184,9 @@ mod tests {
                             }
                         };
                         let head = String::from_utf8_lossy(&buf[..head_end]).to_string();
-                        let target = head.split_whitespace().nth(1).unwrap_or_default().to_owned();
+                        let mut first_line = head.split_whitespace();
+                        let method = first_line.next().unwrap_or_default().to_owned();
+                        let target = first_line.next().unwrap_or_default().to_owned();
                         let len: usize = head
                            
```

---

### Incident Patch 2: `d5a0eba1` (2026-12-07)
**Commit Message**: Fix Claude subscription disappearing randomly on app startup (#1702)

* Fix Claude subscription disappearing randomly on app startup

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* Address PR review findings for startup discovery, Keychain targeting, and shell capture

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* Harden Keychain store matching, single-probe descriptors, and inconclusive catalog preservation

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* Address remaining startup recovery, credential safety, and alias reload review findings

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* Verify Claude credential ownership, atomic create-new commit, recovery revision guard, EOF timeout cleanup, and Keychain rediscovery

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* Use create-only Keychain writes, recheck adoption eligibility on store change, carry revision in deferred recovery, and isolate inconclusive harness retries

Co-authored-by: zeronsh[bot] <346184242+zeronsh[bot]@users.noreply.github.com>

* Guard c

**File**: `apps/zeron/src/bin/zeron-engine.rs` (modified, +4/-0)
```diff
@@ -3,6 +3,10 @@
 use zeron_cli::{Engines, Launch};
 
 fn main() -> anyhow::Result<()> {
+    #[cfg(target_os = "macos")]
+    if std::env::args().nth(1).as_deref() == Some("--keychain-update-helper") {
+        std::process::exit(zeron_engine::agent_accounts::run_keychain_update_helper());
+    }
     if let Some(result) = zeron_mcp::cli::try_fast_path() {
         return result;
     }
```

**File**: `apps/zeron/src/main.rs` (modified, +4/-0)
```diff
@@ -1,6 +1,10 @@
 use zeron_cli::{Engines, Launch};
 
 fn main() -> anyhow::Result<()> {
+    #[cfg(target_os = "macos")]
+    if std::env::args().nth(1).as_deref() == Some("--keychain-update-helper") {
+        std::process::exit(zeron_engine::agent_accounts::run_keychain_update_helper());
+    }
     if std::env::args().nth(1).as_deref() == Some("--builtin-plugins-digest") {
         println!("{}", zeron_engine::builtin_plugins_digest());
         return Ok(());
```

**File**: `apps/zgx/src/agents.rs` (modified, +838/-79)
```diff
@@ -59,6 +59,7 @@ struct Agents {
     update_status: RefCell<HashMap<String, Update>>,
     target: RefCell<Option<String>>,
     device_accounts: RefCell<BTreeMap<String, DeviceAccounts>>,
+    switch_locks: RefCell<HashMap<String, std::sync::Arc<tokio::sync::Semaphore>>>,
     device_shared: RefCell<Vec<Shared>>,
     installing: RefCell<Vec<String>>,
     logins: RefCell<HashMap<String, Login>>,
@@ -70,7 +71,6 @@ struct Agents {
     reset_keys: RefCell<HashMap<(String, String), String>>,
     reset_generation: Cell<u64>,
     changes: RefCell<HashMap<String, u64>>,
-    visits: Cell<u64>,
 }
 
 const RESET_SHOWN: Duration = Duration::from_secs(5 * 60);
@@ -178,13 +178,18 @@ pub fn install(host: &ScriptHost) {
         });
         let weak = Rc::downgrade(&agents);
         engine::get().on_connect(move |rpc| {
+            let closed = rpc.is_closed();
             engine::get().spawn(learn_icons());
             let Some(agents) = weak.upgrade() else { return };
             agents.watch_updates(rpc);
+            if closed {
+                return;
+            }
             if agents.wanted.get() {
                 let agents = agents.clone();
                 engine::get().spawn(async move { agents.load().await });
             }
+            agents.reload_watched_devices();
         });
     }
 
@@ -555,6 +560,7 @@ impl Agents {
             update_status: RefCell::default(),
             target: RefCell::default(),
             device_accounts: RefCell::default(),
+            switch_locks: RefCell::default(),
             device_shared: RefCell::default(),
             installing: RefCell::default(),
             logins: RefCell::default(),
@@ -566,7 +572,6 @@ impl Agents {
             reset_keys: RefCell::default(),
             reset_generation: Cell::new(0),
             changes: RefCell::default(),
-            visits: Cell::new(0),
         }
     }
 
@@ -765,7 +770,6 @@ impl Agents {
             return;
         }
         *self.target.borrow_mut() = target;
-        self.visits.set(self.visits.get() + 1);
         let leaving: Vec<(Option<String>, String)> = self
             .logins
             .borrow()
@@ -812,7 +816,10 @@ impl Agents {
             self.publish();
         }
         match engine::get()
-            .call("ListHarnesses", self.addressed(json!({ "includeRegistry": true })))
+            .call(
+                "ListHarnesses",
+                self.addressed(json!({ "includeRegistry": true, "refresh": true })),
+            )
             .await
         {
             Ok(Json::Array(list)) if self.loading.get() == run => {
@@ -913,34 +920,55 @@ impl Agents {
 
     async fn load_accounts(&self, fresh_usage: bool) {
         let params = self.addressed(json!({ "forceUsage": fresh_usage }));
-        let asked_of = self.target.borrow().clone();
-        let key = asked_of.clone().unwrap_or_default();
-        let (visit, change) = (self.visits.get(), self.change_of(&key));
+        let key = self.target.borrow().clone().unwrap_or_default();
+        let generation = self.start_device_load(&key);
         match engine::get().call("ListAgentAccounts", params).await {
-            Ok(_) if *self.target.borrow() != asked_of || self.visits.get() != visit || self.change_of(&key) != change => {}
-            Ok(snapshot) => self.take_accounts(&snapshot),
+            Ok(snapshot) => {
+                self.keep_device_if_current(key, generation, &snapshot);
+            }
             Err(error) => eprintln!("zeron-zgx: agents: accounts unavailable: {error}"),
         }
     }
 
-    fn take_accounts(&self, snapshot: &Json) {
+    fn take_accounts_for(&self, key: String, snapshot: &Json) {
+        self.changed(&key);
+        self.invalidate_device_loads(&key);
+        if self.target.borrow().as_deref().unwrap_or_default() == key {
+            self.apply_accounts_snapshot(key, snapshot);
+        } else {
+            self.keep_device(key, snapshot);
+        }
+    }
+
+    fn apply_accounts_snapshot(&self, key: String, snapshot: &Json) {
+        let Some(accounts) = snapshot["accounts"].as_array() else { return };
         let mut by: BTreeMap<String, Vec<Json>> = BTreeMap::new();
-        for account in snapshot["accounts"].as_array().into_iter().flatten() {
+        for account in accounts {
             if let Some(harness) = account["harness"].as_str() {
                 by.entry(harness.into()).or_default().push(account.clone());
             }
         }
         *self.accounts.borrow_mut() = by;
         self.publish();
-        let key = self.target.borrow().clone().unwrap_or_default();
         self.keep_device(key, snapshot);
     }
 
+    fn displayed_device_accounts(device: &DeviceAccounts) -> Vec<Json> {
+        let mut rows = device.accounts.clone();
+        for pending in &device.pending_switches {
+            if pending.base_version == device.rows_version {
+                mark_switched(&mut rows, &pending.harness, &pending.account);
+         
```

**File**: `apps/zgx/src/chat.rs` (modified, +1825/-78)
```diff
@@ -24,6 +24,12 @@ thread_local! {
     static CHATS: Rc<Chats> = Rc::new(Chats::default());
 }
 
+#[derive(Clone, Copy, Default)]
+struct HarnessRevision {
+    rev: u64,
+    account_refresh: bool,
+}
+
 #[derive(Default)]
 struct Chats {
     held: RefCell<Vec<Json>>,
@@ -33,8 +39,12 @@ struct Chats {
     here: RefCell<Option<String>>,
     harnesses: RefCell<Vec<Json>>,
     models: RefCell<HashMap<String, Vec<Json>>>,
+    harness_revisions: RefCell<HashMap<String, HarnessRevision>>,
+    preserved_inconclusive: RefCell<std::collections::HashSet<String>>,
     catalog: RefCell<Vec<Shared>>,
     catalog_state: Cell<CatalogState>,
+    catalog_turn: Cell<u64>,
+    connect_turn: Cell<u64>,
     views: RefCell<Vec<Weak<View>>>,
     listening: RefCell<Vec<engine::lists::Listening>>,
     held_watch: RefCell<Option<Watch>>,
@@ -55,6 +65,11 @@ struct Chats {
     ask_looks: RefCell<HashMap<String, Watch>>,
     remote: RefCell<Option<Remote>>,
     known_remotes: RefCell<HashMap<String, Remote>>,
+    remote_generations: RefCell<HashMap<String, u64>>,
+    remote_preserved_inconclusive: RefCell<std::collections::HashSet<String>>,
+    remote_inconclusive_pending: Cell<bool>,
+    remote_harness_revisions: RefCell<HashMap<String, u64>>,
+    remote_probe_seq: Cell<u64>,
     remote_turn: Cell<u64>,
     remote_settled: Cell<u64>,
     let_go: RefCell<Vec<LetGo>>,
@@ -1026,7 +1041,10 @@ pub fn install(_cx: &mut WindowContext, host: &ScriptHost) {
     let c = chats.clone();
     host.action("chat.catalog", move |_| {
         let c = c.clone();
-        engine::get().spawn(async move { c.load_catalog(true).await });
+        engine::get().spawn(async move {
+            let refresh = c.catalog_state.get() == CatalogState::Ready;
+            c.load_catalog(refresh, refresh).await;
+        });
     });
     let c = chats.clone();
     host.action("chat.catalog_on", move |arg| {
@@ -1186,8 +1204,6 @@ fn refs_value(found: &Json) -> Value {
 
 impl Chats {
     fn connected(self: &Rc<Self>, rpc: &Rpc) {
-        let me = self.clone();
-        engine::get().spawn(async move { me.look_ahead().await });
         let mut listening = Vec::new();
         let weak = Rc::downgrade(self);
         listening.push(engine::lists::listen(rpc, "WatchSessions", move |frame| {
@@ -1247,15 +1263,28 @@ impl Chats {
             }
         }));
         *self.rpc.borrow_mut() = Some(rpc.clone());
+        let conn_turn = self.advance_connect_turn();
+        let turn = self.advance_catalog_turn();
+        self.catalog_state.set(CatalogState::Looking);
         self.ask_looks.borrow_mut().clear();
+        let prefetch = self.clone();
+        engine::get().spawn(async move { prefetch.look_ahead(conn_turn).await });
         let me = self.clone();
         let rpc = rpc.clone();
         engine::get().spawn(async move {
             if let Some(here) = engine::local_device(&rpc).await {
+                if rpc.is_closed() || me.connect_turn.get() != conn_turn {
+                    return;
+                }
                 *me.here.borrow_mut() = Some(here);
             }
+            if rpc.is_closed() || me.connect_turn.get() != conn_turn {
+                return;
+            }
             me.reload_remote();
-            me.load_catalog(false).await;
+            if me.catalog_turn.get() == turn {
+                me.load_catalog_on(rpc, turn, false).await;
+            }
         });
     }
 
@@ -1482,63 +1511,250 @@ impl Chats {
         }
     }
 
-    async fn load_catalog(self: &Rc<Self>, again: bool) {
-        if self.catalog_state.get() == CatalogState::Loading {
+    fn advance_connect_turn(&self) -> u64 {
+        let conn = self.connect_turn.get().wrapping_add(1);
+        self.connect_turn.set(conn);
+        for state in self.harness_revisions.borrow_mut().values_mut() {
+            state.rev = state.rev.wrapping_add(1);
+            state.account_refresh = false;
+        }
+        self.preserved_inconclusive.borrow_mut().clear();
+        self.remote_turn.set(self.remote_turn.get().wrapping_add(1));
+        self.remote_harness_revisions.borrow_mut().clear();
+        self.remote_preserved_inconclusive.borrow_mut().clear();
+        self.remote_inconclusive_pending.set(false);
+        conn
+    }
+
+    fn advance_catalog_turn(&self) -> u64 {
+        let turn = self.catalog_turn.get().wrapping_add(1);
+        self.catalog_turn.set(turn);
+        turn
+    }
+
+    fn retain_harnesses(&self, keep_ids: &[String]) {
+        self.models.borrow_mut().retain(|id, _| keep_ids.contains(id));
+        for (id, state) in self.harness_revisions.borrow_mut().iter_mut() {
+            if !keep_ids.contains(id) {
+                state.rev = state.rev.wrapping_add(1);
+                state.account_refresh = false;
+            }
+        }
+    }
+
+    fn harness_revision_state(&self, id: &str) -> HarnessRevision {
+        self.harness_revisions
+            .borrow()
+            .get(id)
+            .cop
```

**File**: `crates/engine/src/agent_accounts/muse.rs` (modified, +1/-0)
```diff
@@ -344,6 +344,7 @@ impl AgentAccounts {
             saved_at: now_ms(),
             created_at: None,
             store_key: None,
+            credentials_verified: false,
             source_fingerprint: None,
         })?;
         if self.muse_active().is_none() {
```

**File**: `crates/engine/src/agent_accounts/pins/tests.rs` (modified, +2/-0)
```diff
@@ -58,6 +58,7 @@ fn claude_slot(uuid: &str, email: &str, access: &str, expires_at: i64) -> Slot {
         saved_at: now_ms(),
         created_at: None,
         store_key: None,
+        credentials_verified: true,
         source_fingerprint: None,
     }
 }
@@ -314,6 +315,7 @@ async fn a_pinned_muse_chat_runs_on_its_accounts_own_config_root() {
         saved_at: now_ms(),
         created_at: None,
         store_key: None,
+        credentials_verified: false,
         source_fingerprint: None,
     };
     accounts.write_slot(&slot).unwrap();
```

**File**: `crates/engine/src/agent_accounts/provider_tests.rs` (modified, +3/-0)
```diff
@@ -453,6 +453,7 @@ async fn a_rejected_saved_grok_token_refreshes_once_against_its_issuer() {
         saved_at: 1,
         created_at: None,
         store_key: detected.store_key,
+        credentials_verified: false,
         source_fingerprint: None,
     };
     accounts.write_slot(&slot).unwrap();
@@ -530,6 +531,7 @@ async fn antigravity_usage_is_its_projects_limits_and_its_paid_plan() {
         saved_at: 1,
         created_at: None,
         store_key: None,
+        credentials_verified: false,
         source_fingerprint: None,
     };
     let filed = slot(
@@ -1811,6 +1813,7 @@ async fn keyed_logins_probe_the_vendor_behind_them() {
         saved_at: 1,
         created_at: None,
         store_key: Some("github-copilot".into()),
+        credentials_verified: false,
         source_fingerprint: None,
     };
     let usage = accounts.keyed_usage(HarnessId::Pi, &copilot).await.unwrap();
```

**File**: `crates/engine/src/agent_accounts/stores.rs` (modified, +18/-2)
```diff
@@ -359,6 +359,7 @@ fn unresolved(store_key: &str, upstream: Upstream) -> Detected {
         claude_config: None,
         store_key: Some(store_key.to_string()),
         identity_known: false,
+        credentials_verified: false,
     }
 }
 
@@ -809,7 +810,7 @@ impl AgentAccounts {
         let fingerprint = format!("{store_key}:{}", hashed_key(&secret));
         let cached = lock(&self.inner.identities).get(&fingerprint).cloned();
         let (account_key, profile) = match cached {
-            Some(IdentityLookup::Known(key, profile)) => (key, profile),
+            Some(IdentityLookup::Known(key, profile, _)) => (key, profile),
             Some(IdentityLookup::Failed(at)) if at.elapsed() < IDENTITY_RETRY => return None,
             _ => {
                 let known = match upstream {
@@ -821,7 +822,9 @@ impl AgentAccounts {
                     Upstream::OpenAi => None,
                 };
                 let lookup = match &known {
-                    Some((key, profile)) => IdentityLookup::Known(key.clone(), profile.clone()),
+                    Some((key, profile)) => {
+                        IdentityLookup::Known(key.clone(), profile.clone(), None)
+                    }
                     None => IdentityLookup::Failed(Instant::now()),
                 };
                 lock(&self.inner.identities).insert(fingerprint, lookup);
@@ -836,6 +839,16 @@ impl AgentAccounts {
         store_key: &str,
         access_token: &str,
     ) -> Option<(String, SlotProfile)> {
+        self.anthropic_identity_with_org(store_key, access_token)
+            .await
+            .map(|(key, profile, _)| (key, profile))
+    }
+
+    pub(super) async fn anthropic_identity_with_org(
+        &self,
+        store_key: &str,
+        access_token: &str,
+    ) -> Option<(String, SlotProfile, Option<String>)> {
         let response = self
             .inner
             .http
@@ -860,6 +873,7 @@ impl AgentAccounts {
         let org = profile.get("organization").cloned().unwrap_or_default();
         let email = str_field(account, "email_address")?;
         let uuid = str_field(account, "uuid").unwrap_or_else(|| email.clone());
+        let org_uuid = str_field(&org, "uuid");
         Some((
             format!("{store_key}:{uuid}"),
             SlotProfile {
@@ -875,6 +889,7 @@ impl AgentAccounts {
                 .or_else(|| Some("Claude".to_string())),
                 auth_kind: AgentAuthKind::Oauth,
             },
+            org_uuid,
         ))
     }
 
@@ -986,6 +1001,7 @@ impl AgentAccounts {
                     saved_at: 0,
                     created_at: None,
                     store_key: Some(provider.clone()),
+                    credentials_verified: false,
                     source_fingerprint: None,
                 });
             }
```

---

### Incident Patch 3: `f8c35513` (2026-12-07)
**Commit Message**: fix: Windows UI/plugin paths, transcript turn_line scope, and edge DO error dedup (#1671)

* fix: Windows UI/plugin paths, transcript turn_line scope, and edge DO error dedup

Fixes top issues triaged from admin.zeron.sh (0.3.23):

1. Windows packaged UI resolution (err_a58eb8d0316356d1):
   - Honor ZERON_INSTALLED_AT, canonicalized symlinks, and sibling ui/
     when resolving bundled_ui() on Windows; match zeron.exe/engine/beta
     case-insensitively in zeron-update.
   - Never fall back to build-time CARGO_MANIFEST_DIR in packaged builds;
     fail cleanly with a native Windows dialog when packaged UI files are
     missing (e.g. standalone .exe or unextracted ZIP launch).

2. Windows plugin .loaded snapshot race after sign-in (err_d2c6c80c0e05a5e4):
   - Discover packaged plugins-builtin/ beside the engine binary at startup
     and seed snapshot Retention from existing .loaded/ snapshots for the
     KEEP_PREVIOUS grace period so an engine restart after sign-in never
     deletes active snapshots out from under a running desktop window
     before SetBuiltinPlugins arrives.
   - Preserve built-in off decisions during startup before SetBuiltinPlugins
     and match Windows \.l

**File**: `apps/zeron/src/bin/zeron-engine.rs` (modified, +4/-0)
```diff
@@ -17,6 +17,10 @@ fn main() -> anyhow::Result<()> {
             println!("{}", zeron_engine::build_id());
             Ok(())
         }
+        Some("--builtin-plugins-digest") => {
+            println!("{}", zeron_engine::builtin_plugins_digest());
+            Ok(())
+        }
         None => zeron_app::background::run(),
         Some(_) => match zeron_cli::run(zeron_update::current_version(), Engines::InProcess) {
             Launch::Done(result) => result,
```

**File**: `apps/zeron/src/main.rs` (modified, +4/-0)
```diff
@@ -1,6 +1,10 @@
 use zeron_cli::{Engines, Launch};
 
 fn main() -> anyhow::Result<()> {
+    if std::env::args().nth(1).as_deref() == Some("--builtin-plugins-digest") {
+        println!("{}", zeron_engine::builtin_plugins_digest());
+        return Ok(());
+    }
     if std::env::args().nth(1).as_deref() == Some("mcp-proxy") {
         return zeron_mcp::proxy::run();
     }
```

**File**: `apps/zgx/src/engine/manager.rs` (modified, +55/-3)
```diff
@@ -150,8 +150,11 @@ impl Config {
             }
         }
         let bin = var("ZERON_ZGX_ENGINE_BIN").map(|p| expand(&p, home)).or_else(|| {
-            let built = Path::new(env!("CARGO_MANIFEST_DIR")).join("../../target/debug/zeron-engine");
-            built.exists().then_some(built)
+            find_checkout_engine_in(
+                &Path::new(env!("CARGO_MANIFEST_DIR")).join("../.."),
+                cfg!(debug_assertions),
+                std::env::consts::EXE_SUFFIX,
+            )
         });
         Ok(Self {
             port,
@@ -171,6 +174,19 @@ impl Config {
     }
 }
 
+fn find_checkout_engine_in(repo_root: &Path, prefer_debug: bool, exe_suffix: &str) -> Option<PathBuf> {
+    let filename = format!("zeron-engine{exe_suffix}");
+    let profiles = if prefer_debug {
+        ["debug", "release"]
+    } else {
+        ["release", "debug"]
+    };
+    profiles
+        .into_iter()
+        .map(|profile| repo_root.join("target").join(profile).join(&filename))
+        .find(|built| built.exists())
+}
+
 fn expand(path: &str, home: &Path) -> PathBuf {
     match path.strip_prefix("~/") {
         Some(rest) => home.join(rest),
@@ -280,7 +296,17 @@ fn spawn(config: &Config, bin: &Path) -> std::io::Result<()> {
         .env_remove("ZERON_ORIGIN")
         .env_remove("ZERON_EDGE_TOKEN")
         .env_remove("ZERON_IPC_TOKEN")
-        .env_remove("ZERON_IPC_TOKEN_FILE")
+        .env_remove("ZERON_IPC_TOKEN_FILE");
+    // Unpackaged non-beta checkout builds (both debug and `--release`) opt the
+    // spawned development engine into checkout built-in plugin registration so
+    // `SetBuiltinPlugins { dev: true }` works across build profiles while
+    // packaged beta builds stay strictly verified-only.
+    if !BETA && crate::is_dev_builtin_root() {
+        command.env("ZERON_DEV_BUILTIN_PLUGINS", "1");
+    } else {
+        command.env_remove("ZERON_DEV_BUILTIN_PLUGINS");
+    }
+    command
         .stdin(std::process::Stdio::null())
         .stdout(std::process::Stdio::null())
         .stderr(std::process::Stdio::null());
@@ -453,6 +479,32 @@ mod tests {
         assert!(!Spawner::new().start_if_due(&never));
     }
 
+    #[test]
+    fn checkout_engine_discovery_uses_platform_exe_suffix_and_profile_preference() {
+        let dir = tempfile::tempdir().unwrap();
+        let dbg_dir = dir.path().join("target/debug");
+        let rel_dir = dir.path().join("target/release");
+        std::fs::create_dir_all(&dbg_dir).unwrap();
+        std::fs::create_dir_all(&rel_dir).unwrap();
+
+        // Windows `.exe` discovery in both debug and release profiles.
+        let win_rel = rel_dir.join("zeron-engine.exe");
+        std::fs::write(&win_rel, "").unwrap();
+        assert_eq!(find_checkout_engine_in(dir.path(), true, ".exe"), Some(win_rel.clone()));
+        assert_eq!(find_checkout_engine_in(dir.path(), false, ".exe"), Some(win_rel.clone()));
+        assert_eq!(find_checkout_engine_in(dir.path(), true, ""), None);
+
+        let win_dbg = dbg_dir.join("zeron-engine.exe");
+        std::fs::write(&win_dbg, "").unwrap();
+        assert_eq!(find_checkout_engine_in(dir.path(), true, ".exe"), Some(win_dbg));
+        assert_eq!(find_checkout_engine_in(dir.path(), false, ".exe"), Some(win_rel));
+
+        // Unix extensionless discovery.
+        let unix_rel = rel_dir.join("zeron-engine");
+        std::fs::write(&unix_rel, "").unwrap();
+        assert_eq!(find_checkout_engine_in(dir.path(), false, ""), Some(unix_rel));
+    }
+
     #[test]
     fn home_relative_paths_expand() {
         let home = Path::new("/Users/someone");
```

**File**: `apps/zgx/src/main.rs` (modified, +1018/-20)
```diff
@@ -178,13 +178,22 @@ fn main() -> Result<(), Box<dyn std::error::Error>> {
     zeron_update::set_app_version(about::APP_VERSION);
     #[cfg(feature = "beta")]
     zeron_update::set_app_follows_channels();
+    if is_verify_package_command(&argv) {
+        return verify_packaged_resources();
+    }
+    // On Windows this app's engine is a whole Zeron `zeron.exe`, in this
+    // version's folder (scripts/package-windows.ps1), which an older updater
+    // may not have brought: bring it in first (src/windows_install.rs), then
+    // cache the single verified version directory for both engine and UI,
+    // skipping verification altogether for metadata-only CLI invocations.
     #[cfg(all(windows, feature = "beta"))]
     {
-        windows_install::complete_if_needed(&argv)?;
-        if let Some(dir) = std::env::current_exe().ok().as_deref().and_then(zeron_update::windows::install_directory) {
-            zeron_launch::set_full_app_engine(
-                zeron_update::windows::version_files(&dir, about::APP_VERSION).join("engine").join("zeron.exe"),
-            );
+        let verified_version_dir = windows_install::complete_if_needed(&argv)?;
+        if !is_metadata_cli_command(&argv) {
+            cache_windows_verified_version_dir(verified_version_dir);
+            if let Some(engine) = windows_engine_path() {
+                zeron_launch::set_full_app_engine(engine);
+            }
         }
     }
     if cfg!(feature = "beta") || !dev_launch(&argv[1..]) {
@@ -203,6 +212,18 @@ fn main() -> Result<(), Box<dyn std::error::Error>> {
             zeron_cli::Launch::Appshot => return Err("Appshots from the command line aren't in this app yet".into()),
         }
     }
+    // A packaged release runs from its bundled `ui/` folder (never the build
+    // runner's `CARGO_MANIFEST_DIR`). If the folder is missing — e.g. a
+    // standalone Windows `.exe` or `zeron.exe` launched straight from inside
+    // an unextracted ZIP — stop cleanly instead of opening a broken window on
+    // a non-existent CI path.
+    #[cfg(all(feature = "beta", not(test)))]
+    if bundled_ui().is_none() {
+        let message = missing_bundled_ui_message();
+        #[cfg(windows)]
+        windows_install::show_missing_files(&message);
+        return Err(message.into());
+    }
     errors::init();
     let mut screen = Screen::Intro;
     let mut asked_for_intro = false;
@@ -1007,35 +1028,536 @@ fn gallery_window() -> WindowOptions {
 fn ui_dir() -> PathBuf {
     match dev::smoke_switch("ZERON_ZGX_UI") {
         Some(dir) if !dir.is_empty() => PathBuf::from(dir),
-        _ => bundled_ui().unwrap_or_else(|| PathBuf::from(env!("CARGO_MANIFEST_DIR")).join("ui")),
+        _ => bundled_ui().unwrap_or_else(fallback_ui_dir),
     }
 }
 
+fn fallback_ui_dir() -> PathBuf {
+    // Packaged release builds never fall back to the build machine's
+    // `CARGO_MANIFEST_DIR` (e.g. `D:\a\zeron\zeron\apps\zgx\ui`).
+    #[cfg(all(feature = "beta", not(test)))]
+    {
+        #[cfg(windows)]
+        if let Some(root) = windows_install_root() {
+            return root.join("beta").join(about::APP_VERSION).join("ui");
+        }
+        #[cfg(not(windows))]
+        if let Ok(exe) = std::env::current_exe() {
+            let canonical = std::fs::canonicalize(&exe)
+                .ok()
+                .map(zeron_update::strip_verbatim_prefix);
+            let installed_at = windows_installed_at_env();
+            if let Some(first) = bundled_ui_candidates(
+                Platform::CURRENT,
+                &exe,
+                canonical.as_deref(),
+                installed_at.as_deref(),
+                about::APP_VERSION,
+            )
+            .into_iter()
+            .next()
+            {
+                return first;
+            }
+        }
+        PathBuf::from("ui")
+    }
+    #[cfg(not(all(feature = "beta", not(test))))]
+    {
+        PathBuf::from(env!("CARGO_MANIFEST_DIR")).join("ui")
+    }
+}
+
+/// Whether `plugins::builtin_dir()` points to a development source checkout
+/// rather than a packaged desktop resource root (always `false` in shipped
+/// `--features beta` builds).
+pub(crate) fn is_dev_builtin_root() -> bool {
+    !cfg!(feature = "beta")
+        && (dev::smoke_switch("ZERON_ZGX_UI").is_some() || bundled_ui().is_none())
+}
+
+#[cfg(any(not(all(windows, feature = "beta")), test))]
+#[derive(Clone, Copy, Debug, PartialEq, Eq)]
+enum Platform {
+    MacOs,
+    Windows,
+    Other,
+}
+
+#[cfg(any(not(all(windows, feature = "beta")), test))]
+impl Platform {
+    const CURRENT: Self = if cfg!(target_os = "macos") {
+        Self::MacOs
+    } else if cfg!(windows) {
+        Self::Windows
+    } else {
+        Self::Other
+    };
+}
+
+/// Resolve the single Windows install root for `exe` (preferring
+/// `canonical_exe` and validating `ZERON_INSTALLED_AT` for staged update
+/// trials) so repair, engine selection, and UI discovery always agree on one
+/// installation.

```

**File**: `apps/zgx/src/plugins/mod.rs` (modified, +1638/-41)
```diff
@@ -84,6 +84,9 @@ impl Item {
     pub fn hash(&self) -> &str {
         self.str("hash")
     }
+    pub fn builtin(&self) -> bool {
+        self.json["builtin"].as_bool().unwrap_or(false)
+    }
     fn list(&self, at: &Json) -> Vec<String> {
         at.as_array()
             .into_iter()
@@ -184,6 +187,13 @@ pub struct Bridge {
     fallbacks: RefCell<HashMap<String, usize>>,
     templates_page: Shared,
     failed_plugins: RefCell<recovery::Failures>,
+    list_version: RefCell<Option<(String, u64)>>,
+    connection_gen: Cell<u64>,
+    plugins_watch_gen: Cell<u64>,
+    builtin_registered: Cell<bool>,
+    saw_explicit_builtin_readiness: Cell<bool>,
+    user_root_confirmed: Cell<bool>,
+    reconcile_state: RefCell<ReconcileState>,
     ui: zgx::widgets::WeakUi,
     looks: looks::Cache,
     records: RefCell<HashMap<String, Shared>>,
@@ -201,6 +211,7 @@ pub struct Bridge {
     costs: RefCell<HashMap<String, Json>>,
     rewatch: RefCell<Option<zgx::task::LatestSender<()>>>,
     tasks: TaskSpawner,
+    plugins_watch: RefCell<Option<crate::engine::rpc::SetUpWatch>>,
     watches: RefCell<Vec<crate::engine::rpc::SetUpWatch>>,
     pub(crate) consent: RefCell<Option<consent::Consent>>,
     reviewed: Cell<bool>,
@@ -253,19 +264,103 @@ fn preload(b: &Rc<Bridge>) {
     }
 }
 
+fn accept_plugins_watch_generation(
+    active_gen: u64,
+    callback_gen: u64,
+    mark_builtin_registered: bool,
+    builtin_registered: &Cell<bool>,
+) -> bool {
+    if active_gen != callback_gen {
+        return false;
+    }
+    if mark_builtin_registered {
+        builtin_registered.set(true);
+    }
+    true
+}
+
+fn start_plugins_watch(b: &Rc<Bridge>, rpc: &Rpc, mark_builtin_registered: bool) {
+    let watch_gen = b.plugins_watch_gen.get().wrapping_add(1);
+    b.plugins_watch_gen.set(watch_gen);
+    let me = Rc::downgrade(b);
+    let wait_me = Rc::downgrade(b);
+    let watch = rpc.watch_set_up(
+        "WatchPlugins",
+        json!({}),
+        move |item| {
+            if let Some(b) = me.upgrade() {
+                if !accept_plugins_watch_generation(
+                    b.plugins_watch_gen.get(),
+                    watch_gen,
+                    mark_builtin_registered,
+                    &b.builtin_registered,
+                ) {
+                    return;
+                }
+                b.heard(&item);
+            }
+        },
+        move |again| {
+            if let Some(b) = wait_me.upgrade() {
+                b.wait_for_setup(again);
+            }
+        },
+    );
+    *b.plugins_watch.borrow_mut() = Some(watch);
+}
+
 fn connect(b: &Rc<Bridge>, rpc: &Rpc) {
+    let next_gen = b.connection_gen.get().wrapping_add(1);
+    b.connection_gen.set(next_gen);
+    b.user_root_confirmed.set(false);
+    b.saw_explicit_builtin_readiness.set(false);
+    if withhold_unconfirmed_user_items(&mut b.items.borrow_mut()) {
+        b.apply();
+    }
     let builtin = builtin_dir();
     if builtin.is_dir() {
+        b.builtin_registered.set(false);
+        let dev = crate::is_dev_builtin_root();
+        let me = Rc::downgrade(b);
+        let rpc_for_builtin = rpc.clone();
         b.tasks.spawn(async move {
             let asked = crate::auth::after_setup(|| {
                 let builtin = builtin.clone();
-                async move { call("SetBuiltinPlugins", json!({ "dir": builtin })).await }
+                let params = if dev {
+                    json!({ "dir": builtin, "dev": true })
+                } else {
+                    json!({ "dir": builtin })
+                };
+                async move { call("SetBuiltinPlugins", params).await }
             });
-            if let Err(error) = asked.await {
-                eprintln!("zeron-zgx: Zeron's own plugins weren't loaded: {error}");
+            match asked.await {
+                Ok(reply) => {
+                    if let Some(b) = me.upgrade()
+                        && b.connection_gen.get() == next_gen
+                    {
+                        if reply["roots"]["builtin"].as_bool().is_some()
+                            || b.saw_explicit_builtin_readiness.get()
+                        {
+                            b.saw_explicit_builtin_readiness.set(true);
+                            b.builtin_registered.set(true);
+                        } else {
+                            // Legacy engines omit `roots.builtin` and frame revisions:
+                            // replace the pre-registration watch and retire its
+                            // generation so a delayed pre-registration frame can never
+                            // erase built-ins after registration succeeds.
+                            start_plugins_watch(&b, &rpc_for_builtin, true);
+                        }
+                    }
+                }
+                Err(error) => {
+                    eprintln!("zeron-zgx: Zeron's own plugins weren't loaded: {error}");
+                }
             }
         });
+
```

**File**: `apps/zgx/src/plugins/recovery.rs` (modified, +142/-3)
```diff
@@ -1,12 +1,88 @@
-use std::collections::HashMap;
+//! When a plugin fails, Zeron goes on as if it weren't there, at once and
+//! with the window's state kept: no placeholder, no broken screen. (A
+//! template's files are blamed in `live`, where it's known which of the
+//! window's files are the template's.)
+//!
+//! Every script error reaches the host (`ScriptHost::on_error`), and says
+//! where it came from: a plugin's own VM's errors are named for it (`<id>:
+//! runtime error: …`: its init, a contribution's build, a filter, an
+//! effect), and a module it replaced, run as the app's, names a file in its
+//! snapshot. The plugin is withdrawn, its contributions, filters and
+//! replacements with it, until a new version or an edit of it arrives.
+//!
+//! Each failure is told once (`Failures::fail` answers whether it's new).
+
+use std::collections::{HashMap, HashSet};
+use std::path::{Path, PathBuf};
 
 use zgx_script::Plugin;
 
+/// Normalize a path string for exact entry-path comparison across macOS
+/// `/private` aliases and Windows/Unix path separators.
+fn normalized_entry_key(path: &str) -> String {
+    let slashes = path.replace('\\', "/");
+    slashes.strip_prefix("/private").unwrap_or(&slashes).to_owned()
+}
+
+/// Match a direct file-open error line emitted by zgx-script's loader
+/// (`<exact plugin.entry>: <OS error>`), returning `(plugin_id, entry_path)`.
+/// Matches ONLY at column 0 against a loaded plugin's exact entry path so one
+/// plugin can never frame another by mentioning its path inside an error
+/// message (R26).
+fn direct_entry_match(line: &str, plugins: &[Plugin]) -> Option<(String, PathBuf)> {
+    let line_norm = normalized_entry_key(line);
+    for plugin in plugins {
+        let entry_norm = normalized_entry_key(&plugin.entry.to_string_lossy());
+        if !entry_norm.is_empty()
+            && line_norm
+                .strip_prefix(&entry_norm)
+                .is_some_and(|rest| rest.starts_with(": "))
+        {
+            return Some((plugin.name.clone(), plugin.entry.clone()));
+        }
+    }
+    None
+}
+
+/// All plugins blamed by a contiguous leading block of direct loader
+/// entry-open diagnostics (`<entry>: <os error>`, possibly multiline when
+/// several plugins failed to open in the same load pass, e.g. localized
+/// Windows `os error 3` after an engine restart).
+///
+/// Stops at the first non-matching line so a mixed report containing a VM or
+/// app runtime error whose body/traceback happens to mention another plugin's
+/// entry path can never withdraw an unrelated plugin (R26).
+pub fn missing_entry_failures(error: &str, plugins: &[Plugin]) -> Vec<(String, PathBuf)> {
+    let mut seen = HashSet::new();
+    let mut out = Vec::new();
+    for line in error.lines().map(str::trim).filter(|l| !l.is_empty()) {
+        let Some((id, entry)) = direct_entry_match(line, plugins) else {
+            break;
+        };
+        if seen.insert(id.clone()) {
+            out.push((id, entry));
+        }
+    }
+    out
+}
+
+/// The plugin `error` is on, of those loaded, if any: the VM it names
+/// first (a plugin's own), else a direct loader entry-open failure
+/// (`<plugin.entry>: <os error>`), else the file it's at, exactly (a module a
+/// plugin replaced, run as the app's), never words anywhere in it (one
+/// plugin's message naming another's snapshot once had that one withdrawn).
 pub fn blame(error: &str, plugins: &[Plugin]) -> Option<String> {
     if let Some(plugin) = plugins.iter().find(|p| error.starts_with(&format!("{}: ", p.name))) {
         return Some(plugin.name.clone());
     }
-    let at = std::path::Path::new(located(error)?);
+    // Direct entry-open error from zgx-script (no VM prefix, no `:line:`).
+    if let Some(first) = error.lines().map(str::trim).find(|l| !l.is_empty())
+        && let Some((id, _)) = direct_entry_match(first, plugins)
+    {
+        return Some(id);
+    }
+    // A file of its snapshot, run as the app's: where the error is.
+    let at = Path::new(located(error)?);
     plugins
         .iter()
         .find(|p| p.entry.parent().is_some_and(|dir| within(at, dir)))
@@ -21,6 +97,9 @@ fn located(error: &str) -> Option<&str> {
 }
 
 fn within(file: &std::path::Path, dir: &std::path::Path) -> bool {
+    if dir.as_os_str().is_empty() {
+        return false;
+    }
     let bare = |p: &std::path::Path| p.strip_prefix("/private").map(|rest| std::path::Path::new("/").join(rest)).unwrap_or_else(|_| p.to_path_buf());
     bare(file).starts_with(bare(dir))
 }
@@ -67,6 +146,8 @@ impl Failures {
     }
 }
 
+/// Why a plugin failed, as its row in Settings → Plugins says it: zgx's rules
+/// for plugins in words its author can act on, any other error as it is.
 pub fn reason(error: &str) -> String {
     let line = first_line(error);
     rule_broken(&line).unwrap_or(line)
@@ -104,9 +185,10 @@ fn rule_broken(line: &str) -> Option<String> {
 pub fn first_line(error: &str) -> String {
     let line
```

**File**: `apps/zgx/src/plugins/remote.rs` (modified, +6/-1)
```diff
@@ -56,7 +56,12 @@ impl Remote {
         if self.target.borrow().as_deref() != Some(device) {
             return None;
         }
-        self.items.borrow().iter().find(|i| i.id() == id).cloned()
+        let items = self.items.borrow();
+        items
+            .iter()
+            .find(|i| i.id() == id && i.builtin())
+            .or_else(|| items.iter().find(|i| i.id() == id))
+            .cloned()
     }
 
     fn publish(&self) {
```

**File**: `apps/zgx/src/transcript_scroll_tests.rs` (modified, +63/-0)
```diff
@@ -245,3 +245,66 @@ fn a_synced_chat_scrolled_up_from_its_end_passes_through_every_message() {
         scroll_up_through(24., meanwhile);
     }
 }
+
+/// Regression for err_abee9da546272ba1: `waiting_line` in `ds/transcript.luau`
+/// called `turn_line(said)` before `local function turn_line` was in lexical
+/// scope, throwing `attempt to call a nil value` whenever `turn_state` returned
+/// a non-step `TurnLine` under a waiting prompt (e.g. host offline / signed out).
+#[test]
+fn waiting_prompt_renders_plain_turn_state_line_without_error() {
+    const SCRIPT: &str = r#"
+local ds = require("@ds")
+ds.setup()
+local T = require("@ds/transcript")
+local messages = ui.state("messages", {
+	{ id = "u1", role = "user", text = "Hello", waiting = true },
+})
+local View = ui.component(function()
+	return ui.column {
+		w_full = true,
+		h_full = true,
+		T.Transcript {
+			messages = messages,
+			turn_state = function(_m, _sending)
+				return { text = "Can't reach desktop", spinner = false }
+			end,
+		},
+	}
+end)
+return View {}
+"#;
+    let ui_path = ui();
+    let dir = std::env::temp_dir().join(format!(
+        "zeron-waiting-turn-state-{}-{}",
+        std::process::id(),
+        std::time::SystemTime::now()
+            .duration_since(std::time::UNIX_EPOCH)
+            .map(|d| d.as_nanos())
+            .unwrap_or(0)
+    ));
+    std::fs::create_dir_all(dir.join("ds").join("themes")).unwrap();
+    for theme in ["zeron-dark.json", "zeron-light.json"] {
+        std::fs::copy(
+            ui_path.join("ds").join("themes").join(theme),
+            dir.join("ds").join("themes").join(theme),
+        )
+        .unwrap();
+    }
+    let entry = dir.join("app.luau");
+    std::fs::write(&entry, SCRIPT).unwrap();
+    let mut app = TestApp::new(move |runtime| {
+        ScriptHost::new(runtime, entry)
+            .package("ds", ui_path.join("ds"))
+            .i18n(ui_path.join("locales"), "en")
+    });
+    app.frame();
+    app.frame();
+    let error = app.error();
+    let tree = app.tree();
+    let _ = std::fs::remove_dir_all(&dir);
+    assert_eq!(error, None);
+    assert!(
+        tree.contains("Can't reach desktop"),
+        "expected turn_state status line in tree:\n{tree}"
+    );
+}
```

#### Recent Merged Pull Requests:
- **PR #1779** (2026-12-08): fix(zgx): harden Luau UI stability across reply pictures, markdown UTF-8, sidebar registers, settings, and mentions (@zeronsh[bot])
- **PR #1778** (2026-12-08): CI: supersede stale main CI runs on push to prevent concurrency deadlock (@wingleeio)
- **PR #1774** (2026-12-07): CI: Cloudflare R2 sccache, prebuilt zgx-cli, mold linker, and fast tests (@wingleeio)
- **PR #1773** (2026-12-08): Privacy policy, error reporting Settings toggle, summary retention cleanup, and Terms link spacing (@SinaKhalili)
- **PR #1772** (2026-12-07): Zeron 0.3.26 (@wingleeio)
- **PR #1764** (2026-12-07): Providers: API keys on other devices, Cloud keys named and renamable (@zeronsh[bot])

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

## X. engine,preview,sync): harden shutdown, chat2 outbox/row cap, fff-search lifecycl

**RULE**:
When implementing operations in `apps/zeron/src/crash.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zeronsh/zeron. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f83adc17`: engine,preview,sync): harden shutdown, chat2 outbox/row cap, fff-search lifecycle, and WebRTC telemetry. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/zeron/src/crash.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    if !zeron_cli::should_capture_error_log(record.target) {
        return;
    }

    #[test]
    fn filters_webrtc_ice_probe_errors_while_keeping_engine_errors() {
        assert!(!zeron_cli::should_capture_error_log(
            "webrtc::peer_connection::driver"
        ));
        assert!(!zeron_cli::should_capture_error_log(
            "webrtc::peer_connection::transports::stun_gatherer"
        ));
        assert!(!zeron_cli::should_capture_error_log(
            "rtc_sctp::association"
        ));
        assert!(zeron_cli::should_capture_error_log(
            "zeron_engine::doc_host"
        ));
    }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f83adc17` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
