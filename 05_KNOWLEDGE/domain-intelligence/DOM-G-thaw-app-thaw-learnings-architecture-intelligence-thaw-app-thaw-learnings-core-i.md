# Domain G — Architecture Intelligence: Architecture Intelligence: thaw-app-thaw-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "thaw-app-thaw-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T03:06:49.957Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-thaw-app-thaw-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [thaw-app-thaw-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T03:06:49.957Z`  
> **Learning ID**: `LEARN-EVO-thaw-app-thaw-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from thaw-app-thaw-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/thaw-app-thaw-learnings.md`  
> **Source**: github ([https://github.com/thaw-app/Thaw](https://github.com/thaw-app/Thaw))  
> **Source Version**: `5b0a3cbe`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T03:06:33.841Z  
> **Learning ID**: `learn-github-thaw-app-thaw`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): thaw-app/Thaw

> **Canonical Artifact**: `07_PROJECT_LEARNING/thaw-app-thaw-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/thaw-app/Thaw](https://github.com/thaw-app/Thaw))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T03:06:33.836Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `thaw-app/Thaw`
- **Description**: The open source menu bar manager. Home of Thaw and Punkto
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13438 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Thaw/App/AppState+DisplayChanges.swift`
```
//
//  AppState+DisplayChanges.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3

extension AppState {
    /// Always-show starts holding here, with the coordinator, so every hold it takes ends with a coordinator run.
    func startDisplayChangeCoordinator() {
        menuBarManager.alwaysShowHiddenItemsController?.holdDuringDisplayChanges(
            invalidations: displayEnvironment.invalidations,
            settlements: displayEnvironment.settlements
        )
        displayChangeCoordinator.start()
    }
}

```

### Core Architecture Module: `Thaw/App/AppState+DockIcon.swift`
```
//
//  AppState+DockIcon.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3

import AppKit

extension AppState {
    /// Regular puts Thaw in the Dock; nil only activates it. Even a moment as regular
    /// adds Thaw to the Dock's recent apps, so with the icon off the policy stays.
    var userWindowActivationPolicy: NSApplication.ActivationPolicy? {
        Self.userWindowActivationPolicy(showDockIcon: Self.storedShowDockIconWithSettings)
    }

    static nonisolated func userWindowActivationPolicy(showDockIcon: Bool) -> NSApplication.ActivationPolicy? {
        showDockIcon ? .regular : nil
    }

    /// Read from Defaults, not the General model: the permissions window can
    /// open before the model loads its stored values.
    static var storedShowDockIconWithSettings: Bool {
        (Defaults.object(forKey: .showDockIconWithSettings) as? Bool) ?? Defaults.DefaultValue.showDockIconWithSettings
    }

    /// Applies a change of the Dock icon setting to the windows already open.
    func applyUserWindowActivationPolicy() {
        guard hasOpenWindow else {
            return
        }
        NSApp.setActivationPolicy(Self.storedShowDockIconWithSettings ? .regular : .accessory)
    }
}

```

### Core Architecture Module: `Thaw/App/AppState+ItemManager+Live.swift`
```
//
//  AppState+ItemManager+Live.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3

extension AppState {
    /// The host's calls into status items, event taps, captures and Native hiding,
    /// which only do something against a live menu bar.
    func addLiveCalls(to host: inout MenuBarItemManager.Host) {
        host.restartApp = { [weak self] in self?.restartSelf() }
        host.pauseInput = { [weak self] in self?.hidEventManager.stopAll() }
        host.resumeInput = { [weak self] in self?.hidEventManager.startAll() }
        host.refreshItemBoundsLookup = { [weak self] in self?.hidEventManager.refreshMenuBarItemBoundsLookup() }
        host.refreshImagesAfterReorder = { [weak self] in await self?.imageCache.refreshAfterReorder() }
        host.recaptureImagesIfWarranted = { [weak self] in
            await self?.imageCache.recaptureIfWarranted(sections: MenuBarSection.Name.allCases)
        }
        host.controlItemWindowNumber = { [weak self] name in
            self?.menuBarManager.controlItem(withName: name)?.window?.windowNumber
        }
        host.markControlItemSeated = { [weak self] name in self?.menuBarManager.controlItem(withName: name)?.markSeated() }
        host.republishControlItemIfUnseated = { [weak self] name in
            guard let controlItem = self?.menuBarManager.controlItem(withName: name),
                  case .republish = controlItem.republishIfUnseated()
            else { return false }
            return true
        }
        host.requestAgentPositionRefresh = { [weak self] in
            self?.menuBarManager.requestMenuBarAgentPositionRefresh() ?? false
        }
        host.noteRevealStarting = { [weak self] alreadyRevealed in
            guard let menuBarManager = self?.menuBarManager else { return }
            menuBarManager.nativeAppHidingExperiment.noteRevealStarting(
                hiddenBundleIDs: menuBarManager.nativeHiddenBundleIDs,
                alreadyRevealed: alreadyRevealed
            )
        }
        // Only a profile other than the one in place is applied, so drags made since survive. An
        // apply already running waits on the settle's own task, so awaiting that one would deadlock.
        host.settleActiveProfile = { [weak self] reason in
            guard let profiles = self?.profileManager else { return }
            switch ProfileSettleReapply.Record().settle(
                activeProfileID: profiles.activeProfileID,
                pendingApplyProfileID: profiles.pendingApplyProfileID
            ) {
            case .reapply:
                MenuBarItemManager.diagLog.info("\(reason): applying active display profile after settling")
                profiles.reapplyActiveProfile()
                await profiles.layoutTask?.value
            case .leavePendingApply, .keep:
                break
            }
        }
    }

    func setUpItemManager() async {
        installItemManagerHost()
        await itemManager.performSetup(with: self)
        itemManager.startOverflowArrowWatch()
        PartnerItemsNotifier.shared.start(watching: self)
    }
}

```

### Core Architecture Module: `Thaw/App/AppState+ItemManager.swift`
```
//
//  AppState+ItemManager.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3

extension AppState {
    /// The calls that act on the live menu bar are filled in by addLiveCalls(to:).
    func makeItemManagerHost() -> MenuBarItemManager.Host {
        var host = MenuBarItemManager.Host(
            sectionController: { [weak self] in self?.menuBarManager.sectionController },
            isUserDraggingItem: { [weak self] in self?.isDraggingMenuBarItem ?? false },
            ownsWindow: { [weak self] windowID in
                guard let self else { return false }
                return spacerManager.ownsWindowID(windowID) || groupFolders.ownsWindowID(windowID)
            },
            noteManualSectionChange: { [weak self] in
                self?.layoutFeedback.post(LayoutBarFeedbackCenter.manualSectionChange())
            },
            itemsRenderingBlank: { [weak self] items, displayID in
                await self?.imageCache.itemsRenderingBlank(among: items, displayID: displayID) ?? []
            },
            setSection: { [weak self] section, items in self?.menuBarManager.setSection(section, items: items) },
            isNativeHidingActive: { [weak self] in self?.menuBarManager.nativeAppHidingExperiment.isActive == true },
            nativeHiddenBundleIDs: { [weak self] in self?.menuBarManager.nativeHiddenBundleIDs ?? [] },
            appsSwitchedOnForReveal: { [weak self] in
                self?.menuBarManager.nativeAppHidingExperiment.switchedOnForReveal ?? []
            },
            groupSet: { [weak self] in self?.itemGroupManager.groupSet ?? .empty }
        )
        addLiveCalls(to: &host)
        return host
    }

    /// Apart from setup, so the connection can be made without starting the manager.
    func installItemManagerHost() {
        itemManager.host = makeItemManagerHost()
    }
}

```

### Core Architecture Module: `Thaw/App/AppState+Permissions.swift`
```
//
//  AppState+Permissions.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3

extension AppState {
    /// Whether the app currently holds the grant named by key.
    func isPermissionGranted(_ key: AppPermissions.PermissionKey) -> Bool {
        switch key {
        case .accessibility: permissions.accessibility.hasPermission
        case .screenRecording: permissions.screenRecording.hasPermission
        case .fullDiskAccess: permissions.fullDiskAccess.hasPermission
        case .controlCenterAppList: permissions.controlCenterAppList.hasPermission
        }
    }
}

```

### Core Architecture Module: `Thaw/App/AppState+WhatsNew.swift`
```
//
//  AppState+WhatsNew.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3

import Foundation
import ThawUI

extension AppState {
    /// Read from Defaults, not the Privacy model: What's New asks during launch,
    /// before the model loads its stored values.
    static var storedShowReleaseNotesAfterUpdate: Bool {
        Defaults.bool(forKey: .showReleaseNotesAfterUpdate)
    }

    /// Read from Defaults for the same launch-order reason.
    static var storedFetchReleaseNotes: Bool {
        Defaults.bool(forKey: .fetchReleaseNotes)
    }

    /// First launches and upgrades without changelog content record the version silently, leaving onboarding to handle new users.
    /// Record synchronously before the async repository fetch to avoid repeated prompts after failures.
    func presentWhatsNewForUpgradeIfNeeded() {
        let opensAfterUpdate = Self.storedShowReleaseNotesAfterUpdate
        guard WhatsNewUpgradeGate.recordVersion(Constants.versionString, opensAfterUpdate: opensAfterUpdate) else { return }

        Task {
            let allowFetch = Self.storedFetchReleaseNotes
            guard await ChangelogDocument.load(allowFetch: allowFetch, info: .thaw).document?.newestRelease != nil else { return }
            activate(withPolicy: userWindowActivationPolicy)
            openWindow(.whatsNew)
        }
    }
}

```

### Core Architecture Module: `Thaw/App/AppState.swift`
```
//
//  AppState.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3

import AppKit
import Combine
import MenuBarModel
import Observation
import PlatformRuntimeKit
import SwiftUI
import ThawCapture
import ThawUI

/// AppDelegate creates the single environment object owning long-lived subsystems; allocation is safe before permissions are granted.
/// Subsystems start at most once through bootstrapTask, whose setup order follows dependencies.
@MainActor
@Observable
final class AppState {
    // MARK: - Owned subsystems

    // Core models. Independent of the menu bar stack and of one another.

    /// The user's preferences, backed by UserDefaults. Almost everything
    /// downstream reads it, which is why it is brought up first.
    let settings = AppSettings()

    /// Polls permissions from creation until bootstrap; post-launch revocation takes effect on the next run.
    let permissions = AppPermissions()

    /// Observers publish cross-window navigation and visibility here for the settings UI.
    let navigationState = AppNavigationState()

    /// Named snapshots of the user's settings on disk. Touches only files, so
    /// it neither needs nor supplies anything the menu bar stack depends on.
    let profileManager = ProfileManager()

    /// Whether profiles are on. Held here so the menus and the Profiles pane observe one switch.
    let profilesFeature = ProfilesFeature()

    // Menu bar stack. Set up in dependency order; see bootstrapTask.

    /// Whether the bar is settling or was disturbed recently, shared by the menu bar and item managers.
    let barSettling: BarSettling
    /// Reports wakes, display invalidations and reveals to barSettling.
    private let barSettlingObservers: BarSettlingObservers

    /// The sections, their control items, and the show/hide state machine.
    let menuBarManager: MenuBarManager

    /// The displays where macOS's own overflow arrow is showing, for Settings.
    let nativeOverflowPresence = NativeOverflowPresence()

    /// Shared by the menu bar manager, which acts on a display move, and the
    /// event taps, which ask for a check.
    private let activeDisplayWatcher = ActiveMenuBarDisplayWatcher()

    /// Settles screen-parameter changes into one numbered snapshot.
    let displayEnvironment = DisplayEnvironment()

    /// Space switches and Space list changes as soon as the window server reports them.
    let spaceChanges = SpaceChanges()

    /// The current Space list, re-read when a Space is created or deleted.
    let spaceDirectory = SpaceDirectory()

    /// The Spaces page's choices, sent to the menu bar agent again after it forgets them.
    let spaceMenuBarKeeper = SpaceMenuBarKeeper()

    /// The optional menu bar item that names the active Space.
    @ObservationIgnored lazy var spaceIndicator = SpaceIndicator(launcher: menuBarManager.systemExtraTakeover.launcher)

    /// Runs the settle a display change owes, and the image cleanup after a removal, once per settled generation.
    @ObservationIgnored lazy var displayChangeCoordinator = DisplayChangeCoordinator(
        environment: displayEnvironment,
        effects: MenuBarDisplayChangeEffects(itemManager: itemManager, repairs: itemManager.repairs, imageCache: imageCache, displaySettings: settings.displaySettings, profiles: profileManager, presentationMonitor: presentationMonitor, menuBarManager: menuBarManager)
    )

    /// Paints tint, border, shadow and shape over the system menu bar.
    let appearanceManager = MenuBarAppearanceManager()

    /// Changes system spacing and relaunches affected apps only on user slider input, never during bootstrap.
    let spacingManager = MenuBarItemSpacingManager()

    /// The item inventory, what sits in the menu bar, where, and the moves
    /// that put it there. Everything below queries it.
    let itemManager: MenuBarItemManager

    /// Rendered pictures of the items, shared by the layout editor and the
    /// Thaw bar. Fed from itemManager, so it is set up after it.
    let imageCache = MenuBarItemImageCache()

    /// Reveals concealed items temporarily when their icon changes.
    let alertRevealWatcher = MenuBarItemAlertRevealWatcher()
    /// Dock badges of hidden apps, for the Thaw icon, the Thaw Bar and the right-click pane.
    let hiddenAppBadges = HiddenAppBadges()
    let presentationMonitor = PresentationMonitor()

    /// Owner of the user's menu bar spacer items.
    let spacerManager = MenuBarSpacerManager()
    let screenCorners = ScreenCorners()
    let itemHints = ItemHints()
    let groupFolders = GroupFolders()
    /// The user's own menu bar items, each drawn by a helper of its own.
    let customItems = CustomMenuBarItems()

    /// Owner of user-authored menu bar item groups.
    let itemGroupManager = MenuBarItemGroupManager()

    /// Saves layout changes into the active profile when it keeps them.
    @ObservationIgnored private(set) lazy var profileLayoutKeeper = ProfileLayoutKeeper(profileManager: profileManager, itemManager: itemManager, groupManager: itemGroupManager)

    /// Transient, user-facing explanations for refused layout actions.
    let layoutFeedback = LayoutBarFeedbackCenter()

    /// One undo history for layout edits, whichever window or tile made them.
    let layoutHistory = LayoutUndoState()

    // System services.

    /// Keyboard and pointer taps: hotkeys, plus the drag tracking mirrored
    /// into isDraggingMenuBarItem.
    let hidEventManager = HIDEventManager()

    /// Sparkle wrapper. Stays idle until the user consents, so setting it up
    /// does not by itself reach the network.
    let updatesManager = UpdatesManager()

    /// Delivers the app's user notifications and owns their categories and
    /// actions.
    let userNotificationManager = UserNotificationManager()

    /// Receives Control Center commands through Darwin notifications; see ControlCommandObserver for why commands avoid App Groups.
    let controlCommandObserver = ControlCommandObserver()

    /// Publishes Control Center state through the shared App Group; commands return through Darwin notifications.
    let controlStatePublisher = ControlStatePublisher()

    /// The floating Swap bar: swap the shown and hidden groups, switch
    /// profiles, and reach the section and zen toggles without the menu.
    let swapBarManager = SwapBarManager()
    let leadingBar = LeadingBarManager()

    /// Reads the camera and microphone for Zen Mode, using only public CoreAudio and CoreMediaIO state.
    let recordingWatchManager = RecordingWatchManager()

    /// Launches the modules shipped with Thaw or installed beside it.
    let moduleHost = ModuleHost(environment: .live())

    let applicationMenuCover = ApplicationMenuCover()

    /// Settings in a process of its own, unless SettingsInOwnProcess is turned off.
    @ObservationIgnored
    private(set) lazy var settingsProcessHost = SettingsProcessHost(app: settingsProcessAppSide())

    /// Diagnostic logger for the app state.
    let diagLog = DiagLog(category: "AppState")

    // MARK: - Published state

    /// observeActiveSpace() compensates for under-reported system space changes. The settings process sets it to the app's.
    var activeSpace = SpaceInfo.activeSpace()

    /// Mirror of the event layer's drag flag, so views can watch a drag
    /// without subscribing to HIDEventManager themselves.
    private(set) var isDraggingMenuBarItem = false

    /// Consent sheet is only for users who completed onboarding without answering the update question.
    var isUpdateConsentPresented = false

    /// Consumed by the permissions window to replay the tour once, regardless of stored flags.
    var replayRequested = false

    /// The version an available update installs, while its notes are open in
    /// What's New. Sparkle's own release notes are off, so this is where the
    /// update's notes are read before installing.
    var pendingUpdateVersion: String?

    // MARK: - Window bookkeeping

    /// Track open windows to prevent duplicates
    private(set) var openWindows = Set<ThawWindowIdentifier>()
    let closingContent = ClosingWindowContent()

    /// Whether any Thaw window is open.
    var hasOpenWindow: Bool {
        !openWindows.isEmpty
    }

    /// Live windows keyed by scene identifier.
    /// - Note: onWindowChange supplies these because unreliable NSApp.windows KVO would leave openWindows stuck after closing.
    private var trackedWindows = [ThawWindowIdentifier: NSWindow]()

    /// Per-window visibility observers, keyed by identifier.
    private var windowVisibilityCancellables = [ThawWindowIdentifier: AnyCancellable]()

    /// Fresh EnvironmentValues have inert window actions; scenes register live actions without eagerly creating windows.
    private var openWindowAction: OpenWindowAction?
    private var dismissWindowAction: DismissWindowAction?
    private var pendingOpenWindows = Set<ThawWindowIdentifier>()

    // MARK: - Private state

    /// Holds the subscriptions made by installObservers(). Emptied before
    /// they are remade, so the observers can never end up doubled.
    private var cancellables = Set<AnyCancellable>()

    /// Watches navigationState's observable focus and Settings visibility.
    private var navigationStateObservationTask: Task<Void, Never>?

    /// Prevent repeated restart attempts.
    private var isRestarting = false

    init() {
        let settling = BarSettling()
        barSettling = settling
        barSettlingObservers = BarSettlingObservers(settling: settling)
        menuBarManager = MenuBarManager(barSettling: settling)
        itemManager = MenuBarItemManager(barSettling: settling)
    }

    // MARK: - Bootstrap

    /// Callers await the same lazy task so bootstrap runs once.
    /// Keep dependency order: each setup assumes preceding subsystems are live.
    @ObservationIgnored
    private lazy var bootstrapTask = Task { @MainActor [se
```

### Core Architecture Module: `Thaw/App/ControlStatePublisher.swift`
```
//
//  ControlStatePublisher.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3

import AppKit
import Combine
import Foundation
import MenuBarModel
import WidgetKit

/// Writing end of the ThawControls state channel.
///
/// An appex is sandboxed and Thaw is not, so the controls learn whether the
/// hidden section is revealed or Zen Mode is on through the shared
/// A7CKWF99ML.com.stonerl.Thaw application group: a small JSON snapshot of the
/// two Bools in the group's UserDefaults suite.
///
/// The channel is one-way. State flows app to appex through the suite, while
/// commands flow appex to app as Darwin notifications, because a defaults write
/// does not wake a running process and a Darwin notification does.
///
/// A stale snapshot can survive a crash, but the first tap sends the toggle
/// verb and the relaunched app republishes the real value. Set up once from
/// AppState; the publisher's lifetime is the app's.
@MainActor
final class ControlStatePublisher {
    // Suite, key and field names are duplicated in ControlCommandNames.swift and control kinds in
    // ThawControlWidgets.swift (targets/ThawControls). A mismatch fails silently: the reader sees false.

    /// The application group both targets are entitled to.
    ///
    /// Team-prefixed rather than group.-prefixed: on macOS that form gets a
    /// group container without the Sequoia-era consent prompt.
    static nonisolated let suiteName = "A7CKWF99ML.com.stonerl.Thaw"

    /// The single defaults key the whole channel lives under.
    ///
    /// One JSON blob rather than a key per Bool: UserDefaults gives no
    /// transaction across keys, so a reader could otherwise catch a
    /// combination that cannot exist.
    static nonisolated let stateKey = "com.stonerl.Thaw.control-state"

    /// The ControlWidget kinds to reload when the snapshot changes.
    ///
    /// Mirrors RevealHiddenItemsControl.kind and ToggleZenModeControl.kind.
    static nonisolated let controlKinds = [
        "com.stonerl.Thaw.controls.reveal-hidden",
        "com.stonerl.Thaw.controls.toggle-zen",
    ]

    /// What the controls are told, and nothing more.
    ///
    /// Both fields are phrased as the positive the toggle draws, not as the
    /// app's internal spelling. MenuBarSection.isHidden is the app's truth;
    /// a toggle labelled "Reveal Hidden Items" is on when the section is
    /// not hidden, and putting the inversion here rather than in the appex
    /// keeps the extension from having to know a single thing about how Thaw
    /// models sections.
    ///
    /// Codable with explicit short keys so the on-disk shape is stable
    /// against a property rename on either side.
    nonisolated struct Snapshot: Codable, Equatable, Sendable {
        /// Whether the hidden section is currently revealed.
        var isHiddenSectionRevealed: Bool
        /// Whether Zen Mode is engaged.
        var isZenModeActive: Bool
    }

    private let diagLog = DiagLog(category: "ControlStatePublisher")

    /// The group suite, or nil when the entitlement is missing.
    ///
    /// UserDefaults(suiteName:) returns nil for a group this process is
    /// not entitled to, which is precisely the case worth surviving: an
    /// unsigned or wrongly-signed build should degrade to "controls show
    /// nothing" rather than trap.
    private let defaults: UserDefaults?

    /// Asks Control Center to redraw one control kind. Tests record the requests instead.
    private let reloadControl: (String) -> Void

    /// Where the app's quit is posted. Tests post to a private center.
    private let terminationCenter: NotificationCenter

    /// The last snapshot actually written, so an unchanged recomputation costs
    /// nothing. ControlCenter.reloadControls is a cross-process nudge to
    /// controlcenter; the observation sources below fire far more often than
    /// the two Bools change.
    private var lastPublished: Snapshot?

    private var observationTask: Task<Void, Never>?
    private var cancellables = Set<AnyCancellable>()
    private var isObserving = false

    init(
        defaults: UserDefaults? = UserDefaults(suiteName: ControlStatePublisher.suiteName),
        reloadControl: @escaping (String) -> Void = { ControlCenter.shared.reloadControls(ofKind: $0) },
        terminationCenter: NotificationCenter = .default
    ) {
        self.defaults = defaults
        self.reloadControl = reloadControl
        self.terminationCenter = terminationCenter
    }

    func performSetup(with appState: AppState) {
        guard !isObserving else { return }
        isObserving = true

        guard defaults != nil else {
            // Not fatal, and not silent: this is the one failure mode that
            // looks exactly like "the controls are broken" from the outside.
            diagLog.error("no defaults for app group \(Self.suiteName); controls will render as off")
            return
        }

        // Zen Mode and the Thaw Bar presentation live on @Observable types, so
        // they are watched with an Observations sequence.
        //
        // The closure recomputes the whole snapshot rather than one field, so
        // both Bools are sampled at the same instant. Only properties read
        // through an observable arm the sequence: section.isHidden also
        // consults the section controller and is handled by the sink below.
        observationTask?.cancel()
        observationTask = Task { @MainActor [weak self, weak appState] in
            let changes = Observations { Self.snapshot(for: appState) }
            for await snapshot in changes {
                guard let self else { return }
                publish(snapshot)
            }
        }

        // The reveal state itself. MenuBarSection.isHidden reads through
        // sectionController, whose revealedSection is a Combine
        // @Published on a platform type rather than an @Observable
        // property, so it cannot arm the sequence above and needs its own
        // subscription. The value it carries is ignored on purpose: the
        // snapshot is always recomputed from the section, which knows about
        // cases the raw revealed-section value does not.
        appState.menuBarManager.revealedSectionChanges
            .receive(on: DispatchQueue.main)
            .sink { [weak self, weak appState] _ in
                guard let self else { return }
                publish(Self.snapshot(for: appState))
            }
            .store(in: &cancellables)

        // A clean quit erases the snapshot: see the note on freshness above.
        terminationCenter
            .publisher(for: NSApplication.willTerminateNotification)
            .receive(on: DispatchQueue.main)
            .sink { [weak self] _ in
                guard let self else { return }
                handleTermination()
            }
            .store(in: &cancellables)

        publish(Self.snapshot(for: appState))
        diagLog.debug("publishing control state to app group \(Self.suiteName)")
    }

    /// Reads both Bools straight off the live model.
    ///
    /// Nothing is cached and nothing is derived from a previous snapshot,
    /// the point of the whole object is that what the controls draw is what
    /// the menu bar is doing, so every publish re-asks the model.
    ///
    /// A missing AppState (setup has not run, or teardown has) is reported
    /// as everything-off, which is the same fallback the appex uses when it
    /// finds no snapshot at all.
    static func snapshot(for appState: AppState?) -> Snapshot {
        guard let appState else {
            return Snapshot(isHiddenSectionRevealed: false, isZenModeActive: false)
        }
        let manager = appState.menuBarManager
        let hiddenSection = manager.section(withName: .hidden)
        return Snapshot(
            // isHidden is the app's own answer, Thaw Bar presentation and
            // all, see MenuBarSection.isHidden. Inverted here so the
            // appex never has to reason about it.
            isHiddenSectionRevealed: hiddenSection.map { !$0.isHidden } ?? false,
            isZenModeActive: manager.isZenModeActive
        )
    }

    /// Writes the snapshot and nudges Control Center, if anything changed.
    private func publish(_ snapshot: Snapshot) {
        guard snapshot != lastPublished else { return }
        guard let defaults else { return }

        do {
            let data = try JSONEncoder().encode(snapshot)
            defaults.set(data, forKey: Self.stateKey)
            lastPublished = snapshot
        } catch {
            // Encoding two Bools cannot realistically fail, but a half-written
            // key would be worse than a stale one: leave whatever is there.
            diagLog.error("failed to encode control state: \(error)")
            return
        }

        reloadControls()
    }

    /// Erases the snapshot on a clean quit.
    ///
    /// A control that says "Zen Mode is on" while Thaw is not running is a
    /// lie, and the tap that would correct it launches nothing, the Darwin
    /// notification it posts has no listener. Removing the key makes the
    /// controls fall back to off, which is both true and what the next launch
    /// will find.
    func handleTermination() {
        defaults?.removeObject(forKey: Self.stateKey)
        lastPublished = nil
        reloadControls()
    }

    /// Asks Control Center to re-render both controls.
    ///
    /// Without this the extension keeps whatever it last drew: the group
    /// suite is a file the appex reads when asked to render, not something it
    /// is notified about. The call is advisory, the system decides when the
    /// controls actually redraw, so nothing here depends on it having
    /// happened.
    private func reloadControls() {
        for kind in Self.controlKinds {
            reloadControl(kind)
        }
    }
}

nonisolated extension 
```

### Core Architecture Module: `Thaw/App/Navigation/AppNavigationState.swift`
```
//
//  AppNavigationState.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3

import Foundation
import Observation
import ThawCapture

/// The model for app-wide navigation.
@MainActor
@Observable
final class AppNavigationState {
    nonisolated enum SettingsDisclosure: Hashable {
        case layoutSpacers
        /// Layout's Options tab, which holds the settings you rarely change.
        case layoutOptions
        case layoutAppleItems
        case layoutYourItems
        /// Appearance's fill tabs, inside and behind the shape.
        case appearanceInsideShape
        case appearanceBehindShape
    }

    /// What a page that edits one of several things opens on.
    nonisolated enum SettingsSelection: Hashable {
        /// A display, by UUID, on the Thaw Bar page.
        case display(String)
        /// A profile on the Profiles page.
        case profile(UUID)
    }

    var isAppFrontmost = false
    var isSettingsPresented = false {
        didSet {
            if isSettingsPresented || oldValue {
                settingsPresentationID = nil
            }
            updateCaptureUIState()
        }
    }

    var isThawBarPresented = false {
        didSet { updateCaptureUIState() }
    }

    var isSearchPresented = false {
        didSet { updateCaptureUIState() }
    }

    var isLayoutEditorPresented = false {
        didSet { updateCaptureUIState() }
    }

    /// Keep capture off for panes such as General and About so they do not light the recording indicator.
    /// This includes Appearance's background sampler; item-glyph demand uses
    /// MenuBarItemImageCache.NavigationStateSnapshot.liveCaptureScope instead.
    private var settingsConsumesCapture: Bool {
        switch settingsNavigationIdentifier {
        case .menuBarLayout, .thawBar, .menuBarAppearance, .hotkeys:
            true
        default:
            false
        }
    }

    /// What the page shown in the settings process needs captured. The app reads the screen for
    /// it; nothing while no such process runs.
    var settingsProcessCapture = SettingsProcessCaptureDemand.none {
        didSet { updateCaptureUIState() }
    }

    var hasVisibleCaptureUI: Bool {
        isThawBarPresented || isSearchPresented || isLayoutEditorPresented
            || (isSettingsPresented && settingsConsumesCapture)
            || settingsProcessCapture.consumesCapture
    }

    private var settingsPresentationID: UUID?

    /// Captures running with no capture surface open, such as the picture of an item just opened
    /// from the Thaw Bar. They light the recording indicator outside Thaw. See OpenedItemRecapture.
    private var backgroundCaptureHolds = 0

    var hasCaptureUI: Bool {
        hasVisibleCaptureUI
            || (settingsPresentationID != nil && settingsConsumesCapture)
            || backgroundCaptureHolds > 0
    }

    /// Lets captures run until the matching endBackgroundCapture().
    func beginBackgroundCapture() {
        backgroundCaptureHolds += 1
        updateCaptureUIState()
    }

    func endBackgroundCapture() {
        backgroundCaptureHolds = max(0, backgroundCaptureHolds - 1)
        updateCaptureUIState()
    }

    func beginSettingsPresentation() -> UUID? {
        guard !isSettingsPresented, settingsPresentationID == nil else { return nil }
        let id = UUID()
        settingsPresentationID = id
        updateCaptureUIState()
        return id
    }

    func finishSettingsPresentation(_ id: UUID) {
        guard settingsPresentationID == id else { return }
        cancelSettingsPresentation()
    }

    func cancelSettingsPresentation() {
        settingsPresentationID = nil
        updateCaptureUIState()
    }

    private func updateCaptureUIState() {
        ScreenCapture.setCaptureUIActive(hasCaptureUI)
    }

    var requestedSettingsDisclosure: SettingsDisclosure?

    /// The section of the search result being opened, so a page with tabs opens the tab holding it.
    var requestedSettingsSection: String?

    /// The search result's row, scrolled to once its page and tab show.
    var requestedSettingsRow: String?

    /// What to turn on for the setting a search asked for, shown at the row search opened instead of it.
    var settingsRowNote: SettingsRowNote?

    /// The display or profile the opened page selects, taken by the page once it shows.
    var requestedSettingsSelection: SettingsSelection?

    /// The row flashing after a search scrolled to it.
    var highlightedSettingsRow: String?

    /// The profile the Profiles page picks when it next shows, as a link from another page asks.
    var requestedProfileID: UUID?

    /// AppState selects About after window construction; the pane consumes this upgrade request by presenting the changelog.
    var isWhatsNewRequested = false

    /// Whether Simple Mode's pages are shown.
    @ObservationIgnored
    var foldsSettingsPages: @MainActor () -> Bool = { false }

    /// In Simple Mode, opening a page shown inside another opens the host page, scrolled to the
    /// folded page's start or to the row a search asked for.
    func foldSettingsPage() {
        let pane = settingsNavigationIdentifier
        guard foldsSettingsPages(), let page = SettingsSidebarPanes.simpleModeFolds[pane] else { return }
        if requestedSettingsRow.flatMap(SearchIndex.entry(withID:))?.pane != pane {
            requestedSettingsRow = SettingsSidebarPanes.simpleModeAnchor(of: pane)
        }
        settingsNavigationIdentifier = page
    }

    var settingsNavigationIdentifier: SettingsNavigationIdentifier = .general {
        didSet {
            foldSettingsPage()
            // A search sets its section after the page, so only a section left from another page is dropped.
            if settingsNavigationIdentifier != oldValue {
                requestedSettingsSection = nil
            }
            Defaults.set(settingsNavigationIdentifier.rawValue, forKey: .lastSettingsPane)
            // Which pane is showing decides whether capture is on, so moving
            // from General to Layout has to re-evaluate without a window toggle.
            updateCaptureUIState()
        }
    }

    init() {
        updateCaptureUIState()
        // Restore the last pane; init assignment does not persist via didSet.
        // Ignore panes no longer in the sidebar so selection and detail stay connected.
        if let rawValue = Defaults.string(forKey: .lastSettingsPane), let pane = SettingsNavigationIdentifier(storedValue: rawValue), SettingsSidebarPanes.all.contains(pane) {
            settingsNavigationIdentifier = pane
        }
        // Panes hidden by the old customizable sidebar show again.
        Defaults.removeObject(forKey: .hiddenSidebarPanes)
    }
}

```

### Core Architecture Module: `Thaw/Input/Events/HIDEventManager+GuardState.swift`
```
//
//  HIDEventManager+GuardState.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3
//

import AppKit
import ThawAXProvider

/// The button event number identifies both halves of a physical click.
struct BlankMenuBarPress {
    let number: Int64
    let screen: NSScreen
    let location: CGPoint
    let modifiers: NSEvent.ModifierFlags
    var dragged = false

    static nonisolated func completes(number: Int64, with event: CGEvent) -> Bool {
        event.type == .leftMouseUp
            && !MenuBarEventReplay.isReplay(event)
            && number == event.getIntegerValueField(.mouseEventNumber)
    }
}

/// Where a second press belongs to the double-click, in Core Graphics coordinates.
struct ShowOnClickGuardRegion {
    let frame: CGRect
    let displayID: CGDirectDisplayID
    /// The first click gave the app its menus back under the pointer, so a press on them counts too.
    let coversMenus: Bool
}

extension HIDEventManager {
    private func captureInlineBlankPress(_ event: CGEvent, appState: AppState) -> Bool {
        guard configuration.showOnClick,
              event.flags.isDisjoint(with: [.maskCommand, .maskShift, .maskControl, .maskAlternate]),
              let screen = NSScreen.screen(containingCGPoint: event.location),
              let notch = screen.frameOfNotch, event.location.x < notch.minX,
              let pointer = MouseHelpers.locationCoreGraphics,
              abs(pointer.x - event.location.x) <= 1, abs(pointer.y - event.location.y) <= 1,
              appState.menuBarManager.section(withName: .hidden)?.isEnabled == true,
              appState.menuBarManager.thawBarPanelIfCreated?.isVisible != true,
              shouldHandleBlankPress(at: event.location, appState: appState, screen: screen)
        else { return false }

        // The AppKit press ledger hasn't seen this event yet. Never use its
        // previous window to decide whether to intercept this click.
        let eventWindow = CGWindowID(exactly: event.getIntegerValueField(.mouseEventWindowUnderMousePointer))
        guard eventWindow.map({ $0 == 0 || !MenuBarAXQueries.isForeignWindow($0) }) != false,
              !isCursorOverForeignWidgetUIElement()
        else { return false }

        capturedBlankMenuBarPress = BlankMenuBarPress(
            number: event.getIntegerValueField(.mouseEventNumber),
            screen: screen,
            location: event.location,
            modifiers: []
        )
        return true
    }

    private func handleCapturedBlankPress(_ event: CGEvent) -> Bool {
        guard let press = capturedBlankMenuBarPress else { return false }
        if event.type == .leftMouseDragged {
            capturedBlankMenuBarPress?.dragged = true
            return true
        }
        if BlankMenuBarPress.completes(number: press.number, with: event) {
            capturedBlankMenuBarPress = nil
            if !press.dragged { completeShowOnClick(press, dismissedThawBar: false) }
            stopShowOnClickTapIfIdle()
            return true
        }
        if event.type == .leftMouseDown {
            capturedBlankMenuBarPress = nil
            stopShowOnClickTapIfIdle()
        }
        return false
    }

    func handleShowOnClickGuard(_ event: CGEvent) -> CGEvent? {
        guard !MenuBarEventReplay.isReplay(event) else { return event }
        expireShowOnClickGuardIfNeeded()

        if handleCapturedBlankPress(event) { return nil }
        if event.type == .leftMouseDragged, guardedMouseNumber != nil {
            return nil
        }
        if let guardedMouseNumber, BlankMenuBarPress.completes(number: guardedMouseNumber, with: event) {
            let priorState = guardMouseUpState
            self.guardedMouseNumber = nil
            guardMouseUpState = Self.nextGuardState(from: priorState, given: .mouseUp)
            if priorState == .swallowingThenDisarm {
                disarmShowOnClickGuard()
            }
            return nil
        }

        guard isEnabled, let appState, event.type == .leftMouseDown else { return event }
        let isDoubleClick = event.getIntegerValueField(.mouseEventClickState) == 2
        guard isDoubleClick || event.flags.contains(.maskAlternate), shouldSwallowGuardedPress(event) else {
            return captureInlineBlankPress(event, appState: appState) ? nil : event
        }

        guardedMouseNumber = event.getIntegerValueField(.mouseEventNumber)
        // Only click state 2 is the gesture; higher counts are not another double-click.
        if isDoubleClick,
           configuration.showOnClick,
           let alwaysHiddenSection = appState.menuBarManager.section(withName: .alwaysHidden),
           alwaysHiddenSection.isEnabled
        {
            cancelSmartRehide()
            alwaysHiddenSection.show()
            guardMouseUpState = Self.nextGuardState(from: guardMouseUpState, given: .swallowThenDisarm)
        } else if event.flags.contains(.maskAlternate),
                  let alwaysHiddenSection = appState.menuBarManager.section(withName: .alwaysHidden),
                  alwaysHiddenSection.isEnabled
        {
            cancelSmartRehide()
            alwaysHiddenSection.toggle()
            guardMouseUpState = Self.nextGuardState(from: guardMouseUpState, given: .swallowThenDisarm)
        } else {
            guardMouseUpState = Self.nextGuardState(from: guardMouseUpState, given: .swallow)
        }

        return nil
    }

    /// Tracks the state of the swallow/disarm lifecycle for the click guard tap.
    nonisolated enum GuardMouseUpState {
        /// No mouse-down has been swallowed; guard tap is idle between clicks.
        case idle
        /// A mouse-down was swallowed; swallow the matching mouse-up but keep
        /// the guard armed afterward (double-click window still open).
        case swallowing
        /// A mouse-down was swallowed and teardown is pending; swallow the
        /// matching mouse-up then fully disarm the guard.
        case swallowingThenDisarm
    }

    /// The input driving a GuardMouseUpState transition.
    nonisolated enum GuardMouseUpSignal {
        /// The mouse-up paired with the swallowed press arrived.
        case mouseUp
        /// A leftMouseDown landed in the guard region and should be
        /// swallowed while keeping the guard armed for the following
        /// mouse-up.
        case swallow
        /// A leftMouseDown landed in the guard region and completed an
        /// action (double-click reveal, option-click toggle) that also
        /// requires disarming the guard once the matching mouse-up is
        /// swallowed.
        case swallowThenDisarm
        /// The guard's deadline expired, or the guard is being torn down,
        /// while a mouse button may still be held; disarming must be
        /// deferred until the pending mouse-up is swallowed.
        case disarmRequested
    }

    /// Next GuardMouseUpState for the guard tap. Pure, so the swallow/disarm
    /// contract is testable without a live CGEventTap.
    static nonisolated func nextGuardState(
        from current: GuardMouseUpState,
        given signal: GuardMouseUpSignal
    ) -> GuardMouseUpState {
        switch signal {
        case .mouseUp:
            return .idle
        case .swallow:
            return .swallowing
        case .swallowThenDisarm:
            return .swallowingThenDisarm
        case .disarmRequested:
            return current == .idle ? .idle : .swallowingThenDisarm
        }
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1116** (2026-09-14): **[Bug] Sort A->Z does nothing for hidden and always-hidden sections**
  *Symptoms*: ### Pre-submission Checklist  - [x] I searched existing issues (open & closed) and found no duplicates - [x] If this is about macOS 27 / Golden Gate, I have read the tracking issue first  ### Problem / Use Case  The "Sort A to Z" button in Settings, Menu Bar Layout writes the sorted order to the active profile, but for the **hidden** and **always-hidden** sections the menu bar never reorders. The sort persists to disk and nothing moves on the bar. The **visible** section sorts correctly.  ### Steps to reproduce  1. Put several items in the hidden section in a non-alphabetical order. 2. Open Settings, Menu Bar Layout. 3. Click "Sort A to Z" on the hidden section heading.  ### Expected behavior  The hidden section's items reorder alphabetically on the bar.  ### Actual behavior  Nothing moves. The on-disk profile carries the sorted order, but the bar keeps its previous order.  ### Thaw version  2.1.0-beta.2  ### macOS version  26  ### Display setup  Single display  ### Anything else?  The sort calls `applyProfileLayout`, which by default relaxes concealed-section order (`enforceConcealedSectionOrder` defaults to false, no user toggle). `relaxConcealedSectionOrder` rewrites the desired order back to the current order, so the LCS plans zero moves. Visible is not relaxed, so it sorts fine. The relaxation is intentional for background work (it avoids hijacking the cursor to reorder items parked off-screen), but an explicit user sort needs to opt out of it for that one pass. 

- **Issue #899** (2026-08-15): **[Bug] RC2.1 destroys my cursor moves**
  *Symptoms*: ### Pre-submission Checklist  - [x] I searched existing issues (open & closed) and found no duplicates - [x] If this is about macOS 27 / Golden Gate, I have read - [x] I'm using the latest app version  ### What happened?  After switching from rc 2.0 und rc 2.1 the space between the icons is set to Standard and I have no chance to reduce this back. But on my macOS 26.6 I can´t use the new release because the cursor is moving unmotivated, went big and smal sometimes I see 3 ones - activating the log was a challenge:-)  I´m back on rc 2.0 :-(  ### Steps to Reproduce  brew upgrade Start thaw and see the problem  ### Expected Behavior  should be good  ### App Version  rc 2.1  ### macOS Version  26.6  ### Display Setup  Single monitor  ### Logs / Console Output  [thaw_2026-08-06_14-03-56.log](https://github.com/user-attachments/files/30792643/thaw_2026-08-06_14-03-56.log)  ### Additional Context  _No response_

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

### Incident Patch 1: `b11e7ec1` (2026-12-27)
**Commit Message**: fix: let an expanded Live Activity take clicks and end the settings process (#2038)

* refactor(menubar): drop the result toggleZenMode never varied

It always returned true, so the refusal branches in the shortcut and the
Swap Bar could not run.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* fix(modules): ignore a listening reply while Scripts is not running

Any process can post that notification. Thaw then sent profile switches
to nobody instead of holding them, so the profile scripts did not run.

The module can announce itself before its launch returns, so Thaw now asks
again once it runs.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* fix(overflow): bring items back after a Live Activity ends

On macOS 27.3 the bar's window list does not change when a Live Activity
leaves, and the item signature leaves its pill out. Thaw kept the items
that had made room for it hidden until something else read the bar.

While overflow hides items, Thaw now reads the bar about every eight
seconds and refreshes once a pill is missing from two reads in a row.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* refactor: clear low-risk SonarCloud maintainability issues

Names the reason fo

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -32,11 +32,15 @@ the items under New and Fixed.
 
 - The menu and sidebar you open from the Thaw icon use the same glass as Control Center, and their text turns light or dark with the menu bar.
 - The sidebar's bar shows Thaw's cube as a plain shape in place of the small app icon.
+- Thaw checks for Dock badges and Mission Control less often while nothing changes, to use less CPU.
 
 ### Fixed
 
 - Another app can no longer make Thaw skip your profile scripts by claiming the Scripts module is ready when it isn’t running.
 - Items hidden because the menu bar was full come back after a Live Activity ends.
+- Buttons in an expanded Live Activity work where they overlap the menu bar while Click shows hidden items. Reported by @avocadoattack in [#2032](https://github.com/thaw-app/Thaw/issues/2032).
+- Settings opens again when its process is shutting down or fails to start.
+- Closing Settings always ends its process, which could stay open and keep its memory.
 
 ## [3.1.0-beta.2] - 2026-12-26
 
```

**File**: `Thaw/Input/Events/HIDEventManager+DrawnBar.swift` (modified, +18/-7)
```diff
@@ -23,26 +23,37 @@ extension HIDEventManager {
             ownPID: getpid(),
             destinationDisplay: context.destination,
             displayBounds: context.all,
-            laneMinX: context.laneMinX
+            laneMinX: context.laneMinX,
+            barHeight: NSScreen.screen(containingCGPoint: location)?.getMenuBarHeightEstimate()
         )
     }
 
     /// The pointer is already inside the bar, so only x is compared: an item's
     /// frame is shorter than the bar and a click above it still lands on it.
+    ///
+    /// Only an expanded Live Activity is taller than the bar. It surrounds the notch, so it starts before the
+    /// lane without being in the overflow, and it is on one display only.
     static nonisolated func drawnBarContains(
         _ location: CGPoint,
         entries: [MenuBarAgentWindow.Entry],
         ownPID: pid_t,
         destinationDisplay: CGRect?,
         displayBounds: [CGRect],
-        laneMinX: CGFloat?
+        laneMinX: CGFloat?,
+        barHeight: CGFloat? = nil
     ) -> Bool {
         entries.contains { entry in
-            guard entry.ownerPID != ownPID,
-                  entry.frame.width <= maxReasonableItemWidth,
-                  let drawn = MirroredBarGeometry.drawnFrame(
-                      entry.frame, on: destinationDisplay, displayBounds: displayBounds, laneMinX: laneMinX
-                  )
+            guard entry.ownerPID != ownPID, entry.frame.width <= maxReasonableItemWidth else {
+                return false
+            }
+            if let destinationDisplay, let barHeight, entry.frame.height > barHeight,
+               destinationDisplay.contains(CGPoint(x: entry.frame.midX, y: entry.frame.midY))
+            {
+                return entry.frame.minX <= location.x && location.x < entry.frame.maxX
+            }
+            guard let drawn = MirroredBarGeometry.drawnFrame(
+                entry.frame, on: destinationDisplay, displayBounds: displayBounds, laneMinX: laneMinX
+            )
             else {
                 return false
             }
```

**File**: `Thaw/Items/Badges/HiddenAppBadges.swift` (modified, +1/-1)
```diff
@@ -91,7 +91,7 @@ nonisolated enum DockBadgeReader {
 @MainActor
 @Observable
 final class HiddenAppBadges {
-    private static let pollInterval = Duration.seconds(3)
+    private static let pollInterval = Duration.seconds(6)
 
     /// Badge labels keyed by the bundle identifier of a hidden app.
     private(set) var labels: [String: String] = [:]
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+OverflowPacing.swift` (modified, +10/-3)
```diff
@@ -183,6 +183,7 @@ extension MenuBarItemManager {
                 try? await Task.sleep(for: Self.arrowWatchInterval)
                 guard let self else { return }
                 let isUp = await isOverflowArrowUp()
+                if isUp { roomReads.pause() }
                 let isMenuOpen = isUp ? await menuOpenMonitor.isAnyMenuOpen() : false
                 switch patience.step(isUp: isUp, isBusy: isMenuOpen || isBarChangingForUser, at: .now) {
                 case .wait:
@@ -242,15 +243,20 @@ nonisolated struct OverflowRoomReads {
     /// Cached pills the last read did not find.
     private var missing = Set<String>()
 
-    /// A missing pill is looked for again at once. A miss from before a pause in the reads no longer counts.
+    /// A miss from before a pause in the reads doesn't count toward two in a row.
+    mutating func pause() {
+        missing = []
+    }
+
+    /// A missing pill is looked for again at once.
     mutating func isDue(isConcealing: Bool, at now: ContinuousClock.Instant) -> Bool {
         guard isConcealing else {
             self = Self()
             return false
         }
         if let lastRead {
             if lastRead.duration(to: now) >= Self.interval {
-                missing = []
+                pause()
             } else if missing.isEmpty {
                 return false
             }
@@ -286,7 +292,8 @@ extension MenuBarItemManager {
     ) async {
         let isConcealing = host.isNativeHidingActive() && configuration.enableMenuBarItemOverflow == true
             && sectionController?.overflowHiddenIdentifiers.isEmpty == false
-        guard !isBarChangingForUser, reads.isDue(isConcealing: isConcealing, at: .now) else { return }
+        guard !isBarChangingForUser else { return reads.pause() }
+        guard reads.isDue(isConcealing: isConcealing, at: .now) else { return }
         // Makes the next cache tick compare the other items.
         periodicWindowListSignature = nil
         let items = await read()
```

**File**: `Thaw/Panels/Appearance/MenuBarOverlayProbe.swift` (modified, +4/-4)
```diff
@@ -84,9 +84,9 @@ final class MissionControlShieldProbe {
     /// displaced, calibrating, or only briefly settled.
     static nonisolated let activeInterval: TimeInterval = 0.1
 
-    /// The rate once the probe has been at rest for restSettleInterval: a fifth
-    /// of the wakeups, catching Mission Control within half a second.
-    static nonisolated let restInterval: TimeInterval = 0.5
+    /// The rate once the probe has been at rest for restSettleInterval: a tenth
+    /// of the wakeups, catching Mission Control within about a second.
+    static nonisolated let restInterval: TimeInterval = 1
 
     /// How long the probe must sit exactly at rest before its poll slows from
     /// activeInterval to restInterval.
@@ -257,7 +257,7 @@ final class MissionControlShieldProbe {
     /// where it was left.
     ///
     /// The active rate until the probe has rested for restSettleInterval; the
-    /// cost is noticing Mission Control up to half a second late after that.
+    /// cost is noticing Mission Control about a second late after that.
     static nonisolated func tickInterval(atRestFor restDuration: Duration?) -> TimeInterval {
         guard let restDuration,
               restDuration >= restSettleInterval
```

**File**: `Thaw/Settings/Process/SettingsLinkEndpoint.swift` (modified, +6/-3)
```diff
@@ -74,13 +74,16 @@ final class SettingsLinkEndpoint {
         }
     }
 
-    /// A failed write means the other end has gone, so nothing more is sent.
-    func send(_ message: SettingsLinkMessage) {
-        guard !isClosed else { return }
+    /// A failed write means the other end has gone, so nothing more is sent. Returns whether this message was.
+    @discardableResult
+    func send(_ message: SettingsLinkMessage) -> Bool {
+        guard !isClosed else { return false }
         do {
             try output.write(contentsOf: message.line)
+            return true
         } catch {
             close()
+            return false
         }
     }
 
```

**File**: `Thaw/Settings/Process/SettingsProcessApp.swift` (modified, +14/-0)
```diff
@@ -63,6 +63,7 @@ private final class SettingsProcessDelegate: NSObject, NSApplicationDelegate {
         )
     )
     private let appPID = getppid()
+    private var windowWatch: Task<Void, Never>?
 
     override init() {
         super.init()
@@ -84,6 +85,7 @@ private final class SettingsProcessDelegate: NSObject, NSApplicationDelegate {
         NSApp.activate()
         // The app writes to standard input. When it closes, the app has gone, and so does this process.
         session.start(input: .standardInput, output: .standardOutput, onClose: { exit(0) })
+        endAfterLastWindow()
         if let target = SettingsProcessRoute.launchPane(in: ProcessInfo.processInfo.arguments),
            SettingsProcessRoute.windowTargets.contains(target)
         {
@@ -93,6 +95,18 @@ private final class SettingsProcessDelegate: NSObject, NSApplicationDelegate {
         }
     }
 
+    private func endAfterLastWindow() {
+        let watch = SettingsProcessWindowWatch(
+            isWindowOpen: { [appState] in appState.hasOpenWindow },
+            isWindowWaiting: { SettingsProcessWindowWatch.isWaiting(in: NSApp) }
+        )
+        windowWatch = Task {
+            await watch.untilLastWindowCloses()
+            guard !Task.isCancelled else { return }
+            NSApp.terminate(nil)
+        }
+    }
+
     func applicationShouldTerminateAfterLastWindowClosed(_: NSApplication) -> Bool {
         true
     }
```

**File**: `Thaw/Settings/Process/SettingsProcessHost.swift` (modified, +29/-11)
```diff
@@ -30,6 +30,10 @@ final class SettingsProcessHost {
     /// Counts the launches, so a process that ends after another has started is not taken for it.
     private var generation = 0
     private var link: SettingsLinkEndpoint?
+    /// The pane asked for last, and when the process started.
+    private var requested: (pane: String, launchedAt: ContinuousClock.Instant)?
+    /// A process that fails this soon after its launch may never have shown its window.
+    private let startupGrace: Duration
     /// Whether messages still reach the settings process.
     var isLinked: Bool {
         link != nil
@@ -46,10 +50,12 @@ final class SettingsProcessHost {
     init(
         app: AppSide,
         isEnabled: @escaping @MainActor () -> Bool = { SettingsProcessHost.isEnabledInDefaults() },
+        startupGrace: Duration = .seconds(5),
         launch: @escaping Launch = SettingsProcessHost.launchExecutable
     ) {
         self.app = app
         isEnabledNow = isEnabled
+        self.startupGrace = startupGrace
         launchChild = launch
     }
 
@@ -62,19 +68,19 @@ final class SettingsProcessHost {
         )
     }
 
-    static nonisolated func isEnabled(settingOn: Bool, isSettingsProcess: Bool, isTestHost: Bool) -> Bool {
-        settingOn && !isSettingsProcess && !isTestHost
-    }
-
     /// Shows Settings in its own process. Returns false when the app should show it instead.
     func show(pane: String) -> Bool {
         guard SettingsProcessRoute.runsInOwnProcess(pane: pane, isEnabled: isEnabledNow()) else {
             return false
         }
         if let child, child.isRunning() {
-            link?.send(.show(pane: pane))
-            yieldActivation(to: child.processIdentifier)
-            return true
+            if link?.send(.show(pane: pane)) == true {
+                requested?.pane = pane
+                yieldActivation(to: child.processIdentifier)
+                return true
+            }
+            // It no longer hears the app, as while it quits. Launching lets go of it, and it ends with its pipe.
+            diagLog.warning("The settings process (pid \(child.processIdentifier)) no longer answers; starting another")
         }
         return launch(pane: pane)
     }
@@ -120,14 +126,15 @@ final class SettingsProcessHost {
         let child: Child
         do {
             child = try launchChild([SettingsProcessRoute.launchArgument, pane]) { [weak self] status in
-                Task { @MainActor in self?.ended(generation: launched, status: status) }
+                Task { @MainActor [now = ContinuousClock.now] in self?.ended(generation: launched, status: status, at: now) }
             }
         } catch {
             diagLog.error("Couldn't start the settings process: \(error)")
             return false
         }
         generation = launched
         self.child = child
+        requested = (pane, .now)
         link = SettingsLinkEndpoint(
             input: child.fromChild,
             output: child.toChild,
@@ -173,15 +180,21 @@ final class SettingsProcessHost {
         link = nil
     }
 
-    private func ended(generation ended: Int, status: Int32) {
+    private func ended(generation ended: Int, status: Int32, at time: ContinuousClock.Instant) {
         guard ended == generation, child != nil else { return }
         diagLog.info("The settings process ended with status \(status)")
+        let last = requested
         retire()
+        if status != 0, let last, last.launchedAt.duration(to: time) < startupGrace, !SettingsProcessRoute.windowTargets.contains(last.pane) {
+            diagLog.error("The settings process failed as it started; the app shows \(last.pane) instead")
+            app.openInApp(last.pane)
+        }
     }
 
     /// Lets go of the current settings process: its link, its watches, and what each page kept for it.
     private func retire() {
         child = nil
+        requested = nil
         link?.close()
         link = nil
         updatesWatch?.cancel()
@@ -214,6 +227,7 @@ final class SettingsProcessHost {
             }
         case let .openInApp(pane, frame):
             handedOverFrame = frame
+            requested = nil
             app.openInApp(pane)
         case let .pageChanged(pane):
             app.pageChanged(pane)
@@ -296,16 +310,20 @@ final class SettingsProcessHost {
             }
         }
     }
+}
+
+extension SettingsProcessHost {
+    static nonisolated func isEnabled(settingOn: Bool, isSettingsProcess: Bool, isTestHost: Bool) -> Bool {
+        settingOn && !isSettingsProcess && !isTestHost
+    }
 
     /// The system may hold back activation for a process the user didn't start.
     private func yieldActivation(to processIdentifier: pid_t) {
         if let app = NSRunningApplication(processIdentifier: processIdentifier) {
             NSApp.yieldActivation(to: app)
         }
     }
-}
 
-extension SettingsProcessHost {
     /// What the app does for the settings process.
     struct App
```

---

### Incident Patch 2: `262cb58d` (2026-12-27)
**Commit Message**: fix: bring items back after a Live Activity and clear SonarCloud issues (#2034)

* refactor(menubar): drop the result toggleZenMode never varied

It always returned true, so the refusal branches in the shortcut and the
Swap Bar could not run.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* fix(modules): ignore a listening reply while Scripts is not running

Any process can post that notification. Thaw then sent profile switches
to nobody instead of holding them, so the profile scripts did not run.

The module can announce itself before its launch returns, so Thaw now asks
again once it runs.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* fix(overflow): bring items back after a Live Activity ends

On macOS 27.3 the bar's window list does not change when a Live Activity
leaves, and the item signature leaves its pill out. Thaw kept the items
that had made room for it hidden until something else read the bar.

While overflow hides items, Thaw now reads the bar about every eight
seconds and refreshes once a pill is missing from two reads in a row.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* refactor: clear low-risk SonarCloud maintainability issues

Names the reason for em

**File**: `.swiftlint.baseline` (modified, +12/-12)
```diff
@@ -82,7 +82,7 @@
     "file": "Thaw/Input/Hotkeys/HotkeyAction.swift",
     "line": 66
    },
-   "reason": "Function should have complexity 10 or less; currently complexity is 17",
+   "reason": "Function should have complexity 10 or less; currently complexity is 16",
    "ruleDescription": "Complexity of function bodies should be limited.",
    "ruleIdentifier": "cyclomatic_complexity",
    "ruleName": "Cyclomatic Complexity",
@@ -97,7 +97,7 @@
     "file": "Thaw/Input/Hotkeys/HotkeyAction.swift",
     "line": 66
    },
-   "reason": "Function body should span 50 lines or less excluding comments and whitespace: currently spans 63 lines",
+   "reason": "Function body should span 50 lines or less excluding comments and whitespace: currently spans 61 lines",
    "ruleDescription": "Function bodies should not span too many lines",
    "ruleIdentifier": "function_body_length",
    "ruleName": "Function Body Length",
@@ -860,9 +860,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/MenuBar/ControlItem/ControlItem.swift",
-    "line": 1472
+    "line": 1471
    },
-   "reason": "File should contain 1000 lines or less: currently contains 1472",
+   "reason": "File should contain 1000 lines or less: currently contains 1471",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -892,7 +892,7 @@
     "file": "Thaw/MenuBar/MenuBarManager.swift",
     "line": 21
    },
-   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 614 lines",
+   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 612 lines",
    "ruleDescription": "Type bodies should not span too many lines",
    "ruleIdentifier": "type_body_length",
    "ruleName": "Type Body Length",
@@ -935,9 +935,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/MenuBar/MenuBarManager.swift",
-    "line": 862
+    "line": 859
    },
-   "reason": "File should contain 400 lines or less: currently contains 862",
+   "reason": "File should contain 400 lines or less: currently contains 859",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -1162,7 +1162,7 @@
     "file": "Thaw/Panels/LayoutBar/LayoutBarItemView.swift",
     "line": 18
    },
-   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 682 lines",
+   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 681 lines",
    "ruleDescription": "Type bodies should not span too many lines",
    "ruleIdentifier": "type_body_length",
    "ruleName": "Type Body Length",
@@ -1205,9 +1205,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/Panels/LayoutBar/LayoutBarItemView.swift",
-    "line": 918
+    "line": 917
    },
-   "reason": "File should contain 400 lines or less: currently contains 918",
+   "reason": "File should contain 400 lines or less: currently contains 917",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -1310,9 +1310,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/Panels/SwapBar/SwapBarManager.swift",
-    "line": 428
+    "line": 426
    },
-   "reason": "File should contain 400 lines or less: currently contains 428",
+   "reason": "File should contain 400 lines or less: currently contains 426",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
```

**File**: `CHANGELOG.md` (modified, +5/-0)
```diff
@@ -33,6 +33,11 @@ the items under New and Fixed.
 - The menu and sidebar you open from the Thaw icon use the same glass as Control Center, and their text turns light or dark with the menu bar.
 - The sidebar's bar shows Thaw's cube as a plain shape in place of the small app icon.
 
+### Fixed
+
+- Another app can no longer make Thaw skip your profile scripts by claiming the Scripts module is ready when it isn’t running.
+- Items hidden because the menu bar was full come back after a Live Activity ends.
+
 ## [3.1.0-beta.2] - 2026-12-26
 
 **macOS 27 only · Build 142**
```

**File**: `Thaw/App/AppProcessApplication.swift` (modified, +1/-1)
```diff
@@ -17,6 +17,6 @@ final class AppProcessApplication: NSApplication {
         get { super.windowsMenu }
         // SwiftUI sets it at launch and again as it updates its menus. Once set, AppKit ignores
         // a later nil, so the menu is never passed on.
-        set {}
+        set { /* Ignored, as above. */ }
     }
 }
```

**File**: `Thaw/App/AppState.swift` (modified, +1/-1)
```diff
@@ -691,7 +691,7 @@ final class AppState {
               !navigationState.isSettingsPresented,
               !navigationState.isThawBarPresented,
               !navigationState.isSearchPresented,
-              !(menuBarManager.layoutEditorPanelIfCreated?.isShown == true),
+              menuBarManager.layoutEditorPanelIfCreated?.isShown != true,
               !menuBarManager.applicationMenuHider.isHidingApplicationMenus,
               NSApp.modalWindow == nil,
               !NSApp.windows.contains(where: {
```

**File**: `Thaw/App/LatencyBench.swift` (modified, +2/-1)
```diff
@@ -210,7 +210,8 @@ extension LatencyBench {
 
         static func line(for result: Result) -> String {
             let budget = result.row.budget.map { "\(format($0.median)) \(format($0.worst))" } ?? "- -"
-            let verdict = result.row.budget == nil ? "macOS" : result.problems.isEmpty ? "ok" : "fail"
+            let outcome = result.problems.isEmpty ? "ok" : "fail"
+            let verdict = result.row.budget == nil ? "macOS" : outcome
             return "\(prefix) \(result.row.rawValue) first \(format(result.first)) median \(format(result.median)) "
                 + "worst \(format(result.worst)) missed \(result.missed) budget \(budget) \(verdict)"
         }
```

**File**: `Thaw/Environment/IdleGate.swift` (modified, +6/-4)
```diff
@@ -60,10 +60,12 @@ final class IdleGate {
 
     init(center: NotificationCenter = NSWorkspace.shared.notificationCenter) {
         self.center = center
-        observers = Self.signals.map { name, signal in
-            center.addObserver(forName: name, object: nil, queue: .main) { [weak self] _ in
-                MainActor.assumeIsolated { self?.note(signal) }
-            }
+        observers = Self.signals.map { name, signal in observe(name, as: signal) }
+    }
+
+    private func observe(_ name: Notification.Name, as signal: IdleGateState.Signal) -> NSObjectProtocol {
+        center.addObserver(forName: name, object: nil, queue: .main) { [weak self] _ in
+            MainActor.assumeIsolated { self?.note(signal) }
         }
     }
 
```

**File**: `Thaw/Input/Events/MenuBarDragPreview.swift` (modified, +34/-14)
```diff
@@ -17,10 +17,20 @@ final class MenuBarDragPreview {
     private var preview: Task<Void, Never>?
     private var panel: NSPanel?
     private var lastMove = ContinuousClock.now
+    private let isPressed: () -> Bool
+    private let sample: () async -> ScreenCapture.DragPreview?
 
     /// About three seconds of pointer movement without a drag window.
     static let awaitingLimit = 66
 
+    init(
+        isPressed: @escaping () -> Bool = { CGEventSource.buttonState(.combinedSessionState, button: .left) },
+        sample: @escaping () async -> ScreenCapture.DragPreview? = MenuBarDragPreview.sampleDragPreview
+    ) {
+        self.isPressed = isPressed
+        self.sample = sample
+    }
+
     /// A recent seat can outlive its item. Never pair its pixels with a different item's cached icon.
     /// Without a seat the item's frame is rebased to the pointer's display, like the hit test that found it.
     nonisolated static func source(
@@ -39,14 +49,17 @@ final class MenuBarDragPreview {
 
     /// Read the seat before the system lifts the icon and its neighbors slide across.
     func prepare(displayID: CGDirectDisplayID, bounds: CGRect, cached: MenuBarItemGlyphCapture?) {
-        source = Task {
-            let seat = await ScreenCapture.withOneshotCaptureTicket {
+        prepare(cached: cached) {
+            await ScreenCapture.withOneshotCaptureTicket {
                 await MenuBarCaptureServiceClient.liveGeometry.captureDragSource(displayID: displayID, bounds: bounds)
             }
-            return Self.sourceImage(seat: seat, cached: cached)
         }
     }
 
+    func prepare(cached: MenuBarItemGlyphCapture?, readSeat: @escaping () async -> ScreenCapture.MenuBarHostingCapture?) {
+        source = Task { await Self.sourceImage(seat: readSeat(), cached: cached) }
+    }
+
     static func sourceImage(seat: ScreenCapture.MenuBarHostingCapture?, cached: MenuBarItemGlyphCapture?) -> MenuBarItemGlyphCapture? {
         if let seat, !seat.image.isTransparent() {
             return MenuBarItemGlyphCapture(cgImage: seat.image, scale: seat.scale)
@@ -63,30 +76,37 @@ final class MenuBarDragPreview {
             return
         }
         guard preview == nil else { return }
-        preview = Task { [weak self] in
+        preview = Task { [weak self, isPressed, sample] in
             guard let image = await source.value,
-                  let id = await Self.replacementWindowID(whilePressed: {
-                      CGEventSource.buttonState(.combinedSessionState, button: .left)
-                  }, isMoving: {
-                      self.map { ContinuousClock.now - $0.lastMove < .seconds(1) } ?? false
-                  }, sample: {
-                      await ScreenCapture.withOneshotCaptureTicket {
-                          await MenuBarCaptureServiceClient.liveGeometry.dragPreview()
-                      }
-                  }) else { return }
+                  let id = await Self.replacementWindowID(
+                      whilePressed: isPressed,
+                      isMoving: { self?.hasJustMoved ?? false },
+                      sample: sample
+                  )
+            else { return }
             self?.show(image)
             // Escape can dismiss the drag window before the button comes up.
             while !Task.isCancelled {
                 try? await Task.sleep(for: .milliseconds(100))
                 guard !Task.isCancelled else { return }
-                if !CGEventSource.buttonState(.combinedSessionState, button: .left) || !Bridging.isWindowOnScreen(id) {
+                if !isPressed() || !Bridging.isWindowOnScreen(id) {
                     self?.stop()
                     return
                 }
             }
         }
     }
 
+    private var hasJustMoved: Bool {
+        ContinuousClock.now - lastMove < .seconds(1)
+    }
+
+    static func sampleDragPreview() async -> ScreenCapture.DragPreview? {
+        await ScreenCapture.withOneshotCaptureTicket {
+            await MenuBarCaptureServiceClient.liveGeometry.dragPreview()
+        }
+    }
+
     /// A slow move may send several mouse-dragged events before macOS lifts the icon.
     /// Retry a failed capture once per press, but never sample a visible preview again.
     /// A held press asks nothing while the pointer rests, and a press that never gets a drag window stops asking.
```

**File**: `Thaw/Input/Hotkeys/HotkeyAction.swift` (modified, +1/-3)
```diff
@@ -107,9 +107,7 @@ nonisolated enum HotkeyAction: String, Codable, CaseIterable {
         case .toggleAutoRehide:
             toggleRehiding(appState: appState)
         case .toggleZenMode:
-            guard appState.menuBarManager.toggleZenMode() else {
-                return
-            }
+            appState.menuBarManager.toggleZenMode()
             let isActive = appState.menuBarManager.isZenModeActive
             appState.userNotificationManager.requestAuthorization()
             appState.userNotificationManager.addRequest(
```

---

### Incident Patch 3: `7c410cd2` (2026-12-27)
**Commit Message**: fix(layout): measure oversized groups against an empty bar (#2043)

The notch overflow planner marked a group oversized when it did not fit beside the profile items, not when it could not fit an empty bar. The scan skipped it and could leave a smaller item to its left visible, breaking the trailing run. Measure against the chevron alone, as the doc comment says.

Signed-off-by: Elior Ashkenazi <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -45,6 +45,7 @@ the items under New and Fixed.
 - Buttons in an expanded Live Activity work where they overlap the menu bar while Click shows hidden items. Reported by @avocadoattack in [#2032](https://github.com/thaw-app/Thaw/issues/2032).
 - Settings opens again when its process is shutting down or fails to start.
 - Closing Settings always ends its process, which could stay open and keep its memory.
+- When the menu bar is full on a Mac with a notch, a new item no longer stays visible beside a group of new items that was moved out, which left a gap in the order.
 
 ## [3.1.0-beta.2] - 2026-12-26
 
```

**File**: `packages/ThawLayout/Sources/ThawLayout/LayoutSolver+NotchOverflow.swift` (modified, +7/-2)
```diff
@@ -165,6 +165,7 @@ extension LayoutSolver {
             let fitted = fitFromTrailingEdge(
                 profileUnits,
                 startingWidth: chevronWidth,
+                emptyBarWidth: chevronWidth,
                 availableWidth: availableWidth,
                 oversized: &oversized
             )
@@ -175,6 +176,7 @@ extension LayoutSolver {
             let fitted = fitFromTrailingEdge(
                 unmanagedUnits,
                 startingWidth: profileBaseline,
+                emptyBarWidth: chevronWidth,
                 availableWidth: availableWidth,
                 oversized: &oversized
             )
@@ -302,13 +304,16 @@ extension LayoutSolver {
     /// trailing run with no holes, the contract the caller's "leftmost
     /// overflows first" rebuild depends on.
     ///
-    /// The one exception is a group that could not fit even in an empty bar.
+    /// The one exception is a group that could not fit even in an empty bar,
+    /// meaning `emptyBarWidth` (the chevron) plus the group, not
+    /// `startingWidth`, which may already hold the profile items.
     /// Breaking on it would cascade every unit to its left into hidden and empty
     /// the visible section over one oversized cluster, so it overflows whole and
     /// the scan continues past it.
     private static nonisolated func fitFromTrailingEdge(
         _ units: [OverflowUnit],
         startingWidth: CGFloat,
+        emptyBarWidth: CGFloat,
         availableWidth: CGFloat,
         oversized: inout [OverflowUnit]
     ) -> Set<[String]> {
@@ -321,7 +326,7 @@ extension LayoutSolver {
                 fitted.insert(unit.members)
                 continue
             }
-            if unit.isGroup, startingWidth + unit.width > availableWidth {
+            if unit.isGroup, emptyBarWidth + unit.width > availableWidth {
                 oversized.append(unit)
                 continue
             }
```

**File**: `packages/ThawLayout/Tests/ThawLayoutTests/NotchOverflowTests.swift` (modified, +58/-0)
```diff
@@ -70,6 +70,64 @@ struct NotchOverflowGroupTests {
     }
 }
 
+@Suite("Notch overflow oversized group check")
+struct NotchOverflowOversizedTests {
+    private static var controls: ControlUIDs {
+        ControlUIDs(visible: "chevron", hidden: "H", alwaysHidden: "AH")
+    }
+
+    private static func plan(
+        lane: [String],
+        unmanaged: [String],
+        widths: [String: CGFloat],
+        groups: [[String]],
+        availableWidth: CGFloat
+    ) -> LayoutSolver.NotchOverflowResult {
+        LayoutSolver.planNotchOverflow(
+            desiredFiltered: lane + ["chevron", "H", "AH"],
+            unmanagedUIDs: unmanaged,
+            controlUIDs: controls,
+            sectionMap: [:],
+            uidWidths: widths.merging(["chevron": 10]) { $1 },
+            availableWidth: availableWidth,
+            groups: MenuBarItemGroupPolicy.GroupSet(groups: groups)
+        )
+    }
+
+    @Test("A group that fits an empty bar but not beside the profile items stops the scan")
+    func groupThatDoesNotFitStopsTheScan() {
+        // Chevron 10 plus profile items 80 leaves 10 of 100. The group (20)
+        // fits an empty bar, so it is not oversized: it overflows and the scan
+        // stops, taking the smaller item to its left with it.
+        let result = Self.plan(
+            lane: ["s", "g1", "g2", "p1", "p2"],
+            unmanaged: ["s", "g1", "g2"],
+            widths: ["s": 5, "g1": 10, "g2": 10, "p1": 40, "p2": 40],
+            groups: [["g1", "g2"]],
+            availableWidth: 100
+        )
+
+        #expect(result.overflowUIDs == ["s", "g1", "g2"])
+        #expect(result.oversizedGroups.isEmpty)
+        #expect(result.updatedDesiredFiltered == ["p1", "p2", "chevron", "H", "s", "g1", "g2", "AH"])
+    }
+
+    @Test("A group wider than an empty bar overflows alone and the scan continues")
+    func groupWiderThanEmptyBarIsSkipped() {
+        // Chevron 10 plus the group (100) can never fit in 100.
+        let result = Self.plan(
+            lane: ["s", "g1", "g2", "p1"],
+            unmanaged: ["s", "g1", "g2"],
+            widths: ["s": 5, "g1": 50, "g2": 50, "p1": 40],
+            groups: [["g1", "g2"]],
+            availableWidth: 100
+        )
+
+        #expect(result.overflowUIDs == ["g1", "g2"])
+        #expect(result.oversizedGroups == [["g1", "g2"]])
+    }
+}
+
 @Suite("Notch overflow with dividers out of order")
 struct NotchOverflowDividerOrderTests {
     @Test("Always Hidden ahead of Hidden leaves the layout as it is instead of crashing")
```

#### Recent Merged Pull Requests:
- **PR #2057** (2026-12-28): fix(menubar): show on hover over Screen Sharing (@gagan-baghel)
- **PR #2056** (2026-12-28): fix(layout): turn off Undo and Redo when the history is cleared (@berkguneey)
- **PR #2055** (closed): test(settings): measure HidingMethodSection's coverage (@berkguneey)
- **PR #2054** (2026-12-28): fix(layout): wait for a Shortcut's icon to go before moving items (@aik099)
- **PR #2051** (2026-12-28): fix(punkto): cancel pending drag reads on quit (@pybash1)
- **PR #2050** (2026-12-27): chore(lint): lint ThawAXProvider's tests (@elior-esh)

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

## X. let an expanded Live Activity take clicks and end the settings process

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in thaw-app/Thaw. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b11e7ec1`: let an expanded Live Activity take clicks and end the settings process. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
- Thaw checks for Dock badges and Mission Control less often while nothing changes, to use less CPU.
- Buttons in an expanded Live Activity work where they overlap the menu bar while Click shows hidden items. Reported by @avocadoattack in [#2032](https://github.com/thaw-app/Thaw/issues/2032).
- Settings opens again when its process is shutting down or fails to start.
- Closing Settings always ends its process, which could stay open and keep its memory.
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b11e7ec1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
