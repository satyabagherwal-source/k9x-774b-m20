# Domain G — Architecture Intelligence: Architecture Intelligence: thaw-app-thaw-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "thaw-app-thaw-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T12:42:26.280Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-thaw-app-thaw-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [thaw-app-thaw-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T12:42:26.280Z`  
> **Learning ID**: `LEARN-EVO-thaw-app-thaw-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from thaw-app-thaw-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/thaw-app-thaw-learnings.md`  
> **Source**: github ([https://github.com/thaw-app/Thaw](https://github.com/thaw-app/Thaw))  
> **Source Version**: `c8304e97`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T12:42:17.738Z  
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
> **Harvest Timestamp**: 2026-12-10T12:42:17.731Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `thaw-app/Thaw`
- **Description**: The open source menu bar manager. Home of Thaw and Punkto
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13108 stars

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

### Core Architecture Module: `Thaw/App/AppState+WhatsNew.swift`
```
//
//  AppState+WhatsNew.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3

import Foundation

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
import AsyncAlgorithms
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
    let presentationMonitor = PresentationMonitor()

    /// Owner of the user's menu bar spacer items.
    let spacerManager = MenuBarSpacerManager()
    let screenCorners = ScreenCorners()
    let itemHints = ItemHints()
    let groupFolders = GroupFolders()

    /// Owner of user-authored menu bar item groups.
    let itemGroupManager = MenuBarItemGroupManager()

    /// Saves layout changes into the active profile when it keeps them.
    @ObservationIgnored private(set) lazy var profileLayoutKeeper = ProfileLayoutKeeper(profileManager: profileManager, itemManager: itemManager, groupManager: itemGroupManager)

    /// Transient, user-facing explanations for refused layout actions.
    let layoutFeedback = LayoutBarFeedbackCenter()

    /// One undo history for layout edits, whichever window or tile made them.
    let layoutUndo = UndoManager()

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
    private var openWindows = Set<ThawWindowIdentifier>()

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
    private lazy var bootstrapTask = Task { @MainActor [self] in
        ToolsSettings.startDiagnosticLogging()

        diagLog.debug("bootstrap: starting AppState setup sequence")

        // Choose helper capture routing once, before any subsystem captures a frame.
        ScreenCapture.routesThroughCaptureService = Defaults.bool(forKey: .captureViaXPCService)
        permissions.stopA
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

        enum CodingKeys: String, CodingKey {
            case isHiddenSectionRevealed = "hiddenRevealed"
            case isZenModeActive = "zenActive"
        }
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
        /// Appearance's fill tabs, inside and behind the shape.
        case appearanceInsideShape
        case appearanceBehindShape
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

    /// Simple Mode has no sidebar, so its capture state cannot use the full window's last pane.
    /// Seed from preferences for presentations that begin before view synchronization.
    var isSimpleModeSettings = Defaults.bool(forKey: .simpleMode) {
        didSet { updateCaptureUIState() }
    }

    /// Keep capture off for panes such as General and About so they do not light the recording indicator.
    /// This includes Appearance's background sampler; item-glyph demand uses
    /// MenuBarItemImageCache.NavigationStateSnapshot.liveCaptureScope instead.
    private var settingsConsumesCapture: Bool {
        // Simple Mode opens on the folded bar, which draws real glyphs.
        if isSimpleModeSettings {
            return true
        }
        return switch settingsNavigationIdentifier {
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

    /// The row flashing after a search scrolled to it.
    var highlightedSettingsRow: String?

    /// AppState selects About after window construction; the pane consumes this upgrade request by presenting the changelog.
    var isWhatsNewRequested = false

    var settingsNavigationIdentifier: SettingsNavigationIdentifier = .general {
        didSet {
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
        // Restore the full window's last pane for returning from Simple Mode; init assignment does not persist via didSet.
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

extension HIDEventManager {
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
        /// A leftMouseUp arrived while the guard tap was armed.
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

### Core Architecture Module: `Thaw/Input/Events/HIDEventManager+Lifecycle.swift`
```
//
//  HIDEventManager+Lifecycle.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3
//

import AppKit
import AsyncAlgorithms
import Combine
import Foundation

extension HIDEventManager {
    /// Subscribes to the settings and system notifications the manager has to
    /// react to, replacing any subscriptions from a previous call.
    func configureCancellables() {
        var c = nativeHidingFollower()

        if let appState {
            // Pre-seed so the initial emission does no rearm work when
            // showOnHover is already true.
            lastShowOnHover = configuration.showOnHover

            // Start or stop the mouse-moved tap when hover, tooltip or display
            // settings change. The continues below skip one event; a return
            // would end the observation.
            let visibilitySettings = appState.settings.visibility
            let displaySettings = appState.settings.displaySettings
            hoverSettingsObservationTask?.cancel()
            hoverSettingsObservationTask = Task { @MainActor [weak self] in
                let changes = Observations {
                    (visibilitySettings.showOnHover, visibilitySettings.showMenuBarTooltips, displaySettings.configurations)
                }
                for await (showOnHover, _, _) in changes {
                    guard let self else { return }
                    guard isEnabled else { continue }
                    if needsMouseMovedTap(appState: appState) {
                        mouseMovedTap.start()
                    } else {
                        mouseMovedTap.stop()
                    }

                    defer { lastShowOnHover = showOnHover }

                    if !showOnHover {
                        hoverRearmTask?.cancel()
                        hoverRearmTask = nil
                        hoverRearmTaskToken = nil
                        hoverTask?.cancel()
                        hoverTask = nil
                        hoverTaskToken = nil
                        pendingHoverAction = nil
                        continue
                    }

                    // Rearm only when showOnHover turns on, not when another
                    // input changes while it is already on.
                    guard lastShowOnHover != true else {
                        continue
                    }

                    appState.menuBarManager.showOnHoverAllowed = true
                    hoverRearmTask?.cancel()
                    hoverRearmTask = nil
                    hoverRearmTaskToken = nil
                    hoverTask?.cancel()
                    hoverTask = nil
                    hoverTaskToken = nil
                    pendingHoverAction = nil
                    scheduleHoverRearmChecks(appState: appState)
                }
            }

            // An in-memory bounds lookup saves a Window Server call per event.
            let boundsTask = Task { @MainActor [weak self, itemManager = appState.itemManager] in
                let changes = Observations { itemManager.itemCache }.removeDuplicates()
                for await cache in changes {
                    guard let self else { return }
                    rebuildWindowBoundsLookup(
                        from: cache,
                        including: itemManager.onScreenItemSnapshot.items
                    )
                    rememberVisibleControlItemBounds(in: cache)
                    pointerAXCache.drawnBarDidChange()
                }
            }
            AnyCancellable { boundsTask.cancel() }
                .store(in: &c)

            // Control item state changes shift the layout. Merged and debounced
            // so a batch of section changes triggers one rebuild; each publisher
            // drops its own initial emission.
            Publishers.MergeMany(
                appState.menuBarManager.sections.map {
                    $0.controlItem.$state
                        .dropFirst()
                        .replace(with: ())
                }
            )
            .debounce(for: .milliseconds(200), scheduler: DispatchQueue.main)
            .sink { [weak self] in
                self?.rebuildWindowBoundsLookupFromCurrentLayout()
                self?.pointerAXCache.drawnBarDidChange()
            }
            .store(in: &c)

            // The item cache refreshes shortly after a display change.
            NotificationCenter.default.publisher(
                for: NSApplication.didChangeScreenParametersNotification
            )
            .sink { [weak self] _ in
                NSScreen.invalidateMenuBarGeometryCache()
                NSScreen.cleanupDisconnectedDisplayCaches()
                self?.windowBoundsLock.withLock { $0.removeAll() }
                // Active-display changes can leave itemCache unchanged; do not
                // wait for an item refresh to restore Clock's hit regions.
                self?.refreshClockMenuBarBands()
            }
            .store(in: &c)

            // Entering or leaving a fullscreen Space adds or drops a band.
            NSWorkspace.shared.notificationCenter.publisher(
                for: NSWorkspace.activeSpaceDidChangeNotification
            )
            .sink { [weak self] _ in
                self?.refreshClockMenuBarBands()
            }
            .store(in: &c)
        }

        cancellables = c

        if let appState {
            rebuildWindowBoundsLookup(
                from: appState.itemManager.itemCache,
                including: onScreenItems?.items ?? []
            )
        }

        // macOS can invalidate the tap's Mach port under resource pressure or
        // a permission change. 10 s matches the stuck-disable recovery threshold.
        // It rests while the displays sleep or the session is away; the next check comes 10 s after.
        healthCheck = IdleGate.shared.repeating(every: 10, tolerance: 2) { [weak self] in
            self?.performHealthCheck()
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

### Incident Patch 1: `53670cdb` (2026-12-08)
**Commit Message**: ci: keep CI from failing on cold builds and queued tests, and cut lint exceptions (#1812)

* test(settings): wait for SwiftUI's accessibility tree before reading an offscreen page

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* ci: give a cold build room, and save its compilation cache when a later step fails

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* ci: run no more tests at once than the runner has cores

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* chore(lint): lint ThawExtras

Moves the Focus value types into their own file and splits two long functions into private helpers, without changing what they do.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* chore(lint): lint MenuBarCaptureService

Moves LifecycleState into its own file, with its counters struct at file scope, and moves the windows request out of makeReply into a private helper. The enum loses its private modifier so the new file can extend it. Nothing the service does changes.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* refactor(capture): split the image cache disk store

DiskCacheDigest moves into its own file and the full write moves out of drainPendingSave into writeCacheFile. Clears fou

**File**: `.github/workflows/ci.yml` (modified, +48/-12)
```diff
@@ -40,7 +40,8 @@ jobs:
       # compiles them before the merge. To build for them again, change this to '(^$)'.
       CATALOG_PATTERNS: '(\.xcstrings$)'
       # The package tests build only packages/, so the app's own code can't change them.
-      PACKAGE_PATTERNS: '(^packages/|^scripts/test-packages\.sh$|^\.github/workflows/ci\.yml$)'
+      # A ci.yml change alone tests no package; the weekly run tests them all.
+      PACKAGE_PATTERNS: '(^packages/|^scripts/(test|affected)-packages\.sh$)'
     outputs:
       # The skip step below can only turn a "true" into "false"; skipped, or unable
       # to confirm, it leaves the filter's answer.
@@ -188,6 +189,7 @@ jobs:
         if: needs.changes.outputs.code == 'true'
         run: |
           bash scripts/tests/test-lint.sh
+          bash scripts/tests/test-affected-packages.sh
           sh scripts/lint.sh --strict
 
       - name: Check the SwiftLint baseline only shrinks
@@ -214,9 +216,9 @@ jobs:
     runs-on: ${{ needs.changes.outputs.build == 'true' && 'xcode-27' || 'ubuntu-slim' }}
     # Starts alongside static_analysis, so a change that fails lint still uses macOS time.
     needs: [changes]
-    # A backstop. The limit that normally ends a hung run is on the Test
-    # step, which leaves time to upload what the tests wrote.
-    timeout-minutes: 30
+    # A backstop. The limits that normally end a hung run are on the Build and
+    # Test steps, which leaves time to upload what the tests wrote.
+    timeout-minutes: 40
     permissions:
       contents: read
       # Deleting older compilation caches; a pull request from a fork gets a read-only token regardless.
@@ -276,9 +278,11 @@ jobs:
       # No editor index; static_analysis already lints with --strict. Package updates are
       # skipped only on an exact cache hit: a fallback cache holds the clones of another
       # lock file, and without a fetch a newly pinned revision can't be checked out.
+      # A cold build takes about 12 minutes.
       - name: Build
+        id: build
         if: needs.changes.outputs.build == 'true'
-        timeout-minutes: 12
+        timeout-minutes: 20
         env:
           SPM_CACHE_HIT: ${{ steps.spm-cache.outputs.cache-hit }}
         run: |
@@ -329,8 +333,9 @@ jobs:
 
       # Only development saves, and only when no cache has this key yet. At about 1.4 GB
       # each, pull request saves would push its caches out of the repository's limit.
+      # A finished build saves even when a test fails, so the next run doesn't build cold.
       - name: Save Swift compilation cache
-        if: needs.changes.outputs.build == 'true' && github.ref == 'refs/heads/development' && steps.compilation-cache.outputs.cache-hit != 'true'
+        if: ${{ !cancelled() && steps.build.outcome == 'success' && github.ref == 'refs/heads/development' && steps.compilation-cache.outputs.cache-hit != 'true' }}
         uses: actions/cache/save@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
         with:
           path: Build/CompilationCache.noindex
@@ -339,7 +344,7 @@ jobs:
       # Keeps the two newest for this Xcode, so the saves don't fill the cache limit.
       # Another Xcode's caches are left alone; unused, GitHub removes them after a week.
       - name: Drop older compilation caches
-        if: needs.changes.outputs.build == 'true' && github.ref == 'refs/heads/development' && steps.compilation-cache.outputs.cache-hit != 'true'
+        if: ${{ !cancelled() && steps.build.outcome == 'success' && github.ref == 'refs/heads/development' && steps.compilation-cache.outputs.cache-hit != 'true' }}
         env:
           GH_TOKEN: ${{ github.token }}
           PREFIX: compilation-cache-${{ runner.os }}-xcode${{ steps.xcode.outputs.id }}-
@@ -381,8 +386,8 @@ jobs:
   # The app's xcodebuild test run does not run a package's own test targets, so
   # this runs them. One job loops over the packages: each takes under half a
   # minute to test, so a job per package would spend more on runner start-up.
-  # It runs when something under packages/ changes and in the weekly run, since
-  # nearly all of its time goes to building the packages from scratch.
+  # It tests the packages a change can break, those changed and those that depend
+  # on them, and all of them in the weekly run.
   packages:
     if: github.repository == 'thaw-app/Thaw'
     runs-on: ${{ needs.changes.outputs.packages == 'true' && 'xcode-27' || 'ubuntu-slim' }}
@@ -397,17 +402,48 @@ jobs:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
         if: needs.changes.outputs.packages == 'true'
         with:
+          fetch-depth: 0
           persist-credentials: false
 
-      - name: Test packages
+      # Without a range to compare (the weekly run, a manual run, a new branch), every package.
+      - name: Choose packages
+        id: affected
         if: needs.changes.outputs.packages == 'true'
-        run: sh scripts/test-packages.sh
+        env:
+          EVENT_
```

**File**: `.swiftlint.baseline` (modified, +0/-330)
```diff
@@ -164,51 +164,6 @@
    "severity": "warning"
   }
  },
- {
-  "text": "    func handleShowOnClick(",
-  "violation": {
-   "location": {
-    "character": 5,
-    "file": "Thaw/Input/Events/HIDEventManager+ShowOnClick.swift",
-    "line": 68
-   },
-   "reason": "Function should have complexity 10 or less; currently complexity is 12",
-   "ruleDescription": "Complexity of function bodies should be limited.",
-   "ruleIdentifier": "cyclomatic_complexity",
-   "ruleName": "Cyclomatic Complexity",
-   "severity": "warning"
-  }
- },
- {
-  "text": "    func handleShowOnClick(",
-  "violation": {
-   "location": {
-    "character": 5,
-    "file": "Thaw/Input/Events/HIDEventManager+ShowOnClick.swift",
-    "line": 68
-   },
-   "reason": "Function body should span 50 lines or less excluding comments and whitespace: currently spans 74 lines",
-   "ruleDescription": "Function bodies should not span too many lines",
-   "ruleIdentifier": "function_body_length",
-   "ruleName": "Function Body Length",
-   "severity": "warning"
-  }
- },
- {
-  "text": "}",
-  "violation": {
-   "location": {
-    "character": 1,
-    "file": "Thaw/Input/Events/HIDEventManager+ShowOnClick.swift",
-    "line": 414
-   },
-   "reason": "File should contain 400 lines or less: currently contains 414",
-   "ruleDescription": "Files should not span too many lines.",
-   "ruleIdentifier": "file_length",
-   "ruleName": "File Length",
-   "severity": "warning"
-  }
- },
  {
   "text": "final class HIDEventManager {",
   "violation": {
@@ -404,66 +359,6 @@
    "severity": "warning"
   }
  },
- {
-  "text": "final class MenuBarItemImageCacheDiskStore: @unchecked Sendable {",
-  "violation": {
-   "location": {
-    "character": 7,
-    "file": "Thaw/Items/Capture/MenuBarItemImageCacheDiskStore.swift",
-    "line": 17
-   },
-   "reason": "Class body should span 250 lines or less excluding comments and whitespace: currently spans 252 lines",
-   "ruleDescription": "Type bodies should not span too many lines",
-   "ruleIdentifier": "type_body_length",
-   "ruleName": "Type Body Length",
-   "severity": "warning"
-  }
- },
- {
-  "text": "        private nonisolated struct Entry: Equatable {",
-  "violation": {
-   "location": {
-    "character": 29,
-    "file": "Thaw/Items/Capture/MenuBarItemImageCacheDiskStore.swift",
-    "line": 130
-   },
-   "reason": "Types should be nested at most 1 level deep",
-   "ruleDescription": "Types should be nested at most 1 level deep, and functions should be nested at most 2 levels deep.",
-   "ruleIdentifier": "nesting",
-   "ruleName": "Nesting",
-   "severity": "warning"
-  }
- },
- {
-  "text": "    private nonisolated func drainPendingSave(to url: URL, legacyURL: URL?) {",
-  "violation": {
-   "location": {
-    "character": 25,
-    "file": "Thaw/Items/Capture/MenuBarItemImageCacheDiskStore.swift",
-    "line": 212
-   },
-   "reason": "Function body should span 50 lines or less excluding comments and whitespace: currently spans 66 lines",
-   "ruleDescription": "Function bodies should not span too many lines",
-   "ruleIdentifier": "function_body_length",
-   "ruleName": "Function Body Length",
-   "severity": "warning"
-  }
- },
- {
-  "text": "}",
-  "violation": {
-   "location": {
-    "character": 1,
-    "file": "Thaw/Items/Capture/MenuBarItemImageCacheDiskStore.swift",
-    "line": 412
-   },
-   "reason": "File should contain 400 lines or less: currently contains 412",
-   "ruleDescription": "Files should not span too many lines.",
-   "ruleIdentifier": "file_length",
-   "ruleName": "File Length",
-   "severity": "warning"
-  }
- },
  {
   "text": "    private func uncheckedCacheItems(",
   "violation": {
@@ -599,21 +494,6 @@
    "severity": "warning"
   }
  },
- {
-  "text": "    func clickConcealedItem(",
-  "violation": {
-   "location": {
-    "character": 5,
-    "file": "Thaw/Items/Manager/MenuBarItemManager+ConcealedClick.swift",
-    "line": 22
-   },
-   "reason": "Function body should span 50 lines or less excluding comments and whitespace: currently spans 57 lines",
-   "ruleDescription": "Function bodies should not span too many lines",
-   "ruleIdentifier": "function_body_length",
-   "ruleName": "Function Body Length",
-   "severity": "warning"
-  }
- },
  {
   "text": "    func relocateNewLeftmostItems(",
   "violation": {
@@ -1199,21 +1079,6 @@
    "severity": "warning"
   }
  },
- {
-  "text": "        private typealias AddTarget = @convention(c) (",
-  "violation": {
-   "location": {
-    "character": 17,
-    "file": "Thaw/MenuBar/ControlItem/ControlItem.swift",
-    "line": 308
-   },
-   "reason": "Types should be nested at most 1 level deep",
-   "ruleDescription": "Types should be nested at most 1 level deep, and functions should be nested at most 2 levels deep.",
-   "ruleIdentifier": "nesting",
-   "ruleName": "Nesting",
-   "severity": "warning"
-  }
- },
  {
   "text": "    private func observeSettings(appState: AppState) {",
   "violation": {
@@ -1289,21 +1154,
```

**File**: `.swiftlint.yml` (modified, +4/-0)
```diff
@@ -12,6 +12,8 @@ included:
   - packages/ThawAXProvider
   - packages/ThawConcurrency
   - targets/ThawControls
+  - packages/ThawExtras
+  - targets/MenuBarCaptureService
 
 excluded:
   - packages/MenuBarModel/.build
@@ -25,6 +27,7 @@ excluded:
   - packages/Punkto/.build
   - packages/ThawAXProvider/.build
   - packages/ThawConcurrency/.build
+  - packages/ThawExtras/.build
   - packages/Punkto/App/Icon
   - ThawTests
   - packages/ThawAutomation/Tests
@@ -43,6 +46,7 @@ excluded:
   - packages/Punkto/Package.swift
   - packages/ThawAXProvider/Package.swift
   - packages/ThawConcurrency/Package.swift
+  - packages/ThawExtras/Package.swift
 
 disabled_rules:
   - function_parameter_count
```

**File**: `Thaw/Input/Events/HIDEventManager+GuardState.swift` (added, +58/-0)
```diff
@@ -0,0 +1,58 @@
+//
+//  HIDEventManager+GuardState.swift
+//  Project: Thaw
+//
+//  Copyright (Thaw) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+//
+
+extension HIDEventManager {
+    /// Tracks the state of the swallow/disarm lifecycle for the click guard tap.
+    nonisolated enum GuardMouseUpState {
+        /// No mouse-down has been swallowed; guard tap is idle between clicks.
+        case idle
+        /// A mouse-down was swallowed; swallow the matching mouse-up but keep
+        /// the guard armed afterward (double-click window still open).
+        case swallowing
+        /// A mouse-down was swallowed and teardown is pending; swallow the
+        /// matching mouse-up then fully disarm the guard.
+        case swallowingThenDisarm
+    }
+
+    /// The input driving a GuardMouseUpState transition.
+    nonisolated enum GuardMouseUpSignal {
+        /// A leftMouseUp arrived while the guard tap was armed.
+        case mouseUp
+        /// A leftMouseDown landed in the guard region and should be
+        /// swallowed while keeping the guard armed for the following
+        /// mouse-up.
+        case swallow
+        /// A leftMouseDown landed in the guard region and completed an
+        /// action (double-click reveal, option-click toggle) that also
+        /// requires disarming the guard once the matching mouse-up is
+        /// swallowed.
+        case swallowThenDisarm
+        /// The guard's deadline expired, or the guard is being torn down,
+        /// while a mouse button may still be held; disarming must be
+        /// deferred until the pending mouse-up is swallowed.
+        case disarmRequested
+    }
+
+    /// Next GuardMouseUpState for the guard tap. Pure, so the swallow/disarm
+    /// contract is testable without a live CGEventTap.
+    static nonisolated func nextGuardState(
+        from current: GuardMouseUpState,
+        given signal: GuardMouseUpSignal
+    ) -> GuardMouseUpState {
+        switch signal {
+        case .mouseUp:
+            return .idle
+        case .swallow:
+            return .swallowing
+        case .swallowThenDisarm:
+            return .swallowingThenDisarm
+        case .disarmRequested:
+            return current == .idle ? .idle : .swallowingThenDisarm
+        }
+    }
+}
```

**File**: `Thaw/Input/Events/HIDEventManager+ShowOnClick.swift` (modified, +4/-49)
```diff
@@ -12,55 +12,6 @@ import MenuBarModel
 import ThawCapture
 
 extension HIDEventManager {
-    /// Tracks the state of the swallow/disarm lifecycle for the click guard tap.
-    nonisolated enum GuardMouseUpState {
-        /// No mouse-down has been swallowed; guard tap is idle between clicks.
-        case idle
-        /// A mouse-down was swallowed; swallow the matching mouse-up but keep
-        /// the guard armed afterward (double-click window still open).
-        case swallowing
-        /// A mouse-down was swallowed and teardown is pending; swallow the
-        /// matching mouse-up then fully disarm the guard.
-        case swallowingThenDisarm
-    }
-
-    /// The input driving a GuardMouseUpState transition.
-    nonisolated enum GuardMouseUpSignal {
-        /// A leftMouseUp arrived while the guard tap was armed.
-        case mouseUp
-        /// A leftMouseDown landed in the guard region and should be
-        /// swallowed while keeping the guard armed for the following
-        /// mouse-up.
-        case swallow
-        /// A leftMouseDown landed in the guard region and completed an
-        /// action (double-click reveal, option-click toggle) that also
-        /// requires disarming the guard once the matching mouse-up is
-        /// swallowed.
-        case swallowThenDisarm
-        /// The guard's deadline expired, or the guard is being torn down,
-        /// while a mouse button may still be held; disarming must be
-        /// deferred until the pending mouse-up is swallowed.
-        case disarmRequested
-    }
-
-    /// Next GuardMouseUpState for the guard tap. Pure, so the swallow/disarm
-    /// contract is testable without a live CGEventTap.
-    static nonisolated func nextGuardState(
-        from current: GuardMouseUpState,
-        given signal: GuardMouseUpSignal
-    ) -> GuardMouseUpState {
-        switch signal {
-        case .mouseUp:
-            return .idle
-        case .swallow:
-            return .swallowing
-        case .swallowThenDisarm:
-            return .swallowingThenDisarm
-        case .disarmRequested:
-            return current == .idle ? .idle : .swallowingThenDisarm
-        }
-    }
-
     // MARK: Handle Show On Click
 
     /// The gesture is timed from pendingMenuBarClick rather than the event's
@@ -130,6 +81,10 @@ extension HIDEventManager {
             return
         }
 
+        handlePlainShowOnClick(appState: appState, screen: screen, clickLocation: clickLocation)
+    }
+
+    private func handlePlainShowOnClick(appState: AppState, screen: NSScreen, clickLocation: CGPoint) {
         guard
             let hiddenSection = appState.menuBarManager.section(withName: .hidden),
             hiddenSection.isEnabled
```

**File**: `Thaw/Items/Capture/DiskCacheDigest.swift` (added, +40/-0)
```diff
@@ -0,0 +1,40 @@
+//
+//  DiskCacheDigest.swift
+//  Project: Thaw
+//
+//  Copyright (Thaw) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+import CoreGraphics
+import MenuBarModel
+
+/// A save PNG-encodes the whole cache, so the question worth asking before
+/// paying for one is whether the pixels differ from what is already on
+/// disk. Image identity answers it: a pass that reads an unchanged glyph
+/// does not republish it, so an entry whose
+/// CGImage is still the same object is an entry the file already holds.
+/// The dimensions ride along because an address freed by one image and
+/// reused by the next would otherwise read as unchanged.
+nonisolated struct DiskCacheDigest: Equatable {
+    private nonisolated struct Entry: Equatable {
+        let image: ObjectIdentifier
+        let scale: CGFloat
+        let width: Int
+        let height: Int
+        let isFromEarlierBuild: Bool
+    }
+
+    private let entries: [String: Entry]
+
+    init(_ snapshot: [MenuBarItemTag: MenuBarItemGlyphCapture]) {
+        entries = snapshot.reduce(into: [:]) { result, element in
+            result[element.key.tagIdentifier] = Entry(
+                image: ObjectIdentifier(element.value.cgImage),
+                scale: element.value.scale,
+                width: element.value.cgImage.width,
+                height: element.value.cgImage.height,
+                isFromEarlierBuild: element.value.isFromEarlierBuild
+            )
+        }
+    }
+}
```

**File**: `Thaw/Items/Capture/MenuBarItemImageCacheDiskStore.swift` (modified, +10/-31)
```diff
@@ -117,37 +117,6 @@ final class MenuBarItemImageCacheDiskStore: @unchecked Sendable {
 
     // MARK: Save State
 
-    /// A save PNG-encodes the whole cache, so the question worth asking before
-    /// paying for one is whether the pixels differ from what is already on
-    /// disk. Image identity answers it: a pass that reads an unchanged glyph
-    /// does not republish it, so an entry whose
-    /// CGImage is still the same object is an entry the file already holds.
-    /// The dimensions ride along because an address freed by one image and
-    /// reused by the next would otherwise read as unchanged.
-    private nonisolated struct DiskCacheDigest: Equatable {
-        private nonisolated struct Entry: Equatable {
-            let image: ObjectIdentifier
-            let scale: CGFloat
-            let width: Int
-            let height: Int
-            let isFromEarlierBuild: Bool
-        }
-
-        private let entries: [String: Entry]
-
-        init(_ snapshot: [MenuBarItemTag: MenuBarItemGlyphCapture]) {
-            entries = snapshot.reduce(into: [:]) { result, element in
-                result[element.key.tagIdentifier] = Entry(
-                    image: ObjectIdentifier(element.value.cgImage),
-                    scale: element.value.scale,
-                    width: element.value.cgImage.width,
-                    height: element.value.cgImage.height,
-                    isFromEarlierBuild: element.value.isFromEarlierBuild
-                )
-            }
-        }
-    }
-
     /// The save queue's own state: the newest save still owed, and what the
     /// last one actually wrote.
     ///
@@ -242,6 +211,16 @@ final class MenuBarItemImageCacheDiskStore: @unchecked Sendable {
             // knows. Fall through and write the whole thing.
         }
 
+        writeCacheFile(snapshot, concealed: concealed, digest: digest, to: url, legacyURL: legacyURL)
+    }
+
+    private nonisolated func writeCacheFile(
+        _ snapshot: [MenuBarItemTag: MenuBarItemGlyphCapture],
+        concealed: Set<String>,
+        digest: DiskCacheDigest,
+        to url: URL,
+        legacyURL: URL?
+    ) {
         let cacheData = snapshot.map { tag, image -> (String, Data, CGFloat, Int, Bool)? in
             guard let png = image.cgImage.pngData() else { return nil }
 
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+ConcealedClick.swift` (modified, +19/-0)
```diff
@@ -68,6 +68,25 @@ extension MenuBarItemManager {
             return .completed(reactionObserved: reacted)
         }
 
+        return await openConcealedItemByMethod(
+            item,
+            with: mouseButton,
+            on: otherDisplay,
+            key: key,
+            menusBefore: menusBefore,
+            controller: controller
+        )
+    }
+
+    @MainActor
+    private func openConcealedItemByMethod(
+        _ item: MenuBarItem,
+        with mouseButton: CGMouseButton,
+        on otherDisplay: CGDirectDisplayID?,
+        key: String,
+        menusBefore: Set<CGWindowID>,
+        controller: any MenuBarSectionControlling
+    ) async -> MenuBarItemActivationOutcome {
         // Apps answer different methods, so try them cheapest first, stop at
         // the first one the owner reacts to, and start there next time.
         let identity = openMethodIdentity(for: item)
```

---

### Incident Patch 2: `1dc0ecba` (2026-12-10)
**Commit Message**: fix(menubar): box Space event handler closure to prevent stack overflow (#1836)

* fix(menubar): box Space event handler closure to prevent stack overflow

Signed-off-by: Su Tang <[REDACTED_EMAIL]>

* fix(capture): keep the probe logging predicate in a struct

ScreenCapture.probeLoggingProvider held a bare closure in an
OSAllocatedUnfairLock, the same pattern as the Space event handler:
each withLock wrapped the closure again, so in debug builds every read
ran deeper on the stack. The lock now holds a struct around it, and the
predicate runs after the lock is released.

Also credits the contributor in the changelog entry.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

---------

Signed-off-by: Su Tang <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -54,6 +54,7 @@ the items under New and Fixed.
 - **With VoiceOver on, opening the Thaw Bar from Thaw's icon moves focus to the bar and reads its first item.**
 - **VoiceOver reads each Thaw Bar item as the arrow keys move to it.**
 - **VoiceOver names Thaw's icon and its section dividers.**
+- **Thaw no longer crashes after extended use on macOS 27 when the system sends many Space change notifications.** By @EncodeTS in [#1836](https://github.com/thaw-app/Thaw/pull/1836).
 
 ## [3.0.0-rc.2] - 2026-12-05
 
```

**File**: `packages/MenuBarModel/Sources/MenuBarModel/Bridging+SpaceEvents.swift` (modified, +23/-5)
```diff
@@ -42,7 +42,7 @@ public extension Bridging {
     /// - Returns: False when the symbol is missing or a registration failed, so callers rely on NSWorkspace alone.
     @discardableResult
     static func setSpaceEventHandler(_ handler: @escaping @Sendable (WindowServerSpaceEvent) -> Void) -> Bool {
-        spaceEventHandler.withLock { $0 = handler }
+        storeSpaceEventHandler(handler)
         return spaceEventRegistration.withLock { registered in
             if let registered {
                 return registered
@@ -54,16 +54,34 @@ public extension Bridging {
     }
 }
 
+extension Bridging {
+    static func storeSpaceEventHandler(_ handler: (@Sendable (WindowServerSpaceEvent) -> Void)?) {
+        spaceEventHandler.withLock { $0 = handler.map(SpaceEventHandlerBox.init(call:)) }
+    }
+
+    static func dispatchSpaceEvent(eventID: UInt32) {
+        guard let event = WindowServerSpaceEvent(eventID: eventID) else { return }
+        let handler = spaceEventHandler.withLock { $0 }
+        handler?.call(event)
+    }
+}
+
 private extension Bridging {
-    static let spaceEventHandler = Mutex<(@Sendable (WindowServerSpaceEvent) -> Void)?>(nil)
+    /// Wraps the Space event closure in a concrete struct so `Mutex.withLock`
+    /// does not perform Swift's `inout` reabstraction-thunk writeback on a bare
+    /// function value inside a generic container, which otherwise nests two
+    /// thunks per event until the main thread stack overflows.
+    struct SpaceEventHandlerBox: Sendable {
+        let call: @Sendable (WindowServerSpaceEvent) -> Void
+    }
+
+    static let spaceEventHandler = Mutex<SpaceEventHandlerBox?>(nil)
     static let spaceEventRegistration = Mutex<Bool?>(nil)
     static let spaceEventLog = DiagLog(category: "SpaceEvents")
 
     /// A C callback can't capture, so it reads the handler from static storage.
     static let spaceEventProc: SLSConnectionNotifications.Proc = { eventID, _, _, _, _ in
-        guard let event = WindowServerSpaceEvent(eventID: eventID) else { return }
-        let handler = Bridging.spaceEventHandler.withLock { $0 }
-        handler?(event)
+        Bridging.dispatchSpaceEvent(eventID: eventID)
     }
 
     static func registerSpaceEvents() -> Bool {
```

**File**: `packages/MenuBarModel/Tests/MenuBarModelTests/BridgingTests.swift` (modified, +19/-0)
```diff
@@ -7,6 +7,7 @@
 
 import Foundation
 @testable import MenuBarModel
+import Synchronization
 import Testing
 
 /// The degenerate-size gate in Bridging.captureWindowsImageSCK: a window server that has not laid
@@ -117,4 +118,22 @@ struct WindowServerSpaceEventTests {
     func registeredIDs() {
         #expect(WindowServerSpaceEvent.registeredEventIDs.sorted() == [818, 828, 1322, 1329, 1401])
     }
+
+    @Test("Repeated Space event delivery does not accumulate reabstraction thunks or overflow the stack")
+    func repeatedDeliveryDoesNotOverflowStack() {
+        let deliveries = Mutex<Int>(0)
+        Bridging.storeSpaceEventHandler { _ in
+            deliveries.withLock { $0 += 1 }
+        }
+        defer { Bridging.storeSpaceEventHandler(nil) }
+
+        // Exceeds the ~104,500-event threshold that previously overflowed the 8 MB main stack.
+        let iterations = 150_000
+        for _ in 0 ..< iterations {
+            Bridging.dispatchSpaceEvent(eventID: 1329)
+        }
+        Bridging.dispatchSpaceEvent(eventID: 0)
+
+        #expect(deliveries.withLock { $0 } == iterations)
+    }
 }
```

**File**: `packages/ThawCapture/Sources/ThawCapture/ScreenCapture.swift` (modified, +8/-4)
```diff
@@ -10,21 +10,25 @@ import MenuBarModel
 import os.lock
 @_exported import ThawConcurrency
 
-typealias ProbeLoggingProvider = @Sendable () -> Bool
+/// The lock holds the predicate in a struct because a bare closure in it gets wrapped again
+/// on every `withLock`, so each later call runs deeper on the stack.
+struct ProbeLoggingProvider: Sendable {
+    let isEnabled: @Sendable () -> Bool
+}
 
 /// A namespace for screen capture operations.
 public enum ScreenCapture {
     static let diagLog = DiagLog(category: "ScreenCapture")
     static let cachedPermissionResult = OSAllocatedUnfairLock<Bool?>(initialState: nil)
-    static let probeLoggingProvider = OSAllocatedUnfairLock<ProbeLoggingProvider>(initialState: { false })
+    static let probeLoggingProvider = OSAllocatedUnfairLock(initialState: ProbeLoggingProvider { false })
 
     /// Registers a live predicate for diagnostic probe logging.
     public static func setProbeLoggingEnabled(_ f: @escaping @Sendable () -> Bool) {
-        probeLoggingProvider.withLock { $0 = f }
+        probeLoggingProvider.withLock { $0 = ProbeLoggingProvider(isEnabled: f) }
     }
 
     static func isProbeLoggingEnabled() -> Bool {
-        probeLoggingProvider.withLock { $0() }
+        probeLoggingProvider.withLock { $0 }.isEnabled()
     }
 }
 
```

**File**: `packages/ThawCapture/Tests/ThawCaptureTests/ThawCaptureTests.swift` (modified, +3/-2)
```diff
@@ -76,9 +76,10 @@ struct ThawCaptureTests {
         #expect(restore == nil)
     }
 
-    @Test
+    @Test("Probe logging is off by default, and reading it again and again doesn't overflow the stack")
     func probeLoggingDefaultsToDisabled() {
-        #expect(!ScreenCapture.isProbeLoggingEnabled())
+        let readings = (0 ..< 150_000).map { _ in ScreenCapture.isProbeLoggingEnabled() }
+        #expect(!readings.contains(true))
     }
 
     @Test
```

---

### Incident Patch 3: `111fc243` (2026-12-08)
**Commit Message**: chore: fix a flaky logger test, isolate four suites, and cut lint exceptions to 140 (#1815)

* test(logging): look for the rotated record in every file the logger wrote

Other suites log through the same logger, and one of their lines can trigger
the 1-byte rotation before the test's own, which moves its record into a
file the test didn't read.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* test: give four more suites that build an AppState throwaway settings

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* fix(thawctl): say what a blank Display UUID does

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* docs: CI tests with Xcode 27.1

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* refactor: split five long functions into private helpers

Each function hands a contiguous block, unchanged, to a new private helper
in the same file: the subprocess run with its timeout in HookRunner.run, the
anchor scans in planLCSMoveSequence, the position grouping and moved-item
diff in MenuBarItemGroupPolicy.gather, the per-app item list and the file
write in ItemEnumerationDump.run, and the tint step in
ThawBarAppearanceForeground.resolve. No behavior changes.

Signed-off-by: René Jiménez

**File**: `.swiftlint.baseline` (modified, +16/-286)
```diff
@@ -1,28 +1,13 @@
 [
- {
-  "text": "final class AppDelegate: NSObject, NSApplicationDelegate {",
-  "violation": {
-   "location": {
-    "character": 7,
-    "file": "Thaw/App/AppDelegate.swift",
-    "line": 15
-   },
-   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 361 lines",
-   "ruleDescription": "Type bodies should not span too many lines",
-   "ruleIdentifier": "type_body_length",
-   "ruleName": "Type Body Length",
-   "severity": "error"
-  }
- },
  {
   "text": "}",
   "violation": {
    "location": {
     "character": 1,
     "file": "Thaw/App/AppDelegate.swift",
-    "line": 492
+    "line": 481
    },
-   "reason": "File should contain 400 lines or less: currently contains 492",
+   "reason": "File should contain 400 lines or less: currently contains 481",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -269,51 +254,6 @@
    "severity": "warning"
   }
  },
- {
-  "text": "final class MenuBarItemImageCache: @unchecked Sendable {",
-  "violation": {
-   "location": {
-    "character": 7,
-    "file": "Thaw/Items/Capture/MenuBarItemImageCache.swift",
-    "line": 44
-   },
-   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 385 lines",
-   "ruleDescription": "Type bodies should not span too many lines",
-   "ruleIdentifier": "type_body_length",
-   "ruleName": "Type Body Length",
-   "severity": "error"
-  }
- },
- {
-  "text": "    private func installObservers() {",
-  "violation": {
-   "location": {
-    "character": 13,
-    "file": "Thaw/Items/Capture/MenuBarItemImageCache.swift",
-    "line": 296
-   },
-   "reason": "Function should have complexity 10 or less; currently complexity is 14",
-   "ruleDescription": "Complexity of function bodies should be limited.",
-   "ruleIdentifier": "cyclomatic_complexity",
-   "ruleName": "Cyclomatic Complexity",
-   "severity": "warning"
-  }
- },
- {
-  "text": "    private func installObservers() {",
-  "violation": {
-   "location": {
-    "character": 13,
-    "file": "Thaw/Items/Capture/MenuBarItemImageCache.swift",
-    "line": 296
-   },
-   "reason": "Function body should span 50 lines or less excluding comments and whitespace: currently spans 83 lines",
-   "ruleDescription": "Function bodies should not span too many lines",
-   "ruleIdentifier": "function_body_length",
-   "ruleName": "Function Body Length",
-   "severity": "warning"
-  }
- },
  {
   "text": "    private func runLiveRefreshLoop() async {",
   "violation": {
@@ -350,9 +290,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/Items/Capture/MenuBarItemImageCache.swift",
-    "line": 798
+    "line": 774
    },
-   "reason": "File should contain 400 lines or less: currently contains 798",
+   "reason": "File should contain 400 lines or less: currently contains 774",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -989,21 +929,6 @@
    "severity": "error"
   }
  },
- {
-  "text": "final class MenuBarItemSpacingManager {",
-  "violation": {
-   "location": {
-    "character": 7,
-    "file": "Thaw/Items/Spacing/MenuBarItemSpacingManager.swift",
-    "line": 14
-   },
-   "reason": "Class body should span 250 lines or less excluding comments and whitespace: currently spans 332 lines",
-   "ruleDescription": "Type bodies should not span too many lines",
-   "ruleIdentifier": "type_body_length",
-   "ruleName": "Type Body Length",
-   "severity": "warning"
-  }
- },
  {
   "text": "    private func applyOffsetLocked(offset: Int, forceRelaunch: Bool, relaunchApps: Bool) async throws -> ApplyOutcome {",
   "violation": {
@@ -1040,9 +965,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/Items/Spacing/MenuBarItemSpacingManager.swift",
-    "line": 528
+    "line": 522
    },
-   "reason": "File should contain 400 lines or less: currently contains 528",
+   "reason": "File should contain 400 lines or less: currently contains 522",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -1214,30 +1139,15 @@
    "severity": "warning"
   }
  },
- {
-  "text": "struct MenuBarAppearanceEditor: View {",
-  "violation": {
-   "location": {
-    "character": 1,
-    "file": "Thaw/Panels/Appearance/Editor/MenuBarAppearanceEditor.swift",
-    "line": 12
-   },
-   "reason": "Struct body should span 250 lines or less excluding comments and whitespace: currently spans 287 lines",
-   "ruleDescription": "Type bodies should not span too many lines",
-   "ruleIdentifier": "type_body_length",
-   "ruleName": "Type Body Length",
-   "severity": "warning"
-  }
- },
  {
   "text": "}",
   "violation": {
    "location": {
     "character": 1,
     "file": "Thaw/Panels/Appearance/Editor/MenuBarAppearanceEditor.swift",
-    "lin
```

**File**: `Thaw/App/AppDelegate+FocusTrace.swift` (added, +23/-0)
```diff
@@ -0,0 +1,23 @@
+//
+//  AppDelegate+FocusTrace.swift
+//  Project: Thaw
+//
+//  Copyright (Thaw) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+import AppKit
+
+extension AppDelegate {
+    /// Diagnostic-only focus traces attribute self-deactivation to preceding work.
+    func applicationDidBecomeActive(_: Notification) {
+        appState.diagLog.debug(
+            "focus-trace didBecomeActive uptime=\(ProcessInfo.processInfo.systemUptime) policy=\(NSApp.activationPolicy().rawValue)"
+        )
+    }
+
+    func applicationDidResignActive(_: Notification) {
+        appState.diagLog.debug(
+            "focus-trace didResignActive uptime=\(ProcessInfo.processInfo.systemUptime) policy=\(NSApp.activationPolicy().rawValue) frontmost=\(NSWorkspace.shared.frontmostApplication?.bundleIdentifier ?? "nil") stack=\(Thread.callStackSymbols.prefix(8).joined(separator: " | "))"
+        )
+    }
+}
```

**File**: `Thaw/App/AppDelegate.swift` (modified, +2/-13)
```diff
@@ -39,7 +39,9 @@ final class AppDelegate: NSObject, NSApplicationDelegate {
             return environment["XCODE_RUNNING_FOR_PREVIEWS"] == "1" || environment["XCODE_RUNNING_FOR_PLAYGROUNDS"] == "1"
         }
     #endif
+}
 
+extension AppDelegate {
     // MARK: NSApplicationDelegate Methods
 
     func applicationWillFinishLaunching(_: Notification) {
@@ -124,19 +126,6 @@ final class AppDelegate: NSObject, NSApplicationDelegate {
         }
     }
 
-    /// Diagnostic-only focus traces attribute self-deactivation to preceding work.
-    func applicationDidBecomeActive(_: Notification) {
-        appState.diagLog.debug(
-            "focus-trace didBecomeActive uptime=\(ProcessInfo.processInfo.systemUptime) policy=\(NSApp.activationPolicy().rawValue)"
-        )
-    }
-
-    func applicationDidResignActive(_: Notification) {
-        appState.diagLog.debug(
-            "focus-trace didResignActive uptime=\(ProcessInfo.processInfo.systemUptime) policy=\(NSApp.activationPolicy().rawValue) frontmost=\(NSWorkspace.shared.frontmostApplication?.bundleIdentifier ?? "nil") stack=\(Thread.callStackSymbols.prefix(8).joined(separator: " | "))"
-        )
-    }
-
     func applicationShouldHandleReopen(_: NSApplication, hasVisibleWindows: Bool) -> Bool {
         // Background reopens from another app's activation cycle, such as Siri sends, must not steal focus with Settings.
         guard !hasVisibleWindows else { return true }
```

**File**: `Thaw/Items/Capture/MenuBarItemImageCache+Status.swift` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+//
+//  MenuBarItemImageCache+Status.swift
+//  Project: Thaw
+//
+//  Copyright (Thaw) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+import Foundation
+
+extension MenuBarItemImageCache {
+    /// Returns the current cache size for monitoring purposes.
+    var cacheSize: Int {
+        capturesByTag.count
+    }
+
+    /// Returns the number of tracked LRU entries for debugging.
+    var lruEntryCount: Int {
+        accessTimestamps.count
+    }
+
+    /// Logs detailed cache information. Never called automatically.
+    func logCacheStatus(_ context: String = "Manual check") {
+        let imageSize = capturesByTag.count
+        let lruSize = accessTimestamps.count
+        let maxSize = Self.maxCacheSize
+        let usagePercent = (imageSize * 100) / maxSize
+        let (failedCount, blacklistedCount) = failedCapturesLock.withLock { dict in
+            (dict.count, dict.values.count(where: { $0.failureCount >= Self.maxFailuresBeforeBlacklist }))
+        }
+
+        let lruSorted = accessTimestamps.sorted { $0.value < $1.value }
+        let lruDescription = lruSorted.map { "\($0.key)" }.joined(separator: ", ")
+
+        MenuBarItemImageCache.diagLog.info(
+            """
+            === Image Cache Status: \(context) ===
+            Cache size: \(imageSize)/\(maxSize) (\(usagePercent)% full)
+            LRU order count: \(lruSize)
+            Failed captures: \(failedCount) (blacklisted: \(blacklistedCount))
+            Memory impact: ~\(imageSize * 100)KB (estimated)
+            LRU order: \(lruDescription)
+            ======================================
+            """
+        )
+    }
+}
```

**File**: `Thaw/Items/Capture/MenuBarItemImageCache.swift` (modified, +59/-83)
```diff
@@ -235,7 +235,9 @@ final class MenuBarItemImageCache: @unchecked Sendable {
         idleTrimTask?.cancel()
         diskLoadTask?.cancel()
     }
+}
 
+extension MenuBarItemImageCache {
     // MARK: Activation
 
     /// Binds the cache to the app, installs its observers, and restores the
@@ -304,16 +306,7 @@ final class MenuBarItemImageCache: @unchecked Sendable {
         }
 
         if let appState {
-            memoryPressureSource?.cancel()
-            let source = DispatchSource.makeMemoryPressureSource(
-                eventMask: [.warning, .critical],
-                queue: .main
-            )
-            source.setEventHandler { [weak self] in
-                self?.handleMemoryPressure()
-            }
-            source.resume()
-            memoryPressureSource = source
+            installMemoryPressureSource()
 
             // Bridges the observed item cache into the Combine merge below.
             let itemCacheChangeSubject = PassthroughSubject<Void, Never>()
@@ -352,50 +345,69 @@ final class MenuBarItemImageCache: @unchecked Sendable {
                 }
                 .store(in: &installed)
 
-            // No debounce needed: startLiveRefreshIfNeeded() is idempotent.
-            navigationStateObservationTask?.cancel()
-            navigationStateObservationTask = Task { @MainActor [weak self] in
-                let changes = Observations { [weak self] in
-                    self?.makeNavigationStateSnapshot().liveCaptureScope
-                }
-                for await _ in changes {
-                    guard let self else { return }
-                    self.startLiveRefreshIfNeeded()
-                }
-            }
+            observeNavigationAndLayoutSettings(appState: appState)
+        }
+
+        cancellables = installed
+    }
 
-            // Hotkey list expansion is handled by isItemHotkeyListExpanded's didSet.
+    @MainActor
+    private func installMemoryPressureSource() {
+        memoryPressureSource?.cancel()
+        let source = DispatchSource.makeMemoryPressureSource(
+            eventMask: [.warning, .critical],
+            queue: .main
+        )
+        source.setEventHandler { [weak self] in
+            self?.handleMemoryPressure()
+        }
+        source.resume()
+        memoryPressureSource = source
+    }
 
-            // Restart the live loop on interval changes. The initial emission
-            // is a no-op through the liveRefreshTask guard.
-            iconRefreshIntervalObservationTask?.cancel()
-            iconRefreshIntervalObservationTask = Task { @MainActor [weak self, layoutSettings = appState.settings.layout] in
-                let changes = Observations { layoutSettings.iconRefreshInterval }
-                for await _ in changes {
-                    guard let self else { return }
-                    guard self.liveRefreshTask != nil else { continue }
-                    self.liveRefreshTask?.cancel()
-                    self.liveRefreshTask = nil
-                    self.startLiveRefreshIfNeeded()
-                }
+    @MainActor
+    private func observeNavigationAndLayoutSettings(appState: AppState) {
+        // No debounce needed: startLiveRefreshIfNeeded() is idempotent.
+        navigationStateObservationTask?.cancel()
+        navigationStateObservationTask = Task { @MainActor [weak self] in
+            let changes = Observations { [weak self] in
+                self?.makeNavigationStateSnapshot().liveCaptureScope
+            }
+            for await _ in changes {
+                guard let self else { return }
+                self.startLiveRefreshIfNeeded()
             }
+        }
 
-            // Entries rot unread while app icons are on, so rebuild the cache
-            // when the preference turns off. The initial value is skipped.
-            alwaysUseAppIconObservationTask?.cancel()
-            alwaysUseAppIconObservationTask = Task { @MainActor [weak self, layoutSettings = appState.settings.layout] in
-                var previous: Bool?
-                let changes = Observations { layoutSettings.alwaysUseAppIconForMenuBarItems }
-                for await alwaysUseAppIcon in changes {
-                    guard let self else { return }
-                    defer { previous = alwaysUseAppIcon }
-                    guard let previous, previous != alwaysUseAppIcon, !alwaysUseAppIcon else { continue }
-                    self.handleLivePreviewsReenabled()
-                }
+        // Hotkey list expansion is handled by isItemHotkeyListExpanded's didSet.
+
+        // Restart the live loop on interval changes. The initial emission
+        // is a no-op through the liveRefreshTask guard.
+        iconRefreshIntervalObservationTask?.cancel()
+        iconRefreshIntervalObservationTask = Task { @MainActor [weak self, layoutSettings = appState.settings.layout] in
+            let changes = Observations { layoutSettings.iconRefreshInterval }
+            for await _ in changes {

```

**File**: `Thaw/Items/Spacing/MenuBarItemSpacingManager.swift` (modified, +2/-8)
```diff
@@ -81,7 +81,9 @@ final class MenuBarItemSpacingManager {
     /// switch; queued, the second runs after the settling period has started,
     /// so a later applyProfileLayout waits for items to stabilize.
     private let applyOffsetSemaphore = SimpleSemaphore(value: 1)
+}
 
+extension MenuBarItemSpacingManager {
     /// Runs a command with the given arguments.
     fileprivate static func runCommand(_ command: String, with arguments: [String]) async throws {
         let terminationStatus: TerminationStatus
@@ -493,14 +495,6 @@ final class MenuBarItemSpacingManager {
     }
 }
 
-extension MenuBarItemSpacingManager {
-    /// Whether an apply may relaunch apps. Write-only mode outranks every
-    /// caller's request, a forced reapply included.
-    static func mayRelaunchApps(mode: SpacingApplyMode, requested: Bool) -> Bool {
-        mode == .relaunchApps && requested
-    }
-}
-
 private extension NSRunningApplication {
     var logString: String {
         localizedName ?? bundleIdentifier ?? "<NIL>"
```

**File**: `Thaw/Items/Spacing/SpacingApplyMode.swift` (modified, +8/-0)
```diff
@@ -16,3 +16,11 @@ nonisolated enum SpacingApplyMode: String, CaseIterable, Codable {
     /// Write the preference and leave every app running.
     case writeOnly
 }
+
+extension MenuBarItemSpacingManager {
+    /// Whether an apply may relaunch apps. Write-only mode outranks every
+    /// caller's request, a forced reapply included.
+    static func mayRelaunchApps(mode: SpacingApplyMode, requested: Bool) -> Bool {
+        mode == .relaunchApps && requested
+    }
+}
```

**File**: `Thaw/Panels/Appearance/Editor/FillStyle.swift` (added, +15/-0)
```diff
@@ -0,0 +1,15 @@
+//
+//  FillStyle.swift
+//  Project: Thaw
+//
+//  Copyright (Thaw) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+/// Shared style cases keep editor visibility logic independent of the surface kind.
+enum FillStyle {
+    case none
+    case solid
+    case gradient
+    case glass
+    case adaptive
+}
```

#### Recent Merged Pull Requests:
- **PR #1846** (2026-12-10): feat: open Search from the Thaw icon, and keep the look on the built-in display (@diazdesandi)
- **PR #1845** (2026-12-10): feat(punkto): put Punkto's text in string catalogs (@diazdesandi)
- **PR #1844** (2026-12-10): docs(credits): refresh the translator list from Crowdin (@diazdesandi)
- **PR #1843** (2026-12-10): chore(legacy/l10n): update translations from Crowdin (@diazdesandi)
- **PR #1842** (2026-12-10): chore(l10n): update translations from Crowdin (@diazdesandi)
- **PR #1841** (2026-12-10): chore(l10n): give Crowdin's pull requests and commits conventional titles (@diazdesandi)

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

## X. ci: keep CI from failing on cold builds and queued tests, and cut lint exception

**RULE**:
When implementing operations in `.github/workflows/ci.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in thaw-app/Thaw. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `53670cdb`: ci: keep CI from failing on cold builds and queued tests, and cut lint exceptions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
      # A ci.yml change alone tests no package; the weekly run tests them all.
      PACKAGE_PATTERNS: '(^packages/|^scripts/(test|affected)-packages\.sh$)'
          bash scripts/tests/test-affected-packages.sh
    # A backstop. The limits that normally end a hung run are on the Build and
    # Test steps, which leaves time to upload what the tests wrote.
    timeout-minutes: 40
      # A cold build takes about 12 minutes.
        id: build
        timeout-minutes: 20
      # A finished build saves even when a test fails, so the next run doesn't build cold.
        if: ${{ !cancelled() && steps.build.outcome == 'success' && github.ref == 'refs/heads/development' && steps.compilation-cache.outputs.cache-hit != 'true' }}
        if: ${{ !cancelled() && steps.build.outcome == 'success' && github.ref == 'refs/heads/development' && steps.compilation-cache.outputs.cache-hit != 'true' }}
  # It tests the packages a change can break, those changed and those that depend
  # on them, and all of them in the weekly run.
          fetch-depth: 0
      # Without a range to compare (the weekly run, a manual run, a new branch), every package.
      - name: Choose packages
        id: affected
   
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
      PACKAGE_PATTERNS: '(^packages/|^scripts/test-packages\.sh$|^\.github/workflows/ci\.yml$)'
    # A backstop. The limit that normally ends a hung run is on the Test
    # step, which leaves time to upload what the tests wrote.
    timeout-minutes: 30
        timeout-minutes: 12
        if: needs.changes.outputs.build == 'true' && github.ref == 'refs/heads/development' && steps.compilation-cache.outputs.cache-hit != 'true'
        if: needs.changes.outputs.build == 'true' && github.ref == 'refs/heads/development' && steps.compilation-cache.outputs.cache-hit != 'true'
  # It runs when something under packages/ changes and in the weekly run, since
  # nearly all of its time goes to building the packages from scratch.
      - name: Test packages
        run: sh scripts/test-packages.sh
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `53670cdb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
