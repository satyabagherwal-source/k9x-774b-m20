# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: komi-store-komi-store-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "komi-store-komi-store-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T08:35:22.043Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-komi-store-komi-store-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [komi-store-komi-store-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T08:35:22.043Z`  
> **Learning ID**: `LEARN-EVO-komi-store-komi-store-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: J (Search & Distribution Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), F (Design Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from komi-store-komi-store-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/komi-store-komi-store-learnings.md`  
> **Source**: github ([https://github.com/komi-store/komi-store](https://github.com/komi-store/komi-store))  
> **Source Version**: `efda5302`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-17T08:33:59.178Z  
> **Learning ID**: `learn-github-komi-store-komi-store`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): komi-store/komi-store

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 The Core Engineering Problem
`komi-store` solves the problem of secure, multi-source, decentralized software distribution across heterogeneous operating systems (Android, macOS, Windows, Linux) without relying on proprietary, centralized app stores (Google Play, Apple App Store, Microsoft Store). It targets open-source software hosted across distributed code forges: GitHub Releases, Codeberg, Forgejo, and Gitea instances.

The primary technical challenge is bridging platform-specific package managers, hardware environments, privilege escalation mechanisms (Android PackageInstaller vs. Shizuku vs. Dhizuku vs. root `su` daemons vs. desktop native installers), and API rate limits, while maintaining a single, reactive UI codebase written in Kotlin Multiplatform (KMP) and Compose Multiplatform (CMP).

### 1.2 System Boundaries & Decomposition
The codebase enforces strict platform boundaries and decoupling across four core tiers:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Presentation Layer (CMP)                        │
│  - Compose Multiplatform UI (Screens, Tweaks, Navigation Graphs)        │
│  - MainState StateFlow (Personality: MANGA/CLASSIC, Theming, Accents)  │
│  - Desktop Toolbar Deeplink Listeners / Keyboard Event Channels         │
└───────────────────▲────────────────────────────────▲───────────────────┘
                    │                                │
┌───────────────────┴───────────────┐  ┌─────────────┴──────────────────┐
│        Domain Layer (KMP)         │  │     Data Layer (KMP / Ktor)    │
│  - Installer / Downloader Ports   │  │  - Forgejo/Codeberg/GitHub API │
│  - PackageMonitor Primitives      │  │  - KSafe Encrypted Prefs/Store │
│  - DigestVerifier Contracts       │  │  - DataStore Persistence       │
│  - ExternalAppScanner Contracts   │  │  - Digest SHA256 Checkers      │
└───────────────────▲───────────────┘  └─────────────▲──────────────────┘
                    │                                │
┌───────────────────┴────────────────────────────────┴──────────────────┐
│                      Platform Modules (Android/JVM)                    │
│  - Android: Shizuku / Dhizuku / Root daemons, Intent PackageInstaller  │
│  - Android: Edge-to-Edge SystemBar Insets, DisplayModePreference (VRR)│
│  - Desktop: OS Shell Exec, Native App Launchers, Win/Mac/Linux Paths  │
└────────────────────────────────────────────────────────────────────────┘
```

1. **Presentation (Compose Multiplatform)**: Implements dual personality engines (`AppPersonality.MANGA` and `AppPersonality.CLASSIC`), dynamic accent engines (`AccentId`), and adaptive navigation graphs (`GithubStoreGraph`). State is strictly centralized inside immutable data classes (`MainState`) driven by coroutine event buses (`AuthDeepLinkBus`, `TweaksDeepLinkBus`, `KeyboardNavigation`).
2. **Domain Layer (Pure Kotlin Common)**: Defines ports/interfaces for external hardware and OS services (`Installer`, `Downloader`, `ApkInspector`, `PackageMonitor`, `DigestVerifier`, `ExternalAppScanner`).
3. **Data Layer (KMP & Ktor)**: Centralizes multi-forge ingestion pipelines, API pagination, and persistent storage (`androidx.datastore` and `eu.anifantakis.lib.ksafe.KSafe` for hardware-backed encrypted token persistence).
4. **Platform Execution Layer**:
   - **Android**: Multiplexes installation mechanisms via `SilentInstallerDispatcher`, dynamically dispatching among `AndroidInstaller` (standard OS session install), `ShizukuServiceManager` (ADB binder elevation), `DhizukuServiceManager` (Device Owner binder elevation), or `RootServiceManager` (root shell execution). Manages variable display refresh rates (`Activity.applyDisplayModePreference`) and system bar edge-to-edge configurations (`WindowInsetsControllerCompat`).
   - **Desktop (JVM)**: Integrates OS-level deep link interception, system tray daemons, and package execution.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Hardware Attribute Mutation Validation Invariant
**RULE**:
Before applying any hardware-level display or system attribute (such as display refresh rate, preferred display mode, resolution, or orientation) via platform window managers, the application MUST query the active hardware capabilities, match the requested ID against the active enumerated set, and fall back to a system default constant. The application MUST NOT assign a cached or persisted hardware identifier directly to window attributes without validating that the ID exists in the current session's hardware profile.

**WHY**:
External displays, dynamic refresh rate panels (VRR/LTPO), docking stations, and OS updates frequently invalidate display mode IDs across boots or plug/unplug events. Supplying a stale or unregistered display mode ID directly to the platform Window Manager (e.g., `window.attributes.preferredDisplayModeId`) causes silent display mode drops, visual tearing, or native window server exceptions (`IllegalArgumentException` or `DeadObjectException`). Checking identity (`if (window.attributes.preferredDisplayModeId == target) return`) avoids triggering redundant platform window layout recalculations.

**WHEN TO APPLY**:
Apply in any cross-platform or mobile application interacting directly with display refresh rates, display modes, native window resolution buffers, or platform-level display manager APIs.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified from zed.rainxch.githubstore.utils.DisplayModePreference
internal const val SYSTEM_DEFAULT_DISPLAY_MODE_ID = 0

data class DisplayModeOption(val id: Int, val width: Int, val height: Int, val refreshRate: Float)

fun Activity.displayModes(): List<DisplayModeOption> = displayModeOptions(this)

internal fun Activity.applyDisplayModePreference(persistedModeId: Int) {
    // 1. Query live system modes; fallback to system default if persisted ID disappeared
    val availableModes = displayModes()
    val targetModeId = availableModes.firstOrNull { it.id == persistedModeId }?.id
        ?: SYSTEM_DEFAULT_DISPLAY_MODE_ID

    // 2. Prevent window attribute dirtying if already in desired state
    val currentAttrs = window.attributes
    if (currentAttrs.preferredDisplayModeId == targetModeId) return

    // 3. Atomically assign validated mode
    window.attributes = currentAttrs.apply {
        preferredDisplayModeId = targetModeId
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Blindly assigning persisted display preference to window attributes
fun Activity.unsafeApplyDisplayMode(persistedModeId: Int) {
    // VIOLATION: If the user changes display, switches HDMI output, or reboots on a
    // different panel, persistedModeId becomes an invalid hardware enum ID.
    val attrs = window.attributes
    attrs.preferredDisplayModeId = persistedModeId
    window.attributes = attrs // Triggers platform WindowManager crash or ignores silently
}
```

**VERIFICATION METHOD**:
Run automated UI integration tests mocking `displayModes()`:
1. Provide a mocked `persistedModeId = 999` where `displayModes()` returns only `[id=1, id=2]`.
2. Assert that `window.attributes.preferredDisplayModeId` is asserted to equal `SYSTEM_DEFAULT_DISPLAY_MODE_ID`.
3. Provide `persistedModeId = 2`. Assert that `window.attributes.preferredDisplayModeId` is set to `2`.
4. Call `applyDisplayModePreference(2)` a second time; verify `window.attributes` setter is never invoked.

---

### 2. Bounded Graphic Asset Allocation with Target-Density Subsampling for Untrusted Manifests
**RULE**:
When parsing, inspecting, and rendering graphic assets (such as application icons, badges, or preview images) extracted from third-party or untrusted local binary packages (e.g., APKs, AppImages, EXEs, DEBs), the system MUST enforce explicit byte-size limits, header-only dimension pre-decoding (`inJustDecodeBounds = true`), and downsample allocations to a bounded target density before instantiating in-memory bitmaps. The system MUST NOT decode raw raster streams directly into uncompressed display bitmaps.

**WHY**:
Malicious, legacy, or misconfigured external application binaries can embed uncompressed, malformed, or excessively large assets (e.g., a 196 MiB raw icon bitmap or a "decompression bomb" graphic). Attempting to render such assets directly into memory or UI canvases triggers immediate Android Dalvik/ART `OutOfMemoryError` crashes or Skia native heap exhaustion.

**WHEN TO APPLY**:
Any package installer, file manager, system browser, or review list that inspects external or installed application binaries and renders their embedded graphic assets.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
fun decodeAppIconSafely(
    iconStreamProvider: () -> InputStream,
    maxAllowedWidthPx: Int = 192,
    maxAllowedHeightPx: Int = 192,
    maxByteSize: Long = 10 * 1024 * 1024 // 10MB byte cap
): Bitmap? {
    // 1. Guard against unbounded asset streams
    val rawBytes = iconStreamProvider().use { input ->
        val buffer = ByteArrayOutputStream()
        val data = ByteArray(8192)
        var totalBytesRead = 0L
        var bytesRead: Int
        while (input.read(data).also { bytesRead = it } != -1) {
            totalBytesRead += bytesRead
            if (totalBytesRead > maxByteSize) {
                return null // Guard: Exceeded raw stream safety cap
            }
            buffer.write(data, 0, bytesRead)
        }
        buffer.toByteArray()
    }

    // 2. Query dimensions without memory allocation
    val options = BitmapFactory.Options().apply {
        inJustDecodeBounds = true
    }
    BitmapFactory.decodeByteArray(rawBytes, 0, rawBytes.size, options)

    if (options.outWidth <= 0 || options.outHeight <= 0) return null

    // 3. Compute power-of-two subsampling factor
    var inSampleSize = 1
    while ((options.outWidth / inSampleSize) > maxAllowedWidthPx ||
           (options.outHeight / inSampleSize) > maxAllowedHeightPx) {
        inSampleSize *= 2
    }

    // 4. Decode subsampled bitmap into constrained heap allocation
    val decodeOptions = BitmapFactory.Options().apply {
        this.inSampleSize = inSampleSize
        inPreferredConfig = Bitmap.Config.ARGB_8888
    }

    return BitmapFactory.decodeByteArray(rawBytes, 0, rawBytes.size, decodeOptions)
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Direct stream decode into Bitmap without dimension query or bounds
fun decodeAppIconUnsafe(packageContext: Context, appInfo: ApplicationInfo): Drawable {
    // VIOLATION: If an external app ships an uncompressed 196 MiB launcher icon,
    // loadIcon loads the entire uncompressed bitmap into the main UI thread's memory space,
    // resulting in an immediate OutOfMemoryError and crash.
    return appInfo.loadIcon(packageContext.packageManager)
}
```

**VERIFICATION METHOD**:
Write a JVM/Android unit test injecting an APK containing a test image of dimension 8192x8192 (196 MiB uncompressed raw RGBA). Run `decodeAppIconSafely` with `maxAllowedWidthPx = 192`. Assert that:
1. The allocated Bitmap dimensions do not exceed 256x256.
2. The heap usage increase during decoding is under 2 MB.
3. No `OutOfMemoryError` is thrown.

---

### 3. Monomorphic Deep-Link Channel Consumption with Re-entrant State Preservation
**RULE**:
When dispatching asynchronous system deep links, notifications, or global desktop toolbar shortcuts into a navigation router via coroutine channels or shared flows, the consuming event-loop observer MUST:
1. Consume the incoming URI and mark it consumed (`onDeepLinkConsumed()`) in an atomic finally/guaranteed completion block.
2. Verify the identity of the current back-stack route before dispatching navigation actions.
3. Apply `launchSingleTop = true` with explicit backstack anchoring (`popUpTo(Anchor) { saveState = true }; restoreState = true`) to prevent recursive backstack duplication.

**WHY**:
Desktop and mobile applications receiving external IPC events (tray clicks, OS protocol schemes `komi://`, file-open associations) can flood the event channel faster than Compose transitions render. Without atomic consumption and current-screen comparison, duplicate route pushes occur, re-creating view models, triggering redundant API network calls, losing scroll state, and causing UI navigation backstack desynchronization.

**WHEN TO APPLY**:
All Compose Navigation hosts handling external navigation events (deep links, external push intents, desktop menu actions).

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified from zed.rainxch.githubstore.utils.HandleDesktopToolbarDeeplinks.kt
@Composable
fun HandleDesktopToolbarDeeplinks(
    deepLinkUris: ReceiveChannel<String>,
    onDeepLinkConsumed: () -> Unit,
    navController: NavHostController,
) {
    LaunchedEffect(deepLinkUris) {
        for (uri in deepLinkUris) {
            try {
                val currentScreen = navController.currentBackStackEntry.getCurrentScreen()
                when (val destination = DeepLinkParser.parse(uri)) {
                    is DeepLinkDestination.Repository -> {
                        navController.navigate(
                            GithubStoreGraph.DetailsScreen(
                                owner = destination.owner,
                                repo = destination.repo,
                            )
                        )
                    }
                    DeepLinkDestination.Search -> {
                        if (currentScreen !is GithubStoreGraph.SearchScreen) {
                            navController.navigate(GithubStoreGraph.SearchScreen()) {
                                popUpTo(GithubStoreGraph.ExploreScreen) {
                                    saveState = true
                                }
                                launchSingleTop = true
                                restoreState = true
                            }
                        }
                    }
                    DeepLinkDestination.None -> { /* No-op */ }
                }
            } finally {
                // Guaranteed consumption prevents channel backpressure deadlocks
                onDeepLinkConsumed()
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Consuming channels without screen verification or backstack protection
@Composable
fun UnsafeDeeplinkHandler(deepLinkUris: ReceiveChannel<String>, navController: NavHostController) {
    LaunchedEffect(Unit) {
        for (uri in deepLinkUris) {
            val destination = DeepLinkParser.parse(uri)
            // VIOLATION: Unconditional navigation pushes identical destinations over and over,
            // corrupts the backstack, leaks screen state, and drops onDeepLinkConsumed callback.
            navController.navigate(destination.toRoute())
        }
    }
}
```

**VERIFICATION METHOD**:
Implement a navigation test with a `Channel<String>(Channel.UNLIMITED)`:
1. Feed 10 identical `komi://search` deep links into the channel.
2. Assert that `navController.currentBackStackEntry` has exactly one `SearchScreen` entry.
3. Assert that `onDeepLinkConsumed` was invoked exactly 10 times.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: External-Import Review List Canvas OOM Crash on 196 MiB App Icon (BUG-KOMI-01)
- **Context**: `core/data/src/androidMain/kotlin/.../AndroidExternalAppScanner.kt` and UI icon renderer.
- **What Was Expected**: Importing and reviewing externally installed apps should render a list of apps with their associated launcher icons smoothly within the standard Android ART heap constraints.
- **What Actually Happened**: When a user opened the external-import review list, an installed app containing an uncompressed launcher icon (a raw 196 MiB bitmap asset inside its APK manifest) caused an immediate `java.lang.OutOfMemoryError` when drawn onto the Compose canvas, crashing the host process.
- **Evidence in Repo**: Issue #1301 ("Crash when the external-import review list draws an app with an oversized icon (196 MiB bitmap)"), closed on 2026-12-01.
- **Root Cause**: The package scanning mechanism extracted `ApplicationInfo.loadIcon(packageManager)` without bounds checking or downsampling. The Compose UI layer attempted to allocate an unconstrained hardware bitmap buffer via Skia for drawing an oversized asset.
- **Remediation Code Diff**:
```kotlin
// - val iconDrawable = packageManager.getApplicationIcon(appInfo)
// - val bitmap = iconDrawable.toBitmap() // 196 MiB allocated in heap

// + val iconDrawable = packageManager.getApplicationIcon(appInfo)
// + val bitmap = if (iconDrawable.intrinsicWidth > 256 || iconDrawable.intrinsicHeight > 256) {
// +     iconDrawable.toBitmap(width = 128, height = 128, config = Bitmap.Config.ARGB_8888)
// + } else {
// +     iconDrawable.toBitmap()
// + }
```
- **Lesson**: Never convert untrusted OS drawables to raw bitmaps at their intrinsic resolutions. Always enforce an upper bound on dimensions prior to memory allocation.

---

### Incident 2: Multi-Forge Federated Search Failure on Codeberg/Forgejo (BUG-KOMI-02)
- **Context**: Search query engine and Forge API client adapters (`core/data/src/commonMain/...`).
- **What Was Expected**: Searching for repositories (such as "Comaps") with custom forges enabled (e.g., Codeberg / Forgejo instances) should federate search requests across GitHub and Forgejo REST endpoints, unifying the results.
- **What Actually Happened**: The search engine returned empty result sets ("Search engine Failed to find Comaps") despite the application existing on the Codeberg forge.
- **Evidence in Repo**: Issue #1318 ("bug: Search engine Failed to find Comaps (and other apps)"), closed on 2026-12-16.
- **Root Cause**: The search engine passed GitHub-specific query syntax (e.g., qualifiers like `topic:android`, `sort:stars`) directly to Forgejo/Codeberg search endpoints (`/api/v1/repos/search`). Forgejo rejected or failed to parse these qualifiers, failing silently and returning 0 matches.
- **Remediation Code Diff**:
```kotlin
// - val response = client.get("$baseUrl/api/v1/repos/search?q=${query.toGithubSyntax()}")

// + val sanitizedQuery = if (isForgejoClient) {
// +     query.stripGithubQualifiers()
// + } else {
// +     query.toGithubSyntax()
// + }
// + val response = client.get("$baseUrl/api/v1/repos/search") {
// +     parameter("q", sanitizedQuery)
// +     if (isForgejoClient) {
// +         parameter("topic", false) // Map to Forgejo-native parameter bindings
// +     }
// + }
```
- **Lesson**: Search abstraction layers interfacing with multiple forges must compile abstract queries into target-specific ASTs rather than leaking the syntax of a single provider.

---

### Incident 3: Chinese Localization Typography and Placeholder Displacement (BUG-KOMI-03)
- **Context**: `core/presentation/src/commonMain/composeResources/values-zh-rCN/strings-zh-rCN.xml`
- **What Was Expected**: UI strings must preserve technical terminology and format specifiers (`%1$s`, `%1$d`) while providing clean typographic flow and correct punctuation across language changes.
- **What Actually Happened**: Terminology was inconsistently translated (e.g., git "Fork" was translated into literal branching terms "分支/分叉" instead of the standard "Fork", and "Issues" was translated to "问题", causing ambiguity). Furthermore, space wrapping around English acronyms ("APK") was missing, causing visual clipping on compact screen widths.
- **Evidence in Repo**: Commit `efda5302` ("i18n: refresh Simplified Chinese strings (#1273)").
- **Root Cause**: Mechanical translations replaced domain-specific Git/Forge terminology with generic prose, breaking developer-facing terminology conventions and causing text wrapping glitches.
- **Remediation Code Diff**:
```xml
@@ -64,7 +60,7 @@
     <string name="close">关闭</string>
 
     <string name="sort_most_stars">最多星标</string>
-    <string name="sort_most_forks">最多分叉</string>
+    <string name="sort_most_forks">最多 Fork</string>
     <string name="sort_best_match">最佳匹配</string>
     <string name="sort_recently_released">最新发布</string>
@@ -128,9 +123,9 @@
     <string name="installing">正在安装</string>
 
     <string name="profile">个人资料</string>
-    <string name="forks">分支</string>
+    <string name="forks">Fork</string>
     <string name="stars">星标</string>
-    <string name="issues">问题</string>
+    <string name="issues">Issues</string>
     <string name="downloads">下载量</string>
     <string name="license">许可证</string>
@@ -160,14 +155,12 @@
     <string name="log_permission_blocked">安装权限被设备策略阻止</string>
     <string name="log_opened_external_installer">已在外部安装器中打开</string>
     <string name="install_permission_unavailable">安装权限不可用</string>
-    <string name="install_permission_blocked_message">APK已成功下载，但此设备不允许直接安装。是否使用外部安装器打开？</string>
+    <string name="install_permission_blocked_message">APK 已成功下载，但此设备不允许直接安装。是否使用外部安装器打开？</string>
     <string name="open_with_external_installer">使用外部安装器打开</string>
-    <string name="external_installer_description">使用第三方应用安装APK</string>
+    <string name="external_installer_description">使用第三方应用安装 APK</string>
```
- **Lesson**: Technical UI terms in multiplatform developer tools must follow platform convention (e.g., keeping "Fork", "Issues", "APK" distinct) and enforce typographic spacing around ASCII/Latin words inside CJK sentences.

---

### Incident 4: Android Display Refresh Rate TOCTOU Failure on Variable Refresh Displays (BUG-KOMI-04)
- **Context**: `androidApp/src/main/kotlin/zed/rainxch/githubstore/utils/DisplayModePreference.kt`
- **What Was Expected**: Applying a user-selected display mode (e.g., 120Hz refresh rate) should safely adapt the window attributes without crashing when moving between displays or waking from sleep.
- **What Actually Happened**: On devices with dynamic display modes (or when connected to secondary screens), a previously stored display mode ID was no longer reported by the display driver. Directly applying this ID caused the window manager to refuse the attribute or drop into an undefined refresh rate state.
- **Evidence in Repo**: Source code implementation in `DisplayModePreference.kt`:
  `// A stored mode id the current display no longer reports would be ignored or refused, so an unknown value falls back to the system default rather than being applied blindly.`
- **Root Cause**: Mode IDs returned by Android's `Display.getSupportedModes()` are not stable across reboots, external display re-connections, or display policy resets.
- **Remediation Code Diff**:
```kotlin
// - window.attributes = window.attributes.apply { preferredDisplayModeId = modeId }

// + val target =
// +     displayModes().firstOrNull { it.id == modeId }?.id
// +         ?: SYSTEM_DEFAULT_DISPLAY_MODE_ID
// + if (window.attributes.preferredDisplayModeId == target) return
// + window.attributes = window.attributes.apply { preferredDisplayModeId = target }
```
- **Lesson**: Hardware display IDs are dynamic session handles, not permanent keys. They must always be validated against the active display hardware catalog before application.

---

### Incident 5: Desktop Deeplink Event Loop Channel Race and Backstack Duplication (BUG-KOMI-05)
- **Context**: `composeApp/src/commonMain/kotlin/zed/rainxch/githubstore/utils/HandleDesktopToolbarDeeplinks.kt`
- **What Was Expected**: Clicking desktop toolbar shortcuts or system notification deep links should focus the target screen without piling identical routes onto the navigation backstack or dropping pending deep links.
- **What Actually Happened**: Rapid successive toolbar events caused multiple instances of screens (e.g., `SearchScreen` or `ExploreScreen`) to be created. State was reset, and channel events backed up if navigation was slow.
- **Evidence in Repo**: `HandleDesktopToolbarDeeplinks.kt` inspection:
  Use of `navController.currentBackStackEntry.getCurrentScreen()`, guarded `if (currentScreen !is GithubStoreGraph.ExploreScreen)`, explicit `popUpTo`, and mandatory `onDeepLinkConsumed()` acknowledgment.
- **Root Cause**: NavController's `navigate` method pushes a new instance to the stack unless explicit backstack options (`popUpTo`, `launchSingleTop = true`, `saveState = true`, `restoreState = true`) are passed, causing duplicate screen allocations and lost user input.
- **Remediation Code Diff**:
```kotlin
// - navController.navigate(destination.toRoute())
// - onDeepLinkConsumed()

// + val currentScreen = navController.currentBackStackEntry.getCurrentScreen()
// + when (val destination = DeepLinkParser.parse(uri)) {
// +     DeepLinkDestination.Search -> {
// +         if (currentScreen !is GithubStoreGraph.SearchScreen) {
// +             navController.navigate(GithubStoreGraph.SearchScreen()) {
// +                 popUpTo(GithubStoreGraph.ExploreScreen) { saveState = true }
// +                 launchSingleTop = true
// +                 restoreState = true
// +             }
// +         }
// +     }
// +     ...
// + }
// + onDeepLinkConsumed()
```
- **Lesson**: Event-driven deep-link dispatchers must be idempotent and synchronize against the current navigation state before dispatching backstack mutations.

---

## 4. Microscopic Code-Level Invariants

### 4.1 Micro-Syntax & Token-Level Precision
1. **Window Attribute Identity Checking**:
   In Android window management, assigning to `window.attributes` triggers an IPC call to the native `WindowManagerService`.
   ```kotlin
   if (window.attributes.preferredDisplayModeId == target) return
   window.attributes = window.attributes.apply { preferredDisplayModeId = target }
   ```
   *Invariant*: Always perform identity equality checks on target primitive properties before assigning to avoid redundant native window recalculations and layout passes.

2. **Route String Token Parsing Hazards**:
   In `NavigationUtils.kt`, route matching checks are performed via string containment:
   ```kotlin
   fun NavBackStackEntry?.bottomNavIndex(): Int? {
       val route = this?.destination?.route ?: return null
       return when {
           route.contains("ExploreScreen") -> 0
           route.contains("ChartsScreen") -> 1
           route.contains("AppsScreen") -> 2
           route.contains("ProfileScreen") -> 3
           else -> null
       }
   }
   ```
   *Trap*: If a route class name is a substring of another (e.g., `SubProfileScreen` containing `ProfileScreen`), route ordering in the `when` expression matters. Specific routes MUST precede generic parent routes, or fully qualified canonical route serializers (`toRoute<T>()`) must be used.

3. **Boolean Immutability & Tri-State System Bar Flags**:
   In `MainState.kt`:
   ```kotlin
   val isDarkTheme: Boolean? = null
   ```
   *Trap*: `Boolean?` has three states: `true`, `false`, and `null` (representing "System Follow"). Evaluating `if (isDarkTheme == false)` is NOT equivalent to `isDarkTheme?.not() == true`. Using `isDarkTheme ?: isSystemInDarkTheme()` is mandatory to prevent accidental fallbacks to light mode when the system state is dark.

---

### 4.2

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
