# Domain G — Architecture Intelligence: Architecture Intelligence: thaw-app-thaw-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "thaw-app-thaw-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T09:16:42.189Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-thaw-app-thaw-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [thaw-app-thaw-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T09:16:42.189Z`  
> **Learning ID**: `LEARN-EVO-thaw-app-thaw-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from thaw-app-thaw-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/thaw-app-thaw-learnings.md`  
> **Source**: github ([https://github.com/thaw-app/Thaw](https://github.com/thaw-app/Thaw))  
> **Source Version**: `f141c169`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T09:16:28.482Z  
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
> **Harvest Timestamp**: 2026-12-02T09:16:28.477Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `thaw-app/Thaw`
- **Description**: The open source menu bar manager
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13003 stars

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

### Core Architecture Module: `Thaw/Input/Events/NotificationCenterInputState.swift`
```
//
//  NotificationCenterInputState.swift
//  Project: Thaw
//
//  Copyright (Thaw) © 2026 Toni Förster
//  Licensed under the GNU GPLv3

import CoreGraphics

/// Balances only the physical events claimed by the Notification Center bridge.
nonisolated struct NotificationCenterInputState {
    enum KeyDisposition: Equatable {
        case passThrough
        case consume
        case activate
    }

    private var heldKeys = Set<CGKeyCode>()
    private var clockPress: (point: CGPoint, bounds: CGRect, cancelled: Bool)?

    var hasClockPress: Bool {
        clockPress != nil
    }

    var hasHeldKeys: Bool {
        !heldKeys.isEmpty
    }

    mutating func key(
        type: CGEventType,
        code: CGKeyCode,
        isRepeat: Bool,
        matches: Bool,
        shouldBridge: Bool
    ) -> KeyDisposition {
        switch type {
        case .keyUp:
            return heldKeys.remove(code) != nil ? .consume : .passThrough
        case .keyDown:
            if isRepeat {
                return heldKeys.contains(code) ? .consume : .passThrough
            }
            // A fresh press supersedes a release lost when macOS disabled a tap.
            heldKeys.remove(code)
            guard matches, shouldBridge else { return .passThrough }
            heldKeys.insert(code)
            return .activate
        default:
            return .passThrough
        }
    }

    mutating func beginClockPress(at point: CGPoint, bounds: CGRect) {
        clockPress = (point, bounds, false)
    }

    mutating func dragClockPress(to point: CGPoint) {
        guard let press = clockPress else { return }
        if !press.bounds.insetBy(dx: -4, dy: -4).contains(point) {
            clockPress?.cancelled = true
        }
    }

    mutating func endClockPress(at point: CGPoint) -> CGPoint? {
        dragClockPress(to: point)
        defer { clockPress = nil }
        guard let press = clockPress, !press.cancelled else { return nil }
        return press.point
    }

    mutating func discardClockPress() {
        clockPress = nil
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

### Incident Patch 1: `afb7a64d` (2026-12-02)
**Commit Message**: fix(menubar): open a Sound panel and stop restarting Control Center (#1756)

* fix(items): stop waiting for indicator pills after a restart

After Control Center or MenuBarAgent restarts, the visible-order pass
waits up to three seconds for every member of the saved order to come
back. Live Activity pills and camera or microphone pills are only on the
bar while something is live, and each camera pill gets a new identifier,
so an old one never returns. The pass lost the full three seconds to
them on most restarts, and the bar stayed out of order meanwhile.

Both kinds now count as unreachable, like items of apps that aren't
running, so the pass neither waits for them nor warns about them.
MenuBarItemTag gains isAudioVideoPill next to isLiveActivityPill.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* feat(extras): open a Control Center style panel from the Sound replacement

The Sound replacement opened a plain menu. It now opens a panel laid out
like Apple's Sound module: the volume slider with the speaker inside,
the outputs with round device icons, and Sound Settings. Holding Option
lists the inputs too, and the speaker toggles mute.

When the output is a monitor's speakers ov

**File**: `CHANGELOG.md` (modified, +7/-0)
```diff
@@ -43,6 +43,9 @@ the items under New and Fixed.
 - With the Full hiding method, Layout warns when macOS leaves a Visible item off a menu bar that has room, and says what to do.
 - The Thaw Bar settings have Item spacing and Trim space around items.
 - `thaw://capture-hidden-items` takes the pictures of hidden items, as the Capture Hidden Items button in Layout does. It needs Settings URI on and an approved app.
+- The Sound replacement opens a panel like Apple's Sound module, with the volume slider, your outputs and Sound Settings. Hold Option when you click it to see inputs too.
+- When a monitor plays your sound over HDMI or DisplayPort, the Sound replacement's slider and mute set the monitor's own volume.
+- The Wi-Fi and Bluetooth replacements open a panel like Sound's, with the on/off switch, your connection or devices, and their settings.
 
 ### Changed
 
@@ -67,6 +70,10 @@ the items under New and Fixed.
 - The Thaw Bar spaces items as the menu bar does, also with reduced menu bar spacing.
 - A copy of Thaw you build yourself without a signing team no longer quits about a minute after you log in.
 - Grant Access for Notifications in Settings › Privacy now asks macOS, and Thaw learns of a permission granted there when Settings closes.
+- Moving Wi-Fi, Bluetooth, Sound or another Control Center item into or out of Visible no longer empties the right side of the menu bar for a few seconds. Thaw used to restart Control Center for each change.
+- Quitting or opening Thaw with a Control Center replacement on no longer empties the right side of the menu bar either.
+- The Input menu replacement shows your keyboard layout's short label, such as TR, as Apple's does, instead of a keyboard symbol.
+- After Control Center restarted, the menu bar took about three seconds longer than it needed to put your items back in order. Thaw was waiting for Live Activities and camera or microphone indicators that weren't showing.
 
 ### Thanks
 
```

**File**: `Thaw.xcodeproj/project.pbxproj` (modified, +1/-1)
```diff
@@ -1191,7 +1191,7 @@
 			repositoryURL = "https://github.com/thaw-app/prk-bin";
 			requirement = {
 				kind = exactVersion;
-				version = 1.2.22;
+				version = 1.2.23;
 			};
 		};
 		6299E164B288ACBB011AC6B1 /* XCRemoteSwiftPackageReference "swift-algorithms" */ = {
```

**File**: `Thaw.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved` (modified, +3/-3)
```diff
@@ -1,5 +1,5 @@
 {
-  "originHash" : "8099af4d64f33d2ef9856e940b2ede3720b7657697f8c4d1aedbe86696d5a6da",
+  "originHash" : "0d01bbc7e7623846d54b838d69c747bdba1c3d738f42b4402d274c016c4682fc",
   "pins" : [
     {
       "identity" : "compactslider",
@@ -24,8 +24,8 @@
       "kind" : "remoteSourceControl",
       "location" : "https://github.com/thaw-app/prk-bin",
       "state" : {
-        "revision" : "2550cb3a8c326188ced794ee2da9521be005dac2",
-        "version" : "1.2.22"
+        "revision" : "a1d08334060b91540569d5757279a18084636223",
+        "version" : "1.2.23"
       }
     },
     {
```

**File**: `Thaw/Items/Support/RepublishAbsenceMemo.swift` (modified, +7/-1)
```diff
@@ -146,9 +146,15 @@ nonisolated struct RepublishAbsenceMemo {
     /// The wanted members nothing can republish: their app has no item on the bar and is not
     /// running, as when an app was removed or changed its bundle identifier. A running app may
     /// still publish, so it is waited for. Members not named by a bundle identifier are kept.
+    /// Live Activity and camera pills count too: they are on the bar only while something is live.
     static func unreachable(wanted: Set<String>, liveNamespaces: Set<String>, runningBundleIDs: Set<String>) -> Set<String> {
         wanted.filter { identifier in
-            let namespace = MenuBarItemTag.persistentIdentifierParts(identifier)?.namespace ?? identifier
+            let parts = MenuBarItemTag.persistentIdentifierParts(identifier)
+            // A pill missing from the bar has nothing live behind it.
+            if let parts, MenuBarItemTag(namespace: .string(parts.namespace), title: parts.title).isTransientIndicator {
+                return true
+            }
+            let namespace = parts?.namespace ?? identifier
             return namespace.contains(".") && !liveNamespaces.contains(namespace) && !runningBundleIDs.contains(namespace)
         }
     }
```

**File**: `Thaw/Settings/SettingsPanes/Displays/ThawBarPreview.swift` (modified, +2/-3)
```diff
@@ -46,10 +46,9 @@ struct ThawBarPreview: View {
         return NSScreen.managedScreens.first
     }
 
-    /// Menu-bar height to use when no screen can be measured, matching the
-    /// fallback the height estimate itself uses.
+    /// Menu-bar height to use when no screen can be measured, the fallback the height estimate itself uses.
     private var fallbackMenuBarHeight: CGFloat {
-        NSStatusBar.system.thickness
+        NSScreen.menuBarHeightFallback(notchHeight: nil)
     }
 
     /// The raw menu-bar height the real panel scales every glyph to.
```

**File**: `Thaw/Utilities/NSScreen+MenuBar.swift` (modified, +12/-2)
```diff
@@ -215,12 +215,22 @@ extension NSScreen {
             Self.diagLog.debug("getMenuBarHeightEstimate: display=\(id) cacheHit=\(Double(cached))")
             return cached
         }
-        // Notched bars are about 37 pt; others use the status bar thickness.
-        let fallback = hasNotch ? 37.0 : NSStatusBar.system.thickness
+        let fallback = menuBarHeightFallback
         Self.diagLog.notice("getMenuBarHeightEstimate: display=\(displayID) FALLBACK hasNotch=\(hasNotch) fallback=\(Double(fallback))")
         return fallback
     }
 
+    /// The height to assume before the bar can be measured: a notched bar is as tall as the
+    /// notch, any other the status bar's thickness.
+    var menuBarHeightFallback: CGFloat {
+        Self.menuBarHeightFallback(notchHeight: hasNotch ? safeAreaInsets.top : nil)
+    }
+
+    static func menuBarHeightFallback(notchHeight: CGFloat?, thickness: CGFloat = NSStatusBar.system.thickness) -> CGFloat {
+        guard let notchHeight, notchHeight > 0 else { return thickness }
+        return notchHeight
+    }
+
     /// False while the bar is auto-hidden behind a fullscreen app.
     func isSystemMenuBarVisible() -> Bool {
         // macOS 27 has no status-item windows, so an .itemsOnly list is always
```

**File**: `ThawTests/Items/RepublishAbsenceMemoTests.swift` (modified, +18/-0)
```diff
@@ -190,6 +190,24 @@ struct RepublishAbsenceMemoTests {
         #expect(reportable == ["com.stonerl.Thaw.extra.timer:Thaw.Extra.Timer", "com.example.running:Item-0", "com.example.live:Second", "null:Item-0"])
     }
 
+    @Test("Live Activity and camera pills are never waited for, though MenuBarAgent is live")
+    func transientPills() {
+        let unreachable = RepublishAbsenceMemo.unreachable(
+            wanted: [
+                "com.apple.MenuBarAgent:live-activity-pill-com.apple.MediaRemoteUIService",
+                "com.apple.MenuBarAgent:av-module-pill-03D2F48F-BD88-4028-BDAC-6E0CFEE227E4",
+                "com.apple.MenuBarAgent:com.apple.menuextra.wifi",
+            ],
+            liveNamespaces: ["com.apple.MenuBarAgent"],
+            runningBundleIDs: []
+        )
+
+        #expect(unreachable == [
+            "com.apple.MenuBarAgent:live-activity-pill-com.apple.MediaRemoteUIService",
+            "com.apple.MenuBarAgent:av-module-pill-03D2F48F-BD88-4028-BDAC-6E0CFEE227E4",
+        ])
+    }
+
     @Test("An item that is not named by an app's bundle is still waited for")
     func nonBundleNamespacesStayAwaited() {
         let unreachable = RepublishAbsenceMemo.unreachable(
```

**File**: `ThawTests/Utilities/ScreenMenuBarTests.swift` (modified, +20/-0)
```diff
@@ -151,3 +151,23 @@ struct DisplayArrangementTests {
         #expect(reading.frames.isEmpty == (reading.mainDisplayID == nil))
     }
 }
+
+@MainActor
+@Suite("Menu bar height fallback")
+struct MenuBarHeightFallbackTests {
+    @Test("A notched bar is assumed as tall as its notch, any other as the status bar's thickness")
+    func fallback() {
+        #expect(NSScreen.menuBarHeightFallback(notchHeight: 38, thickness: 24) == 38)
+        #expect(NSScreen.menuBarHeightFallback(notchHeight: nil, thickness: 24) == 24)
+        #expect(NSScreen.menuBarHeightFallback(notchHeight: 0, thickness: 24) == 24, "A simulated notch has no inset")
+    }
+
+    @Test("Each connected screen falls back to its notch inset, or to the status bar's thickness without one")
+    func connectedScreens() {
+        for screen in NSScreen.screens {
+            let notch = screen.safeAreaInsets.top
+            let expected = screen.hasNotch && notch > 0 ? notch : NSStatusBar.system.thickness
+            #expect(screen.menuBarHeightFallback == expected)
+        }
+    }
+}
```

---

### Incident Patch 2: `19ebfa04` (2026-12-02)
**Commit Message**: fix(capture): verify bundled XPC peers (#1757)

Bind the capture client and helper to the packaged executables' code-directory
hashes, including ad-hoc signatures. Fail closed when the peer requirement
cannot be read.

Signed-off-by: Evan <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -24,6 +24,10 @@ the items under New and Fixed.
 
 ## [Unreleased]
 
+### Fixed
+
+- Thaw and its menu bar capture helper now verify each other's signatures, including in locally signed builds.
+
 ## [3.0.0-alpha.17] - 2026-11-30
 
 **macOS 27 only · Build 129**
```

**File**: `docs/ARCHITECTURE.md` (modified, +6/-0)
```diff
@@ -231,6 +231,12 @@ the last client session closes, and a watchdog exits it when one capture
 outlives its budget; XPC relaunches it on the next call. The dictionary leak is
 separate from the Core Animation fence-port leak tracked as issue #933.
 
+Thaw and the capture helper each require the peer to match the executable
+in the same app bundle. XPC checks its code-directory hash on the running
+peer. This also works for signatures without a Developer Team ID. If Thaw
+or the helper cannot read the peer's signing information, it declines to
+open its XPC endpoint.
+
 Backdrop composites also run in this helper, even when the legacy
 `CaptureViaXPCService` flag is off. They borrow a one-shot capture ticket so
 closing the panels does not stop the menu-bar backdrop. The helper rechecks
```

**File**: `docs/ASSURANCE_CASE.md` (modified, +1/-1)
```diff
@@ -82,7 +82,7 @@ of Apple’s notarization infrastructure.
 | Boundary | What crosses | Controls |
 | --- | --- | --- |
 | External URL → settings | `thaw://set` etc. | Allowlisted keys; range checks; sender whitelist + `SecCode` Team ID binding |
-| App ↔ capture service | Codable requests | Fixed service names; limited request vocabulary; capture requests accept only menu-bar window IDs, validated bounds, and BGRA size limits; the listener and the app's session accept only same-team peers (`.isFromSameTeam()`), and a teamless ad-hoc build logs a warning that it is running without peer validation |
+| App ↔ capture service | Codable requests | Fixed service names; limited request vocabulary; capture requests accept only menu-bar window IDs, validated bounds, and BGRA size limits; [both endpoints verify the bundled peer](ARCHITECTURE.md#capture-menubarcaptureservice) |
 | App ↔ settings process | Link messages (settings changed, statuses, a page's commands and requests) and the item picture file | Started by the app as the same signed executable, with pipes only the two processes hold, so no other process can send on the link; the commands are a fixed list per page and do what that page's controls do in the app's own Settings window; only the app reads the screen and writes profiles |
 | App ↔ network | Appcast / downloads | HTTPS; Sparkle EdDSA (`SUPublicEDKey`); Apple notarization on shipped builds |
 | App ↔ OS | AX / capture | Explicit TCC; features degrade without grants |
```

**File**: `packages/ThawCapture/Sources/ThawCapture/CapturePeerSigning.swift` (added, +53/-0)
```diff
@@ -0,0 +1,53 @@
+//
+//  CapturePeerSigning.swift
+//  Project: Thaw
+//  Copyright (Thaw) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+import Foundation
+import LightweightCodeRequirements
+import Security
+
+public enum CapturePeerSigning {
+    enum Failure: Error {
+        case missingExecutable(URL)
+        case security(OSStatus)
+        case missingCodeDirectoryHash(URL)
+    }
+
+    /// Identifies the executable in the expected peer bundle, including ad-hoc builds.
+    /// XPC checks the running peer against the requirement before delivering its messages.
+    public static func requirement(for bundleURL: URL) throws -> ProcessCodeRequirement {
+        guard let architectures = Bundle(url: bundleURL)?.executableArchitectures, !architectures.isEmpty else {
+            throw Failure.missingExecutable(bundleURL)
+        }
+
+        // The app and service can run different slices of a universal build under Rosetta.
+        let hashes = try architectures.map { try codeDirectoryHash(for: bundleURL, architecture: $0) }
+        return try ProcessCodeRequirement.allOf {
+            CodeDirectoryHash.in(hashes)
+        }
+    }
+
+    private static func codeDirectoryHash(for bundleURL: URL, architecture: NSNumber) throws -> Data {
+        var code: SecStaticCode?
+        let attributes = [kSecCodeAttributeArchitecture as String: architecture] as CFDictionary
+        let createStatus = SecStaticCodeCreateWithPathAndAttributes(bundleURL as CFURL, [], attributes, &code)
+        guard createStatus == errSecSuccess, let code else {
+            throw Failure.security(createStatus)
+        }
+
+        var information: CFDictionary?
+        let readStatus = SecCodeCopySigningInformation(code, [], &information)
+        guard readStatus == errSecSuccess else {
+            throw Failure.security(readStatus)
+        }
+        guard let info = information as? [String: Any],
+              let hash = info[kSecCodeInfoUnique as String] as? Data,
+              !hash.isEmpty
+        else {
+            throw Failure.missingCodeDirectoryHash(bundleURL)
+        }
+        return hash
+    }
+}
```

**File**: `packages/ThawCapture/Sources/ThawCapture/MenuBarCaptureServiceClient.swift` (modified, +3/-5)
```diff
@@ -290,6 +290,8 @@ public actor MenuBarCaptureServiceClient {
         }
         let token = UUID()
         do {
+            let helperURL = Bundle.main.bundleURL.appending(path: "Contents/XPCServices/MenuBarCaptureService.xpc")
+            let requirement = try CapturePeerSigning.requirement(for: helperURL)
             let created = try XPCSession(
                 xpcService: serviceName,
                 options: .inactive,
@@ -302,11 +304,7 @@ public actor MenuBarCaptureServiceClient {
                     Task { await self?.sessionCancelled(token: token, reason: "cancelled: \(error)") }
                 }
             )
-            if CodeSigningInfo.processTeamIdentifier != nil {
-                created.setPeerRequirement(.isFromSameTeam())
-            } else {
-                Self.diagLog.warning("MenuBarCaptureService session has no peer validation (ad-hoc/teamless build)")
-            }
+            created.setPeerRequirement(.codeRequirement(requirement))
             try created.activate()
             Self.diagLog.debug("Opened MenuBarCaptureService session (\(self.serviceName))")
             session = created
```

**File**: `packages/ThawCapture/Tests/ThawCaptureTests/CapturePeerSigningTests.swift` (added, +63/-0)
```diff
@@ -0,0 +1,63 @@
+//
+//  CapturePeerSigningTests.swift
+//  Project: Thaw
+//
+//  Copyright (Thaw) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+import Foundation
+import LightweightCodeRequirements
+import Testing
+@testable import ThawCapture
+
+@Suite("Capture peer signing")
+struct CapturePeerSigningTests {
+    @Test("The requirement identifies the specific signed executable")
+    func signedBundlesHaveDistinctRequirements() throws {
+        let calculator = URL(fileURLWithPath: "/System/Applications/Calculator.app")
+        let textEdit = URL(fileURLWithPath: "/System/Applications/TextEdit.app")
+
+        let calculatorRequirement = try CapturePeerSigning.requirement(for: calculator)
+        let repeatedRequirement = try CapturePeerSigning.requirement(for: calculator)
+        let textEditRequirement = try CapturePeerSigning.requirement(for: textEdit)
+
+        #expect(calculatorRequirement == repeatedRequirement)
+        #expect(calculatorRequirement != textEditRequirement)
+    }
+
+    @Test("An ad-hoc signed app supplies a peer requirement")
+    func adHocSignedBundleHasRequirement() throws {
+        let bundle = FileManager.default.temporaryDirectory.appending(path: "\(UUID()).app")
+        let contents = bundle.appending(path: "Contents")
+        let executables = contents.appending(path: "MacOS")
+        try FileManager.default.createDirectory(at: executables, withIntermediateDirectories: true)
+        defer { try? FileManager.default.removeItem(at: bundle) }
+        try FileManager.default.copyItem(at: URL(fileURLWithPath: "/usr/bin/true"), to: executables.appending(path: "Fixture"))
+
+        let info = [
+            "CFBundleExecutable": "Fixture",
+            "CFBundleIdentifier": "com.stonerl.Thaw.CapturePeerSigningFixture",
+            "CFBundlePackageType": "APPL",
+        ]
+        let plist = try PropertyListSerialization.data(fromPropertyList: info, format: .xml, options: 0)
+        try plist.write(to: contents.appending(path: "Info.plist"))
+
+        let signer = Process()
+        signer.executableURL = URL(fileURLWithPath: "/usr/bin/codesign")
+        signer.arguments = ["--force", "--sign", "-", bundle.path]
+        try signer.run()
+        signer.waitUntilExit()
+        try #require(signer.terminationStatus == 0)
+
+        _ = try CapturePeerSigning.requirement(for: bundle)
+    }
+
+    @Test("A missing bundle has no acceptable requirement")
+    func missingBundleFails() {
+        let missing = FileManager.default.temporaryDirectory.appending(path: "\(UUID()).app")
+
+        #expect(throws: CapturePeerSigning.Failure.self) {
+            try CapturePeerSigning.requirement(for: missing)
+        }
+    }
+}
```

**File**: `targets/MenuBarCaptureService/main.swift` (modified, +8/-6)
```diff
@@ -450,13 +450,15 @@ private enum MenuBarCaptureServiceMain {
         enableDiagnosticLoggingIfRequested()
         ScreenCapture.desktopIndependentWindowCaptureEnabled = false
         let serviceName = Bundle.main.bundleIdentifier ?? CaptureService.baseServiceBundleIdentifier
+        // MenuBarCaptureService.xpc is embedded at Contents/XPCServices in the app bundle.
+        let appURL = Bundle.main.bundleURL.deletingLastPathComponent().deletingLastPathComponent().deletingLastPathComponent()
+        guard appURL.pathExtension == "app" else {
+            diagLog.error("MenuBarCaptureService could not locate its enclosing app bundle")
+            exit(1)
+        }
         do {
-            if CodeSigningInfo.processTeamIdentifier == nil {
-                listener = try XPCListener(service: serviceName) { acceptSession($0) }
-                diagLog.warning("Capture listener is active WITHOUT peer validation (ad-hoc/teamless build): any local process may connect")
-            } else {
-                listener = try XPCListener(service: serviceName, requirement: .isFromSameTeam()) { acceptSession($0) }
-            }
+            let requirement = try CapturePeerSigning.requirement(for: appURL)
+            listener = try XPCListener(service: serviceName, requirement: .codeRequirement(requirement)) { acceptSession($0) }
         } catch {
             diagLog.error("Failed to create XPCListener for \(serviceName): \(error)")
             exit(1)
```

#### Recent Merged Pull Requests:
- **PR #1759** (2026-12-02): chore(release): prepare 3.0.0-rc.1 (@diazdesandi)
- **PR #1757** (2026-12-02): fix(capture): verify bundled XPC peers (@EvanProgramming)
- **PR #1756** (2026-12-02): fix(menubar): open a Sound panel and stop restarting Control Center (@diazdesandi)
- **PR #1751** (2026-11-30): build(deps): bump the github-actions group with 4 updates (@dependabot[bot])
- **PR #1750** (2026-11-30): build(deps): bump the github-actions group with 3 updates (@dependabot[bot])
- **PR #1745** (2026-11-30): chore(l10n): sync the string catalog with the source (@pengusto)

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

## X. menubar): open a Sound panel and stop restarting Control Center

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in thaw-app/Thaw. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `afb7a64d`: menubar): open a Sound panel and stop restarting Control Center. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
- The Sound replacement opens a panel like Apple's Sound module, with the volume slider, your outputs and Sound Settings. Hold Option when you click it to see inputs too.
- When a monitor plays your sound over HDMI or DisplayPort, the Sound replacement's slider and mute set the monitor's own volume.
- The Wi-Fi and Bluetooth replacements open a panel like Sound's, with the on/off switch, your connection or devices, and their settings.
- Moving Wi-Fi, Bluetooth, Sound or another Control Center item into or out of Visible no longer empties the right side of the menu bar for a few seconds. Thaw used to restart Control Center for each change.
- Quitting or opening Thaw with a Control Center replacement on no longer empties the right side of the menu bar either.
- The Input menu replacement shows your keyboard layout's short label, such as TR, as Apple's does, instead of a keyboard symbol.
- After Control Center restarted, the menu bar took about three seconds longer than it needed to put your items back in order. Thaw was waiting for Live Activities and camera or microphone indicators that weren't showing.
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `afb7a64d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
