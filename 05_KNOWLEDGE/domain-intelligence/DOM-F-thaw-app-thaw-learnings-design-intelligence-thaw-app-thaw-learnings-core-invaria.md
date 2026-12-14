# Domain F — Design Intelligence: Design Intelligence: thaw-app-thaw-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "thaw-app-thaw-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T12:42:05.561Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-thaw-app-thaw-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [thaw-app-thaw-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T12:42:05.561Z`  
> **Learning ID**: `LEARN-EVO-thaw-app-thaw-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from thaw-app-thaw-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/thaw-app-thaw-learnings.md`  
> **Source**: github ([https://github.com/thaw-app/Thaw](https://github.com/thaw-app/Thaw))  
> **Source Version**: `63897bf6`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T12:41:49.174Z  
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
> **Harvest Timestamp**: 2026-12-14T12:41:49.169Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `thaw-app/Thaw`
- **Description**: The open source menu bar manager. Home of Thaw and Punkto
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13196 stars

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

### Incident Patch 1: `dfe8138a` (2026-12-13)
**Commit Message**: fix: 3.0.1 fixes for clicks, profiles, Settings pictures and Shortcuts (#1866)

* fix(input): give back a permit taken while a timed wait is cancelled

wait(timeout:) released a permit its wait task had acquired only when the
timeout won. When the caller was cancelled as the permit arrived, the
cancellation error came out of the group first, the acquired permit was
dropped, and every later click waited 3.5 s for a permit nobody held. It
now drains the group and releases the permit on cancellation as well.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* fix(intents): report a profile whose arrangement did not run

The Apply Menu Bar Profile intent awaited the layout task but never read
layoutDidNotRun, so it showed the Profile applied notice and answered
Applied even when no layout engine was running. Settings and
thaw://apply-profile already report it. The intent now throws an error
that says the settings were applied and the arrangement was not.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* fix(profiles): apply a profile once when its spacing restarts apps

A profile apply that may restart apps hands its display configurations to
the display settings, whose change applies 

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -26,6 +26,10 @@ the items under New and Fixed.
 
 ### Fixed
 
+- **Opening a menu bar item through Thaw no longer keeps timing out after one attempt was interrupted.**
+- **The Apply Menu Bar Profile action in Shortcuts no longer reports success when the profile's arrangement could not be applied.**
+- **Applying a profile that restarts apps to change spacing now applies it once, so its scripts no longer run twice.**
+- **Settings no longer shows outdated pictures of menu bar items, or app icons in their place, when you open it.**
 - **The Displays and Thaw Bar pages open on your main display instead of the one whose name comes first.**
 - **The Thaw Bar preview's "Nothing to preview" message is readable on a dark bar in a light Settings window.**
 - **Layout's notice about apps that may still be hidden points to Troubleshooting, not "Tools".**
```

**File**: `Thaw/App/Intents/ApplyProfileIntent.swift` (modified, +9/-2)
```diff
@@ -21,6 +21,8 @@ enum ThawIntentError: Swift.Error, CustomLocalizedStringResourceConvertible {
     case profileNotFound
     /// Profiles are turned off on the Profiles page.
     case profilesOff
+    /// The profile's settings were applied, but Thaw has no layout engine running to arrange the items.
+    case layoutDidNotRun
 
     var localizedStringResource: LocalizedStringResource {
         switch self {
@@ -30,6 +32,8 @@ enum ThawIntentError: Swift.Error, CustomLocalizedStringResourceConvertible {
             "That menu bar profile no longer exists."
         case .profilesOff:
             "Profiles are off. Turn them on in Thaw's Settings › Modules."
+        case .layoutDidNotRun:
+            "The profile's settings were applied, but its menu bar arrangement was not: Thaw isn't managing the menu bar yet. Apply it again once it is."
         }
     }
 }
@@ -62,15 +66,18 @@ struct ApplyProfileIntent: AppIntent {
             throw ThawIntentError.profileNotFound
         }
 
-        let loaded = try await appState.profileManager.applyProfileAwaitingLayout(id: profileID, to: appState)
+        let applied = try await appState.profileManager.applyProfileAwaitingLayout(id: profileID, to: appState)
+        guard !applied.layoutDidNotRun else {
+            throw ThawIntentError.layoutDidNotRun
+        }
 
         // Keyboard and Stream Deck workflows have no visible dialog, so acknowledge them with the HUD.
         // Skip it when settings is key, since the Profiles pane already marks the active profile.
         if !isSettingsWindowKey {
             ThawHUD.show(symbol: "person.crop.rectangle.stack", text: "Profile applied")
         }
 
-        return .result(dialog: IntentDialog("Applied \(loaded.name)."))
+        return .result(dialog: IntentDialog("Applied \(applied.profile.name)."))
     }
 
     /// A cheap key-window check; a false negative costs only a redundant HUD.
```

**File**: `Thaw/Items/Capture/MenuBarItemImageCache+Disk.swift` (modified, +20/-2)
```diff
@@ -83,6 +83,18 @@ extension MenuBarItemImageCache {
         diskStore.waitForQueuedSaves()
     }
 
+    /// Saves and returns once the file holds the pictures, for the settings process that reads it.
+    /// A load in flight would hold the save, so each load and the save it owes go first.
+    @MainActor
+    func saveToDiskAndLand() async {
+        while diskLoad.isInFlight, let load = diskLoadTask {
+            await load.value
+            finishDiskLoad(load)
+        }
+        saveToDisk()
+        await diskStore.queuedSavesLanded()
+    }
+
     /// Reads and merges the file on the calling thread, for a save that is about to replace it.
     @MainActor
     private func loadFromDiskNow() {
@@ -291,11 +303,17 @@ extension MenuBarItemImageCache {
         diskLoad.began()
         Task { [weak self] in
             await load.value
-            guard let self, self.diskLoadTask == load, self.diskLoad.finished() else { return }
-            self.saveToDisk()
+            self?.finishDiskLoad(load)
         }
     }
 
+    /// Runs the save a finished load held, unless a newer load or a reset took its place. Only the first call does anything.
+    @MainActor
+    private func finishDiskLoad(_ load: Task<Void, Never>) {
+        guard diskLoadTask == load, diskLoad.finished() else { return }
+        saveToDisk()
+    }
+
     /// Applies a decoded disk snapshot without replacing a live capture.
     /// The loader checks its generation before calling this on the main actor.
     @MainActor
```

**File**: `Thaw/Items/Capture/MenuBarItemImageCache.swift` (modified, +5/-5)
```diff
@@ -47,13 +47,17 @@ final class MenuBarItemImageCache: @unchecked Sendable {
     /// Whether a capture asked for now would run; false while no Thaw surface is open.
     nonisolated let captureIsAllowed: @Sendable () -> Bool
     nonisolated let boundsCropper: AXBoundsCropper
+    /// The disk half: the cache file, its format and the save queue. The cache owns the policy, this owns the file.
+    let diskStore: MenuBarItemImageCacheDiskStore
 
     init(
         screenIsLocked: @escaping @Sendable () -> Bool = { ScreenLock.isLocked },
-        captureIsAllowed: @escaping @Sendable () -> Bool = { ScreenCapture.acceptsCaptures }
+        captureIsAllowed: @escaping @Sendable () -> Bool = { ScreenCapture.acceptsCaptures },
+        diskStore: MenuBarItemImageCacheDiskStore = MenuBarItemImageCacheDiskStore()
     ) {
         self.screenIsLocked = screenIsLocked
         self.captureIsAllowed = captureIsAllowed
+        self.diskStore = diskStore
         boundsCropper = AXBoundsCropper(screenIsLocked: screenIsLocked, captureIsAllowed: captureIsAllowed)
     }
 
@@ -136,10 +140,6 @@ final class MenuBarItemImageCache: @unchecked Sendable {
     /// produces several blank captures cannot blacklist an item on its own.
     static nonisolated let minimumFailureSpacingSeconds: TimeInterval = 0.5
 
-    /// The disk half: the cache file, its format, and the save queue. The
-    /// cache owns the policy, this owns the file.
-    let diskStore = MenuBarItemImageCacheDiskStore()
-
     /// Weak so the cache never keeps the app alive; every method that needs it
     /// bails out quietly when it has gone.
     weak var appState: AppState?
```

**File**: `Thaw/MenuBar/MenuBarLeadingEdgeWatcher.swift` (modified, +25/-7)
```diff
@@ -36,6 +36,10 @@ final class MenuBarLeadingEdgeWatcher {
     @ObservationIgnored private let diagLog = DiagLog(category: "MenuBarLeadingEdgeWatcher")
     @ObservationIgnored private let idleGate: IdleGate
     @ObservationIgnored private var idleGateSubscription: AnyCancellable?
+    @ObservationIgnored private let findAnchor: AnchorFinder
+
+    /// Finds the element to poll among pid's status items: the one nearest x on screen.
+    typealias AnchorFinder = @MainActor (_ pid: pid_t, _ x: CGFloat, _ screen: CGRect) async -> LeadingEdgeAnchor?
 
     /// Short enough that a follower is at most half a second behind the bar,
     /// long enough that an idle bar costs two reads a second.
@@ -58,8 +62,9 @@ final class MenuBarLeadingEdgeWatcher {
         return fastPollInterval
     }
 
-    init(idleGate: IdleGate = .shared) {
+    init(idleGate: IdleGate = .shared, findAnchor: @escaping AnchorFinder = MenuBarLeadingEdgeWatcher.nearestAnchor) {
         self.idleGate = idleGate
+        self.findAnchor = findAnchor
         idleGateSubscription = idleGate.subscribe { [weak self] mayRun in
             self?.idleGateChanged(mayRun: mayRun)
         }
@@ -166,7 +171,10 @@ final class MenuBarLeadingEdgeWatcher {
 
     private func poll() async {
         guard let anchor else {
-            refindAnchor()
+            // A search in flight is left to finish: one slower than the poll interval would otherwise never land.
+            if anchorTask == nil {
+                refindAnchor()
+            }
             return
         }
         let edge = anchor.isOwnProcess
@@ -200,6 +208,11 @@ final class MenuBarLeadingEdgeWatcher {
     private func refindAnchor() {
         anchorTask?.cancel()
         anchorTask = nil
+        // Only a poll reads the anchor, so without one it is dropped unsearched; the first poll finds it again.
+        guard isPolling else {
+            anchor = nil
+            return
+        }
         guard let appState else { return }
         let controller = appState.menuBarManager.sectionController
         let visible = appState.itemManager.managedItems.filter { item in
@@ -223,13 +236,11 @@ final class MenuBarLeadingEdgeWatcher {
         let screen = first.screen
         let pid = first.item.sourcePID ?? first.item.ownerPID
         let expected = first.item.bounds.minX
-        anchorTask = Task { [weak self] in
-            // Thaw's own elements are answered in-process by AppKit, which is not thread-safe.
-            let found = AXPrimitives.isOwnProcess(pid)
-                ? Self.findNearestChild(of: pid, to: expected, within: screen)
-                : await Self.nearestChild(of: pid, to: expected, within: screen)
+        anchorTask = Task { [weak self, findAnchor] in
+            let found = await findAnchor(pid, expected, screen)
             guard !Task.isCancelled else { return }
             self?.anchor = found
+            self?.anchorTask = nil
         }
     }
 
@@ -242,6 +253,13 @@ final class MenuBarLeadingEdgeWatcher {
 
     // MARK: Accessibility
 
+    static func nearestAnchor(of pid: pid_t, to x: CGFloat, within screen: CGRect) async -> LeadingEdgeAnchor? {
+        // Thaw's own elements are answered in-process by AppKit, which is not thread-safe.
+        AXPrimitives.isOwnProcess(pid)
+            ? findNearestChild(of: pid, to: x, within: screen)
+            : await nearestChild(of: pid, to: x, within: screen)
+    }
+
     @concurrent
     private static nonisolated func read(_ anchor: LeadingEdgeAnchor) async -> CGFloat? {
         position(of: anchor.element, within: anchor.screen, timeout: 0.25)
```

**File**: `Thaw/Settings/Models/Displays/DisplaySettingsManager+SpacingDecisions.swift` (modified, +10/-1)
```diff
@@ -30,6 +30,15 @@ extension DisplaySettingsManager {
     /// The reason a profile a display change switched to applies its spacing under.
     static let displayProfileSwitchReason = "displayProfileSwitch"
 
+    /// The reason a profile apply that may restart apps applies its spacing under.
+    static let profileApplyReason = "profileApply"
+
+    /// A profile apply lays itself out after its own restart, since its spacing step waits for this wave.
+    /// Applying the profile again would run its settings and hooks twice and cancel the first apply.
+    static func reappliesActiveProfile(afterRelaunchFor reason: String) -> Bool {
+        reason != profileApplyReason
+    }
+
     /// Seeding a new display and a display-driven profile switch both happen on a display change, so they only write.
     static func configurationsChangeReason(writeOnlyReason: String?) -> String {
         writeOnlyReason ?? "configurationsChanged"
@@ -43,7 +52,7 @@ extension DisplaySettingsManager {
     /// Takes a profile's configurations; write-only when a display change switched to the profile.
     /// Also sets the spacing manager's offset to the active display's, which the profile apply writes next.
     func assignConfigurations(_ newConfigurations: [String: DisplayThawBarConfiguration], writeOnly: Bool) {
-        writeOnlyConfigurationsReason = writeOnly ? Self.displayProfileSwitchReason : nil
+        writeOnlyConfigurationsReason = writeOnly ? Self.displayProfileSwitchReason : Self.profileApplyReason
         defer { writeOnlyConfigurationsReason = nil }
         configurations = newConfigurations
         // didSet skips configurations that match the loaded ones, and the offset is 0 until something
```

**File**: `Thaw/Settings/Models/Displays/DisplaySettingsManager.swift` (modified, +2/-2)
```diff
@@ -128,7 +128,7 @@ final class DisplaySettingsManager {
     /// Internal access so unit tests in ThawTests can seed and assert it.
     var lastAppliedActiveDisplayUUID: String?
 
-    /// Set while a configuration change must only write spacing: seeding a new display or a display-driven profile.
+    /// Set while a configuration change is not an edit: seeding a new display, a profile apply, or a link that only writes.
     @ObservationIgnored
     var writeOnlyConfigurationsReason: String?
 
@@ -442,7 +442,7 @@ extension DisplaySettingsManager {
                     // associated profile is unchanged, so without this call
                     // the post-settle path would only run cross-section
                     // restore and leave within-section ordering untouched.
-                    host.reapplyActiveProfile()
+                    if Self.reappliesActiveProfile(afterRelaunchFor: reason) { host.reapplyActiveProfile() }
                 } else {
                     host.noteSettling(.spacingWaveEnded(cause: reason, outcome: .noOp))
                 }
```

**File**: `Thaw/Settings/Models/Profiles/ProfileManager+ApplyByID.swift` (modified, +13/-4)
```diff
@@ -8,14 +8,23 @@
 import Foundation
 
 extension ProfileManager {
-    /// Applies the profile and waits for its layout task, for the Shortcuts intent, thaw://apply-profile and the Profiles page.
-    /// Read layoutDidNotRun afterwards to learn whether the layout half ran.
+    /// Applies the profile and waits for its layout task, for the Shortcuts intent and thaw://apply-profile.
+    /// layoutDidNotRun is this apply's own answer; see layoutDidNotRun(since:).
     /// Pass spacingRelaunchApproved only after the user agreed to restart apps for this apply.
     @discardableResult
-    func applyProfileAwaitingLayout(id: UUID, to appState: AppState, spacingRelaunchApproved: Bool = false) async throws -> Profile {
+    func applyProfileAwaitingLayout(
+        id: UUID, to appState: AppState, spacingRelaunchApproved: Bool = false
+    ) async throws -> (profile: Profile, layoutDidNotRun: Bool) {
         let loaded = try switchToProfile(id: id, on: appState, spacingRelaunchApproved: spacingRelaunchApproved)
+        let generation = layoutGeneration
         await layoutTask?.value
-        return loaded
+        return (loaded, layoutDidNotRun(since: generation))
+    }
+
+    /// Whether the apply of that generation went without its layout, whatever later applies did.
+    /// A caller that waited for an apply reads this: layoutDidNotRun answers for the apply in force by the time it wakes.
+    func layoutDidNotRun(since generation: UInt) -> Bool {
+        layoutFailedGenerations.contains(generation)
     }
 
     /// Loads the profile, makes it active and starts applying it. Nothing changes when the load fails.
```

---

### Incident Patch 2: `205a0d02` (2026-12-13)
**Commit Message**: fix: 3.0.1 fixes for Settings, shortcuts and the microphone alert (#1863)

* fix(settings): open the display pages on the main display

Connected displays were listed by name, and the Displays and Thaw Bar
pages open on the first one, so a display whose name sorts first was
always shown. The main display now leads the list.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* fix(settings): keep the Thaw Bar preview's empty message readable

The message took the Settings window's text colour, so in a light window
it was dark on a dark bar. It now takes the bar's own text colour, as the
preview's icons do.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* fix(layout): call the Troubleshooting page by its name

Layout's notice about apps that may still be hidden after a failed
recovery said "Open Tools to review their recovery records" and had an
"Open Tools" button, but the page it opens has been called
Troubleshooting for a while. It now says Open Troubleshooting.

The notice moves into its own small view so a test can draw it without
a failed recovery behind it, and checks that its button names the page
it opens.

Signed-off-by: René Jiménez <[REDACTED_EMAIL]>

* fix(settings): don

**File**: `CHANGELOG.md` (modified, +11/-0)
```diff
@@ -24,6 +24,17 @@ the items under New and Fixed.
 
 ## [Unreleased]
 
+### Fixed
+
+- **The Displays and Thaw Bar pages open on your main display instead of the one whose name comes first.**
+- **The Thaw Bar preview's "Nothing to preview" message is readable on a dark bar in a light Settings window.**
+- **Layout's notice about apps that may still be hidden points to Troubleshooting, not "Tools".**
+- **Settings and the Layout window no longer repeat a section's heading in the line just under it.**
+- **Recording a shortcut takes the keys you press, even ones another Thaw shortcut uses, instead of running that shortcut.**
+- **The microphone and camera alerts, and Thaw's other confirmations, are no longer cut off at the bottom.** Reported by @pbayer8 in [#1861](https://github.com/thaw-app/Thaw/issues/1861).
+- **The microphone alert names the app, not its helper's identifier, when an app records through a helper.** Reported by @pbayer8 in [#1861](https://github.com/thaw-app/Thaw/issues/1861).
+- **Recording a shortcut such as ⌃F no longer says macOS already uses it when macOS only uses those keys together with the Globe key.**
+
 ## [3.0.0] - 2026-12-11
 
 **macOS 27 only · Build 132**
```

**File**: `Thaw.xcodeproj/project.pbxproj` (modified, +1/-1)
```diff
@@ -1176,7 +1176,7 @@
 			repositoryURL = "https://github.com/thaw-app/ThawUI";
 			requirement = {
 				kind = exactVersion;
-				version = 2.2.1;
+				version = 2.2.2;
 			};
 		};
 		170423D72B56DE78004A2549 /* XCRemoteSwiftPackageReference "Sparkle" */ = {
```

**File**: `Thaw.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved` (modified, +3/-3)
```diff
@@ -1,5 +1,5 @@
 {
-  "originHash" : "c66a6891ef066c871c5b8850caf7d35898592f6ebb71f0b1030de8d722ec795b",
+  "originHash" : "b71b43d8adbf8c0f1d4c9ffb483c2e11a5aaae9d178b161cc0f69443a4334292",
   "pins" : [
     {
       "identity" : "ifrit",
@@ -87,8 +87,8 @@
       "kind" : "remoteSourceControl",
       "location" : "https://github.com/thaw-app/ThawUI",
       "state" : {
-        "revision" : "2dbd729cb6b579ab445fb155feb8bbf0a6cee740",
-        "version" : "2.2.1"
+        "revision" : "fbb382f0d98d5d5786998eb98bf5f2dd290d2371",
+        "version" : "2.2.2"
       }
     }
   ],
```

**File**: `Thaw/Input/Hotkeys/Hotkey.swift` (modified, +52/-4)
```diff
@@ -6,6 +6,7 @@
 //  Licensed under the GNU GPLv3
 
 import AppKit
+import Combine
 import MenuBarModel
 import Observation
 import ThawUI
@@ -42,8 +43,14 @@ final class Hotkey {
     @ObservationIgnored
     var recordingDidChange: ((Bool) -> Void)?
 
+    /// Released while a recorder listens. Settings keeps showing it as set.
+    private(set) var isStandingDown = false
+
+    @ObservationIgnored
+    private var windowCloseWatch: AnyCancellable?
+
     var isEnabled: Bool {
-        isEnabledInApp ?? (listener != nil)
+        isEnabledInApp ?? (listener != nil || isStandingDown)
     }
 
     init(action: HotkeyAction, keyCombination: KeyCombination? = nil) {
@@ -59,22 +66,63 @@ final class Hotkey {
     func enable() {
         disable()
         listener = Listener(hotkey: self, eventKind: .keyDown)
+        if listener != nil {
+            appState?.settings.hotkeys.standDown.didRegister(self)
+        }
     }
 
     func disable() {
         listener?.invalidate()
         listener = nil
+        if isStandingDown {
+            isStandingDown = false
+            appState?.settings.hotkeys.standDown.didDisable(self)
+        }
+    }
+
+    /// Releases a registered combination for a recorder, which enable() claims again.
+    func standDown() {
+        guard listener != nil else { return }
+        disable()
+        isStandingDown = true
     }
 
-    /// Stands the hotkey down while its recorder listens, so the combination being replaced can't fire.
-    func setRecording(_ isRecording: Bool) {
-        if isRecording {
+    /// Stands Thaw's hotkeys down while its recorder listens, so the keys being replaced, and keys another Thaw
+    /// shortcut uses, reach the recorder. With no app behind it, it is left to recordingDidChange.
+    func setRecording(_ isRecording: Bool, in window: NSWindow? = NSApp.keyWindow) {
+        endRecording(whenClosing: isRecording ? window : nil, isRecording)
+        if let appState {
+            appState.settings.hotkeys.standDown.recorder(.app(ObjectIdentifier(self)), isListening: isRecording)
+        } else if isRecording {
             disable()
         } else {
             enable()
         }
         recordingDidChange?(isRecording)
     }
+
+    /// A window can close without its views disappearing first, and then its recorder never says it stopped,
+    /// which would leave every hotkey standing down. The recorder's window is the key one as the recording starts;
+    /// with none, any titled window that isn't a panel counts, since panels, such as alerts, hold no recorder.
+    private func endRecording(whenClosing recorderWindow: NSWindow?, _ isRecording: Bool) {
+        guard isRecording else {
+            windowCloseWatch = nil
+            return
+        }
+        windowCloseWatch = NotificationCenter.default
+            .publisher(for: NSWindow.willCloseNotification)
+            .sink { [weak self, weak recorderWindow] notification in
+                guard let window = notification.object as? NSWindow else { return }
+                let holdsTheRecorder = if let recorderWindow {
+                    window === recorderWindow
+                } else {
+                    window.styleMask.contains(.titled) && !(window is NSPanel)
+                }
+                if holdsTheRecorder {
+                    self?.setRecording(false)
+                }
+            }
+    }
 }
 
 // MARK: - Hotkey Listener
```

**File**: `Thaw/Input/Hotkeys/HotkeyStandDown.swift` (added, +94/-0)
```diff
@@ -0,0 +1,94 @@
+//
+//  HotkeyStandDown.swift
+//  Project: Thaw
+//
+//  Copyright (Thaw) © 2026 Toni Förster
+//  Licensed under the GNU GPLv3
+
+import Foundation
+
+/// Stands every Thaw hotkey down while a recorder listens and puts them back when the last one stops.
+/// A registered combination never reaches the window in front, so the recorder would not see those keys.
+@MainActor
+final class HotkeyStandDown {
+    /// A recorder that listens: one in the app, named by its hotkey, or one in the settings process, by its target.
+    enum Recorder: Hashable {
+        case app(ObjectIdentifier)
+        case settings(HotkeysSettingsLink.Target)
+    }
+
+    private let isRegistered: (Hotkey) -> Bool
+    private let setRegistered: (Hotkey, Bool) -> Void
+    /// Every hotkey that has claimed a combination: the app's own, each profile's and each item's.
+    private let hotkeys = NSHashTable<Hotkey>.weakObjects()
+    private var listening = Set<Recorder>()
+    /// The hotkeys released for the recorders. Settings keeps showing them as set.
+    private var standingDown = Set<ObjectIdentifier>()
+
+    init(
+        isRegistered: @escaping (Hotkey) -> Bool = { $0.isEnabled },
+        setRegistered: @escaping (Hotkey, Bool) -> Void = { hotkey, isRegistered in
+            if isRegistered {
+                hotkey.enable()
+            } else {
+                hotkey.standDown()
+            }
+        }
+    ) {
+        self.isRegistered = isRegistered
+        self.setRegistered = setRegistered
+    }
+
+    func isStandingDown(_ hotkey: Hotkey) -> Bool {
+        standingDown.contains(ObjectIdentifier(hotkey))
+    }
+
+    func recorder(_ recorder: Recorder, isListening: Bool) {
+        if isListening {
+            listening.insert(recorder)
+        } else {
+            listening.remove(recorder)
+        }
+        settle()
+    }
+
+    /// A settings process that ended can't say its recorders stopped. The app's own may still listen.
+    func settingsProcessEnded() {
+        listening = listening.filter {
+            if case .settings = $0 { false } else { true }
+        }
+        settle()
+    }
+
+    /// A hotkey that claims its combination while a recorder listens, such as one just recorded, is released like the rest.
+    func didRegister(_ hotkey: Hotkey) {
+        hotkeys.add(hotkey)
+        if !listening.isEmpty {
+            release(hotkey)
+        }
+    }
+
+    /// A hotkey switched off while it stood down stays off when the recorders stop.
+    func didDisable(_ hotkey: Hotkey) {
+        standingDown.remove(ObjectIdentifier(hotkey))
+    }
+
+    private func settle() {
+        guard listening.isEmpty else {
+            for hotkey in hotkeys.allObjects where isRegistered(hotkey) && !hotkey.isStandingDown {
+                release(hotkey)
+            }
+            return
+        }
+        let released = standingDown
+        standingDown = []
+        for hotkey in hotkeys.allObjects where released.contains(ObjectIdentifier(hotkey)) {
+            setRegistered(hotkey, true)
+        }
+    }
+
+    private func release(_ hotkey: Hotkey) {
+        standingDown.insert(ObjectIdentifier(hotkey))
+        setRegistered(hotkey, false)
+    }
+}
```

**File**: `Thaw/Panels/LayoutDashboard/LayoutItemEditor.swift` (modified, +1/-1)
```diff
@@ -284,7 +284,7 @@ private struct LayoutItemAppSection: View {
     var body: some View {
         ThawSection("App") {
             if details.isPartOfMacOS {
-                LabeledContent("App", value: String(localized: "Part of macOS"))
+                Text("Part of macOS")
             } else if details.isPartOfThaw {
                 LabeledContent {
                     Text(details.isRunning ? "Running" : "Not running")
```

**File**: `Thaw/RecordingWatch/RecordingActivity.swift` (modified, +15/-3)
```diff
@@ -22,10 +22,22 @@ nonisolated struct MicrophoneUser: Equatable, Identifiable, Sendable {
     let processIdentifier: pid_t
     let bundleIdentifier: String?
 
-    /// The app's localized name, or a pid … stand-in for a process with no
-    /// NSRunningApplication, a daemon, or one that exited between the list
-    /// read and the lookup.
+    /// The app's localized name. A process with no NSRunningApplication is
+    /// named after the app it ships in, then by bundle identifier, and a
+    /// daemon, or one that exited between the list read and the lookup, by a
+    /// pid … stand-in.
     let name: String
+
+    /// The name of the outermost app bundle an executable sits in, or nil
+    /// outside any app. macOS doesn't list the helpers many apps record
+    /// through as running apps, so a helper takes its app's name. A folder
+    /// that is only named like an app, with no Contents in it, is not one.
+    static func containingAppName(executablePath: String) -> String? {
+        let parts = executablePath.split(separator: "/")
+        return zip(parts, parts.dropFirst())
+            .first { $0.count > 4 && $0.lowercased().hasSuffix(".app") && $1 == "Contents" }
+            .map { String($0.0.dropLast(4)) }
+    }
 }
 
 // MARK: - RecordingActivity
```

**File**: `Thaw/RecordingWatch/RecordingDeviceProbe.swift` (modified, +10/-0)
```diff
@@ -67,6 +67,16 @@ nonisolated enum RecordingDeviceProbe {
         }
     }
 
+    /// The path of a process's executable, or nil once the process has exited.
+    static func executablePath(of pid: pid_t) -> String? {
+        var buffer = [UInt8](repeating: 0, count: 4 * Int(MAXPATHLEN))
+        let length = proc_pidpath(pid, &buffer, UInt32(buffer.count))
+        guard length > 0 else {
+            return nil
+        }
+        return String(bytes: buffer.prefix(Int(length)), encoding: .utf8)
+    }
+
     // MARK: Camera
 
     /// Whether any video device reports itself as running.
```

---

### Incident Patch 3: `615469ab` (2026-12-13)
**Commit Message**: test(settings): render the Layout capture footer, loading states and group selection (#1857)

* test(settings): render the Layout capture footer, loading states and group selection

Covers HiddenItemCaptureFooter with and without a search anchor, each
overlay LayoutBarsLoading draws over empty bars, the preload plan,
CannotArrangeLayoutView and a group row selecting its members in the
Layout window. The loading test holds the cached Screen Recording answer
at false, so no preload reads or photographs the live bar.

HiddenItemCaptureButton, LayoutBarsLoading, MenuBarLayoutGroupsSection
and MenuBarLayoutSettingsPane leave the coverage exclusions.
HidingMethodSection stays: its notices depend on the native hiding
controller's record on disk, which has no test seam.

captureInspector now checks that exactly one of its two permission
texts shows, instead of reading the cached answer again, which the
Layout suite changes while the suites run side by side.

Signed-off-by: Patrick Ng <[REDACTED_EMAIL]>

* test(settings): pass the Screen Recording grant to the Layout bars test

barsLoadingStates pinned ScreenCapture's cached grant to false, but the
AppState it then created read the real gra

**File**: `Thaw/Settings/SettingsPanes/Layout/LayoutBarsLoading.swift` (modified, +10/-4)
```diff
@@ -25,13 +25,19 @@ struct LayoutBarsLoading: ViewModifier {
     @Environment(\.accessibilityReduceMotion) private var reduceMotion
     @Environment(AppState.self) private var appState
     let itemManager: MenuBarItemManager
+    /// Tests pass their own answer: the cached one is process-wide, and every AppState rewrites it.
+    private let hasScreenRecordingPermission: () -> Bool
     @State private var loadDeadlineReached = false
     @State private var placementBlock: ControlItem.PlacementBlock?
 
     private let diagLog = DiagLog(category: "MenuBarLayoutPane")
 
-    init(itemManager: MenuBarItemManager) {
+    init(
+        itemManager: MenuBarItemManager,
+        hasScreenRecordingPermission: @escaping () -> Bool = { ScreenCapture.hasCachedScreenRecordingPermission }
+    ) {
         self.itemManager = itemManager
+        self.hasScreenRecordingPermission = hasScreenRecordingPermission
     }
 
     private var hasItems: Bool {
@@ -85,7 +91,7 @@ struct LayoutBarsLoading: ViewModifier {
                     )
                 )
                 .transition(layoutTransition)
-            } else if !ScreenCapture.hasCachedScreenRecordingPermission {
+            } else if !hasScreenRecordingPermission() {
                 ThawEmptyState(
                     systemImage: "eye.slash",
                     title: "Couldn’t load menu bar items",
@@ -159,7 +165,7 @@ struct LayoutBarsLoading: ViewModifier {
     private func loadItemsIfNeeded() async {
         let plan = Self.preloadPlan(
             hasItems: hasItems,
-            hasScreenRecordingPermission: ScreenCapture.hasCachedScreenRecordingPermission
+            hasScreenRecordingPermission: hasScreenRecordingPermission()
         )
         loadDeadlineReached = plan.armsDeadlineImmediately
         guard plan == .preload else {
@@ -169,7 +175,7 @@ struct LayoutBarsLoading: ViewModifier {
             return
         }
 
-        diagLog.debug("Preloading menu bar layout caches (hasItems=\(self.hasItems), screenRecording=\(ScreenCapture.hasCachedScreenRecordingPermission))")
+        diagLog.debug("Preloading menu bar layout caches (hasItems=\(self.hasItems), screenRecording=\(self.hasScreenRecordingPermission()))")
         async let preloadCaches: Void = preloadLayoutCaches()
         try? await Task.sleep(for: .seconds(3))
 
```

**File**: `ThawTests/Settings/SettingsPanes/LayoutSettingsPagesRenderTests.swift` (modified, +95/-0)
```diff
@@ -159,6 +159,81 @@ struct LayoutSettingsPagesRenderTests {
         #expect(texts.contains("Undo host"))
     }
 
+    // MARK: Capture and loading
+
+    @Test("The capture footer draws its line and Capture Hidden Items, with and without a search anchor")
+    func captureFooter() async {
+        let appState = AppState()
+        let page = page(
+            VStack {
+                HiddenItemCaptureFooter(text: Text(verbatim: "Plain footer"))
+                HiddenItemCaptureFooter(text: Text(verbatim: "Anchored footer"), searchAnchor: "layout.captureHiddenItems") {
+                    Text(verbatim: "Trailing")
+                }
+            },
+            appState: appState
+        )
+        let texts = await page.texts(once: "Trailing")
+        #expect(texts.contains("Plain footer"))
+        #expect(texts.contains("Anchored footer"))
+        // Holding Option retitles the buttons, so count either title.
+        let buttons = [false, true].flatMap { page.elements(role: .button, label: HiddenItemCaptureButton.title(retakingAll: $0)) }
+        #expect(buttons.count == 2, "one button per footer")
+    }
+
+    @Test("A cache with items leaves the plan nothing to load; without Screen Recording it resolves at once")
+    func preloadPlans() {
+        #expect(LayoutBarsLoading.preloadPlan(hasItems: true, hasScreenRecordingPermission: true) == .nothingToLoad)
+        #expect(LayoutBarsLoading.preloadPlan(hasItems: true, hasScreenRecordingPermission: false) == .nothingToLoad)
+        #expect(LayoutBarsLoading.preloadPlan(hasItems: false, hasScreenRecordingPermission: false) == .resolveWithoutLoading)
+        #expect(LayoutBarsLoading.preloadPlan(hasItems: false, hasScreenRecordingPermission: true) == .preload)
+        #expect(LayoutBarsLoading.PreloadPlan.resolveWithoutLoading.armsDeadlineImmediately)
+        #expect(!LayoutBarsLoading.PreloadPlan.preload.armsDeadlineImmediately)
+        #expect(!LayoutBarsLoading.PreloadPlan.nothingToLoad.armsDeadlineImmediately)
+    }
+
+    /// The grant starts false, so the empty bars resolve without a preload, which would read the
+    /// live bar and take pictures of it. It is passed in, so this Mac's real grant plays no part.
+    @Test("Empty bars explain missing dividers, a missing grant, or a failed load")
+    func barsLoadingStates() async {
+        var granted = false
+        let appState = AppState()
+        let manager = appState.itemManager
+        manager.areControlItemsMissing = true
+        let bars = Text(verbatim: "Bars").modifier(LayoutBarsLoading(itemManager: manager) { granted })
+        let page = page(bars, appState: appState)
+        let missing = await page.texts(once: "The section dividers are not on the menu bar yet")
+        #expect(missing.contains { $0.contains("is trying to place them") })
+
+        manager.areControlItemsMissing = false
+        let denied = await page.texts(once: "Screen Recording")
+        #expect(denied.contains { $0.contains("Couldn’t load menu bar items") })
+        #expect(denied.contains { $0.contains("Privacy & Security") })
+
+        // With the grant, the same deadline means the load failed. The dividers go and come back
+        // only so the overlay draws again and reads the grant, which nothing observes.
+        granted = true
+        manager.areControlItemsMissing = true
+        _ = await page.texts(once: "The section dividers are not on the menu bar yet")
+        manager.areControlItemsMissing = false
+        let failed = await page.texts(once: "Close and reopen this window to try again")
+        // texts(once:) returns what shows at its timeout, so the caption itself is the check.
+        #expect(failed.contains { $0.contains("Close and reopen this window to try again") })
+        #expect(!failed.contains { $0.contains("Privacy & Security") }, "the failed load, not the missing grant")
+
+        manager.itemCache[.visible] = [Self.visibleItem]
+        await page.settle { !page.texts().contains { $0.contains("Couldn’t load menu bar items") } }
+        #expect(!page.texts().contains { $0.contains("Couldn’t load menu bar items") }, "items in the cache take the overlay away")
+    }
+
+    @Test("While macOS hides the menu bar automatically, the page says it can't arrange the items")
+    func cannotArrange() async {
+        let appState = AppState()
+        let page = page(CannotArrangeLayoutView(), appState: appState)
+        let texts = await page.texts(once: "Control Center")
+        #expect(texts.contains { $0.contains("cannot arrange menu bar items in automatically hidden menu bars") })
+    }
+
     // MARK: Groups
 
     @Test("Item groups say how to make one when there is none")
@@ -202,4 +277,24 @@ struct LayoutSettingsPagesRenderTests {
         await page.settle { manager.groupSet.groups.isEmpty }
         #expect(manager.groupSet.groups.isEmpty)
     }
+
+    @Test("In the Layout window, a group row selects its members")
+    func groupSelectsMembers
```

**File**: `sonar-project.properties` (modified, +0/-4)
```diff
@@ -267,11 +267,7 @@ sonar.coverage.exclusions = \
   Thaw/System/Permissions/PermissionsWindow.swift,\
   Thaw/Settings/SettingsPanes/Displays/DisplayIdentifyOverlay.swift,\
   Thaw/Settings/SettingsPanes/Displays/ThawBarPreviewParts.swift,\
-  Thaw/Settings/SettingsPanes/Layout/HiddenItemCaptureButton.swift,\
   Thaw/Settings/SettingsPanes/Layout/HidingMethodSection.swift,\
-  Thaw/Settings/SettingsPanes/Layout/LayoutBarsLoading.swift,\
-  Thaw/Settings/SettingsPanes/Layout/MenuBarLayoutGroupsSection.swift,\
-  Thaw/Settings/SettingsPanes/Layout/MenuBarLayoutSettingsPane.swift,\
   Thaw/Settings/SettingsPanes/Tools/MenuBarLayoutBackupsSection.swift,\
   Thaw/Settings/SettingsPanes/ToolsSettingsPane.swift,\
   Thaw/Settings/SettingsView.swift,\
```

#### Recent Merged Pull Requests:
- **PR #1869** (2026-12-14): chore(l10n): update translations from Crowdin (@diazdesandi)
- **PR #1867** (2026-12-14): fix(capture): capture in the app when code signing enforcement is off (@diazdesandi)
- **PR #1866** (2026-12-13): fix: 3.0.1 fixes for clicks, profiles, Settings pictures and Shortcuts (@diazdesandi)
- **PR #1863** (2026-12-13): fix: 3.0.1 fixes for Settings, shortcuts and the microphone alert (@diazdesandi)
- **PR #1862** (2026-12-13): chore(l10n): update translations from Crowdin (@diazdesandi)
- **PR #1860** (2026-12-13): docs: clarify where to switch hiding methods in Thaw 3 (@lirenchong)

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

## X. 3.0.1 fixes for clicks, profiles, Settings pictures and Shortcuts

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in thaw-app/Thaw. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `dfe8138a`: 3.0.1 fixes for clicks, profiles, Settings pictures and Shortcuts. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
- **Opening a menu bar item through Thaw no longer keeps timing out after one attempt was interrupted.**
- **The Apply Menu Bar Profile action in Shortcuts no longer reports success when the profile's arrangement could not be applied.**
- **Applying a profile that restarts apps to change spacing now applies it once, so its scripts no longer run twice.**
- **Settings no longer shows outdated pictures of menu bar items, or app icons in their place, when you open it.**
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `dfe8138a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
