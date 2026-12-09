# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: lingyired-status-trio-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lingyired-status-trio-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T06:26:29.770Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lingyired-status-trio-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lingyired-status-trio-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T06:26:29.770Z`  
> **Learning ID**: `LEARN-EVO-lingyired-status-trio-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lingyired-status-trio-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lingyired-status-trio-learnings.md`  
> **Source**: github ([https://github.com/lingyired/status-trio](https://github.com/lingyired/status-trio))  
> **Source Version**: `36d0b1e0`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T06:26:11.890Z  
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
> **Harvest Timestamp**: 2026-12-09T06:26:11.883Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lingyired/status-trio`
- **Description**: Status Trio — a native macOS app that combines Wi-Fi, battery, and volume into one compact, configurable status icon for the menu bar, the Dock, or both, inspired by the iPhone Duo combined status bar.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2316 stars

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
    let legacyChargeLimit: LegacyChargeLimitController?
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
        localIconPluginRuntime: LocalIconPluginRuntime = LocalIconPluginRuntime(directories: { [] }),
        legacyChargeLimit: LegacyChargeLimitController? = nil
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
        self.legacyChargeLimit = legacyChargeLimit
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
        legacyChargeLimit?.onHelperDemandChanged = { required in
            if required {
                PrivilegedHelperManager.shared.ensureSharedHelperRegistered()
            } else {
                PrivilegedHelperManager.shared.releaseSharedHelperDemand()
            }
        }
        // A legacy charge command can change the charging state without an IOPS
        // notification; refresh the battery snapshot so the panel subtitle
        // (charging vs "已连接电源") updates promptly.
        legacyChargeLimit?.onCommandCompleted = { [weak self] in
            self?.store.refreshBatteryBurst()
        }
        legacyChargeLimit?.start(
            batteries: store.$snapshot.dropFirst().map { $0.battery }
                .removeDuplicates().eraseToAnyPublisher()
        )
        let menuBarRuntime = MenuBarInstancesRuntime(
            store: store,
            settings: settings,
            statusBarController: 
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

### Incident Patch 1: `64277fcc` (2026-12-08)
**Commit Message**: fix(sensors): use iSMC M3 GPU pairs and M3 Base Tp/Te triplets

M3 Pro/Max GPU was averaging Tf* Fabric blocks instead of GPU clusters.
Switch to iSMC's 21 Tg* pairs (same GPU number = probe+max), take the
maximum per pair and stop probing Tf*. M3 Base GPU keeps its six measured
Tg pairs and now takes the max per pair instead of the mean.

M3 Base CPU was using Stats' 4 E probes + 12 Tf* fabric keys; on Mac15,12
most Tf keys are absent. Replace them with iSMC's two E triplets and
sixteen P triplets, maximum per group, and mark the plan candidate until
a Mac15,12/13 load dump confirms it.

Update the tests for the new group counts, pair maxima and M3 Air replay;
the M3 Max live read still returns a GPU value from the Tg pairs. M2/M4
per-SKU tables and the 40.0 C die fallback remain pending target dumps.

**File**: `Sources/StatusTrioCore/Monitoring/SensorCapabilityCatalog.swift` (modified, +45/-29)
```diff
@@ -424,20 +424,34 @@ struct SensorCapabilityCatalog: Equatable, Sendable {
         ]
         let gpuGroups = gpuPairs.map { id, keys in
             group(id, .gpuCluster, keys: keys, evidence: .communityMapped,
-                  reference: "Mac15,12 M3 Air owner dump: all 12 Tg* readable, second probe +4.40 °C; pair representative not load-verified")
+                  reference: "Mac15,12 M3 Air owner dump: all 12 Tg* readable, second probe +4.40 °C; pair = probe+max, take the max",
+                  aggregation: .maximum)
+        }
+        // iSMC's M3 Base layout: 16 P-core triplets for the four P cores, and
+        // two E clusters (Te04/05/06, Te0K/0L/0M). Stats' Tf* CPU table is a
+        // fabric block and most of it is absent on Mac15,12.
+        let performanceTriplets = [
+            ["Tp00", "Tp01", "Tp02"], ["Tp04", "Tp05", "Tp06"],
+            ["Tp08", "Tp09", "Tp0A"], ["Tp0C", "Tp0D", "Tp0E"],
+            ["Tp0G", "Tp0H", "Tp0I"], ["Tp0K", "Tp0L", "Tp0M"],
+            ["Tp0O", "Tp0P", "Tp0Q"], ["Tp0S", "Tp0T", "Tp0U"],
+            ["Tp0W", "Tp0X", "Tp0Y"], ["Tp0a", "Tp0b", "Tp0c"],
+            ["Tp0e", "Tp0f", "Tp0g"], ["Tp0i", "Tp0j", "Tp0k"],
+            ["Tp0m", "Tp0n", "Tp0o"], ["Tp0q", "Tp0r", "Tp0s"],
+            ["Tp0u", "Tp0v", "Tp0w"], ["Tp0y", "Tp0z", "Tp10"]
+        ]
+        let efficiencyTriplets = [["Te04", "Te05", "Te06"], ["Te0K", "Te0L", "Te0M"]]
+        let cpuGroups = (efficiencyTriplets + performanceTriplets).enumerated().map { index, keys in
+            group("m3-base-\(index)", .cpuCore, keys: keys, evidence: .candidate,
+                  reference: "iSMC M3 Base (Mac15,13 dump): E triplets + 16 P triplets; target SKU not loaded-tested here",
+                  aggregation: .maximum)
         }
-        let cpuKeys = ["Te05", "Te0L", "Te0P", "Te0S",
-                       "Tf04", "Tf09", "Tf0A", "Tf0B", "Tf0D", "Tf0E",
-                       "Tf44", "Tf49", "Tf4A", "Tf4B", "Tf4D", "Tf4E"]
         return SensorCapabilityCatalog(
             identity: identity,
-            cpuPlan: plan(.cpuCore,
-                          singleKeyGroups(.cpuCore, keys: cpuKeys, evidence: .candidate,
-                                          reference: "Existing M3 CPU table; Te05 verified on Mac15,12"),
-                          evidence: .candidate,
-                          notes: "On Mac15,12 only Te05 has been confirmed; the Tf* CPU fabric keys may be absent. The M3 base Tp* P-core layout is documented by iSMC but not loaded-tested here."),
+            cpuPlan: plan(.cpuCore, cpuGroups, evidence: .candidate,
+                          notes: "iSMC M3 Base layout; every group is a probe A/B/max triplet and contributes its maximum. Tf* fabric keys are not CPU and are not probed. Still needs a Mac15,12/13 load dump before claiming verified."),
             gpuPlan: plan(.gpuCluster, gpuGroups, evidence: .communityMapped,
-                          notes: "Six Tg* probe pairs from the M3 Air dump; each pair is one GPU zone. Readability is measured, but which probe best represents the zone still needs a loaded comparison. Tf14/Tf18/Tf19/Tf1A/Tf24/Tf28/Tf29/Tf2A are KEY_INFO_FAILED on this SKU and are not probed."),
+                          notes: "Six Tg* probe pairs from the M3 Air dump; each pair is one GPU zone and contributes its max. Tf14/Tf18/Tf19/Tf1A/Tf24/Tf28/Tf29/Tf2A are KEY_INFO_FAILED on this SKU and are not probed."),
             batteryTemperatureKeys: ["TB0T", "TB1T", "TB2T"]
         )
     }
@@ -465,30 +479,32 @@ struct SensorCapabilityCatalog: Equatable, Sendable {
                   reference: "iSMC M3 Pro/Max triplet (probe A/B/max); Mac15,9 idle+load measurement",
                   aggregation: .maximum)
         }
