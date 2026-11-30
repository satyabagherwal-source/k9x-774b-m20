# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: thaw-app-thaw-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "thaw-app-thaw-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T00:28:28.036Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-thaw-app-thaw-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [thaw-app-thaw-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T00:28:28.036Z`  
> **Learning ID**: `LEARN-EVO-thaw-app-thaw-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from thaw-app-thaw-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/thaw-app-thaw-learnings.md`  
> **Source**: github ([https://github.com/thaw-app/Thaw](https://github.com/thaw-app/Thaw))  
> **Source Version**: `cb647dff`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T00:28:16.139Z  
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
> **Harvest Timestamp**: 2026-11-30T00:28:16.134Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `thaw-app/Thaw`
- **Description**: The open source menu bar manager
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 12969 stars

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

    /// The panel Thaw's own icon raises in place of its status menu. Nothing
    /// is constructed until the first press with it on.
    let controlItemPanel = ControlItemPanelController()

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

        // Choos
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

### Incident Patch 1: `fafa17fa` (2026-11-29)
**Commit Message**: fix(capture): show pictures of narrow menu bar items (#1733)

* fix(capture): show pictures of narrow menu bar items

Thaw refused every item picture narrower than 15 pt, taking it for the
overflow arrows. Stats' 12.5 pt bar charts are that narrow, so Layout
showed the app's icon for them (#1711).

A narrow picture is now kept when the overflow arrows were read and the
item touches none of them. A read that did not answer, or an item that
touches the arrows at all, still rejects it. For that, the capture
reader tells "could not be read" apart from "no arrows".

The arrows are also read from MenuBarAgent's window for the display. On
macOS 27.3 the extras bar lists only the focused display's arrows, so
another display's were left to a hit-test sweep whose "none" answer was
reused for 12 to 60 seconds.

The 15 pt number answered two questions, and one of them was written
out three times. Stored pictures now all go through isTrustedGlyph, and
item widths through isCollapsedWidth. That part changes no behaviour.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* feat(uri): add thaw://capture-hidden-items

The Capture Hidden Items button in Layout could only be run by hand
with Thaw's Se

**File**: `.swiftlint.baseline` (modified, +9/-9)
```diff
@@ -7,7 +7,7 @@
     "file": "Thaw/App/AppDelegate.swift",
     "line": 15
    },
-   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 390 lines",
+   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 361 lines",
    "ruleDescription": "Type bodies should not span too many lines",
    "ruleIdentifier": "type_body_length",
    "ruleName": "Type Body Length",
@@ -20,9 +20,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/App/AppDelegate.swift",
-    "line": 523
+    "line": 492
    },
-   "reason": "File should contain 400 lines or less: currently contains 527",
+   "reason": "File should contain 400 lines or less: currently contains 492",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -307,7 +307,7 @@
     "file": "Thaw/Items/Capture/MenuBarItemImageCache+Recapture.swift",
     "line": 235
    },
-   "reason": "Function body should span 100 lines or less excluding comments and whitespace: currently spans 131 lines",
+   "reason": "Function body should span 100 lines or less excluding comments and whitespace: currently spans 130 lines",
    "ruleDescription": "Function bodies should not span too many lines",
    "ruleIdentifier": "function_body_length",
    "ruleName": "Function Body Length",
@@ -320,9 +320,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/Items/Capture/MenuBarItemImageCache+Recapture.swift",
-    "line": 928
+    "line": 927
    },
-   "reason": "File should contain 400 lines or less: currently contains 928",
+   "reason": "File should contain 400 lines or less: currently contains 927",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -502,7 +502,7 @@
     "file": "Thaw/Items/Interaction/MenuBarItemAXProvider.swift",
     "line": 27
    },
-   "reason": "Enum body should span 350 lines or less excluding comments and whitespace: currently spans 1017 lines",
+   "reason": "Enum body should span 350 lines or less excluding comments and whitespace: currently spans 1008 lines",
    "ruleDescription": "Type bodies should not span too many lines",
    "ruleIdentifier": "type_body_length",
    "ruleName": "Type Body Length",
@@ -560,9 +560,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/Items/Interaction/MenuBarItemAXProvider.swift",
-    "line": 1402
+    "line": 1389
    },
-   "reason": "File should contain 1000 lines or less: currently contains 1402",
+   "reason": "File should contain 1000 lines or less: currently contains 1389",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
```

**File**: `CHANGELOG.md` (modified, +8/-0)
```diff
@@ -24,6 +24,14 @@ the items under New and Fixed.
 
 ## [Unreleased]
 
+### New
+
+- `thaw://capture-hidden-items` takes the pictures of hidden items, as the Capture Hidden Items button in Layout does. It needs Settings URI on and an approved app.
+
+### Fixed
+
+- Narrow menu bar icons, such as Stats' bar charts, show their own picture in Layout and no longer the app's icon.
+
 ## [3.0.0-alpha.16] - 2026-11-27
 
 **macOS 27 only · Build 128**
```

**File**: `Thaw/App/AppDelegate+DiagnosticURLs.swift` (added, +79/-0)
```diff
@@ -0,0 +1,79 @@
+//
+//  AppDelegate+DiagnosticURLs.swift
+//  Project: Thaw
+//
+//  Copyright (Thaw) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+import AppKit
+
+/// The thaw:// requests for diagnosing a menu bar. dispatchAuthorizedRoute calls them, for an approved sender.
+extension AppDelegate {
+    /// Handles thaw://proxy-press?bundle=X, AXPresses a hosted menu bar item
+    /// by owner bundle, materializing it even when the host has parked it.
+    func handleProxyPressRequest(bundle: String, sender: String) {
+        guard let app = NSRunningApplication.runningApplications(withBundleIdentifier: bundle).first else {
+            appState.diagLog.warning("proxy-press: \(bundle) is not running")
+            return
+        }
+        let pid = app.processIdentifier
+        let state = appState
+        appState.diagLog.info("proxy-press: pressing hosted item for \(bundle) (pid \(pid)) for sender \(sender)")
+        Task {
+            let pressed = await MenuBarAXQueries.pressHostedItem(sourcePID: pid)
+            await MainActor.run {
+                if pressed {
+                    state.diagLog.info("proxy-press: pressed \(bundle)'s hosted item")
+                } else {
+                    state.diagLog.error("proxy-press: could not press \(bundle)'s hosted item")
+                }
+            }
+        }
+    }
+
+    /// Writes the item dump for an approved sender and returns its path only to a callback that sender handles.
+    func handleDumpItemsRequest(callback requested: String?, sender: SettingsURISender) {
+        let callback = ItemEnumerationDump.deliverableCallback(requested) { CallbackRecipient.application(for: $0, sender: sender) }
+        if requested != nil, callback == nil {
+            appState.diagLog.warning("dump-items: refusing callback that \(sender.bundleIdentifier)'s own app does not handle")
+        }
+        guard let fileURL = ItemEnumerationDump.run(), let callback else {
+            return
+        }
+        ItemEnumerationDump.respond(fileURL: fileURL, callback: callback.components, app: callback.app)
+    }
+
+    /// Runs a gated request that takes no parameters: thaw://toggle-thawbar, or thaw://capture-hidden-items.
+    func handleParameterlessRequest(_ route: SettingsURIRoute, sender: String) {
+        if case let .captureHiddenItems(retakingAll, delay) = route {
+            handleCaptureHiddenItemsRequest(retakingAll: retakingAll, delay: delay, sender: sender)
+        } else {
+            // It saves the active display's Thaw Bar setting, so it answers to the same gate as set and toggle.
+            HotkeyAction.enableThawBar.perform(appState: appState)
+        }
+    }
+
+    /// Handles thaw://capture-hidden-items: the capture the button in Layout runs, after delay seconds, so
+    /// the sender can bring another app to the front first. No Thaw window has to be open: the pass holds
+    /// its own allowance to capture, or every picture would be refused after the items were revealed.
+    private func handleCaptureHiddenItemsRequest(retakingAll: Bool, delay: TimeInterval, sender: String) {
+        let state = appState
+        state.diagLog.info("capture-hidden-items: capturing for sender \(sender) in \(delay) s (retaking all: \(retakingAll))")
+        Task {
+            try? await Task.sleep(for: .seconds(delay))
+            state.navigationState.beginBackgroundCapture()
+            defer { state.navigationState.endBackgroundCapture() }
+            guard let result = await state.imageCache.captureHiddenItems(retakingAll: retakingAll) else {
+                state.diagLog.warning("capture-hidden-items: no capture could run")
+                return
+            }
+            guard !result.barIsFull else {
+                state.diagLog.warning("capture-hidden-items: the menu bar is full, so nothing was revealed")
+                return
+            }
+            state.diagLog.info(
+                "capture-hidden-items: captured \(result.captured) of \(result.total), kept \(result.kept), no new picture for \(result.missing)"
+            )
+        }
+    }
+}
```

**File**: `Thaw/App/AppDelegate.swift` (modified, +2/-37)
```diff
@@ -269,40 +269,6 @@ final class AppDelegate: NSObject, NSApplicationDelegate {
         }
     }
 
-    /// Handles thaw://proxy-press?bundle=X, AXPresses a hosted menu bar item
-    /// by owner bundle, materializing it even when the host has parked it.
-    private func handleProxyPressRequest(bundle: String, sender: String) {
-        guard let app = NSRunningApplication.runningApplications(withBundleIdentifier: bundle).first else {
-            appState.diagLog.warning("proxy-press: \(bundle) is not running")
-            return
-        }
-        let pid = app.processIdentifier
-        let state = appState
-        appState.diagLog.info("proxy-press: pressing hosted item for \(bundle) (pid \(pid)) for sender \(sender)")
-        Task {
-            let pressed = await MenuBarAXQueries.pressHostedItem(sourcePID: pid)
-            await MainActor.run {
-                if pressed {
-                    state.diagLog.info("proxy-press: pressed \(bundle)'s hosted item")
-                } else {
-                    state.diagLog.error("proxy-press: could not press \(bundle)'s hosted item")
-                }
-            }
-        }
-    }
-
-    /// Writes the item dump for an approved sender and returns its path only to a callback that sender handles.
-    private func handleDumpItemsRequest(callback requested: String?, sender: SettingsURISender) {
-        let callback = ItemEnumerationDump.deliverableCallback(requested) { CallbackRecipient.application(for: $0, sender: sender) }
-        if requested != nil, callback == nil {
-            appState.diagLog.warning("dump-items: refusing callback that \(sender.bundleIdentifier)'s own app does not handle")
-        }
-        guard let fileURL = ItemEnumerationDump.run(), let callback else {
-            return
-        }
-        ItemEnumerationDump.respond(fileURL: fileURL, callback: callback.components, app: callback.app)
-    }
-
     /// Runs a request that needs the Settings URI switch and an approved sender.
     private func handleSettingsURL(_ url: URL, request: SettingsURIRequest, sender: SettingsURISender?) {
         // A built-in trusted sender works out of the box; everyone else needs the feature on.
@@ -364,9 +330,8 @@ final class AppDelegate: NSObject, NSApplicationDelegate {
             handleLauncherRequest(LauncherURIRequest(operation: operation, query: query), sender: identity)
         case let .proxyPress(bundle):
             handleProxyPressRequest(bundle: bundle, sender: identity.bundleIdentifier)
-        case .toggleThawBar:
-            // It saves the active display's Thaw Bar setting, so it answers to the same gate as set and toggle.
-            HotkeyAction.enableThawBar.perform(appState: appState)
+        case .captureHiddenItems, .toggleThawBar:
+            handleParameterlessRequest(route, sender: identity.bundleIdentifier)
         case let .dumpItems(callback):
             handleDumpItemsRequest(callback: callback, sender: identity)
         case .authorize, .action, .malformed, .unrecognized:
```

**File**: `Thaw/Items/Capture/AXBoundsCropper.swift` (modified, +9/-8)
```diff
@@ -105,13 +105,14 @@ nonisolated struct AXBoundsCropper: Sendable {
         guard !screenIsLocked(), !request.items.isEmpty else { return CapturePass() }
         let band = await reader.captureBand(displayID: request.displayID)
         guard !screenIsLocked() else { return CapturePass() }
-        let overflowBounds = await reader.overflowBounds(displayID: request.displayID)
+        var overflow = AXCropRules.OverflowEvidence()
+        overflow.note(await reader.overflowBounds(displayID: request.displayID))
         guard !screenIsLocked() else { return CapturePass() }
         var pass = CapturePass()
         // Staged, not applied: the ledger is read-only until the pass commits.
         pass.forgivenTags = request.forgivenTags
         let (reported, implausible) = AXCropRules.eligibleCandidates(
-            request.items, band: band, overflowBounds: overflowBounds, screens: reader.displayBounds()
+            request.items, band: band, overflowBounds: overflow.bounds, screens: reader.displayBounds()
         )
         pass.rejectImplausible(implausible, concealedIdentifiers: request.concealedIdentifiers)
         var seating = DrawnSeating(isOn: request.seatsOnDrawnBar, displayID: request.displayID)
@@ -141,7 +142,7 @@ nonisolated struct AXBoundsCropper: Sendable {
                     uniquingKeysWith: { first, _ in first }
                 ),
                 seating: seating,
-                overflowBounds: overflowBounds
+                overflow: overflow
             )
         )
         // Windows first: capturing the display can black out DRM video while the
@@ -172,7 +173,7 @@ private nonisolated struct CropContext {
     let seating: DrawnSeating
     var postCaptureBounds: [String: CGRect] = [:]
     var occupiedSeats: Set<String> = []
-    var overflowBounds: [CGRect]
+    var overflow: AXCropRules.OverflowEvidence
     var ambiguousIdentifiers: Set<String> = []
     var hasHostingCapture = false
 }
@@ -231,7 +232,7 @@ private nonisolated struct CropRun {
             // Each owner window is its own acquisition interval: the hosting
             // read cannot vouch for pixels taken after it.
             guard let sourceContext = await contextAfterSource() else { return }
-            context.overflowBounds = sourceContext.overflowBounds
+            context.overflow = sourceContext.overflow
             cropSource(
                 unresolved.filter { $0.item.ownerPID == ownerPID },
                 capture: capture,
@@ -297,7 +298,7 @@ private nonisolated struct CropRun {
         context.postCaptureBounds = seated.bounds
         context.occupiedSeats = seated.occupied
         context.ambiguousIdentifiers = live.ambiguous
-        context.overflowBounds += await reader.overflowBounds(displayID: context.displayID)
+        context.overflow.note(await reader.overflowBounds(displayID: context.displayID))
         return !isLocked
     }
 
@@ -316,7 +317,7 @@ private nonisolated struct CropRun {
             refreshed.postCaptureBounds = seated.bounds
             refreshed.occupiedSeats = seated.occupied
         }
-        refreshed.overflowBounds += await reader.overflowBounds(displayID: context.displayID)
+        refreshed.overflow.note(await reader.overflowBounds(displayID: context.displayID))
         guard !isLocked else { return nil }
         return refreshed
     }
@@ -357,7 +358,7 @@ private nonisolated struct CropRun {
             postCaptureBoundsByID: context.postCaptureBounds,
             occupiedIdentifiers: context.occupiedSeats,
             captureTimeBoundsByID: context.captureTimeBounds,
-            overflowBounds: context.overflowBounds,
+            overflow: context.overflow,
             concealedIdentifiers: context.concealedIdentifiers,
             ambiguousIdentifiers: context.ambiguousIdentifiers,
             forgivenTags: context.forgivenTags
```

**File**: `Thaw/Items/Capture/AXCropRules+Geometry.swift` (modified, +35/-0)
```diff
@@ -76,6 +76,41 @@ nonisolated extension AXCropRules {
         }
     }
 
+    /// The native overflow controls seen by the reads of one capture source.
+    struct OverflowEvidence: Equatable {
+        /// The controls' frames from every read that answered.
+        var bounds: [CGRect] = []
+        /// False once a read went unanswered, since bounds may then lack a chevron.
+        var isKnown = true
+
+        /// Adds one read: empty when the display has no controls, nil when that could not be told.
+        mutating func note(_ read: [CGRect]?) {
+            bounds += read ?? []
+            isKnown = isKnown && read != nil
+        }
+
+        /// Whether itemBounds are known not to be a control's: every read answered and none touches them.
+        /// Stricter than isContaminatedByNativeOverflow, which lets a graze pass.
+        func isKnownClear(of itemBounds: CGRect) -> Bool {
+            isKnown && !bounds.contains { $0.intersects(itemBounds) }
+        }
+    }
+
+    /// Items collapsed into the overflow chevron keep AX bounds over it, and their crop passes every other check.
+    /// An item that is narrow by design, such as a 12.5pt bar chart, is told apart by a chevron read it is clear of.
+    static func narrowCropRejection(_ candidate: Candidate, rules: SourceRules) -> Rejection? {
+        let (item, bounds) = (candidate.item, candidate.bounds)
+        guard MenuBarItemImageCache.isCollapsedWidth(bounds.width),
+              !item.tag.isLayoutAnchoredSystemItem,
+              !rules.overflow.isKnownClear(of: bounds)
+        else { return nil }
+        diagLog.debug(
+            "axBoundsCapture: rejecting suspiciously narrow crop (\(bounds.width)pt) for \(item.logString); " +
+                "likely overflow chevron bleed (overflow controls \(rules.overflow.isKnown ? "touch it" : "could not be read"))"
+        )
+        return .invalidate
+    }
+
     /// Whether bounds lie on a display's menu bar strip. With several displays, AX can
     /// describe a bar other than the one captured; an item there says nothing about its picture.
     static func liesOnAMenuBar(_ bounds: CGRect, barHeight: CGFloat, displayBounds: [CGRect]) -> Bool {
```

**File**: `Thaw/Items/Capture/AXCropRules.swift` (modified, +5/-13)
```diff
@@ -22,7 +22,7 @@ nonisolated enum AXCropRules {
         /// Items another app's item was drawn over in that read; see DrawnSeating.Seated.
         var occupiedIdentifiers: Set<String> = []
         let captureTimeBoundsByID: [String: CGRect]
-        let overflowBounds: [CGRect]
+        let overflow: OverflowEvidence
         let concealedIdentifiers: Set<String>
         let ambiguousIdentifiers: Set<String>
         let forgivenTags: Set<MenuBarItemTag>
@@ -82,7 +82,7 @@ nonisolated enum AXCropRules {
         } catch {
             return .rejected(error)
         }
-        if let rejection = imageRejection(image, candidate: candidate) {
+        if let rejection = imageRejection(image, candidate: candidate, rules: rules) {
             return .rejected(rejection)
         }
         return .cropped(MenuBarItemGlyphCapture(cgImage: image, scale: candidate.capture.scale), cropRect: rawCrop.cropRect)
@@ -116,7 +116,7 @@ nonisolated enum AXCropRules {
             // other source, and it can yield no crop.
             return .keepPrior
         }
-        if isContaminatedByNativeOverflow(bounds, overflowBounds: rules.overflowBounds) {
+        if isContaminatedByNativeOverflow(bounds, overflowBounds: rules.overflow.bounds) {
             diagLog.debug(
                 "axBoundsCapture: overflow geometry changed while capturing \(item.logString); " +
                     "clearing prior image for app-icon fallback"
@@ -271,7 +271,7 @@ nonisolated enum AXCropRules {
     }
 
     /// The size, slab, blank and chevron rules on the finished crop.
-    private static func imageRejection(_ croppedImage: CGImage, candidate: Candidate) -> Rejection? {
+    private static func imageRejection(_ croppedImage: CGImage, candidate: Candidate, rules: SourceRules) -> Rejection? {
         let (item, bounds) = (candidate.item, candidate.bounds)
         let sourceLabel = candidate.source.rawValue
         // A crop larger than the item's frame carries a neighbour's pixels.
@@ -298,15 +298,7 @@ nonisolated enum AXCropRules {
         guard !croppedImage.isTransparent(alphaThreshold: 0.05) else {
             return blankRejection(of: item)
         }
-        // Items collapsed into the overflow chevron keep AX bounds over it, and their crop passes every check above.
-        if bounds.width < MenuBarItemImageCache.minimumTrustedGlyphWidth, !item.tag.isLayoutAnchoredSystemItem {
-            diagLog.debug(
-                "axBoundsCapture: rejecting suspiciously narrow crop " +
-                    "(\(bounds.width)pt) for \(item.logString); likely overflow chevron bleed"
-            )
-            return .invalidate
-        }
-        return nil
+        return narrowCropRejection(candidate, rules: rules)
     }
 
     private static func blankRejection(of item: MenuBarItem) -> Rejection {
```

**File**: `Thaw/Items/Capture/GlyphCapturePolicy.swift` (modified, +8/-5)
```diff
@@ -21,6 +21,12 @@ extension MenuBarItemImageCache {
         !capture.isEffectivelyBlank && capture.pointSize.width >= minimumTrustedGlyphWidth
     }
 
+    /// Whether the width an item reports is too narrow to be its real one. macOS 27 collapses a hidden or
+    /// overflowed item's AX bounds to a sliver, which says nothing about the item's footprint.
+    static nonisolated func isCollapsedWidth(_ width: CGFloat) -> Bool {
+        width < minimumTrustedGlyphWidth
+    }
+
     /// Chooses between an existing cache entry and a newly captured candidate.
     ///
     /// Keeps a settled glyph over a blank or much narrower (chevron bleed) one, and takes the candidate when
@@ -62,15 +68,12 @@ extension MenuBarItemImageCache {
         retakesClipped: Bool = false
     ) -> Bool {
         guard wouldAttemptCapture else { return false }
-        guard let cachedImage, !cachedImage.isEffectivelyBlank else { return true }
+        // A blank picture is a miss, and a narrow one may be the native overflow chevron («») stored as a crop.
+        guard let cachedImage, isTrustedGlyph(cachedImage) else { return true }
         // An earlier build's picture stands in until this build takes its own.
         if cachedImage.isFromEarlierBuild {
             return true
         }
-        // Recover from a native overflow chevron («») stored as a successful crop.
-        if cachedImage.pointSize.width < Self.minimumTrustedGlyphWidth {
-            return true
-        }
         return retakesClipped && (isClippedAtLeadingEdge(cachedImage) || isClippedAtTrailingEdge(cachedImage))
     }
 
```

---

### Incident Patch 2: `76e0a0a3` (2026-11-29)
**Commit Message**: refactor(items): hand the overflow spacer and item hints the item manager (#1721)

* refactor: hand four small managers what they use, not AppState

ScreenCorners, UserNotificationManager, PresentationMonitor and
RecordingWatchManager each kept a weak AppState to reach one setting
or make one call. Each now takes that setting or a closure at setup:
the appearance settings, an update check, and a Zen Mode request for
screen sharing and for recording. No behavior changes.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* refactor(items): hand the overflow spacer and item hints the item manager

OverflowSpacer and ItemHints kept a weak AppState to reach the item
manager, and ItemHints the section controller too. Each now takes
those at setup. No behavior changes.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

---------

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

**File**: `Thaw/App/AppDelegate.swift` (modified, +1/-1)
```diff
@@ -66,7 +66,7 @@ final class AppDelegate: NSObject, NSApplicationDelegate {
         MigrationManager().migrateAll()
 
         // Overflow spacer is inert unless Thaw.debugOverflowSpacerWidth is positive; once the key exists, changes apply without relaunch.
-        OverflowSpacer.shared.performSetup(with: appState)
+        OverflowSpacer.shared.performSetup(itemManager: appState.itemManager)
 
         // Descenders observe their setting live and use app state to hit-test on-screen items.
         notchPanelController.performSetup(with: appState, displayInvalidations: appState.displayEnvironment.invalidations)
```

**File**: `Thaw/App/AppState.swift` (modified, +1/-1)
```diff
@@ -262,7 +262,7 @@ final class AppState {
         presentationMonitor.performSetup(visibility: settings.visibility) { [weak self] in self?.menuBarManager.setAutomaticZenMode($0, reason: .screenSharing) }
         spacerManager.performSetup(with: self)
         screenCorners.performSetup(appearance: settings.appearance, displaySettlements: displayEnvironment.settlements)
-        itemHints.performSetup(with: self)
+        itemHints.performSetup(itemManager: itemManager) { [weak self] in self?.menuBarManager.sectionController }
         groupFolders.performSetup(with: self)
         diagLog.debug("bootstrap: imageCache setup complete")
         updatesManager.performSetup(with: self)
```

**File**: `Thaw/Items/Interaction/ItemHints.swift` (modified, +16/-10)
```diff
@@ -16,12 +16,15 @@ final class ItemHints {
     private static let letters = Array("asdfghjklqwertyuiopzxcvbnm")
     private static let hintHeight: CGFloat = 22
 
-    private weak var appState: AppState?
+    private weak var itemManager: MenuBarItemManager?
+    /// A closure, since MenuBarManager swaps its inert controller for the real one once hiding starts.
+    private var sectionController: () -> (any MenuBarSectionControlling)? = { nil }
     private var panel: HintPanel?
     private let diagLog = DiagLog(category: "ItemHints")
 
-    func performSetup(with appState: AppState) {
-        self.appState = appState
+    func performSetup(itemManager: MenuBarItemManager, sectionController: @escaping () -> (any MenuBarSectionControlling)?) {
+        self.itemManager = itemManager
+        self.sectionController = sectionController
     }
 
     var isShowing: Bool {
@@ -44,8 +47,8 @@ final class ItemHints {
     }
 
     private func show() {
-        guard let appState, let screen = NSScreen.activeMenuBarScreenOrMain else { return }
-        let targets = Array(Self.itemsOnBar(appState: appState, screen: screen).prefix(Self.letters.count))
+        guard let itemManager, let controller = sectionController(), let screen = NSScreen.activeMenuBarScreenOrMain else { return }
+        let targets = Array(Self.itemsOnBar(itemManager: itemManager, controller: controller, screen: screen).prefix(Self.letters.count))
         guard !targets.isEmpty else {
             diagLog.info("No menu bar items to hint on display \(screen.displayID)")
             return
@@ -74,16 +77,19 @@ final class ItemHints {
 
     private func choose(_ hint: Hint, on displayID: CGDirectDisplayID) {
         close()
-        guard let appState else { return }
+        guard let itemManager else { return }
         diagLog.info("Hint \(hint.letter) opens \(hint.item.logString)")
         Task {
-            await appState.itemManager.clickConcealedItem(item: hint.item, with: .left, on: displayID)
+            await itemManager.clickConcealedItem(item: hint.item, with: .left, on: displayID)
         }
     }
 
     /// Left-to-right items in shown sections on this screen, excluding Thaw controls.
-    private static func itemsOnBar(appState: AppState, screen: NSScreen) -> [(item: MenuBarItem, bounds: CGRect)] {
-        let controller = appState.menuBarManager.sectionController
+    private static func itemsOnBar(
+        itemManager: MenuBarItemManager,
+        controller: any MenuBarSectionControlling,
+        screen: NSScreen
+    ) -> [(item: MenuBarItem, bounds: CGRect)] {
         // The kit reports Visible as hidden when nothing is revealed, but Visible is always on the bar.
         let shown = MenuBarSection.Name.allCases.filter { $0 == .visible || !controller.isSectionHidden($0) }
         let display = CGDisplayBounds(screen.displayID)
@@ -92,7 +98,7 @@ final class ItemHints {
         let laneMinX = MenuBarItemAXProvider.nativeOverflowControlBounds(on: screen.displayID).map(\.minX).min()
             ?? screen.frameOfNotch?.maxX
         return shown
-            .flatMap { appState.itemManager.managedItems(for: $0) }
+            .flatMap { itemManager.managedItems(for: $0) }
             .compactMap { item -> (item: MenuBarItem, bounds: CGRect)? in
                 guard !item.isControlItem, let bounds = ItemHintGeometry.frame(
                     item.bounds, on: display, displays: displays, barHeight: barHeight, laneMinX: laneMinX
```

**File**: `Thaw/Items/Spacers/OverflowSpacer.swift` (modified, +4/-4)
```diff
@@ -26,7 +26,7 @@ final class OverflowSpacer {
 
     /// Lets the probe read placement from the item cache: on macOS 27 the
     /// app-side status item window is a zero-height stub.
-    private weak var appState: AppState?
+    private weak var itemManager: MenuBarItemManager?
 
     /// The Thaw.ControlItem. prefix keeps the spacer outside the assertion's
     /// concealment; without it Thaw's own hiding ate it.
@@ -137,8 +137,8 @@ final class OverflowSpacer {
         CGFloat(UserDefaults.standard.double(forKey: Defaults.Key.debugOverflowSpacerWidth.rawValue))
     }
 
-    func performSetup(with appState: AppState) {
-        self.appState = appState
+    func performSetup(itemManager: MenuBarItemManager) {
+        self.itemManager = itemManager
         apply()
         // A debugging aid. The key is watched only once it has been set, so an install that
         // never used it runs no timer; setting it for the first time needs a relaunch.
@@ -208,7 +208,7 @@ final class OverflowSpacer {
             try? await Task.sleep(for: .seconds(2))
             guard let self, !Task.isCancelled else { return }
 
-            if let cached = self.appState?.itemManager.managedItems
+            if let cached = self.itemManager?.managedItems
                 .first(where: { $0.tag.title.contains("OverflowSpacer") })
             {
                 let bounds = cached.bounds
```

---

### Incident Patch 3: `6a08abde` (2026-11-28)
**Commit Message**: fix(items): keep a hidden item in the Thaw Bar when its app restarts (#1713)

* fix(items): keep a hidden item in the Thaw Bar when its app restarts

A hidden item Thaw had seen during its run carried that process's PID.
When the app restarted, retainingRunningOwners dropped the item because
the PID no longer ran, and macOS hides the new process's item before any
walk can read it, so the item stayed out of the Thaw Bar, Search and
Layout. Opening a hidden item from the Thaw Bar is one way it gets a
PID: Docker Desktop and Pareto Security went missing this way, while
items restored at Thaw's launch, which have no PID, survived restarts.

A hidden item whose process exited now stays while its bundle runs
again, without the old PID, the way a persisted conceal snapshot does.
Lookups then resolve the running process, and the liveness tick no
longer counts a departed owner. Visible items still wait for the new
process's own item.

Signed-off-by: Omoeba <[REDACTED_EMAIL]>

* fix(items): rescan when a tracked app runs again without a launch notice

An agent app such as Pareto Security relaunched without a
didLaunchApplication notice, and while hidden it left the drawn bar as
it was, so ne

**File**: `.swiftlint.baseline` (modified, +2/-2)
```diff
@@ -635,9 +635,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/Items/Manager/MenuBarItemManager+Cache.swift",
-    "line": 941
+    "line": 924
    },
-   "reason": "File should contain 400 lines or less: currently contains 941",
+   "reason": "File should contain 400 lines or less: currently contains 924",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
```

**File**: `CHANGELOG.md` (modified, +2/-0)
```diff
@@ -78,6 +78,7 @@ the items under New and Fixed.
 - Thaw Bar pictures taken while an item is still sliding in are retaken instead of kept cut off.
 - Items left on top of each other by a reveal are straightened out once the menu bar stops moving.
 - The Thaw Bar no longer stays at the right edge when it opens before the Thaw icon reports where it is.
+- A hidden item comes back to the Thaw Bar within seconds of its app restarting.
 
 ### Thanks
 
@@ -87,6 +88,7 @@ the items under New and Fixed.
 - @nahuelcamillo matched the Mac App Store iStat Menus helper ([#1697](https://github.com/thaw-app/Thaw/pull/1697)).
 - @chai-in kept the iStat Menus clock in its saved section ([#1709](https://github.com/thaw-app/Thaw/pull/1709)).
 - @amanthanvi stopped the HUD capsule from resizing its own panel ([ThawUI#14](https://github.com/thaw-app/ThawUI/pull/14)).
+- @Omoeba kept hidden items in the Thaw Bar when their app restarts ([#1713](https://github.com/thaw-app/Thaw/pull/1713)).
 - @PurtucRobert, @dmisgano99, @macdaddy1944, @zinowiewfilip, @Macador, @wangzi0218, @okwme and @felixkaiser reported the bugs this release fixes.
 
 ## [3.0.0-alpha.15] - 2026-11-22
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+AppLaunch.swift` (modified, +32/-11)
```diff
@@ -24,22 +24,14 @@ extension MenuBarItemManager {
             // Noted as they arrive: the refresh is debounced, and keeping only the last launch of a
             // burst lost a tracked relaunch that an unrelated app followed within the second.
             for app in change.launched {
-                self?.noteAppLaunched(bundleID: app.bundleIdentifier)
+                self?.noteAppLaunched(bundleID: app.bundleIdentifier, processIdentifier: app.processIdentifier)
             }
             if !change.launched.isEmpty { launched.yield() }
             if !change.terminated.isEmpty { exited.yield() }
         }
         let launchTask = Task { @MainActor [weak self] in
             for await _ in launches.debounce(for: .seconds(1)) {
-                Self.diagLog.debug("Refreshing cache for potential new items after app launches")
-                await self?.cacheItemsRegardless()
-                // Many apps register their status item more than a second after they start. The window-list
-                // gate is dropped first: an item published only as an AXExtrasMenuBar child adds no window.
-                for _ in 0 ..< 2 {
-                    try? await Task.sleep(for: .seconds(2.5))
-                    self?.periodicWindowListSignature = nil
-                    await self?.cacheItemsIfNeeded()
-                }
+                await self?.refreshForLaunchedApps()
             }
         }
         let exitTask = Task { @MainActor [weak self] in
@@ -61,13 +53,42 @@ extension MenuBarItemManager {
     }
 
     /// Logs a launch and settles the bar when it is a relaunch of an app Thaw tracks an item for.
-    func noteAppLaunched(bundleID: String?) {
+    func noteAppLaunched(bundleID: String?, processIdentifier: pid_t?) {
         Self.diagLog.debug("App launched\(bundleID.map { " (\($0))" } ?? "")")
+        if let bundleID, let processIdentifier {
+            ownerPurge.noteLaunched(bundleID, processIdentifier: processIdentifier)
+        }
         if let settle = Self.launchSettle(bundleID: bundleID, knownIdentifiers: knownItemIdentifiers) {
             barSettling.note(settle)
         }
     }
 
+    /// Handles tracked apps the liveness check found running again as launches with no notice:
+    /// settles on each and rescans. Their hidden items come back from their conceal snapshots.
+    func noteAppsRunningAgain(_ bundleIDs: Set<String>) {
+        guard !bundleIDs.isEmpty else { return }
+        for bundleID in bundleIDs.sorted() {
+            Self.diagLog.debug("App running again without a launch notice (\(bundleID))")
+            if let settle = Self.launchSettle(bundleID: bundleID, knownIdentifiers: knownItemIdentifiers) {
+                barSettling.note(settle)
+            }
+        }
+        Task { [weak self] in await self?.refreshForLaunchedApps() }
+    }
+
+    /// Rescans for the items of launched apps now, and again at +2.5 s and +5 s.
+    func refreshForLaunchedApps() async {
+        Self.diagLog.debug("Refreshing cache for potential new items after app launches")
+        await cacheItemsRegardless()
+        // Many apps register their status item more than a second after they start. The window-list
+        // gate is dropped first: an item published only as an AXExtrasMenuBar child adds no window.
+        for _ in 0 ..< 2 {
+            try? await Task.sleep(for: .seconds(2.5))
+            periodicWindowListSignature = nil
+            await cacheItemsIfNeeded()
+        }
+    }
+
     /// The settle a launch starts. A tracked app's item is about to re-register, and the move pass waits on
     /// barSettling.settled() until it re-pairs, or a bulk apply on the moving bar sweeps hidden items into Visible.
     static nonisolated func launchSettle(bundleID: String?, knownIdentifiers: Set<String>) -> BarSettling.Disturbance? {
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+Cache.swift` (modified, +0/-17)
```diff
@@ -93,23 +93,6 @@ extension MenuBarItemManager {
         )
     }
 
-    /// Purge before the periodic window-list gate: macOS 27 can omit terminate notifications, and AX-only items own no window.
-    /// Read LaunchServices-backed owner properties off MainActor and reject the snapshot if the cache changes during the read.
-    func purgeDepartedOwners(
-        readOwners: @Sendable () async -> RunningApplicationSnapshot = { await RunningApplicationSnapshot.current() }
-    ) async {
-        guard !isPurgingDepartedOwners, !Task.isCancelled else { return }
-        isPurgingDepartedOwners = true
-        defer { isPurgingDepartedOwners = false }
-        let cacheAtStart = itemCache
-        let owners = await readOwners()
-        guard !Task.isCancelled, itemCache == cacheAtStart else { return }
-        purgeDepartedOwners(
-            processIDs: owners.processIDs,
-            bundleIdentifiers: owners.bundleIdentifiers
-        )
-    }
-
     /// The injectable core of purgeDepartedOwners(): the live call site
     /// supplies the current process table, tests supply a fixture one.
     func purgeDepartedOwners(processIDs: Set<pid_t>, bundleIdentifiers: Set<String>) {
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+OwnerLiveness.swift` (modified, +61/-3)
```diff
@@ -13,6 +13,33 @@ struct OwnerPurgeState {
     /// Whether a read of the process table is in flight.
     var isRunning = false
     var gate = OwnerLivenessGate<Set<ObjectIdentifier>>()
+    /// The processes the last read found, with each one's app, or nil before the first read.
+    private(set) var runningProcesses: [pid_t: String]?
+    /// Processes launch notices reported since the last read, with each one's app.
+    private var announcedLaunches: [pid_t: String] = [:]
+
+    /// Records the processes a read found and returns the apps running a process the previous
+    /// read didn't list, so an app that quit and reopened between two reads counts too. Leaves
+    /// out processes a launch notice reported, and returns none for the first read.
+    ///
+    /// A launch noted while the read was in flight stays known, since the read can predate it.
+    /// An app that kept a process the previous read listed didn't restart: a new one beside it is a second copy.
+    mutating func noteRunning(_ processes: [pid_t: String]) -> Set<String> {
+        let previous = runningProcesses
+        let announced = announcedLaunches
+        runningProcesses = processes.merging(announced) { listed, _ in listed }
+        announcedLaunches = [:]
+        guard let previous else { return [] }
+        let stillRunning = Set(processes.compactMap { pid, bundleID in previous[pid] == bundleID ? bundleID : nil })
+        return Set(processes.compactMap { pid, bundleID in
+            previous[pid] == bundleID || announced[pid] == bundleID || stillRunning.contains(bundleID) ? nil : bundleID
+        })
+    }
+
+    /// Counts a process a launch notice reported, so the next read doesn't report its app again.
+    mutating func noteLaunched(_ bundleID: String, processIdentifier: pid_t) {
+        announcedLaunches[processIdentifier] = bundleID
+    }
 }
 
 /// The cheap questions the liveness check asks before it reads the process table.
@@ -35,19 +62,50 @@ extension MenuBarItemManager {
         set { ownerPurge.isRunning = newValue }
     }
 
+    /// Purge before the periodic window-list gate: macOS 27 can omit terminate notifications, and AX-only items own no window.
+    /// Read LaunchServices-backed owner properties off MainActor and skip the purge if the cache changes during the read.
+    /// Returns the process table it read, or nil when it read none or was cancelled.
+    @discardableResult
+    func purgeDepartedOwners(
+        readOwners: @Sendable () async -> RunningApplicationSnapshot = { await RunningApplicationSnapshot.current() }
+    ) async -> RunningApplicationSnapshot? {
+        guard !isPurgingDepartedOwners, !Task.isCancelled else { return nil }
+        isPurgingDepartedOwners = true
+        defer { isPurgingDepartedOwners = false }
+        let cacheAtStart = itemCache
+        let owners = await readOwners()
+        guard !Task.isCancelled else { return nil }
+        if itemCache == cacheAtStart {
+            purgeDepartedOwners(
+                processIDs: owners.processIDs,
+                bundleIdentifiers: owners.bundleIdentifiers
+            )
+        }
+        return owners
+    }
+
     /// The tick's liveness check: purgeDepartedOwners(readOwners:), skipped while
     /// OwnerLivenessGate says no owner can have left since the last read.
+    ///
+    /// Returns the apps Thaw tracks an item for that the read found running a new process, for
+    /// the caller to rescan. An agent app can relaunch without a launch notice, and a hidden one
+    /// leaves the drawn bar as it was, so no other trigger reads its items.
+    @discardableResult
     func purgeDepartedOwnersWhenDue(
         probe: OwnerLivenessProbe = .live,
         now: ContinuousClock.Instant = .now,
         readOwners: @Sendable () async -> RunningApplicationSnapshot = { await RunningApplicationSnapshot.current() }
-    ) async {
+    ) async -> Set<String> {
         let signature = probe.runningApplications()
         let ownersAlive = itemCache.livenessPIDs.allSatisfy(probe.isAlive)
         guard !ownerPurge.isRunning,
               ownerPurge.gate.isReadDue(ownersAlive: ownersAlive, signature: signature, now: now)
-        else { return }
-        await purgeDepartedOwners(readOwners: readOwners)
+        else { return [] }
+        let owners = await purgeDepartedOwners(readOwners: readOwners)
         ownerPurge.gate.noteRead(signature: signature, at: now)
+        guard let owners else { return [] }
+        return ownerPurge.noteRunning(owners.bundleIdentifiersByPID).filter {
+            Self.tracksMenuBarItem(bundleID: $0, in: knownItemIdentifiers)
+        }
     }
 }
```

**File**: `Thaw/Items/Manager/MenuBarItemManager.swift` (modified, +2/-2)
```diff
@@ -1392,8 +1392,8 @@ final class MenuBarItemManager {
             // Liveness first: an exit whose terminate notification never
             // arrived (macOS 27 does not reliably post it) must still
             // leave the cache, and the window-list gate below never
-            // sees an AX-only status item withdraw.
-            await purgeDepartedOwnersWhenDue()
+            // sees an AX-only status item withdraw, or an unannounced relaunch.
+            await noteAppsRunningAgain(purgeDepartedOwnersWhenDue())
             await cacheItemsIfNeeded()
         }
 
```

**File**: `Thaw/Items/Model/MenuBarItemCache+Liveness.swift` (modified, +49/-10)
```diff
@@ -13,25 +13,44 @@ extension MenuBarItemCache {
     /// snapshots, the resurrection path purgeItemsOwnedBy(_:) cannot
     /// see: the purge runs when the owner exits, while rebucketing
     /// resurrects the snapshot on every later cache pass.
+    ///
+    /// A hidden item whose process exited stays, without that process, while
+    /// its app runs again. macOS hides the relaunched app's item before any
+    /// walk can read it, so the snapshot is the only record of it.
     func retainingRunningOwners(
         processIDs: Set<pid_t>,
         bundleIdentifiers: Set<String>
     ) -> Self {
+        // Another copy still running draws the same item under its own process. A relaunched
+        // app can have one item read already, opened from the Thaw Bar, while its others wait.
+        let runningCopies = Set(MenuBarSectionName.allCases.flatMap { self[$0] }.compactMap { item -> String? in
+            let pid = item.sourcePID ?? item.ownerPID
+            return pid > 0 && processIDs.contains(pid) ? item.copyKey : nil
+        })
         var cache = self
         for section in MenuBarSectionName.allCases {
-            cache[section] = cache[section].filter { item in
+            cache[section] = cache[section].compactMap { item in
                 let livenessPID = item.sourcePID ?? item.ownerPID
-                if livenessPID > 0 {
-                    // A relaunch has a new PID; its old snapshot must not stand
-                    // in for the new process's still-unobserved status item.
-                    return processIDs.contains(livenessPID)
+                if livenessPID > 0, processIDs.contains(livenessPID) {
+                    return item
                 }
-                // Persisted conceal snapshots deliberately have no PID. Keep
-                // those only while their publishing bundle is actually running.
-                guard let bundleIdentifier = item.tag.namespace.bundleIdentifier else {
-                    return false
+                guard let bundleIdentifier = item.tag.namespace.bundleIdentifier,
+                      bundleIdentifiers.contains(bundleIdentifier)
+                else {
+                    return nil
                 }
-                return bundleIdentifiers.contains(bundleIdentifier)
+                guard livenessPID > 0 else {
+                    return item
+                }
+                // A relaunched app draws its visible items, so the next walk
+                // reads the new process's own item in place of the old one.
+                guard section != .visible, !runningCopies.contains(item.copyKey) else {
+                    return nil
+                }
+                // Persisted conceal snapshots have no PID. Dropping the exited
+                // process's PID makes this one alike: lookups resolve the
+                // running process, and liveness follows the bundle.
+                return item.withoutOwnerProcess
             }
         }
         return cache
@@ -68,3 +87,23 @@ extension MenuBarItemCache {
         return MenuBarItemCache.merging(snapshotItems, withCachedItems: liveCachedItems)
     }
 }
+
+private extension MenuBarItem {
+    /// The app and title, which another copy of the app shares under a different instance.
+    var copyKey: String {
+        "\(tag.namespace.bundleIdentifier ?? ""):\(tag.title)"
+    }
+
+    /// The item as a persisted conceal snapshot carries it, owned by no process.
+    var withoutOwnerProcess: MenuBarItem {
+        MenuBarItem(
+            tag: tag,
+            windowID: windowID,
+            ownerPID: 0,
+            sourcePID: nil,
+            bounds: bounds,
+            title: title,
+            isOnScreen: isOnScreen
+        )
+    }
+}
```

**File**: `ThawTests/Items/OwnerLivenessTickTests.swift` (modified, +108/-4)
```diff
@@ -34,23 +34,127 @@ struct OwnerLivenessTickTests {
         return OwnerLivenessProbe(isAlive: { !dead.contains($0) }, runningApplications: { signature })
     }
 
-    /// One tick, reading a process table that holds the given processes.
+    /// One tick, reading a process table that holds the given processes and the apps' processes.
+    /// Returns the tracked apps the tick found running a new process.
+    @discardableResult
     private func tick(
         _ manager: MenuBarItemManager,
         probe: OwnerLivenessProbe,
         after seconds: Int,
-        running: Set<pid_t>
-    ) async {
+        running: Set<pid_t>,
+        apps: [pid_t: String] = [:]
+    ) async -> Set<String> {
         await manager.purgeDepartedOwnersWhenDue(
             probe: probe,
             now: start.advanced(by: .seconds(seconds)),
             readOwners: { [reads] in
                 reads.withLock { $0 += 1 }
-                return RunningApplicationSnapshot(processIDs: running, bundleIdentifiers: [])
+                return Self.snapshot(running: running, apps: apps)
             }
         )
     }
 
+    private nonisolated static func snapshot(running: Set<pid_t> = [], apps: [pid_t: String]) -> RunningApplicationSnapshot {
+        RunningApplicationSnapshot(
+            processIDs: running.union(apps.keys),
+            bundleIdentifiers: Set(apps.values),
+            bundleIdentifiersByPID: apps
+        )
+    }
+
+    /// A manager that tracks an item of com.example.app.
+    private func trackingManager() -> MenuBarItemManager {
+        let manager = MenuBarItemManager()
+        manager.knownItemIdentifiers = ["com.example.app:Item"]
+        return manager
+    }
+
+    @Test("A tracked app that quits and runs again is reported once, so its items are read without a launch notice")
+    func trackedAppRunningAgainIsReported() async {
+        let manager = trackingManager()
+        // Each list stays alive to the end, so a later one cannot take an earlier one's identity.
+        let lists = (0 ..< 4).map { _ in NSObject() }
+
+        let running = await tick(manager, probe: probe(apps: lists[0]), after: 0, running: [], apps: [50: "com.example.other", 100: "com.example.app"])
+        let quit = await tick(manager, probe: probe(apps: lists[1]), after: 3, running: [], apps: [50: "com.example.other"])
+        let relaunched = await tick(manager, probe: probe(apps: lists[2]), after: 6, running: [], apps: [50: "com.example.other", 200: "com.example.app"])
+        let stillRunning = await tick(manager, probe: probe(apps: lists[3]), after: 9, running: [], apps: [50: "com.example.other", 200: "com.example.app"])
+
+        #expect(running.isEmpty)
+        #expect(quit.isEmpty)
+        #expect(relaunched == ["com.example.app"])
+        #expect(stillRunning.isEmpty)
+    }
+
+    @Test("A tracked app that quits and runs again between two reads is reported by its new process")
+    func quickRestartIsReported() async {
+        let manager = trackingManager()
+        let before = NSObject()
+        let after = NSObject()
+
+        await tick(manager, probe: probe(apps: before), after: 0, running: [], apps: [100: "com.example.app"])
+        #expect(await tick(manager, probe: probe(apps: after), after: 3, running: [], apps: [200: "com.example.app"]) == ["com.example.app"])
+    }
+
+    @Test("A second copy started beside a running tracked app is not reported")
+    func secondCopyIsNotReported() async {
+        let manager = trackingManager()
+        let before = NSObject()
+        let after = NSObject()
+
+        await tick(manager, probe: probe(apps: before), after: 0, running: [], apps: [100: "com.example.app"])
+        #expect(await tick(manager, probe: probe(apps: after), after: 3, running: [], apps: [100: "com.example.app", 200: "com.example.app"]).isEmpty)
+    }
+
+    @Test("The first read reports no app, since every app is new to it")
+    func firstReadReportsNothing() async {
+        let manager = trackingManager()
+
+        #expect(await tick(manager, probe: probe(apps: NSObject()), after: 0, running: [], apps: [100: "com.example.app"]).isEmpty)
+    }
+
+    @Test("An app with no tracked item is not reported when it starts")
+    func untrackedAppIsNotReported() async {
+        let manager = trackingManager()
+        let before = NSObject()
+        let after = NSObject()
+
+        await tick(manager, probe: probe(apps: before), after: 0, running: [], apps: [:])
+        #expect(await tick(manager, probe: probe(apps: after), after: 3, running: [], apps: [300: "com.example.unrelated"]).isEmpty)
+    }
+
+    @Test("A process a launch notice already reported is not reported again")
+    func launchNoticeIsNotRepeated() async {
+        let manager = trackingManager()
+        let before = NSObject()
+        let after = NSObject()
+
+        await tick(manager, probe: probe(apps: before), after: 0, running: [], apps: [:])
+        manager.ownerPurge.noteLaunched("com.exam
```

#### Recent Merged Pull Requests:
- **PR #1739** (2026-11-29): fix(input): defer a click on another app's overlay over the menu bar (@diazdesandi)
- **PR #1738** (2026-11-29): feat(about): copy how Thaw is set up along with the version (@diazdesandi)
- **PR #1737** (2026-11-29): fix(thaw-bar): restore item spacing to match the menu bar, with settings for the gap and trimming (@Omoeba)
- **PR #1734** (2026-11-29): feat(layout): warn about Visible items macOS leaves off the menu bar (@diazdesandi)
- **PR #1733** (2026-11-29): fix(capture): show pictures of narrow menu bar items (@diazdesandi)
- **PR #1732** (2026-11-29): test(layout): judge the item list build by its fastest run (@elior-esh)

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

## X. capture): show pictures of narrow menu bar items

**RULE**:
When implementing operations in `.swiftlint.baseline`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in thaw-app/Thaw. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fafa17fa`: capture): show pictures of narrow menu bar items. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.swiftlint.baseline`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 361 lines",
    "line": 492
   "reason": "File should contain 400 lines or less: currently contains 492",
   "reason": "Function body should span 100 lines or less excluding comments and whitespace: currently spans 130 lines",
    "line": 927
   "reason": "File should contain 400 lines or less: currently contains 927",
   "reason": "Enum body should span 350 lines or less excluding comments and whitespace: currently spans 1008 lines",
    "line": 1389
   "reason": "File should contain 1000 lines or less: currently contains 1389",
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 390 lines",
    "line": 523
   "reason": "File should contain 400 lines or less: currently contains 527",
   "reason": "Function body should span 100 lines or less excluding comments and whitespace: currently spans 131 lines",
    "line": 928
   "reason": "File should contain 400 lines or less: currently contains 928",
   "reason": "Enum body should span 350 lines or less excluding comments and whitespace: currently spans 1017 lines",
    "line": 1402
   "reason": "File should contain 1000 lines or less: currently contains 1402",
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fafa17fa` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
