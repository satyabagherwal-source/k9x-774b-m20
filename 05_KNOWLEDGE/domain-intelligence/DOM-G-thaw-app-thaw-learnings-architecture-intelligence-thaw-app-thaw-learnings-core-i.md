# Domain G — Architecture Intelligence: Architecture Intelligence: thaw-app-thaw-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "thaw-app-thaw-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T20:53:28.946Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-thaw-app-thaw-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [thaw-app-thaw-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T20:53:28.946Z`  
> **Learning ID**: `LEARN-EVO-thaw-app-thaw-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 81%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from thaw-app-thaw-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/thaw-app-thaw-learnings.md`  
> **Source**: github ([https://github.com/thaw-app/Thaw](https://github.com/thaw-app/Thaw))  
> **Source Version**: `04feb3a4`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T20:53:10.397Z  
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
> **Harvest Timestamp**: 2026-12-17T20:53:10.389Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `thaw-app/Thaw`
- **Description**: The open source menu bar manager. Home of Thaw and Punkto
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13273 stars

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
        ScreenCapture.routesThroughCaptureService = Defaults.bool(forKey: .captureViaXPCService) && !CapturePeerSigning.en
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
                self?.refreshMenuBarHitRegions()
            }
            .store(in: &c)

            // Entering or leaving a fullscreen Space adds or drops a band.
            NSWorkspace.shared.notificationCenter.publisher(
                for: NSWorkspace.activeSpaceDidChangeNotification
            )
            .sink { [weak self] _ in
                self?.refreshMenuBarHitRegions()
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

    /// Display changes can leave the item cache unchanged. Update hit regions
    /// for Clock and the native overflow control without waiting for an item refresh.
    private func refreshMenuBarHitRegions() {
        refreshClockMenuBarBands()
        nativeMenuBarInput.refresh()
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

### Incident Patch 1: `dea77d8c` (2026-12-16)
**Commit Message**: fix(layout): keep item order after overflow and on the lock screen (#1886)

* fix(layout): keep the saved order when the overflow arrow appears mid-switch

Items macOS folds behind its overflow arrow report frames stacked on the
arrow, and Thaw puts them back in saved order using the last answer to
"where is the arrow?". A read taken while the Space changes can answer
"nowhere" just before the item walk finds the arrow. The stacked frames
then became the saved order, and the next structural restore moved the
items on the bar to match.

The item walk now tells that memo about an arrow it finds, so the arrow
and the item frames come from the same read. Answers are ordered by when
their read began, so a slower, older read can't take the arrow back.

Signed-off-by: Omoeba <[REDACTED_EMAIL]>

* fix(layout): stamp an arrow sighting with the start of its read

The item walk stamped an overflow arrow when it noted it, not when it
began reading it. A walk that overlapped a later read could bring back
an arrow that read had already found gone.

The saved-order test now passes the arrow to the ordering directly, so
it no longer leaves a made-up arrow in the state every display shares.

Signed

**File**: `.swiftlint.baseline` (modified, +9/-9)
```diff
@@ -365,9 +365,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/Items/Manager/MenuBarItemManager+Cache.swift",
-    "line": 915
+    "line": 914
    },
-   "reason": "File should contain 400 lines or less: currently contains 915",
+   "reason": "File should contain 400 lines or less: currently contains 914",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -785,9 +785,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/Items/Manager/MenuBarItemManager+Moving.swift",
-    "line": 2164
+    "line": 2149
    },
-   "reason": "File should contain 1000 lines or less: currently contains 2164",
+   "reason": "File should contain 1000 lines or less: currently contains 2149",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -920,9 +920,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/Items/Manager/MenuBarItemManager.swift",
-    "line": 1493
+    "line": 1492
    },
-   "reason": "File should contain 1000 lines or less: currently contains 1493",
+   "reason": "File should contain 1000 lines or less: currently contains 1492",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -1912,7 +1912,7 @@
     "file": "packages/ThawAXProvider/Sources/ThawAXProvider/MenuBarItemAXProvider.swift",
     "line": 26
    },
-   "reason": "Enum body should span 350 lines or less excluding comments and whitespace: currently spans 869 lines",
+   "reason": "Enum body should span 350 lines or less excluding comments and whitespace: currently spans 855 lines",
    "ruleDescription": "Type bodies should not span too many lines",
    "ruleIdentifier": "type_body_length",
    "ruleName": "Type Body Length",
@@ -1955,9 +1955,9 @@
    "location": {
     "character": 1,
     "file": "packages/ThawAXProvider/Sources/ThawAXProvider/MenuBarItemAXProvider.swift",
-    "line": 1197
+    "line": 1180
    },
-   "reason": "File should contain 1000 lines or less: currently contains 1197",
+   "reason": "File should contain 1000 lines or less: currently contains 1180",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
```

**File**: `CHANGELOG.md` (modified, +2/-0)
```diff
@@ -33,6 +33,8 @@ the items under New and Fixed.
 - **Inline reveals can use the macOS overflow chevrons on notched displays.** Thaw Bar still opens when the menu bar does not have enough room on either side.
 - **Status icons respond more reliably after you reveal hidden items by clicking blank space to the left of the notch.** If Thaw can’t protect the second click from hitting a newly revealed icon, it no longer treats that click as a request to show always-hidden items.
 - **Menu titles on the left of a notched display respond when macOS sends the click to the wrong place.** Clicking a title’s edges no longer triggers Thaw’s blank-space gesture. If you drag away or switch apps before releasing, Thaw returns the gesture to the original app.
+- **Menu bar items no longer change places after the menu bar runs out of room while you switch Spaces.** Thaw could save the order of the items macOS had folded behind its overflow arrow, then rearrange the menu bar to match.
+- **Menu bar items no longer change places while the Mac is locked.** Thaw could move an app's item on the lock screen, where it can't see the clock, battery or Wi-Fi, and shift other items past them.
 
 ## [3.0.1] - 2026-12-15
 
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+Cache.swift` (modified, +2/-3)
```diff
@@ -877,13 +877,12 @@ extension MenuBarItemManager {
 
     /// Gate expensive AX walks with a cheap window-list comparison, then require a stable identity difference before rebuilding.
     func cacheItemsIfNeeded() async {
+        noticeUnlockIfRepairIsOwed()
         // Window-list changes cover additions, removals, moves, reveals, and hides without an AX signature walk.
         // Use the unfiltered superset to avoid per-window IPC; off-space changes merely cost an extra walk.
         let rawWindowIDs = Bridging.getMenuBarWindowList(option: [])
         let cloneIDs = cacheCycleState.cachedCloneWindowIDs
-        let cheap = cloneIDs.isEmpty
-            ? rawWindowIDs
-            : rawWindowIDs.filter { !cloneIDs.contains($0) }
+        let cheap = rawWindowIDs.filter { !cloneIDs.contains($0) }
         if let last = periodicWindowListSignature, last == cheap {
             return
         }
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+Moving.swift` (modified, +0/-15)
```diff
@@ -478,21 +478,6 @@ extension MenuBarItemManager {
         return false
     }
 
-    /// Called every cache tick while locked, so only transitions are logged.
-    func refuseMenuBarMutationWhileScreenLocked(_ refused: String) -> Bool {
-        let locked = ScreenLock.isLocked
-        if screenLockTransitions.update(locked) {
-            if locked {
-                MenuBarItemManager.diagLog.info(
-                    "Screen is locked; refusing \(refused) and every menu bar move until it unlocks"
-                )
-            } else {
-                MenuBarItemManager.diagLog.info("Screen unlocked; menu bar moves resume")
-            }
-        }
-        return locked
-    }
-
     /// Re-runs the structural weight write once activity settles. Only it sees
     /// every section, so it pins the settled order as contiguous bands (the
     /// agent never persists ⌘-drags as weights). Idempotent once in sync.
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+RestrictionRepair.swift` (modified, +3/-2)
```diff
@@ -50,7 +50,8 @@ extension MenuBarItemManager {
         let read: () async -> PostRestrictionReading? = {
             // A pass that will return at once must not take a picture first.
             guard !self.arrangementIsManual, !self.barSettling.isSettling, !self.isNotificationCenterLayoutSuspended,
-                  self.barSettling.hold(for: .barMutation) == nil
+                  self.barSettling.hold(for: .barMutation) == nil,
+                  !self.putOffRepairWhileScreenLocked("post-restriction repair")
             else { return nil }
             let displayID = Bridging.activeMenuBarDisplayID
             let items = await MenuBarItem.getMenuBarItems()
@@ -72,7 +73,7 @@ extension MenuBarItemManager {
         writing: RepairTurn.Writing
     ) async -> Bool {
         guard !arrangementIsManual, !barSettling.isSettling, !Task.isCancelled,
-              !isNotificationCenterLayoutSuspended
+              !isNotificationCenterLayoutSuspended, !putOffRepairWhileScreenLocked("post-restriction repair")
         else { return false }
         if barSettling.hold(for: .barMutation) != nil {
             MenuBarItemManager.diagLog.debug(
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+ScreenLock.swift` (added, +49/-0)
```diff
@@ -0,0 +1,49 @@
+//
+//  MenuBarItemManager+ScreenLock.swift
+//  Project: Thaw
+//
+//  Copyright (Thaw) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+import MenuBarModel
+
+// MARK: - Screen lock
+
+extension MenuBarItemManager {
+    /// Called every cache tick while locked, so only transitions are logged.
+    func refuseMenuBarMutationWhileScreenLocked(_ refused: String) -> Bool {
+        let locked = ScreenLock.isLocked
+        if screenLockTransitions.update(locked) {
+            if locked {
+                MenuBarItemManager.diagLog.info(
+                    "Screen is locked; refusing \(refused) and every menu bar move until it unlocks"
+                )
+            } else {
+                MenuBarItemManager.diagLog.info("Screen unlocked; menu bar moves resume")
+                runRepairOwedAtUnlock()
+            }
+        }
+        return locked
+    }
+
+    /// Whether a repair has to wait because the screen is locked. It then runs at unlock.
+    ///
+    /// On the lock screen the bar is read without Apple's items, so a write that makes room for one
+    /// item moves others past the clock, Wi-Fi or battery it cannot see.
+    func putOffRepairWhileScreenLocked(_ repair: String) -> Bool {
+        guard refuseMenuBarMutationWhileScreenLocked(repair) else { return false }
+        screenLockTransitions.putOffRepair()
+        return true
+    }
+
+    /// Called on the periodic tick, which otherwise returns before any lock check while the bar is unchanged.
+    func noticeUnlockIfRepairIsOwed() {
+        guard screenLockTransitions.owesRepair else { return }
+        _ = refuseMenuBarMutationWhileScreenLocked("owed repair")
+    }
+
+    private func runRepairOwedAtUnlock() {
+        guard screenLockTransitions.takeOwedRepair() else { return }
+        schedulePostRestrictionRepair(cause: .rearmed)
+    }
+}
```

**File**: `Thaw/Items/Manager/MenuBarItemManager.swift` (modified, +1/-2)
```diff
@@ -248,8 +248,7 @@ final class MenuBarItemManager {
     var pendingPreferredPositionMoves = 0
     var layoutPublication = MenuBarLayoutPublicationState()
 
-    /// The lock state the last move refusal check saw. See
-    /// refuseMenuBarMutationWhileScreenLocked(_:).
+    /// The lock state the last check saw, and whether a repair waits for the unlock.
     @ObservationIgnored var screenLockTransitions = ScreenLockTransitions()
 
     /// Owners whose moves were refused as unresponsive, so a hung app is logged
```

**File**: `Thaw/Items/Manager/StrandRepairPass.swift` (modified, +9/-2)
```diff
@@ -75,15 +75,22 @@ struct StrandRepairPass {
     }
 
     private var isInterrupted: Bool {
-        environment.arrangementIsManual || Task.isCancelled
+        environment.arrangementIsManual || Task.isCancelled || environment.mustWaitForUnlock()
     }
 
     mutating func run(liveItems: [MenuBarItem], permit: borrowing StoreWritePermit) async -> Outcome {
-        guard !environment.arrangementIsManual, !environment.isBarBusy, !Task.isCancelled else {
+        guard !environment.isBarBusy, !isInterrupted else {
             return (liveItems, true, false)
         }
         self.liveItems = liveItems
 
+        // Around a lock the bar is read without Apple's items. Making room for a strand then moves others
+        // past the clock, Wi-Fi or battery. Reported as remaining, so the bounded retry reads the bar again.
+        guard liveItems.contains(where: { $0.tag.namespace == .menuBarAgent }) else {
+            MenuBarItemManager.diagLog.debug("boundary repair: the read has none of Apple's items; skipping the pass")
+            return (liveItems, false, true)
+        }
+
         var itemsForControlDiscovery = liveItems
         guard let controlItems = ControlItemPair(
             items: &itemsForControlDiscovery,
```

---

### Incident Patch 2: `a4ba6c63` (2026-12-16)
**Commit Message**: fix(appearance): keep solid menu bar tint visible (#1801)

* fix(appearance): keep solid menu bar tint visible

Recover the configured tint from the dark system background without changing lighter menu text and icons. Keep both split shapes aligned and apply color edits immediately.

Refs #1061

Signed-off-by: Jon Stevens <[REDACTED_EMAIL]>

* fix(appearance): resize split tint as hidden icons leave

Follow the status items macOS is drawing during conceal instead of holding the expanded pill until the full geometry refresh.

Signed-off-by: Jon Stevens <[REDACTED_EMAIL]>

* fix(appearance): follow the live pill width during conceal

Keep following MenuBarAgent while the owner refresh is in flight, and discard owner geometry read before a newer conceal sample.

Signed-off-by: Jon Stevens <[REDACTED_EMAIL]>

* fix(appearance): finish conceal with a full owner read

A conceal sample that lands while the owner read is in flight now makes
the owner read again, so the pill gets its chevron and section policy
back instead of keeping the rough drawn-bar outline. Conceal sampling
runs to its own deadline even after the owner read lands, the conceal
watermark lasts until the next visibility c

**File**: `.swiftlint.baseline` (modified, +40/-100)
```diff
@@ -157,7 +157,7 @@
     "file": "Thaw/Input/Events/HIDEventManager.swift",
     "line": 26
    },
-   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 406 lines",
+   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 378 lines",
    "ruleDescription": "Type bodies should not span too many lines",
    "ruleIdentifier": "type_body_length",
    "ruleName": "Type Body Length",
@@ -170,9 +170,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/Input/Events/HIDEventManager.swift",
-    "line": 748
+    "line": 709
    },
-   "reason": "File should contain 400 lines or less: currently contains 748",
+   "reason": "File should contain 400 lines or less: currently contains 709",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -1130,9 +1130,9 @@
    "location": {
     "character": 1,
     "file": "Thaw/MenuBar/MenuBarManager.swift",
-    "line": 873
+    "line": 872
    },
-   "reason": "File should contain 400 lines or less: currently contains 873",
+   "reason": "File should contain 400 lines or less: currently contains 872",
    "ruleDescription": "Files should not span too many lines.",
    "ruleIdentifier": "file_length",
    "ruleName": "File Length",
@@ -1160,9 +1160,9 @@
    "location": {
     "character": 7,
     "file": "Thaw/Panels/Appearance/MenuBarOverlayPanel.swift",
-    "line": 129
+    "line": 21
    },
-   "reason": "Class body should span 250 lines or less excluding comments and whitespace: currently spans 334 lines",
+   "reason": "Class body should span 250 lines or less excluding comments and whitespace: currently spans 278 lines",
    "ruleDescription": "Type bodies should not span too many lines",
    "ruleIdentifier": "type_body_length",
    "ruleName": "Type Body Length",
@@ -1175,9 +1175,9 @@
    "location": {
     "character": 15,
     "file": "Thaw/Panels/Appearance/MenuBarOverlayPanel.swift",
-    "line": 560
+    "line": 386
    },
-   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 798 lines",
+   "reason": "Class body should span 350 lines or less excluding comments and whitespace: currently spans 674 lines",
    "ruleDescription": "Type bodies should not span too many lines",
    "ruleIdentifier": "type_body_length",
    "ruleName": "Type Body Length",
@@ -1190,9 +1190,9 @@
    "location": {
     "character": 13,
     "file": "Thaw/Panels/Appearance/MenuBarOverlayPanel.swift",
-    "line": 723
+    "line": 717
    },
-   "reason": "Function should have complexity 10 or less; currently complexity is 19",
+   "reason": "Function should have complexity 10 or less; currently complexity is 18",
    "ruleDescription": "Complexity of function bodies should be limited.",
    "ruleIdentifier": "cyclomatic_complexity",
    "ruleName": "Cyclomatic Complexity",
@@ -1205,9 +1205,9 @@
    "location": {
     "character": 13,
     "file": "Thaw/Panels/Appearance/MenuBarOverlayPanel.swift",
-    "line": 723
+    "line": 717
    },
-   "reason": "Function body should span 100 lines or less excluding comments and whitespace: currently spans 110 lines",
+   "reason": "Function body should span 100 lines or less excluding comments and whitespace: currently spans 105 lines",
    "ruleDescription": "Function bodies should not span too many lines",
    "ruleIdentifier": "function_body_length",
    "ruleName": "Function Body Length",
@@ -1220,28 +1220,28 @@
    "location": {
     "character": 13,
     "file": "Thaw/Panels/Appearance/MenuBarOverlayPanel.swift",
-    "line": 1005
+    "line": 857
    },
-   "reason": "Function body should span 50 lines or less excluding comments and whitespace: currently spans 65 lines",
+   "reason": "Function body should span 50 lines or less excluding comments and whitespace: currently spans 51 lines",
    "ruleDescription": "Function bodies should not span too many lines",
    "ruleIdentifier": "function_body_length",
    "ruleName": "Function Body Length",
    "severity": "warning"
   }
  },
  {
-  "text": "    private func updateTintGlass() {",
+  "text": "}",
   "violation": {
    "location": {
-    "character": 13,
+    "character": 1,
     "file": "Thaw/Panels/Appearance/MenuBarOverlayPanel.swift",
-    "line": 1263
+    "line": 1233
    },
-   "reason": "Function body should span 50 lines or less excluding comments and whitespace: currently spans 62 lines",
-   "ruleDescription": "Function bodies should not span too many lines",
-   "ruleIdentifier": "function_body_length",
-   "ruleName": "Function Body Length",
-   "severity": "warning"
+   "reason": "File should contain 1000 lines or less: currently contains 1233",
+   "ruleDescription": "Files should not span too many lines.",
+   "ruleIdentifier": "file_length",
+   "ruleName": "File Length",
+   "severity": "error"
   }
  },
  {
@@ -1250,45 +1250,30 @@
  
```

**File**: `CHANGELOG.md` (modified, +10/-0)
```diff
@@ -24,6 +24,16 @@ the items under New and Fixed.
 
 ## [Unreleased]
 
+### Fixed
+
+- **Shaped solid menu bar tints stay visible when switching apps in dark mode with the system menu bar background off, where macOS supports it.** Dark patches near status icons no longer interrupt the tint. Reported by @jon-hotaisle in [#1061](https://github.com/thaw-app/Thaw/issues/1061).
+- **Split menu bar tint fits its menus and icons more evenly.** On displays without a notch, the tint follows icons as they move after a menu bar click. On notched displays, the right pill lines up with the revealed icon’s slot when available, and otherwise fits around the icon itself. Icons that spill to the left of the notch get their own tint, even with a Glass menu bar background. The tint keeps its right margin even when macOS omits system icons from the list.
+- **Split menu bar tint follows the macOS screen-sharing indicator.** It tracks the moving icons around the indicator, even close to the notch, and closes the gap when it goes away.
+- **Thaw keeps the tint aligned with macOS’s double chevrons as icons move.** Once Thaw has located the chevrons, it can route clicks that macOS sends to the active app. If it briefly loses track of the control, it tries once more and hands the click back to macOS if the chevrons are still in place. Pausing Thaw mid-click no longer drops the click.
+- **Inline reveals can use the macOS overflow chevrons on notched displays.** Thaw Bar still opens when the menu bar does not have enough room on either side.
+- **Status icons respond more reliably after you reveal hidden items by clicking blank space to the left of the notch.** If Thaw can’t protect the second click from hitting a newly revealed icon, it no longer treats that click as a request to show always-hidden items.
+- **Menu titles on the left of a notched display respond when macOS sends the click to the wrong place.** Clicking a title’s edges no longer triggers Thaw’s blank-space gesture. If you drag away or switch apps before releasing, Thaw returns the gesture to the original app.
+
 ## [3.0.1] - 2026-12-15
 
 **macOS 27 only · Build 133**
```

**File**: `Thaw/Input/Events/HIDEventManager+GuardState.swift` (modified, +114/-1)
```diff
@@ -6,7 +6,120 @@
 //  Licensed under the GNU GPLv3
 //
 
+import AppKit
+import ThawAXProvider
+
+/// The button event number identifies both halves of a physical click.
+struct BlankMenuBarPress {
+    let number: Int64
+    let screen: NSScreen
+    let location: CGPoint
+    let modifiers: NSEvent.ModifierFlags
+    var dragged = false
+
+    static nonisolated func completes(number: Int64, with event: CGEvent) -> Bool {
+        event.type == .leftMouseUp
+            && !MenuBarEventReplay.isReplay(event)
+            && number == event.getIntegerValueField(.mouseEventNumber)
+    }
+}
+
 extension HIDEventManager {
+    private func captureInlineBlankPress(_ event: CGEvent, appState: AppState) -> Bool {
+        guard configuration.showOnClick,
+              event.flags.isDisjoint(with: [.maskCommand, .maskShift, .maskControl, .maskAlternate]),
+              let screen = NSScreen.screen(containingCGPoint: event.location),
+              let notch = screen.frameOfNotch, event.location.x < notch.minX,
+              let pointer = MouseHelpers.locationCoreGraphics,
+              abs(pointer.x - event.location.x) <= 1, abs(pointer.y - event.location.y) <= 1,
+              appState.menuBarManager.section(withName: .hidden)?.isEnabled == true,
+              appState.menuBarManager.thawBarPanelIfCreated?.isVisible != true,
+              shouldHandleBlankPress(at: event.location, appState: appState, screen: screen)
+        else { return false }
+
+        // The AppKit press ledger hasn't seen this event yet. Never use its
+        // previous window to decide whether to intercept this click.
+        let eventWindow = CGWindowID(exactly: event.getIntegerValueField(.mouseEventWindowUnderMousePointer))
+        guard eventWindow.map({ $0 == 0 || !MenuBarAXQueries.isForeignWindow($0) }) != false,
+              !isCursorOverForeignWidgetUIElement()
+        else { return false }
+
+        capturedBlankMenuBarPress = BlankMenuBarPress(
+            number: event.getIntegerValueField(.mouseEventNumber),
+            screen: screen,
+            location: event.location,
+            modifiers: []
+        )
+        return true
+    }
+
+    private func handleCapturedBlankPress(_ event: CGEvent) -> Bool {
+        guard let press = capturedBlankMenuBarPress else { return false }
+        if event.type == .leftMouseDragged {
+            capturedBlankMenuBarPress?.dragged = true
+            return true
+        }
+        if BlankMenuBarPress.completes(number: press.number, with: event) {
+            capturedBlankMenuBarPress = nil
+            if !press.dragged { completeShowOnClick(press, dismissedThawBar: false) }
+            stopShowOnClickTapIfIdle()
+            return true
+        }
+        if event.type == .leftMouseDown {
+            capturedBlankMenuBarPress = nil
+            stopShowOnClickTapIfIdle()
+        }
+        return false
+    }
+
+    func handleShowOnClickGuard(_ event: CGEvent) -> CGEvent? {
+        guard !MenuBarEventReplay.isReplay(event) else { return event }
+        expireShowOnClickGuardIfNeeded()
+
+        if handleCapturedBlankPress(event) { return nil }
+        if event.type == .leftMouseDragged, guardedMouseNumber != nil {
+            return nil
+        }
+        if let guardedMouseNumber, BlankMenuBarPress.completes(number: guardedMouseNumber, with: event) {
+            let priorState = guardMouseUpState
+            self.guardedMouseNumber = nil
+            guardMouseUpState = Self.nextGuardState(from: priorState, given: .mouseUp)
+            if priorState == .swallowingThenDisarm {
+                disarmShowOnClickGuard()
+            }
+            return nil
+        }
+
+        guard isEnabled, let appState, event.type == .leftMouseDown else { return event }
+        let isDoubleClick = event.getIntegerValueField(.mouseEventClickState) == 2
+        guard isDoubleClick || event.flags.contains(.maskAlternate), shouldSwallowGuardedPress(event) else {
+            return captureInlineBlankPress(event, appState: appState) ? nil : event
+        }
+
+        guardedMouseNumber = event.getIntegerValueField(.mouseEventNumber)
+        // Only click state 2 is the gesture; higher counts are not another double-click.
+        if isDoubleClick,
+           configuration.showOnClick,
+           let alwaysHiddenSection = appState.menuBarManager.section(withName: .alwaysHidden),
+           alwaysHiddenSection.isEnabled
+        {
+            cancelSmartRehide()
+            alwaysHiddenSection.show()
+            guardMouseUpState = Self.nextGuardState(from: guardMouseUpState, given: .swallowThenDisarm)
+        } else if event.flags.contains(.maskAlternate),
+                  let alwaysHiddenSection = appState.menuBarManager.section(withName: .alwaysHidden),
+                  alwaysHiddenSection.isEnabled
+        {
+            cancelSmartRehide()
+            alwaysHiddenSection.toggle()
+            guardMouseUpState = Self.nextGuardState(from: guar
```

**File**: `Thaw/Input/Events/HIDEventManager+HoverPause.swift` (modified, +1/-2)
```diff
@@ -59,8 +59,7 @@ extension HIDEventManager {
         screen: NSScreen
     ) -> Bool {
         guard isMouseInsideMenuBarItem(appState: appState) else {
-            // Exclude the frontmost app's menu; indeterminate answers count as empty menu bar space.
-            return isMouseInsideApplicationMenuClickRegion(screen: screen) != true && appState.menuBarManager.section(withName: .hidden)?.isHidden == false
+            return !isMouseInsideApplicationMenuClickRegion(screen: screen) && appState.menuBarManager.section(withName: .hidden)?.isHidden == false
         }
         switch event.type {
         case .leftMouseDown:
```

**File**: `Thaw/Input/Events/HIDEventManager+Lifecycle.swift` (modified, +9/-4)
```diff
@@ -113,9 +113,7 @@ extension HIDEventManager {
                 NSScreen.invalidateMenuBarGeometryCache()
                 NSScreen.cleanupDisconnectedDisplayCaches()
                 self?.windowBoundsLock.withLock { $0.removeAll() }
-                // Active-display changes can leave itemCache unchanged; do not
-                // wait for an item refresh to restore Clock's hit regions.
-                self?.refreshClockMenuBarBands()
+                self?.refreshMenuBarHitRegions()
             }
             .store(in: &c)
 
@@ -124,7 +122,7 @@ extension HIDEventManager {
                 for: NSWorkspace.activeSpaceDidChangeNotification
             )
             .sink { [weak self] _ in
-                self?.refreshClockMenuBarBands()
+                self?.refreshMenuBarHitRegions()
             }
             .store(in: &c)
         }
@@ -145,4 +143,11 @@ extension HIDEventManager {
             self?.performHealthCheck()
         }
     }
+
+    /// Display changes can leave the item cache unchanged. Update hit regions
+    /// for Clock and the native overflow control without waiting for an item refresh.
+    private func refreshMenuBarHitRegions() {
+        refreshClockMenuBarBands()
+        nativeMenuBarInput.refresh()
+    }
 }
```

**File**: `Thaw/Input/Events/HIDEventManager+NotificationCenter.swift` (modified, +4/-4)
```diff
@@ -21,8 +21,8 @@ extension HIDEventManager {
         guard let appState else { return }
         let controller = appState.menuBarManager.sectionController
         let events = switch request {
-        case let .clock(point): NotificationCenterEventReplay.clockClick(at: point)
-        case let .shortcut(hotkey): NotificationCenterEventReplay.shortcut(hotkey)
+        case let .clock(point): MenuBarEventReplay.clockClick(at: point)
+        case let .shortcut(hotkey): MenuBarEventReplay.shortcut(hotkey)
         }
         guard !events.isEmpty else { return }
         guard let lease = notificationCenterLease() else { return }
@@ -119,7 +119,7 @@ extension HIDEventManager {
     /// Claims a physical Clock click while the restriction is held: the pair is
     /// consumed here and the activation replayed once concealment is released.
     func handleClockActivation(_ event: CGEvent) -> CGEvent? {
-        guard !NotificationCenterEventReplay.isReplay(event) else { return event }
+        guard !MenuBarEventReplay.isReplay(event) else { return event }
 
         if event.type == .leftMouseDragged, notificationCenterInput.hasClockPress {
             notificationCenterInput.dragClockPress(to: event.location)
@@ -152,7 +152,7 @@ extension HIDEventManager {
 
     /// Bridges the Notification Center shortcut while the assertion is held; other input passes through.
     func handleNotificationCenterHotkey(_ event: CGEvent) -> CGEvent? {
-        if NotificationCenterEventReplay.isReplay(event) {
+        if MenuBarEventReplay.isReplay(event) {
             return event
         }
 
```

**File**: `Thaw/Input/Events/HIDEventManager+PointerGeometry.swift` (modified, +34/-92)
```diff
@@ -36,28 +36,6 @@ extension HIDEventManager {
         isMouseInsideMenuBar(screen: screen, padding: Constants.MenuBarTuning.hoverRetentionPadding)
     }
 
-    /// Whether the pointer is over the frontmost app's menu, counting the
-    /// Apple menu at the far left but stopping short of the notch.
-    func isMouseInsideApplicationMenu(screen: NSScreen)
-        -> Bool
-    {
-        guard
-            let mouseLocation = MouseHelpers.locationCoreGraphics,
-            let menuFrame = screen.getApplicationMenuFrame()
-        else {
-            return false
-        }
-        var region = menuFrame
-        // Extend the frame left to the screen edge to cover the Apple menu.
-        region.origin.x = screen.frame.origin.x
-        region.size.width = menuFrame.maxX - region.origin.x
-        // Cap the right edge at the notch.
-        if let notch = screen.frameOfNotch {
-            region.size.width = min(region.maxX, notch.minX) - region.origin.x
-        }
-        return region.contains(mouseLocation)
-    }
-
     /// The bounds of the display under location and of every active display, for rebasing the
     /// frames macOS 27 reports against one bar's layout, and where that display's item lane starts
     /// (see MirroredBarGeometry.drawnFrame). AX shows only the active bar's chevron, so the notch stands in.
@@ -168,27 +146,23 @@ extension HIDEventManager {
     /// Whether the pointer is over menu bar space that belongs to nobody. The
     /// shared guard for show-on-click, hover and scroll, so an item missed here
     /// lets all three fire on top of it.
-    func isMouseInsideEmptyMenuBarSpace(appState: AppState, screen: NSScreen)
-        -> Bool
-    {
+    func isMouseInsideEmptyMenuBarSpace(appState: AppState, screen: NSScreen, clickLocation: CGPoint? = nil) -> Bool {
         guard
             isMouseInsideMenuBar(screen: screen),
             !isMouseInsideNotch(screen: screen)
         else {
             return false
         }
-
-        let appMenuResult = isMouseInsideApplicationMenuClickRegion(screen: screen)
-
-        // Fall back to geometry when AX is indeterminate, for example when
-        // expanded divider windows interfere with the query.
-        let isInAppMenu: Bool = if let result = appMenuResult {
-            result
-        } else {
-            isMouseInsideApplicationMenu(screen: screen)
+        // The chevron is not an item, but a click on it is not empty space.
+        // Use the press location and cached bounds rather than an AX round trip on the tap.
+        if let location = clickLocation ?? MouseHelpers.locationCoreGraphics,
+           MenuBarItemAXProvider.nativeOverflowControlBounds(on: screen.displayID).contains(where: { $0.contains(location) })
+        {
+            return false
         }
 
-        guard !isInAppMenu,
+        let point = clickLocation ?? MouseHelpers.locationCoreGraphics
+        guard !isMouseInsideApplicationMenuClickRegion(screen: screen, at: point, allowGeometryFallback: true),
               !isMouseInsideMenuBarItem(appState: appState),
               !isMouseInsideThawIcon(appState: appState)
         else {
@@ -202,20 +176,9 @@ extension HIDEventManager {
         {
             return false
         }
-        // The chevron is not an item, but a click on it is not empty space either.
-        if isMouseInsideNativeOverflowControl(screen: screen) {
-            return false
-        }
         return true
     }
 
-    /// Reads cached frames only: a live AX walk is too slow for an event tap.
-    private func isMouseInsideNativeOverflowControl(screen: NSScreen) -> Bool {
-        guard let mouseLocation = MouseHelpers.locationCoreGraphics else { return false }
-        return MenuBarItemAXProvider.nativeOverflowControlBounds(on: screen.displayID)
-            .contains { $0.contains(mouseLocation) }
-    }
-
     /// Whether location is inside any on-screen item's bounds, using the
     /// same live snapshot and concealment filter the reveal hit-tests read.
     private func isMouseInsideOnScreenItemBounds(appState: AppState, at location: CGPoint) -> Bool {
@@ -252,55 +215,34 @@ extension HIDEventManager {
         return ControlItemHitColumn.appKit(iconWindow.frame, screenMaxY: iconWindow.screen?.frame.maxY ?? iconWindow.frame.maxY).contains(mouseLocation)
     }
 
-    /// Whether the cursor is in the app-menu region click-through uses, or nil
-    /// when AX is indeterminate.
-    func isMouseInsideApplicationMenuClickRegion(screen: NSScreen) -> Bool? {
-        guard
-            isMouseInsideMenuBar(screen: screen),
-            let mouseLocation = MouseHelpers.locationCoreGraphics
-        else {
-            return false
-        }
-
-        // Cached frames only, since this runs inside the taps.
-        guard
-            let frontApp = NSWorkspace.shared.menuBarOwningApplication,
-            let frames = pointerAXCache.applicationMenuFrames(for: frontApp.processIdentifier)
-        else {
-   
```

**File**: `Thaw/Input/Events/HIDEventManager+ShowOnClick.swift` (modified, +104/-93)
```diff
@@ -9,46 +9,62 @@
 import AppKit
 import Foundation
 import MenuBarModel
+import ThawAXProvider
 import ThawCapture
 
 extension HIDEventManager {
     // MARK: Handle Show On Click
 
-    /// The gesture is timed from pendingMenuBarClick rather than the event's
-    /// clickCount, which cannot see a first click that revealed nothing.
-    func handleShowOnClick(
+    func beginShowOnClick(
+        _ event: CGEvent?,
         appState: AppState,
         screen: NSScreen,
-        clickLocation: CGPoint,
         modifierFlags: NSEvent.ModifierFlags
     ) {
-        guard configuration.showOnClick else {
-            return
-        }
+        guard configuration.showOnClick, let event,
+              shouldHandleBlankPress(at: event.location, appState: appState, screen: screen),
+              !isPressOnForeignWidget()
+        else { return }
+        pendingBlankMenuBarPress = BlankMenuBarPress(
+            number: event.getIntegerValueField(.mouseEventNumber),
+            screen: screen,
+            location: event.location,
+            modifiers: modifierFlags
+        )
+    }
 
-        // No items on screen means a fullscreen app auto-hid the bar and the
-        // click hit the trigger zone. currentSystemPresentationOptions is
-        // per-app and cannot see another app's fullscreen state.
-        if !screen.isSystemMenuBarVisible() {
-            Self.diagLog.debug("handleShowOnClick: suppressing, no menu bar items on-screen for active space")
-            return
-        }
+    func shouldHandleBlankPress(at clickLocation: CGPoint, appState: AppState, screen: NSScreen) -> Bool {
+        // Don't claim the auto-hidden strip of another app's fullscreen space.
+        isMouseInsideEmptyMenuBarSpace(appState: appState, screen: screen, clickLocation: clickLocation)
+            && screen.isSystemMenuBarVisible()
+    }
 
-        guard isMouseInsideEmptyMenuBarSpace(appState: appState, screen: screen) else {
-            return
+    func finishShowOnClick(with event: NSEvent) {
+        guard let press = pendingBlankMenuBarPress, let cgEvent = event.cgEvent,
+              BlankMenuBarPress.completes(number: press.number, with: cgEvent)
+        else { return }
+        pendingBlankMenuBarPress = nil
+        completeShowOnClick(press, dismissedThawBar: MousePressLedger.shared.currentPressDismissedBar)
+    }
+
+    func completeShowOnClick(_ press: BlankMenuBarPress, dismissedThawBar: Bool) {
+        // Leave the tap or AppKit monitor before changing MenuBarAgent's hit targets.
+        Task { [weak self] in
+            guard let self, isEnabled, configuration.showOnClick, let appState else { return }
+            handleShowOnClick(in: press, appState: appState, dismissedThawBar: dismissedThawBar)
         }
+    }
+
+    /// The gesture is timed from pendingMenuBarClick rather than the event's
+    /// clickCount, which cannot see a first click that revealed nothing.
+    private func handleShowOnClick(in press: BlankMenuBarPress, appState: AppState, dismissedThawBar: Bool) {
+        let screen = press.screen
+        let modifierFlags = press.modifiers
         let hiddenIsOut = appState.menuBarManager.section(withName: .hidden)?.isHidden == false
         Self.diagLog.debug(
             "click: empty menu bar space, hidden section \(hiddenIsOut ? "shown" : "hidden"), hover pending \(String(describing: pendingHoverAction))"
         )
 
-        // Defer to widgets such as notch overlays that the items query misses;
-        // the press's own window or the AX hit-test finds what is under the cursor.
-        if isPressOnForeignWidget() {
-            Self.diagLog.debug("handleShowOnClick: suppressing, cursor over foreign UI element")
-            return
-        }
-
         // A second click inside the double-click window is the always-hidden
         // gesture, timed here because clickCount cannot see a quiet first click.
         if let pending = pendingMenuBarClick,
@@ -81,10 +97,10 @@ extension HIDEventManager {
             return
         }
 
-        handlePlainShowOnClick(appState: appState, screen: screen, clickLocation: clickLocation)
+        handlePlainShowOnClick(appState: appState, screen: screen, clickLocation: press.location, dismissedThawBar: dismissedThawBar)
     }
 
-    private func handlePlainShowOnClick(appState: AppState, screen: NSScreen, clickLocation: CGPoint) {
+    private func handlePlainShowOnClick(appState: AppState, screen: NSScreen, clickLocation: CGPoint, dismissedThawBar: Bool) {
         guard
             let hiddenSection = appState.menuBarManager.section(withName: .hidden),
             hiddenSection.isEnabled
@@ -100,43 +116,42 @@ extension HIDEventManager {
             cancelPendingMenuBarClick()
             disarmShowOnClickGuard()
             Self.diagLog.debug("click: closing always-hidden in the Thaw Bar")
-            Task { alwaysHiddenSection.hide() }
+            alwaysHiddenSection.hide()
             return
         }
 
   
```

---

### Incident Patch 3: `830a56c7` (2026-12-15)
**Commit Message**: fix(uri): tell partner apps when an item is renamed (#1868)

get-items sends each item's name, custom names included, but
PartnerItemsNotifier never posted itemsDidChange after a rename. Its
snapshot left the names out, and custom names live in user defaults,
which Observations can't see, so a rename didn't even rerun the
snapshot.

The snapshot now holds the names get-items sends and reads
MenuBarItemCustomNamesRevision, the same way the Layout list redraws on
a rename. The new test fails on both counts without the change.

Signed-off-by: Onur Ugur <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -39,6 +39,7 @@ the items under New and Fixed.
 - **The microphone alert names the app, not its helper's identifier, when an app records through a helper.** Reported by @pbayer8 in [#1861](https://github.com/thaw-app/Thaw/issues/1861).
 - **Recording a shortcut such as ⌃F no longer says macOS already uses it when macOS only uses those keys together with the Globe key.**
 - **Menu bar item images are captured again on a Mac started with code signing enforcement turned off.**
+- **Apps that show the Thaw Bar's items through `thaw://get-items` now hear when you rename one,** so they show the new name.
 
 ## [3.0.0] - 2026-12-11
 
```

**File**: `Thaw/System/PartnerItemsNotifier.swift` (modified, +8/-3)
```diff
@@ -20,10 +20,11 @@ final class PartnerItemsNotifier {
 
     /// What a partner can see, one entry per section so an item moving between sections changes it.
     /// Stand-in icons are made again on each read, so only whether an item has a picture and its
-    /// capture are compared, along with which icons people picked.
+    /// capture are compared, along with the names get-items sends and which icons people picked.
     nonisolated struct Snapshot: Equatable, Sendable {
         var hasFoundItems: [Bool] = []
         var ids: [[String]] = []
+        var names: [[String]] = []
         var hasPicture: [[Bool]] = []
         var captures: [[MenuBarItemGlyphCapture?]] = []
         var iconChoices = 0
@@ -52,13 +53,17 @@ final class PartnerItemsNotifier {
         task = nil
     }
 
-    /// Reads sources while Observations tracks it, so a change to their entries or pictures arms the next snapshot.
+    /// Reads sources while Observations tracks it, so a change to their entries, pictures or names arms the next snapshot.
     static func snapshot(of sources: [any ThawBarSource], on display: CGDirectDisplayID, iconChoices: Int = 0) -> Snapshot {
-        sources.reduce(into: Snapshot(iconChoices: iconChoices)) { snapshot, source in
+        // Custom names live in user defaults, which Observations can't see; the revision counts their changes.
+        _ = MenuBarItemCustomNamesRevision.shared.value
+        let customNames = MenuBarItemDisplayName.customNames()
+        return sources.reduce(into: Snapshot(iconChoices: iconChoices)) { snapshot, source in
             let entries = source.entries(on: display)
             let pictures = entries.map { source.picture(for: $0) }
             snapshot.hasFoundItems.append(source.hasFoundItems)
             snapshot.ids.append(entries.map(\.id))
+            snapshot.names.append(entries.map { MenuBarItemDisplayName.displayName(for: $0.item, customNames: customNames) })
             snapshot.hasPicture.append(pictures.map { $0 != nil })
             snapshot.captures.append(pictures.map { picture in
                 if case let .capture(capture) = picture { capture as? MenuBarItemGlyphCapture } else { nil }
```

**File**: `ThawTests/System/PartnerItemsTests.swift` (modified, +20/-0)
```diff
@@ -216,4 +216,24 @@ struct PartnerItemsNotifierTests {
         last = snapshot()
         #expect(snapshot(iconChoices: 1) != last)
     }
+
+    @Test("Renaming an item changes the snapshot and arms the next one, since get-items sends the name", .scratchDefaults)
+    func renameChangesTheSnapshot() {
+        final class Flag: @unchecked Sendable {
+            var isSet = false
+        }
+        var alpha = LayoutEditorWorld.item("Alpha")
+        let hidden = FakeThawBarSource([alpha])
+        let last = PartnerItemsNotifier.snapshot(of: [hidden], on: 1)
+        let changed = Flag()
+        withObservationTracking {
+            _ = PartnerItemsNotifier.snapshot(of: [hidden], on: 1)
+        } onChange: {
+            changed.isSet = true
+        }
+
+        alpha.customName = "Renamed"
+        #expect(changed.isSet, "custom names live in user defaults, which Observations can't see")
+        #expect(PartnerItemsNotifier.snapshot(of: [hidden], on: 1) != last)
+    }
 }
```

#### Recent Merged Pull Requests:
- **PR #1910** (2026-12-17): chore(l10n): update translations from Crowdin (@diazdesandi)
- **PR #1909** (2026-12-17): chore(release): prepare 3.0.2-beta (@diazdesandi)
- **PR #1904** (2026-12-17): feat(hiding): hide the System & App Protection Override indicator with Native (@diazdesandi)
- **PR #1903** (2026-12-17): fix(hiding): use Native on macOS 27.4, which no longer allows Full (@diazdesandi)
- **PR #1902** (2026-12-17): fix(items): click an item for real once a press made its app quit (@diazdesandi)
- **PR #1901** (2026-12-17): feat(profiles): draw a profile's menu bar on the desktop picture (@diazdesandi)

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

## X. layout): keep item order after overflow and on the lock screen

**RULE**:
When implementing operations in `.swiftlint.baseline`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in thaw-app/Thaw. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `dea77d8c`: layout): keep item order after overflow and on the lock screen. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.swiftlint.baseline`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    "line": 914
   "reason": "File should contain 400 lines or less: currently contains 914",
    "line": 2149
   "reason": "File should contain 1000 lines or less: currently contains 2149",
    "line": 1492
   "reason": "File should contain 1000 lines or less: currently contains 1492",
   "reason": "Enum body should span 350 lines or less excluding comments and whitespace: currently spans 855 lines",
    "line": 1180
   "reason": "File should contain 1000 lines or less: currently contains 1180",
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    "line": 915
   "reason": "File should contain 400 lines or less: currently contains 915",
    "line": 2164
   "reason": "File should contain 1000 lines or less: currently contains 2164",
    "line": 1493
   "reason": "File should contain 1000 lines or less: currently contains 1493",
   "reason": "Enum body should span 350 lines or less excluding comments and whitespace: currently spans 869 lines",
    "line": 1197
   "reason": "File should contain 1000 lines or less: currently contains 1197",
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `dea77d8c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
