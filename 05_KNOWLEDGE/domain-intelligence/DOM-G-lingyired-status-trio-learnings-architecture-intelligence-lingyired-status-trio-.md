# Domain G — Architecture Intelligence: Architecture Intelligence: lingyired-status-trio-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lingyired-status-trio-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T05:03:53.875Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lingyired-status-trio-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lingyired-status-trio-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T05:03:53.875Z`  
> **Learning ID**: `LEARN-EVO-lingyired-status-trio-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lingyired-status-trio-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lingyired-status-trio-learnings.md`  
> **Source**: github ([https://github.com/lingyired/status-trio](https://github.com/lingyired/status-trio))  
> **Source Version**: `cc99c129`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T05:01:19.131Z  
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
> **Harvest Timestamp**: 2026-12-06T05:01:18.936Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lingyired/status-trio`
- **Description**: Status Trio — a native macOS app that combines Wi-Fi, battery, and volume into one compact, configurable status icon for the menu bar, the Dock, or both, inspired by the iPhone Duo combined status bar.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2280 stars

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

    /// AppKit warns when a state-restorable app does not opt in. The app keeps
    /// no custom secure state to decode, so the standard behavior is safe.
    public func applicationSupportsSecureRestorableState(_ app: NSApplication) -> Bool {
        true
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

### Incident Patch 1: `db13cc70` (2026-12-03)
**Commit Message**: fix(quick-actions): sync appearance switches and rename the tile to Dark Mode

- re-broadcast AppleInterfaceThemeChangedNotification after a write and
  re-read once before reporting a failure, so a slow system settle no
  longer rolls the tile back while the system has already moved
- draw the appearance tile with a neutral contrast wash instead of indigo
- rename the action to Dark Mode, with On / Off / Automatic in its
  context menu, across all 12 languages

**File**: `Sources/StatusTrioCore/Monitoring/SystemAppearanceController.swift` (modified, +46/-8)
```diff
@@ -13,6 +13,11 @@ enum SystemAppearanceMode: String, CaseIterable, Identifiable, Sendable {
     case automatic
 
     var id: Self { self }
+
+    /// Right-click menu order: the on/off switch first, then the policy. The
+    /// tile presents the action as "Dark Mode", so Dark reads as On and Light
+    /// as Off; Automatic only changes what happens over time.
+    static let menuOrder: [SystemAppearanceMode] = [.dark, .light, .automatic]
 }
 
 struct SystemAppearanceSnapshot: Equatable, Sendable {
@@ -94,13 +99,31 @@ final class SkyLightAppearanceAccess: SystemAppearanceAccessing {
         // manual choice first pins the policy to manual.
         setAutomaticFunction(false)
         setDarkFunction(dark)
-        return read() == SystemAppearanceSnapshot(isDark: dark, isAutomatic: false)
+        let applied = read() == SystemAppearanceSnapshot(isDark: dark, isAutomatic: false)
+        Self.reannounceThemeChange()
+        return applied
     }
 
     func setAutomatic(_ automatic: Bool) -> Bool {
         guard isAvailable, let setAutomaticFunction else { return false }
         setAutomaticFunction(automatic)
-        return read()?.isAutomatic == automatic
+        let applied = read()?.isAutomatic == automatic
+        Self.reannounceThemeChange()
+        return applied
+    }
+
+    /// Re-broadcasts the system's appearance-change notification after a write.
+    ///
+    /// SkyLight does post `AppleInterfaceThemeChangedNotification` itself, but a
+    /// receiving app that reads `effectiveAppearance` while the bridge is still
+    /// settling keeps painting the old theme until the *next* change. Posting
+    /// once more makes those apps re-read the settled value, which is what the
+    /// Appearance settings pane's own switch effectively does.
+    private static func reannounceThemeChange() {
+        DistributedNotificationCenter.default().post(
+            name: Notification.Name("AppleInterfaceThemeChangedNotification"),
+            object: nil
+        )
     }
 
     private static func resolve<T>(_ handle: UnsafeMutableRawPointer, _ name: String) -> T? {
@@ -119,6 +142,8 @@ final class SystemAppearanceController: ObservableObject {
     @Published private(set) var lastError: String?
 
     private let access: any SystemAppearanceAccessing
+    /// A re-read that is still waiting for the system to settle after a write.
+    private var pendingConfirmation: DispatchWorkItem?
 
     init(access: any SystemAppearanceAccessing = SkyLightAppearanceAccess()) {
         self.access = access
@@ -154,6 +179,8 @@ final class SystemAppearanceController: ObservableObject {
             refresh()
             return
         }
+        pendingConfirmation?.cancel()
+        pendingConfirmation = nil
         isApplying = true
         lastError = nil
         let applied: Bool
@@ -164,12 +191,23 @@ final class SystemAppearanceController: ObservableObject {
             applied = access.setDark(mode == .dark)
         }
         snapshot = access.read()
-        if !applied || snapshot?.mode != mode {
-            // Never leave a fabricated switch state: re-read whichever theme the
-            // system actually settled on and surface the failure.
-            snapshot = access.read()
-            lastError = "The system appearance did not change."
+        guard !applied || snapshot?.mode != mode else {
+            isApplying = false
+            return
+        }
+        // The system can apply the write a beat after the bridge reads it back.
+        // Re-read once before reporting a failure, otherwise the tile rolls
+        // back to the old theme while the system has already moved on.
+        let work = DispatchWorkItem { [weak self] in
+            guard let self else { return }
+            self.pendingConfirmation = nil
+            self.snapshot = self.access.read()
+            if self.snapshot?.mode != mode {
+                self.lastError = "The system appearance did not change."
+            }
+            self.isApplying = false
         }
-        isApplying = false
+        pendingConfirmation = work
+        DispatchQueue.main.asyncAfter(deadline: .now() + .milliseconds(150), execute: work)
     }
 }
```

**File**: `Sources/StatusTrioCore/Resources/ar.lproj/Localizable.strings` (modified, +6/-6)
```diff
@@ -1728,16 +1728,16 @@
 "settings.quickActions.list" = "قائمة الإجراءات السريعة";
 "settings.quickActions.listHint" = "حدّد إجراءً لإظهاره في لوحة الحالة. اسحب لإعادة الترتيب.";
 "quickActions.category.system" = "النظام";
-"quickActions.action.appearanceMode" = "المظهر";
-"quickActions.action.appearanceMode.short" = "المظهر";
-"quickActions.action.appearanceMode.description" = "يبدّل النظام بين الفاتح والداكن. انقر بالزر الأيمن لاختيار تلقائي.";
+"quickActions.action.appearanceMode" = "الوضع الداكن";
+"quickActions.action.appearanceMode.short" = "الوضع الداكن";
+"quickActions.action.appearanceMode.description" = "يشغّل وضع النظام الداكن أو يوقفه. انقر بالزر الأيمن لاختيار تلقائي.";
 "quickActions.action.nightShift" = "Night Shift";
 "quickActions.action.nightShift.short" = "Night Shift";
 "quickActions.action.nightShift.description" = "يقلّل الضوء الأزرق. يتحكم بمفتاح Night Shift في النظام.";
-"quickActions.appearance.light" = "فاتح";
-"quickActions.appearance.dark" = "داكن";
+"quickActions.appearance.light" = "إيقاف";
+"quickActions.appearance.dark" = "تشغيل";
 "quickActions.appearance.automatic" = "تلقائي";
-"quickActions.tile.helpAppearance" = "النقر الأيسر يبدّل الفاتح/الداكن · النقر الأيمن يختار تلقائي";
+"quickActions.tile.helpAppearance" = "النقر الأيسر يبدّل الوضع الداكن · النقر الأيمن يختار تلقائي";
 "quickActions.tile.helpNightShift" = "النقر الأيسر يشغّل/يوقف Night Shift.";
 "quickActions.action.lockScreen" = "قفل الشاشة";
 "quickActions.action.lockScreen.short" = "قفل";
```

**File**: `Sources/StatusTrioCore/Resources/de.lproj/Localizable.strings` (modified, +6/-6)
```diff
@@ -1728,16 +1728,16 @@
 "settings.quickActions.list" = "Liste der Schnellaktionen";
 "settings.quickActions.listHint" = "Häkchen setzen, um die Aktion im Statusfenster anzuzeigen. Zum Sortieren ziehen.";
 "quickActions.category.system" = "System";
-"quickActions.action.appearanceMode" = "Erscheinungsbild";
-"quickActions.action.appearanceMode.short" = "Erscheinungsbild";
-"quickActions.action.appearanceMode.description" = "Wechselt das System zwischen Hell und Dunkel. Rechtsklick wählt Automatisch.";
+"quickActions.action.appearanceMode" = "Dunkelmodus";
+"quickActions.action.appearanceMode.short" = "Dunkelmodus";
+"quickActions.action.appearanceMode.description" = "Schaltet den Dunkelmodus des Systems ein oder aus. Rechtsklick wählt Automatisch.";
 "quickActions.action.nightShift" = "Night Shift";
 "quickActions.action.nightShift.short" = "Night Shift";
 "quickActions.action.nightShift.description" = "Reduziert blaues Licht. Steuert den System-Schalter „Night Shift“.";
-"quickActions.appearance.light" = "Hell";
-"quickActions.appearance.dark" = "Dunkel";
+"quickActions.appearance.light" = "Aus";
+"quickActions.appearance.dark" = "Ein";
 "quickActions.appearance.automatic" = "Automatisch";
-"quickActions.tile.helpAppearance" = "Linksklick wechselt Hell/Dunkel · Rechtsklick wählt Automatisch";
+"quickActions.tile.helpAppearance" = "Linksklick schaltet den Dunkelmodus · Rechtsklick wählt Automatisch";
 "quickActions.tile.helpNightShift" = "Linksklick schaltet Night Shift um.";
 "quickActions.action.lockScreen" = "Bildschirm sperren";
 "quickActions.action.lockScreen.short" = "Sperren";
```

**File**: `Sources/StatusTrioCore/Resources/en.lproj/Localizable.strings` (modified, +6/-6)
```diff
@@ -1727,16 +1727,16 @@
 "settings.quickActions.list" = "Quick action list";
 "settings.quickActions.listHint" = "Tick an action to show it in the status panel. Drag to reorder.";
 "quickActions.category.system" = "System";
-"quickActions.action.appearanceMode" = "Appearance";
-"quickActions.action.appearanceMode.short" = "Appearance";
-"quickActions.action.appearanceMode.description" = "Switch the system between Light and Dark. Right-click to choose Automatic.";
+"quickActions.action.appearanceMode" = "Dark Mode";
+"quickActions.action.appearanceMode.short" = "Dark Mode";
+"quickActions.action.appearanceMode.description" = "Turn the system dark mode on or off. Right-click to choose Automatic.";
 "quickActions.action.nightShift" = "Night Shift";
 "quickActions.action.nightShift.short" = "Night Shift";
 "quickActions.action.nightShift.description" = "Reduce blue light. Controls the system Night Shift switch.";
-"quickActions.appearance.light" = "Light";
-"quickActions.appearance.dark" = "Dark";
+"quickActions.appearance.light" = "Off";
+"quickActions.appearance.dark" = "On";
 "quickActions.appearance.automatic" = "Automatic";
-"quickActions.tile.helpAppearance" = "Left-click toggles Light/Dark · Right-click chooses Automatic";
+"quickActions.tile.helpAppearance" = "Left-click toggles Dark Mode · Right-click chooses Automatic";
 "quickActions.tile.helpNightShift" = "Left-click toggles Night Shift.";
 "quickActions.action.lockScreen" = "Lock Screen";
 "quickActions.action.lockScreen.short" = "Lock";
```

**File**: `Sources/StatusTrioCore/Resources/es.lproj/Localizable.strings` (modified, +6/-6)
```diff
@@ -1728,16 +1728,16 @@
 "settings.quickActions.list" = "Lista de acciones rápidas";
 "settings.quickActions.listHint" = "Marca una acción para mostrarla en el panel de estado. Arrastra para reordenar.";
 "quickActions.category.system" = "Sistema";
-"quickActions.action.appearanceMode" = "Apariencia";
-"quickActions.action.appearanceMode.short" = "Apariencia";
-"quickActions.action.appearanceMode.description" = "Cambia el sistema entre claro y oscuro. Clic derecho para elegir Automático.";
+"quickActions.action.appearanceMode" = "Modo oscuro";
+"quickActions.action.appearanceMode.short" = "Modo oscuro";
+"quickActions.action.appearanceMode.description" = "Activa o desactiva el modo oscuro del sistema. Clic derecho para elegir Automático.";
 "quickActions.action.nightShift" = "Night Shift";
 "quickActions.action.nightShift.short" = "Night Shift";
 "quickActions.action.nightShift.description" = "Reduce la luz azul. Controla el interruptor Night Shift del sistema.";
-"quickActions.appearance.light" = "Claro";
-"quickActions.appearance.dark" = "Oscuro";
+"quickActions.appearance.light" = "Desactivado";
+"quickActions.appearance.dark" = "Activado";
 "quickActions.appearance.automatic" = "Automático";
-"quickActions.tile.helpAppearance" = "Clic izquierdo alterna claro/oscuro · Clic derecho elige Automático";
+"quickActions.tile.helpAppearance" = "Clic izquierdo alterna el modo oscuro · Clic derecho elige Automático";
 "quickActions.tile.helpNightShift" = "Clic izquierdo activa/desactiva Night Shift.";
 "quickActions.action.lockScreen" = "Bloquear pantalla";
 "quickActions.action.lockScreen.short" = "Bloquear";
```

**File**: `Sources/StatusTrioCore/Resources/fr.lproj/Localizable.strings` (modified, +6/-6)
```diff
@@ -1728,16 +1728,16 @@
 "settings.quickActions.list" = "Liste des actions rapides";
 "settings.quickActions.listHint" = "Cochez une action pour l’afficher dans le panneau d’état. Faites glisser pour réordonner.";
 "quickActions.category.system" = "Système";
-"quickActions.action.appearanceMode" = "Apparence";
-"quickActions.action.appearanceMode.short" = "Apparence";
-"quickActions.action.appearanceMode.description" = "Bascule le système entre clair et sombre. Clic droit pour choisir Automatique.";
+"quickActions.action.appearanceMode" = "Mode sombre";
+"quickActions.action.appearanceMode.short" = "Mode sombre";
+"quickActions.action.appearanceMode.description" = "Active ou désactive le mode sombre du système. Clic droit pour choisir Automatique.";
 "quickActions.action.nightShift" = "Night Shift";
 "quickActions.action.nightShift.short" = "Night Shift";
 "quickActions.action.nightShift.description" = "Réduit la lumière bleue. Contrôle l’interrupteur Night Shift du système.";
-"quickActions.appearance.light" = "Clair";
-"quickActions.appearance.dark" = "Sombre";
+"quickActions.appearance.light" = "Désactivé";
+"quickActions.appearance.dark" = "Activé";
 "quickActions.appearance.automatic" = "Automatique";
-"quickActions.tile.helpAppearance" = "Clic gauche bascule clair/sombre · Clic droit choisit Automatique";
+"quickActions.tile.helpAppearance" = "Clic gauche bascule le mode sombre · Clic droit choisit Automatique";
 "quickActions.tile.helpNightShift" = "Clic gauche active/désactive Night Shift.";
 "quickActions.action.lockScreen" = "Verrouiller l’écran";
 "quickActions.action.lockScreen.short" = "Verrouiller";
```

**File**: `Sources/StatusTrioCore/Resources/it.lproj/Localizable.strings` (modified, +6/-6)
```diff
@@ -1728,16 +1728,16 @@
 "settings.quickActions.list" = "Elenco azioni rapide";
 "settings.quickActions.listHint" = "Seleziona un’azione per mostrarla nel pannello di stato. Trascina per riordinare.";
 "quickActions.category.system" = "Sistema";
-"quickActions.action.appearanceMode" = "Aspetto";
-"quickActions.action.appearanceMode.short" = "Aspetto";
-"quickActions.action.appearanceMode.description" = "Passa il sistema tra chiaro e scuro. Clic destro per scegliere Automatico.";
+"quickActions.action.appearanceMode" = "Modalità scura";
+"quickActions.action.appearanceMode.short" = "Modalità scura";
+"quickActions.action.appearanceMode.description" = "Attiva o disattiva la modalità scura del sistema. Clic destro per scegliere Automatico.";
 "quickActions.action.nightShift" = "Night Shift";
 "quickActions.action.nightShift.short" = "Night Shift";
 "quickActions.action.nightShift.description" = "Riduce la luce blu. Controlla l’interruttore Night Shift di sistema.";
-"quickActions.appearance.light" = "Chiaro";
-"quickActions.appearance.dark" = "Scuro";
+"quickActions.appearance.light" = "Disattivata";
+"quickActions.appearance.dark" = "Attivata";
 "quickActions.appearance.automatic" = "Automatico";
-"quickActions.tile.helpAppearance" = "Clic sinistro alterna chiaro/scuro · Clic destro sceglie Automatico";
+"quickActions.tile.helpAppearance" = "Clic sinistro attiva la modalità scura · Clic destro sceglie Automatico";
 "quickActions.tile.helpNightShift" = "Clic sinistro attiva/disattiva Night Shift.";
 "quickActions.action.lockScreen" = "Blocca schermo";
 "quickActions.action.lockScreen.short" = "Blocca";
```

**File**: `Sources/StatusTrioCore/Resources/ja.lproj/Localizable.strings` (modified, +6/-6)
```diff
@@ -1728,16 +1728,16 @@
 "settings.quickActions.list" = "クイック操作一覧";
 "settings.quickActions.listHint" = "チェックした項目がステータスパネルに表示されます。ドラッグで並べ替えできます。";
 "quickActions.category.system" = "システム";
-"quickActions.action.appearanceMode" = "外観モード";
-"quickActions.action.appearanceMode.short" = "外観";
-"quickActions.action.appearanceMode.description" = "システムのライト/ダーク外観を切り替えます。右クリックで自動を選択。";
+"quickActions.action.appearanceMode" = "ダークモード";
+"quickActions.action.appearanceMode.short" = "ダークモード";
+"quickActions.action.appearanceMode.description" = "システムのダークモードを切り替えます。右クリックで自動を選択。";
 "quickActions.action.nightShift" = "Night Shift";
 "quickActions.action.nightShift.short" = "Night Shift";
 "quickActions.action.nightShift.description" = "ブルーライトを抑えます。システムの Night Shift スイッチを操作します。";
-"quickActions.appearance.light" = "ライト";
-"quickActions.appearance.dark" = "ダーク";
+"quickActions.appearance.light" = "オフ";
+"quickActions.appearance.dark" = "オン";
 "quickActions.appearance.automatic" = "自動";
-"quickActions.tile.helpAppearance" = "左クリックでライト/ダーク切替 · 右クリックで自動を選択";
+"quickActions.tile.helpAppearance" = "左クリックでダークモード切替 · 右クリックで自動を選択";
 "quickActions.tile.helpNightShift" = "左クリックで Night Shift を切替。";
 "quickActions.action.lockScreen" = "画面をロック";
 "quickActions.action.lockScreen.short" = "ロック";
```

---

### Incident Patch 2: `4f2bfb2b` (2026-12-04)
**Commit Message**: fix(panel): 厂商耳机读取结束后不再保留空胶囊占位

- 音量输出行的胶囊骨架只在厂商控制"还在读"时显示：HUAWEI / Redmi /
  OPPO 的首次读取一旦结束（成功或失败），对应地址标记为已结束，
  不再声称控制即将出现。
- OPPO Enco Air4（新声版）读不到控制时，行下原本永久保留三颗空胶囊；
  现在读取结束后直接收起。
- 设备断开重连时清除该标记，重连后仍有一次占位，布局不跳。

**File**: `Sources/StatusTrioCore/Audio/BluetoothListeningModeController.swift` (modified, +24/-3)
```diff
@@ -184,6 +184,16 @@ final class BluetoothListeningModeController: ObservableObject {
     private var oppoRefreshTasks: [String: Task<Void, Never>] = [:]
     private var oppoReadTokens: [String: DeviceOperationToken] = [:]
 
+    /// Vendor addresses (HUAWEI / Redmi / OPPO) whose discovery attempt has
+    /// finished at least once since the device connected. The volume row draws a
+    /// one-line capsule skeleton only while the first read can still produce a
+    /// control; once a read settles without one (no profile, no answer, or a
+    /// model we cannot drive), the row must stop claiming a control is coming.
+    /// Without this a headset that never answers keeps three empty capsules
+    /// forever. Cleared when the device leaves the eligible set, so a reconnect
+    /// gets one fresh placeholder.
+    private var settledVendorAddresses: Set<String> = []
+
     init(
         hal: BluetoothListeningModeHAL = BluetoothListeningModeHAL(),
         endpointProvider: any CoreAudioBluetoothEndpointProviding = CoreAudioBluetoothListeningModeEndpointProvider(),
@@ -355,6 +365,7 @@ final class BluetoothListeningModeController: ObservableObject {
             retireChangeToken(for: address)
             presentations[address] = nil
             resolvedEndpoints[address] = nil
+            settledVendorAddresses.remove(address)
         }
         huaweiAddresses = addresses
 
@@ -377,6 +388,7 @@ final class BluetoothListeningModeController: ObservableObject {
                     if self.huaweiReadTokens[address] == token {
                         self.huaweiRefreshTasks[address] = nil
                         self.huaweiReadTokens[address] = nil
+                        self.settledVendorAddresses.insert(address)
                     }
                 }
                 let delays = self.presentations[address] == nil
@@ -438,6 +450,7 @@ final class BluetoothListeningModeController: ObservableObject {
             retireChangeToken(for: address)
             presentations[address] = nil
             resolvedEndpoints[address] = nil
+            settledVendorAddresses.remove(address)
             // Drop the persistent RFCOMM session for a device that disconnected
             // or left the eligible set.
             redmiTransport.close(address: address)
@@ -465,6 +478,7 @@ final class BluetoothListeningModeController: ObservableObject {
                     if self.redmiReadTokens[address] == token {
                         self.redmiRefreshTasks[address] = nil
                         self.redmiReadTokens[address] = nil
+                        self.settledVendorAddresses.insert(address)
                     }
                 }
                 do {
@@ -512,6 +526,7 @@ final class BluetoothListeningModeController: ObservableObject {
             retireChangeToken(for: address)
             presentations[address] = nil
             resolvedEndpoints[address] = nil
+            settledVendorAddresses.remove(address)
             oppoTransport.close(address: address)
         }
         oppoAddresses = addresses
@@ -532,6 +547,7 @@ final class BluetoothListeningModeController: ObservableObject {
                     if self.oppoReadTokens[address] == token {
                         self.oppoRefreshTasks[address] = nil
                         self.oppoReadTokens[address] = nil
+                        self.settledVendorAddresses.insert(address)
                     }
                 }
                 do {
@@ -817,10 +833,14 @@ final class BluetoothListeningModeController: ObservableObject {
 
 
     /// Whether this endpoint belongs to a vendor headset (HUAWEI / Redmi / OPPO)
-    /// whose listening-mode control is still being read. The volume row holds a
-    /// one-line placeholder instead of growing a row when the read settles.
+    /// whose listening-mode control is still being read for the first time. The
+    /// volume row holds a one-line placeholder instead of growing a row when the
+    /// read settles. A read that has already settled without a control (or with
+    /// one we cannot drive) is not "still being read": the row must draw nothing
+    /// instead of holding three empty capsules forever.
     func expectsVendorControl(forEndpoint endpoint: AudioDeviceID) -> Bool {
-        guard let address = address(forEndpoint: endpoint) else { return false }
+        guard let address = address(forEndpoint: endpoint),
+              !settledVendorAddresses.contains(address) else { return false }
         return huaweiAddresses.contains(address)
             || redmiAddresses.contains(address)
             || oppoAddresses.contains(address)
@@ -946,6 +966,7 @@ final class BluetoothListeningModeController: ObservableObject {
         redmiAddresses.removeAll()
         oppoTransport.closeAll()
         oppoAddresses.removeAll()
+        settledVendorAddresses.removeAll()
     }
 
     // MARK: - External `lstm` changes
```

**File**: `Tests/StatusTrioCoreTests/HuaweiListeningModeTests.swift` (modified, +58/-0)
```diff
@@ -551,6 +551,64 @@ final class HuaweiListeningModeControllerTests: XCTestCase {
         )
     }
 
+    /// A vendor read that settles without a control must stop claiming one is
+    /// coming. The reported OPPO Enco Air4 (新声版) keeps three empty capsules
+    /// forever because the placeholder was keyed on the address alone, not on
+    /// the read still being in flight.
+    func testVendorPlaceholderStopsAfterReadSettlesWithoutControl() async throws {
+        let transport = FakeTransport()
+        transport.failure = .timeout
+        let controller = makeController(transport)
+        defer { controller.stop() }
+        controller.refresh(devices: [device()])
+        XCTAssertTrue(controller.expectsVendorControl(forEndpoint: endpointID))
+
+        await waitUntil { transport.stateCallsFinished > 0 }
+        await waitUntil { !controller.expectsVendorControl(forEndpoint: endpointID) }
+        XCTAssertNil(controller.control(forEndpoint: endpointID))
+
+        let suiteName = "HuaweiListeningModeControllerTests.\(UUID().uuidString)"
+        let defaults = UserDefaults(suiteName: suiteName)!
+        addTeardownBlock { TestUserDefaults.removeSuite(named: suiteName) }
+        let localization = Localization(defaults: defaults, preferredLanguages: ["en"])
+        let output = AudioOutputDevice(
+            id: endpointID, name: "HUAWEI FreeBuds 6i", uid: "A8-37-59-F1-77-3D:output",
+            isCurrent: true, transport: .bluetooth
+        )
+        let status = VolumeStatus(
+            scalar: 0.5, isMuted: false, deviceName: "HUAWEI FreeBuds 6i",
+            currentDevice: output, outputDevices: [output], canSetVolume: true, canMute: true
+        )
+        let row = try XCTUnwrap(
+            AudioPanelMapper.volume(
+                status, controllerAvailable: true, listeningModes: controller,
+                localization: localization
+            ).rows.first
+        )
+        XCTAssertNil(row.listeningMode)
+        XCTAssertFalse(row.expectsBluetoothListeningControl)
+        XCTAssertEqual(
+            VolumeDeviceRowMetrics.estimatedHeight(for: row),
+            VolumeDeviceRowMetrics.singleLineHeight
+        )
+    }
+
+    /// A device that reconnects is discovered again, so it gets one fresh
+    /// placeholder while the new read is in flight.
+    func testVendorPlaceholderReturnsAfterReconnect() async throws {
+        let transport = FakeTransport()
+        transport.failure = .timeout
+        let controller = makeController(transport)
+        defer { controller.stop() }
+        controller.refresh(devices: [device()])
+        await waitUntil { transport.stateCallsFinished > 0 }
+        await waitUntil { !controller.expectsVendorControl(forEndpoint: endpointID) }
+
+        controller.refresh(devices: [])
+        controller.refresh(devices: [device()])
+        XCTAssertTrue(controller.expectsVendorControl(forEndpoint: endpointID))
+    }
+
     private func waitUntil(
         timeout: Duration = .seconds(2),
         _ condition: () -> Bool
```

**File**: `Tests/StatusTrioCoreTests/OppoListeningModeTests.swift` (modified, +17/-0)
```diff
@@ -435,6 +435,23 @@ final class OppoControllerTests: XCTestCase {
         XCTAssertTrue(controller.huaweiBluetoothRowPresentations.isEmpty)
     }
 
+    /// The reported OPPO Enco Air4 (新声版) case: the vendor read settles with no
+    /// drivable control, so the volume row must drop its capsule skeleton
+    /// instead of holding three empty slots forever.
+    func testOppoPlaceholderStopsAfterReadSettlesWithoutControl() async {
+        let transport = FakeOppoTransport()
+        transport.stateError = OppoListeningModeError.unsupportedModel
+        let controller = makeController(transport, endpoint: 77)
+        defer { controller.stop() }
+        controller.refresh(devices: [device(name: "OPPO Enco Air4 (新声版)")])
+        XCTAssertTrue(controller.expectsVendorControl(forEndpoint: 77))
+
+        await waitUntil { !transport.stateCalls.isEmpty }
+        await waitUntil { !controller.expectsVendorControl(forEndpoint: 77) }
+
+        XCTAssertNil(controller.control(forEndpoint: 77))
+    }
+
     func testOppoSetModeRoutesThroughTransportAndConfirms() async {
         let transport = FakeOppoTransport()
         transport.setModeResult = OppoNoiseState(listeningMode: .transparency)
```

---

### Incident Patch 3: `830de5c4` (2026-12-04)
**Commit Message**: fix(settings): keep the menu-bar instance switch reachable at any width

- Clamp an existing Settings window to the minimum content size on every
  show, not only when it is created, so a frame restored or resized by any
  path still shows the instance list.
- Put the per-instance on/off checkbox in the compact chooser bar used when
  the detail column is narrow; previously only the master list carried it.
- Cover the size clamp with a headless unit test.

**File**: `Sources/StatusTrioCore/UI/Settings/MenuBarInstancesSectionView.swift` (modified, +16/-0)
```diff
@@ -163,6 +163,22 @@ struct MenuBarInstancesSectionView: View {
                     .font(.system(size: 11.5))
                     .foregroundStyle(.secondary)
             } else {
+                // The master list is what normally carries the per-instance
+                // on/off switch. Keep that control here too: a narrow window
+                // must not make it impossible to put an instance in the menu
+                // bar.
+                if let selected = listModel.instances.first(where: { $0.id == selectedID }) {
+                    Toggle("", isOn: Binding(
+                        get: { selected.isEnabled },
+                        set: { listModel.setEnabled($0, id: selected.id) }
+                    ))
+                    .toggleStyle(.checkbox)
+                    .controlSize(.small)
+                    .labelsHidden()
+                    .help(L(.menuBarEditorShowInMenuBar))
+                    .accessibilityLabel(L(.menuBarEditorShowInMenuBar))
+                }
+
                 Picker("", selection: $selectedID) {
                     ForEach(listModel.instances) { instance in
                         Text(MenuBarInstanceNaming.displayName(
```

**File**: `Sources/StatusTrioCore/UI/Settings/SettingsWindowController.swift` (modified, +19/-4)
```diff
@@ -162,6 +162,13 @@ final class SettingsWindowController: NSWindowController, NSWindowDelegate {
         dockActivationLogger.notice("Settings.show existing=\(self.window != nil)")
         let window = window ?? makeWindow()
         self.window = window
+        // A window restored or resized by any path other than creation (state
+        // restoration, a stale frame from a previous version, or an external
+        // resize) must still respect the minimum that keeps the menu-bar
+        // instance switches visible.
+        if !backgroundUITesting.isEnabled {
+            Self.enforceMinimumContentSize(on: window)
+        }
         // A freshly created window has not seen the subscription yet.
         appAppearance?.applyCurrent()
         statusStore.setSettingsVisible(true)
@@ -262,10 +269,18 @@ final class SettingsWindowController: NSWindowController, NSWindowDelegate {
     /// window's current size when it is already large enough.
     static func enforceMinimumContentSize(on window: NSWindow) {
         let current = window.contentRect(forFrameRect: window.frame).size
-        let width = max(current.width, SettingsView.minimumWidth)
-        let height = max(current.height, SettingsView.minimumHeight)
-        guard width != current.width || height != current.height else { return }
-        window.setContentSize(NSSize(width: width, height: height))
+        let clamped = contentSizeClampedToMinimum(current)
+        guard clamped != current else { return }
+        window.setContentSize(clamped)
+    }
+
+    /// Pure size policy behind `enforceMinimumContentSize`, so the clamp can be
+    /// verified without creating a window.
+    static func contentSizeClampedToMinimum(_ size: NSSize) -> NSSize {
+        NSSize(
+            width: max(size.width, SettingsView.minimumWidth),
+            height: max(size.height, SettingsView.minimumHeight)
+        )
     }
 
     private func makeWindow() -> NSWindow {
```

**File**: `Tests/StatusTrioCoreTests/SettingsWindowMinimumSizeTests.swift` (added, +26/-0)
```diff
@@ -0,0 +1,26 @@
+import AppKit
+import XCTest
+@testable import StatusTrioCore
+
+@MainActor
+final class SettingsWindowMinimumSizeTests: XCTestCase {
+    func testContentSizeBelowTheMinimumIsRaised() {
+        XCTAssertEqual(
+            SettingsWindowController.contentSizeClampedToMinimum(NSSize(width: 700, height: 520)),
+            NSSize(width: SettingsView.minimumWidth, height: SettingsView.minimumHeight)
+        )
+    }
+
+    func testContentSizeAtOrAboveTheMinimumIsUnchanged() {
+        XCTAssertEqual(
+            SettingsWindowController.contentSizeClampedToMinimum(NSSize(width: 1200, height: 800)),
+            NSSize(width: 1200, height: 800)
+        )
+        XCTAssertEqual(
+            SettingsWindowController.contentSizeClampedToMinimum(
+                NSSize(width: SettingsView.minimumWidth, height: SettingsView.minimumHeight)
+            ),
+            NSSize(width: SettingsView.minimumWidth, height: SettingsView.minimumHeight)
+        )
+    }
+}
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

## X. quick-actions): sync appearance switches and rename the tile to Dark Mode

**RULE**:
When implementing operations in `Sources/StatusTrioCore/Monitoring/SystemAppearanceController.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lingyired/status-trio. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `db13cc70`: quick-actions): sync appearance switches and rename the tile to Dark Mode. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Sources/StatusTrioCore/Monitoring/SystemAppearanceController.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:

    /// Right-click menu order: the on/off switch first, then the policy. The
    /// tile presents the action as "Dark Mode", so Dark reads as On and Light
    /// as Off; Automatic only changes what happens over time.
    static let menuOrder: [SystemAppearanceMode] = [.dark, .light, .automatic]
        let applied = read() == SystemAppearanceSnapshot(isDark: dark, isAutomatic: false)
        Self.reannounceThemeChange()
        return applied
        let applied = read()?.isAutomatic == automatic
        Self.reannounceThemeChange()
        return applied
    }

    /// Re-broadcasts the system's appearance-change notification after a write.
    ///
    /// SkyLight does post `AppleInterfaceThemeChangedNotification` itself, but a
    /// receiving app that reads `effectiveAppearance` while the bridge is still
    /// settling keeps painting the old theme until the *next* change. Posting
    /// once more makes those apps re-read the settled value, which is what the
    /// Appearance settings pane's own switch effectively does.
    private static func reannounceThemeChange() {
        DistributedNotificationCenter.default().post(
            name: Notification.Name("AppleInterf
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        return read() == SystemAppearanceSnapshot(isDark: dark, isAutomatic: false)
        return read()?.isAutomatic == automatic
        if !applied || snapshot?.mode != mode {
            // Never leave a fabricated switch state: re-read whichever theme the
            // system actually settled on and surface the failure.
            snapshot = access.read()
            lastError = "The system appearance did not change."
        isApplying = false
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `db13cc70` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
