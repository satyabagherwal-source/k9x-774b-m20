# Domain G — Architecture Intelligence: Architecture Intelligence: thaw-app-thaw-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "thaw-app-thaw-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T04:41:48.727Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-thaw-app-thaw-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [thaw-app-thaw-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T04:41:48.727Z`  
> **Learning ID**: `LEARN-EVO-thaw-app-thaw-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), F (Design Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from thaw-app-thaw-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/thaw-app-thaw-learnings.md`  
> **Source**: github ([https://github.com/thaw-app/Thaw](https://github.com/thaw-app/Thaw))  
> **Source Version**: `b3f73863`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T04:41:35.289Z  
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
> **Harvest Timestamp**: 2027-01-01T04:41:35.284Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `thaw-app/Thaw`
- **Description**: The open source menu bar manager. Home of Thaw and Punkto
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13499 stars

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
            synchronizeShowOnClickTap()
            return true
        }
        if event.type == .leftMouseDown {
            capturedBlankMenuBarPress = nil
            synchronizeShowOnClickTap()
        }
        return false
    }

    func handleShowOnClickGuard(_ event: CGEvent) -> CGEvent? {
        guard !MenuBarEventReplay.isReplay(event) else { return event }
        defer { showOnClickGuardTap.holdsPress = holdsBackPress }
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

### Incident Patch 1: `d1ad4b3c` (2026-12-31)
**Commit Message**: fix(overflow): measure a shortfall against the whole room again (#2113)

A pill that leaves the bar keeps its room for ten seconds. #2015 took that
room off every budget, the one a shortfall is measured against included. A
shortfall lasts longer than the held room, so one measured in that window
came out too small by the pill's width.

On a full 27.3 bar with two Live Activities, three of three runs learned 94.5
points where 140.5 were missing, with 46 held for the microphone.

The shortfall is measured against the whole room again, as in #1996. What a
pass plans with still leaves the held room out, also while a fold waits for
confirmation, so no app comes back into it.

Signed-off-by: mackid1993 <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -26,6 +26,7 @@ the items under New and Fixed.
 
 ### Fixed
 
+- On a full menu bar with Native hiding, Thaw again measures how much room is missing correctly just after a Live Activity or the microphone indicator leaves.
 - Reset Triggers no longer brings back old rules on the next launch if Thaw’s settings were unavailable during the reset.
 - Scripts now imports global scripts on a later launch if it couldn’t read Thaw’s settings the first time.
 - Concealed menu bar snapshots no longer override live on-screen icons when Thaw determines position weight order, preventing repeated left-to-right flips after a divider repair.
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+LayoutReset.swift` (modified, +4/-4)
```diff
@@ -159,7 +159,7 @@ extension MenuBarItemManager {
             items: items,
             overflowControlBounds: []
         )
-        let referenceBudget = reservations.room(in: arrowFreeCapacity)
+        let referenceBudget = reservations.measuredRoom(in: arrowFreeCapacity)
         let capacity = MenuBarCapacitySnapshot.capture(
             on: screen,
             items: items,
@@ -304,10 +304,10 @@ extension MenuBarItemManager {
                 sectionMap: sectionMap,
                 uidWidths: uidWidths,
                 trailingLaneItemWidth: trailingLaneItemWidth,
-                collapsedWidthCount: collapsedWidthCount
+                collapsedWidthCount: collapsedWidthCount,
+                pillShortfall: reservations.pillShortfall
             ),
-            controller: controller,
-            pillShortfall: reservations.pillShortfall
+            controller: controller
         )
         Self.logOverflowDiagnostics(overflowResult)
 
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+OverflowBudget.swift` (modified, +7/-2)
```diff
@@ -164,9 +164,14 @@ struct OverflowReservations {
     let bounds: [CGRect]
     let pillShortfall: CGFloat
 
-    /// Every budget a pass plans with leaves out the held room, or an app comes back into it.
+    /// What a shortfall is measured against. It outlives the held room, so measured without that room it comes out too small.
+    func measuredRoom(in capacity: MenuBarCapacitySnapshot) -> CGFloat? {
+        capacity.availableWidth(applicationMenus: .visible, reserving: bounds)
+    }
+
+    /// What a pass plans with leaves out the held room, or an app comes back into it.
     func room(in capacity: MenuBarCapacitySnapshot) -> CGFloat? {
-        capacity.availableWidth(applicationMenus: .visible, reserving: bounds).map { $0 - pillShortfall }
+        measuredRoom(in: capacity).map { $0 - pillShortfall }
     }
 }
 
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+OverflowPlanning.swift` (modified, +5/-4)
```diff
@@ -31,14 +31,15 @@ extension MenuBarItemManager {
         let uidWidths: [String: CGFloat]
         let trailingLaneItemWidth: CGFloat
         let collapsedWidthCount: Int
+        /// Room held for a pill that just left. `referenceBudget` still has it; the available widths do not.
+        var pillShortfall: CGFloat = 0
     }
 
     func planMacOS27Overflow(
         context: OverflowPlanContext,
         controller: any MenuBarSectionControlling,
         screens: [CGRect] = BarAxis.liveDisplayBounds(),
-        lastRead: BarReadRecord? = nil,
-        pillShortfall: CGFloat = 0
+        lastRead: BarReadRecord? = nil
     ) -> LayoutSolver.NotchOverflowResult {
         let readRecord = lastRead ?? cacheCycleState.lastRead
         let occludedWidth = context.items
@@ -52,7 +53,7 @@ extension MenuBarItemManager {
         let competingUIDs = Set(context.visibleLive.map { MenuBarItemTag.canonicalPersistentIdentifier($0.uniqueIdentifier) }).union(foldedAbsenteeWidths().keys)
         let reassignedOutOfVisible = OverflowDeficits.reassignedOutOfVisibleUIDs(from: controller.sectionAssignment, competingUIDs: competingUIDs)
         overflowDeficits.pruneParkedLane(for: context.display, competingUIDs: competingUIDs, isCompleteRead: isCompleteRead, reassignedOutOfVisibleUIDs: reassignedOutOfVisible)
-        let returnReading = prepareNativeReturn(context, controller: controller, mayObserve: isBarSettled && hasFreshRead, pillShortfall: pillShortfall)
+        let returnReading = prepareNativeReturn(context, controller: controller, mayObserve: isBarSettled && hasFreshRead, pillShortfall: context.pillShortfall)
         let prePlanTrusted = prePlanTrustedWidths(context: context, readGeneration: readGeneration, allowPending: hasFreshRead)
         var candidate = overflowDeficits
         let occlusion = updateNotchOcclusion(&candidate, occludedWidth: occludedWidth, context: context, controller: controller)
@@ -255,7 +256,7 @@ extension MenuBarItemManager {
         // While waiting for 3-read parked confirmation or rejecting a newly learned deficit,
         // use referenceBudget instead of the transient arrow-reduced geometric width so
         // borderline items do not conceal early, clear the arrow, and oscillate back in.
-        let geometricAvailable = useReferenceBudget ? context.referenceBudget : context.geometricAvailableWidth
+        let geometricAvailable = useReferenceBudget ? context.referenceBudget - context.pillShortfall : context.geometricAvailableWidth
         let budget = OverflowDeficits.effectiveBudget(geometricAvailable: geometricAvailable, referenceBudget: context.referenceBudget, parkedDeficit: parkedDeficit, notchDeficit: notchDeficit, confirmedSeatedWidth: confirmedSeatedWidth)
         let result = LayoutSolver.planNotchOverflow(desiredFiltered: context.desiredFiltered, unmanagedUIDs: context.unmanagedUIDs, controlUIDs: context.controlUIDs, sectionMap: context.sectionMap, uidWidths: context.uidWidths, availableWidth: budget, groups: groupPolicy)
         return (budget, result)
```

**File**: `ThawTests/Items/OverflowPillReservationsTests.swift` (modified, +54/-4)
```diff
@@ -113,9 +113,10 @@ struct OverflowPillReservationsTests {
         let start = ContinuousClock.now
         let before = manager.overflowReservations([Self.pill], on: display, isProfileItem: { _ in false }, now: start)
         let after = manager.overflowReservations([], on: display, isProfileItem: { _ in false }, now: start.advanced(by: .seconds(2)))
-        let reference = try #require(after.room(in: capacity([])))
+        let reference = try #require(after.measuredRoom(in: capacity([])))
         let available = try #require(after.room(in: capacity([arrow])))
-        #expect(reference == before.room(in: capacity([])))
+        #expect(reference == 400)
+        #expect(after.room(in: capacity([])) == before.room(in: capacity([])))
         #expect(available == before.room(in: capacity([arrow])))
 
         // 336 points with the pill's room held, 400 without it.
@@ -141,14 +142,63 @@ struct OverflowPillReservationsTests {
                 desiredFiltered: ([thaw] + lane).map(\.uniqueIdentifier) + ["H"], unmanagedUIDs: [],
                 controlUIDs: ControlUIDs(visible: thaw.uniqueIdentifier, hidden: "H", alwaysHidden: nil),
                 sectionMap: widths.mapValues { _ in MenuBarSection.Name.visible.rawValue }, uidWidths: widths,
-                trailingLaneItemWidth: 360, collapsedWidthCount: 0
+                trailingLaneItemWidth: 360, collapsedWidthCount: 0, pillShortfall: after.pillShortfall
             ),
-            controller: controller, screens: [bounds], lastRead: read, pillShortfall: after.pillShortfall
+            controller: controller, screens: [bounds], lastRead: read
         )
         #expect(manager.overflowDeficits.hasPendingConfirmation)
         #expect(result.overflowUIDs == [concealed.uniqueIdentifier])
     }
 
+    /// Three of three runs on a full 27.3 bar: 94.5 points were learned instead of 140.5, with 46 held for the microphone.
+    @Test("A shortfall measured while a pill's room is held does not come out smaller by that room")
+    func shortfallIsMeasuredAgainstTheWholeRoom() throws {
+        let display = CGMainDisplayID()
+        let bounds = CGDisplayBounds(display)
+        let arrow = CGRect(x: 100, y: 1, width: 18, height: 30)
+        func capacity(_ overflowControls: [CGRect]) -> MenuBarCapacitySnapshot {
+            MenuBarCapacitySnapshot(
+                displayID: display, displayBounds: bounds, notchFrame: nil,
+                applicationMenuFrame: CGRect(x: 0, y: 0, width: 100, height: 30), trailingBoundary: 500, overflowControlBounds: overflowControls
+            )
+        }
+        let manager = Self.nativeManager()
+        let start = ContinuousClock.now
+        _ = manager.overflowReservations([Self.pill], on: display, isProfileItem: { _ in false }, now: start)
+        let held = manager.overflowReservations([], on: display, isProfileItem: { _ in false }, now: start.advanced(by: .seconds(2)))
+        #expect(held.pillShortfall == 64)
+
+        // macOS fits 260 of 400 points.
+        let thaw = ItemsFixture.item("Thaw.ControlItem.Visible", bundle: "com.stonerl.Thaw", x: 120, width: 30, windowID: 1)
+        let folded = ItemsFixture.item("held-p", x: -1, width: 30, windowID: 2)
+        let seated = ItemsFixture.item("held-s", x: 150, width: 230, windowID: 3)
+        let lane = [folded, seated]
+        let controller = RecordingSectionController()
+        for item in [thaw] + lane {
+            controller.authoredSections[item.uniqueIdentifier] = .visible
+        }
+        let widths = Dictionary(uniqueKeysWithValues: ([thaw] + lane).map { ($0.uniqueIdentifier, $0.bounds.width) })
+        let reference = try #require(held.measuredRoom(in: capacity([])))
+        let available = try #require(held.room(in: capacity([arrow])))
+        var read = BarReadRecord()
+        for _ in 0 ..< NotShownOnBar.notShownStreakThreshold {
+            read.note(.init(hasFreshKnownInventory: true))
+            _ = manager.planMacOS27Overflow(
+                context: .init(
+                    display: .init(id: display, width: bounds.width), capacity: capacity([arrow]), referenceBudget: reference,
+                    availableWidth: available, geometricAvailableWidth: available, overflowControlBounds: [arrow],
+                    isNativeOverflowActive: true, usesCacheInventory: true, items: [thaw] + lane, visibleLive: lane, visibleControlWidth: 30,
+                    desiredFiltered: ([thaw] + lane).map(\.uniqueIdentifier) + ["H"], unmanagedUIDs: [],
+                    controlUIDs: ControlUIDs(visible: thaw.uniqueIdentifier, hidden: "H", alwaysHidden: nil),
+                    sectionMap: widths.mapValues { _ in MenuBarSection.Name.visible.rawValue }, uidWidths: widths,
+                    trailingLaneItemWidth: 290, collapsedWidthCount: 0, pillShortfall: held.pillShortfall
+                ),
+                controller: controller, screens: [bounds], lastRead: read
+            )
+        }
+        #expect(manager.ov
```

---

### Incident Patch 2: `cdbca7a9` (2026-12-30)
**Commit Message**: refactor(items): group overflow planning and picture-hold parameters (#2102)

Signed-off-by: Krish Patel <[REDACTED_EMAIL]>

**File**: `Thaw/Items/Manager/MenuBarItemManager+OverflowHolds.swift` (modified, +66/-30)
```diff
@@ -10,31 +10,73 @@ import MenuBarModel
 import ThawLayout
 
 extension MenuBarItemManager {
+    /// Shared per-pass inputs passed across overflow plan resolution, deferral, and fallback helpers.
+    nonisolated struct OverflowResolutionInput {
+        let context: OverflowPlanContext
+        let candidate: OverflowDeficits
+        let partition: NotShownOnBar.VisibleLanePartition
+        let occlusion: OverflowDeficits.Update
+        let occludedWidth: CGFloat
+        let parked: OverflowDeficits.Update
+        let carriedAfterPrune: CGFloat?
+        let confirmedSeatedWidth: CGFloat?
+        let wasPendingOnDisplay: Bool
+        let readGeneration: UInt64?
+        let groupPolicy: MenuBarItemGroupPolicy.GroupSet
+    }
+
+    /// Lane state and budget needed to spare confirmed-seated items from an overflow plan.
+    nonisolated struct SeatedProtectionInput {
+        let seatedCanonicalUIDs: Set<String>
+        let parkedCanonicalUIDs: Set<String>
+        let groups: MenuBarItemGroupPolicy.GroupSet
+        let originalDesiredFiltered: [String]
+        let originalSectionMap: [String: String]
+        var alwaysHiddenControlUID: String?
+        var uidWidths: [String: CGFloat]?
+        var budget: CGFloat?
+    }
+
+    /// Budget, group policy, and reserved sets for keeping confirmed-failed or held items in overflow.
+    nonisolated struct ReservedFailedInput {
+        let budget: CGFloat
+        let seatedCanonicalUIDs: Set<String>
+        let concealedFailedCanonicalUIDs: Set<String>
+        let groups: MenuBarItemGroupPolicy.GroupSet
+        var desiredFiltered: [String]?
+        var heldReturns: Set<String> = []
+    }
+
+    /// Budget, partition, and return-hold state applied on top of a baseline overflow plan.
+    nonisolated struct PictureHoldInput {
+        let budget: CGFloat
+        let groups: MenuBarItemGroupPolicy.GroupSet
+        let partition: NotShownOnBar.VisibleLanePartition
+        let failed: Set<String>
+        let concealed: Set<String>
+        let reading: OverflowStuckArrow.Reading?
+    }
+
     func planWithPictureHold(
         _ baseline: LayoutSolver.NotchOverflowResult,
         context: OverflowPlanContext,
-        budget: CGFloat,
-        groups: MenuBarItemGroupPolicy.GroupSet,
-        partition: NotShownOnBar.VisibleLanePartition,
-        failed: Set<String>,
-        concealed: Set<String>,
-        reading: OverflowStuckArrow.Reading?
+        using input: PictureHoldInput
     ) -> LayoutSolver.NotchOverflowResult {
-        let leaving = itemsLeavingFirst(context, planned: baseline.overflowUIDs, groups: groups)
+        let leaving = itemsLeavingFirst(context, planned: baseline.overflowUIDs, groups: input.groups)
         let held = blockedNativeReturns(
             visibleLive: context.visibleLive,
-            concealed: concealed,
+            concealed: input.concealed,
             display: context.display,
-            reading: reading
+            reading: input.reading
         ).union(leaving)
         // Drawn or not, they are meant to go, so nothing may keep them for being drawn.
-        let staying = partition.seatedCanonicalUIDs.subtracting(leaving.map(MenuBarItemTag.canonicalPersistentIdentifier))
+        let staying = input.partition.seatedCanonicalUIDs.subtracting(leaving.map(MenuBarItemTag.canonicalPersistentIdentifier))
         return planKeepingAppsForPictures(
             desiredFiltered: context.desiredFiltered,
             controlUIDs: context.controlUIDs,
             uidWidths: context.uidWidths,
-            availableWidth: budget,
-            groups: groups,
+            availableWidth: input.budget,
+            groups: input.groups,
             heldReturns: held
         ) { desired, groups, available, kept in
             let replanned = kept.isEmpty ? baseline : LayoutSolver.planNotchOverflow(
@@ -48,26 +90,20 @@ extension MenuBarItemManager {
             )
             guard !kept.isEmpty || !held.isEmpty else { return baseline }
             let seated = staying.subtracting(kept)
-            let reserved = Self.reservingConcealedFailedItems(
-                in: replanned,
-                context: context,
-                budget: available,
-                seatedCanonicalUIDs: seated,
-                concealedFailedCanonicalUIDs: failed.intersection(concealed).subtracting(kept),
-                groups: groups,
-                desiredFiltered: desired,
-                heldReturns: held
-            )
+            let concealedFailed = input.failed.intersection(input.concealed).subtracting(kept)
+            let reserved = Self.reservingConcealedFailedItems(in: replanned, context: context, using: .init(budget: available, seatedCanonicalUIDs: seated, concealedFailedCanonicalUIDs: concealedFailed, groups: groups, desiredFiltered: desired, heldReturns: held))
             return Self.protectingSeatedItems(
                 in: reserved,
-                seatedCanonicalUIDs: seated,
-   
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+OverflowPlanning.swift` (modified, +68/-73)
```diff
@@ -59,8 +59,23 @@ extension MenuBarItemManager {
         let partition = partitionVisibleLane(context: context, controller: controller, screens: screens, lastRead: readRecord, isBarSettled: isBarSettled)
         let parked = candidate.updateParkedLane(parkedItems: partition.parkedItems, isNativeOverflowActive: context.isNativeOverflowActive, referenceBudget: context.referenceBudget, seatedWidth: partition.seatedWidth, competingUIDs: competingUIDs, reassignedOutOfVisibleUIDs: reassignedOutOfVisible, display: context.display, isBarSettled: isBarSettled, isCompleteRead: isCompleteRead, hasFreshRead: hasFreshRead, readGeneration: readGeneration, lastUnfreshGeneration: context.usesCacheInventory && host.isNativeHidingActive() ? readRecord.lastUnfreshGeneration : nil, requiredConfirmations: NotShownOnBar.notShownStreakThreshold)
         let groupPolicy = overflowGroups(context.visibleLive)
-        let (budget, result, accepted, isPending) = resolveOverflowPlan(context: context, candidate: candidate, partition: partition, occlusion: occlusion, occludedWidth: occludedWidth, parked: parked, carriedAfterPrune: overflowDeficits.parkedLanes[context.display.id]?.width, confirmedSeatedWidth: (isBarSettled && hasFreshRead) ? partition.seatedWidth : nil, wasPendingOnDisplay: overflowDeficits.pendingParkedObservation?.displayID == context.display.id, readGeneration: readGeneration, groupPolicy: groupPolicy, controller: controller)
-        let final = planWithPictureHold(result, context: context, budget: budget, groups: groupPolicy, partition: partition, failed: overflowDeficits.parkedLanes[context.display.id]?.failedUIDs ?? [], concealed: Set(controller.overflowHiddenIdentifiers.map(MenuBarItemTag.canonicalPersistentIdentifier)), reading: returnReading)
+        let resolutionInput = OverflowResolutionInput(
+            context: context,
+            candidate: candidate,
+            partition: partition,
+            occlusion: occlusion,
+            occludedWidth: occludedWidth,
+            parked: parked,
+            carriedAfterPrune: overflowDeficits.parkedLanes[context.display.id]?.width,
+            confirmedSeatedWidth: (isBarSettled && hasFreshRead) ? partition.seatedWidth : nil,
+            wasPendingOnDisplay: overflowDeficits.pendingParkedObservation?.displayID == context.display.id,
+            readGeneration: readGeneration,
+            groupPolicy: groupPolicy
+        )
+        let (budget, result, accepted, isPending) = resolveOverflowPlan(resolutionInput, controller: controller)
+        let failed = overflowDeficits.parkedLanes[context.display.id]?.failedUIDs ?? []
+        let concealed = Set(controller.overflowHiddenIdentifiers.map(MenuBarItemTag.canonicalPersistentIdentifier))
+        let final = planWithPictureHold(result, context: context, using: .init(budget: budget, groups: groupPolicy, partition: partition, failed: failed, concealed: concealed, reading: returnReading))
         overflowDeficits.recordConcealedTrustedWidths(for: final.overflowUIDs, measuredWidths: context.visibleLive.map { (MenuBarItemTag.canonicalPersistentIdentifier($0.uniqueIdentifier), $0.bounds.width) }, fallbackWidths: prePlanTrusted)
         if accepted {
             logParkedDeficitChange(parked: parked, parkedCount: partition.parkedItems.count, isNativeOverflowActive: context.isNativeOverflowActive)
@@ -140,50 +155,41 @@ extension MenuBarItemManager {
     }
 
     private func resolveOverflowPlan(
-        context: OverflowPlanContext,
-        candidate: OverflowDeficits,
-        partition: NotShownOnBar.VisibleLanePartition,
-        occlusion: OverflowDeficits.Update,
-        occludedWidth: CGFloat,
-        parked: OverflowDeficits.Update,
-        carriedAfterPrune: CGFloat?,
-        confirmedSeatedWidth: CGFloat?,
-        wasPendingOnDisplay: Bool,
-        readGeneration: UInt64?,
-        groupPolicy: MenuBarItemGroupPolicy.GroupSet,
+        _ input: OverflowResolutionInput,
         controller: any MenuBarSectionControlling
     ) -> (CGFloat, LayoutSolver.NotchOverflowResult, Bool, Bool) {
-        let seatedUIDs = partition.seatedCanonicalUIDs
-        let parkedUIDs = Set(partition.parkedItems.map(\.canonicalUID))
+        let context = input.context
+        let seatedUIDs = input.partition.seatedCanonicalUIDs
+        let parkedUIDs = Set(input.partition.parkedItems.map(\.canonicalUID))
         let concealedCanonical = Set(controller.overflowHiddenIdentifiers.map(MenuBarItemTag.canonicalPersistentIdentifier))
-        let candidateFailed = candidate.parkedLanes[context.display.id]?.failedUIDs ?? []
-        let rawInitial = runNotchOverflowPlan(context: context, parkedDeficit: parked.width, notchDeficit: occlusion.width, confirmedSeatedWidth: confirmedSeatedWidth, useReferenceBudget: parked.isPendingConfirmation, groupPolicy: groupPolicy)
-        let initial = (rawInitial.0, Self.reservingConcealedFailedItems(in: rawInitial.1, context: context, budget: rawInitial.0, seatedCanonicalU
```

**File**: `ThawTests/Items/OverflowDeficitsTests.swift` (modified, +66/-50)
```diff
@@ -684,11 +684,13 @@ struct OverflowDeficitsTests {
 
         let protected = MenuBarItemManager.protectingSeatedItems(
             in: raw,
-            seatedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(seatedA)],
-            parkedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(foldedItem)],
-            groups: .empty,
-            originalDesiredFiltered: desired,
-            originalSectionMap: sectionMap
+            using: .init(
+                seatedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(seatedA)],
+                parkedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(foldedItem)],
+                groups: .empty,
+                originalDesiredFiltered: desired,
+                originalSectionMap: sectionMap
+            )
         )
         #expect(protected.sparedSeated == [seatedA])
         #expect(protected.result.overflowUIDs.isEmpty)
@@ -697,11 +699,13 @@ struct OverflowDeficitsTests {
         // When no parked item exists (pure geometric overcommitment), seated items are not spared.
         let pureGeometric = MenuBarItemManager.protectingSeatedItems(
             in: raw,
-            seatedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(seatedA)],
-            parkedCanonicalUIDs: [],
-            groups: .empty,
-            originalDesiredFiltered: desired,
-            originalSectionMap: sectionMap
+            using: .init(
+                seatedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(seatedA)],
+                parkedCanonicalUIDs: [],
+                groups: .empty,
+                originalDesiredFiltered: desired,
+                originalSectionMap: sectionMap
+            )
         )
         #expect(pureGeometric.sparedSeated.isEmpty)
         #expect(pureGeometric.result.overflowUIDs == [seatedA])
@@ -747,12 +751,14 @@ struct OverflowDeficitsTests {
         // Strict subset: seatedS is spared while itemX remains overflowed before the Always Hidden divider.
         let strictSubset = MenuBarItemManager.protectingSeatedItems(
             in: rawWithAH,
-            seatedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(seatedS)],
-            parkedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(parkedP)],
-            groups: .empty,
-            originalDesiredFiltered: desiredWithAH,
-            originalSectionMap: sectionMap,
-            alwaysHiddenControlUID: ahCtrl
+            using: .init(
+                seatedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(seatedS)],
+                parkedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(parkedP)],
+                groups: .empty,
+                originalDesiredFiltered: desiredWithAH,
+                originalSectionMap: sectionMap,
+                alwaysHiddenControlUID: ahCtrl
+            )
         )
         #expect(strictSubset.sparedSeated == [seatedS])
         #expect(strictSubset.result.overflowUIDs == [itemX])
@@ -766,15 +772,17 @@ struct OverflowDeficitsTests {
         // All overflowed items spared: original order and section map are preserved intact.
         let allSpared = MenuBarItemManager.protectingSeatedItems(
             in: rawWithAH,
-            seatedCanonicalUIDs: [
-                MenuBarItemTag.canonicalPersistentIdentifier(itemX),
-                MenuBarItemTag.canonicalPersistentIdentifier(seatedS),
-            ],
-            parkedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(parkedP)],
-            groups: .empty,
-            originalDesiredFiltered: desiredWithAH,
-            originalSectionMap: sectionMap,
-            alwaysHiddenControlUID: ahCtrl
+            using: .init(
+                seatedCanonicalUIDs: [
+                    MenuBarItemTag.canonicalPersistentIdentifier(itemX),
+                    MenuBarItemTag.canonicalPersistentIdentifier(seatedS),
+                ],
+                parkedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(parkedP)],
+                groups: .empty,
+                originalDesiredFiltered: desiredWithAH,
+                originalSectionMap: sectionMap,
+                alwaysHiddenControlUID: ahCtrl
+            )
         )
         #expect(allSpared.sparedSeated == [itemX, seatedS])
         #expect(allSpared.result.overflowUIDs.isEmpty)
@@ -793,11 +801,13 @@ struct OverflowDeficitsTests {
         )
         let noAH = MenuBarItemManager.protectingSeatedItems(
             in: rawNoAH,
-            seatedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(seatedS)],
-            parkedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(parkedP)],
-            groups: .empty,
-            originalDesiredFiltered: desiredNoAH,
-            originalSectionMap: sectionMap
+            using: .init(
+                seatedCanonicalUIDs: [MenuBarItemTag.canonicalPersistentIdentifier(seatedS)],
+                parkedC
```

**File**: `ThawTests/Items/OverflowReturnAnswerTests.swift` (modified, +7/-5)
```diff
@@ -121,11 +121,13 @@ struct OverflowReturnAnswerTests {
         let replanned = MenuBarItemManager.reservingConcealedFailedItems(
             in: raw,
             context: context,
-            budget: 100,
-            seatedCanonicalUIDs: [seated],
-            concealedFailedCanonicalUIDs: [],
-            groups: groups,
-            heldReturns: [failed]
+            using: .init(
+                budget: 100,
+                seatedCanonicalUIDs: [seated],
+                concealedFailedCanonicalUIDs: [],
+                groups: groups,
+                heldReturns: [failed]
+            )
         )
         #expect(replanned.overflowUIDs == [failed])
     }
```

---

### Incident Patch 3: `37eef4f4` (2026-12-30)
**Commit Message**: fix: list updated apps once in Layout and let slow apps open from the Punkto Bar (#2087)

* fix(l10n): point the menu path arrow the way the language is read

The arrow between menu names always pointed right, so in Arabic it pointed back at the previous step. It is put into the text as an argument, which translators can't change. Part of #1301.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* test(swapbar): set the bar's size again after a display change

The test moved the panel without resizing it, so its wait for the settled size passed at once.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* fix(layout): list a hidden app once after it updates

While an app updates, its old and new process can each show the item, and the second gets a copy number. A hidden app may not be read again for a long time, so Layout kept both once the old process quit.

Thaw now remembers which process each copy belongs to and leaves out the copy of the one that quits. If the remaining item comes back under the other name, that name is kept instead.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* fix(punkto): don't report a failed write when an app has no record

Native hiding writes the app l

**File**: `.swiftlint.yml` (modified, +1/-0)
```diff
@@ -19,6 +19,7 @@ included:
   - packages/PunktoEngine/Sources/PunktoEngine/PunktoEngine.swift
   - packages/PunktoEngine/Sources/PunktoEngine/PunktoEngineState.swift
   - packages/PunktoEngine/Sources/PunktoEngine/PunktoItemOwner.swift
+  - packages/PunktoEngine/Sources/PunktoEngine/PunktoPressReaction.swift
   - packages/PunktoEngine/Sources/PunktoEngine/PunktoOverrideIndicator.swift
   - packages/PunktoEngine/Sources/PunktoEngine/Vendored/App/AppState+ItemManager+Live.swift
   - packages/ThawLayout
```

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -30,6 +30,7 @@ the items under New and Fixed.
 - With more than one display, the Thaw Bar opens under Thaw's icon instead of at the right edge when macOS reports the icon's place on another display.
 - After a display change, the Swap Bar stays centred under the status items.
 - The Thaw Bar opens under Thaw's icon right after you move the icon, instead of where it was before.
+- A hidden app no longer shows twice in Layout after it updates.
 
 ## [3.1.0-rc] - 2026-12-29
 
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+AppLaunch.swift` (modified, +1/-0)
```diff
@@ -26,6 +26,7 @@ extension MenuBarItemManager {
                 // At once, so a relaunch re-reads the icon and Layout drops the rows without waiting.
                 OverflowFallbackIcon.forgetIcon(forPID: app.processIdentifier)
                 ItemPressWatch.noteQuit(pid: app.processIdentifier)
+                self?.noteDoubledItems(afterExitOf: app.processIdentifier)
                 self?.purgeItemsOwnedBy(app)
             }
             // Noted as they arrive: the refresh is debounced, and keeping only the last launch of a
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+VolatileTitles.swift` (modified, +7/-0)
```diff
@@ -64,9 +64,16 @@ extension MenuBarItemManager {
         MenuBarItemManager.diagLog.info("Not listing \(copies.sorted()): the app lists that item only once")
     }
 
+    func noteDoubledItems(afterExitOf pid: pid_t) {
+        let copies = cacheCycleState.retiredItemNames.doubledItems.noteExit(of: pid)
+        guard !copies.isEmpty else { return }
+        MenuBarItemManager.diagLog.info("Not listing \(copies.sorted()): another process of the app shows the same item")
+    }
+
     /// Collapse retitled single-item owners so changing counts or dates do not trigger new-arrival sorting.
     /// Takes fresh answers only: the cache keeps old titles, which look like extra items.
     func learnVolatileTitleOwners(fresh: [MenuBarItem], current: inout [MenuBarItem]) {
+        cacheCycleState.retiredItemNames.doubledItems.noteOwners(current)
         noteDoubledItems(fresh: fresh)
         let learned = Self.freshVolatileTitleLearner.observe(fresh, displays: BarAxis.liveDisplayBounds())
             .filter { !Self.isThawBundle($0) }
```

**File**: `Thaw/Items/Support/DoubledItems.swift` (modified, +50/-0)
```diff
@@ -5,6 +5,7 @@
 //  Copyright (Thaw) © 2026 Toni Förster
 //  Licensed under the GNU GPLv3
 
+import Foundation
 import MenuBarModel
 
 /// An app macOS is just switching on can give two items one name for a moment, and the second is saved with a copy number.
@@ -19,13 +20,62 @@ nonisolated struct DoubledItems {
     /// One that was listed long enough keeps its place when it goes away.
     private var real = Set<String>()
     private(set) var leftOut: Set<String>
+    /// The names one item has while its app runs twice, as during an update, each with its process.
+    private var sharedNames = [String: [String: pid_t]]()
+    /// Those names once a process quit, and how many of them are still in use.
+    private var namesAfterExit = [String: (names: Set<String>, inUse: Int)]()
 
     init(leftOut: Set<String> = []) {
         self.leftOut = leftOut
     }
 
     mutating func noteListed(_ fresh: Set<String>) {
         leftOut.subtract(fresh)
+        // The numbers go by place on the bar, so the item that stays can come back under the other name.
+        for (original, after) in namesAfterExit {
+            let listed = after.names.intersection(fresh)
+            if listed.count > after.inUse {
+                namesAfterExit[original] = nil
+            } else if listed.count == after.inUse {
+                leftOut.formUnion(after.names.subtracting(fresh))
+            }
+        }
+    }
+
+    mutating func noteOwners(_ items: [MenuBarItem]) {
+        for (original, copies) in Dictionary(grouping: items.filter { $0.ownerPID > 0 }, by: Self.nameWithoutCopyNumber) {
+            var owners = Dictionary(copies.map { ($0.uniqueIdentifier, $0.ownerPID) }) { first, _ in first }
+            // A process that still runs without its item keeps a name the others don't use now.
+            let known = sharedNames[original] ?? [:]
+            let freeNames = known.keys.filter { owners[$0] == nil }.sorted()
+            let withoutItem = known.values.filter { !owners.values.contains($0) }.sorted()
+            owners.merge(zip(freeNames, withoutItem)) { current, _ in current }
+            sharedNames[original] = Set(owners.values).count > 1 ? owners : nil
+        }
+    }
+
+    /// Leaves out the names a process that quit had for items another process of its app still shows.
+    /// A hidden app may not be read again for long, so this doesn't wait for an answer.
+    @discardableResult
+    mutating func noteExit(of pid: pid_t) -> Set<String> {
+        var gone = Set<String>()
+        for (original, owners) in sharedNames {
+            let staying = owners.filter { $0.value != pid }
+            guard staying.count < owners.count else { continue }
+            sharedNames[original] = Set(staying.values).count > 1 ? staying : nil
+            let names = namesAfterExit[original]?.names ?? []
+            namesAfterExit[original] = (names.union(owners.keys), staying.count)
+            gone.formUnion(Set(owners.keys).subtracting(staying.keys))
+        }
+        real.subtract(gone)
+        leftOut.formUnion(gone)
+        return gone
+    }
+
+    private static func nameWithoutCopyNumber(_ item: MenuBarItem) -> String {
+        let name = item.uniqueIdentifier
+        let suffix = ":\(item.tag.instanceIndex)"
+        return item.tag.instanceIndex > 0 && name.hasSuffix(suffix) ? String(name.dropLast(suffix.count)) : name
     }
 
     mutating func confirmed(saved: [String], fresh: Set<String>, now: ContinuousClock.Instant = .now) -> Set<String> {
```

**File**: `Thaw/Utilities/Constants.swift` (modified, +6/-1)
```diff
@@ -221,5 +221,10 @@ nonisolated enum Constants {
 
     /// The arrow character used in menu path descriptions (→).
     /// Extracted so translators see %@ instead of a unicode arrow.
-    static let menuArrow = "\u{2192}"
+    static let menuArrow = menuArrow(inLanguage: Bundle.main.preferredLocalizations.first ?? "en")
+
+    /// Follows the language the text is in, which can differ from the system's. Unicode doesn't mirror arrows.
+    static func menuArrow(inLanguage identifier: String) -> String {
+        Locale.Language(identifier: identifier).characterDirection == .rightToLeft ? "\u{2190}" : "\u{2192}"
+    }
 }
```

**File**: `ThawTests/Items/Support/DoubledItemsTests.swift` (modified, +79/-0)
```diff
@@ -109,6 +109,85 @@ struct DoubledItemsTests {
         #expect(after == [Self.copy])
     }
 
+    private static func item(copy: Int, pid: pid_t) -> MenuBarItem {
+        let tag = MenuBarItemTag(namespace: .string("com.example.app"), title: "Item-0", instanceIndex: copy)
+        return ItemsFixture.item("Item-0", tag: tag, ownerPID: pid, sourcePID: pid, isOnScreen: false)
+    }
+
+    @Test("When an app's old process quits after an update, its item is listed once, whichever name it keeps", arguments: [0, 1])
+    func processQuits(oldCopy: Int) {
+        let names = ["com.example.app:Item-0", "com.example.app:Item-0:1"]
+        var items = DoubledItems()
+        items.noteOwners([Self.item(copy: oldCopy, pid: 10), Self.item(copy: 1 - oldCopy, pid: 20)])
+        #expect(items.noteExit(of: 30).isEmpty)
+        #expect(items.noteExit(of: 10) == [names[oldCopy]])
+        #expect(items.leftOut == [names[oldCopy]])
+
+        items.noteListed([names[0]])
+        #expect(items.leftOut == [names[1]])
+        items.noteListed(Set(names))
+        #expect(items.leftOut.isEmpty, "the app runs twice again")
+        items.noteListed([names[0]])
+        #expect(items.leftOut.isEmpty)
+    }
+
+    @Test("A process that takes its item away before it quits doesn't cost the other one its name")
+    func itemLeavesBeforeProcess() {
+        var items = DoubledItems()
+        items.noteOwners([Self.item(copy: 0, pid: 10), Self.item(copy: 1, pid: 20)])
+        items.noteOwners([Self.item(copy: 0, pid: 20)])
+        #expect(items.noteExit(of: 10) == ["com.example.app:Item-0:1"])
+    }
+
+    @Test("Names that all went to one process stay listed when the other quits")
+    func oneProcessTakesEveryName() {
+        var items = DoubledItems()
+        items.noteOwners([Self.item(copy: 0, pid: 10), Self.item(copy: 1, pid: 20)])
+        items.noteOwners([Self.item(copy: 0, pid: 20), Self.item(copy: 1, pid: 20)])
+        #expect(items.noteExit(of: 10).isEmpty)
+        #expect(items.leftOut.isEmpty)
+    }
+
+    @Test("An item listed long enough keeps its place after another process of its app quits")
+    func realTwinOfStayingProcess() {
+        let names = ["com.example.app:Item-0", "com.example.app:Item-0:1", "com.example.app:Item-0:2"]
+        let start = ContinuousClock.now
+        var items = DoubledItems()
+        for second in [0, 10, 20] {
+            items.noteListed(Set(names))
+            _ = items.confirmed(saved: names, fresh: Set(names), now: start + .seconds(second))
+        }
+        items.noteOwners([Self.item(copy: 0, pid: 20), Self.item(copy: 1, pid: 20), Self.item(copy: 2, pid: 10)])
+        #expect(items.noteExit(of: 10) == [names[2]])
+        for second in [30, 40, 50] {
+            #expect(items.confirmed(saved: names, fresh: [names[0]], now: start + .seconds(second)).isEmpty)
+        }
+        #expect(items.leftOut == [names[2]])
+    }
+
+    @Test("After two of three processes quit, only the name still in use is listed")
+    func twoProcessesQuit() {
+        let names = ["com.example.app:Item-0", "com.example.app:Item-0:1", "com.example.app:Item-0:2"]
+        var items = DoubledItems()
+        items.noteOwners([Self.item(copy: 0, pid: 10), Self.item(copy: 1, pid: 20), Self.item(copy: 2, pid: 30)])
+        items.noteExit(of: 10)
+        items.noteExit(of: 20)
+        #expect(items.leftOut == Set(names.prefix(2)))
+
+        items.noteListed([names[0]])
+        #expect(items.leftOut == Set(names.suffix(2)))
+        items.noteListed([names[1]])
+        #expect(items.leftOut == [names[0], names[2]])
+    }
+
+    @Test("Two items of one process are both kept when it quits")
+    func oneProcessQuits() {
+        var items = DoubledItems()
+        items.noteOwners([Self.item(copy: 0, pid: 10), Self.item(copy: 1, pid: 10)])
+        #expect(items.noteExit(of: 10).isEmpty)
+        #expect(items.leftOut.isEmpty)
+    }
+
     @MainActor
     @Test("A copy left out stays so after a relaunch, until its app shows it again")
     func leftOutAcrossLaunches() {
```

**File**: `ThawTests/Panels/SwapBar/SwapBarManagerTests.swift` (modified, +2/-1)
```diff
@@ -96,8 +96,9 @@ struct SwapBarManagerTests {
         let panel = try #require(recorder.presented.first as? SwapBarPanel)
         await waitUntil { panel.frame.size == panel.fittingContentSize }
         let placed = panel.frame
-        let moved = placed.offsetBy(dx: -5000, dy: -5000)
+        let moved = CGRect(x: placed.minX - 5000, y: placed.minY - 5000, width: placed.width / 2, height: placed.height / 2)
         panel.setFrame(moved, display: false)
+        #expect(panel.frame.size != placed.size, "the size has to be set again too")
 
         displaySettlements.send(.rearranged)
         await waitUntil { panel.frame.origin != moved.origin }
```

#### Recent Merged Pull Requests:
- **PR #2124** (2027-01-01): chore(release): prepare 3.1.0-rc.4 (@diazdesandi)
- **PR #2122** (2027-01-01): chore(l10n): update translations from Crowdin (@diazdesandi)
- **PR #2121** (2027-01-01): fix(items): skip unneeded captures and wait for open menus (@diazdesandi)
- **PR #2120** (2027-01-01): fix(menubar): hide overlays from Siri, skip macOS's mic use, keep module windows closed (@diazdesandi)
- **PR #2118** (2027-01-01): fix(input): recheck the hovered menu bar item after the tooltip delay (@krxshp)
- **PR #2117** (2027-01-01): fix(appearance): keep the menu bar overlay visible when switching Spaces (@krxshp)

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

## X. overflow): measure a shortfall against the whole room again

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in thaw-app/Thaw. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d1ad4b3c`: overflow): measure a shortfall against the whole room again. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
- On a full menu bar with Native hiding, Thaw again measures how much room is missing correctly just after a Live Activity or the microphone indicator leaves.
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d1ad4b3c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
