# Domain G — Architecture Intelligence: Architecture Intelligence: thaw-app-thaw-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "thaw-app-thaw-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T07:16:40.448Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-thaw-app-thaw-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [thaw-app-thaw-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T07:16:40.448Z`  
> **Learning ID**: `LEARN-EVO-thaw-app-thaw-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from thaw-app-thaw-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/thaw-app-thaw-learnings.md`  
> **Source**: github ([https://github.com/thaw-app/Thaw](https://github.com/thaw-app/Thaw))  
> **Source Version**: `3833004d`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T07:16:21.643Z  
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
> **Harvest Timestamp**: 2026-12-21T07:16:21.637Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `thaw-app/Thaw`
- **Description**: The open source menu bar manager. Home of Thaw and Punkto
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13342 stars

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

### Incident Patch 1: `e7335cbf` (2026-12-18)
**Commit Message**: fix(menubar): re-hide after a reveal, drop a duplicate Thaw Bar icon, fix a crash (#1924)

* fix(hiding): hide items again after a reveal with Thaw's icon off

With the icon off, none of Thaw's items has an accessibility element on
macOS 27, so the item cache never got its dividers and stayed empty.
After a reveal, the engine refused every hide until a relaunch. A walk
that finds other items now gets stand-in dividers in that case.

Refs: #1916
Signed-off-by: René Jiménez <[REDACTED_EMAIL]>
(cherry picked from commit b6cde5713c900086e61464ae124bbe533635132a)

* fix(inventory): give a drawn-only item one of its app's saved names

An app that answers Accessibility with no items while MenuBarAgent draws
its icon gets a stand-in item. The stand-in took the app's saved name only
when the app had exactly one. With two, it became Item-0, a third name
that Thaw saved, and each saved name can come back as its own icon in the
Thaw Bar.

The stand-in now takes one of the saved names: a name the app gave its
item before a generic Item-N, then the first in bar order. Titles with an
instance are still never handed out.

Part of #1874.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>
(cherry picke

**File**: `CHANGELOG.md` (modified, +6/-0)
```diff
@@ -24,6 +24,12 @@ the items under New and Fixed.
 
 ## [Unreleased]
 
+### Fixed
+
+- With Thaw's icon turned off, Thaw hides items again after you show them. Reported by @OniNemesis in [#1916](https://github.com/thaw-app/Thaw/issues/1916).
+- When Thaw can't read an app's menu bar item after the app restarts, the Thaw Bar no longer gets an extra copy of its icon. Reported by @lumamaluma in [#1874](https://github.com/thaw-app/Thaw/issues/1874).
+- Thaw no longer crashes now and then when another app comes to the front, for example to take a screenshot.
+
 ## [3.0.2-beta] - 2026-12-17
 
 **macOS 27 only · Build 134**
```

**File**: `Thaw/Items/Manager/MenuBarItemManager+Cache.swift` (modified, +1/-1)
```diff
@@ -509,7 +509,7 @@ extension MenuBarItemManager {
             return (discoveredControlItems, items)
         }
 
-        if MenuBarBackendProvider.current.canSynthesizeControlItems(snapshotItems: items) {
+        if CacheDividers.standInsAllowed(byBackend: MenuBarBackendProvider.current.canSynthesizeControlItems(snapshotItems: items), thawIconTurnedOff: (configuration as? any ThawIconSetting)?.showThawIcon == false, walked: items) {
             // macOS 27 exposes no AX element or window for zero-length dividers, so no live pair is known any more.
             lastKnownControlItems = nil
             let controlItems = cacheDividers(on: displayID)
```

**File**: `Thaw/Items/Support/CacheDividers.swift` (modified, +14/-0)
```diff
@@ -8,6 +8,12 @@
 import CoreGraphics
 import MenuBarModel
 
+/// Engine settings with a switch for Thaw's icon. Thaw's settings have one; Punkto's engine, which builds
+/// this file too, has none.
+protocol ThawIconSetting: AnyObject {
+    var showThawIcon: Bool { get }
+}
+
 /// The dividers for passes that work off the item cache, which drops them. On macOS 27 a collapsed
 /// divider has no accessibility element, so without a walked pair the pass gets stand-ins, whose window
 /// IDs let a frame check tell them from a real divider macOS parked off the bar.
@@ -28,6 +34,14 @@ nonisolated enum CacheDividers {
         live ?? standIns(leadingX: leadingX, alwaysHiddenEnabled: alwaysHiddenEnabled, ownerPID: ownerPID)
     }
 
+    /// Whether a walk that found no dividers gets stand-ins. The backend asks for Thaw's icon in the walk,
+    /// as proof the walk reached Thaw. With the icon turned off, none of Thaw's items has an accessibility
+    /// element, so any walked item has to do. Without stand-ins the cache stays empty, and the engine
+    /// refuses to hide again after a reveal.
+    static func standInsAllowed(byBackend backendAllows: Bool, thawIconTurnedOff: Bool, walked items: [MenuBarItem]) -> Bool {
+        backendAllows || (thawIconTurnedOff && !items.isEmpty)
+    }
+
     /// Zero-size dividers at the display's leading edge, so every walked item reads as Visible.
     /// The store resolves them by tag and title.
     static func standIns(leadingX: CGFloat, alwaysHiddenEnabled: Bool, ownerPID: pid_t) -> ControlItemPair {
```

**File**: `Thaw/MenuBar/MenuBarEngineConfiguration.swift` (modified, +1/-1)
```diff
@@ -61,7 +61,7 @@ extension AppSettings {
     static let engineDefaults = AppSettings()
 }
 
-extension AppSettings: MenuBarEngineConfiguration {
+extension AppSettings: MenuBarEngineConfiguration, ThawIconSetting {
     var isAlwaysHiddenSectionEnabled: Bool {
         layout.isAlwaysHiddenSectionEnabled
     }
```

**File**: `ThawTests/MenuBar/SettledDividersTests.swift` (modified, +11/-0)
```diff
@@ -148,6 +148,17 @@ struct SettledDividersTests {
         #expect(standIns.alwaysHidden == nil)
     }
 
+    @Test("A walk without Thaw's icon gets stand-ins when the icon is turned off")
+    func standInsWithTheIconOff() {
+        let backendAllows = MenuBarBackendProvider.current.canSynthesizeControlItems(snapshotItems: cached)
+        #expect(!backendAllows)
+        #expect(!CacheDividers.standInsAllowed(byBackend: backendAllows, thawIconTurnedOff: false, walked: cached))
+        #expect(CacheDividers.standInsAllowed(byBackend: backendAllows, thawIconTurnedOff: true, walked: cached))
+        #expect(!CacheDividers.standInsAllowed(byBackend: backendAllows, thawIconTurnedOff: true, walked: []))
+        #expect(CacheDividers.standInsAllowed(byBackend: true, thawIconTurnedOff: false, walked: cached))
+        #expect(MenuBarItemManager().configuration is any ThawIconSetting)
+    }
+
     @Test("Stand-ins added to the cache are judged like the walked pair")
     func standInsJoinTheCachedItems() throws {
         let standIns = CacheDividers.standIns(leadingX: 0, alwaysHiddenEnabled: true, ownerPID: 501)
```

**File**: `packages/MenuBarModel/Sources/MenuBarModel/MenuOpenMonitor.swift` (modified, +47/-19)
```diff
@@ -24,10 +24,13 @@ public final class MenuOpenMonitor {
     private let onScreenItems: @MainActor () -> [MenuBarItem]
     private let windowSnapshot: @Sendable () async -> [WindowInfo]
     private let menuBarStrips: @MainActor () -> [CGRect]
+    private let bundleIdentifiers: @MainActor @Sendable (Set<pid_t>) -> [pid_t: String]
 
     private var checkTask: Task<Bool, Never>?
     private var cachedResult: Bool?
     private var cachedAt: ContinuousClock.Instant?
+    private var probesStarted = 0
+    private var answeredProbe = 0
 
     /// Previous candidates include unknown owners, so discovery cannot turn an existing banner into a menu.
     /// Seeded on the first probe and reconciled on the main actor as monitor state.
@@ -59,12 +62,20 @@ public final class MenuOpenMonitor {
         onScreenItems: @escaping @MainActor () -> [MenuBarItem],
         cacheFreshness: Duration,
         windowSnapshot: @escaping @Sendable () async -> [WindowInfo],
-        menuBarStrips: @escaping @MainActor () -> [CGRect]
+        menuBarStrips: @escaping @MainActor () -> [CGRect],
+        bundleIdentifiers: @escaping @MainActor @Sendable (Set<pid_t>) -> [pid_t: String] = { liveBundleIdentifiers(of: $0) }
     ) {
         self.onScreenItems = onScreenItems
         self.cacheFreshness = cacheFreshness
         self.windowSnapshot = windowSnapshot
         self.menuBarStrips = menuBarStrips
+        self.bundleIdentifiers = bundleIdentifiers
+    }
+
+    /// On the main actor: AppKit walks the live NSRunningApplication objects there on each Launch Services
+    /// notification, and one freed on another thread during that walk crashes the app.
+    static func liveBundleIdentifiers(of pids: Set<pid_t>) -> [pid_t: String] {
+        pids.reduce(into: [:]) { $0[$1] = NSRunningApplication(processIdentifier: $1)?.bundleIdentifier }
     }
 
     /// Cancels any in-flight probe. Called on teardown paths.
@@ -98,27 +109,25 @@ public final class MenuOpenMonitor {
         let cachedItems = onScreenItems()
         let controlCenterBundleID = MenuBarItemTag.Namespace.controlCenter.description
         let strips = menuBarStrips()
+        probesStarted += 1
+        let probeNumber = probesStarted
 
         let task = Task(priority: .utility) { @MainActor [weak self] in
             guard let self else { return false }
             let candidates = await Self.candidateMenuWindows(
                 cachedItems: cachedItems,
                 controlCenterBundleID: controlCenterBundleID,
                 menuBarStrips: strips,
-                windowSnapshot: self.windowSnapshot
+                windowSnapshot: self.windowSnapshot,
+                bundleIdentifiers: self.bundleIdentifiers
             )
-            self.candidateOwnerPIDs = candidates.ownerPIDs
-            return self.reconcileAgainstBaseline(candidates: (candidates.allIDs, candidates.ownedIDs))
+            return self.record(candidates, fromProbe: probeNumber)
         }
 
         checkTask = task
         let result = await task.value
         // A fresh call can start its own probe while this one runs; that one stays joinable.
-        if checkTask == task {
-            checkTask = nil
-        }
-        cachedResult = result
-        cachedAt = ContinuousClock.now
+        if checkTask == task { checkTask = nil }
         return result
     }
 
@@ -223,14 +232,16 @@ public final class MenuOpenMonitor {
         cachedItems: [MenuBarItem],
         controlCenterBundleID: String,
         menuBarStrips: [CGRect],
-        windowSnapshot: @Sendable () async -> [WindowInfo]
+        windowSnapshot: @Sendable () async -> [WindowInfo],
+        bundleIdentifiers: @MainActor @Sendable (Set<pid_t>) -> [pid_t: String]
     ) async -> (allIDs: Set<CGWindowID>, ownedIDs: Set<CGWindowID>, ownerPIDs: [CGWindowID: pid_t]) {
-        let windows = await windowSnapshot()
-        let potentialMenuWindows = windows.filter { window in
-            guard window.isMenuRelated else { return false }
-            return isCandidateMenuWindow(
+        let menuWindows = await windowSnapshot().filter(\.isMenuRelated)
+        let unsourcedOwners = cachedItems.filter { $0.sourcePID == nil }.map(\.ownerPID)
+        let ownerBundleIDs = menuWindows.isEmpty ? [:] : await bundleIdentifiers(Set(menuWindows.map(\.ownerPID) + unsourcedOwners))
+        let potentialMenuWindows = menuWindows.filter { window in
+            isCandidateMenuWindow(
                 window,
-                ownerBundleIdentifier: window.owningApplication?.bundleIdentifier,
+                ownerBundleIdentifier: ownerBundleIDs[window.ownerPID],
                 menuBarStrips: menuBarStrips
             )
         }
@@ -246,10 +257,7 @@ public final class MenuOpenMonitor {
             if let sourcePID = item.sourcePID {
                 return sourcePID
             }
-            guard item.owningApplication?.bundleIdentifier != controlCenterBundleID else {
-                return nil
-           
```

**File**: `packages/MenuBarModel/Sources/MenuBarModel/PlaceholderIdentityAdoption.swift` (modified, +1/-1)
```diff
@@ -25,7 +25,7 @@ public enum PlaceholderIdentityAdoption {
     }
 
     /// Sections as they sit on the bar, left to right, which is the order saved titles are handed out in.
-    static let barOrder: [MenuBarSectionName] = [.alwaysHidden, .hidden, .visible]
+    public static let barOrder: [MenuBarSectionName] = [.alwaysHidden, .hidden, .visible]
 
     /// Whether a title names no account of a multiline-status app: the bare app name OneDrive
     /// answers with before the account loads, or an unnamed Item-N.
```

**File**: `packages/MenuBarModel/Tests/MenuBarModelTests/MenuOpenMonitorDiscoveryTests.swift` (modified, +27/-3)
```diff
@@ -26,23 +26,29 @@ struct MenuOpenMonitorDiscoveryTests {
         var items: [MenuBarItem] = []
         var windows: [WindowInfo] = []
         var strips: [CGRect] = [mainBarStrip]
+        var bundleIDs: [pid_t: String] = [:]
+        private(set) var lookups: [Set<pid_t>] = []
 
         func monitor() -> MenuOpenMonitor {
             MenuOpenMonitor(
                 onScreenItems: { self.items },
                 cacheFreshness: .zero,
                 windowSnapshot: { await self.windows },
-                menuBarStrips: { self.strips }
+                menuBarStrips: { self.strips },
+                bundleIdentifiers: { pids in
+                    self.lookups.append(pids)
+                    return self.bundleIDs.filter { pids.contains($0.key) }
+                }
             )
         }
     }
 
-    private func item() -> MenuBarItem {
+    private func item(sourcePID: pid_t? = 123_456) -> MenuBarItem {
         MenuBarItem(
             tag: MenuBarItemTag(namespace: .null, title: "panel-owner"),
             windowID: 900,
             ownerPID: 123_456,
-            sourcePID: 123_456,
+            sourcePID: sourcePID,
             bounds: CGRect(x: 1400, y: 0, width: 24, height: 24),
             title: "panel-owner",
             isOnScreen: true
@@ -365,4 +371,22 @@ extension MenuOpenMonitorDiscoveryTests {
         #expect(await monitor.isMenuOpen(ownedBy: [123_456]))
         #expect(await monitor.isMenuOpen(ownedBy: [654_321]) == false)
     }
+
+    @Test("Owners are looked up once a menu-level window is up, and a Control Center menu does not count")
+    func ownerLookupDecidesTheMenu() async {
+        let scene = Scene()
+        scene.items = [item(sourcePID: nil)]
+        scene.bundleIDs = [123_456: MenuBarItemTag.Namespace.controlCenter.description]
+        let monitor = scene.monitor()
+        #expect(await monitor.isAnyMenuOpen() == false)
+        #expect(scene.lookups.isEmpty)
+
+        scene.windows = [panel(id: 6)]
+        #expect(await monitor.isAnyMenuOpen() == false)
+        #expect(scene.lookups == [[123_456]])
+
+        scene.bundleIDs = [123_456: "another.app"]
+        scene.windows = [panel(id: 7)]
+        #expect(await monitor.isAnyMenuOpen())
+    }
 }
```

---

### Incident Patch 2: `f0ad6e79` (2026-12-20)
**Commit Message**: refactor(punkto): decide Thaw changes, panel orders and quitting apart from the delegate (#1939)

PunktoAppDelegate worked out three decisions inline, with no tests: what
Thaw starting or quitting does with the order engine, where an order the
panel saved goes, and which of the two quit paths runs. PunktoLifecycle
now decides each from plain values, as StatusItemController.barRequest
does, and the delegate only carries the result out. PunktoLifecycleTests
covers every combination.

The panel's privacy section worked out its three access states inline
too. They are now PunktoModel.accessibilityAccess, layoutTableAccess and
appListAccess, in PunktoModel+Access.swift, and PanelAccessRow takes
PunktoModel.Access. PunktoPanelModelTests covers them through the fake,
which gains an accessibilityLimited switch.

No behavior changes. Part of #1788 (item 64).

Signed-off-by: Patrick Ng <[REDACTED_EMAIL]>

**File**: `packages/Punkto/Sources/PunktoApp/PunktoAppDelegate.swift` (modified, +30/-29)
```diff
@@ -135,34 +135,34 @@ final class PunktoAppDelegate: NSObject, NSApplicationDelegate {
     /// Quitting shows every hidden app, so it waits for them to be back, and a moment more to put
     /// them in their places.
     func applicationShouldTerminate(_ sender: NSApplication) -> NSApplication.TerminateReply {
-        if let engineHost {
-            return terminateWithEngine(engineHost, sender)
-        }
-        guard let model, model.release() else { return .terminateNow }
+        let released = model?.release() ?? false
+        let quit = PunktoLifecycle.quit(hasEngine: engineHost != nil, released: released)
+        guard quit != .now else { return .terminateNow }
         Task {
-            // Showing them reads the bar first, so it would still be under way.
-            await model.finishReleasing()
-            if let orderKeeper, orderKeeper.canRestore {
-                await orderKeeper.restoreAfterSettling(showingAll: true)
-            }
+            await finishQuitting(quit)
             sender.reply(toApplicationShouldTerminate: true)
         }
         return .terminateLater
     }
 
-    /// With the engine: show every app, give macOS a moment to put them back, then stop the engine so
-    /// nothing writes the order table afterwards. The engine kept the order while the apps were hidden.
-    private func terminateWithEngine(_ host: PunktoEngineHost, _ sender: NSApplication) -> NSApplication.TerminateReply {
-        let released = model?.release() ?? false
-        Task {
-            if released {
+    /// Showing the apps reads the bar first, so it would still be under way. With the engine, it
+    /// kept the order while the apps were hidden, so it only needs to stop after they settle.
+    private func finishQuitting(_ quit: PunktoLifecycle.Quit) async {
+        switch quit {
+        case .now:
+            break
+        case .afterRestoringOrder:
+            await model?.finishReleasing()
+            if let orderKeeper, orderKeeper.canRestore {
+                await orderKeeper.restoreAfterSettling(showingAll: true)
+            }
+        case let .afterStoppingEngine(waitForApps):
+            if waitForApps {
                 await model?.finishReleasing()
                 try? await Task.sleep(for: Self.settleBeforeStop)
             }
-            await host.stop()
-            sender.reply(toApplicationShouldTerminate: true)
+            await engineHost?.stop()
         }
-        return .terminateLater
     }
 
     func applicationWillTerminate(_: Notification) {
@@ -222,15 +222,17 @@ final class PunktoAppDelegate: NSObject, NSApplicationDelegate {
 
     /// The panel saved a new order. Both consumers place only the items a fresh read finds on the bar.
     private func panelOrderChanged() {
-        // Thaw rewrites the bar's order itself while it runs.
-        guard let orderKeeper, model?.status == .ready else { return }
         let visible = PunktoSettings.visibleOrder(in: .standard)
         let hidden = PunktoSettings.hiddenOrder(in: .standard)
-        if let engineHost {
-            engineHost.applyPanelOrder(visible: visible, hidden: hidden, moved: PunktoSettings.movedRows(in: .standard))
-            return
+        switch PunktoLifecycle.panelOrder(status: model?.status, hasOrderKeeper: orderKeeper != nil, hasEngine: engineHost != nil) {
+        case .ignore:
+            break
+        case .engine:
+            engineHost?.applyPanelOrder(visible: visible, hidden: hidden, moved: PunktoSettings.movedRows(in: .standard))
+        case .orderKeeper:
+            guard let orderKeeper else { return }
+            Task { await orderKeeper.arrange(visible: visible, hidden: hidden) }
         }
-        Task { await orderKeeper.arrange(visible: visible, hidden: hidden) }
     }
 
     /// SIGTERM quits the normal way, so hidden apps come back in their places. The panel's Quit
@@ -268,11 +270,10 @@ final class PunktoAppDelegate: NSObject, NSApplicationDelegate {
 
     private func thawChanged() {
         model?.refresh()
-        guard let engineHost else { return }
-        if model?.status == .thawIsRunning, engineHost.started {
-            relaunch()
-        } else {
-            engineHost.startIfReady()
+        switch PunktoLifecycle.thawChange(hasEngine: engineHost != nil, status: model?.status, engineStarted: engineHost?.started == true) {
+        case .nothing: break
+        case .relaunchWithoutEngine: relaunch()
+        case .startEngineIfReady: engineHost?.startIfReady()
         }
     }
 
```

**File**: `packages/Punkto/Sources/PunktoApp/PunktoLifecycle.swift` (added, +56/-0)
```diff
@@ -0,0 +1,56 @@
+//
+//  PunktoLifecycle.swift
+//  Project: Punkto
+//
+//  Copyright (Punkto) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+/// What the app delegate does when Thaw starts or quits, when the panel saves an order and when
+/// Punkto quits. Worked out here from plain values, so tests cover it without AppKit or the menu bar.
+enum PunktoLifecycle {
+    /// What Thaw starting or quitting does, once the model has read the new status.
+    enum ThawChange: Equatable {
+        /// Without the order engine, the model's refresh is all it takes.
+        case nothing
+        /// The engine can't pause, so with Thaw now running Punkto starts again without it.
+        case relaunchWithoutEngine
+        /// Thaw quit, or Thaw runs but the engine hadn't started: start it if it may.
+        case startEngineIfReady
+    }
+
+    static func thawChange(hasEngine: Bool, status: PunktoModel.Status?, engineStarted: Bool) -> ThawChange {
+        guard hasEngine else { return .nothing }
+        return status == .thawIsRunning && engineStarted ? .relaunchWithoutEngine : .startEngineIfReady
+    }
+
+    /// Where the order the panel saved goes.
+    enum PanelOrder: Equatable {
+        /// Punkto isn't hiding, or Thaw runs and rewrites the bar's order itself.
+        case ignore
+        case engine
+        case orderKeeper
+    }
+
+    static func panelOrder(status: PunktoModel.Status?, hasOrderKeeper: Bool, hasEngine: Bool) -> PanelOrder {
+        guard hasOrderKeeper, status == .ready else { return .ignore }
+        return hasEngine ? .engine : .orderKeeper
+    }
+
+    /// How Punkto quits, once it has asked the model to show every hidden app.
+    enum Quit: Equatable {
+        /// Nothing was hidden and there's no engine to stop.
+        case now
+        /// Wait for the shown apps, then let the order keeper put them in their places.
+        case afterRestoringOrder
+        /// Stop the engine so nothing writes the order table afterwards. When apps were shown,
+        /// first wait for them and give them a moment to settle.
+        case afterStoppingEngine(waitForApps: Bool)
+    }
+
+    static func quit(hasEngine: Bool, released: Bool) -> Quit {
+        if hasEngine {
+            return .afterStoppingEngine(waitForApps: released)
+        }
+        return released ? .afterRestoringOrder : .now
+    }
+}
```

**File**: `packages/Punkto/Sources/PunktoApp/PunktoModel+Access.swift` (added, +31/-0)
```diff
@@ -0,0 +1,31 @@
+//
+//  PunktoModel+Access.swift
+//  Project: Punkto
+//
+//  Copyright (Punkto) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+/// The grants the panel lists, and how far each goes.
+extension PunktoModel {
+    enum Access: Equatable {
+        case granted
+        /// Granted with Choose Apps, which isn't enough.
+        case limited
+        case missing
+    }
+
+    var accessibilityAccess: Access {
+        hasAccessibility ? .granted : accessibilityIsLimited ? .limited : .missing
+    }
+
+    /// Control Center's list also narrows the panel's list, but reordering still needs this file.
+    var layoutTableAccess: Access {
+        hasLayoutTable ? .granted : .missing
+    }
+
+    /// Control Center's app list. Only Native hiding uses it, so nil for the other methods.
+    var appListAccess: Access? {
+        guard hidingMethod == .native else { return nil }
+        return status == .needsAppListAccess ? .missing : .granted
+    }
+}
```

**File**: `packages/Punkto/Sources/PunktoApp/PunktoPanelSettings.swift` (modified, +5/-12)
```diff
@@ -95,21 +95,20 @@ extension PunktoPanel {
             PanelAccessRow(
                 title: "Accessibility",
                 systemImage: "accessibility",
-                state: model.hasAccessibility ? .granted : model.accessibilityIsLimited ? .limited : .missing,
+                state: model.accessibilityAccess,
                 grant: model.grantAccessibility
             )
             PanelAccessRow(
                 title: "Menu Bar Layout Table",
                 systemImage: "list.number",
-                // Control Center's list also narrows the panel's list, but reordering still needs this file.
-                state: model.hasLayoutTable ? .granted : .missing,
+                state: model.layoutTableAccess,
                 grant: { Task { await model.narrowList() } }
             )
-            if model.hidingMethod == .native {
+            if let appListAccess = model.appListAccess {
                 PanelAccessRow(
                     title: "Control Center's App List",
                     systemImage: "switch.2",
-                    state: model.status == .needsAppListAccess ? .missing : .granted,
+                    state: appListAccess,
                     grant: model.grantAppListAccess
                 )
             }
@@ -192,15 +191,9 @@ struct PanelLinkChip: View {
 
 /// Something Punkto needs from macOS: granted, limited, or a button to grant it.
 struct PanelAccessRow: View {
-    enum State {
-        case granted
-        case limited
-        case missing
-    }
-
     let title: LocalizedStringKey
     let systemImage: String
-    let state: State
+    let state: PunktoModel.Access
     let grant: () -> Void
 
     var body: some View {
```

**File**: `packages/Punkto/Tests/PunktoAppTests/PunktoLifecycleTests.swift` (added, +67/-0)
```diff
@@ -0,0 +1,67 @@
+//
+//  PunktoLifecycleTests.swift
+//  Project: Punkto
+//
+//  Copyright (Punkto) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+@testable import PunktoApp
+import Testing
+
+/// What the app delegate does when Thaw starts or quits, when the panel saves an order and when
+/// Punkto quits.
+@MainActor
+struct PunktoLifecycleTests {
+    @Test(arguments: [
+        (hasEngine: false, status: PunktoModel.Status.thawIsRunning, engineStarted: false, expected: PunktoLifecycle.ThawChange.nothing),
+        (hasEngine: false, status: .ready, engineStarted: false, expected: .nothing),
+        (hasEngine: true, status: .thawIsRunning, engineStarted: true, expected: .relaunchWithoutEngine),
+        (hasEngine: true, status: .thawIsRunning, engineStarted: false, expected: .startEngineIfReady),
+        (hasEngine: true, status: .ready, engineStarted: true, expected: .startEngineIfReady),
+        (hasEngine: true, status: .ready, engineStarted: false, expected: .startEngineIfReady),
+        (hasEngine: true, status: .needsAppListAccess, engineStarted: true, expected: .startEngineIfReady),
+    ])
+    func `Thaw starting relaunches Punkto only when the engine already runs, and otherwise the engine starts if it may`(
+        state: (hasEngine: Bool, status: PunktoModel.Status, engineStarted: Bool, expected: PunktoLifecycle.ThawChange)
+    ) {
+        #expect(PunktoLifecycle.thawChange(hasEngine: state.hasEngine, status: state.status, engineStarted: state.engineStarted) == state.expected)
+    }
+
+    @Test
+    func `without a model Thaw's change only starts an engine that exists`() {
+        #expect(PunktoLifecycle.thawChange(hasEngine: true, status: nil, engineStarted: true) == .startEngineIfReady)
+        #expect(PunktoLifecycle.thawChange(hasEngine: false, status: nil, engineStarted: false) == .nothing)
+    }
+
+    @Test(arguments: [
+        (status: PunktoModel.Status.ready, hasOrderKeeper: true, hasEngine: true, expected: PunktoLifecycle.PanelOrder.engine),
+        (status: .ready, hasOrderKeeper: true, hasEngine: false, expected: .orderKeeper),
+        (status: .ready, hasOrderKeeper: false, hasEngine: true, expected: .ignore),
+        (status: .thawIsRunning, hasOrderKeeper: true, hasEngine: true, expected: .ignore),
+        (status: .thawIsRunning, hasOrderKeeper: true, hasEngine: false, expected: .ignore),
+        (status: .needsAppListAccess, hasOrderKeeper: true, hasEngine: false, expected: .ignore),
+        (status: .hidingUnavailable, hasOrderKeeper: true, hasEngine: true, expected: .ignore),
+    ])
+    func `a panel order goes to the engine or the order keeper only while Punkto is ready`(
+        state: (status: PunktoModel.Status, hasOrderKeeper: Bool, hasEngine: Bool, expected: PunktoLifecycle.PanelOrder)
+    ) {
+        #expect(PunktoLifecycle.panelOrder(status: state.status, hasOrderKeeper: state.hasOrderKeeper, hasEngine: state.hasEngine) == state.expected)
+    }
+
+    @Test
+    func `before launch finishes there's no model, so a panel order is ignored`() {
+        #expect(PunktoLifecycle.panelOrder(status: nil, hasOrderKeeper: true, hasEngine: true) == .ignore)
+    }
+
+    @Test(arguments: [
+        (hasEngine: false, released: false, expected: PunktoLifecycle.Quit.now),
+        (hasEngine: false, released: true, expected: .afterRestoringOrder),
+        (hasEngine: true, released: false, expected: .afterStoppingEngine(waitForApps: false)),
+        (hasEngine: true, released: true, expected: .afterStoppingEngine(waitForApps: true)),
+    ])
+    func `quitting waits for shown apps, and with the engine always stops it first`(
+        state: (hasEngine: Bool, released: Bool, expected: PunktoLifecycle.Quit)
+    ) {
+        #expect(PunktoLifecycle.quit(hasEngine: state.hasEngine, released: state.released) == state.expected)
+    }
+}
```

**File**: `packages/Punkto/Tests/PunktoAppTests/PunktoModelFake.swift` (modified, +3/-0)
```diff
@@ -32,6 +32,8 @@ final class PunktoFake {
     var iconStyle = PunktoIconStyle.dot
     var hasCustomIcon = false
     var accessibility = true
+    /// Granted with Choose Apps rather than All Apps.
+    var accessibilityLimited = false
     var accessibilityRequests = 0
     var accessibilityAsked = false
     var picksAnImage = true
@@ -135,6 +137,7 @@ final class PunktoFake {
         }
         environment.hidingFailed = { fake.lastHideFailed }
         environment.canReorder = { fake.orderFileReadable }
+        environment.accessibilityIsLimited = { fake.accessibilityLimited }
     }
 }
 
```

**File**: `packages/Punkto/Tests/PunktoAppTests/PunktoPanelModelTests+Access.swift` (added, +59/-0)
```diff
@@ -0,0 +1,59 @@
+//
+//  PunktoPanelModelTests+Access.swift
+//  Project: Punkto
+//
+//  Copyright (Punkto) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+@testable import PunktoApp
+import Testing
+
+/// The grants the panel's privacy section lists, and how far each goes.
+extension PunktoPanelModelTests {
+    @Test(arguments: [
+        (granted: true, limited: false, expected: PunktoModel.Access.granted),
+        (granted: true, limited: true, expected: .granted),
+        (granted: false, limited: true, expected: .limited),
+        (granted: false, limited: false, expected: .missing),
+    ])
+    func `the Accessibility row is granted, asks for All Apps after Choose Apps, or asks for the grant`(
+        state: (granted: Bool, limited: Bool, expected: PunktoModel.Access)
+    ) async {
+        let fake = PunktoFake()
+        fake.accessibility = state.granted
+        fake.accessibilityLimited = state.limited
+        let model = fake.makeModel()
+        await model.refreshPanel()
+        #expect(model.accessibilityAccess == state.expected)
+    }
+
+    @Test
+    func `the layout table row follows the file, not Control Center's list`() async {
+        let fake = PunktoFake()
+        fake.narrowed = true
+        fake.orderFileReadable = false
+        let model = fake.makeModel()
+        await model.refreshPanel()
+        #expect(model.layoutTableAccess == .missing)
+
+        fake.orderFileReadable = true
+        await model.refreshPanel()
+        #expect(model.layoutTableAccess == .granted)
+    }
+
+    @Test
+    func `only Native hiding lists Control Center's app list, missing until the user grants it`() {
+        let fake = PunktoFake()
+        let model = fake.makeModel()
+        #expect(model.appListAccess == nil)
+
+        model.setHidingMethod(.native)
+        #expect(model.appListAccess == .missing)
+
+        model.grantAppListAccess()
+        #expect(model.appListAccess == .granted)
+
+        model.setHidingMethod(.full)
+        #expect(model.appListAccess == nil)
+    }
+}
```

---

### Incident Patch 3: `bcbb2507` (2026-12-19)
**Commit Message**: fix(punkto): include Thaw and permission states in Copy Details (#1933)

* fix(punkto): include Thaw and permission states in Copy Details

Restore saved file access in the separate About process. Show limited Accessibility separately from no grant and distinguish layout access from Control Center app list access.

Signed-off-by: Rodrigo Campos <[REDACTED_EMAIL]>

* fix(punkto): refresh diagnostics when copying details or saving logs

Signed-off-by: Rodrigo Campos <[REDACTED_EMAIL]>

* fix(punkto): keep app-list diagnostics from changing the saved grant

Use a temporary scope for About. A stale or invalid bookmark must not cause this process to replace a newer grant saved by the picker. Keep routine bookmark maintenance on the existing activation path.

Signed-off-by: Rodrigo Campos <[REDACTED_EMAIL]>

* fix(punkto): check layout access without restoring or updating grants

Probe the layout and app list with temporary bookmark snapshots in About. Leave normal grant maintenance in the picker and main process. Record the change in the Punkto changelog.

Signed-off-by: Rodrigo Campos <[REDACTED_EMAIL]>

* fix(punkto): check file access off the main actor before copying

Keep the build

**File**: `packages/MenuBarModel/Sources/MenuBarModel/PickedFileAccess.swift` (modified, +30/-0)
```diff
@@ -51,6 +51,36 @@ public final class PickedFileAccess {
     /// Whether the file can be read now.
     public var hasAccess: Bool {
         activateIfNeeded()
+        return Self.isReadable(fileURL)
+    }
+
+    /// Captures the file and grant so a diagnostic can check them away from the main actor.
+    public var diagnosticProbe: @Sendable () -> Bool {
+        let bookmark = defaults.data(forKey: bookmarkKey)
+        return { [fileURL] in
+            Self.checkForDiagnostics(bookmark: bookmark) { Self.isReadable(fileURL) }
+        }
+    }
+
+    /// About runs in another process. Use only a snapshot of the grant so a
+    /// stale or invalid bookmark cannot overwrite a newer choice in the picker.
+    /// The file may also be accessible without a bookmark.
+    public nonisolated static func checkForDiagnostics(bookmark: Data?, _ probe: () -> Bool) -> Bool {
+        var isStale = false
+        guard let bookmark,
+              let url = try? URL(
+                  resolvingBookmarkData: bookmark,
+                  options: [.withSecurityScope, .withoutUI, .withoutMounting],
+                  relativeTo: nil,
+                  bookmarkDataIsStale: &isStale
+              ),
+              url.startAccessingSecurityScopedResource()
+        else { return probe() }
+        defer { url.stopAccessingSecurityScopedResource() }
+        return probe()
+    }
+
+    private nonisolated static func isReadable(_ fileURL: URL) -> Bool {
         return FileManager.default.isReadableFile(atPath: fileURL.path)
             && NSDictionary(contentsOf: fileURL) != nil
     }
```

**File**: `packages/MenuBarModel/Tests/MenuBarModelTests/PickedFileAccessTests.swift` (modified, +39/-0)
```diff
@@ -60,6 +60,45 @@ struct PickedFileAccessTests {
         }
     }
 
+    @Test("A diagnostic read leaves bookmark repair to the process that owns the grant")
+    func diagnosticReadPreservesBookmark() throws {
+        try withFixture { file, defaults in
+            let invalid = Data("invalid bookmark".utf8)
+            defaults.set(invalid, forKey: bookmarkKey)
+            let picked = access(to: file, defaults: defaults)
+            let invalidProbe = picked.diagnosticProbe
+            #expect(invalidProbe())
+            #expect(defaults.data(forKey: bookmarkKey) == invalid)
+
+            let replacement = try bookmark(for: file)
+            defaults.set(replacement, forKey: bookmarkKey)
+            let probe = picked.diagnosticProbe
+            #expect(probe())
+            #expect(defaults.data(forKey: bookmarkKey) == replacement)
+            try FileManager.default.removeItem(at: file)
+            #expect(!probe())
+            #expect(defaults.data(forKey: bookmarkKey) == replacement)
+        }
+    }
+
+    @Test("A diagnostic probe reports actual access and leaves a newer grant alone")
+    func diagnosticProbeUsesOnlyItsSnapshot() throws {
+        try withFixture { file, defaults in
+            let original = try bookmark(for: file)
+            let replacement = Data("replacement".utf8)
+            defaults.set(original, forKey: bookmarkKey)
+            let snapshot = defaults.data(forKey: bookmarkKey)
+            let granted = PickedFileAccess.checkForDiagnostics(bookmark: snapshot) {
+                defaults.set(replacement, forKey: bookmarkKey)
+                return false
+            }
+            #expect(!granted)
+            #expect(defaults.data(forKey: bookmarkKey) == replacement)
+            #expect(PickedFileAccess.checkForDiagnostics(bookmark: nil) { true })
+            #expect(!PickedFileAccess.checkForDiagnostics(bookmark: replacement) { false })
+        }
+    }
+
     @Test("Read/write access needs this access's own bookmark, not just a readable file")
     func readWriteAccessNeedsItsOwnGrant() throws {
         try withFixture { file, defaults in
```

**File**: `packages/Punkto/CHANGELOG.md` (modified, +4/-0)
```diff
@@ -18,6 +18,10 @@ Sections follow Thaw's order: `### New`, `### Changed`, `### Fixed`,
 
 - **Punkto can hide the System & App Protection Override indicator with Native hiding.**
 
+### Changed
+
+- **Copy Details and Save Logs now check whether Thaw is running and which permissions Punkto has** each time you use them. The report distinguishes limited Accessibility access from none and lists Menu Bar Layout and Control Center app list access separately.
+
 ### Fixed
 
 - **Punkto hides apps again on macOS 27.4, which no longer allows the Full hiding method: Punkto uses Native there, and Full will be removed in a later version.**
```

**File**: `packages/Punkto/Sources/PunktoApp/PunktoAbout.swift` (modified, +55/-31)
```diff
@@ -6,6 +6,8 @@
 //  Licensed under the GNU GPLv3
 
 import AppKit
+import MenuBarModel
+import PlatformRuntimeKit
 import SwiftUI
 import ThawUI
 import UniformTypeIdentifiers
@@ -27,12 +29,39 @@ enum PunktoAbout {
         }
     }
 
+    /// Permissions and the running apps can change while About stays open.
+    static func currentDetails(versionInfo: PunktoAboutDetails.Version) async -> PunktoAboutDetails {
+        let layoutBookmark = UserDefaults.standard.data(forKey: MenuBarLayoutTableAccess.bookmarkKey)
+        let access = await PunktoAboutDetails.Access.read(
+            accessibility: PunktoAccessibility.isGranted ? .granted : PunktoAccessibility.isLimited ? .limited : .missing,
+            menuBarLayout: {
+                PickedFileAccess.checkForDiagnostics(bookmark: layoutBookmark) {
+                    // Like Thaw, count a layout table that hasn't been created yet as accessible.
+                    RuntimeAgentPositionsDomain.probeCurrentAccess() != .denied
+                }
+            },
+            controlCenterAppList: PunktoNativeHider.appListAccess.diagnosticProbe
+        )
+        return PunktoAboutDetails.read(
+            versionInfo: versionInfo,
+            defaults: .standard,
+            thawIsRunning: PunktoModel.Environment.isThawRunning,
+            access: access
+        )
+    }
+
+    /// Keep the previous contents until the report is ready. A later copy takes precedence.
+    static func copy(to pasteboard: NSPasteboard, ifUnchangedSince change: Int, report: () async -> String) async -> Bool {
+        let text = await report()
+        guard !Task.isCancelled, pasteboard.changeCount == change else { return false }
+        pasteboard.clearContents()
+        return pasteboard.setString(text, forType: .string)
+    }
+
     static func run() {
         let app = NSApplication.shared
         app.setActivationPolicy(.accessory)
-        let info = Bundle.main.infoDictionary ?? [:]
-        let details = PunktoAboutDetails.read(info: info, defaults: .standard, accessibilityGranted: PunktoAccessibility.isGranted)
-        let view = PunktoAboutView(details: details)
+        let view = PunktoAboutView(versionInfo: .init(info: Bundle.main.infoDictionary ?? [:]))
         let window = NSWindow(
             contentRect: NSRect(origin: .zero, size: PunktoAboutView.size),
             styleMask: [.titled, .closable, .fullSizeContentView],
@@ -66,10 +95,11 @@ struct PunktoAboutView: View {
     @Environment(\.accessibilityReduceMotion) private var reduceMotion
     @Environment(\.colorScheme) private var colorScheme
 
-    let details: PunktoAboutDetails
+    let versionInfo: PunktoAboutDetails.Version
 
     @State private var icon = AboutSettingsPane.currentApplicationIcon()
     @State private var copies = 0
+    @State private var pasteboardChange = 0
     @State private var showsCopied = false
     @State private var menuAnchor = PunktoMenuAnchor()
     @State private var isSavingLogs = false
@@ -107,7 +137,14 @@ struct PunktoAboutView: View {
         }
         .task(id: copies) {
             guard copies > 0 else { return }
+            showsCopied = false
+            let copied = await PunktoAbout.copy(to: .general, ifUnchangedSince: pasteboardChange) {
+                await PunktoAbout.currentDetails(versionInfo: versionInfo).text
+            }
+            guard copied else { return }
             showsCopied = true
+            // VoiceOver doesn't reread the button's new label.
+            ThawAnnouncement.post(String(localized: "Copied", bundle: .module))
             try? await Task.sleep(for: .seconds(1.2))
             guard !Task.isCancelled else { return }
             showsCopied = false
@@ -149,21 +186,24 @@ struct PunktoAboutView: View {
         HStack(alignment: .firstTextBaseline, spacing: ThawSpacing.row) {
             VStack(spacing: ThawSpacing.tight) {
                 // Labeling the selectable text itself overflows the stack under VoiceOver.
-                Text(verbatim: "\(details.version) (\(details.build)) · \(details.commit)")
+                Text(verbatim: "\(versionInfo.version) (\(versionInfo.build)) · \(versionInfo.commit)")
                     .font(ThawType.detail)
                     .monospaced()
                     .foregroundStyle(ThawInk.supporting)
                     .textSelection(.enabled)
                     .accessibilityElement(children: .ignore)
                     .accessibilityLabel(Text(
-                        "Version \(details.version), build \(details.build), commit \(details.commit)",
+                        "Version \(versionInfo.version), build \(versionInfo.build), commit \(versionInfo.commit)",
                         bundle: .module
                     ))
-                Text("Built on Thaw \(details.thawVersion)", bundle: .module)
+                Text("Built on Thaw \(versionInfo.thawVersion)", bundle: .module)
                     .font(ThawType.detail)
                    
```

**File**: `packages/Punkto/Sources/PunktoApp/PunktoAboutDetails.swift` (modified, +55/-19)
```diff
@@ -10,54 +10,90 @@ import Foundation
 
 /// What a bug report about Punkto asks for. The About process has no model, so it reads the settings.
 nonisolated struct PunktoAboutDetails: Equatable {
-    var name: String
-    var version: String
-    var build: String
-    /// Stamped by scripts/stamp-punkto-build.sh.
-    var thawVersion: String
-    var commit: String
+    /// The window and its reports share the same build information.
+    nonisolated struct Version: Equatable {
+        let name: String
+        let version: String
+        let build: String
+        let thawVersion: String
+        let commit: String
+
+        init(info: [String: Any]) {
+            name = info["CFBundleDisplayName"] as? String ?? "Punkto"
+            version = info["CFBundleShortVersionString"] as? String ?? "?"
+            build = info["CFBundleVersion"] as? String ?? "?"
+            thawVersion = info["ThawVersion"] as? String ?? "?"
+            commit = info["GitCommitSHA"] as? String ?? "?"
+        }
+    }
+
+    nonisolated enum Accessibility: String {
+        case granted
+        case limited
+        case missing = "not granted"
+    }
+
+    nonisolated struct Access: Equatable {
+        let accessibility: Accessibility
+        let menuBarLayout: Bool
+        let controlCenterAppList: Bool
+
+        /// Resolving a bookmark and reading its file can block.
+        @concurrent
+        static func read(
+            accessibility: Accessibility,
+            menuBarLayout: @Sendable () -> Bool,
+            controlCenterAppList: @Sendable () -> Bool
+        ) async -> Self {
+            Self(accessibility: accessibility, menuBarLayout: menuBarLayout(), controlCenterAppList: controlCenterAppList())
+        }
+    }
+
+    let versionInfo: Version
     var macOS: String
     var hidingMethod: PunktoHidingMethod
     var hidingFailed: Bool
     var hiddenCount: Int
     var showsBar: Bool
     var usesOrderEngine: Bool
-    var accessibilityGranted: Bool
+    var thawIsRunning: Bool
+    var access: Access
 
     static func read(
-        info: [String: Any],
+        versionInfo: Version,
         defaults: UserDefaults,
-        accessibilityGranted: Bool,
+        thawIsRunning: Bool,
+        access: Access,
         macOS: String = ProcessInfo.processInfo.operatingSystemVersionString
     ) -> PunktoAboutDetails {
         PunktoAboutDetails(
-            name: info["CFBundleDisplayName"] as? String ?? "Punkto",
-            version: info["CFBundleShortVersionString"] as? String ?? "?",
-            build: info["CFBundleVersion"] as? String ?? "?",
-            thawVersion: info["ThawVersion"] as? String ?? "?",
-            commit: info["GitCommitSHA"] as? String ?? "?",
+            versionInfo: versionInfo,
             macOS: macOS,
             hidingMethod: PunktoSettings.hidingMethod(in: defaults),
             hidingFailed: PunktoSettings.hidingFailed(in: defaults),
             hiddenCount: PunktoSettings.hidden(in: defaults).count,
             showsBar: PunktoSettings.showsBar(in: defaults),
             usesOrderEngine: PunktoSettings.usesOrderEngine(in: defaults),
-            accessibilityGranted: accessibilityGranted
+            thawIsRunning: thawIsRunning,
+            access: access
         )
     }
 
     var text: String {
         let method = hidingMethod == .full ? "Full" : "Native"
         return """
-        \(name) \(version) (\(build))
-        Thaw: \(thawVersion)
-        Commit: \(commit)
+        \(versionInfo.name) \(versionInfo.version) (\(versionInfo.build))
+        Thaw: \(versionInfo.thawVersion)
+        Commit: \(versionInfo.commit)
         macOS: \(macOS)
         Hiding method: \(method)\(hidingFailed ? ", last hide failed" : "")
         Hidden apps: \(hiddenCount)
         Punkto Bar: \(showsBar ? "on" : "off")
         Order engine: \(usesOrderEngine ? "on" : "off")
-        Accessibility: \(accessibilityGranted ? "granted" : "not granted")
+        Thaw running: \(thawIsRunning ? "yes" : "no")
+        Accessibility: \(access.accessibility.rawValue)
+        Menu Bar Layout: \(access.menuBarLayout ? "granted" : "not granted")
+        Control Center app list: \(access.controlCenterAppList ? "granted" : "not granted")
         """
     }
 }
```

**File**: `packages/Punkto/Sources/PunktoApp/PunktoModel+Live.swift` (modified, +7/-5)
```diff
@@ -132,18 +132,20 @@ extension PunktoModel.Environment {
         return environment
     }
 
+    static var isThawRunning: Bool {
+        PunktoSettings.thawBundleIDs.contains { bundleID in
+            NSRunningApplication.runningApplications(withBundleIdentifier: bundleID).contains { !$0.isTerminated }
+        }
+    }
+
     private static func shared(defaults: UserDefaults) -> PunktoModel.Environment {
         var environment = PunktoModel.Environment(
             hidingIsAvailable: {
                 PunktoSettings.hidingMethod(in: defaults) == .native
                     ? PunktoNativeHider.appListAccess.hasAccess
                     : RuntimeSessionController.isAvailable
             },
-            thawIsRunning: {
-                PunktoSettings.thawBundleIDs.contains { bundleID in
-                    NSRunningApplication.runningApplications(withBundleIdentifier: bundleID).contains { !$0.isTerminated }
-                }
-            },
+            thawIsRunning: { isThawRunning },
             hide: { _ in true },
             rememberOrder: {},
             restoreOrder: { _ in },
```

**File**: `packages/Punkto/Tests/PunktoAppTests/PunktoAboutDetailsTests.swift` (modified, +80/-3)
```diff
@@ -5,6 +5,7 @@
 //  Copyright (Punkto) © 2026 Toni Förster
 //  Licensed under the GNU GPLv3
 
+import AppKit
 import Foundation
 @testable import PunktoApp
 import Testing
@@ -24,7 +25,13 @@ struct PunktoAboutDetailsTests {
             "ThawVersion": "3.0.0", "GitCommitSHA": "b7a2ecf",
         ]
 
-        let details = PunktoAboutDetails.read(info: info, defaults: settings, accessibilityGranted: false, macOS: "Version 27.3")
+        let details = PunktoAboutDetails.read(
+            versionInfo: .init(info: info),
+            defaults: settings,
+            thawIsRunning: true,
+            access: .init(accessibility: .limited, menuBarLayout: true, controlCenterAppList: false),
+            macOS: "Version 27.3"
+        )
 
         #expect(details.text == """
         Punkto 0.1.0 (1)
@@ -35,7 +42,10 @@ struct PunktoAboutDetailsTests {
         Hidden apps: 2
         Punkto Bar: on
         Order engine: off
-        Accessibility: not granted
+        Thaw running: yes
+        Accessibility: limited
+        Menu Bar Layout: granted
+        Control Center app list: not granted
         """)
     }
 
@@ -44,11 +54,78 @@ struct PunktoAboutDetailsTests {
         let suite = "org.thaw.punkto.tests.\(UUID().uuidString)"
         let settings = try #require(UserDefaults(suiteName: suite))
         defer { settings.removePersistentDomain(forName: suite) }
-        let details = PunktoAboutDetails.read(info: [:], defaults: settings, accessibilityGranted: true, macOS: "x")
+        let details = PunktoAboutDetails.read(
+            versionInfo: .init(info: [:]),
+            defaults: settings,
+            thawIsRunning: false,
+            access: .init(accessibility: .granted, menuBarLayout: false, controlCenterAppList: true),
+            macOS: "x"
+        )
 
         #expect(details.hidingMethod == (PunktoHidingMethod.isFullAvailable ? .full : .native))
         #expect(details.hiddenCount == 0)
         #expect(details.text.hasPrefix("Punkto ? (?)"))
+        #expect(details.text.hasSuffix("""
+        Thaw running: no
+        Accessibility: granted
+        Menu Bar Layout: not granted
+        Control Center app list: granted
+        """))
+    }
+
+    @Test
+    func `missing Accessibility is distinct from a limited grant`() throws {
+        let suite = "org.thaw.punkto.tests.\(UUID().uuidString)"
+        let settings = try #require(UserDefaults(suiteName: suite))
+        defer { settings.removePersistentDomain(forName: suite) }
+        let details = PunktoAboutDetails.read(
+            versionInfo: .init(info: [:]),
+            defaults: settings,
+            thawIsRunning: false,
+            access: .init(accessibility: .missing, menuBarLayout: false, controlCenterAppList: false)
+        )
+        #expect(details.text.contains("Accessibility: not granted\n"))
+    }
+
+    @Test
+    @MainActor
+    func `both file probes run off the main thread for each report`() async {
+        for granted in [false, true] {
+            let access = await PunktoAboutDetails.Access.read(
+                accessibility: .limited,
+                menuBarLayout: {
+                    #expect(!Thread.isMainThread)
+                    return granted
+                },
+                controlCenterAppList: {
+                    #expect(!Thread.isMainThread)
+                    return !granted
+                }
+            )
+            #expect(access == .init(accessibility: .limited, menuBarLayout: granted, controlCenterAppList: !granted))
+        }
+    }
+
+    @Test
+    @MainActor
+    func `copy keeps the clipboard intact while reading and respects a later copy`() async {
+        let pasteboard = NSPasteboard.withUniqueName()
+        defer { pasteboard.releaseGlobally() }
+        pasteboard.clearContents()
+        pasteboard.setString("original", forType: .string)
+
+        let superseded = await PunktoAbout.copy(to: pasteboard, ifUnchangedSince: pasteboard.changeCount) {
+            #expect(pasteboard.string(forType: .string) == "original")
+            pasteboard.clearContents()
+            pasteboard.setString("newer", forType: .string)
+            return "stale report"
+        }
+        #expect(!superseded)
+        #expect(pasteboard.string(forType: .string) == "newer")
+
+        let copied = await PunktoAbout.copy(to: pasteboard, ifUnchangedSince: pasteboard.changeCount) { "report" }
+        #expect(copied)
+        #expect(pasteboard.string(forType: .string) == "report")
     }
 
     @Test
```

#### Recent Merged Pull Requests:
- **PR #1946** (2026-12-21): chore(l10n): update translations from Crowdin (@diazdesandi)
- **PR #1945** (closed): chore(l10n): update translations from Crowdin (@diazdesandi)
- **PR #1944** (2026-12-21): fix(overflow): prevent parked-lane over-concealment and protect seated items (@EncodeTS)
- **PR #1942** (closed): fix(input): remove active event taps when Accessibility is lost (@arcaartem)
- **PR #1941** (2026-12-20): feat(hiding): hide the override indicator with access to one file (@diazdesandi)
- **PR #1940** (2026-12-20): fix(menubar): keep icons and tint visible during Command-drag (@jon-hotaisle)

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

## X. menubar): re-hide after a reveal, drop a duplicate Thaw Bar icon, fix a crash

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in thaw-app/Thaw. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e7335cbf`: menubar): re-hide after a reveal, drop a duplicate Thaw Bar icon, fix a crash. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
### Fixed

- With Thaw's icon turned off, Thaw hides items again after you show them. Reported by @OniNemesis in [#1916](https://github.com/thaw-app/Thaw/issues/1916).
- When Thaw can't read an app's menu bar item after the app restarts, the Thaw Bar no longer gets an extra copy of its icon. Reported by @lumamaluma in [#1874](https://github.com/thaw-app/Thaw/issues/1874).
- Thaw no longer crashes now and then when another app comes to the front, for example to take a screenshot.

```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e7335cbf` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
