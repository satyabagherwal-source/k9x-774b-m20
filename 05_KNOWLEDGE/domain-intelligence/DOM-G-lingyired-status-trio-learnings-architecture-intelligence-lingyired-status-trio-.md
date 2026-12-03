# Domain G — Architecture Intelligence: Architecture Intelligence: lingyired-status-trio-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lingyired-status-trio-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T14:50:58.344Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lingyired-status-trio-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lingyired-status-trio-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T14:50:58.344Z`  
> **Learning ID**: `LEARN-EVO-lingyired-status-trio-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lingyired-status-trio-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lingyired-status-trio-learnings.md`  
> **Source**: github ([https://github.com/lingyired/status-trio](https://github.com/lingyired/status-trio))  
> **Source Version**: `ddc7798d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T14:50:48.000Z  
> **Learning ID**: `learn-github-lingyired-status-trio`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): lingyired/status-trio

> **Canonical Artifact**: `07_PROJECT_LEARNING/lingyired-status-trio-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/lingyired/status-trio](https://github.com/lingyired/status-trio))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T14:50:47.872Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lingyired/status-trio`
- **Description**: Status Trio — a native macOS app that combines Wi-Fi, battery, and volume into one compact, configurable status icon for the menu bar, the Dock, or both, inspired by the iPhone Duo combined status bar.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2255 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.agents/skills/writing-skills/render-graphs.js`
```
#!/usr/bin/env node

/**
 * Render graphviz diagrams from a skill's SKILL.md to SVG files.
 *
 * Usage:
 *   ./render-graphs.js <skill-directory>           # Render each diagram separately
 *   ./render-graphs.js <skill-directory> --combine # Combine all into one diagram
 *
 * Extracts all ```dot blocks from SKILL.md and renders to SVG.
 * Useful for helping your human partner visualize the process flows.
 *
 * Requires: graphviz (dot) installed on system
 */

import * as fs from 'fs';
import * as path from 'path';
import { execFileSync } from 'child_process';

function extractDotBlocks(markdown) {
  const blocks = [];
  const regex = /```dot\n([\s\S]*?)```/g;
  let match;

  while ((match = regex.exec(markdown)) !== null) {
    const content = match[1].trim();

    // Extract digraph name
    const nameMatch = content.match(/digraph\s+(\w+)/);
    const name = nameMatch ? nameMatch[1] : `graph_${blocks.length + 1}`;

    blocks.push({ name, content });
  }

  return blocks;
}

function extractGraphBody(dotContent) {
  // Extract just the body (nodes and edges) from a digraph
  const match = dotContent.match(/digraph\s+\w+\s*\{([\s\S]*)\}/);
  if (!match) return '';

  let body = match[1];

  // Remove rankdir (we'll set it once at the top level)
  body = body.replace(/^\s*rankdir\s*=\s*\w+\s*;?\s*$/gm, '');

  return body.trim();
}

function combineGraphs(blocks, skillName) {
  const bodies = blocks.map((block, i) => {
    const body = extractGraphBody(block.content);
    // Wrap each subgraph in a cluster for visual grouping
    return `  subgraph cluster_${i} {
    label="${block.name}";
    ${body.split('\n').map(line => '  ' + line).join('\n')}
  }`;
  });

  return `digraph ${skillName}_combined {
  rankdir=TB;
  compound=true;
  newrank=true;

${bodies.join('\n\n')}
}`;
}

function renderToSvg(dotContent) {
  try {
    return execFileSync('dot', ['-Tsvg'], {
      input: dotContent,
      encoding: 'utf-8',
      maxBuffer: 10 * 1024 * 1024
    });
  } catch (err) {
    console.error('Error running dot:', err.message);
    if (err.stderr) console.error(err.stderr.toString());
    return null;
  }
}

function main() {
  const args = process.argv.slice(2);
  const combine = args.includes('--combine');
  const skillDirArg = args.find(a => !a.startsWith('--'));

  if (!skillDirArg) {
    console.error('Usage: render-graphs.js <skill-directory> [--combine]');
    console.error('');
    console.error('Options:');
    console.error('  --combine    Combine all diagrams into one SVG');
    console.error('');
    console.error('Example:');
    console.error('  ./render-graphs.js ../subagent-driven-development');
    console.error('  ./render-graphs.js ../subagent-driven-development --combine');
    process.exit(1);
  }

  const skillDir = path.resolve(skillDirArg);
  const skillFile = path.join(skillDir, 'SKILL.md');
  const skillName = path.basename(skillDir).replace(/-/g, '_');

  if (!fs.existsSync(skillFile)) {
    console.error(`Error: ${skillFile} not found`);
    process.exit(1);
  }

  // Check if dot is available. Run the binary directly rather than probing
  // with `which`, which is not a command on Windows.
  try {
    execFileSync('dot', ['-V'], { stdio: 'ignore' });
  } catch {
    console.error('Error: graphviz (dot) not found. Install with:');
    console.error('  brew install graphviz    # macOS');
    console.error('  apt install graphviz     # Linux');
    process.exit(1);
  }

  const markdown = fs.readFileSync(skillFile, 'utf-8');
  const blocks = extractDotBlocks(markdown);

  if (blocks.length === 0) {
    console.log('No ```dot blocks found in', skillFile);
    process.exit(0);
  }

  console.log(`Found ${blocks.length} diagram(s) in ${path.basename(skillDir)}/SKILL.md`);

  const outputDir = path.join(skillDir, 'diagrams');
  if (!fs.existsSync(outputDir)) {
    fs.mkdirSync(outputDir);
  }

  if (combine) {
    // Combine all graphs into one
    const combined = combineGraphs(blocks, skillName);
    const svg = renderToSvg(combined);
    if (svg) {
      const outputPath = path.join(outputDir, `${skillName}_combined.svg`);
      fs.writeFileSync(outputPath, svg);
      console.log(`  Rendered: ${skillName}_combined.svg`);

      // Also write the dot source for debugging
      const dotPath = path.join(outputDir, `${skillName}_combined.dot`);
      fs.writeFileSync(dotPath, combined);
      console.log(`  Source: ${skillName}_combined.dot`);
    } else {
      console.error('  Failed to render combined diagram');
    }
  } else {
    // Render each separately
    for (const block of blocks) {
      const svg = renderToSvg(block.content);
      if (svg) {
        const outputPath = path.join(outputDir, `${block.name}.svg`);
        fs.writeFileSync(outputPath, svg);
        console.log(`  Rendered: ${block.name}.svg`);
      } else {
        console.error(`  Failed: ${block.name}`);
      }
    }
  }

  console.log(`\nOutput: ${outputDir}/`);
}

main();

```

### Core Architecture Module: `Sources/StatusTrioCore/App/AppActivationPolicy.swift`
```
import AppKit

@MainActor
protocol ApplicationActivationPolicyApplying: AnyObject {
    var currentActivationPolicy: NSApplication.ActivationPolicy { get }
    func setActivationPolicy(_ activationPolicy: NSApplication.ActivationPolicy) -> Bool
}

extension NSApplication: ApplicationActivationPolicyApplying {
    var currentActivationPolicy: NSApplication.ActivationPolicy {
        activationPolicy()
    }
}

@MainActor
final class AppActivationPolicy: ObservableObject {
    private let application: any ApplicationActivationPolicyApplying
    private var keepsDockIconVisible = false
    private var temporaryRegularRequestCount = 0

    /// Whether the app currently runs as a regular app. That is only true while
    /// it really is regular, whether the placement choice or a window that keeps
    /// the app in regular mode caused it. A regular app owns both the Dock tile
    /// and the menu bar, so both follow this.
    @Published private(set) var isRegularApp: Bool

    init(application: any ApplicationActivationPolicyApplying = NSApplication.shared) {
        self.application = application
        self.isRegularApp = application.currentActivationPolicy == .regular
    }

    @discardableResult
    func setDockIconVisible(_ isVisible: Bool) -> Bool {
        keepsDockIconVisible = isVisible
        return apply()
    }

    func enterTemporaryRegularMode() {
        temporaryRegularRequestCount += 1
        _ = apply()
    }

    func leaveTemporaryRegularMode() {
        temporaryRegularRequestCount = max(0, temporaryRegularRequestCount - 1)
        _ = apply()
    }

    @discardableResult
    private func apply() -> Bool {
        let policy: NSApplication.ActivationPolicy = keepsDockIconVisible
            || temporaryRegularRequestCount > 0
            ? .regular
            : .accessory
        // AppKit reports a redundant request as a failure even though the app is
        // already in the requested state, so confirm against the live policy
        // before treating a false result as a rejected transition.
        let didApply = application.setActivationPolicy(policy)
        let isRegular = application.currentActivationPolicy == .regular
        if isRegularApp != isRegular {
            isRegularApp = isRegular
        }
        return didApply || isRegular
    }
}

```

### Core Architecture Module: `Sources/StatusTrioCore/App/AppDelegate.swift`
```
import AppKit
import os

private let singleInstanceLogger = Logger(
    subsystem: "com.lingsmbp.StatusTrio",
    category: "SingleInstance"
)

// The packaged launcher and swift run share the same AppKit entry point.
@MainActor
@_cdecl("StatusTrioRunApplication")
public func runStatusTrioApplication() {
    let application = NSApplication.shared
    let delegate = AppDelegate()
    application.delegate = delegate
    application.run()
}

@MainActor
public final class AppDelegate: NSObject, NSApplicationDelegate {
    private var environment: AppEnvironment?
    private var singleInstanceGuard: SingleInstanceGuard?
    private let updaterManager = UpdaterManager.shared

    public override init() {
        super.init()
    }

    public func applicationDidFinishLaunching(_ notification: Notification) {
        // macOS 26+ defaults to the native glass surfaces; the key can opt out.
        // Registered here (not in the view) so ImageRenderer/unit-test hosts that
        // never launch the app keep the deterministic translucent wash.
        UserDefaults.standard.register(defaults: [PanelCardSurfaceExperiment.defaultsKey: true])
        let backgroundUITesting = BackgroundUITestingConfiguration(
            arguments: ProcessInfo.processInfo.arguments
        )
        guard !backgroundUITesting.rejectsLaunch else {
            for diagnostic in backgroundUITesting.diagnostics {
                dockActivationLogger.error("\(diagnostic, privacy: .public)")
            }
            NSApplication.shared.terminate(nil)
            return
        }

        switch SingleInstanceGuard.acquire() {
        case .acquired(let guardInstance):
            self.singleInstanceGuard = guardInstance
        case .rejected(let rejection):
            reportSingleInstanceRejection(rejection)
            NSApplication.shared.terminate(nil)
            return
        }

        let environment = AppEnvironment.live(backgroundUITesting: backgroundUITesting)
        self.environment = environment
        environment.start()
        updaterManager.start(activationPolicy: environment.activationPolicy)
        if !backgroundUITesting.isEnabled {
            // Warm the summary panel's first SwiftUI layout while the user is
            // not looking, so the first click is not the one paying for it.
            environment.statusBarController.scheduleFirstOpenPrewarm()
        }
    }

    /// Keeps "another copy is running" and "the lock is unusable" apart in the
    /// log. Both end the launch: running a second instance is never the
    /// fallback.
    private func reportSingleInstanceRejection(_ rejection: SingleInstanceGuard.Rejection) {
        switch rejection {
        case .alreadyRunning:
            singleInstanceLogger.notice(
                "another StatusTrio instance holds the lock; terminating"
            )
        case .lockUnavailable(let reason):
            singleInstanceLogger.error(
                "single-instance lock is unusable, terminating: \(reason, privacy: .public)"
            )
        }
    }

    public func applicationWillTerminate(_ notification: Notification) {
        environment?.stop()
    }

    /// #295: `pmset -a disablesleep 1` is a persisted system setting, so quitting
    /// while the lid toggle is on must write it back to 0. `.terminateLater`
    /// lets the helper call finish first; the delayed reply is a stop path so an
    /// unreachable helper can never hang quit.
    public func applicationShouldTerminate(_ sender: NSApplication) -> NSApplication.TerminateReply {
        guard let environment, environment.store.sleepControl.needsTerminationCleanup else {
            return .terminateNow
        }
        let sleepControl = environment.store.sleepControl
        Task { @MainActor in
            await sleepControl.shutdown()
            self.replyToTermination()
        }
        Task { @MainActor in
            try? await Task.sleep(for: .seconds(3))
            self.replyToTermination()
        }
        return .terminateLater
    }

    private var didReplyToTermination = false

    private func replyToTermination() {
        guard !didReplyToTermination else { return }
        didReplyToTermination = true
        NSApplication.shared.reply(toApplicationShouldTerminate: true)
    }

    public func applicationShouldHandleReopen(
        _ sender: NSApplication,
        hasVisibleWindows flag: Bool
    ) -> Bool {
        guard let environment else { return false }

        let event = AppleEventSenderResolver.currentActivation()
        let placement = environment.settings.appIconPlacement
        let action = DockActivationAction.resolve(
            event: event,
            showsPersistentDockIcon: placement.showsDockIcon,
            backgroundUITesting: environment.backgroundUITesting,
            hasVisibleOnboarding: environment.onboardingWindowController.window?.isVisible == true
        )
        let settingsWindow = environment.settingsWindowController.window
        dockActivationLogger.notice(
            """
            reopen callback event=\(event.kind.rawValue, privacy: .public) \
            class=\(event.eventClass ?? 0) id=\(event.eventID ?? 0) \
            sender=\(event.senderBundleIdentifier ?? "Unknown", privacy: .public) \
            senderPID=\(event.senderPID ?? 0) \
            placement=\(placement.rawValue, privacy: .public) \
            policy=\(sender.activationPolicy().rawValue) hasVisibleWindows=\(flag) \
            settingsExists=\(settingsWindow != nil) settingsVisible=\(settingsWindow?.isVisible ?? false) \
            settingsKey=\(settingsWindow?.isKeyWindow ?? false) action=\(action.rawValue, privacy: .public)
            """
        )
        switch action {
        case .showPopover:
            environment.statusBarController.togglePopover(
                anchoredAtScreenPoint: NSEvent.mouseLocation
            )
        case .openSettings:
            environment.settingsWindowController.show()
        case .none:
            break
        }
        // The selected action owns presentation; AppKit must not also restore
        // an existing Settings window through its default reopen behavior.
        return false
    }

    public func applicationDockMenu(_ sender: NSApplication) -> NSMenu? {
        guard let environment else { return nil }

        return AppDockMenu.make(
            localization: environment.localization,
            target: self,
            action: #selector(handleDockMenuSettings)
        )
    }

    @objc private func handleDockMenuSettings() {
        environment?.settingsWindowController.show()
    }
}

```

### Core Architecture Module: `Sources/StatusTrioCore/App/AppEnvironment.swift`
```
import AppKit
import Combine

@MainActor
final class AppEnvironment {
    let store: SystemStatusStore
    let settings: SettingsStore
    let localization: Localization
    let iconPresentation: IconPresentationViewModel
    let localIconPluginRuntime: LocalIconPluginRuntime
    let statusBarController: StatusBarController
    let settingsWindowController: SettingsWindowController
    let onboardingWindowController: OnboardingWindowController
    let activationPolicy: AppActivationPolicy
    let appIconController: AppIconController
    let mainMenuController: MainMenuController
    let inputSourceController: InputSourceController
    let chargingEffectClock: ChargingEffectClock
    let chargingEffectMotionMonitor: ChargingEffectMotionMonitor
    let globalShortcutController: GlobalShortcutController?
    let dockChargingAnimationPresenter: (any DockChargingAnimationPresenting)?
    let dockVisibilityMonitor: (any DockVisibilityMonitoring)?
    let telemetryReporter: any TelemetryReporting
    let bluetoothAudioIconOverrideSynchronizer = BluetoothAudioIconOverrideSynchronizer()
    private let bluetoothProfilerCache: BluetoothProfilerReportCache
    private let bluetoothNearbyBatteryOptOutSynchronizer = BluetoothNearbyBatteryOptOutSynchronizer()
    private let lowPowerModeControlSynchronizer = LowPowerModeControlSynchronizer()
    private let memoryPressureMonitor: MemoryPressureMonitor
    private let previewResourceLifecycle: PreviewResourceLifecycle
    let backgroundUITesting: BackgroundUITestingConfiguration

    private var chargingEffectCancellables = Set<AnyCancellable>()
    private var inputSourceLifecycleCancellables = Set<AnyCancellable>()
    private var hardwareRingDemandWiring: IconHardwareDemandWiring?
    private var airPodsDemandWiring: IconAirPodsDemandWiring?
    private var hardwareSamplingSettingsCancellables = Set<AnyCancellable>()
    private var menuBarInstancesRuntime: MenuBarInstancesRuntime?
    private var localIconDemandWiring: IconLiveDemandWiring?
    private var localIconPluginCancellables = Set<AnyCancellable>()
    private let localIconRefreshCoalescer = IconLiveResolutionCoalescer(
        minimumInterval: 0.25,
        timing: .live()
    )
    private let hardwareBackgroundDemandController: HardwareBackgroundDemandController
    private var previewResourceLifecycleCancellables = Set<AnyCancellable>()
    private var hasSubscribedToChargingEffectInputs = false
    private var isPreviewResourceLifecycleStarted = false
    private var menuBarChargingEffectEnabled: Bool
    private var dockChargingEffectEnabled: Bool
    private var dockChargingAnimationShouldRun = false
    private var isDockVisibilityMonitoring = false

    init(
        store: SystemStatusStore,
        settings: SettingsStore,
        localization: Localization,
        iconPresentation: IconPresentationViewModel,
        statusBarController: StatusBarController,
        settingsWindowController: SettingsWindowController,
        onboardingWindowController: OnboardingWindowController,
        activationPolicy: AppActivationPolicy,
        appIconController: AppIconController,
        mainMenuController: MainMenuController,
        inputSourceController: InputSourceController,
        chargingEffectClock: ChargingEffectClock,
        chargingEffectMotionMonitor: ChargingEffectMotionMonitor,
        globalShortcutController: GlobalShortcutController? = nil,
        dockChargingAnimationPresenter: (any DockChargingAnimationPresenting)? = nil,
        dockVisibilityMonitor: (any DockVisibilityMonitoring)? = nil,
        telemetryReporter: any TelemetryReporting,
        memoryPressureMonitor: MemoryPressureMonitor? = nil,
        bluetoothProfilerCache: BluetoothProfilerReportCache = .shared,
        previewResourceLifecycle: PreviewResourceLifecycle? = nil,
        backgroundUITesting: BackgroundUITestingConfiguration = .disabled,
        localIconPluginRuntime: LocalIconPluginRuntime = LocalIconPluginRuntime(directories: { [] })
    ) {
        self.store = store
        self.settings = settings
        self.localization = localization
        self.iconPresentation = iconPresentation
        self.statusBarController = statusBarController
        self.settingsWindowController = settingsWindowController
        self.onboardingWindowController = onboardingWindowController
        self.activationPolicy = activationPolicy
        self.appIconController = appIconController
        self.mainMenuController = mainMenuController
        self.inputSourceController = inputSourceController
        self.chargingEffectClock = chargingEffectClock
        self.chargingEffectMotionMonitor = chargingEffectMotionMonitor
        self.globalShortcutController = globalShortcutController
        self.dockChargingAnimationPresenter = dockChargingAnimationPresenter
        self.dockVisibilityMonitor = dockVisibilityMonitor
        self.telemetryReporter = telemetryReporter
        self.memoryPressureMonitor = memoryPressureMonitor ?? MemoryPressureMonitor()
        self.bluetoothProfilerCache = bluetoothProfilerCache
        self.previewResourceLifecycle = previewResourceLifecycle ?? PreviewResourceLifecycle()
        self.backgroundUITesting = backgroundUITesting
        self.localIconPluginRuntime = localIconPluginRuntime
        self.menuBarChargingEffectEnabled = settings.showsMenuBarChargingEffect
        self.dockChargingEffectEnabled = settings.showsDockChargingEffect
        self.hardwareBackgroundDemandController = HardwareBackgroundDemandController(store: store, settings: settings)
    }

    func start() {
        startPreviewResourceLifecycleIfNeeded()
        memoryPressureMonitor.onPressure = { [weak self] in
            self?.releaseRebuildableResources()
        }
        memoryPressureMonitor.start()
        iconPresentation.start()
        startHardwareRingDemand()
        startAirPodsDemand()
        startHardwareSamplingSettings()
        startLocalIconPluginRuntime()
        hardwareBackgroundDemandController.start()
        startInputSourceMonitoringIfNeeded()
        // A panel test must not be blocked by first-run onboarding. The
        // Settings background route keeps its existing onboarding policy.
        let presentedOnboarding =
            backgroundUITesting.isEnabled && backgroundUITesting.opensStatusPanel
            ? false
            : onboardingWindowController.showIfNeeded()
        if backgroundUITesting.isEnabled, !presentedOnboarding {
            if backgroundUITesting.opensStatusPanel {
                statusBarController.presentStatusPanelForBackgroundTesting()
                if let raw = backgroundUITesting.opensHardwareDetailRaw,
                   let detail = HardwareDetailKind(rawValue: raw) {
                    // Present first, then route on the next main turn so the
                    // panel's own prepare/reset cannot overwrite the page.
                    DispatchQueue.main.async { [weak self] in
                        self?.statusBarController.panelForTesting.showHardwareDetail(detail)
                    }
                }
            } else {
                settingsWindowController.show()
            }
        }
        statusBarController.visibilityDidChange = { [weak self] in
            self?.updateChargingEffectClock()
        }
        appIconController.dockChargingAnimationEligibilityDidChange = { [weak self] in
            self?.updateChargingEffectClock()
        }
        appIconController.dockContentDidChange = { [weak self] in
            self?.updateDockChargingAnimation()
        }
        dockVisibilityMonitor?.onChange = { [weak self] _ in
            self?.updateDockChargingAnimationOwnership()
        }
        chargingEffectMotionMonitor.onChange = { [weak self] _ in
            self?.updateChargingEffectClock()
        }
        chargingEffectMotionMonitor.start()
        subscribeToChargingEffectInputs()
        mainMenuController.start()
        globalShortcutController?.start()
        appIconController.start()
        bluetoothAudioIconOverrideSynchronizer.start(
            devices: store.bluetoothDevices,
            settings: settings
        )
        bluetoothNearbyBatteryOptOutSynchronizer.start(
            settings: settings,
            actions: StatusPanelActions(store: store, settings: settings)
        )
        lowPowerModeControlSynchronizer.start(
            settings: settings,
            helper: PrivilegedHelperManager.shared
        )
        store.bindInputSettings(settings)
        store.bindLocalIPSettings(settings)
        store.bindApplicationEnergySettings(settings)
        store.bindMobileBatterySettings(settings)
        store.bindLowPowerModeSettings(settings)
        store.bindBluetoothSettings(settings)
        store.bindExternalVolumeSettings(settings)
        store.bindExternalBrightnessSettings(settings)
        store.start()
        let menuBarRuntime = MenuBarInstancesRuntime(
            store: store,
            settings: settings,
            statusBarController: statusBarController,
            localization: localization,
            openSettings: { [weak self] in
                self?.settingsWindowController.show()
            },
            openMenuBarInstanceSettings: { [weak self] id in
                self?.settingsWindowController.show(section: .menuBarInstances, menuBarInstanceID: id)
            }
        )
        menuBarRuntime.start()
        menuBarInstancesRuntime = menuBarRuntime
        telemetryReporter.start()
    }

    func stop() {
        menuBarInstancesRuntime?.stop()
        settings.flushPendingPersists()
        memoryPressureMonitor.stop()
        memoryPressureMonitor.onPressure = nil
        telemetryReporter.stop()
        globalShortcutController?.stop()
        chargingEffectClock.stop()
        statusBarController.visibilityDidChange = nil
        stopPreviewResourceLifecycle()
        appIconController.dockChargingAnimationEligibilityDidChange = nil
        appIconContr
```

### Core Architecture Module: `Sources/StatusTrioCore/App/AppIconController.swift`
```
import AppKit
import Combine

@MainActor
protocol ApplicationDockIconApplying: AnyObject {
    func setApplicationIconImage(_ image: NSImage?)
}

extension NSApplication: ApplicationDockIconApplying {
    func setApplicationIconImage(_ image: NSImage?) {
        applicationIconImage = image
    }
}

@MainActor
final class AppIconController {
    typealias DockRenderer = (
        _ scene: IconSceneState,
        _ backgroundStyle: DockIconBackgroundStyle,
        _ pixelLength: Int
    ) -> NSImage?
    private let settings: SettingsStore
    private let iconPresentation: IconPresentationViewModel
    private let activationPolicy: AppActivationPolicy
    private let application: any ApplicationDockIconApplying
    private let setMenuBarVisible: (Bool) -> Void
    private let renderDockIcon: DockRenderer
    private let theme: () -> SystemIconAppearanceTheme
    private let isDarkAppearance: () -> Bool
    private let appearanceObservation: any SystemAppearanceObserving
    private let monitor: SystemIconAppearanceMonitor
    private var cancellables: Set<AnyCancellable> = []
    private var renderCache = DockIconRenderCache()
    private let imageCache: DockIconImageCache
    private let renderCoalescer: IconRenderCoalescer
    /// Dock-only coalescer for continuous volume adjustment. Other scene and
    /// settings changes render through `renderCoalescer` or immediately.
    private let volumeRenderCoalescer: DockVolumeRenderCoalescer
    private var hasRenderedDockIcon = false
    private var currentPlacement: AppIconPlacement
    private var currentBackgroundPreference: DockIconBackgroundPreference
    private var latestIconOutput: IconPresentationOutput
    private var isDockTileVisible: Bool
    private var isDockChargingEffectEnabled: Bool
    private var isStarted = false
    /// While the Dock presenter owns `dockTile.contentView`, changing
    /// `applicationIconImage` would replace the animated tile with a static
    /// image. The presenter is then the only writer of the Dock's visuals.
    private var isDockChargingAnimationActive = false
    /// Fires when the user's placement or the live activation policy changes
    /// whether the Dock may own the animation.
    var dockChargingAnimationEligibilityDidChange: (@MainActor () -> Void)?
    /// Fires when the scene or resolved tile style the Dock should draw changes.
    var dockContentDidChange: (@MainActor () -> Void)?
    private var reportedDockAnimationEligibility: Bool?
    /// The placement is the user's own choice; a window that temporarily makes
    /// the app regular must not claim the animation's only surface.
    var isDockChargingAnimationEligible: Bool {
        currentPlacement.showsDockIcon && isDockTileVisible && activationPolicy.isRegularApp
    }
    var latestScene: IconSceneState { latestIconOutput.scene }
    /// The Dock animation follows the synthetic charging preview only while the
    /// explicit test switch is on; a normal launch stays on the real scene.
    var latestAnimationScene: IconSceneState {
        (latestIconOutput.menuBarTestScene ?? latestIconOutput.scene)
            .withChargingEffectEnabled(isDockChargingEffectEnabled)
    }
    var currentDockBackgroundStyle: DockIconBackgroundStyle { currentBackgroundStyle() }

    init(
        settings: SettingsStore,
        iconPresentation: IconPresentationViewModel,
        activationPolicy: AppActivationPolicy,
        application: any ApplicationDockIconApplying = NSApplication.shared,
        setMenuBarVisible: @escaping (Bool) -> Void,
        renderDockIcon: @escaping DockRenderer,
        theme: @escaping () -> SystemIconAppearanceTheme = {
            SystemIconAppearanceReader.current()
        },
        isDarkAppearance: @escaping () -> Bool = {
            NSApplication.shared.effectiveAppearance
                .bestMatch(from: [.aqua, .darkAqua]) == .darkAqua
        },
        notificationCenter: NotificationCenter = .default,
        appearanceObservation: (any SystemAppearanceObserving)? = nil,
        renderCoalescer: IconRenderCoalescer? = nil,
        volumeRenderCoalescer: DockVolumeRenderCoalescer? = nil,
        imageCache: DockIconImageCache? = nil
    ) {
        self.settings = settings
        self.iconPresentation = iconPresentation
        self.activationPolicy = activationPolicy
        self.application = application
        self.setMenuBarVisible = setMenuBarVisible
        self.renderDockIcon = renderDockIcon
        self.renderCoalescer = renderCoalescer ?? IconRenderCoalescer()
        self.volumeRenderCoalescer = volumeRenderCoalescer ?? DockVolumeRenderCoalescer()
        self.imageCache = imageCache ?? DockIconImageCache()
        self.theme = theme
        self.isDarkAppearance = isDarkAppearance
        self.appearanceObservation = appearanceObservation
            ?? ApplicationAppearanceObservation()
        self.monitor = SystemIconAppearanceMonitor(
            readTheme: theme,
            notificationCenter: notificationCenter
        )
        self.currentPlacement = settings.appIconPlacement
        self.currentBackgroundPreference = settings.dockIconBackgroundPreference
        self.latestIconOutput = iconPresentation.output
        self.isDockTileVisible = activationPolicy.isRegularApp
        self.isDockChargingEffectEnabled = settings.showsDockChargingEffect
    }

    func start() {
        guard !isStarted else { return }
        isStarted = true

        // Adopt whatever the settings hold now: they can change between
        // construction and the first start.
        currentPlacement = settings.appIconPlacement
        currentBackgroundPreference = settings.dockIconBackgroundPreference
        latestIconOutput = iconPresentation.output
        apply(currentPlacement)
        activationPolicy.$isRegularApp
            .removeDuplicates()
            .dropFirst()
            .sink { [weak self] isRegular in
                // @Published emits before the stored value changes, so use the
                // value the publisher delivered.
                guard let self else { return }
                isDockTileVisible = isRegular
                dockTileVisibilityChanged()
            }
            .store(in: &cancellables)
        monitor.onChange = { [weak self] _ in
            self?.renderLatestDockIcon()
            self?.dockContentDidChange?()
        }
        monitor.start()
        appearanceObservation.start { [weak self] in
            self?.systemAppearanceDidChange()
        }
        subscribeToPlacement()
        subscribeToIconPresentation()
        subscribeToBackgroundStyle()
        subscribeToChargingEffectPreference()
    }

    func stop() {
        guard isStarted else {
            imageCache.reset()
            return
        }
        isStarted = false
        cancellables.removeAll()
        renderCoalescer.cancel()
        volumeRenderCoalescer.cancel()
        monitor.onChange = nil
        monitor.stop()
        appearanceObservation.stop()
        dockChargingAnimationEligibilityDidChange = nil
        dockContentDidChange = nil
        isDockChargingAnimationActive = false
        reportedDockAnimationEligibility = nil
        clearDockIcon()
    }

    func refreshCurrentPresentation() {
        renderLatestDockIcon()
    }

    func flushPendingPresentationForTesting() {
        volumeRenderCoalescer.flushPending()
        renderCoalescer.flushPending()
    }

    func setDockChargingAnimationActive(_ isActive: Bool) {
        guard isDockChargingAnimationActive != isActive else { return }
        isDockChargingAnimationActive = isActive
        renderCache.reset()
        if !isActive {
            renderLatestDockIcon()
        }
    }

    private func dockTileVisibilityChanged() {
        defer { notifyDockAnimationEligibility() }
        guard isDockTileVisible else {
            clearDockIcon()
            dockContentDidChange?()
            return
        }
        renderLatestDockIcon()
    }

    func releaseCachedImages() {
        imageCache.reset()
    }

    private func clearDockIcon() {
        imageCache.reset()
        defer { renderCache.reset() }
        guard hasRenderedDockIcon else { return }
        application.setApplicationIconImage(nil)
        hasRenderedDockIcon = false
    }

    private func subscribeToPlacement() {
        settings.$appIconPlacement
            .removeDuplicates()
            .dropFirst()
            .sink { [weak self] placement in
                self?.apply(placement)
            }
            .store(in: &cancellables)
    }

    private func subscribeToIconPresentation() {
        iconPresentation.$output
            .removeDuplicates()
            .dropFirst()
            .sink { [weak self] output in
                guard let self else { return }
                let previousScene = latestIconOutput.scene
                latestIconOutput = output
                dockContentDidChange?()
                if output.scene.isVolumeValueChange(from: previousScene) {
                    // Issue #263: a continuous volume adjustment may repaint the
                    // Dock at a bounded rate; the newest value always lands.
                    volumeRenderCoalescer.submit(footer: output.scene.footer) { [weak self] in
                        self?.renderLatestDockIcon()
                    }
                } else {
                    // Settings and non-volume scene changes must not wait behind
                    // a volume burst.
                    volumeRenderCoalescer.cancel()
                    renderCoalescer.submit { [weak self] in
                        self?.renderLatestDockIcon()
                    }
                }
            }
            .store(in: &cancellables)
    }

    private func subscribeToBackgroundStyle() {
        settings.$dockIconBackgroundPreference
            .removeDuplicates()
            .dropFirst()
            .sink { [weak self] preference in
                guard let self else { return }
```

### Core Architecture Module: `Sources/StatusTrioCore/App/AppSigningIdentity.swift`
```
import Foundation
import Security

/// The app's own code-signing identity, read from the running process rather
/// than from `Info.plist`.
///
/// The privileged helper authorizes callers by bundle identifier and team, so
/// the app can only offer its toggle when this process actually carries that
/// identity. `Info.plist` is not evidence: an Ad-hoc build or a worktree build
/// with a rewritten `BUNDLE_ID` has no team at all, yet still reads the same
/// bundle identifier from its plist.
enum AppSigningIdentity {
    struct Identity: Equatable {
        let bundleIdentifier: String
        let teamIdentifier: String
    }

    /// `nil` for an unsigned or Ad-hoc signed build, and whenever the signature
    /// cannot be read. Both mean the daemon's requirement cannot be met.
    static func current() -> Identity? {
        var code: SecCode?
        guard SecCodeCopySelf([], &code) == errSecSuccess, let code else { return nil }
        var staticCode: SecStaticCode?
        guard SecCodeCopyStaticCode(code, [], &staticCode) == errSecSuccess, let staticCode else {
            return nil
        }
        var information: CFDictionary?
        let flags = SecCSFlags(rawValue: kSecCSSigningInformation)
        guard SecCodeCopySigningInformation(staticCode, flags, &information) == errSecSuccess,
              let info = information as? [String: Any],
              let identifier = info[kSecCodeInfoIdentifier as String] as? String,
              let teamIdentifier = info[kSecCodeInfoTeamIdentifier as String] as? String
        else { return nil }
        return Identity(bundleIdentifier: identifier, teamIdentifier: teamIdentifier)
    }
}

```

### Core Architecture Module: `Sources/StatusTrioCore/App/AppleEventSenderResolver.swift`
```
import AppKit

enum AppleEventSender: String, CaseIterable, Sendable {
    case dock
    case finder
    case spotlight
    case launcher
    case other
    case unknown

    init(bundleIdentifier: String?) {
        switch bundleIdentifier {
        case "com.apple.dock": self = .dock
        case "com.apple.finder": self = .finder
        case "com.apple.Spotlight": self = .spotlight
        case "com.apple.apps.launcher": self = .launcher
        case nil, "": self = .unknown
        default: self = .other
        }
    }
}

struct AppleEventActivation: Equatable {
    enum Kind: String {
        case reopen
        case other
        case missing
    }

    let kind: Kind
    let sender: AppleEventSender
    let senderPID: pid_t?
    let senderBundleIdentifier: String?
    let eventClass: AEEventClass?
    let eventID: AEEventID?
}

enum AppleEventSenderResolver {
    /// Read synchronously inside the delegate callback: the manager only owns
    /// this descriptor for the event currently being dispatched.
    @MainActor
    static func currentActivation() -> AppleEventActivation {
        resolve(event: NSAppleEventManager.shared().currentAppleEvent)
    }

    static func resolve(
        event: NSAppleEventDescriptor?,
        senderPIDDescriptor: (NSAppleEventDescriptor) -> NSAppleEventDescriptor? = {
            $0.attributeDescriptor(forKeyword: AEKeyword(keySenderPIDAttr))
        },
        bundleIdentifierForPID: (pid_t) -> String? = {
            NSRunningApplication(processIdentifier: $0)?.bundleIdentifier
        }
    ) -> AppleEventActivation {
        guard let event else {
            return AppleEventActivation(
                kind: .missing, sender: .unknown, senderPID: nil, senderBundleIdentifier: nil,
                eventClass: nil, eventID: nil
            )
        }
        guard event.descriptorType == typeAppleEvent else {
            return AppleEventActivation(
                kind: .other, sender: .unknown, senderPID: nil, senderBundleIdentifier: nil,
                eventClass: nil, eventID: nil
            )
        }
        let isReopen = event.eventClass == AEEventClass(kCoreEventClass)
            && event.eventID == AEEventID(kAEReopenApplication)
        var bundleID: String?
        var senderPID: pid_t?
        if isReopen,
           let descriptor = senderPIDDescriptor(event),
           descriptor.descriptorType == typeSInt32 || descriptor.descriptorType == typeUInt32 {
            let data = descriptor.data
            if data.count == MemoryLayout<UInt32>.size {
                // Native reopen events can supply 'magn' despite the SDK's
                // 'long' annotation. Both must fit a positive signed pid_t.
                var rawPID: UInt32 = 0
                // Copy into aligned storage instead of loading from Data's
                // potentially unaligned base address.
                _ = withUnsafeMutableBytes(of: &rawPID) { data.copyBytes(to: $0) }
                if let pid = pid_t(exactly: rawPID), pid > 0 {
                    senderPID = pid
                    bundleID = bundleIdentifierForPID(pid)
                }
            }
        }
        // keyAddressAttr describes the event's target, so even a valid kpid
        // address is not sufficient evidence of who sent the event.
        if bundleID?.isEmpty == true { bundleID = nil }
        return AppleEventActivation(
            kind: isReopen ? .reopen : .other,
            sender: AppleEventSender(bundleIdentifier: bundleID),
            senderPID: senderPID,
            senderBundleIdentifier: bundleID,
            eventClass: event.eventClass,
            eventID: event.eventID
        )
    }
}

```

### Core Architecture Module: `Sources/StatusTrioCore/App/BluetoothAudioIconOverrideSynchronizer.swift`
```
import Combine
import Foundation

enum BluetoothAudioIconOverrideUpdate: Equatable {
    case unchanged
    case clear
    case set(String)
}

@MainActor
final class BluetoothAudioIconOverrideSynchronizer {
    private var cancellables = Set<AnyCancellable>()

    func start(devices: BluetoothDeviceController, settings: SettingsStore) {
        guard cancellables.isEmpty else { return }
        Publishers.CombineLatest3(
            devices.$devices,
            devices.$availability,
            settings.$bluetoothNetworkIconDeviceAddress
        )
        .sink { [weak self, weak settings] listedDevices, availability, selectedAddress in
            guard let self, let settings else { return }
            self.synchronize(
                devices: listedDevices,
                availability: availability,
                selectedAddress: selectedAddress,
                settings: settings
            )
        }
        .store(in: &cancellables)
    }

    func stop() {
        cancellables.removeAll()
    }

    private func synchronize(
        devices: [BluetoothDevice],
        availability: BluetoothAvailability,
        selectedAddress: String?,
        settings: SettingsStore
    ) {
        switch Self.update(
            currentSymbol: settings.bluetoothNetworkIconSymbolName,
            selectedAddress: selectedAddress,
            devices: devices,
            availability: availability
        ) {
        case .unchanged:
            break
        case .clear:
            settings.bluetoothNetworkIconSymbolName = nil
        case let .set(symbolName):
            settings.bluetoothNetworkIconSymbolName = symbolName
        }
    }

    static func update(
        currentSymbol: String?,
        selectedAddress: String?,
        devices: [BluetoothDevice],
        availability: BluetoothAvailability
    ) -> BluetoothAudioIconOverrideUpdate {
        guard let selectedAddress else {
            return currentSymbol == nil ? .unchanged : .clear
        }
        guard availability == .available else { return .unchanged }

        let normalizedSelectedAddress = BluetoothBatteryReader.normalizedAddress(selectedAddress)
        guard !normalizedSelectedAddress.isEmpty,
              let device = devices.first(where: { device in
                  !device.isUnpairedGhost
                      && BluetoothBatteryReader.normalizedAddress(device.id) == normalizedSelectedAddress
              }) else {
            return .unchanged
        }

        let symbolName = BluetoothDeviceRowIcon.symbolName(for: device)
        return currentSymbol == symbolName ? .unchanged : .set(symbolName)
    }
}

```

### Core Architecture Module: `Sources/StatusTrioCore/App/BluetoothNearbyBatteryOptOutSynchronizer.swift`
```
import Combine

@MainActor
final class BluetoothNearbyBatteryOptOutSynchronizer {
    private var cancellables = Set<AnyCancellable>()

    func start(settings: SettingsStore, actions: StatusPanelActions) {
        guard cancellables.isEmpty else { return }
        Publishers.CombineLatest(
            settings.$showsBluetoothBatteryLevels,
            settings.$showsNearbyBluetoothBatteryDevices
        )
        .map { $0 && $1 }
        .removeDuplicates()
        .sink { isEnabled in
            guard !isEnabled else { return }
            actions.updateBluetoothNearbyBatteryClaim(enabled: false)
        }
        .store(in: &cancellables)
    }

    func stop() {
        cancellables.removeAll()
    }
}

```

### Core Architecture Module: `Sources/StatusTrioCore/App/CarbonHotKeyBackend.swift`
```
import Carbon
import Foundation

private struct UncheckedSendableCarbonEvent: @unchecked Sendable {
    let event: EventRef
}

struct HotKeyActivationGate {
    private var pressedHotKeyIDs: Set<UInt32> = []

    mutating func shouldActivate(
        hotKeyID: UInt32,
        isRegistered: Bool = true
    ) -> Bool {
        guard isRegistered else { return false }
        return pressedHotKeyIDs.insert(hotKeyID).inserted
    }

    mutating func didRelease(hotKeyID: UInt32) {
        pressedHotKeyIDs.remove(hotKeyID)
    }

    mutating func reset() {
        pressedHotKeyIDs.removeAll()
    }
}

@MainActor
final class CarbonHotKeyBackend: GlobalShortcutRegistering {
    private struct Registration {
        let hotKeyID: UInt32
        let ref: EventHotKeyRef
        let action: @MainActor () -> Void
    }

    private static let signature: OSType = 0x5354_484B
    private static let handlerUPP: EventHandlerUPP = { _, event, userData in
        guard let event, let userData else {
            return OSStatus(eventNotHandledErr)
        }
        let backend = Unmanaged<CarbonHotKeyBackend>
            .fromOpaque(userData)
            .takeUnretainedValue()
        let boxedEvent = UncheckedSendableCarbonEvent(event: event)
        return MainActor.assumeIsolated {
            backend.handleEvent(boxedEvent.event)
        }
    }

    private var registrations: [UUID: Registration] = [:]
    private var eventHandlerRef: EventHandlerRef?
    private var nextHotKeyID: UInt32 = 1
    private var activationGate = HotKeyActivationGate()

    func register(
        _ shortcut: StatusPanelShortcut,
        action: @escaping @MainActor () -> Void
    ) throws -> UUID {
        try installEventHandlerIfNeeded()

        let hotKeyID = nextHotKeyID
        nextHotKeyID &+= 1
        if nextHotKeyID == 0 {
            nextHotKeyID = 1
        }
        var hotKeyRef: EventHotKeyRef?
        let hotKeyIDValue = EventHotKeyID(
            signature: Self.signature,
            id: hotKeyID
        )
        let result = RegisterEventHotKey(
            shortcut.keyCode,
            shortcut.modifiers,
            hotKeyIDValue,
            GetApplicationEventTarget(),
            OptionBits(kEventHotKeyExclusive),
            &hotKeyRef
        )
        guard result == noErr, let hotKeyRef else {
            throw result == OSStatus(eventHotKeyExistsErr)
                ? GlobalShortcutRegistrationFailure.conflict
                : GlobalShortcutRegistrationFailure.other
        }

        let token = UUID()
        registrations[token] = Registration(
            hotKeyID: hotKeyID,
            ref: hotKeyRef,
            action: action
        )
        return token
    }

    func unregister(_ token: UUID) {
        guard let registration = registrations.removeValue(forKey: token) else {
            return
        }
        UnregisterEventHotKey(registration.ref)
        activationGate.didRelease(hotKeyID: registration.hotKeyID)
    }

    func stop() {
        for registration in registrations.values {
            UnregisterEventHotKey(registration.ref)
        }
        registrations.removeAll()
        activationGate.reset()
        if let eventHandlerRef {
            RemoveEventHandler(eventHandlerRef)
            self.eventHandlerRef = nil
        }
    }

    private func installEventHandlerIfNeeded() throws {
        guard eventHandlerRef == nil else { return }
        var eventTypes = [
            EventTypeSpec(
                eventClass: OSType(kEventClassKeyboard),
                eventKind: UInt32(kEventHotKeyPressed)
            ),
            EventTypeSpec(
                eventClass: OSType(kEventClassKeyboard),
                eventKind: UInt32(kEventHotKeyReleased)
            )
        ]
        var handlerRef: EventHandlerRef?
        let result = eventTypes.withUnsafeMutableBufferPointer { buffer in
            InstallEventHandler(
                GetApplicationEventTarget(),
                Self.handlerUPP,
                buffer.count,
                buffer.baseAddress,
                Unmanaged.passUnretained(self).toOpaque(),
                &handlerRef
            )
        }
        guard result == noErr, let handlerRef else {
            throw GlobalShortcutRegistrationFailure.other
        }
        eventHandlerRef = handlerRef
    }

    private func handleEvent(_ event: EventRef) -> OSStatus {
        var hotKeyID = EventHotKeyID()
        let parameterResult = GetEventParameter(
            event,
            EventParamName(kEventParamDirectObject),
            EventParamType(typeEventHotKeyID),
            nil,
            MemoryLayout<EventHotKeyID>.size,
            nil,
            &hotKeyID
        )
        guard parameterResult == noErr,
              hotKeyID.signature == Self.signature else {
            return OSStatus(eventNotHandledErr)
        }

        let eventKind = GetEventKind(event)
        if eventKind == UInt32(kEventHotKeyReleased) {
            activationGate.didRelease(hotKeyID: hotKeyID.id)
            return noErr
        }
        guard eventKind == UInt32(kEventHotKeyPressed),
              let registration = registrations.values.first(
                  where: { $0.hotKeyID == hotKeyID.id }
              ),
              activationGate.shouldActivate(
                  hotKeyID: hotKeyID.id,
                  isRegistered: true
              ) else {
            return OSStatus(eventNotHandledErr)
        }
        registration.action()
        return noErr
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #404** (2026-11-30): **[Bug] 未授予定位权限时「显示内网 IP」失效，内网 IP 应不依赖定位并与「已连接」一起显示**
  *Symptoms*: ## 现象 用户勾选了「显示内网 IP」，但没有给定位权限；结果 Wi‑Fi 行的内网 IP 不显示（旧版本会显示）。  ## 结论：内网 IP 不依赖定位权限 - 内网 IP 来自 `Sources/StatusTrioCore/Monitoring/LocalIPController.swift`：`getifaddrs` + SystemConfiguration，读取本机接口地址，**不需要 CoreLocation**。 - 只有 Wi‑Fi **SSID / 名称**需要定位权限（`WiFiSummaryPresentation` / `wifi.nameAccess`）。 - 因此把内网 IP 一起藏起来是回归，应该解耦。  ## 根因（代码已核对） `Sources/StatusTrioCore/Presentation/Panel/PanelPresentationMapper.swift:501-536` 的 `wifiSummary`：  ```swift let permissionHidesName = connection == .wifi     && wifi.state.isNetworkAssociated     && (wifi.ssid?.isEmpty ?? true)     && wifi.nameAccess != .authorized  if permissionHidesName {     title = wifiSubtitle(wifi, localization: localization)   // "已连接"     subtitle = localization.string(.wifiSummaryNameAccessHint) // 邀请授权     measurements = nil     intent = ... .locationSettings / .requestWiFiNameAccess } else {     // 正常分支：subtitle/measurements 会把 localIPAddress 拼进去 } ```  - 进入 `permissionHidesName` 分支后，`localIPAddress` 参数**完全没有被使用**； - 即便 `StatusPanelViewModel` 已经传入了 `settings.showsLocalIPAddress ? store.localIP.details.address : nil`（`StatusPanelViewModel.swift:334`、1555、1621），也会被丢掉； - 旧版本没有这个“无权限就整行替换”的分支，所以 IP 还在。  ## 建议修复 1. `permissionHidesName` 分支保留内网 IP：    - 用户要求：把 IP 加在**「已连接」标题后面**，例如 `已连接 · 192.168.1.23`（英文 `Connected · 192.168.1.23`）；    - 如果 `localIPAddress == nil`（未开启显示/IP 不可用），保持现有标题不变；    - 副标题仍然是定位权限提示，不变。 2. 注意分隔符和本地化：用中间点或空格，避免影响现有标题的 `lineLimit`/截断；IP 部分建议 `monospacedDigit()` 并允许 `minimumScaleFactor` 或换行策略，英文/长 IPv6
  **Post-Mortem & Fix Analysis**:
  > 已确认：标题格式用 **`已连接 · IP`**（英文 `Connected · IP`），IP 追加在「已连接」后面；副标题继续显示定位授权提示。  本次只处理 IPv4（`LocalIPResolver` 当前只读 IPv4）；IPv6 内网地址不显示，后续如果需要再单独加。
  > 已修复并在 v1.10.6（构建 74）中发布：未授权定位时仍显示内网 IP。感谢反馈。

- **Issue #400** (2026-11-30): **[Bug] 滑杆左右滚动方向不应跟随「自然滚动」，应固定右侧增大、左侧减小**
  *Symptoms*: ## 现象 在滑杆上左右滚动（水平方向）调节音量/亮度时，方向会随系统「自然滚动」设置改变；用户期望左右方向固定：**往右 = 增大，往左 = 减小**，与滑杆本身的方向一致。  ## 现有实现（已核对） `Sources/StatusTrioCore/UI/PopupVolumeScrollAdjustment.swift:53-62`：  ```swift guard let (delta, axis) = Self.dominantDelta(deltaX: deltaX, deltaY: deltaY) else { return nil } // Both axes share one convention: positive is "right"/"up" and raises // the level, so the same natural-scrolling handling applies to each. let scrollUpDelta = usesNaturalScrolling     ? (isDirectionInverted ? -delta : delta)     : delta ```  - 水平和垂直共用同一套 `usesNaturalScrolling`（应用设置）+ `isDirectionInvertedFromDevice`（系统自然滚动）翻转逻辑； - 系统开了自然滚动（`isDirectionInverted == true`）而应用里「自然滚动」开关关着时，横向 delta 不翻转，左右方向就反了； - 传参处：`StatusBarController.swift:1736-1806` 对 volume/brightness/audioInput 都传 `event.scrollingDeltaX` 与 `isDirectionInvertedFromDevice`。  ## 期望行为 - **水平轴**：物理往右 = 增大，物理往左 = 减小，**不受系统自然滚动、也不受应用内自然滚动设置影响**。 - **垂直轴**：维持现有逻辑（由应用内「自然滚动」设置决定向上/向下谁增大），本次不改。  ### 建议映射 ```swift let physicalDeltaX = isDirectionInverted ? -deltaX : deltaX  // 物理右为正 let physicalDeltaY = isDirectionInverted ? -deltaY : deltaY  // 垂直再按 usesNaturalScrolling 处理 ``` - 水平：直接用 `physicalDeltaX`，正值增大； - 垂直：沿用现在的 `usesNaturalScrolling ? physicalDeltaY : deltaY`； - 触摸板双指横滑、鼠标横向滚轮（含倾斜滚轮）都按同一物理方向； - 触控板惯性滚动（momentum）保持现有降噪/合并逻辑不变。  ## 需要同步修改的测试 `Tests/StatusTrioCoreTests/PopupHorizontalScrollTests.swift` 目前**明确按旧行为断言**：  ```swift // Natural scrolling follows physical direction; otherwise the // system-reported sign decides, exactly like th
  **Post-Mortem & Fix Analysis**:
  > 已修复并在 v1.10.6（构建 74）中发布：滑杆横向滚动固定为右增左减。感谢反馈。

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

### Incident Patch 1: `a6ff34bb` (2026-12-02)
**Commit Message**: perf(render): publish only when a periodic reading changed

An @Published write notifies every observer even for an identical value, so a
poller that assigns unconditionally re-renders the panel, the icon or a settings
page once per tick. Guard the periodic publishers:

- Apple device discovery: keep the last candidates on screen through a cycle
  instead of emptying them (that was the list flashing once a minute), and only
  publish a result that differs.
- Mobile battery snapshots/failures, nearby BLE rows/failures and scanning state,
  the live audio-input reading, and the panel brightness summary only publish
  on change.
- Document the rule in .agents/rules/performance.md: compare first, publish once,
  and never empty a surface as a loading state.

**File**: `.agents/rules/performance.md` (modified, +24/-0)
```diff
@@ -6,6 +6,30 @@ and windows are closed.
 
 - Keep the app low-power at rest. Stop demand-driven work when its surface,
   permission, or device disappears, and bound caches and retry loops.
+
+## Publish only on change
+
+An `@Published` write notifies every observer even when the value is identical, so
+an unconditional assignment in a poller re-renders the menu bar icon, the panel,
+or a settings page once per tick for no change. Every periodic reader must
+compare before it writes:
+
+```swift
+let next = panelState(from: snapshot)
+if battery != next { battery = next }
+```
+
+- Build the value into a local `next` first, then publish it only when `!=`
+  says so. Do this for scalars, lists, level maps and summary structs alike.
+- The dedupe belongs at the publisher, not at each subscriber: a guard in
+  `SystemStatusStore.publish(_:)` or a panel `publish…` helper covers every view.
+- A periodic round must not empty a surface as a "loading" state. Keep the last
+  answer on screen and replace it whole when the new one lands; clearing first
+  is what makes a list flash once per cycle
+  (`AppleDeviceDiscoveryController.startDiscovery`).
+- Values whose meaning is a timestamp (`batteryLevelsUpdatedAt`,
+  `nextRefreshAt`) may still publish when re-confirmed. The rule is about values
+  a view renders.
 - Reuse the existing measurement scripts rather than inventing a benchmark:
   `scripts/measure-menu-bar-charging-cpu.sh`,
   `scripts/measure-dock-charging-cpu.sh`, and `scripts/measure-memory.py`.
```

**File**: `Sources/StatusTrioCore/Monitoring/AppleDeviceDiscoveryController.swift` (modified, +17/-12)
```diff
@@ -124,20 +124,24 @@ final class AppleDeviceDiscoveryController: ObservableObject {
     private var isActive: Bool { isEnabled && !claims.isEmpty }
 
     private func updateLifecycle() {
-        if isActive { startDiscovery() }
+        if isActive { startDiscovery(clearingPrevious: true) }
         else { stopDiscovery(clearCandidates: false) }
     }
 
-    private func startDiscovery() {
+    /// `clearingPrevious` is only true when a new active period starts. A
+    /// periodic cycle keeps the previous answer on screen and replaces it whole
+    /// when it lands: clearing here emptied the Apple-device rows for the length
+    /// of every cycle, which read as the list flashing every minute.
+    private func startDiscovery(clearingPrevious: Bool = false) {
         guard isActive else { return }
         refreshTask?.cancel()
         refreshTask = nil
         generation &+= 1
         let currentGeneration = generation
         discoveryGeneration = currentGeneration
-        candidates = []
+        if clearingPrevious, !candidates.isEmpty { candidates = [] }
         task?.cancel()
-        isDiscovering = true
+        if !isDiscovering { isDiscovering = true }
         let reader = self.reader
         task = Task { [weak self, reader] in
             do {
@@ -164,22 +168,23 @@ final class AppleDeviceDiscoveryController: ObservableObject {
     ) {
         guard generation == currentGeneration, isActive else { return }
         let sorted = values.sorted { $0.id.rowID < $1.id.rowID }
-        candidates = sorted
-        isDiscovering = false
+        if candidates != sorted { candidates = sorted }
+        if isDiscovering { isDiscovering = false }
         task = nil
         // Only a cycle that finished without any failure is evidence about which
         // devices exist. A failed or partially failed cycle leaves the previous
         // answer in place: a device that lived only on the failed route must not
         // look absent.
         if failureCategory == nil, (routeDiagnostics?.failedRouteCount ?? 0) == 0 {
-            lastSuccessfulCandidateIDs = Set(sorted.map(\.id))
+            let ids = Set(sorted.map(\.id))
+            if lastSuccessfulCandidateIDs != ids { lastSuccessfulCandidateIDs = ids }
         }
         let diagnostics = AppleDeviceDiscoveryDiagnostics.make(
             from: sorted,
             failureCategory: failureCategory,
             routeDiagnostics: routeDiagnostics
         )
-        discoveryDiagnostics = diagnostics
+        if discoveryDiagnostics != diagnostics { discoveryDiagnostics = diagnostics }
         logIfChanged(diagnostics, candidates: sorted)
         if isActive {
             scheduleRefresh()
@@ -274,14 +279,14 @@ final class AppleDeviceDiscoveryController: ObservableObject {
         task = nil
         refreshTask?.cancel()
         refreshTask = nil
-        isDiscovering = false
+        if isDiscovering { isDiscovering = false }
         if clearCandidates {
-            candidates = []
+            if !candidates.isEmpty { candidates = [] }
             // No cycle has completed for this new active period yet. Keeping an
             // old answer would make the first frames treat "not discovered yet"
             // as "gone" and hide rows until the first cycle lands.
-            lastSuccessfulCandidateIDs = nil
-            discoveryDiagnostics = nil
+            if lastSuccessfulCandidateIDs != nil { lastSuccessfulCandidateIDs = nil }
+            if discoveryDiagnostics != nil { discoveryDiagnostics = nil }
             lastLoggedDiagnostics = nil
         }
     }
```

**File**: `Sources/StatusTrioCore/Monitoring/BluetoothDeviceController.swift` (modified, +18/-15)
```diff
@@ -1106,8 +1106,8 @@ final class BluetoothDeviceController: ObservableObject {
         nearbyBatteryDevices.removeAll { hiddenIDs.contains($0.id) }
         nearbyBLEReadFailures.subtract(hiddenIDs)
         if !enabled {
-            nearbyBatteryDevices = []
-            nearbyBLEReadFailures = []
+            if !nearbyBatteryDevices.isEmpty { nearbyBatteryDevices = [] }
+            if !nearbyBLEReadFailures.isEmpty { nearbyBLEReadFailures = [] }
             nearbyBLECandidates = []
         }
         scheduleNearbyRowExpiry()
@@ -1131,8 +1131,8 @@ final class BluetoothDeviceController: ObservableObject {
             updateNearbyBatteryScanner()
         }
         if !keepingResults, nearbyBLEDiscoveryRequests.isEmpty {
-            nearbyBatteryDevices = []
-            nearbyBLEReadFailures = []
+            if !nearbyBatteryDevices.isEmpty { nearbyBatteryDevices = [] }
+            if !nearbyBLEReadFailures.isEmpty { nearbyBLEReadFailures = [] }
             nearbyBLECandidates = []
         }
     }
@@ -1184,7 +1184,7 @@ final class BluetoothDeviceController: ObservableObject {
         nearbyBLESystemSleeping = sleeping
         if sleeping {
             nearbyBatteryScanner?.stop()
-            isDiscoveringNearbyBLEDevices = false
+            if isDiscoveringNearbyBLEDevices { isDiscoveringNearbyBLEDevices = false }
         } else {
             updateNearbyBatteryScanner()
         }
@@ -1200,7 +1200,7 @@ final class BluetoothDeviceController: ObservableObject {
         nearbyBLEDisplaySleeping = sleeping
         if sleeping {
             nearbyBatteryScanner?.stop()
-            isDiscoveringNearbyBLEDevices = false
+            if isDiscoveringNearbyBLEDevices { isDiscoveringNearbyBLEDevices = false }
         } else {
             updateNearbyBatteryScanner()
         }
@@ -1695,8 +1695,8 @@ final class BluetoothDeviceController: ObservableObject {
             if nearbyBatteryScanner.isRunning || nearbyScannerCallbackIsInstalled {
                 stopNearbyBatteryScanner(clearResults: !nearbyBLEEnabled)
             } else if !nearbyBLEEnabled {
-                nearbyBatteryDevices = []
-                nearbyBLEReadFailures = []
+                if !nearbyBatteryDevices.isEmpty { nearbyBatteryDevices = [] }
+                if !nearbyBLEReadFailures.isEmpty { nearbyBLEReadFailures = [] }
                 nearbyBLECandidates = []
             }
             return
@@ -1769,11 +1769,12 @@ final class BluetoothDeviceController: ObservableObject {
         nearbyBatteryScanner.onIsScanningChanged = { [weak self] scanning in
             Task { @MainActor [weak self] in
                 guard let self, generation == self.nearbyScannerGeneration else { return }
-                self.isDiscoveringNearbyBLEDevices = scanning
+                if self.isDiscoveringNearbyBLEDevices != scanning { self.isDiscoveringNearbyBLEDevices = scanning }
             }
         }
         nearbyBatteryScanner.start()
-        isDiscoveringNearbyBLEDevices = nearbyBatteryScanner.isScanning
+        let scanning = nearbyBatteryScanner.isScanning
+        if isDiscoveringNearbyBLEDevices != scanning { isDiscoveringNearbyBLEDevices = scanning }
         if !nearbyBatteryScanner.isRunning {
             nearbyBatteryScanner.onDevicesChanged = nil
             nearbyBatteryScanner.onCandidatesChanged = nil
@@ -1805,10 +1806,10 @@ final class BluetoothDeviceController: ObservableObject {
         nearbyBLEReadTokens = [:]
         nearbyBLEInitialReadTokens = [:]
         nearbyScannerCallbackIsInstalled = false
-        isDiscoveringNearbyBLEDevices = false
+        if isDiscoveringNearbyBLEDevices { isDiscoveringNearbyBLEDevices = false }
         if clearResults {
-            nearbyBatteryDevices = []
-            nearbyBLEReadFailures = []
+            if !nearbyBatteryDevices.isEmpty { nearbyBatteryDevices = [] }
+            if !nearbyBLEReadFailures.isEmpty { nearbyBLEReadFailures = [] }
             nearbyBLECandidates = []
         } else {
             scheduleNearbyBatteryCacheExpiration()
@@ -1838,8 +1839,10 @@ final class BluetoothDeviceController: ObservableObject {
                 && now.timeIntervalSince(device.lastUpdated) <= nearbyBatteryCacheLifetime {
             devicesByID[device.id] = device
         }
-        nearbyBatteryDevices = devicesByID.values.sorted { $0.id.uuidString < $1.id.uuidString }
-        nearbyBLEReadFailures.subtract(accepted.map(\.id))
+        let ordered = devicesByID.values.sorted { $0.id.uuidString < $1.id.uuidString }
+        if nearbyBatteryDevices != ordered { nearbyBatteryDevices = ordered }
+        let remainingFailures = nearbyBLEReadFailures.subtracting(accepted.map(\.id))
+        if nearbyBLEReadFailures != remainingFailures { nearbyBLEReadFailures = remainingFailures }
         scheduleNearbyBatteryCacheExpiration()
     }
 
```

**File**: `Sources/StatusTrioCore/Monitoring/MobileBatteryController.swift` (modified, +15/-13)
```diff
@@ -61,8 +61,8 @@ final class MobileBatteryController: ObservableObject {
         if claims.isEmpty {
             updateLifecycle()
             if !keepingResults && !isBackgroundRefreshEnabled {
-                snapshots = []
-                failures = []
+                if !snapshots.isEmpty { snapshots = [] }
+                if !failures.isEmpty { failures = [] }
             }
         }
     }
@@ -118,8 +118,8 @@ final class MobileBatteryController: ObservableObject {
             cancelActiveWork()
             expiryTask?.cancel()
             expiryTask = nil
-            snapshots = []
-            failures = []
+            if !snapshots.isEmpty { snapshots = [] }
+            if !failures.isEmpty { failures = [] }
             return
         }
         updateLifecycle()
@@ -149,9 +149,9 @@ final class MobileBatteryController: ObservableObject {
         cancelActiveWork()
         expiryTask?.cancel()
         expiryTask = nil
-        snapshots = []
-        failures = []
-        isRefreshing = false
+        if !snapshots.isEmpty { snapshots = [] }
+        if !failures.isEmpty { failures = [] }
+        if isRefreshing { isRefreshing = false }
     }
 
     private var isEnabled: Bool { isReadingEnabled && isSurfaceVisible && !claims.isEmpty && !authorizedDeviceIDs.isEmpty }
@@ -185,7 +185,7 @@ final class MobileBatteryController: ObservableObject {
         readTask?.cancel()
         readTask = nil
         activeReadDemandIDs = []
-        isRefreshing = false
+        if isRefreshing { isRefreshing = false }
         refreshTask?.cancel()
         refreshTask = nil
     }
@@ -207,7 +207,7 @@ final class MobileBatteryController: ObservableObject {
         let selectedIDs = requestedIDs ?? effectiveReadIDs
         guard !selectedIDs.isEmpty else { return }
         activeReadDemandIDs = effectiveReadIDs
-        isRefreshing = true
+        if !isRefreshing { isRefreshing = true }
         readTask = Task { [weak self, reader] in
             do {
                 let result = try await reader.read(selectedIDs: selectedIDs)
@@ -235,18 +235,20 @@ final class MobileBatteryController: ObservableObject {
         let snapshots = result.snapshots.filter { requestedIdentities.contains($0.identity) }
         readTask = nil
         activeReadDemandIDs = []
-        isRefreshing = false
-        failures = result.failures.filter { failure in
+        if isRefreshing { isRefreshing = false }
+        let acceptedFailures = result.failures.filter { failure in
             guard let deviceID = failure.deviceID else { return false }
             return acceptedReadIDs.contains { $0.matchesHelperIdentifier(deviceID) }
         }
+        if failures != acceptedFailures { failures = acceptedFailures }
 
         if !snapshots.isEmpty {
             var byIdentity = Dictionary(uniqueKeysWithValues: self.snapshots.map { ($0.identity, $0) })
             for snapshot in snapshots {
                 byIdentity[snapshot.identity] = snapshot
             }
-            self.snapshots = byIdentity.values.sorted { $0.identity < $1.identity }
+            let ordered = byIdentity.values.sorted { $0.identity < $1.identity }
+            if self.snapshots != ordered { self.snapshots = ordered }
         }
         for snapshot in snapshots {
             guard let parentID = snapshot.parentID else { continue }
@@ -345,7 +347,7 @@ final class MobileBatteryController: ObservableObject {
     private func pruneExpiredSnapshots() {
         let now = clock()
         let fresh = snapshots.filter { now < $0.observedAt.addingTimeInterval(Self.cacheLifetime) }
-        if fresh.count != snapshots.count { snapshots = fresh }
+        if fresh != snapshots { snapshots = fresh }
     }
 
 }
```

**File**: `Sources/StatusTrioCore/Presentation/Panel/StatusPanelViewModel.swift` (modified, +2/-1)
```diff
@@ -1506,11 +1506,12 @@ final class StatusPanelViewModel: ObservableObject {
             publishAudioInput(mapInput(store.liveInput))
         }
         if isVisible(.brightness) {
-            brightness = BrightnessPanelMapper.map(
+            let next = BrightnessPanelMapper.map(
                 store.popupSnapshot.brightness,
                 localization: localization,
                 hiddenDisplayIDs: settings.hiddenBrightnessDisplayIDs
             )
+            if brightness != next { brightness = next }
         }
         if isVisible(.inputSource) {
             publishInputSource(
```

**File**: `Sources/StatusTrioCore/Store/SystemStatusStore.swift` (modified, +2/-2)
```diff
@@ -1965,11 +1965,11 @@ final class SystemStatusStore: ObservableObject {
                 // user is currently scrolling.
                 var reconciled = value
                 reconciled.scalar = pending
-                liveInput = reconciled
+                if liveInput != reconciled { liveInput = reconciled }
                 return
             }
         }
-        liveInput = value
+        if liveInput != value { liveInput = value }
     }
 
     /// Starts and stops the wired link read.
```

**File**: `Tests/StatusTrioCoreTests/AppleDeviceDiscoveryControllerTests.swift` (modified, +27/-1)
```diff
@@ -35,6 +35,30 @@ final class AppleDeviceDiscoveryControllerTests: XCTestCase {
         await reader.finishAll()
     }
 
+    /// A periodic cycle must not empty the rows while it runs: the panel read
+    /// that as the Apple-device list flashing once a minute.
+    func testPeriodicCycleKeepsTheRowsUntilItsResultLands() async {
+        let reader = ControlledMobileBatteryReader()
+        let controller = AppleDeviceDiscoveryController(reader: reader)
+        controller.request("foreground-summary")
+        controller.setEnabled(true)
+        await waitUntil { await reader.discoveryCount == 1 }
+        await reader.completeDiscovery(0, with: [candidate(id: "phone-1", model: "iPhone18,1")])
+        await waitUntil { controller.candidates.count == 1 }
+
+        controller.refresh()
+        await waitUntil { await reader.discoveryCount == 2 }
+        XCTAssertEqual(
+            controller.candidates.count, 1,
+            "A periodic cycle keeps the last answer on screen until the new one lands"
+        )
+        await reader.completeDiscovery(1, with: [candidate(id: "phone-1", model: "iPhone18,1")])
+        await waitUntil { !controller.isDiscovering }
+        XCTAssertEqual(controller.candidates.count, 1)
+        controller.stop()
+        await reader.finishAll()
+    }
+
     func testForegroundClaimRequiresEnabledMasterAndNeverReadsBattery() async {
         let reader = ControlledMobileBatteryReader()
         let controller = AppleDeviceDiscoveryController(reader: reader)
@@ -102,7 +126,9 @@ final class AppleDeviceDiscoveryControllerTests: XCTestCase {
         controller.refresh()
 
         XCTAssertGreaterThan(controller.discoveryGeneration, firstGeneration)
-        XCTAssertTrue(controller.candidates.isEmpty)
+        // The rows stay up until the new cycle lands: emptying them here made
+        // the Apple-device list flash on every periodic cycle.
+        XCTAssertEqual(controller.candidates.count, 1)
         controller.setEnabled(false)
         controller.stop()
         await reader.finishAll()
```

---

### Incident Patch 2: `4fe39649` (2026-12-02)
**Commit Message**: fix(bluetooth): publish the report and the accessory levels as one map

A level read published the report first and let the accessory power source add
the levels it carries a few milliseconds later. For a device the report cannot
describe (the mouse whose 45% only the accessory source knows) that took the
level off its row and put it back — a flash at panel-open speed, and one that
also fed the battery-first row ranking.

The read now asks the second source first and publishes once: the merged map when
it answers, the report alone when it does not. A 250 ms deadline keeps a stuck
accessory read from holding the list back, a superseded read drops its pending
merge, and a failed report still publishes its failure line.

**File**: `Sources/StatusTrioCore/Monitoring/BluetoothDeviceController.swift` (modified, +95/-57)
```diff
@@ -312,6 +312,7 @@ final class CoreBluetoothStateMonitor: NSObject, @preconcurrency CBCentralManage
 }
 
 
+
 @MainActor
 final class BluetoothDeviceController: ObservableObject {
     @Published private(set) var devices: [BluetoothDevice] = []
@@ -398,6 +399,12 @@ final class BluetoothDeviceController: ObservableObject {
     /// described. A demand inside the throttle window is skipped only while both
     /// still match what is on screen: a device that joined or left is something
     /// that read cannot vouch for.
+    /// Identifies the accessory merge in flight so its answer, its deadline, and
+    /// a newer read cannot publish each other's maps.
+    private var accessoryMergeID: UInt64 = 0
+    /// How long a level read waits for the second source before publishing what
+    /// the report carries on its own.
+    private let accessoryMergeDeadline: Duration
     private var lastBatteryReadCompletedAt: Date?
     private var lastBatteryReadConnectedAddresses: Set<String> = []
     /// Whether that read ran with the summary surface on screen. The summary is
@@ -634,6 +641,7 @@ final class BluetoothDeviceController: ObservableObject {
         nearbyBatteryScanner: (any BluetoothLEBatteryScanning)? = nil,
         batteryLevelCacheLifetime: TimeInterval = BluetoothDeviceController.defaultBatteryLevelCacheLifetime,
         batteryReadThrottle: TimeInterval = BluetoothDeviceController.defaultBatteryReadThrottle,
+        accessoryMergeDeadline: Duration = .milliseconds(250),
         now: @escaping @Sendable () -> Date = Date.init,
     ) {
         self.worker = worker
@@ -648,6 +656,7 @@ final class BluetoothDeviceController: ObservableObject {
         self.safetyNetSleep = safetyNetSleep
         self.batteryLevelCacheLifetime = batteryLevelCacheLifetime
         self.batteryReadThrottle = batteryReadThrottle
+        self.accessoryMergeDeadline = accessoryMergeDeadline
         self.now = now
         // The default bag reaches the same centers the controller was given, so
         // an injected `NotificationCenter` keeps driving the controller.
@@ -1414,28 +1423,32 @@ final class BluetoothDeviceController: ObservableObject {
                 // state from a report that carries no level for any device: the
                 // panel reports it once instead of staying silent.
                 let connectedLevels = levels.map { self.connectedBatteryLevels($0) }
-                let failed = levels == nil
-                if self.batteryLevelsReadFailed != failed {
-                    self.batteryLevelsReadFailed = failed
-                }
-                let published = connectedLevels ?? [:]
-                if self.batteryLevels != published {
-                    self.batteryLevels = published
-                }
-                self.batteryLevelsUpdatedAt = failed ? nil : self.now()
-                self.hasCompletedBatteryRead = true
-                if levels == nil {
-                    // A failed read proves the cache is not what the system
-                    // currently reports, so it must not be drawn on the next open.
-                    self.invalidateBatteryLevelCache()
+                // Publish once. The report lands in two parts for the devices
+                // it cannot describe — the primary levels, then the accessory
+                // power source's — and publishing the first part alone took a
+                // level off a row for a few frames before the second part put it
+                // back. The second source is asked first instead, with a short
+                // deadline so a source that never answers cannot hold the list
+                // back.
+                let needsAccessory = self.accessoryBatteryReader != nil
+                    && BluetoothBatteryLevelFallback.isNeeded(
+                        levels: connectedLevels,
+                        devices: self.devices,
+                        needsChargingState: self.hasBluetoothSummarySurface
+                    )
+                if needsAccessory {
+                    self.startAccessoryMerge(
+                        request: request,
+                        primary: connectedLevels,
+                        readFailed: levels == nil
+                    )
                 } else {
-                    self.recordBatteryLevelCache(connectedLevels)
-                    self.recordBatteryReadCompletion()
+                    self.publishBatteryRead(
+                        connectedLevels,
+                        readFailed: levels == nil,
+                        observedAt: self.now()
+                    )
                 }
-                // The primary source is published first and on its own. The
-                // second source is an addition to it, never a precondition for
-                // it, so a read that never answers cannot hold the list back.
-                self.readAccessoryLevelsIfNeeded(request: request, levels: connectedLevels)
             }
         }
   
```

**File**: `docs/bluetooth-status.md` (modified, +15/-0)
```diff
@@ -277,6 +277,21 @@ report keeps its line under the list unless the second source actually supplied
 level, so a report that failed outright is never quietly replaced by a partial
 answer.
 
+### The report and the second source are published together
+
+A level read used to publish the report first and let the second source add what
+it carried a few milliseconds later. For a device the report cannot describe — the
+mouse whose reading only the accessory source has — that briefly took the level
+off a row and put it back: at panel-open speed it read as a flash, and the
+battery-first row ranking moved the row with it. The read now asks the second
+source first and publishes one map when it answers.
+
+The wait is bounded (`BluetoothDeviceController`'s 250 ms accessory-merge
+deadline): a second source that never answers publishes the report on its own, so
+a stuck accessory read still cannot hold the list back. A read that is superseded
+by a newer one drops its pending merge, and a failed report still publishes its
+failure line.
+
 ## Levels refresh on the system's own notifications
 
 Every monitored connection event advances the connection generation before
```

---

### Incident Patch 3: `4d7f3d30` (2026-12-02)
**Commit Message**: fix(bluetooth): keep the last rows and levels through a close and a connection event

Reopening the panel blanked the battery rows until a fresh read landed. The log
showed why: the connection notification that registering fires advanced the
event handler straight after the open, and that handler cleared the levels, while
the store's demand reconcile ran a release right after the claim and cleared the
rows again.

- A released claim, a stopped monitoring session, and a connection event no
  longer take the reading off screen. They stop and invalidate the read (the gate
  still drops a completion from the previous snapshot) but keep what is drawn:
  the reopened panel would redraw exactly that. The rows are kept the same way,
  so nothing is dropped only to be rebuilt from the cache.
- What a surface may draw is now aged at draw time
  (`displayableBatteryLevels`, thirty minutes) instead of by clearing the stored
  map. A failed read still withdraws it.
- Turning "show battery levels" off is a display policy: the view passes an empty
  map and stops claiming, while the reading stays for the next time it is on.
- Docs and the tests that pinned the old clear-on-claim rule follow the n

**File**: `Sources/StatusTrioCore/Monitoring/BluetoothDeviceController.swift` (modified, +31/-9)
```diff
@@ -368,7 +368,6 @@ final class BluetoothDeviceController: ObservableObject {
     /// draws its cached device rows with this, so a row and its level arrive in
     /// the same paint instead of the level trailing the row by a frame or a read.
     var displayableBatteryLevels: [String: BluetoothBatteryLevel] {
-        guard batteryLevels.isEmpty else { return batteryLevels }
         guard !batteryLevelsReadFailed else { return [:] }
         switch availability {
         case .idle, .initializing, .available:
@@ -377,6 +376,12 @@ final class BluetoothDeviceController: ObservableObject {
              .poweredOff, .unavailable, .failed:
             return [:]
         }
+        if !batteryLevels.isEmpty {
+            // The published map outlives the claim that read it, so it is aged
+            // against the same window as the remembered one.
+            guard let observedAt = batteryLevelsUpdatedAt,
+                  now().timeIntervalSince(observedAt) <= batteryLevelCacheLifetime else { return [:] }
+        }
         guard let readAt = cachedBatteryLevelsReadAt,
               now().timeIntervalSince(readAt) <= batteryLevelCacheLifetime else { return [:] }
         let connected = connectedAddressesForRead
@@ -865,11 +870,16 @@ final class BluetoothDeviceController: ObservableObject {
         }
         invalidateDeviceRead()
         stopNearbyBatteryScanner(clearResults: true)
-        clearBatteryLevels()
+        // The level stays: it is the same in-memory reading the reopened panel
+        // would draw a moment later, and blanking here is what made every
+        // reopen wait for a fresh read. `displayableBatteryLevels` ages it.
+        invalidateBatteryReadKeepingLevels()
         clearDeviceActions()
-        devices = []
-        hasLoadedDevices = false
-        batteryLevelsReadFailed = false
+        // The rows stay too. They are the same in-memory list the reopened panel
+        // would draw, and dropping them only to redraw an identical list from the
+        // cache is what made the section flash on every reopen. The next read
+        // replaces them only if it differs, and a radio that went away still
+        // clears them below (`receiveSystemState`).
         nearbyBLEDiscoveryRequests.removeAll()
         visibleNearbyBLERequests.removeAll()
         nearbyBatteryCacheExpirationTask?.cancel()
@@ -1261,8 +1271,11 @@ final class BluetoothDeviceController: ObservableObject {
             return
         }
         batteryLevelsEnabled = enabled
-        // Levels read for a released claim must not outlive it.
-        clearBatteryLevels()
+        // The last level stays on screen through a released claim. It is the same
+        // in-memory reading the panel is about to redraw, and blanking it here is
+        // what made every reopen wait for a fresh read. `displayableBatteryLevels`
+        // ages it; a device that left is pruned by the next device list.
+        invalidateBatteryReadKeepingLevels()
         // The registration follows the claim: it is only worth holding while a
         // surface is actually showing levels.
         updateAccessoryBatteryEvents()
@@ -1510,6 +1523,16 @@ final class BluetoothDeviceController: ObservableObject {
         }
     }
 
+    /// Advances the read gate so a completion from the previous snapshot cannot
+    /// publish, without taking the level off screen. A connection change is the
+    /// system's cue to re-read, not a reason to blank the rows while it does:
+    /// the fresh device list decides which levels still apply, and a device that
+    /// really left is pruned by the connected filter on the way through.
+    private func invalidateBatteryReadKeepingLevels() {
+        _ = batteryRequestGate.advance()
+        if batteryLevelsReadFailed { batteryLevelsReadFailed = false }
+    }
+
     private func clearBatteryLevels() {
         let stack = Thread.callStackSymbols.prefix(4).joined(separator: " | ")
         BluetoothBatteryRepaintDiagnostics.log("clear published=\(batteryLevels.count) cache=\(cachedBatteryLevels.count) stack=\(stack)")
@@ -2200,8 +2223,7 @@ final class BluetoothDeviceController: ObservableObject {
         // a second event in one burst must still clear, and a warm claim must not
         // restart a read against the pre-change device list.
         connectionGeneration &+= 1
-        clearBatteryLevels()
-        invalidateBatteryLevelCache()
+        invalidateBatteryReadKeepingLevels()
         // The system just said the device set changed; the read that follows the
         // debounce is not a redundant reopen, so the throttle window is not its to obey.
         forcesNextBatteryRead = true
```

**File**: `Sources/StatusTrioCore/UI/BluetoothStatusView.swift` (modified, +13/-2)
```diff
@@ -311,7 +311,7 @@ struct BluetoothStatusView: View {
                 } else {
                     BluetoothDeviceList(
                         devices: displayedDevices,
-                        batteryLevels: controller.displayableBatteryLevels.merging(appleProjection.batteryLevels, uniquingKeysWith: { _, apple in apple }),
+                        batteryLevels: rowBatteryLevels,
                         nearbyReadingsByID: Dictionary(controller.nearbyBatteryDevices.map { ($0.id, $0) }, uniquingKeysWith: { old, new in
                             new.lastUpdated >= old.lastUpdated ? new : old
                         }),
@@ -610,11 +610,22 @@ struct BluetoothStatusView: View {
         return "\(showsBatteryLevels)-\(controller.hasLoadedDevices)-\(controller.availability)-\(names)"
     }
 
+    /// The levels the rows draw. The setting is a display policy, not a data
+    /// policy: the controller keeps the last reading in memory so a reopen does
+    /// not wait on a read, and switching it off empties the rows here.
+    private var rowBatteryLevels: [String: BluetoothBatteryLevel] {
+        guard showsBatteryLevels else { return [:] }
+        return controller.displayableBatteryLevels.merging(
+            appleProjection.batteryLevels,
+            uniquingKeysWith: { _, apple in apple }
+        )
+    }
+
     private var summaryPresentation: BluetoothSummary {
         BluetoothSummary.presentation(
             availability: effectiveAvailability,
             devices: displayedDevices,
-            batteryLevels: controller.displayableBatteryLevels
+            batteryLevels: rowBatteryLevels
         )
     }
 
```

**File**: `Tests/StatusTrioCoreTests/BluetoothBatteryControllerTests.swift` (modified, +27/-26)
```diff
@@ -36,7 +36,9 @@ struct BluetoothBatteryControllerTests {
         #expect(batteryReader.readCount == 1)
 
         controller.releaseBatteryLevels("test")
-        #expect(controller.batteryLevels.isEmpty)
+        // The assertion that mattered is that the read stops; the level it
+        // already published stays on screen and ages out on its own.
+        #expect(controller.batteryLevels.count == 1)
         #expect(batteryReader.readCount == 1)
 
         controller.deactivate()
@@ -132,7 +134,9 @@ struct BluetoothBatteryControllerTests {
 
         controller.releaseBatteryLevels("test")
 
-        #expect(controller.batteryLevels.isEmpty)
+        // The claim release stops the read; the level it published stays for the
+        // next surface that shows the row (the display ages it, not the claim).
+        #expect(controller.batteryLevels.count == 1)
         #expect(batteryReader.readCount == 1)
     }
 
@@ -505,7 +509,7 @@ struct BluetoothBatteryLevelCacheTests {
 
         controller.releaseBatteryLevels("summary")
         controller.releaseTransientState()
-        #expect(controller.batteryLevels.isEmpty)
+        #expect(controller.batteryLevels.count == 1, "The close keeps the level it just drew")
         #expect(controller.cachedBatteryLevels.count == 1)
 
         clock.advance(by: 5 * 60)
@@ -517,12 +521,11 @@ struct BluetoothBatteryLevelCacheTests {
         #expect(batteryReader.readCount == 2)
         #expect(controller.batteryLevelsUpdatedAt != clock.now, "The painted date is the cached read's")
 
-        // The device read landing starts its own level read; let it own the
-        // pending completion before answering, or the answer is superseded.
-        await waitUntil { controller.hasLoadedDevices && controller.devices.count == 1 }
+        // The level is already on screen; the reopen's read only refreshes it.
+        await waitUntil { batteryReader.readCount >= 2 }
         batteryReader.finish(with: makeLevels())
-        await waitUntil { controller.batteryLevelsUpdatedAt == clock.now }
-        #expect(controller.batteryLevels[key]?.right == 80)
+        await waitUntil { controller.batteryLevels[key]?.right == 80 }
+        #expect(controller.hasCompletedBatteryRead)
     }
 
     /// Closing the panel stops monitoring, and the reopened panel's claim arrives
@@ -545,7 +548,7 @@ struct BluetoothBatteryLevelCacheTests {
         controller.releaseBatteryLevels("summary")
         controller.releaseTransientState()
         #expect(controller.cachedBatteryLevels.count == 1)
-        #expect(!controller.batteryLevels.isEmpty == false)
+        #expect(controller.batteryLevels.count == 1, "The close keeps the level it drew")
 
         // The claim arrives first; activation only follows the next device read.
         controller.requestBatteryLevels("summary")
@@ -556,9 +559,9 @@ struct BluetoothBatteryLevelCacheTests {
 
     /// The popover's content view is retained after close, so its disappear hook
     /// can be skipped and the battery claim survives the reopen with another
-    /// activation keeping the controller on. The repaint must not depend on the
-    /// claim count dropping to zero: that path never runs here.
-    @Test func aClaimThatSurvivedTheCloseStillPaintsTheCache() async {
+    /// activation keeping the controller on. A close must not take the level
+    /// off screen in the first place: that leave was the blank on every reopen.
+    @Test func aCloseKeepsTheLevelItJustDrew() async {
         let batteryReader = BlockingBluetoothBatteryReader()
         let clock = BluetoothBatteryTestClock()
         let controller = makeController(
@@ -580,14 +583,15 @@ struct BluetoothBatteryLevelCacheTests {
 
         controller.releaseVisibleSurface(BluetoothDeviceController.bluetoothSummarySurfaceToken)
         controller.releaseTransientState()
-        #expect(controller.batteryLevels.isEmpty)
-        #expect(controller.cachedBatteryLevels.count == 1, "cache kept across the close")
-        #expect(controller.cachedBatteryLevelsReadAt != nil)
+        // The level is not taken off screen by the close: it is the same
+        // in-memory reading the reopened panel would draw a moment later.
+        #expect(controller.batteryLevels[key]?.left == 85, "The close keeps the level it just drew")
+        #expect(controller.cachedBatteryLevels.count == 1)
         #expect(controller.isBatteryLevelsRequested, "The skipped disappear hook left the claim set")
 
         controller.holdVisibleSurface(BluetoothDeviceController.bluetoothSummarySurfaceToken)
         controller.requestBatteryLevels("summary")
-        #expect(controller.batteryLevels[key]?.left == 85, "The reopen paints the last read at once")
+        #expect(controller.batteryLevels[key]?.left == 85, "The reopen has nothing to wait for")
         #expect(controller.hasCompletedBatteryRead)
         controller.deactivate()
         controller.releaseActivation("settings")
@@ -643,9 +647,9 @@ str
```

**File**: `Tests/StatusTrioCoreTests/BluetoothBatteryLevelHandoffTests.swift` (modified, +7/-7)
```diff
@@ -64,9 +64,10 @@ final class BluetoothBatteryLevelHandoffTests: XCTestCase {
 
     /// The setting can change while the summary stays on screen, and then the
     /// row's `onDisappear` never runs. The claim has to be dropped where the
-    /// change arrives: otherwise the read keeps running and the level the user
-    /// just switched off stays on screen until they visit another page and come
-    /// back.
+    /// change arrives: otherwise the read keeps running for a row that is no
+    /// longer showing levels. The reading itself stays in memory — the row hides
+    /// it here (the view's `rowBatteryLevels`), so switching the setting back on
+    /// does not wait for a read.
     func testTurningTheSettingOffReleasesTheSummaryClaimImmediately() async {
         let batteryReader = HandoffBatteryReader()
         let controller = BluetoothDeviceController(
@@ -97,10 +98,9 @@ final class BluetoothBatteryLevelHandoffTests: XCTestCase {
             controller.isBatteryLevelsRequested,
             "the row kept reading after the setting was switched off"
         )
-        XCTAssertTrue(
-            controller.batteryLevels.isEmpty,
-            "levels outlived the claim that asked for them"
-        )
+        // Withdrawn from the row rather than from memory: the view returns an
+        // empty map when the setting is off, and the next open is instant.
+        XCTAssertEqual(controller.batteryLevels.count, 1)
 
         // Back on: the row claims again, so the level returns without a detour
         // through the detail page.
```

**File**: `Tests/StatusTrioCoreTests/BluetoothConnectionEventTests.swift` (modified, +7/-4)
```diff
@@ -54,7 +54,9 @@ final class BluetoothConnectionEventTests: XCTestCase {
         rig.events.emit()
         let received = await rig.sleeper.waitForCallCount(1, timeout: .seconds(2))
         XCTAssertTrue(received)
-        XCTAssertTrue(rig.controller.batteryLevels.isEmpty)
+        // The event re-reads; it no longer blanks the row it already drew. Only
+        // the read gate is invalidated, so a late completion cannot publish.
+        XCTAssertFalse(rig.controller.batteryLevels.isEmpty)
         let reads = rig.battery.readCount
         rig.controller.requestBatteryLevels("battery")
         XCTAssertEqual(rig.battery.readCount, reads, "old devices must not warm a new battery read")
@@ -107,9 +109,10 @@ final class BluetoothConnectionEventTests: XCTestCase {
         await waitUntil { !rig.controller.batteryLevels.isEmpty }
 
         rig.events.emit()
-        // Clearing is synchronous in the event handler; the wait only lets the
-        // MainActor task that carries the notification run.
-        await waitUntil { rig.controller.batteryLevels.isEmpty }
+        // The event handler advances the read gate on the MainActor task that
+        // carries the notification; the level it drew stays on screen.
+        await settle()
+        XCTAssertFalse(rig.controller.batteryLevels.isEmpty)
         let reads = rig.battery.readCount
         rig.controller.requestBatteryLevels("battery")
         XCTAssertEqual(rig.battery.readCount, reads, "the second event must invalidate even while a refresh is scheduled")
```

**File**: `Tests/StatusTrioCoreTests/BluetoothDemandLifecycleTests.swift` (modified, +18/-8)
```diff
@@ -390,8 +390,10 @@ final class BluetoothDemandLifecycleTests: XCTestCase {
         let preferencesBefore = serializedPreferences(fixture.suite.defaults)
 
         fixture.settings.setBluetoothNetworkIconDevice(address: nil, symbolName: nil)
-        await waitUntil { fixture.store.bluetoothDevices.devices.isEmpty }
+        await waitUntil { fixture.stateMonitor.stopCount == 1 }
 
+        // The rows are kept for the next open; only the monitoring stops.
+        XCTAssertEqual(fixture.store.bluetoothDevices.devices.count, 1)
         XCTAssertEqual(fixture.stateMonitor.stopCount, 1)
         XCTAssertEqual(fixture.cache.storedEntryCount, 0)
         XCTAssertTrue(
@@ -408,9 +410,9 @@ final class BluetoothDemandLifecycleTests: XCTestCase {
             )
         ]))
         await settle()
-        XCTAssertTrue(
-            fixture.store.bluetoothDevices.devices.isEmpty,
-            "a completion from the released read must not repopulate cleared state"
+        XCTAssertFalse(
+            fixture.store.bluetoothDevices.devices.contains { $0.id == "STALE" },
+            "a completion from the released read must not repopulate state"
         )
         fixture.store.stop()
     }
@@ -434,14 +436,19 @@ final class BluetoothDemandLifecycleTests: XCTestCase {
         XCTAssertEqual(fixture.store.bluetoothDevices.cachedDevices, [device])
 
         fixture.store.setPopoverVisible(false)
-        await waitUntil { fixture.store.bluetoothDevices.devices.isEmpty }
+        await waitUntil { fixture.stateMonitor.stopCount == 1 }
 
         XCTAssertEqual(
             fixture.store.bluetoothDevices.cachedDevices,
             [device],
             "The last read stays in memory so a reopen can draw its rows immediately"
         )
-        XCTAssertFalse(fixture.store.bluetoothDevices.hasLoadedDevices)
+        XCTAssertEqual(
+            fixture.store.bluetoothDevices.devices,
+            [device],
+            "and the rows themselves stay on screen instead of being dropped and redrawn"
+        )
+        XCTAssertTrue(fixture.store.bluetoothDevices.hasLoadedDevices)
         fixture.store.stop()
     }
 
@@ -572,8 +579,11 @@ final class BluetoothDemandLifecycleTests: XCTestCase {
         XCTAssertEqual(fixture.store.bluetoothDevices.devices.count, 1)
 
         fixture.store.setIconBluetoothDemand(false)
-        await waitUntil { fixture.store.bluetoothDevices.devices.isEmpty }
-        XCTAssertEqual(fixture.store.bluetoothDevices.availability, .idle)
+        await waitUntil { fixture.store.bluetoothDevices.availability == .idle }
+        XCTAssertEqual(
+            fixture.store.bluetoothDevices.devices.count, 1,
+            "The rows stay for the next open; only the demand stops"
+        )
         fixture.store.stop()
     }
 
```

**File**: `docs/bluetooth-status.md` (modified, +40/-30)
```diff
@@ -279,15 +279,21 @@ answer.
 
 ## Levels refresh on the system's own notifications
 
-Every monitored connection event immediately clears battery levels and advances
-the connection generation, before checking the debounce latch. A device read
-captures this generation when it starts; battery reads, including repeated warm
-claims, resume only after a device snapshot from the current generation arrives.
-An older profiler completion can settle the existing read latch but cannot
-restore battery reads. Bursts still share the existing debounced device refresh;
-no additional polling or concurrent profiler process is introduced. Because a
-connection notification carries no address, other devices can briefly lose their
-battery display while the fresh snapshot is pending.
+Every monitored connection event advances the connection generation before
+checking the debounce latch, and invalidates the battery read gate so a late
+completion from the pre-change snapshot cannot publish. It does not take the
+existing levels off screen: the levels that were drawn stay drawn while the fresh
+snapshot and report land, and a device that really left is pruned by the
+connected filter on the way through. Blanking first was what made every reopen
+wait for a read, because registering the connection notification fires one of
+these events on the way in.
+
+A device read captures the generation when it starts; battery reads, including
+repeated warm claims, resume only after a device snapshot from the current
+generation arrives. An older profiler completion can settle the existing read
+latch but cannot restore battery reads. Bursts still share the existing debounced
+device refresh; no additional polling or concurrent profiler process is
+introduced.
 
 The safety-net poll stays, and is still deliberately slow, but a level that changes
 is now re-read within a few seconds. While a surface is showing levels the
@@ -318,27 +324,31 @@ wait for one) does observe them, so only a real accessory event exercises this p
 ## A reopened panel paints the last read
 
 Reading levels means running `system_profiler`, which takes a second or two. The
-device rows already stand in their last read while that read runs; the levels do
-the same. The controller keeps the last completed level map in memory only, and
-publishing it is still bound to the claim: releasing the claim clears what the
-rows show. A reopened panel therefore paints the remembered levels at once and
-starts the fresh read behind them.
-
-The memory is bounded by half an hour (`BluetoothDeviceController
-.defaultBatteryLevelCacheLifetime`). Past it the row waits for the fresh read
-rather than present a level from another state of use as current. Only what
-actually contradicts the reading drops it: a connect/disconnect notification or a
-level read that failed. A radio state report does not — reopening the panel
-resolves through `.initializing` on every activation, and discarding a good level
-there was what blanked the first second of every reopen. The restore refuses to
-paint while the radio is known unreachable, so keeping the level is safe. The
-restored map is filtered by the connected rows before it is published, so a
-device that left while the panel was closed never gets its old level painted
-back.
-
-Clearing the published levels when the claim is released is what keeps the
-half-hour window from showing up anywhere except the moment after a reopen. There
-is no background refresh: while no surface claims levels, nothing reads them.
+device rows and their levels both stay in memory across a close, so a reopened
+panel draws the section it drew a moment ago and starts the fresh read behind it.
+Nothing is cleared when the claim is released or the monitoring stops: the same
+reading is what the reopened panel would draw anyway, and clearing it was the
+blank on every reopen. The claim still decides whether a read runs; it no longer
+decides whether the last reading may be shown.
+
+What a surface may draw is bounded by half an hour
+(`BluetoothDeviceController.defaultBatteryLevelCacheLifetime`): past it
+`displayableBatteryLevels` returns nothing and the row waits for the fresh read
+rather than present a level from another state of use as current. The bound is
+applied at draw time, not by clearing the stored reading.
+
+Only a level read that failed withdraws what is drawn: the report could not be
+read, which is a different statement from "this device has no level". A radio
+state report does not — reopening the panel resolves through `.initializing` on
+every activation. The draw refuses while the radio is known unreachable, so
+keeping the level is safe. Levels are filtered by the connected rows before they
+are drawn, so a device that left while the panel closed never shows its old
+level. Turning the level setting off is a display policy: the row is passed an
+empty map and stops claiming the read, while the reading stays in memory for the
+next time it 
```

#### Recent Merged Pull Requests:
- **PR #407** (closed): feat(airpods): redesign listening controls as tracks and harden spatial confirmation (@KryptonGao)
- **PR #399** (2026-11-26): fix(settings): 补齐 CoreSettingsProvider 映射并加固开发 Profile (@lingyired)
- **PR #394** (2026-11-25): feat(settings): 设置语义基础设施（Settings Semantic Infrastructure） (@lingyired)
- **PR #386** (2026-11-24): feat: add memory pressure to the bottom indicator / 底部指示器新增内存压力 (@kongyuna)
- **PR #382** (2026-11-24): 精简设置文案并修复音频、强退和发布验证 (@lingyired)
- **PR #373** (2026-11-22): fix(release): verify the public appcast through the GitHub API first (@lingyired)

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

## X. render): publish only when a periodic reading changed

**RULE**:
When implementing operations in `.agents/rules/performance.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lingyired/status-trio. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a6ff34bb`: render): publish only when a periodic reading changed. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.agents/rules/performance.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:

## Publish only on change

An `@Published` write notifies every observer even when the value is identical, so
an unconditional assignment in a poller re-renders the menu bar icon, the panel,
or a settings page once per tick for no change. Every periodic reader must
compare before it writes:

```swift
let next = panelState(from: snapshot)
if battery != next { battery = next }
```

- Build the value into a local `next` first, then publish it only when `!=`
  says so. Do this for scalars, lists, level maps and summary structs alike.
- The dedupe belongs at the publisher, not at each subscriber: a guard in
  `SystemStatusStore.publish(_:)` or a panel `publish…` helper covers every view.
- A periodic round must not empty a surface as a "loading" state. Keep the last
  answer on screen and replace it whole when the new one lands; clearing first
  is what makes a list flash once per cycle
  (`AppleDeviceDiscoveryController.startDiscovery`).
- Values whose meaning is a timestamp (`batteryLevelsUpdatedAt`,
  `nextRefreshAt`) may still publish when re-confirmed. The rule is about values
  a view renders.
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a6ff34bb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