-        let gpuKeys = ["Tf14", "Tf18", "Tf19", "Tf1A", "Tf24", "Tf28", "Tf29", "Tf2A"]
-        // M3 Max Mac15,9 measured Tf04/Tf14 as flt and working. Keep Tf* as the
-        // primary path; the iSMC Tg* pairs are a fallback for SKUs that do not
-        // expose the fabric keys.
-        let fallbackPairs = [
-            group("gpu-fallback-0C-0D", .gpuCluster, keys: ["Tg0C", "Tg0D"],
-                  evidence: .communityMapped, reference: "iSMC M3 GPU pairs"),
-            group("gpu-fallback-0K-0L", .gpuCluster, keys: ["Tg0K", "Tg0L"],
-                  evidence: .communityMapped, reference: "iSMC M3 GPU pairs"),
-            group("gpu-fallback-0U-0V", .gpuCluster, keys: ["Tg0U", "Tg0V"],
-                  evidence: .communityMapped, reference: "iSMC M3 Pro GPU pairs"),
-            group("gpu-fallback-0u-0v", .gpuCluster, keys: ["Tg0u", "Tg0v"],
-                  evidence: .communityMapped, reference: "iSMC M3 Pro GPU pairs")
+        // iSMC's M3 GPU clusters are Tg* pairs; Tf1*/Tf2* are Fabric blocks that
+        // also react to CPU load. Mac15,9 validated the Tg pairs as readable.
+        let gpuPairs: [(String, [String])] = [
+            ("gpu-04-05", ["Tg04", "Tg05"]), ("gpu-0C-0D", ["Tg0C", "
```

**File**: `Tests/StatusTrioCoreTests/HardwareReaderTests.swift` (modified, +10/-6)
```diff
@@ -97,7 +97,7 @@ final class HardwareReaderTests: XCTestCase {
         var keys: [String] = []
         let reading = SensorSMCReader.read(platform: .appleSilicon("Apple M3 Max"), includeTemperature: true, includeGPUTemperature: true, includeFans: true, at: start) { key in
             keys.append(key)
-            return ["Te05": 60, "Tp04": 80, "Tf14": 100, "FNum": 2,
+            return ["Te05": 60, "Tp04": 80, "Tg0C": 90, "Tg0D": 100, "FNum": 2,
                     "F0Ac": 3_000, "F0Mn": 1_000, "F0Mx": 5_349,
                     "F1Ac": 3_500, "F1Mn": 1_000, "F1Mx": 6_000][key]
         }
@@ -232,11 +232,11 @@ final class HardwareReaderTests: XCTestCase {
         var keys: [String] = []
         let reading = SensorSMCReader.read(platform: .appleSilicon("Apple M3 Max"), includeTemperature: false, includeGPUTemperature: true, includeFans: false, at: start) { key in
             keys.append(key)
-            return key == "Tf14" ? 55 : nil
+            return key == "Tg04" ? 55 : nil
         }
         XCTAssertNil(reading.cpuTemperature)
         XCTAssertEqual(reading.gpuTemperature, 55)
-        XCTAssertEqual(keys.count, 8)
+        XCTAssertEqual(keys.count, 42, "21 Tg* pairs are probed as 42 keys")
         XCTAssertFalse(keys.contains("Te05"))
         XCTAssertFalse(keys.contains("Tf04"))
         XCTAssertFalse(keys.contains("FNum"))
@@ -336,7 +336,11 @@ final class HardwareReaderTests: XCTestCase {
             return tgValues[key]
         }
         XCTAssertEqual(reading.cpuTemperature ?? 0, 43.59, accuracy: 0.0001)
-        let expectedGPU = tgValues.values.reduce(0, +) / Double(tgValues.count)
+        // Each Tg pair is one GPU zone and contributes its max (the second key).
+        let pairs = [("Tg0O", "Tg0P"), ("Tg0C", "Tg0D"), ("Tg0W", "Tg0X"),
+                     ("Tg0a", "Tg0b"), ("Tg0i", "Tg0j"), ("Tg0u", "Tg0v")]
+        let pairMaxima = pairs.map { max(tgValues[$0.0] ?? 0, tgValues[$0.1] ?? 0) }
+        let expectedGPU = pairMaxima.reduce(0, +) / Double(pairMaxima.count)
         XCTAssertEqual(reading.gpuTemperature ?? 0, expectedGPU, accuracy: 0.0001)
         XCTAssertNotNil(reading.gpuTemperature, "M3 Air GPU must not be empty")
         XCTAssertTrue(keys.contains("Tg0O"))
@@ -355,7 +359,7 @@ final class HardwareReaderTests: XCTestCase {
             first.append(key)
             if key == "Te05" { return 43.59 }
             if tg.contains(key) { return 44.0 }
-            return nil // every Tf* CPU/GPU key fails on Mac15,12
+            return nil // every unmatched CPU/GPU key fails on Mac15,12
         }
         var second: [String] = []
         _ = SensorSMCReader.read(
@@ -367,7 +371,7 @@ final class HardwareReaderTests: XCTestCase {
             if tg.contains(key) { return 44.1 }
             return nil
         }
-        XCTAssertEqual(first.count, 28, "first tick probes 16 CPU + 12 GPU candidates")
+        XCTAssertEqual(first.count, 66, "first tick probes 54 CPU + 12 GPU candidates")
         XCTAssertEqual(second.count, 13, "later ticks read only Te05 + 12 readable Tg keys")
         XCTAssertFalse(second.contains("Tf14"))
     }
```

**File**: `Tests/StatusTrioCoreTests/SensorCapabilityCatalogTests.swift` (modified, +32/-7)
```diff
@@ -34,18 +34,42 @@ final class SensorCapabilityCatalogTests: XCTestCase {
                                   "Tg0a", "Tg0b", "Tg0i", "Tg0j", "Tg0u", "Tg0v"]))
         XCTAssertFalse(keys.contains("Tf14"))
         // Each pair is one group; the average cannot count 12 probes as 12 cores.
-        XCTAssertTrue(catalog.gpuPlan.groups.allSatisfy { $0.definitions.count == 2 })
+        XCTAssertTrue(catalog.gpuPlan.groups.allSatisfy {
+            $0.definitions.count == 2 && $0.aggregation == .maximum
+        }, "a pair is probe+max and contributes its maximum")
     }
 
-    func testM3ProMaxDoesNotReuseM3BaseGPUPlan() {
+    func testM3ProMaxGPUsesISMCGpuPairsNotTfFabric() {
         for name in ["Apple M3 Pro", "Apple M3 Max"] {
             let catalog = SensorCapabilityCatalog.catalog(for: MachineIdentity(chipName: name))
-            XCTAssertTrue(catalog.gpuPlan.keys.contains("Tf14"))
-            XCTAssertFalse(catalog.gpuPlan.keys.contains("Tg0O"))
-            XCTAssertFalse(catalog.gpuPlan.fallbackGroups.isEmpty, "Tg* is only a fallback on Pro/Max")
+            XCTAssertEqual(catalog.gpuPlan.groups.count, 21, "M3 Pro/Max has up to 21 GPU pairs")
+            XCTAssertTrue(catalog.gpuPlan.keys.contains("Tg04"))
+            XCTAssertTrue(catalog.gpuPlan.keys.contains("Tg3y"))
+            XCTAssertFalse(catalog.gpuPlan.keys.contains("Tf14"),
+                           "Tf1*/Tf2* are fabric, not GPU clusters")
+            XCTAssertFalse(catalog.gpuPlan.keys.contains("Tg0O"),
+                           "Tg0O/P belongs to the M3 Base plan")
+            XCTAssertTrue(catalog.gpuPlan.fallbackGroups.isEmpty)
+            XCTAssertTrue(catalog.gpuPlan.groups.allSatisfy {
+                $0.definitions.count == 2 && $0.aggregation == .maximum
+            })
         }
     }
 
+    func testM3BaseCPUsesISMCoreTripletsNotTfFabric() {
+        let catalog = SensorCapabilityCatalog.catalog(for: MachineIdentity(chipName: "Apple M3", modelIdentifier: "Mac15,12"))
+        XCTAssertEqual(catalog.cpuPlan.groups.count, 18, "16 P triplets + 2 E triplets")
+        XCTAssertTrue(catalog.cpuPlan.keys.contains("Tp0y"))
+        XCTAssertTrue(catalog.cpuPlan.keys.contains("Tp10"))
+        XCTAssertTrue(catalog.cpuPlan.keys.contains("Te04"))
+        XCTAssertTrue(catalog.cpuPlan.keys.contains("Te0K"))
+        XCTAssertFalse(catalog.cpuPlan.keys.contains("Tf04"),
+                       "Tf* is a fabric block, not a CPU core")
+        XCTAssertTrue(catalog.cpuPlan.groups.allSatisfy {
+            $0.definitions.count == 3 && $0.aggregation == .maximum
+        })
+    }
+
     func testM3ProMaxCPUUsesISMCGroupsNotFabricBlocks() {
         let pro = SensorCapabilityCatalog.catalog(for: MachineIdentity(chipName: "Apple M3 Pro"))
         let max = SensorCapabilityCatalog.catalog(for: MachineIdentity(chipName: "Apple M3 Max"))
@@ -57,8 +81,9 @@ final class SensorCapabilityCatalogTests: XCTestCase {
             XCTAssertTrue(catalog.cpuPlan.keys.contains("Te04"))
             XCTAssertFalse(catalog.cpuPlan.keys.contains("Tf04"),
                            "Tf* is a fabric block, not a CPU core")
-            XCTAssertTrue(catalog.cpuPlan.groups.allSatisfy { $0.definitions.count == 3 },
-                          "every group is one A/B/max triplet")
+            XCTAssertTrue(catalog.cpuPlan.groups.allSatisfy {
+                $0.definitions.count == 3 && $0.aggregation == .maximum
+            }, "every group is one A/B/max triplet and contributes its maximum")
         }
         XCTAssertTrue(pro.cpuPlan.keys.contains("Te0G"), "M3 Pro E triplet 2")
         XCTAssertFalse(max.cpuPlan.keys.contains("Te0G"))
```

**File**: `docs/research/sensor-key-cross-check-stats-vs-ismc.md` (modified, +8/-5)
```diff
@@ -111,15 +111,18 @@ iSMC 的注释里有逐型号的 dump 和负载对比，这也是这次能把 M3
 
 - `SensorCapabilityCatalog.m3ProMax`：CPU 改为 iSMC 的 E 三元组 + 12 个 P 三元组，每组取 `.maximum`（等价于 iSMC 的 “max” Key），不再平均 `Tf*` Fabric Block。
 - M3 Pro 用 3 个 E 三元组，M3 Max/Ultra 用 2 个。
-- 新增/更新测试：M3 Pro/Max 计划结构、42 个 CPU Key 的探测、占位值过滤在每组三元组上仍生效。
-- 本机 Mac15,9 空载/满载对照：`Tf*` +5–8 °C，`Tp*` +12–20 °C，确认新表跟随 P 核负载。
+- `m3ProMax` GPU：从 `Tf1*/Tf2*` Fabric 改为 iSMC 的 21 对 `Tg*`（同 GPU 编号成对），每组取 `.maximum`；`Tf*` 不再探测。
+- `m3Base` CPU：从 Stats 的 4 E 探针 + 12 `Tf*` 改为 iSMC 的 2 个 E 三元组 + 16 个 P 三元组，每组取 `.maximum`。
+- `m3Base` GPU：六对 `Tg*` 从 `.mean` 改为 `.maximum`（pair = probe+max）。
+- 新增/更新测试：M3 Pro/Max 计划结构、M3 Base CPU 结构、21 对 GPU 的 max 归约、M3 Air 回放/第二拍计数、占位值过滤在每组三元组上仍生效。
+- 本机 Mac15,9 空载/满载对照：`Tf*` +5–8 °C，`Tp*` +12–20 °C，确认新表跟随 P 核负载；M3 Max 上 21 对 `Tg*` 可读。
 
 ## 7. 待改（需要真机 dump 或决策）
 
 1. **M2 Base / Pro / Max**：按 iSMC SKU 标签拆表；E 用 `Te04–06` 聚合，P 用各自三元组。
-2. **M3 Base**：换 16 个 P 三元组 + 2 个 E 三元组；需要 Mac15,12/13 的负载 dump 确认 Key 可读性。
-3. **M4 Base / Pro / Max**：按 iSMC 的三元组拆 base/Pro/Max；Pro 的 `Tp0` 与 `Tp1i` 两个 bank “never both”，需要用 fallback 组覆盖。
-4. **GPU（M1–M4）**：按 iSMC 的 `Tg*` 成对列表重建；M3 Pro/Max 目前仍用 `Tf1*/Tf2*` Fabric。iSMC、smctemp、Fanny、mectrics 都把 GPU 归到 `Tg*`，方向已经清楚，仍缺 GPU 负载 dump 确认数值。
+2. **M3 Base**：已换 16 个 P 三元组 + 2 个 E 三元组；仍需要 Mac15,12/13 的负载 dump 确认 Key 可读性。
+3. **M4 Base / Pro / Max**：按 iSMC 的三元组拆 base/Pro/Max；Pro 的 `Tp0` 与 `Tp1i` 两个 bank “never both”，需要按 Key 存在性选 bank，不能用“primary 空才 fallback”。
+4. **GPU（M1/M2/M4）**：按 iSMC 的 `Tg*` 成对列表重建；M3 Pro/Max 已改 `Tg*`，仍缺 GPU 负载 dump 确认数值。DeepSeek 清单里 M4 Pro 的“相邻 Key 成对”是错的，iSMC 标的是不同 GPU 编号。
 5. **40 °C 哨兵与 die 回退**：Fanny 的做法是直接剔除 40.0，并在全核停核时回退 `TCMb/TCMz`。我们目前接受 40.0、全停核返回 nil；如果要做，需要先在 M3 Max/M4 Pro 上验证 die 传感器的可读性和数值。
 
 这些改动会改变用户看到的温度数值，建议各自单独验证/验收，不和 #422 的修复混在一起发布。逐型号的“现在 Key / 应改为 Key”完整清单见 [`sensor-key-fix-list.md`](sensor-key-fix-list.md)。
```

**File**: `docs/research/sensor-key-fix-list.md` (modified, +8/-6)
```diff
@@ -4,6 +4,8 @@
 > 记号：`A/B/C` 是一个三元组（probe A、probe B、max），组内取 `max`；`A/B` 是一对（probe、max），组内取 `max`。
 > 主要依据：iSMC `src/temp.txt`；旁证：smctemp、Fanny、mectrics、本机 Mac15,9 空载/满载。
 > 置信度：**高** = 多项目一致或本机实测；**中** = iSMC 单家详细 dump；**待验证** = 需要对应真机。
+>
+> **状态（2026-12-08 实施）**：M3 Pro/Max/Ultra CPU 之前已修；本轮又修了 **M3 Base CPU**、**M3 Pro/Max/Ultra GPU**、**M3 Base GPU 的 pair 归约（max）**。其余条目仍待目标机型 dump 或产品决策。
 
 ## 0. 总表
 
@@ -12,8 +14,8 @@
 | M1 / Pro / Max / Ultra | 可用（probe B），可选升级 | 单键，可升级成对 | 低 |
 | M2 Base | **取错**（把第二 P bank 当 E 核） | **取错**（单键，且不是 base 的簇） | 高 |
 | M2 Pro / Max / Ultra | **部分错**（E 核标签错，缺 E 聚合） | **取错**（单键） | 高 |
-| M3 Base | **取错**（12 个 `Tf*` 是 Fabric） | 已对（保持） | 高 |
-| M3 Pro / Max / Ultra | **已修**（iSMC 三元组） | **取错**（`Tf*` 是 Fabric，应换 `Tg*`） | 中 |
+| M3 Base | **已修**（iSMC Tp/Te；待真机复核） | 已对（pair 改 max） | — |
+| M3 Pro / Max / Ultra | **已修**（iSMC 三元组） | **已修**（`Tg*` 成对；待 GPU 负载复核） | — |
 | M4 Base | **取错**（Stats 混用 SKU） | **取错**（12 个单键） | 中 |
 | M4 Pro | **取错**（缺 P5–8、含 Fabric） | **取错**（混用 SKU） | 高 |
 | M4 Max | **取错**（缺 P11–12） | **取错**（缺 Max 簇） | 中 |
@@ -79,9 +81,9 @@ P: Tp00/01/02, Tp04/05/06, Tp08/09/0A, Tp0C/0D/0E,
 
 Ultra 的 die-2 暂不纳入（和 M1 Ultra 的口径一致）。置信度：中。
 
-### M3 Base
+### M3 Base（已修，待真机复核）
 
-现在：
+原实现：
 
 ```text
 Te05, Te0L, Te0P, Te0S,
@@ -216,9 +218,9 @@ Max 再加：Tg2W/2X（6）, Tg2e/2f（7）, Tg3Y/3Z（8）
 
 依据：iSMC M2；Pro 只有 GPU1–5。置信度：中。
 
-### M3 Pro / Max / Ultra
+### M3 Pro / Max / Ultra（已修，待 GPU 负载复核）
 
-现在（单键，Tf）：
+原实现（单键，Tf）：
 
 ```text
 Tf14, Tf18, Tf19, Tf1A, Tf24, Tf28, Tf29, Tf2A
```

**File**: `docs/sensor-capability-matrix.md` (modified, +2/-2)
```diff
@@ -52,8 +52,8 @@ CPU/GPU 温度在进入平均前必须落在 **10–120 °C**。正数但落在
 | M1 Base | `Tp09/Tp0T/Tp01/Tp05/Tp0D/Tp0H/Tp0L/Tp0P/Tp0X/Tp0b` | `Tg05/Tg0D/Tg0L/Tg0T` | `communityMapped` | Base M1 的 HID 回退保持只在确认 SMC 失败后启用 |
 | M1 Pro/Max/Ultra | 同上 | 同上 | `communityMapped` | Ultra die-2 Key 未纳入，避免把另一 die 的探针混入平均 |
 | M2 Base/Pro/Max/Ultra | 保留现有 12 个 `Tp*` | `Tg0f/Tg0j` | `candidate` | 现有生产表未改动，避免回归；base 与 Pro/Max 布局差异仍需负载 dump 才能定论 |
-| M3 Base（Mac15,12/13） | 暂保留 Stats 表（待改）；`Tf*` 是 Fabric Block，Mac15,12 上大多不可读 | **12 个 `Tg*`，按六对分组**：`Tg0O/P`、`Tg0C/D`、`Tg0W/X`、`Tg0a/b`、`Tg0i/j`、`Tg0u/v` | `communityMapped`（GPU Key 可读性实测，pair 代表值未负载验证） / `candidate`（CPU） | 原 `Tf14/Tf18/Tf19/Tf1A/Tf24/Tf28/Tf29/Tf2A` 在 Mac15,12 全部 `KEY_INFO_FAILED`，已不再探测；六对中每个 pair 作为一个 GPU 区，避免 12 个探针被当成 12 个核心 |
-| M3 Pro/Max/Ultra | iSMC 的 E 三元组 + 12 个 `Tp*` 三元组（每组取 `max`）；Pro 3 个 E 组，Max/Ultra 2 个 | 优先 `Tf14/Tf18/Tf19/Tf1A/Tf24/Tf28/Tf29/Tf2A`；无读数时回退 iSMC 的 `Tg*` 对 | `communityMapped`（iSMC + 本机 Mac15,9 空载/负载：`Tf*` +5–8 °C，`Tp*` +12–20 °C） | `4ee18c46` 时已知 `Tf0*/Tf4*` 是 Fabric、但无负载验证的替代而保留；本次按 iSMC 换成 P 三元组。GPU 待按 `Tg*` 重建（iSMC/smctemp/Fanny 一致，仍缺 GPU 负载验证），见交叉对照文档 |
+| M3 Base（Mac15,12/13） | iSMC 的 2 个 E 三元组 + 16 个 P 三元组（每组取 `max`）；`Tf*` 不再探测 | **6 对 `Tg*`**：`Tg0O/P`、`Tg0C/D`、`Tg0W/X`、`Tg0a/b`、`Tg0i/j`、`Tg0u/v`，每组取 `max` | `candidate`（CPU）/ `communityMapped`（GPU 可读性实测） | CPU 换成 iSMC M3 Base 布局，仍需 Mac15,12/13 负载 dump 复核 16 个 P 三元组；GPU pair 是 probe+max，改用 max；`Tf*` 在 Mac15,12 全部 `KEY_INFO_FAILED`，不再探测 |
+| M3 Pro/Max/Ultra | iSMC 的 E 三元组 + 12 个 `Tp*` 三元组（每组取 `max`）；Pro 3 个 E 组，Max/Ultra 2 个 | iSMC 的 21 对 `Tg*`（同 GPU 编号成对，每组取 `max`）；`Tf*` 不再探测 | `communityMapped`（iSMC + 本机 Mac15,9：`Tf*` +5–8 °C、`Tp*` +12–20 °C；`Tg*` 可读） | CPU 已修；GPU 从 `Tf*` Fabric 换成 `Tg*` 成对（iSMC/smctemp/Fanny 一致）。仍缺 GPU 负载验证；缺失的 pair 由 capability cache 跳过 |
 | M4 Base/Pro/Max | 暂保留 Stats 的 12 个 Key（待按 SKU 重做） | 暂保留 Stats 的 12 个 Key | `candidate` | Stats 单表混用 base/Pro/Max 的三元组成员：Pro 实际缺 P5–8，`Tp0V` 是 base 组、`Tp0e` 是 Fabric；#3270 的 `Te09/Te0H` 不是“改名”，而是 Pro 只有 2 个 E 簇（`Te04–06`、`Te0R–T`）。详见交叉对照文档 |
 | M5 Base | 4 个 Super 核 `Tp00/Tp04/Tp0C/Tp0G` + 4 个 E 核 `Te04/Te08/Te0C/Te0R` | `Tg04/Tg0G/Tg0K/Tg0m/Tg0p/Tg1A/Tg1g/Tg1s` | `communityMapped`（CPU）/ `candidate`（GPU） | iSMC 的 MacBook Air/Pro 负载显示 `Tp0O…Tp1E` 跟随 GPU 负载，不是 CPU 核心，已从 CPU 平均中移除 |
 | M5 Pro/Max | 6 组 Super 三探针（`Tp00…Tp0y`）+ 2 个 P-cluster（`Tm*` 子集） | `Tg08/Tg0C/Tg0O/Tg0R/Tg0U/Tg0X/Tg0a/Tg0d` | `candidate` | `Tp1E…1g` 是 P-cluster 聚合值，不作为 Super 核心；`Tm*` 的 probe→core 关系未解，按 cluster 聚合 |
```

---

### Incident Patch 2: `5062ea8a` (2026-12-08)
**Commit Message**: feat(quick-actions): show lyrics on the cleaning screen

Chinese locales use an excerpt from 《郑成功》 by 后弦; other languages use
an excerpt from 《Beat It》 by Michael Jackson. The block sits under the
cleaning title in the overlay's dark palette.

**File**: `Sources/StatusTrioCore/Localization/LocalizationKey.swift` (modified, +2/-0)
```diff
@@ -582,6 +582,8 @@ enum LocalizationKey: String, CaseIterable, Hashable, Sendable {
     case personalExit = "quickActions.personal.exit"
     case personalCleaningTitle = "quickActions.personal.cleaningTitle"
     case personalCleaningExitHint = "quickActions.personal.cleaningExitHint"
+    case personalCleaningLyricsTitle = "quickActions.personal.cleaningLyricsTitle"
+    case personalCleaningLyricsBody = "quickActions.personal.cleaningLyricsBody"
     case personalUnavailable = "quickActions.personal.unavailable"
     case quickActionsAppearanceLight = "quickActions.appearance.light"
     case quickActionsAppearanceDark = "quickActions.appearance.dark"
```

**File**: `Sources/StatusTrioCore/PersonalActions/CleaningScreen.swift` (modified, +10/-0)
```diff
@@ -97,6 +97,16 @@ struct CleaningScreenView: View {
                 Text(localization.string(.personalCleaningTitle))
                     .font(.system(size: 32, weight: .semibold))
                     .accessibilityAddTraits(.isHeader)
+                VStack(spacing: 6) {
+                    Text(localization.string(.personalCleaningLyricsTitle))
+                        .font(.system(size: 12, weight: .medium))
+                        .foregroundStyle(Color(white: 0.58))
+                    Text(localization.string(.personalCleaningLyricsBody))
+                        .font(.system(size: 14))
+                        .foregroundStyle(Color(white: 0.42))
+                        .lineSpacing(5)
+                }
+                .accessibilityHidden(true)
                 Text(localization.format(.personalCleaningExitHint, "⌘W"))
                     .font(.system(size: 16))
                     .foregroundStyle(.secondary)
```

**File**: `Sources/StatusTrioCore/Resources/ar.lproj/Localizable.strings` (modified, +2/-0)
```diff
@@ -1814,6 +1814,8 @@
 "quickActions.personal.exit" = "إنهاء التنظيف";
 "quickActions.personal.cleaningTitle" = "جارٍ تنظيف الشاشة";
 "quickActions.personal.cleaningExitHint" = "اضغط على %@ للإنهاء";
+"quickActions.personal.cleaningLyricsTitle" = "《Beat It》 Michael Jackson";
+"quickActions.personal.cleaningLyricsBody" = "It doesn't matter who's wrong or right\nJust beat it";
 "quickActions.personal.unavailable" = "تعذر بدء العملية.";
 "quickActions.tile.helpMomentary" = "النقر الأيسر ينفّذ فورًا.";
 "quickActions.tile.momentary" = "انقر للتنفيذ";
```

**File**: `Sources/StatusTrioCore/Resources/de.lproj/Localizable.strings` (modified, +2/-0)
```diff
@@ -1814,6 +1814,8 @@
 "quickActions.personal.exit" = "Reinigung beenden";
 "quickActions.personal.cleaningTitle" = "Bildschirmreinigung aktiv";
 "quickActions.personal.cleaningExitHint" = "Zum Beenden %@ drücken";
+"quickActions.personal.cleaningLyricsTitle" = "《Beat It》 Michael Jackson";
+"quickActions.personal.cleaningLyricsBody" = "It doesn't matter who's wrong or right\nJust beat it";
 "quickActions.personal.unavailable" = "Aktion konnte nicht gestartet werden.";
 "quickActions.tile.helpMomentary" = "Linksklick führt sofort aus.";
 "quickActions.tile.momentary" = "Klicken zum Ausführen";
```

**File**: `Sources/StatusTrioCore/Resources/en.lproj/Localizable.strings` (modified, +2/-0)
```diff
@@ -1813,6 +1813,8 @@
 "quickActions.personal.exit" = "End Cleaning";
 "quickActions.personal.cleaningTitle" = "Screen Cleaning";
 "quickActions.personal.cleaningExitHint" = "Press %@ to exit";
+"quickActions.personal.cleaningLyricsTitle" = "《Beat It》 Michael Jackson";
+"quickActions.personal.cleaningLyricsBody" = "It doesn't matter who's wrong or right\nJust beat it";
 "quickActions.personal.unavailable" = "This action could not start.";
 "quickActions.tile.helpMomentary" = "Left-click runs immediately.";
 "quickActions.tile.momentary" = "Click to run";
```

**File**: `Sources/StatusTrioCore/Resources/es.lproj/Localizable.strings` (modified, +2/-0)
```diff
@@ -1814,6 +1814,8 @@
 "quickActions.personal.exit" = "Terminar limpieza";
 "quickActions.personal.cleaningTitle" = "Limpieza de pantalla activa";
 "quickActions.personal.cleaningExitHint" = "Pulsa %@ para salir";
+"quickActions.personal.cleaningLyricsTitle" = "《Beat It》 Michael Jackson";
+"quickActions.personal.cleaningLyricsBody" = "It doesn't matter who's wrong or right\nJust beat it";
 "quickActions.personal.unavailable" = "No se pudo iniciar la acción.";
 "quickActions.tile.helpMomentary" = "El clic izquierdo ejecuta de inmediato.";
 "quickActions.tile.momentary" = "Clic para ejecutar";
```

**File**: `Sources/StatusTrioCore/Resources/fr.lproj/Localizable.strings` (modified, +2/-0)
```diff
@@ -1814,6 +1814,8 @@
 "quickActions.personal.exit" = "Terminer le nettoyage";
 "quickActions.personal.cleaningTitle" = "Nettoyage de l’écran en cours";
 "quickActions.personal.cleaningExitHint" = "Appuyez sur %@ pour quitter";
+"quickActions.personal.cleaningLyricsTitle" = "《Beat It》 Michael Jackson";
+"quickActions.personal.cleaningLyricsBody" = "It doesn't matter who's wrong or right\nJust beat it";
 "quickActions.personal.unavailable" = "Impossible de démarrer cette action.";
 "quickActions.tile.helpMomentary" = "Clic gauche exécute immédiatement.";
 "quickActions.tile.momentary" = "Cliquer pour exécuter";
```

**File**: `Sources/StatusTrioCore/Resources/it.lproj/Localizable.strings` (modified, +2/-0)
```diff
@@ -1814,6 +1814,8 @@
 "quickActions.personal.exit" = "Termina pulizia";
 "quickActions.personal.cleaningTitle" = "Pulizia dello schermo in corso";
 "quickActions.personal.cleaningExitHint" = "Premi %@ per uscire";
+"quickActions.personal.cleaningLyricsTitle" = "《Beat It》 Michael Jackson";
+"quickActions.personal.cleaningLyricsBody" = "It doesn't matter who's wrong or right\nJust beat it";
 "quickActions.personal.unavailable" = "Impossibile avviare l’azione.";
 "quickActions.tile.helpMomentary" = "Il clic sinistro esegue subito.";
 "quickActions.tile.momentary" = "Clic per eseguire";
```

---

### Incident Patch 3: `b6cd5709` (2026-12-08)
**Commit Message**: fix(sensors): keep the #358 verified M2/M4/M5/M6 tables

Issue #358 / 1.10.3 already verified and shipped the M5 (18 CPU + 8 GPU),
M6 (18 CPU + 12 GPU) and Intel tables, and the M2/M4 rows in the same
baseline. Those tables are the authority for 'chip cannot read sensors'
fixes; do not replace them with an unreleased open-source layout.

Restore M5/M6 to the published single-key tables, keep M2/M4 as the
verified baseline, and drop the M4 Pro bank merge and the M2/M4 Base/Max
open-source plans. Keep the M3 changes that have local Mac15,9 load
evidence and keep the group-scoped 40.0 filter, which does not alter the
single-key M5/M6 tables. Tests return to the #358 M5/M6 expectations.

**File**: `Sources/StatusTrioCore/Monitoring/SensorCapabilityCatalog.swift` (modified, +37/-140)
```diff
@@ -296,7 +296,7 @@ struct SensorCapabilityCatalog: Equatable, Sendable {
         case .m4:
             return m4(identity)
         case .m5:
-            return identity.chipVariant == .base ? m5Base(identity) : m5ProMax(identity)
+            return m5(identity)
         case .m6:
             return m6(identity)
         case .a18Pro:
@@ -512,11 +512,9 @@ struct SensorCapabilityCatalog: Equatable, Sendable {
     // MARK: - M4
 
     private static func m4(_ identity: MachineIdentity) -> SensorCapabilityCatalog {
-        if identity.chipVariant == .pro {
-            return m4Pro(identity)
-        }
         // Exact production set carried over from the pre-catalog reader. Changing
         // it would risk a regression on working M4 Macs without a loaded dump.
+        // Kept as the authority from the #358 / 1.10.3 verified table.
         let cpuKeys = ["Te05", "Te0S", "Te09", "Te0H",
                        "Tp01", "Tp05", "Tp09", "Tp0D", "Tp0V", "Tp0Y", "Tp0b", "Tp0e"]
         let gpuKeys = ["Tg0G", "Tg0H", "Tg0J", "Tg0K", "Tg0L", "Tg0T",
@@ -527,7 +525,7 @@ struct SensorCapabilityCatalog: Equatable, Sendable {
                           singleKeyGroups(.cpuCore, keys: cpuKeys, evidence: .candidate,
                                           reference: "Existing M4 table; not re-verified on every SKU"),
                           evidence: .candidate,
-                          notes: "Kept unchanged. M4 Pro 14-core uses a different Tp00-scheme; this table is the existing production set."),
+                          notes: "Kept unchanged. M4 Pro 14-core uses a different Tp00-scheme; this table is the existing production set and the #358 verified baseline."),
             gpuPlan: plan(.gpuCore,
                           singleKeyGroups(.gpuCore, keys: gpuKeys, evidence: .candidate,
                                           reference: "Existing M4 GPU table"),
@@ -537,155 +535,54 @@ struct SensorCapabilityCatalog: Equatable, Sendable {
         )
     }
 
-    /// M4 Pro (Mac16,8) from iSMC report-m4-pro-4 + issue #28: the P cores are
-    /// exposed through two alternating banks (Tp00–0c and Tp1i–2G). Only one
-    /// bank is live at a time; the parked bank reads exactly 40.0. Merge both
-    /// banks into one group per core so the group can drop the parked 40.0 and
-    /// keep the live bank, instead of averaging the same core twice.
-    private static func m4Pro(_ identity: MachineIdentity) -> SensorCapabilityCatalog {
-        let efficiencyTriplets = [["Te04", "Te05", "Te06"], ["Te0R", "Te0S", "Te0T"]]
-        let performancePairs: [(String, [String])] = [
-            ("p-1", ["Tp00", "Tp01", "Tp02", "Tp1i", "Tp1j", "Tp1k"]),
-            ("p-2", ["Tp04", "Tp05", "Tp06", "Tp1m", "Tp1n", "Tp1o"]),
-            ("p-3", ["Tp08", "Tp09", "Tp0A", "Tp1q", "Tp1t", "Tp1u"]),
-            ("p-4", ["Tp0C", "Tp0D", "Tp0E", "Tp1v", "Tp1w", "Tp1x"]),
-            ("p-5", ["Tp0G", "Tp0H", "Tp0I", "Tp1y", "Tp1z", "Tp20"]),
-            ("p-6", ["Tp0K", "Tp0L", "Tp0M", "Tp21", "Tp22", "Tp23"]),
-            ("p-7", ["Tp0O", "Tp0P", "Tp0Q", "Tp24", "Tp25", "Tp26"]),
-            ("p-8", ["Tp0S", "Tp0T", "Tp0U", "Tp27", "Tp28", "Tp29"]),
-            ("p-9", ["Tp0W", "Tp0X", "Tp0Y", "Tp2A", "Tp2B", "Tp2C"]),
-            ("p-10", ["Tp0a", "Tp0b", "Tp0c", "Tp2D", "Tp2E", "Tp2G"])
-        ]
-        let cpuGroups = (efficiencyTriplets.enumerated().map { index, keys in
-            group("e-\(index)", .cpuCore, keys: keys, evidence: .communityMapped,
-                  reference: "iSMC M4 Pro E-core triplet; max per group",
-                  aggregation: .maximum)
-        } + performancePairs.map { id, keys in
-            group(id, .cpuCore, keys: keys, evidence: .communityMapped,
-                  reference: "iSMC M4 Pro core: bank A + bank B triplet; 40.0 parked bank is dropped",
-                  aggregation: .maximum)
-        })
-        // iSMC numbers these as separate GPU groups (GPU 3–8, 11–26), not as
-        // probe+max pairs. Keep one group per key until a dump proves a pair.
-        let gpuKeys = ["Tg04", "Tg05", "Tg0K", "Tg0L", "Tg0R", "Tg0S",
-                       "Tg0X", "Tg0Y", "Tg0d", "Tg0e", "Tg0j", "Tg0k",
-                       "Tg0y", "Tg0z", "Tg1E", "Tg1F", "Tg1U", "Tg1V",
-                       "Tg1c", "Tg1d", "Tg1k", "Tg1l"]
-        return SensorCapabilityCatalog(
-            identity: identity,
-            cpuPlan: plan(.cpuCore, cpuGroups, evidence: .communityMapped,
-                          notes: "M4 Pro two-bank P cores merged per core; E cores are Te04–06 and Te0R–T. The parked bank's 40.0 is dropped per group. Still needs a Mac16,8 load dump for final acceptance."),
-            gpuPlan: plan(.gpuCluster,
-                          singleKeyGroups(.gpuCluster, keys: gpuKeys, evidence: .communityMapped,
-                                          reference: "iSMC report-m4-pro-4 (Mac16,8) GPU groups"),
-                          evidence: .communityMap
```

**File**: `Tests/StatusTrioCoreTests/HardwareReaderTests.swift` (modified, +30/-52)
```diff
@@ -207,23 +207,6 @@ final class HardwareReaderTests: XCTestCase {
         XCTAssertEqual(SensorSMCReader.dropGatedPlaceholder(from: [58]), [58])
     }
 
-    func testM4ProParkedBankDoesNotWinTheCoreGroup() {
-        // Bank A is parked at 40.0; bank B is live. The merged core group must
-        // keep bank B, not let the parked max win.
-        let reading = SensorSMCReader.read(platform: .appleSilicon("Apple M4 Pro"),
-                                           includeTemperature: true, includeFans: false,
-                                           at: start) { key in
-            switch key {
-            case "Tp00", "Tp01", "Tp02": return 40.0
-            case "Tp1i": return 60.0
-            case "Tp1j": return 61.0
-            case "Tp1k": return 62.0
-            default: return nil
-            }
-        }
-        XCTAssertEqual(reading.cpuTemperature, 62)
-        XCTAssertEqual(reading.cpuTemperatureSource, .single)
-    }
 
     func testGPUParkedSentinelDoesNotDragTheAverage() {
         // exelban/stats#3571: an M2 Air briefly showed a ~4.6 °C GPU average
@@ -267,64 +250,43 @@ final class HardwareReaderTests: XCTestCase {
         XCTAssertFalse(keys.contains("FNum"))
     }
 
-    func testUnknownChipDoesNotGuessTemperatureKeysAndFanlessIsExplicit() {
-        var keys: [String] = []
-        let reading = SensorSMCReader.read(platform: .appleSilicon("Apple M99"), includeTemperature: true, includeFans: true, at: start) { key in
-            keys.append(key)
-            return key == "FNum" ? 0 : 50
-        }
-        XCTAssertNil(reading.cpuTemperature)
-        XCTAssertEqual(reading.fanCount, 0)
-        XCTAssertTrue(reading.fans.isEmpty)
-        XCTAssertEqual(keys, ["FNum"])
-    }
-
-    func testM5BaseMappingUsesFourSuperAndFourEfficiencyGroups() {
+    func testM5TemperatureMappingReadsSuperAndPerformanceCoresAndGPU() {
         var keys: [String] = []
         let reading = SensorSMCReader.read(platform: .appleSilicon("Apple M5"), includeTemperature: true, includeGPUTemperature: true, includeFans: false, at: start) { key in
             keys.append(key)
-            return ["Tp00": 50, "Te04": 70, "Tg04": 80, "Tg1s": 90][key]
+            return ["Tp00": 50, "Tp0K": 70, "Tp0O": 60, "Tg0U": 80, "Tg1g": 90][key]
         }
-        // Four Super cores + four Efficiency cores; the former Tp0O-Tp1E probes
-        // follow GPU load and must not be averaged as CPU cores.
-        XCTAssertEqual(keys.count, 16, "8 CPU + 8 GPU M5 base keys are probed")
-        XCTAssertTrue(keys.contains("Te04"), "M5 base has Efficiency keys")
-        XCTAssertFalse(keys.contains("Tp0O"), "GPU-following probe must not be a CPU core")
-        XCTAssertFalse(keys.contains("Tp1E"), "GPU-following probe must not be a CPU core")
-        XCTAssertEqual(reading.cpuTemperature, 60, "mean of the two readable core groups")
-        XCTAssertEqual(reading.cpuTemperatureSource, .average(2))
+        XCTAssertEqual(keys.count, 26, "18 CPU + 8 GPU M5 keys are probed")
+        XCTAssertEqual(reading.cpuTemperature, 60, "average of the three readable CPU core keys")
+        XCTAssertEqual(reading.cpuTemperatureSource, .average(3))
         XCTAssertEqual(reading.gpuTemperature, 85)
-        XCTAssertFalse(keys.contains("Tg0U"), "the base list is not the Pro/Max GPU slot list")
+        XCTAssertFalse(keys.contains("Te05"))
         XCTAssertFalse(keys.contains("Tf04"))
+        XCTAssertFalse(keys.contains("Tg0G"))
     }
 
-    func testM5ProAndMaxUseSuperTripletsAndPerformanceClusters() {
+    func testM5ProAndMaxUseTheSameMapping() {
         for chip in ["Apple M5 Pro", "Apple M5 Max"] {
             var keys: [String] = []
             let reading = SensorSMCReader.read(platform: .appleSilicon(chip), includeTemperature: true, includeFans: false, at: start) { key in
                 keys.append(key)
                 return key == "Tp00" ? 42 : nil
             }
-            // 6 Super-core triplets (18) + 2 P-cluster groups (8 probes).
-            XCTAssertEqual(keys.count, 26, "\(chip) probes 18 Super probes + 8 P-cluster probes")
+            XCTAssertEqual(keys.count, 18, "\(chip) probes the 18 M5 CPU keys")
             XCTAssertEqual(reading.cpuTemperature, 42)
-            XCTAssertEqual(reading.cpuTemperatureSource, .single)
-            XCTAssertFalse(keys.contains("Tp1E"), "Tp1E is a P-cluster aggregate, not a Super core")
         }
     }
 
-    func testM6MappingGroupsProbePairsAndExcludesSoCDieProbes() {
+    func testM6TemperatureMappingReadsCPUAndGPUKeys() {
         var keys: [String] = []
         let reading = SensorSMCReader.read(platform: .appleSilicon("Apple M6"), includeTemperature: true, includeGPUTemperature: true, includeFans: false, at: start) { key in
             keys.append(key)
             return ["Tp0j": 50, "Tp0m": 70, "Te07": 60, "Tg1e": 80, "Tg1h": 90][key]
         }
-        // 2 Super pairs + 4 Performance pairs + one E-cluster group, plus 18 GPU slots.
-   
```

**File**: `Tests/StatusTrioCoreTests/SensorCapabilityCatalogTests.swift` (modified, +0/-33)
```diff
@@ -90,41 +90,8 @@ final class SensorCapabilityCatalogTests: XCTestCase {
     }
 
 
-    func testM4ProMergesBothPBanksAndDropsBaseOnlyKeys() {
-        let catalog = SensorCapabilityCatalog.catalog(for: MachineIdentity(chipName: "Apple M4 Pro"))
-        XCTAssertEqual(catalog.cpuPlan.groups.count, 12, "2 E triplets + 10 merged P groups")
-        XCTAssertEqual(catalog.cpuPlan.groups.filter { $0.id.hasPrefix("p-") }.count, 10)
-        XCTAssertTrue(catalog.cpuPlan.keys.contains("Tp1i"))
-        XCTAssertTrue(catalog.cpuPlan.keys.contains("Tp2G"))
-        XCTAssertFalse(catalog.cpuPlan.keys.contains("Tp0V"),
-                       "Tp0V is a base-M4 group, not a Pro core")
-        XCTAssertFalse(catalog.cpuPlan.keys.contains("Tp0e"),
-                       "Tp0e is fabric on the Pro")
-        XCTAssertFalse(catalog.cpuPlan.keys.contains("Te09"))
-        XCTAssertFalse(catalog.cpuPlan.keys.contains("Te0H"))
-        XCTAssertTrue(catalog.cpuPlan.groups.allSatisfy { $0.aggregation == .maximum })
-        XCTAssertEqual(catalog.gpuPlan.groups.count, 22)
-        XCTAssertFalse(catalog.gpuPlan.keys.contains("Tf14"))
-    }
 
-    func testM5BaseAndProUseDisjointCPULayouts() {
-        let base = SensorCapabilityCatalog.catalog(for: MachineIdentity(chipName: "Apple M5"))
-        let pro = SensorCapabilityCatalog.catalog(for: MachineIdentity(chipName: "Apple M5 Pro"))
-        XCTAssertEqual(base.cpuPlan.groups.count, 8, "4 Super + 4 Efficiency groups")
-        XCTAssertTrue(base.cpuPlan.keys.contains("Te04"))
-        XCTAssertFalse(base.cpuPlan.keys.contains("Tp0O"), "GPU-following probe is not a CPU core")
-        XCTAssertEqual(pro.cpuPlan.groups.count, 8, "6 Super groups + 2 P clusters")
-        XCTAssertTrue(pro.cpuPlan.keys.contains("Tm00"))
-        XCTAssertFalse(pro.cpuPlan.keys.contains("Te04"), "M5 Pro/Max has no E-cores")
-        XCTAssertNotEqual(Set(base.gpuPlan.keys), Set(pro.gpuPlan.keys))
-    }
 
-    func testM6ExcludesSoCDieProbesFromCPU() {
-        let catalog = SensorCapabilityCatalog.catalog(for: MachineIdentity(chipName: "Apple M6"))
-        XCTAssertEqual(catalog.cpuPlan.groups.count, 7, "2 Super + 4 Performance + 1 E-cluster")
-        XCTAssertEqual(Set(catalog.cpuPlan.keys).intersection(["Te0c", "Te0h", "Te0i"]), [])
-        XCTAssertEqual(catalog.gpuPlan.keys.count, 18)
-    }
 
     func testA18ProHasItsOwnPlan() {
         let catalog = SensorCapabilityCatalog.catalog(for: MachineIdentity(chipName: "Apple A18 Pro"))
```

**File**: `docs/research/parked-40-and-complete-key-sources.md` (modified, +3/-7)
```diff
@@ -63,18 +63,14 @@
    - 同一组里 40.0 + 真实值 → 丢掉 40.0；
    - 整组都是 40.0 → 保留 40.0（不回到十几度）；
    - 单 Key 组不变。
-2. **M4 Pro 专用计划**（`SensorCapabilityCatalog.m4Pro`）：
-   - E：`Te04/05/06`、`Te0R/S/T`；
-   - P：10 个核心组，每组合并 bank A + bank B 两个三元组（如 P1 = `Tp00/01/02` + `Tp1i/1j/1k`），组内取 max，40.0 由组级规则丢弃；
-   - GPU：iSMC `report-m4-pro-4` 的 22 个独立 `Tg*` 组（不是相邻 Key 成对）；
-   - 依据：iSMC #28 + `report-m4-pro-4.txt`（Mac16,8）+ iSMC `temp.txt`。
-3. **测试**：组级 40.0 规则、M4 Pro 双 bank 合并不让停核 bank 获胜、M4 Pro 计划结构、GPU 22 组。
+2. **M2 / M4 / M5 / M6 暂不按 open-source 表覆盖**：以 #358 / 1.10.3 已验证并发布的表为准；M4 Pro 的双 bank 合并只在研究记录里保留，不进入代码。
+3. **测试**：组级 40.0 规则（`dropGatedPlaceholder`）。
 
 ## 5. 仍未解决
 
 - **全组 40.0 的 die 回退**：`TCMb/TCMz` 还没验证；目前全停核会保留 40，不会显示十几度。
 - **M4 Max / M4 Base / M2**：iSMC #41 自己说数据不足；不按“多找项目”硬凑。
-- **M5 Pro/Max `Tm*`**：iSMC 说是 P-cluster，macos-smc 实测说是 memory；冲突未解。
+- **M5 Pro/Max `Tm*`**：iSMC 说是 P-cluster，macos-smc 实测说是 memory；当前 M5 表按 #358，不读 `Tm*`，冲突留作后续。
 - **M3 Max/Pro 的 P 核标签**：iSMC #41 说只标了 9/10–12 个 P 核；我们的 12 组是“按三元组平均”，不是严格每核映射。
 
 ## 6. 参考
```

**File**: `docs/research/sensor-key-cross-check-stats-vs-ismc.md` (modified, +5/-5)
```diff
@@ -115,17 +115,17 @@ iSMC 的注释里有逐型号的 dump 和负载对比，这也是这次能把 M3
 - `m3Base` CPU：从 Stats 的 4 E 探针 + 12 `Tf*` 改为 iSMC 的 2 个 E 三元组 + 16 个 P 三元组，每组取 `.maximum`。
 - `m3Base` GPU：六对 `Tg*` 从 `.mean` 改为 `.maximum`（pair = probe+max）。
 - 组级 40.0 处理（所有 SKU）：同组有真实值时丢 40.0，整组都是 40.0 时保留（iSMC `keepReading` 语义）。
-- `m4Pro`：2 个 E 三元组 + 10 个合并双 bank 的 P 核心组，GPU 用 iSMC `report-m4-pro-4` 的 22 个独立 `Tg*` 组。
+- M2 / M4 / M5 / M6 恢复为 #358 / 1.10.3 已验证并发布的表；iSMC 的 open-source 拆分暂不覆盖已验证基线。
 - 新增/更新测试：M3 Pro/Max 计划结构、M3 Base CPU 结构、21 对 GPU 的 max 归约、M3 Air 回放/第二拍计数、占位值过滤在每组三元组上仍生效。
 - 本机 Mac15,9 空载/满载对照：`Tf*` +5–8 °C，`Tp*` +12–20 °C，确认新表跟随 P 核负载；M3 Max 上 21 对 `Tg*` 可读。
 
 ## 7. 待改（需要真机 dump 或决策）
 
-1. **M2 Base / Pro / Max**：按 iSMC SKU 标签拆表；E 用 `Te04–06` 聚合，P 用各自三元组。
+1. **M2 Base / Pro / Max**：暂不按 iSMC 拆表；以 #358 已验证表为准，等真机 dump 再讨论。
 2. **M3 Base**：已换 16 个 P 三元组 + 2 个 E 三元组；仍需要 Mac15,12/13 的负载 dump 确认 Key 可读性。
-3. **M4 Base / Max**：按 iSMC 的三元组拆表；M4 Pro 已按 iSMC #28 合并双 bank（两个 bank 交替 live，不是二选一），仍需 Mac16,8 负载验收。
-4. **GPU（M1/M2/M4 Base/Max）**：按 iSMC 的 `Tg*` 分组重建；M3 Pro/Max 和 M4 Pro 已改。DeepSeek 清单里 M4 Pro 的“相邻 Key 成对”是错的，iSMC 标的是不同 GPU 编号。
-5. **40 °C 哨兵与 die 回退**：Fanny 的做法是直接剔除 40.0，并在全核停核时回退 `TCMb/TCMz`。我们目前接受 40.0、全停核返回 nil；如果要做，需要先在 M3 Max/M4 Pro 上验证 die 传感器的可读性和数值。
+3. **M4 Base / Pro / Max**：暂不按 iSMC 拆表；以 #358 已验证表为准。iSMC #28 的“双 bank 交替”只作为后续真机验收的参考。
+4. **GPU（M1/M2/M4）**：暂不按 iSMC 重建；以 #358 已验证表为准。
+5. **40 °C 哨兵与 die 回退**：组级规则已做（同组有真实值丢 40，整组 40 保留 40）；Fanny 的 `TCMb/TCMz` die 回退仍未做，需要先在 M3 Max/M4 Pro 上验证。
 
 这些改动会改变用户看到的温度数值，建议各自单独验证/验收，不和 #422 的修复混在一起发布。逐型号的“现在 Key / 应改为 Key”完整清单见 [`sensor-key-fix-list.md`](sensor-key-fix-list.md)；40.0 与其他项目的处理见 [`parked-40-and-complete-key-sources.md`](parked-40-and-complete-key-sources.md)。
 
```

**File**: `docs/research/sensor-key-fix-list.md` (modified, +15/-12)
```diff
@@ -5,22 +5,21 @@
 > 主要依据：iSMC `src/temp.txt`；旁证：smctemp、Fanny、mectrics、本机 Mac15,9 空载/满载。
 > 置信度：**高** = 多项目一致或本机实测；**中** = iSMC 单家详细 dump；**待验证** = 需要对应真机。
 >
-> **状态（2026-12-08 实施）**：M3 Pro/Max/Ultra CPU 之前已修；本轮又修了 **M3 Base CPU**、**M3 Pro/Max/Ultra GPU**、**M3 Base GPU 的 pair 归约（max）**、**M4 Pro CPU/GPU**，并加入 **组级 40.0 停核过滤**。其余条目仍待目标机型 dump 或产品决策。
+> **状态（2026-12-08 修订）**：M3 Pro/Max/Ultra CPU、M3 Base CPU、M3 Pro/Max/Ultra GPU、M3 Base GPU pair 归约（max）已修；组级 40.0 过滤保留。**M2 / M4 / M5 / M6 按 #358 / 1.10.3 已验证并发布的表为准，本清单里的 open-source 建议不覆盖它们**；M4 Pro 的双 bank 合并暂不采用。
 
 ## 0. 总表
 
 | 型号 | CPU | GPU | 优先级 |
 | --- | --- | --- | --- |
 | M1 / Pro / Max / Ultra | 可用（probe B），可选升级 | 单键，可升级成对 | 低 |
-| M2 Base | **取错**（把第二 P bank 当 E 核） | **取错**（单键，且不是 base 的簇） | 高 |
-| M2 Pro / Max / Ultra | **部分错**（E 核标签错，缺 E 聚合） | **取错**（单键） | 高 |
+| M2 Base | 保持 #358 表（已验证） | 保持 #358 表 | — |
+| M2 Pro / Max / Ultra | 保持 #358 表（已验证） | 保持 #358 表 | — |
 | M3 Base | **已修**（iSMC Tp/Te；待真机复核） | 已对（pair 改 max） | — |
 | M3 Pro / Max / Ultra | **已修**（iSMC 三元组） | **已修**（`Tg*` 成对；待 GPU 负载复核） | — |
-| M4 Base | **取错**（Stats 混用 SKU） | **取错**（12 个单键） | 中 |
-| M4 Pro | **已修**（双 bank 合并 + 40 组级过滤） | **已修**（22 个独立 `Tg*` 组） | — |
-| M4 Max | **取错**（缺 P11–12） | **取错**（缺 Max 簇） | 中 |
-| M5 Base / Pro / Max | 保持 | 保持 | — |
-| M6 / A18 Pro | 保持 | 保持 | — |
+| M4 Base / Pro / Max | 保持 #358 表（已验证） | 保持 #358 表 | — |
+| M5 Base / Pro / Max | 保持 #358 表（已验证） | 保持 #358 表 | — |
+| M6 | 保持 #358 表（已验证） | 保持 #358 表 | — |
+| A18 Pro | 保持 | 保持 | — |
 | Intel | 保持 | 保持 | — |
 
 ## 1. 已修（M3 Pro/Max/Ultra CPU）
@@ -45,7 +44,9 @@ P（三组共用） : Tp04/05/06, Tp0C/0D/0E, Tp0K/0L/0M, Tp0R/0S/0T,
 
 本机 Mac15,9：`Tf*` 满载只涨 5–8 °C，`Tp*` 涨 12–20 °C；旧平均 60→66，新平均 72→82（空载→满载）。
 
-## 2. CPU 待修
+## 2. CPU 待修（M2/M4 建议暂不实施）
+
+> M2/M4 以 #358 / 1.10.3 已验证表为准；下面是 open-source 建议，留作后续真机验收时参考。
 
 ### M2 Base
 
@@ -126,7 +127,7 @@ P: Tp00/01/02, Tp04/05/06, Tp08/09/0A, Tp0C/0D/0E,
 
 依据：iSMC M4 Base（6 个 m4* dump）。置信度：中。
 
-### M4 Pro（已修，待 Mac16,8 负载验收）
+### M4 Pro（未实施，以 #358 为准）
 
 原实现：同 M4 Base。
 
@@ -172,7 +173,9 @@ P: Tp1i…2G（同 Pro 的 10 组）,
 
 依据：iSMC M4 Max（Mac16,9）；Fabric 1–2 在 Max 上是 P11–12。置信度：中。
 
-## 3. GPU 待修
+## 3. GPU 待修（M2/M4 建议暂不实施）
+
+> M2/M4 以 #358 / 1.10.3 已验证表为准；下面是 open-source 建议，留作后续真机验收时参考。
 
 ### M1 全系
 
@@ -257,7 +260,7 @@ Tg0C/0D, Tg0G/0H, Tg0K/0L, Tg0O/0P, Tg0U/0V,
 Tg0X/0Y, Tg0d/0e, Tg0j/0k, Tg0m/0n
 ```
 
-### M4 Pro（已修）
+### M4 Pro（未实施，以 #358 为准）
 
 改为（iSMC 的 Pro 簇；部分 SKU 缺 Key 会自动跳过）：
 
```

**File**: `docs/sensor-capability-matrix.md` (modified, +4/-6)
```diff
@@ -23,7 +23,7 @@ CPU/GPU 温度在进入平均前必须落在 **10–120 °C**。正数但落在
 
 依据：Apple Silicon 停核/电源门控的核不返回真实结温，而是返回占位值——`-4`、`0`、约 `1.5–5 °C`，或整组统一的 `40 °C`。在 M4 Pro（`Mac16,8`）上把 `~1.5–5 °C` 的占位值一起平均，会让 CPU 温度掉到约 15 °C，负载上来又跳回 40–60 °C。上游 Stats 在 CPU 模块用 `10 ≤ v ≤ 120` 过滤掉这些值（`exelban/stats` #3271、#3692，修复 commit `5de11712`）。
 
-注意：统一的 `40 °C` 停核占位值落在区间内。现在的处理是**组级**规则（对齐 iSMC）：同一组里还有真实值时丢弃 40.0，整组都是 40.0 时保留 40.0；不做全局过滤。M4 Pro 的双 bank 已合并到同一组，停核 bank 的 40.0 不会赢。全组 40.0 时的 `TCMb/TCMz` die 回退仍未做（需要真机验证 die key）。
+注意：统一的 `40 °C` 停核占位值落在区间内。现在的处理是**组级**规则（对齐 iSMC）：同一组里还有真实值时丢弃 40.0，整组都是 40.0 时保留 40.0；不做全局过滤。单 Key 组（M4/M5/M6 的现有表）不受影响；全组 40.0 时的 `TCMb/TCMz` die 回退仍未做（需要真机验证 die key）。
 
 ### 影响到的型号
 
@@ -54,11 +54,9 @@ CPU/GPU 温度在进入平均前必须落在 **10–120 °C**。正数但落在
 | M2 Base/Pro/Max/Ultra | 保留现有 12 个 `Tp*` | `Tg0f/Tg0j` | `candidate` | 现有生产表未改动，避免回归；base 与 Pro/Max 布局差异仍需负载 dump 才能定论 |
 | M3 Base（Mac15,12/13） | iSMC 的 2 个 E 三元组 + 16 个 P 三元组（每组取 `max`）；`Tf*` 不再探测 | **6 对 `Tg*`**：`Tg0O/P`、`Tg0C/D`、`Tg0W/X`、`Tg0a/b`、`Tg0i/j`、`Tg0u/v`，每组取 `max` | `candidate`（CPU）/ `communityMapped`（GPU 可读性实测） | CPU 换成 iSMC M3 Base 布局，仍需 Mac15,12/13 负载 dump 复核 16 个 P 三元组；GPU pair 是 probe+max，改用 max；`Tf*` 在 Mac15,12 全部 `KEY_INFO_FAILED`，不再探测 |
 | M3 Pro/Max/Ultra | iSMC 的 E 三元组 + 12 个 `Tp*` 三元组（每组取 `max`）；Pro 3 个 E 组，Max/Ultra 2 个 | iSMC 的 21 对 `Tg*`（同 GPU 编号成对，每组取 `max`）；`Tf*` 不再探测 | `communityMapped`（iSMC + 本机 Mac15,9：`Tf*` +5–8 °C、`Tp*` +12–20 °C；`Tg*` 可读） | CPU 已修；GPU 从 `Tf*` Fabric 换成 `Tg*` 成对（iSMC/smctemp/Fanny 一致）。仍缺 GPU 负载验证；缺失的 pair 由 capability cache 跳过 |
-| M4 Pro | **已修**：2 个 E 三元组 + 10 个 P 核心组，每组合并 bank A/B，组内取 `max` | **已修**：22 个独立 `Tg*` 组（iSMC `report-m4-pro-4`） | `communityMapped`（iSMC #28 + Mac16,8 report） | 两个 P bank 交替 live、停核 bank 读 40.0；合并后组级丢 40。仍建议用 Mac16,8 负载 dump 做最终验收 |
-| M4 Base/Max | 暂保留 Stats 的 12 个 Key（待按 SKU 重做） | 暂保留 Stats 的 12 个 Key | `candidate` | iSMC #41 明确说 M4 Max 只有 idle dump、M4 Air 还有未命名传感器；Base/Max 暂不硬凑 |
-| M5 Base | 4 个 Super 核 `Tp00/Tp04/Tp0C/Tp0G` + 4 个 E 核 `Te04/Te08/Te0C/Te0R` | `Tg04/Tg0G/Tg0K/Tg0m/Tg0p/Tg1A/Tg1g/Tg1s` | `communityMapped`（CPU）/ `candidate`（GPU） | iSMC 的 MacBook Air/Pro 负载显示 `Tp0O…Tp1E` 跟随 GPU 负载，不是 CPU 核心，已从 CPU 平均中移除 |
-| M5 Pro/Max | 6 组 Super 三探针（`Tp00…Tp0y`）+ 2 个 P-cluster（`Tm*` 子集） | `Tg08/Tg0C/Tg0O/Tg0R/Tg0U/Tg0X/Tg0a/Tg0d` | `candidate` | `Tp1E…1g` 是 P-cluster 聚合值，不作为 Super 核心；`Tm*` 的 probe→core 关系未解，按 cluster 聚合 |
-| M6（2S+4P+6E） | 2 组 Super 对 + 4 组 Performance 对 + 1 个 E-cluster（`Te07/08/09`） | 18 个 `Tg*` 单键槽位 | `candidate` / `communityMapped` | `Te0c/0e/0f/0h/0i`、`Ts00–08` 是 SoC die 探针，不是 E 核，已排除；GPU 是槽位不是 18 个核心 |
+| M4 Base/Pro/Max | 按 #358 / 1.10.3 保留 12 个 Stats Key（已验证基线） | 12 个 Stats Key（含 `Tg0J/Tg0T`） | `candidate` | 之前“部分芯片读不到”的修复已验证并发布；iSMC 的 Pro 拆分暂不覆盖这条基线，等 Mac16,8 真机验收后再讨论 |
+| M5 Base/Pro/Max | 6 Super + 12 Performance（18 个 `Tp*` 单键） | 8 个 `Tg*` 单键（`Tg0U/Tg0X/Tg0d/Tg0g/Tg0j/Tg1Y/Tg1c/Tg1g`） | `communityMapped` | #358 / 1.10.3 已验证并发布的 M5 表；读不到的 key 由能力探测跳过，未知芯片不继承 |
+| M6（2S+4P+6E） | 12 P + 6 E（18 个单键） | 12 个 `Tg*` 单键 | `communityMapped` | #358 / 1.10.3 已验证并发布的 M6 表；保留原表，不按 iSMC 的未发布布局覆盖 |
 | A18 Pro | 2 个 P 三探针 + 4 个 E 三探针 | 4 对 `Tg*` | `communityMapped` / `candidate` | 新增芯片识别；未知 A 系列（A17/A19）不会继承 A18 的映射 |
 | 未知芯片 | 空计划 | 空计划 | `unsupported` | 不猜测、不套用邻近型号 |
 
```

#### Recent Merged Pull Requests:
- **PR #421** (closed): feat(quick-actions): add desktop actions and keystroke display settings (@NingG-RY)
- **PR #420** (2026-12-07): fix(menubar): prevent network speed clipping and show low rates in B/s (@NingG-RY)
- **PR #418** (2026-12-07): feat(icon): add a full °C temperature unit option (#412) (@lingyired)
- **PR #407** (closed): feat(airpods): redesign listening controls as tracks and harden spatial confirmation (@KryptonGao)
- **PR #399** (2026-11-26): fix(settings): 补齐 CoreSettingsProvider 映射并加固开发 Profile (@lingyired)
- **PR #394** (2026-11-25): feat(settings): 设置语义基础设施（Settings Semantic Infrastructure） (@lingyired)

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

## X. sensors): use iSMC M3 GPU pairs and M3 Base Tp/Te triplets

**RULE**:
When implementing operations in `Sources/StatusTrioCore/Monitoring/SensorCapabilityCatalog.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lingyired/status-trio. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `64277fcc`: sensors): use iSMC M3 GPU pairs and M3 Base Tp/Te triplets. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Sources/StatusTrioCore/Monitoring/SensorCapabilityCatalog.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
                  reference: "Mac15,12 M3 Air owner dump: all 12 Tg* readable, second probe +4.40 °C; pair = probe+max, take the max",
                  aggregation: .maximum)
        }
        // iSMC's M3 Base layout: 16 P-core triplets for the four P cores, and
        // two E clusters (Te04/05/06, Te0K/0L/0M). Stats' Tf* CPU table is a
        // fabric block and most of it is absent on Mac15,12.
        let performanceTriplets = [
            ["Tp00", "Tp01", "Tp02"], ["Tp04", "Tp05", "Tp06"],
            ["Tp08", "Tp09", "Tp0A"], ["Tp0C", "Tp0D", "Tp0E"],
            ["Tp0G", "Tp0H", "Tp0I"], ["Tp0K", "Tp0L", "Tp0M"],
            ["Tp0O", "Tp0P", "Tp0Q"], ["Tp0S", "Tp0T", "Tp0U"],
            ["Tp0W", "Tp0X", "Tp0Y"], ["Tp0a", "Tp0b", "Tp0c"],
            ["Tp0e", "Tp0f", "Tp0g"], ["Tp0i", "Tp0j", "Tp0k"],
            ["Tp0m", "Tp0n", "Tp0o"], ["Tp0q", "Tp0r", "Tp0s"],
            ["Tp0u", "Tp0v", "Tp0w"], ["Tp0y", "Tp0z", "Tp10"]
        ]
        let efficiencyTriplets = [["Te04", "Te05", "Te06"], ["Te0K", "Te0L", "Te0M"]]
        let cpuGroups = (efficiencyTriplets + performanceTriplets).enumerated().map { index, keys in
            group("m3-base-\(index)", .cpuCore, key
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
                  reference: "Mac15,12 M3 Air owner dump: all 12 Tg* readable, second probe +4.40 °C; pair representative not load-verified")
        let cpuKeys = ["Te05", "Te0L", "Te0P", "Te0S",
                       "Tf04", "Tf09", "Tf0A", "Tf0B", "Tf0D", "Tf0E",
                       "Tf44", "Tf49", "Tf4A", "Tf4B", "Tf4D", "Tf4E"]
            cpuPlan: plan(.cpuCore,
                          singleKeyGroups(.cpuCore, keys: cpuKeys, evidence: .candidate,
                                          reference: "Existing M3 CPU table; Te05 verified on Mac15,12"),
                          evidence: .candidate,
                          notes: "On Mac15,12 only Te05 has been confirmed; the Tf* CPU fabric keys may be absent. The M3 base Tp* P-core layout is documented by iSMC but not loaded-tested here."),
                          notes: "Six Tg* probe pairs from the M3 Air dump; each pair is one GPU zone. Readability is measured, but which probe best represents the zone still needs a loaded comparison. Tf14/Tf18/Tf19/Tf1A/Tf24/Tf28/Tf29/Tf2A are KEY_INFO_FAILED on this SKU and are not probed."),
        let gpuKeys = ["Tf14", "Tf18", "Tf19", "Tf1A", "Tf24", "Tf28", "Tf29", "Tf2A"]

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `64277fcc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
