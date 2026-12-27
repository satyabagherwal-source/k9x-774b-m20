# Domain G — Architecture Intelligence: Architecture Intelligence: komi-store-komi-store-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "komi-store-komi-store-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T12:18:11.131Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-komi-store-komi-store-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [komi-store-komi-store-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T12:18:11.131Z`  
> **Learning ID**: `LEARN-EVO-komi-store-komi-store-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), F (Design Intelligence), H (Technical Construction Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from komi-store-komi-store-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/komi-store-komi-store-learnings.md`  
> **Source**: github ([https://github.com/komi-store/komi-store](https://github.com/komi-store/komi-store))  
> **Source Version**: `cadc0bf2`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T12:13:06.435Z  
> **Learning ID**: `learn-github-komi-store-komi-store`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): komi-store/komi-store

> **Canonical Artifact**: `07_PROJECT_LEARNING/komi-store-komi-store-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/komi-store/komi-store](https://github.com/komi-store/komi-store))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-27T12:13:06.318Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `komi-store/komi-store`
- **Description**: 🩵 A free, open-source app store for developers' releases on GitHub, Codeberg & Forgejo — browse, discover, and install apps with one click. Formerly GitHub Store.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 27204 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `androidApp/src/main/kotlin/zed/rainxch/githubstore/utils/DisplayModePreference.kt`
```
package zed.rainxch.githubstore.utils

import android.app.Activity
import zed.rainxch.core.domain.repository.SYSTEM_DEFAULT_DISPLAY_MODE_ID
import zed.rainxch.core.presentation.utils.DisplayModeOption
import zed.rainxch.core.presentation.utils.displayModeOptions

internal fun Activity.displayModes(): List<DisplayModeOption> = displayModeOptions(this)

// A stored mode id the current display no longer reports would be ignored or refused, so an
// unknown value falls back to the system default rather than being applied blindly.
internal fun Activity.applyDisplayModePreference(modeId: Int) {
    val target =
        displayModes().firstOrNull { it.id == modeId }?.id
            ?: SYSTEM_DEFAULT_DISPLAY_MODE_ID
    if (window.attributes.preferredDisplayModeId == target) return
    window.attributes = window.attributes.apply { preferredDisplayModeId = target }
}

```

### Core Architecture Module: `androidApp/src/main/kotlin/zed/rainxch/githubstore/utils/SystemBarUtils.kt`
```
package zed.rainxch.githubstore.utils

import android.app.Activity
import androidx.core.view.WindowCompat
import androidx.core.view.WindowInsetsControllerCompat

fun Activity.updateSystemBars(isDarkTheme: Boolean) {
    WindowCompat.setDecorFitsSystemWindows(window, false)

    val controller = WindowInsetsControllerCompat(window, window.decorView)

    controller.isAppearanceLightStatusBars = !isDarkTheme
    controller.isAppearanceLightNavigationBars = !isDarkTheme
}

```

### Core Architecture Module: `composeApp/src/commonMain/kotlin/zed/rainxch/githubstore/MainState.kt`
```
package zed.rainxch.githubstore

import zed.rainxch.core.domain.model.appearance.AccentId
import zed.rainxch.core.domain.model.appearance.AppPersonality
import zed.rainxch.core.domain.model.appearance.ContentWidth
import zed.rainxch.core.domain.model.appearance.MangaPaperId
import zed.rainxch.core.domain.model.error.RateLimitInfo

data class MainState(
    val isLoggedIn: Boolean = false,
    val rateLimitInfo: RateLimitInfo? = null,
    val showRateLimitDialog: Boolean = false,
    val showSessionExpiredDialog: Boolean = false,
    val personality: AppPersonality = AppPersonality.MANGA,
    val accent: AccentId = AccentId.CRIMSON,
    val mangaPaper: MangaPaperId = MangaPaperId.DAY,
    val isAmoledTheme: Boolean = false,
    val isDarkTheme: Boolean? = null,
    val isScrollbarEnabled: Boolean = false,
    val contentWidth: ContentWidth = ContentWidth.COMPACT,
    val appLanguageTag: String? = null,
    val signedInAvatarUrl: String? = null,
    val isAppearanceLoaded: Boolean = false,
)

```

### Core Architecture Module: `composeApp/src/commonMain/kotlin/zed/rainxch/githubstore/app/navigation/BottomNavigationUtils.kt`
```
package zed.rainxch.githubstore.app.navigation

import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.*
import androidx.compose.material.icons.outlined.*
import zed.rainxch.githubstore.core.presentation.res.*

object BottomNavigationUtils {
    fun items(): List<BottomNavigationItem> =
        listOf(
            BottomNavigationItem(
                titleRes = Res.string.bottom_nav_explore_title,
                iconOutlined = Icons.Outlined.Explore,
                iconFilled = Icons.Filled.Explore,
                screen = GithubStoreGraph.ExploreScreen,
            ),
            BottomNavigationItem(
                titleRes = Res.string.bottom_nav_top_charts_title,
                iconOutlined = Icons.Outlined.Leaderboard,
                iconFilled = Icons.Filled.Leaderboard,
                screen = GithubStoreGraph.ChartsScreen,
            ),
            BottomNavigationItem(
                titleRes = Res.string.bottom_nav_search_title,
                iconOutlined = Icons.Outlined.Search,
                iconFilled = Icons.Filled.Search,
                screen = GithubStoreGraph.SearchScreen(),
            ),
            BottomNavigationItem(
                titleRes = Res.string.bottom_nav_apps_title,
                iconOutlined = Icons.Outlined.Apps,
                iconFilled = Icons.Filled.Apps,
                screen = GithubStoreGraph.AppsScreen,
            ),
            BottomNavigationItem(
                titleRes = Res.string.bottom_nav_profile_title,
                iconOutlined = Icons.Outlined.Person2,
                iconFilled = Icons.Filled.Person2,
                screen = GithubStoreGraph.ProfileGraph.ProfileScreen,
            ),
        )

    // The bottom bar leaves Search out: Classic's tab card has a search field, Manga's Explore and
    // Top Charts a search button. The Desktop sidebar keeps it.
    fun allowedScreens(): List<BottomNavigationItem> = items().filterNot { it.screen is GithubStoreGraph.SearchScreen }
}

```

### Core Architecture Module: `composeApp/src/commonMain/kotlin/zed/rainxch/githubstore/app/navigation/NavigationUtils.kt`
```
package zed.rainxch.githubstore.app.navigation

import androidx.navigation.NavBackStackEntry
import androidx.navigation.toRoute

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

fun NavBackStackEntry?.getCurrentScreen(): GithubStoreGraph? {
    if (this == null) return null
    val route = destination.route ?: return null

    return when {
        route.contains("ExploreScreen") -> GithubStoreGraph.ExploreScreen
        route.contains("ChartsScreen") -> GithubStoreGraph.ChartsScreen
        route.contains("SearchScreen") -> toRoute<GithubStoreGraph.SearchScreen>()
        route.contains("AuthenticationScreen") -> GithubStoreGraph.AuthenticationScreen
        route.contains("DetailsScreen") -> toRoute<GithubStoreGraph.DetailsScreen>()
        route.contains("DeveloperProfileScreen") -> toRoute<GithubStoreGraph.DeveloperProfileScreen>()
        route.contains("ProfileScreen") -> GithubStoreGraph.ProfileGraph.ProfileScreen
        route.contains("TweaksScreen") -> GithubStoreGraph.TweaksScreen
        route.contains("RecentlyViewedScreen") -> GithubStoreGraph.RecentlyViewedScreen
        route.contains("FavouritesScreen") -> GithubStoreGraph.FavouritesScreen
        route.contains("StarredReposScreen") -> GithubStoreGraph.StarredReposScreen
        route.contains("AppsScreen") -> GithubStoreGraph.AppsScreen
        route.contains("WhatsNewHistoryScreen") -> GithubStoreGraph.WhatsNewHistoryScreen
        route.contains("AnnouncementsScreen") -> GithubStoreGraph.AnnouncementsScreen
        else -> null
    }
}

```

### Core Architecture Module: `composeApp/src/commonMain/kotlin/zed/rainxch/githubstore/utils/HandleDesktopToolbarDeeplinks.kt`
```
package zed.rainxch.githubstore.utils

import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.navigation.NavHostController
import kotlinx.coroutines.channels.ReceiveChannel
import kotlinx.coroutines.flow.first
import zed.rainxch.auth.presentation.AuthDeepLinkBus
import zed.rainxch.auth.presentation.AuthDeepLinkEvent
import zed.rainxch.githubstore.app.deeplink.DeepLinkDestination
import zed.rainxch.githubstore.app.deeplink.DeepLinkParser
import zed.rainxch.githubstore.app.navigation.GithubStoreGraph
import zed.rainxch.githubstore.app.navigation.getCurrentScreen
import zed.rainxch.tweaks.presentation.utils.TweaksDeepLinkBus

@Composable
fun HandleDesktopToolbarDeeplinks(
    deepLinkUris: ReceiveChannel<String>,
    onDeepLinkConsumed: () -> Unit,
    navController: NavHostController,
) {
    LaunchedEffect(deepLinkUris) {
        // NavHost is composed during layout, so this effect can run before the graph is set.
        navController.currentBackStackEntryFlow.first()
        for (uri in deepLinkUris) {
            val currentScreen = navController.currentBackStackEntry.getCurrentScreen()
            when (val destination = DeepLinkParser.parse(uri)) {
                is DeepLinkDestination.Repository -> {
                    navController.navigate(
                        GithubStoreGraph.DetailsScreen(
                            owner = destination.owner,
                            repo = destination.repo,
                        ),
                    )
                }

                DeepLinkDestination.Home -> {
                    if (currentScreen !is GithubStoreGraph.ExploreScreen) {
                        navController.navigate(GithubStoreGraph.ExploreScreen) {
                            popUpTo(GithubStoreGraph.ExploreScreen) { inclusive = true }
                            launchSingleTop = true
                        }
                    }
                }

                DeepLinkDestination.Apps -> {
                    navController.navigate(GithubStoreGraph.AppsScreen) {
                        popUpTo(GithubStoreGraph.ExploreScreen) {
                            saveState = true
                        }
                        launchSingleTop = true
                        restoreState = true
                    }
                }

                is DeepLinkDestination.AuthHandoff -> {
                    AuthDeepLinkBus.publish(
                        AuthDeepLinkEvent.Handoff(destination.handoffId, destination.state),
                    )
                    if (currentScreen !is GithubStoreGraph.AuthenticationScreen) {
                        navController.navigate(GithubStoreGraph.AuthenticationScreen) {
                            launchSingleTop = true
                        }
                    }
                }

                is DeepLinkDestination.AuthError -> {
                    AuthDeepLinkBus.publish(
                        AuthDeepLinkEvent.Error(destination.reason, destination.state),
                    )
                    if (currentScreen !is GithubStoreGraph.AuthenticationScreen) {
                        navController.navigate(GithubStoreGraph.AuthenticationScreen) {
                            launchSingleTop = true
                        }
                    }
                }

                DeepLinkDestination.Tweaks -> {
                    navController.navigate(GithubStoreGraph.TweaksScreen) {
                        launchSingleTop = true
                    }
                }

                DeepLinkDestination.Feedback -> {
                    navController.navigate(GithubStoreGraph.TweaksScreen) {
                        launchSingleTop = true
                    }
                    TweaksDeepLinkBus.requestOpenFeedback()
                }

                DeepLinkDestination.About -> {
                    navController.navigate(GithubStoreGraph.AboutScreen) {
                        launchSingleTop = true
                    }
                }

                DeepLinkDestination.TweaksLicenses -> {
                    navController.navigate(GithubStoreGraph.LicensesScreen) {
                        launchSingleTop = true
                    }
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

                DeepLinkDestination.Favourites -> {
                    navController.navigate(GithubStoreGraph.FavouritesScreen) {
                        popUpTo(GithubStoreGraph.ExploreScreen) {
                            saveState = true
                        }
                        launchSingleTop = true
                        restoreState = true
                    }
                }

                DeepLinkDestination.RecentlyViewed -> {
                    navController.navigate(GithubStoreGraph.RecentlyViewedScreen) {
                        popUpTo(GithubStoreGraph.ExploreScreen) {
                            saveState = true
                        }
                        launchSingleTop = true
                        restoreState = true
                    }
                }

                DeepLinkDestination.None -> {
                }
            }
            onDeepLinkConsumed()
        }
    }
}

```

### Core Architecture Module: `composeApp/src/commonMain/kotlin/zed/rainxch/githubstore/utils/HandleKeyboardEvents.kt`
```
package zed.rainxch.githubstore.utils

import androidx.compose.runtime.Composable
import androidx.navigation.NavHostController
import androidx.navigation.compose.currentBackStackEntryAsState
import zed.rainxch.core.presentation.utils.ObserveAsEvents
import zed.rainxch.githubstore.app.desktop.KeyboardNavigation
import zed.rainxch.githubstore.app.desktop.KeyboardNavigationEvent
import zed.rainxch.githubstore.app.navigation.GithubStoreGraph
import zed.rainxch.githubstore.app.navigation.getCurrentScreen

@Composable
fun HandleKeyboardEvents(navController: NavHostController) {
    val currentScreen = navController.currentBackStackEntryAsState().value.getCurrentScreen()

    ObserveAsEvents(KeyboardNavigation.events) { event ->
        when (event) {
            KeyboardNavigationEvent.OnCtrlFClick -> {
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
        }
    }
}

```

### Core Architecture Module: `composeApp/src/commonMain/kotlin/zed/rainxch/githubstore/utils/StartupPreferences.kt`
```
package zed.rainxch.githubstore.utils

internal const val STARTUP_PREFERENCE_TIMEOUT_MS: Long = 2000L

```

### Core Architecture Module: `core/data/src/androidMain/kotlin/zed/rainxch/core/data/di/PlatformModule.android.kt`
```
package zed.rainxch.core.data.di

import androidx.datastore.core.DataStore
import androidx.datastore.preferences.core.Preferences
import kotlinx.coroutines.CoroutineScope
import org.koin.android.ext.koin.androidContext
import org.koin.dsl.module
import zed.rainxch.core.data.local.data_store.createAnnouncementsDataStore
import zed.rainxch.core.data.local.data_store.createDataStore
import zed.rainxch.core.data.local.db.AppDatabase
import zed.rainxch.core.data.local.db.initDatabase
import zed.rainxch.core.data.network.AndroidDigestVerifier
import zed.rainxch.core.data.network.ProxyManager
import zed.rainxch.core.data.services.AndroidApkInspector
import zed.rainxch.core.data.services.AndroidDownloadProgressNotifier
import zed.rainxch.core.data.services.AndroidDownloader
import zed.rainxch.core.data.services.AndroidFileLocationsProvider
import zed.rainxch.core.data.services.AndroidInstaller
import zed.rainxch.core.data.services.AndroidInstallerInfoExtractor
import zed.rainxch.core.data.services.AndroidLocalizationManager
import zed.rainxch.core.data.services.AndroidPackageMonitor
import zed.rainxch.core.data.services.AndroidPendingInstallNotifier
import zed.rainxch.core.data.services.AndroidUpdateScheduleManager
import zed.rainxch.core.data.services.DownloadForegroundController
import zed.rainxch.core.data.services.DownloadNotificationObserver
import zed.rainxch.core.data.services.FileLocationsProvider
import zed.rainxch.core.data.services.LocalizationManager
import zed.rainxch.core.data.services.dhizuku.DhizukuServiceManager
import zed.rainxch.core.data.services.external.AndroidExternalAppScanner
import zed.rainxch.core.data.services.external.InstallerSourceClassifier
import zed.rainxch.core.data.services.external.ManifestHintExtractor
import zed.rainxch.core.data.services.installer.AndroidInstallerStatusProvider
import zed.rainxch.core.data.services.installer.ExternalInstallerDiscovery
import zed.rainxch.core.data.services.installer.SilentInstallerDispatcher
import zed.rainxch.core.data.services.root.RootServiceManager
import zed.rainxch.core.data.services.shizuku.ShizukuServiceManager
import zed.rainxch.core.data.utils.AndroidAppLauncher
import zed.rainxch.core.data.utils.AndroidBrowserHelper
import zed.rainxch.core.data.utils.AndroidClipboardHelper
import zed.rainxch.core.data.utils.AndroidShareManager
import zed.rainxch.core.domain.helpers.AppLauncher
import zed.rainxch.core.domain.helpers.BrowserHelper
import zed.rainxch.core.domain.helpers.ClipboardHelper
import zed.rainxch.core.domain.helpers.ShareManager
import zed.rainxch.core.domain.model.settings.ProxyScope
import zed.rainxch.core.domain.network.DigestVerifier
import zed.rainxch.core.domain.network.Downloader
import zed.rainxch.core.domain.repository.ExternalInstallerRepository
import zed.rainxch.core.domain.system.ApkInspector
import zed.rainxch.core.domain.system.DownloadOrchestrator
import zed.rainxch.core.domain.system.DownloadProgressNotifier
import zed.rainxch.core.domain.system.ExternalAppScanner
import zed.rainxch.core.domain.system.Installer
import zed.rainxch.core.domain.system.InstallerStatusProvider
import zed.rainxch.core.domain.system.PackageMonitor
import zed.rainxch.core.domain.system.PendingInstallNotifier
import zed.rainxch.core.domain.system.UpdateScheduleManager

actual val corePlatformModule =
    module {

        single<Downloader> {
            AndroidDownloader(
                files = get(),
                tokenStore = get(),
                digestVerifier = get(),
                proxyConfigFlow = ProxyManager.configFlow(ProxyScope.DOWNLOAD),
            )
        }

        single {
            AndroidInstaller(
                context = get(),
                installerInfoExtractor = AndroidInstallerInfoExtractor(androidContext()),
            )
        }

        single {
            ShizukuServiceManager(
                context = androidContext(),
            ).also { it.initialize() }
        }

        single {
            DhizukuServiceManager(
                context = androidContext(),
            ).also { it.initialize() }
        }

        single {
            RootServiceManager(
                context = androidContext(),
                scope = get<CoroutineScope>(),
            ).also { it.initialize() }
        }

        single<Installer> {
            SilentInstallerDispatcher(
                androidContext = androidContext(),
                androidInstaller = get<AndroidInstaller>(),
                shizukuServiceManager = get(),
                dhizukuServiceManager = get(),
                rootServiceManager = get(),
                tweaksRepository = get(),
                scope = get<CoroutineScope>(),
            ).also { dispatcher ->
                dispatcher.observeInstallerPreference()
            }
        }

        single<ExternalInstallerRepository> {
            ExternalInstallerDiscovery(androidContext())
        }

        single<InstallerStatusProvider> {
            AndroidInstallerStatusProvider(
                shizukuServiceManager = get(),
                dhizukuServiceManager = get(),
                rootServiceManager = get(),
                scope = get(),
            )
        }

        single<FileLocationsProvider> {
            AndroidFileLocationsProvider(context = get())
        }

        single<zed.rainxch.core.domain.system.AggressiveOemDetector> {
            zed.rainxch.core.data.services
                .AndroidAggressiveOemDetector(context = androidContext())
        }

        single<PendingInstallNotifier> {
            AndroidPendingInstallNotifier(context = androidContext())
        }

        single<DownloadProgressNotifier> {
            AndroidDownloadProgressNotifier(context = androidContext())
        }

        single {
            DownloadNotificationObserver(
                orchestrator = get<DownloadOrchestrator>(),
                notifier = get<DownloadProgressNotifier>(),
                foregroundController = DownloadForegroundController(androidContext()),
            )
        }

        single<PackageMonitor> {
            AndroidPackageMonitor(androidContext())
        }

        single<ApkInspector> {
            AndroidApkInspector(androidContext())
        }

        single { ManifestHintExtractor() }

        single {
            InstallerSourceClassifier(
                packageManager = androidContext().packageManager,
                selfPackageName = androidContext().packageName,
            )
        }

        single<ExternalAppScanner> {
            AndroidExternalAppScanner(
                context = androidContext(),
                manifestHintExtractor = get(),
                installerSourceClassifier = get(),
            )
        }

        single<LocalizationManager> {
            AndroidLocalizationManager()
        }

        single<AppDatabase> {
            initDatabase(androidContext())
        }

        single<DataStore<Preferences>> {
            createDataStore(androidContext())
        }

        single<DataStore<Preferences>>(
            qualifier =
                org.koin.core.qualifier
                    .named("announcements"),
        ) {
            createAnnouncementsDataStore(androidContext())
        }

        single<eu.anifantakis.lib.ksafe.KSafe>(
            qualifier =
                org.koin.core.qualifier
                    .named("tokens"),
        ) {
            eu.anifantakis.lib.ksafe.KSafe(
                context = androidContext(),
                fileName = "ghs_tokens",
            )
        }

        single<eu.anifantakis.lib.ksafe.KSafe>(
            qualifier =
                org.koin.core.qualifier
                    .named("prefs"),
        ) {
            eu.anifantakis.lib.ksafe.KSafe(
                context = androidContext(),
                fileName = "ghs_prefs",
            )
        }

        single<eu.anifantakis.lib.ksafe.KSafe>(
            qualifier =
                org.koin.core.qualifier
                    .named("announcements_cache"),
        ) {
            eu.anifantakis.lib.ksafe.KSafe(
                context = androidContext(),
                fileName = "ghs_announcements",
            )
        }

        single<BrowserHelper> {
            AndroidBrowserHelper(androidContext())
        }

        single<DigestVerifier> {
            AndroidDigestVerifier()
        }

        single<ClipboardHelper> {
            AndroidClipboardHelper(androidContext())
        }

        single<AppLauncher> {
            AndroidAppLauncher(
                context = androidContext(),
                logger = get(),
            )
        }

        single<ShareManager> {
            AndroidShareManager(
                context = androidContext(),
            )
        }

        single<UpdateScheduleManager> {
            AndroidUpdateScheduleManager(
                context = androidContext(),
            )
        }
    }

```

### Core Architecture Module: `core/data/src/androidMain/kotlin/zed/rainxch/core/data/local/data_store/createAnnouncementsDataStore.kt`
```
package zed.rainxch.core.data.local.data_store

import android.content.Context
import androidx.datastore.core.DataStore
import androidx.datastore.preferences.core.Preferences

fun createAnnouncementsDataStore(context: Context): DataStore<Preferences> =
    createDataStore(
        producePath = {
            context.filesDir.resolve(announcementsDataStoreFileName).absolutePath
        },
    )

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1396** (2026-12-27): **bug(search): some GitHub repositories cannot be found via in-app search**
  *Symptoms*: When I search for “miu2d” and “剑侠情缘” on the official GitHub website, I can find the result I want, and it’s the first one. However, when I search in this app, it doesn’t show up, and the results I get are not among those shown in the official website’s search results. Another issue is that not only does the search fail to return the result I’m looking for, but it also returns very few results. This is a very serious bug. 我搜索“miu2d”和“剑侠情缘”在GitHub官网上能够搜的到我要的结果，而且上第一个，但却在这个app上搜索，却没有，并且搜索到的结果也是官网上搜索结果里所没有的，另一个就是不止没有搜索出来结果没有我要找的，而且搜索出来的结果还非常的少，这是一个很严重的bug
  **Post-Mortem & Fix Analysis**:
  > Yupp I have this issue with my own apps ony repo if I search komi store they don't come up I have to manually insert the links 
  > > Yupp I have this issue with my own apps ony repo if I search komi store they don't come up I have to manually insert the links  Fyi I forked this repo and fixed said bug   https://github.com/RealFakeGitter/Majic-Komi 

- **Issue #1393** (2026-12-23): **[Bug]Intermittent Failure When Linking a GitHub Repository**
  *Symptoms*: **Type:** Bug · **Area:** Search & discovery  ## Description Sometimes when I link a GitHub repository, it shows as invalid/failed, but if I repeat the exact same operation a second time and link the same repository, it links successfully.  This is a screenshot of the failure: the buttons are basically grayed out and cannot be clicked.  <img width="1080" height="2400" alt="Screenshot_2026-12-23-02-50-09-265_zed rainxch githubstore" src="https://github.com/user-attachments/assets/d6a9dc85-c2d6-47af-a1a4-5d3c10344c40" />  Then I exited, repeated the same operation once, and re-linked the same GitHub URL. This time it worked normally and I was able to link it.  <img width="1080" height="2400" alt="Screenshot_2026-12-23-02-50-34-562_zed rainxch githubstore" src="https://github.com/user-attachments/assets/fc0c7490-2af6-4051-87a4-8fb22372d400" />  --- **Diagnostics** - App: Komi Store v1.9.4 - Platform: Android 13 (API 33) - Locale: zh-CN - Theme: NORD / Light - Installer: Third-party 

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

### Incident Patch 1: `cadc0bf2` (2026-12-27)
**Commit Message**: fix(network): hold requests until the saved proxy has loaded (#1435)

* fix(network): apply the saved proxy after a cold start

The clients were built with the startup "System" config and then skipped the first value of the proxy flow. When the saved proxy loaded before the collector started, that first value was the saved proxy, so it was dropped and requests went out directly. Skip only the config the client was built with.

* fix(network): send images, offline feeds and token checks through the proxy

Some clients never read the proxy setting, so their requests went out
directly even with a proxy saved in Tweaks: the image loader, the raw
GitHub fallback for Explore and Top Charts, access token checks, mirror
speed tests and README image size checks.

- Add DiscoveryClientProvider, a plain client without the GitHub token
  that is rebuilt when the "Search & metadata" proxy changes.
- Give Coil a network client that looks up the current client for each
  request, since Coil keeps the first one it gets.
- Move timeouts from the shared client to the calls, so image downloads
  are not cut off after 5 seconds.

* refactor(network): name the request timeouts

detekt flags the bare nu

**File**: `androidApp/src/main/kotlin/zed/rainxch/githubstore/LocalNetworkHosts.kt` (modified, +1/-1)
```diff
@@ -19,7 +19,7 @@ internal fun localNetworkHosts(tweaksRepository: TweaksRepository): Flow<Set<Str
                 when (config) {
                     is ProxyConfig.Http -> config.host
                     is ProxyConfig.Socks -> config.host
-                    ProxyConfig.None, ProxyConfig.System -> null
+                    ProxyConfig.None, ProxyConfig.System, null -> null
                 }
             }
         }
```

**File**: `core/data/detekt-baseline.xml` (modified, +2/-2)
```diff
@@ -174,7 +174,7 @@
     <ID>PrintStackTrace:DesktopInstaller.kt$DesktopInstaller$e</ID>
     <ID>ReturnCount:AndroidClipboardHelper.kt$AndroidClipboardHelper$override fun getText(): String?</ID>
     <ID>ReturnCount:AndroidDownloadProgressNotifier.kt$AndroidDownloadProgressNotifier$private fun formatBytes(bytes: Long): String</ID>
-    <ID>ReturnCount:AndroidDownloader.kt$AndroidDownloader$private fun downloadClient(): OkHttpClient</ID>
+    <ID>ReturnCount:AndroidDownloader.kt$AndroidDownloader$private suspend fun downloadClient(): OkHttpClient</ID>
     <ID>ReturnCount:AndroidDownloader.kt$AndroidDownloader$private fun totalBytes( response: Response, resumeFrom: Long, contentRange: ContentRange?, ): Long?</ID>
     <ID>ReturnCount:AndroidFileLocationsProvider.kt$AndroidFileLocationsProvider$override fun appDownloadsDir(): String</ID>
     <ID>ReturnCount:AndroidFileLocationsProvider.kt$AndroidFileLocationsProvider$private fun ensureUsable(dir: File): File?</ID>
@@ -198,7 +198,7 @@
     <ID>ReturnCount:DesktopAppDataPaths.kt$DesktopAppDataPaths$fun migrateFromTmpIfNeeded(filename: String): Boolean</ID>
     <ID>ReturnCount:DesktopAppLauncher.kt$DesktopAppLauncher$private fun launchLinuxApp(installedApp: InstalledApp)</ID>
     <ID>ReturnCount:DesktopAppLauncher.kt$DesktopAppLauncher$private fun launchMacOSApp(installedApp: InstalledApp)</ID>
-    <ID>ReturnCount:DesktopDownloader.kt$DesktopDownloader$private fun downloadClient(): OkHttpClient</ID>
+    <ID>ReturnCount:DesktopDownloader.kt$DesktopDownloader$private suspend fun downloadClient(): OkHttpClient</ID>
     <ID>ReturnCount:DesktopDownloader.kt$DesktopDownloader$private fun totalBytes( response: Response, resumeFrom: Long, contentRange: ContentRange?, ): Long?</ID>
     <ID>ReturnCount:DesktopInstaller.kt$DesktopInstaller$private fun detectHostLinuxPackageType(): LinuxPackageType</ID>
     <ID>ReturnCount:DesktopInstaller.kt$DesktopInstaller$private fun determineLinuxPackageType(): LinuxPackageType</ID>
```

**File**: `core/data/src/androidMain/kotlin/zed/rainxch/core/data/di/PlatformModule.android.kt` (modified, +3/-0)
```diff
@@ -10,6 +10,7 @@ import zed.rainxch.core.data.local.data_store.createDataStore
 import zed.rainxch.core.data.local.db.AppDatabase
 import zed.rainxch.core.data.local.db.initDatabase
 import zed.rainxch.core.data.network.AndroidDigestVerifier
+import zed.rainxch.core.data.network.ProxyManager
 import zed.rainxch.core.data.services.AndroidApkInspector
 import zed.rainxch.core.data.services.AndroidDownloadProgressNotifier
 import zed.rainxch.core.data.services.AndroidDownloader
@@ -41,6 +42,7 @@ import zed.rainxch.core.domain.helpers.AppLauncher
 import zed.rainxch.core.domain.helpers.BrowserHelper
 import zed.rainxch.core.domain.helpers.ClipboardHelper
 import zed.rainxch.core.domain.helpers.ShareManager
+import zed.rainxch.core.domain.model.settings.ProxyScope
 import zed.rainxch.core.domain.network.DigestVerifier
 import zed.rainxch.core.domain.network.Downloader
 import zed.rainxch.core.domain.repository.ExternalInstallerRepository
@@ -62,6 +64,7 @@ actual val corePlatformModule =
                 files = get(),
                 tokenStore = get(),
                 digestVerifier = get(),
+                proxyConfigFlow = ProxyManager.configFlow(ProxyScope.DOWNLOAD),
             )
         }
 
```

**File**: `core/data/src/androidMain/kotlin/zed/rainxch/core/data/services/AndroidDownloader.kt` (modified, +5/-4)
```diff
@@ -5,6 +5,7 @@ import kotlinx.coroutines.Dispatchers
 import kotlinx.coroutines.delay
 import kotlinx.coroutines.ensureActive
 import kotlinx.coroutines.flow.Flow
+import kotlinx.coroutines.flow.StateFlow
 import kotlinx.coroutines.flow.flow
 import kotlinx.coroutines.flow.flowOn
 import kotlinx.coroutines.sync.Mutex
@@ -31,11 +32,10 @@ import zed.rainxch.core.data.download.ProgressThrottle
 import zed.rainxch.core.data.download.RangeDecision
 import zed.rainxch.core.data.download.RangeRequest
 import zed.rainxch.core.data.network.GithubAssetAuth
-import zed.rainxch.core.data.network.ProxyManager
+import zed.rainxch.core.data.network.awaitLoaded
 import zed.rainxch.core.data.network.resolveAndroidSystemProxy
 import zed.rainxch.core.domain.model.installation.DownloadProgress
 import zed.rainxch.core.domain.model.settings.ProxyConfig
-import zed.rainxch.core.domain.model.settings.ProxyScope
 import zed.rainxch.core.domain.network.AssetIdentity
 import zed.rainxch.core.domain.network.DigestVerifier
 import zed.rainxch.core.domain.network.Downloader
@@ -58,6 +58,7 @@ class AndroidDownloader(
     private val files: FileLocationsProvider,
     private val tokenStore: TokenStore,
     private val digestVerifier: DigestVerifier,
+    private val proxyConfigFlow: StateFlow<ProxyConfig?>,
 ) : Downloader {
     private val activeDownloads = ConcurrentHashMap<String, Call>()
     private val idsByName = ConcurrentHashMap<String, MutableSet<String>>()
@@ -70,8 +71,8 @@ class AndroidDownloader(
     private var cachedConfig: ProxyConfig? = null
     private var cachedClient: OkHttpClient? = null
 
-    private fun downloadClient(): OkHttpClient {
-        val config = ProxyManager.currentConfig(ProxyScope.DOWNLOAD)
+    private suspend fun downloadClient(): OkHttpClient {
+        val config = proxyConfigFlow.awaitLoaded()
         if (!config.isCacheable()) return buildClient(config)
         synchronized(clientLock) {
             cachedClient?.takeIf { cachedConfig == config }?.let { return it }
```

**File**: `core/data/src/commonMain/kotlin/zed/rainxch/core/data/network/BackendApiClient.kt` (modified, +6/-6)
```diff
@@ -49,7 +49,7 @@ import zed.rainxch.core.domain.model.settings.ProxyConfig
 import kotlin.coroutines.cancellation.CancellationException
 
 class BackendApiClient(
-    proxyConfigFlow: StateFlow<ProxyConfig>,
+    private val proxyConfigFlow: StateFlow<ProxyConfig?>,
     private val tokenStore: TokenStore,
 ) {
     private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Default)
@@ -58,23 +58,23 @@ class BackendApiClient(
     private val startupProxyConfig = proxyConfigFlow.value
 
     @Volatile
-    private var httpClient: HttpClient = buildClient(startupProxyConfig)
+    private var httpClient: HttpClient = buildClient()
 
     init {
         proxyConfigFlow
             // Not drop(1): the saved proxy can load before this collector starts.
             .dropWhile { it == startupProxyConfig }
             .distinctUntilChanged()
-            .onEach { config ->
+            .onEach { _ ->
                 mutex.withLock {
                     httpClient.close()
-                    httpClient = buildClient(config)
+                    httpClient = buildClient()
                 }
             }.launchIn(scope)
     }
 
-    private fun buildClient(proxyConfig: ProxyConfig): HttpClient =
-        createPlatformHttpClient(proxyConfig).config {
+    private fun buildClient(): HttpClient =
+        createPlatformHttpClient(proxyConfigFlow).config {
             install(ContentNegotiation) {
                 json(Json { ignoreUnknownKeys = true })
             }
```

**File**: `core/data/src/commonMain/kotlin/zed/rainxch/core/data/network/DiscoveryClientProvider.kt` (modified, +5/-5)
```diff
@@ -10,9 +10,9 @@ import zed.rainxch.core.domain.model.settings.ProxyConfig
 
 // For requests to any host: unlike GitHubClientProvider, this client never sends the GitHub token.
 class DiscoveryClientProvider(
-    private val proxyConfigFlow: StateFlow<ProxyConfig>,
+    private val proxyConfigFlow: StateFlow<ProxyConfig?>,
 ) {
-    private var current: Pair<ProxyConfig, HttpClient>? = null
+    private var current: Pair<ProxyConfig?, HttpClient>? = null
 
     // Read this for every request. A proxy change closes the client returned before it.
     val client: HttpClient
@@ -21,14 +21,14 @@ class DiscoveryClientProvider(
             val previous = current
             if (previous != null && previous.first == config) return previous.second
 
-            val replacement = buildClient(config)
+            val replacement = buildClient()
             current = config to replacement
             previous?.second?.close()
             return replacement
         }
 
-    private fun buildClient(proxyConfig: ProxyConfig): HttpClient =
-        createPlatformHttpClient(proxyConfig).config {
+    private fun buildClient(): HttpClient =
+        createPlatformHttpClient(proxyConfigFlow).config {
             install(HttpTimeout)
             defaultRequest {
                 header(HttpHeaders.UserAgent, "GithubStore/1.0 (KMP)")
```

**File**: `core/data/src/commonMain/kotlin/zed/rainxch/core/data/network/ForgejoApiClient.kt` (modified, +3/-2)
```diff
@@ -14,6 +14,7 @@ import io.ktor.client.request.url
 import io.ktor.http.HttpHeaders
 import io.ktor.serialization.kotlinx.json.json
 import io.ktor.util.network.UnresolvedAddressException
+import kotlinx.coroutines.flow.StateFlow
 import kotlinx.serialization.json.Json
 import zed.rainxch.core.data.dto.ForgejoRepoNetworkModel
 import zed.rainxch.core.data.dto.ForgejoSearchResponse
@@ -26,13 +27,13 @@ import java.io.IOException
 
 class ForgejoApiClient(
     host: String,
-    proxyConfig: ProxyConfig = ProxyConfig.System,
+    proxyConfigFlow: StateFlow<ProxyConfig?>,
     hostTokenRepository: HostTokenRepository,
 ) {
     private val baseUrl: String = "https://$host/api/v1"
 
     private val client: HttpClient =
-        createPlatformHttpClient(proxyConfig).config {
+        createPlatformHttpClient(proxyConfigFlow).config {
             install(ContentNegotiation) {
                 json(JSON)
             }
```

**File**: `core/data/src/commonMain/kotlin/zed/rainxch/core/data/network/ForgejoClientRegistry.kt` (modified, +2/-2)
```diff
@@ -15,7 +15,7 @@ import zed.rainxch.core.domain.model.settings.ProxyConfig
 import zed.rainxch.core.domain.repository.HostTokenRepository
 
 class ForgejoClientRegistry(
-    private val proxyConfigFlow: StateFlow<ProxyConfig>,
+    private val proxyConfigFlow: StateFlow<ProxyConfig?>,
     private val hostTokenRepository: HostTokenRepository,
 ) {
     private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Default)
@@ -40,7 +40,7 @@ class ForgejoClientRegistry(
         val key = host.lowercase().trim()
         return mutex.withLock {
             clients.getOrPut(key) {
-                ForgejoApiClient(key, proxyConfigFlow.value, hostTokenRepository)
+                ForgejoApiClient(key, proxyConfigFlow, hostTokenRepository)
             }
         }
     }
```

---

### Incident Patch 2: `cbaea3ee` (2026-12-27)
**Commit Message**: fix(ui): README colors in the app theme and stray escape characters (#1429)

- READMEs and code blocks take light or dark from the app theme instead of
  the system. With the phone in dark mode and the app on a light theme,
  they showed dark images and dark code colors on a light page.
- Dark code blocks use the dark variant of their palette, so hyphens and
  other marks are readable.
- Texts no longer show "%%" or a backslash before an apostrophe, because
  Compose resources do not unescape them.

**File**: `core/presentation/src/commonMain/composeResources/values-fr/strings-fr.xml` (modified, +3/-3)
```diff
@@ -1446,7 +1446,7 @@
     <string name="paper_nord">Nord</string>
     <string name="appearance_section_paper">Papier</string>
     <string name="bottom_nav_top_charts_title">Classements</string>
-    <string name="cd_more_actions">Plus d\'actions</string>
+    <string name="cd_more_actions">Plus d'actions</string>
     <string name="feed_category_ai">IA</string>
     <string name="feed_category_media">Médias</string>
     <string name="feed_category_networking">Réseau</string>
@@ -1462,7 +1462,7 @@
     <string name="feed_failed_to_load">Impossible de charger le fil</string>
     <string name="feed_browsing">Parcourir</string>
     <string name="feed_loading">Chargement des dernières nouveautés…</string>
-    <string name="feed_offline">Hors ligne — affichage d\'un fil enregistré</string>
+    <string name="feed_offline">Hors ligne — affichage d'un fil enregistré</string>
     <string name="feed_platform_all">Toutes les plateformes</string>
     <string name="feed_platform_picker_title">Choisissez votre OS</string>
     <string name="home_chart_popular">Populaire</string>
@@ -1482,7 +1482,7 @@
     <string name="get_it_on_platform">Obtenir pour %1$s</string>
     <string name="share_link">Partager le lien</string>
     <string name="display_mode_title">Fréquence de rafraîchissement</string>
-    <string name="display_mode_description">Demande une fréquence d\'affichage précise. Automatique laisse le système décider.</string>
+    <string name="display_mode_description">Demande une fréquence d'affichage précise. Automatique laisse le système décider.</string>
     <string name="display_mode_auto">Automatique</string>
     <string name="display_mode_option">%1$d × %2$d · %3$d Hz</string>
     <string name="show_tabs">Afficher les onglets</string>
```

**File**: `core/presentation/src/commonMain/composeResources/values-ru/strings-ru.xml` (modified, +1/-1)
```diff
@@ -25,7 +25,7 @@
     <string name="updating_x_of_y">Обновление %1$d из %2$d</string>
     <string name="currently_updating">Сейчас: %1$s</string>
 
-    <string name="percent">%1$d%%</string>
+    <string name="percent">%1$d%</string>
 
     <string name="waiting_for_authorization">Ожидание авторизации…</string>
     <string name="signed_in">Вход выполнен!</string>
```

**File**: `core/presentation/src/commonMain/composeResources/values-zh-rTW/strings-zh-rTW.xml` (modified, +1/-1)
```diff
@@ -25,7 +25,7 @@
     <string name="updating_x_of_y">正在更新 %1$d / %2$d</string>
     <string name="currently_updating">當前：%1$s</string>
 
-    <string name="percent">%1$d%%</string>
+    <string name="percent">%1$d%</string>
 
     <string name="waiting_for_authorization">正在等待授權…</string>
     <string name="signed_in">登入成功！</string>
```

**File**: `core/presentation/src/commonMain/composeResources/values/strings.xml` (modified, +3/-3)
```diff
@@ -940,7 +940,7 @@
     <string name="external_import_proposal_banner_review">Review</string>
     <string name="external_import_proposal_banner_dismiss">Dismiss</string>
     <string name="external_import_match_confidence_a11y">Match confidence: %1$d percent</string>
-    <string name="external_import_match_confidence_chip">%1$d%%</string>
+    <string name="external_import_match_confidence_chip">%1$d%</string>
     <string name="external_import_error_link_failed">Couldn't link this app — try again.</string>
     <string name="external_import_error_link_network">Couldn't reach GitHub. Try again later.</string>
     <string name="external_import_error_scan_failed_default">Scan failed</string>
@@ -1543,7 +1543,7 @@
     <string name="feed_empty_subtitle">No %1$s apps for %2$s yet.</string>
     <string name="feed_empty_reset">Reset filters</string>
     <string name="feed_offline">Offline — showing a saved feed</string>
-    <string name="feed_failed_to_load">Couldn\'t load the feed</string>
+    <string name="feed_failed_to_load">Couldn't load the feed</string>
     <string name="feed_end_cap">続く · TO BE CONTINUED</string>
     <string name="feed_category_ai">AI</string>
     <string name="feed_category_privacy">Privacy</string>
@@ -1570,7 +1570,7 @@
     <string name="tweaks_diagnostics_share_body">Combines the session log, the latest crash report and device details into one text file.</string>
     <string name="tweaks_diagnostics_share_action">Share</string>
     <string name="tweaks_diagnostics_warning">Logs stay on this device and may contain app data. Nothing is uploaded automatically.</string>
-    <string name="tweaks_diagnostics_share_error">Couldn\'t prepare the diagnostic logs</string>
+    <string name="tweaks_diagnostics_share_error">Couldn't prepare the diagnostic logs</string>
 
     <!-- Reviews -->
     <string name="reviews_section_title">Ratings &amp; reviews</string>
```

**File**: `core/presentation/src/commonMain/kotlin/zed/rainxch/core/presentation/components/markdown/ExpandableDetails.kt` (modified, +1/-2)
```diff
@@ -2,7 +2,6 @@ package zed.rainxch.core.presentation.components.markdown
 
 import androidx.compose.animation.AnimatedVisibility
 import androidx.compose.foundation.clickable
-import androidx.compose.foundation.isSystemInDarkTheme
 import androidx.compose.foundation.layout.Arrangement
 import androidx.compose.foundation.layout.Column
 import androidx.compose.foundation.layout.Row
@@ -84,7 +83,7 @@ fun ExpandableDetails(
                 )
             }
             AnimatedVisibility(visible = expanded) {
-                val isDark = isSystemInDarkTheme()
+                val isDark = LocalPersonality.current.colors.isDark
                 Column(
                     modifier =
                         Modifier
```

**File**: `core/presentation/src/commonMain/kotlin/zed/rainxch/core/presentation/components/markdown/SyntaxHighlightedCode.kt` (modified, +1/-1)
```diff
@@ -136,7 +136,7 @@ private fun buildHighlighted(
     isDark: Boolean,
 ): AnnotatedString {
     if (code.isEmpty()) return AnnotatedString(code)
-    val theme = if (isDark) SyntaxThemes.darcula() else SyntaxThemes.atom()
+    val theme = if (isDark) SyntaxThemes.darcula(darkMode = true) else SyntaxThemes.atom()
     val tokens =
         runCatching {
             Highlights
```

**File**: `feature/details/presentation/src/commonMain/kotlin/zed/rainxch/details/presentation/about/AboutRoot.kt` (modified, +1/-2)
```diff
@@ -1,7 +1,6 @@
 package zed.rainxch.details.presentation.about
 
 import androidx.compose.foundation.background
-import androidx.compose.foundation.isSystemInDarkTheme
 import androidx.compose.foundation.layout.Arrangement
 import androidx.compose.foundation.layout.Box
 import androidx.compose.foundation.layout.Column
@@ -93,7 +92,7 @@ private fun AboutScreen(
     onClearTranslation: () -> Unit,
     onNavigateToMarkdownViewer: (String) -> Unit,
 ) {
-    val isDark = isSystemInDarkTheme()
+    val isDark = LocalPersonality.current.colors.isDark
     val probeClient = koinInject<HttpClient>(qualifier = named("test"))
     val imageTransformer = remember(probeClient) { MarkdownImageTransformer(probeClient) }
     val colors = rememberMarkdownColors()
```

**File**: `feature/details/presentation/src/commonMain/kotlin/zed/rainxch/details/presentation/components/sections/About.kt` (modified, +1/-2)
```diff
@@ -1,6 +1,5 @@
 package zed.rainxch.details.presentation.components.sections
 
-import androidx.compose.foundation.isSystemInDarkTheme
 import androidx.compose.foundation.layout.Arrangement
 import androidx.compose.foundation.layout.Box
 import androidx.compose.foundation.layout.Column
@@ -86,7 +85,7 @@ fun LazyListScope.about(
     }
 
     item(key = "about_markdown") {
-        val isDark = isSystemInDarkTheme()
+        val isDark = LocalPersonality.current.colors.isDark
         val raw = applyThemeAwareImages(readmeMarkdown, isDark = isDark)
 
         val probeClient = koinInject<io.ktor.client.HttpClient>(
```

---

### Incident Patch 3: `3ab851ca` (2026-12-27)
**Commit Message**: fix: block library updates whose APK package differs from the tracked app (#1405)

Fixes #1370. Updating from the Library installed whatever APK the linked
repository contained, even one with another package name, and wrote its
version into the tracked app.

- The Library compares the APK with the tracked app before an update and
  before installing a downloaded file. A wrong package or signing key
  deletes the file, leaves the version alone and shows the reason.
- A silent installer no longer installs such a file. It is handed back to
  the screen that asked, which closes the same hole in Details.
- "Install anyway" in Details keeps the path of the file, so a cancelled
  install stays in the Library as ready to install.

Co-authored-by: rainxchzedbot <[REDACTED_EMAIL]>

**File**: `core/data/src/commonMain/kotlin/zed/rainxch/core/data/services/DefaultDownloadOrchestrator.kt` (modified, +27/-3)
```diff
@@ -22,6 +22,7 @@ import zed.rainxch.core.domain.model.installation.DownloadProgress
 import zed.rainxch.core.domain.model.installation.InstallSource
 import zed.rainxch.core.domain.model.installation.InstalledApp
 import zed.rainxch.core.domain.model.installation.markPending
+import zed.rainxch.core.domain.model.installation.mismatchWith
 import zed.rainxch.core.domain.model.installation.withLatestSnapshot
 import zed.rainxch.core.domain.network.AssetIdentity
 import zed.rainxch.core.domain.network.DigestVerifier
@@ -372,12 +373,35 @@ class DefaultDownloadOrchestrator(
             }
 
         when (effectivePolicy) {
-            InstallPolicy.AlwaysInstall -> runInstall(effectiveSpec, filePath)
-            InstallPolicy.InstallWhileForeground -> parkForUser(effectiveSpec, filePath, notify = false)
-            InstallPolicy.DeferUntilUserAction -> parkForUser(effectiveSpec, filePath, notify = true)
+            InstallPolicy.AlwaysInstall -> {
+                if (differsFromTrackedApp(spec.packageName, filePath)) {
+                    // Handed back to the screen that asked, and not parked: no row may offer this file.
+                    Logger.w { "Orchestrator: ${spec.asset.name} is not the tracked ${spec.packageName}, not installing it" }
+                    updateEntry(spec.packageName) { it.copy(stage = DownloadStage.AwaitingInstall) }
+                } else {
+                    runInstall(effectiveSpec, filePath)
+                }
+            }
+
+            InstallPolicy.InstallWhileForeground -> {
+                parkForUser(effectiveSpec, filePath, notify = false)
+            }
+
+            InstallPolicy.DeferUntilUserAction -> {
+                parkForUser(effectiveSpec, filePath, notify = true)
+            }
         }
     }
 
+    private suspend fun differsFromTrackedApp(
+        packageName: String,
+        filePath: String,
+    ): Boolean {
+        val tracked = installedAppsRepository.getAppByPackage(packageName) ?: return false
+        val apkInfo = installer.getApkInfoExtractor().extractPackageInfo(filePath)
+        return apkInfo != null && tracked.mismatchWith(apkInfo) != null
+    }
+
     private suspend fun authenticatedGithubAssetUrl(spec: DownloadSpec): String? {
         if (spec.asset.id <= 0L) return null
         if (!GithubAssetAuth.isGithubHost(spec.asset.downloadUrl)) return null
```

**File**: `core/data/src/jvmTest/kotlin/zed/rainxch/core/data/services/DefaultDownloadOrchestratorParkTest.kt` (modified, +105/-4)
```diff
@@ -4,7 +4,9 @@ import kotlinx.coroutines.CompletableDeferred
 import kotlinx.coroutines.CoroutineScope
 import kotlinx.coroutines.flow.Flow
 import kotlinx.coroutines.flow.emptyFlow
+import kotlinx.coroutines.flow.first
 import kotlinx.coroutines.flow.flowOf
+import kotlinx.coroutines.flow.mapNotNull
 import kotlinx.coroutines.runBlocking
 import kotlinx.coroutines.withTimeout
 import zed.rainxch.core.data.data_source.TokenStore
@@ -29,6 +31,7 @@ import zed.rainxch.core.domain.system.InstallPolicy
 import zed.rainxch.core.domain.system.Installer
 import zed.rainxch.core.domain.system.InstallerInfoExtractor
 import zed.rainxch.core.domain.system.MultiSourceDownloader
+import zed.rainxch.core.domain.system.OrchestratedDownload
 import zed.rainxch.core.domain.system.PendingInstallNotifier
 import zed.rainxch.core.domain.system.SystemInstallSerializer
 import kotlin.test.Test
@@ -220,7 +223,76 @@ class DefaultDownloadOrchestratorParkTest {
             )
         }
 
-    private fun trackedRow() =
+    @Test
+    fun a_silent_update_with_another_package_is_handed_back() = assertHandedBack(ForeignApkExtractor)
+
+    @Test
+    fun a_silent_update_signed_by_another_key_is_handed_back() = assertHandedBack(DifferentlySignedJoplinExtractor)
+
+    @Test
+    fun a_silent_update_that_matches_the_tracked_app_installs() =
+        assertInstalledSilently(tracked = trackedRow(signingFingerprint = "BB"), extractor = DifferentlySignedJoplinExtractor)
+
+    @Test
+    fun a_silent_install_without_a_tracked_row_still_runs() = assertInstalledSilently(tracked = null, extractor = ForeignApkExtractor)
+
+    // Details validates the parked file itself and offers "Install anyway".
+    @Test
+    fun a_foreground_update_signed_by_another_key_still_parks() =
+        runBlocking {
+            val repository = RecordingInstalledAppsRepository()
+            repository.tracked = trackedRow(signingFingerprint = "AA")
+            val installer = SettlingInstaller(InstallOutcome.COMPLETED, extractor = DifferentlySignedJoplinExtractor)
+            val orchestrator = orchestrator(repository, scope = this, installer = installer)
+
+            val entry = orchestrator.settle(InstallPolicy.InstallWhileForeground)
+
+            assertEquals(DownloadStage.AwaitingInstall, entry.stage)
+            assertEquals(listOf(parkedPath), repository.awaitingInstallWrites.map { it.path })
+            assertEquals(0, installer.installCalls)
+        }
+
+    private fun assertHandedBack(extractor: InstallerInfoExtractor) =
+        runBlocking {
+            val repository = RecordingInstalledAppsRepository()
+            repository.tracked = trackedRow(signingFingerprint = "AA")
+            val notifier = RecordingPendingInstallNotifier()
+            val installer = SettlingInstaller(InstallOutcome.COMPLETED, extractor)
+            val orchestrator = orchestrator(repository, this, notifier, installer, SettledSystemInstallSerializer)
+
+            val entry = orchestrator.settle(InstallPolicy.AlwaysInstall)
+
+            assertEquals(DownloadStage.AwaitingInstall, entry.stage)
+            assertEquals(parkedPath, entry.filePath)
+            assertEquals(0, installer.installCalls)
+            assertTrue(repository.awaitingInstallWrites.isEmpty(), "must not park, got " + repository.awaitingInstallWrites)
+            assertTrue(notifier.notified.isEmpty(), "must not notify, got " + notifier.notified)
+        }
+
+    private fun assertInstalledSilently(
+        tracked: InstalledApp?,
+        extractor: InstallerInfoExtractor,
+    ) = runBlocking {
+        val repository = RecordingInstalledAppsRepository()
+        repository.tracked = tracked
+        val installer = SettlingInstaller(InstallOutcome.COMPLETED, extractor)
+        val orchestrator =
+            orchestrator(repository, scope = this, installer = installer, serializer = SettledSystemInstallSerializer)
+
+        val entry = orchestrator.settle(InstallPolicy.AlwaysInstall)
+
+        assertEquals(DownloadStage.Completed, entry.stage)
+        assertEquals(1, installer.installCalls)
+    }
+
+    private suspend fun DefaultDownloadOrchestrator.settle(policy: InstallPolicy): OrchestratedDownload {
+        enqueue(spec(policy))
+        return withTimeout(AWAIT_PARK_MS) {
+            downloads.mapNotNull { it["net.cozic.joplin"] }.first { it.stage in SETTLED_STAGES }
+        }
+    }
+
+    private fun trackedRow(signingFingerprint: String? = null) =
         InstalledApp(
             packageName = "net.cozic.joplin",
             repoId = 4242L,
@@ -243,7 +315,7 @@ class DefaultDownloadOrchestratorParkTest {
             lastCheckedAt = 0L,
             lastUpdatedAt = 0L,
             isUpdateAvailable = false,
-            signingFingerprint = null,
+            signingFingerprint = signingFingerprint,
             systemArchitecture = "UNKNOWN",
             fileExtension = "apk",
         )
@@ -254,6 +326,7 @@ class DefaultDownloadOrchestratorParkTest {
 
    
```

**File**: `core/domain/src/commonMain/kotlin/zed/rainxch/core/domain/model/installation/InstalledAppUpdates.kt` (modified, +13/-7)
```diff
@@ -1,5 +1,6 @@
 package zed.rainxch.core.domain.model.installation
 
+import zed.rainxch.core.domain.model.apk.ApkPackageInfo
 import zed.rainxch.core.domain.utils.VersionMath
 import zed.rainxch.core.domain.utils.VersionVerdict
 import zed.rainxch.core.domain.utils.resolveExternalInstallVerdict
@@ -279,7 +280,7 @@ fun InstalledApp.tagForObservedBuild(
 }
 
 fun InstalledApp.deviceChangeAgainst(local: SystemPackageInfo): DeviceChange {
-    val signerDrifted = signerDiffersFrom(local)
+    val signerDrifted = signerDiffersFrom(local.signingFingerprint)
     val versionMatches =
         local.versionCode == installedVersionCode && local.versionName == installedVersionName
     return when {
@@ -309,19 +310,24 @@ fun InstalledApp.bindingStatusAgainst(local: SystemPackageInfo): BindingStatus {
         return BindingStatus.Broken(BindingStatus.BreakReason.VERSION_NAME)
     }
 
-    if (signerDiffersFrom(local)) {
+    if (signerDiffersFrom(local.signingFingerprint)) {
         return BindingStatus.Broken(BindingStatus.BreakReason.SIGNING_FINGERPRINT)
     }
 
     return BindingStatus.Intact
 }
 
-private fun InstalledApp.signerDiffersFrom(local: SystemPackageInfo): Boolean {
-    val localSign = local.signingFingerprint
-    return !localSign.isNullOrBlank() &&
+fun InstalledApp.mismatchWith(apk: ApkPackageInfo): UpdateMismatch? =
+    when {
+        apk.packageName != packageName -> UpdateMismatch.PackageName(apk.packageName)
+        signerDiffersFrom(apk.signingFingerprint) -> UpdateMismatch.SigningKey
+        else -> null
+    }
+
+private fun InstalledApp.signerDiffersFrom(fingerprint: String?): Boolean =
+    !fingerprint.isNullOrBlank() &&
         !signingFingerprint.isNullOrBlank() &&
-        !localSign.equals(signingFingerprint, ignoreCase = true)
-}
+        !fingerprint.equals(signingFingerprint, ignoreCase = true)
 
 fun InstalledApp.observeExternalInstall(
     versionName: String?,
```

**File**: `core/domain/src/commonMain/kotlin/zed/rainxch/core/domain/model/installation/UpdateMismatch.kt` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+package zed.rainxch.core.domain.model.installation
+
+sealed interface UpdateMismatch {
+    data class PackageName(
+        val found: String,
+    ) : UpdateMismatch
+
+    data object SigningKey : UpdateMismatch
+}
```

**File**: `core/domain/src/commonTest/kotlin/zed/rainxch/core/domain/model/installation/InstallBindingTest.kt` (modified, +42/-0)
```diff
@@ -1,5 +1,6 @@
 package zed.rainxch.core.domain.model.installation
 
+import zed.rainxch.core.domain.model.apk.ApkPackageInfo
 import kotlin.test.Test
 import kotlin.test.assertEquals
 import kotlin.test.assertNotEquals
@@ -69,6 +70,18 @@ class InstallBindingTest {
             signingFingerprint = signingFingerprint,
         )
 
+    private fun apk(
+        packageName: String = "com.example.app",
+        signingFingerprint: String? = "AAAA",
+    ): ApkPackageInfo =
+        ApkPackageInfo(
+            packageName = packageName,
+            versionName = "2.0.0",
+            versionCode = 200L,
+            appName = "App",
+            signingFingerprint = signingFingerprint,
+        )
+
     @Test
     fun intactWhenEverythingMatches() {
         val status = app().bindingStatusAgainst(local())
@@ -503,4 +516,33 @@ class InstallBindingTest {
     fun signerCaseIsInsensitiveSoAReformattingIsNotADrift() {
         assertEquals(DeviceChange.NONE, app().deviceChangeAgainst(local(signingFingerprint = "aaaa")))
     }
+
+    @Test
+    fun an_apk_of_the_same_app_and_key_has_no_mismatch() {
+        assertEquals(null, app().mismatchWith(apk()))
+    }
+
+    @Test
+    fun another_package_is_a_mismatch_even_when_the_key_is_shared() {
+        assertEquals(
+            UpdateMismatch.PackageName("com.other.app"),
+            app().mismatchWith(apk(packageName = "com.other.app")),
+        )
+    }
+
+    @Test
+    fun the_same_package_signed_by_another_key_is_a_mismatch() {
+        assertEquals(UpdateMismatch.SigningKey, app().mismatchWith(apk(signingFingerprint = "BBBB")))
+    }
+
+    @Test
+    fun a_key_that_differs_only_in_case_is_no_mismatch() {
+        assertEquals(null, app().mismatchWith(apk(signingFingerprint = "aaaa")))
+    }
+
+    @Test
+    fun an_unknown_key_on_either_side_is_no_mismatch() {
+        assertEquals(null, app(signingFingerprint = null).mismatchWith(apk()))
+        assertEquals(null, app().mismatchWith(apk(signingFingerprint = null)))
+    }
 }
```

**File**: `feature/apps/CLAUDE.md` (modified, +1/-0)
```diff
@@ -26,6 +26,7 @@ feature/apps/
 - **Stored match:** Update and re-download start from the release and asset the last update check stored on the row (`resolveUpdateTarget` -> `storedUpdateTarget`). `getLatestRelease` runs only when nothing is stored, or after a download from the stored match failed (`storedMatchFailures`).
 - **Missing file:** Install on a pending row whose `pendingInstallFilePath` is gone calls `redownloadPendingApp`, which downloads again in the pinned variant; the row stays parked. When no release resolves (an empty window, which a failed fetch also returns), Install and Update show `apps_no_release_found` once and leave the park alone.
 - **Ready to install** needs a live park, `isPendingInstall` with a file path: the sync keeps a file whose park was cleared until it can prove the install, and that file is not offered.
+- **Wrong APK:** Update and Install compare the downloaded APK with the tracked row (`InstalledApp.mismatchWith`) before its version reaches the row or anything is installed. Another package, or another signing key when the row has one stored, deletes the file, clears the park and shows the reason on the row. With a silent installer the orchestrator hands such a file back (`AwaitingInstall`, not parked) instead of installing it. Only Details offers "Install anyway", and only for a signing key.
 - **Downloads:** in-progress downloads come from `DownloadOrchestrator.downloads` whoever started them, Details included (`observeOrchestratorDownloads`), and render as `LibraryDownloadRow`s. The app's own row is hidden while its download row is shown.
 - **`sourceHost` propagation:** `AppsAction.OnNavigateToRepo` + `AppsEvent.NavigateToRepo` carry `sourceHost`, owner, repo, packageName; `AppsRoot.onNavigateToRepo` is `(repoId, sourceHost, owner, repo, packageName) -> Unit` and routes to `GithubStoreGraph.DetailsScreen(sourceHost = ..., packageName = ...)`.
 - **Multi-source backend match:** link suggestions (`RepoMatchSuggestion`) may come from GitHub *or* a Forgejo host; the link sheet shows a source host chip per row (GitHub / Codeberg / host) so the user picks the right forge variant.
```

**File**: `feature/apps/presentation/src/commonMain/kotlin/zed/rainxch/apps/presentation/AppsViewModel.kt` (modified, +33/-0)
```diff
@@ -46,9 +46,12 @@ import zed.rainxch.apps.presentation.model.VariantPickerError
 import zed.rainxch.core.domain.helpers.ShareManager
 import zed.rainxch.core.domain.logging.KomiStoreLogger
 import zed.rainxch.core.domain.model.account.github.GithubAsset
+import zed.rainxch.core.domain.model.apk.ApkPackageInfo
 import zed.rainxch.core.domain.model.error.RateLimitException
 import zed.rainxch.core.domain.model.installation.InstalledApp
 import zed.rainxch.core.domain.model.installation.InstallerType
+import zed.rainxch.core.domain.model.installation.UpdateMismatch
+import zed.rainxch.core.domain.model.installation.mismatchWith
 import zed.rainxch.core.domain.model.reviews.RepoRating
 import zed.rainxch.core.domain.model.reviews.ReviewTarget
 import zed.rainxch.core.domain.network.Downloader
@@ -1404,6 +1407,7 @@ class AppsViewModel(
                     val filePath = downloaded.filePath
                     val apkInfo =
                         installer.getApkInfoExtractor().extractPackageInfo(filePath)
+                    if (blockIfMismatched(app, filePath, apkInfo)) return@launch
 
                     val currentApp = installedAppsRepository.getAppByPackage(app.packageName)
                     if (currentApp != null) {
@@ -1870,13 +1874,42 @@ class AppsViewModel(
 
     private suspend fun installParked(app: InstalledAppUi) {
         updateAppState(app.packageName, UpdateState.Installing)
+        val filePath =
+            downloadOrchestrator.downloads.value[app.packageName]?.filePath
+                ?: app.pendingInstallFilePath
+        if (filePath != null) {
+            val apkInfo = installer.getApkInfoExtractor().extractPackageInfo(filePath)
+            if (blockIfMismatched(app, filePath, apkInfo)) return
+        }
         val outcome = downloadOrchestrator.installPending(app.packageName)
         updateAppState(
             app.packageName,
             if (outcome == null) UpdateState.Error("Install failed") else UpdateState.Idle,
         )
     }
 
+    private suspend fun blockIfMismatched(
+        app: InstalledAppUi,
+        filePath: String,
+        apkInfo: ApkPackageInfo?,
+    ): Boolean {
+        val tracked = installedAppsRepository.getAppByPackage(app.packageName) ?: app.toDomain()
+        val mismatch = apkInfo?.let { tracked.mismatchWith(it) } ?: return false
+        val message =
+            when (mismatch) {
+                is UpdateMismatch.PackageName -> getString(Res.string.update_package_mismatch, mismatch.found, app.packageName)
+                UpdateMismatch.SigningKey -> getString(Res.string.update_signing_key_mismatch)
+            }
+        logger.warn("Update blocked for ${app.packageName}: $mismatch")
+        downloadOrchestrator.discard(app.packageName)
+        installedAppsRepository.discardParkedInstall(app.packageName, filePath)
+        installedAppsRepository.updatePendingStatus(app.packageName, false)
+        // Last, because dropping the orchestrator entry resets the row to Idle.
+        updateAppState(app.packageName, UpdateState.Error(message))
+        _events.send(AppsEvent.ShowError(message))
+        return true
+    }
+
     private fun redownloadPendingApp(app: InstalledAppUi) {
         val job =
             viewModelScope.launch {
```

**File**: `feature/details/CLAUDE.md` (modified, +1/-0)
```diff
@@ -25,6 +25,7 @@ feature/details/
 - **Auto-translate:** the Tweaks setting fills `aboutTranslation` / `whatsNewTranslation` on open and on a release pick; `RawDetailsStateMapper` renders those texts in the About and What's New sections while the translation is shown and leaves the raw fields untouched. A blank target, a key-based provider without credentials or a failed request leaves the original text with no error surface. Turning the setting off clears the automatic translations.
 - `SmartInstallButton` adapts to install state. Installing an older version first shows the downgrade dialog (`DowngradeWarning`, declared in `model/ShowDowngradeWarning.kt`).
 - Android installer paths: Default / Shizuku / Dhizuku / Root. Root via libsu `Shell` (`RootServiceManager`). Dhizuku installs without installer attribution below Android 14 (`setInstallerPackageName` is 14+); on 14+ a `PENDING_USER_ACTION` answer retries without it.
+- **Handed-back APK:** with Shizuku or Dhizuku (`AlwaysInstall`) the orchestrator does not install an APK that differs from the tracked row (`InstalledApp.mismatchWith`). The entry ends in `AwaitingInstall` without a park, and `installAsset` validates the file: it shows the package error or the signing key dialog, or installs another flavor.
 - **Multi-OS picker (E15):** `ReleaseAssetsItemsPicker` toggle flips `TweaksRepository.showAllPlatforms`. ON -> assets group by `assetPlatformOf` into `PlatformSectionCard`s with "Your device"/"For transfer" chips. Non-current asset -> `OnDownloadForTransfer` -> `BrowserHelper.openUrl`.
 - **Coachmarks:** APK Inspect button and ReleaseChannel chip, each a pulse + `KomiCoachmark` (core/presentation), which points at its anchor and stays until "Got it". One-shot via `TweaksRepository.get*CoachmarkShown`.
 - **Icon colors:** in Classic, `DetailsRoot` wraps the screen and its sheets and dialogs in `KomiSeededTheme`, seeded by `rememberIconSeedColor` (the installed app's icon, else the owner's avatar), so the page takes the app's colors. Manga and the Mono accent keep their own.
```

#### Recent Merged Pull Requests:
- **PR #1452** (closed): Recognize externally installed apps and match them from search results (@RealFakeGitter)
- **PR #1435** (2026-12-27): fix(network): hold requests until the saved proxy has loaded (@rainxchzedbot)
- **PR #1434** (2026-12-27): fix(network): send images, offline feeds and token checks through the proxy (@rainxchzedbot)
- **PR #1433** (2026-12-27): fix(network): apply the saved proxy after a cold start (@rainxchzedbot)
- **PR #1429** (2026-12-27): fix(ui): README colors in the app theme and stray escape characters (@rainxchzedbot)
- **PR #1427** (2026-12-27): fix(android): stop replaying the launch link when the activity is recreated (@rainxchzedbot)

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

## X. network): hold requests until the saved proxy has loaded

**RULE**:
When implementing operations in `androidApp/src/main/kotlin/zed/rainxch/githubstore/LocalNetworkHosts.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in komi-store/komi-store. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cadc0bf2`: network): hold requests until the saved proxy has loaded. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `androidApp/src/main/kotlin/zed/rainxch/githubstore/LocalNetworkHosts.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
                    ProxyConfig.None, ProxyConfig.System, null -> null
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
                    ProxyConfig.None, ProxyConfig.System -> null
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cadc0bf2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
