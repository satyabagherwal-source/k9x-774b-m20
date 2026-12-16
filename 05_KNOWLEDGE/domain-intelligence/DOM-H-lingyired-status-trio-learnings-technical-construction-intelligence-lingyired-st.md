# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: lingyired-status-trio-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lingyired-status-trio-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T05:05:55.264Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lingyired-status-trio-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lingyired-status-trio-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T05:05:55.264Z`  
> **Learning ID**: `LEARN-EVO-lingyired-status-trio-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lingyired-status-trio-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lingyired-status-trio-learnings.md`  
> **Source**: github ([https://github.com/lingyired/status-trio](https://github.com/lingyired/status-trio))  
> **Source Version**: `066c15c4`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T05:05:34.821Z  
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
> **Harvest Timestamp**: 2026-12-16T05:05:34.816Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lingyired/status-trio`
- **Description**: Status Trio — a native macOS app that combines Wi-Fi, battery, and volume into one compact, configurable status icon for the menu bar, the Dock, or both, inspired by the iPhone Duo combined status bar.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2424 stars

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
        installIconInstanceEnvironment()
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
            settings: se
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
- **Issue #429** (2026-12-10): **[Bug] 系统监控设置里的下拉框点击没反应（CPU/GPU 圆环中间、内存占用、SSD）**
  *Symptoms*: ## 现象 用户反馈：系统监控设置页里，图示的几个下拉框（CPU 圆环中间、GPU 圆环中间、内存占用、SSD）点击后没有反应，无法展开选择。  ## 期望 点击下拉框能正常展开并切换选项，设置即时生效。  ## 需要补充的信息 - 四个下拉框都点不动，还是只有某一个？ - Status Trio 版本与 macOS 版本； - 是鼠标点击无反应，还是键盘/空格可以操作？ - 窗口滚动、调整大小或重新打开设置后是否恢复； - 截图或录屏。  ## 影响 用户无法修改圆环中间显示内容和内存/SSD 的已占用/剩余显示方式。
  **Post-Mortem & Fix Analysis**:
  > 补充确认：**四个下拉框全部点不动**，点击后完全不会弹出选项菜单。  还需要用户提供： - Status Trio 版本 + macOS 版本； - 是否从升级某个版本后开始出现（之前正常吗）； - 用键盘（Tab 聚焦后空格/回车）能否打开； - 是否只在「系统监控」页出现，其它页面的下拉（如设置里的选择框）正常吗。
  > 补充环境：macOS **27.3 RC**，四个下拉框均点击无反应、不弹出菜单。

- **Issue #427** (2026-12-10): **[Bug] 打开 Status Trio 时偶发外接显示器黑屏并从系统中消失**
  *Symptoms*: ## [Bug] 打开 Status Trio 时偶发外接显示器黑屏并从系统中消失  ### 设备及使用环境  - **设备型号：** MacBook Air M4（24GB RAM + 512GB SSD） - **操作系统：** macOS 27 - **使用模式：** 合盖模式（Clamshell Mode） - **外接显示器：** 两台 24 英寸 1080P 显示器，其中一台为华为 SSN-24BZ - **连接方式：** 通过两个 USB-C 接口分别转 HDMI 连接显示器  ### 问题描述  在使用 Status Trio 的过程中，遇到了一个比较奇怪的偶发性问题。  在上述双外接显示器的使用环境下，有时打开 Status Trio 后，华为 SSN-24BZ 显示器会突然黑屏，同时 macOS 也完全无法检测到该显示器，而不仅仅是画面无法正常显示。  ### 已尝试的排查方式  - 更换 USB-C 转 HDMI 转接头 - 更换扩展坞（Hub） - 重启 MacBook  以上操作均未能解决问题，目前也尚未找到明确的触发条件及有效的恢复方式。  ### 补充说明  由于双显示器是日常办公的刚需，出于对工作环境稳定性的考虑，目前已暂时卸载 Status Trio。  暂时无法确认该问题是否由 Status Trio 直接引起，也不排除是 macOS、显示器或其他兼容性问题，因此先提交此 Issue 作为记录。  如果后续有其他用户反馈类似现象，希望开发者可以将这一情况纳入排查范围，关注软件与 macOS 合盖模式及多显示器环境之间是否存在潜在的兼容性问题。  感谢开发者的付出，希望这条反馈能够为后续的问题排查提供一些参考。
  **Post-Mortem & Fix Analysis**:
  > 仅在打开 Status Trio 的时候会吗？我后续会排查一下
  > 感谢反馈，也谢谢你把设备和使用环境写得很清楚。  我们先把显示相关代码过了一遍：Status Trio 不会改分辨率、镜像、输入源或显示模式，唯一会碰外接显示器链路的是 DDC/CI（亮度 VCP `0x10`、音量 VCP `0x62`）。另外合盖时有一个 `pmset displaysleepnow`，但它只在「合盖 + 合盖不睡眠已激活 + 系统确认只有内建屏在线」时才执行，两台外接屏在线时不会跑。  目前有两个可能自动发 DDC 的路径：  1. 当前默认音频输出是外接显示器时，音量会从启动起每 10 秒轮询一次 DDC（面板关着也轮询）。 2. 面板里启用了「亮度」区，或打开设置里的亮度页时，会对每台外接屏每 2 秒读一次亮度。  DDC 探测在部分显示器、转接器上确实可能造成反复断连（例如 OnlySwitch 就因此把 DDC 改成了默认关闭）。所以想请你帮忙抓一份日志，确认黑屏前后有没有我们的 DDC 操作。  请在 Terminal 里运行下面这段，会导出最近 7 天到桌面一个 txt 文件（跑完 Finder 会选中它），然后把 txt 拖进这个 issue：  ```bash OUT="$HOME/Desktop/StatusTrio-display-$(date +%Y%m%d-%H%M).txt" {   echo "===== 导出时间 ====="; date   echo; echo "===== macOS ====="; sw_vers   echo; echo "===== 显示器 ====="; system_profiler SPDisplaysDataType 2>/dev/null   echo; echo "===== 默认音频输出 ====="; system_profiler SPAudioDataType 2>/dev/null | sed -n '1,25p'   echo; echo "===== Status Trio DDC / 显示相关日志（最近 7 天）====="   log show --last 7d --info --style compact --predicate 'subsystem == "com.lingsmbp.StatusTrio" AND (category == "DDCTa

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

### Incident Patch 1: `368d3682` (2026-12-15)
**Commit Message**: fix(battery): bound blocking reads after timeouts

**File**: `Sources/StatusTrioCore/Monitoring/BatteryMonitor.swift` (modified, +70/-26)
```diff
@@ -43,6 +43,14 @@ private final class BatteryCallbackContext: @unchecked Sendable {
     }
 }
 
+private final class BatteryReadResources: @unchecked Sendable {
+    let reader: any BatteryReadingProviding
+
+    init(reader: any BatteryReadingProviding) {
+        self.reader = reader
+    }
+}
+
 final class IOPSBatteryReader: BatteryReadingProviding {
     /// `IOPSCopyPowerSourcesInfo` is synchronous IPC to `powerd`; a wedged
     /// powerd after sleep must not freeze the menu-bar process's main thread.
@@ -133,7 +141,14 @@ final class BatteryMonitor: BatteryMonitoring {
     /// block cannot be cancelled.
     private var readQueue = DispatchQueue(label: "StatusTrio.Battery.read", qos: .utility)
     private let readWatchdog: ReadWatchdog
-    private var readInFlight = false
+    private static let maxOutstandingReads = 2
+    /// The number of blocking reads whose threads have not returned yet.
+    /// Timing a read out does not release its slot: the abandoned call may
+    /// still be alive inside the system API.
+    private var outstandingReadCount = 0
+    /// The token whose result may still be published. A timed-out read clears
+    /// this without freeing its slot, so its late result is dropped.
+    private var currentReadToken: UInt64?
     private var refreshPending = false
     private var readToken: UInt64 = 0
     nonisolated(unsafe) private var runLoopSource: CFRunLoopSource?
@@ -237,6 +252,8 @@ final class BatteryMonitor: BatteryMonitoring {
         guard lifecycle != .stopped else { return }
         lifecycle = .stopped
         readWatchdog.cancel()
+        currentReadToken = nil
+        refreshPending = false
         teardownNotifications()
         continuation.finish()
     }
@@ -248,40 +265,61 @@ final class BatteryMonitor: BatteryMonitoring {
             return
         }
         // A wedged `powerd` makes `IOPSCopyPowerSourcesInfo` block forever.
-        // Coalesce bursts, keep one read in flight, and let the watchdog
-        // abandon a stuck read instead of freezing the main actor.
-        guard !readInFlight else {
+        // Coalesce bursts and keep at most one current read plus one
+        // replacement whose predecessor timed out. A slot stays occupied until
+        // its blocking call actually returns, so repeated timeouts cannot grow
+        // an unbounded number of stuck driver threads.
+        guard currentReadToken == nil, outstandingReadCount < Self.maxOutstandingReads else {
             refreshPending = true
             return
         }
-        readInFlight = true
+        startBlockingRead()
+    }
+
+    private func startBlockingRead() {
+        guard lifecycle != .stopped, currentReadToken == nil,
+              outstandingReadCount < Self.maxOutstandingReads else {
+            if lifecycle != .stopped { refreshPending = true }
+            return
+        }
         readToken &+= 1
         let token = readToken
+        currentReadToken = token
+        outstandingReadCount += 1
         let readQueue = self.readQueue
+        let resources = BatteryReadResources(reader: reader)
         readWatchdog.arm { [weak self] in
             self?.abandonTimedOutRead(token: token)
         }
-        readQueue.async { [weak self] in
-            guard let self else { return }
-            let reading = self.reader.read()
+        readQueue.async { [weak self, resources] in
+            let reading = resources.reader.read()
             Task { @MainActor [weak self] in
-                // A completion that arrives after the read was declared stuck
-                // belongs to a retired token and must not release the latch of
-                // the read that replaced it.
-                guard let self, token == self.readToken else { return }
-                self.readWatchdog.cancel()
-                guard self.lifecycle != .stopped else { return }
-                self.readWatchdog.recordSuccess()
-                self.readInFlight = false
-                self.apply(reading)
-                if self.refreshPending {
-                    self.refreshPending = false
-                    self.refresh()
-                }
+                self?.completeBlockingRead(token: token, reading: reading)
             }
         }
     }
 
+    private func completeBlockingRead(token: UInt64, reading: BatteryReading?) {
+        outstandingReadCount = max(0, outstandingReadCount - 1)
+        guard token == currentReadToken else {
+            drainPendingRefreshIfPossible()
+            return
+        }
+        currentReadToken = nil
+        readWatchdog.cancel()
+        guard lifecycle != .stopped else { return }
+        readWatchdog.recordSuccess()
+        apply(reading)
+        drainPendingRefreshIfPossible()
+    }
+
+    private func drainPendingRefreshIfPossible() {
+        guard lifecycle != .stopped, refreshPending else { return }
+        guard currentReadToken == nil, outstandingReadCount < Self.maxOutstandingReads else { ret
```

**File**: `Tests/StatusTrioCoreTests/BatteryMonitorTests.swift` (modified, +258/-0)
```diff
@@ -564,6 +564,138 @@ final class BatteryMonitorTests: XCTestCase {
         XCTAssertEqual(value?.chargeLimitPercent, 90)
     }
 
+    // MARK: - Bounded concurrent reads
+
+    func testTimedOutReadsCapOutstandingThreadsAndCoalesceRefreshes() async {
+        let reader = ControlledBlockingBatteryReader()
+        let sleeper = ManualReadTimeoutSleep()
+        let monitor = BatteryMonitor(
+            reader: reader,
+            lowPowerModeProvider: { false },
+            iopsRunLoopSourceFactory: { _, _ in nil },
+            readTimeout: .seconds(1),
+            readTimeoutSleep: { try await sleeper.sleep($0) }
+        )
+        defer {
+            monitor.stop()
+            sleeper.cancelAll()
+            reader.releaseAll()
+        }
+
+        monitor.start()
+        await waitUntil { reader.started == 1 && sleeper.armed == 1 }
+
+        sleeper.fireNext()
+        await waitUntil { reader.started == 2 && sleeper.armed == 2 }
+        XCTAssertEqual(reader.peak, 2)
+
+        monitor.refresh()
+        monitor.refresh()
+        NotificationCenter.default.post(name: .NSProcessInfoPowerStateDidChange, object: nil)
+        try? await Task.sleep(for: .milliseconds(15))
+
+        sleeper.fireNext()
+        await waitUntil { sleeper.armed == 2 }
+        monitor.refresh()
+        monitor.recover()
+        NotificationCenter.default.post(name: .NSProcessInfoPowerStateDidChange, object: nil)
+        try? await Task.sleep(for: .milliseconds(25))
+
+        XCTAssertEqual(
+            reader.started,
+            2,
+            "two timed-out reads must saturate the cap instead of starting a third"
+        )
+        XCTAssertEqual(reader.peak, 2)
+
+        reader.release(at: 0, with: makeReading(percentage: 10))
+        await waitUntil { reader.started == 3 && sleeper.armed == 3 }
+        XCTAssertEqual(reader.peak, 2)
+
+        reader.release(at: 0, with: makeReading(percentage: 11))
+        try? await Task.sleep(for: .milliseconds(25))
+        XCTAssertEqual(
+            reader.started,
+            3,
+            "one freed slot must serve only one coalesced pending refresh"
+        )
+
+        reader.releaseAll(with: makeReading(percentage: 70))
+        await waitUntil { reader.active == 0 }
+        monitor.stop()
+    }
+
+    func testNewerReadingIsNotOverwrittenByLateOlderRead() async {
+        let reader = ControlledBlockingBatteryReader()
+        let sleeper = ManualReadTimeoutSleep()
+        let monitor = BatteryMonitor(
+            reader: reader,
+            lowPowerModeProvider: { false },
+            iopsRunLoopSourceFactory: { _, _ in nil },
+            readTimeout: .seconds(1),
+            readTimeoutSleep: { try await sleeper.sleep($0) }
+        )
+        let collector = BatteryUpdateCollector(monitor.updates)
+        defer {
+            monitor.stop()
+            collector.stop()
+            sleeper.cancelAll()
+            reader.releaseAll()
+        }
+
+        monitor.start()
+        await waitUntil { reader.started == 1 && sleeper.armed == 1 }
+        sleeper.fireNext()
+        await waitUntil { reader.started == 2 && sleeper.armed == 2 }
+
+        reader.release(at: 1, with: makeReading(percentage: 80))
+        await waitUntil { collector.values.last?.percentage == 80 }
+
+        reader.release(at: 0, with: makeReading(percentage: 20))
+        try? await Task.sleep(for: .milliseconds(30))
+        await drainMainActorTasks()
+
+        XCTAssertEqual(collector.values.map(\.percentage), [80])
+        XCTAssertEqual(reader.started, 2)
+    }
+
+    func testStopPreventsNewReadsAndDropsLateResults() async {
+        let reader = ControlledBlockingBatteryReader()
+        let sleeper = ManualReadTimeoutSleep()
+        let monitor = BatteryMonitor(
+            reader: reader,
+            lowPowerModeProvider: { false },
+            iopsRunLoopSourceFactory: { _, _ in nil },
+            readTimeout: .seconds(1),
+            readTimeoutSleep: { try await sleeper.sleep($0) }
+        )
+        let collector = BatteryUpdateCollector(monitor.updates)
+        defer {
+            monitor.stop()
+            collector.stop()
+            sleeper.cancelAll()
+            reader.releaseAll()
+        }
+
+        monitor.start()
+        await waitUntil { reader.started == 1 && sleeper.armed == 1 }
+        sleeper.fireNext()
+        await waitUntil { reader.started == 2 && sleeper.armed == 2 }
+
+        monitor.refresh()
+        monitor.stop()
+        monitor.refresh()
+        sleeper.fireNext()
+
+        reader.release(at: 0, with: makeReading(percentage: 20))
+        reader.releaseAll(with: makeReading(percentage: 80))
+        try? await Task.sleep(for: .milliseconds(30))
+        await drainMainActorTasks()
+
+        XCTAssertEqual(reader.started, 2)
+        XCTAssertTrue(collector.values.isEmpty)
+    }
+
     private func makeReading(percentage: Int) -> BatteryReading {
         BatteryReading(
             currentCa
```

---

### Incident Patch 2: `1ccdb87c` (2026-12-15)
**Commit Message**: fix(hardware): keep CPU frequency visible and weight it by core count

Show the cached estimate while a frequency read is missing or stale instead of flashing a dash, and derive the single displayed clock from the E/P/S core counts so it matches the chip-wide figure (about 3.5 GHz on a 12P+4E M3 Max) rather than the P-cluster peak.

**File**: `Sources/StatusTrioCore/MenuBar/MenuBarMetricValueProvider.swift` (modified, +7/-1)
```diff
@@ -200,7 +200,13 @@ struct MenuBarMetricValueProvider: MenuBarMetricValueProviding {
             }
             let sample = hardware.samples[hardwareID]
             let availability = sample?.availability ?? .collecting
-            guard availability == .measured, let value = sample?.value else {
+            // A CPU frequency estimate stays readable as a cached value: the
+            // next 5 s read may be late or reset, and "--" in between is worse
+            // than the last estimate. Everything else still requires a fresh read.
+            let cachedFrequency = hardwareID == .cpuFrequency
+                && availability == .stale
+                && (sample.map { Date().timeIntervalSince($0.sampledAt) <= HardwareMetricSample.cacheLifetime } ?? false)
+            guard availability == .measured || cachedFrequency, let value = sample?.value else {
                 return MenuBarMetricReading(text: Self.dash, value: nil, availability: availability)
             }
             return MenuBarMetricReading(
```

**File**: `Sources/StatusTrioCore/Monitoring/CPUFrequencyReader.swift` (modified, +81/-4)
```diff
@@ -1,4 +1,5 @@
 import CoreFoundation
+import Darwin
 import Foundation
 import IOKit
 
@@ -44,12 +45,23 @@ struct CPUFrequencyReading: Equatable, Sendable {
     var efficiencyGHz: Double?
     var performanceGHz: Double?
     var superGHz: Double?
+    /// Core-count-weighted average across every readable cluster, i.e. the one
+    /// number the menu bar shows. Detail views keep the per-cluster fields.
+    var overallGHz: Double? = nil
     var sampledAt: Date
 
     /// IOReport residency is always an estimate, recorded so the UI can label it.
     var isEstimated: Bool { true }
 }
 
+/// Physical core counts per cluster type, used to weight the per-cluster
+/// averages into one chip-wide estimate (the same shape Stats reports).
+struct CPUClusterCoreCounts: Equatable, Sendable {
+    var efficiency: Double = 0
+    var performance: Double = 0
+    var superCluster: Double = 0
+}
+
 /// Owns the IOReport subscription for CPU complex performance states. Lives on
 /// the sampler's utility queue; nothing here blocks (no fixed sleep) — each read
 /// diffs against the previous tick's sample, so a 2–5 s cadence costs one cheap
@@ -267,10 +279,75 @@ final class CPUFrequencyReader: @unchecked Sendable {
         let superFrequency = Self.averageFrequency(for: grouped[.superCluster] ?? [],
                                                    tables: frequencyTables,
                                                    preferHighestPeak: true)
-        return CPUFrequencyReading(efficiencyGHz: efficiency,
-                                   performanceGHz: performance,
-                                   superGHz: superFrequency,
-                                   sampledAt: date)
+        return CPUFrequencyReading(
+            efficiencyGHz: efficiency,
+            performanceGHz: performance,
+            superGHz: superFrequency,
+            overallGHz: Self.overallFrequency(efficiency: efficiency,
+                                             performance: performance,
+                                             superCluster: superFrequency,
+                                             coreCounts: Self.hardwareCoreCounts),
+            sampledAt: date)
+    }
+
+    /// Core-count-weighted mean of the cluster averages. E and P cores do not
+    /// share a clock domain, so a plain P-first pick overstates the chip: on a
+    /// 12P+4E M3 Max it reports the P clock (~4 GHz) while the whole chip sits
+    /// around 3.5 GHz. Counts come from `hw.perflevel*`, which macOS exposes per
+    /// core type; when no count is known the old P-first fallback is kept.
+    static func overallFrequency(efficiency: Double?, performance: Double?,
+                                 superCluster: Double?,
+                                 coreCounts: CPUClusterCoreCounts) -> Double? {
+        let entries: [(value: Double?, count: Double)] = [
+            (efficiency, coreCounts.efficiency),
+            (performance, coreCounts.performance),
+            (superCluster, coreCounts.superCluster)
+        ]
+        var weighted = 0.0
+        var total = 0.0
+        for entry in entries {
+            guard let value = entry.value, value.isFinite, value > 0, entry.count > 0 else {
+                continue
+            }
+            weighted += value * entry.count
+            total += entry.count
+        }
+        if total > 0 { return weighted / total }
+        return performance ?? efficiency ?? superCluster
+    }
+
+    /// Resolved once: core topology does not change while the app runs.
+    private static let hardwareCoreCounts: CPUClusterCoreCounts = {
+        var counts = CPUClusterCoreCounts()
+        for index in 0..<8 {
+            guard let name = sysctlString("hw.perflevel\(index).name"),
+                  let cores = sysctlInt("hw.perflevel\(index).physicalcpu"),
+                  cores > 0 else { break }
+            let count = Double(cores)
+            if name.localizedCaseInsensitiveContains("Efficiency") {
+                counts.efficiency += count
+            } else if name.localizedCaseInsensitiveContains("Super") {
+                counts.superCluster += count
+            } else if name.localizedCaseInsensitiveContains("Performance") {
+                counts.performance += count
+            }
+        }
+        return counts
+    }()
+
+    private static func sysctlString(_ name: String) -> String? {
+        var size = 0
+        guard sysctlbyname(name, nil, &size, nil, 0) == 0, size > 0 else { return nil }
+        var buffer = [CChar](repeating: 0, count: size)
+        guard sysctlbyname(name, &buffer, &size, nil, 0) == 0 else { return nil }
+        return String(cString: buffer)
+    }
+
+    private static func sysctlInt(_ name: String) -> Int? {
+        var value: Int32 = 0
+        var size = MemoryLayout<Int32>.size
+        guard sysctlbyname(name, &value, &size, nil, 0) == 0 else { return nil }
+        return Int(value)
     }
 
     private static func resolvedT
```

**File**: `Sources/StatusTrioCore/Monitoring/HardwareMetricsModels.swift` (modified, +5/-2)
```diff
@@ -356,8 +356,11 @@ struct HardwareMetricsSnapshot: Equatable, Sendable {
             copy.memoryPressure = nil
         }
         if let frequency = cpuFrequency {
+            // Frequency is a cached estimate shown until a new read lands; the
+            // sample carries its own freshness, so the raw value may survive the
+            // short freshness window without being presented as live telemetry.
             let age = now.timeIntervalSince(frequency.sampledAt)
-            if age < -HardwareMetricSample.freshRange.upperBound || age > HardwareMetricSample.freshRange.upperBound {
+            if age < -HardwareMetricSample.cacheLifetime || age > HardwareMetricSample.cacheLifetime {
                 copy.cpuFrequency = nil
             }
         }
@@ -404,4 +407,4 @@ enum HardwareMetricFamily: Hashable, Sendable, CaseIterable {
         }
         return result
     }
-}
\ No newline at end of file
+}
```

**File**: `Sources/StatusTrioCore/Monitoring/HardwareMetricsService.swift` (modified, +11/-0)
```diff
@@ -856,6 +856,14 @@ final class HardwareMetricsService: ObservableObject {
             }
             for (id, sample) in snapshot.samples where self.isRequested(id) {
                 if !memoryIsCurrent, Self.memoryUsageMetricIDs.contains(id) { continue }
+                if id == .cpuFrequency, sample.value == nil,
+                   let existing = merged.samples[id], existing.value != nil,
+                   date.timeIntervalSince(existing.sampledAt) <= HardwareMetricSample.cacheLifetime {
+                    // A frequency read that produced no value (baseline after a
+                    // reset, or a transient IOReport miss) must not blank the
+                    // last estimate; keep it until the cache lifetime ends.
+                    continue
+                }
                 if sample.availability == .collecting, sample.value == nil,
                    let existing = merged.samples[id],
                    existing.availability == .measured
@@ -886,6 +894,9 @@ final class HardwareMetricsService: ObservableObject {
                         detail.frequency = frequency
                         merged.cpuDetail = detail
                     }
+                } else if let existing = merged.cpuFrequency,
+                          date.timeIntervalSince(existing.sampledAt) <= HardwareMetricSample.cacheLifetime {
+                    // Keep the last estimate instead of flashing "--".
                 } else {
                     merged.cpuFrequency = nil
                     if var detail = merged.cpuDetail {
```

**File**: `Sources/StatusTrioCore/Monitoring/HardwareSampler.swift` (modified, +6/-3)
```diff
@@ -418,10 +418,13 @@ final class HardwareSampler: @unchecked Sendable {
                     value: value, unit: .percent, sampledAt: cpu?.sampledAt ?? date, source: .mach,
                     availability: value != nil ? .measured : (isFirstCPURead ? .collecting : .temporarilyUnavailable))
             case .cpuFrequency:
+                // One chip-wide number: the core-count-weighted average when the
+                // reader could compute it, otherwise the old P-first fallback.
                 let value = cpuFrequency.flatMap { reading in
-                    [reading.performanceGHz, reading.efficiencyGHz, reading.superGHz]
-                        .compactMap { $0 }
-                        .first
+                    reading.overallGHz
+                        ?? [reading.performanceGHz, reading.efficiencyGHz, reading.superGHz]
+                            .compactMap { $0 }
+                            .first
                 }
                 snapshot.samples[id] = HardwareMetricSample(
                     value: value, unit: .none, sampledAt: cpuFrequency?.sampledAt ?? date,
```

**File**: `Sources/StatusTrioCore/Presentation/Icon/Behavior/HardwareRingMapper.swift` (modified, +18/-6)
```diff
@@ -331,8 +331,7 @@ enum HardwareRingMapper {
             let scale = topValueTextScale(for: sample.unit) * configuration.topMarkerScale
             let color = topMarkerColor(for: metric, configuration: configuration,
                                        metricColors: metricColors)
-            if sample.availability == .measured, sample.isFresh(at: now),
-               let value = sample.value, value.isFinite {
+            if let value = displayValue(for: metric, sample: sample, at: now) {
                 return .text(IconTextState(text: formattedValue(value, unit: sample.unit,
                                                                 temperatureUnitStyle: configuration.temperatureUnitStyle),
                                            color: color, scale: scale))
@@ -517,14 +516,12 @@ enum HardwareRingMapper {
         let text: String
         if metric == .cpuFrequency {
             // Same compact estimated clock as the CPU ring centre ("3.5G").
-            if sample.availability == .measured, sample.isFresh(at: now),
-               let value = sample.value, value.isFinite, value > 0 {
+            if let value = displayValue(for: metric, sample: sample, at: now), value > 0 {
                 text = String(format: "%.1fG", value)
             } else {
                 text = "--"
             }
-        } else if sample.availability == .measured, sample.isFresh(at: now),
-           let value = sample.value, value.isFinite {
+        } else if let value = displayValue(for: metric, sample: sample, at: now) {
             text = formattedValue(value, unit: sample.unit,
                                   temperatureUnitStyle: configuration.temperatureUnitStyle)
         } else {
@@ -551,6 +548,21 @@ enum HardwareRingMapper {
 
     // MARK: - Helpers
 
+    /// The value a surface may draw right now. A fresh measured sample qualifies
+    /// for every metric; a CPU frequency estimate also stays visible while it is
+    /// a cached (stale) reading, because dropping it between two 5 s reads only
+    /// flashes "--" without any new information.
+    static func displayValue(for metric: HardwareMonitorMetric,
+                             sample: HardwareMetricSample, at now: Date) -> Double? {
+        guard let value = sample.value, value.isFinite else { return nil }
+        if sample.availability == .measured, sample.isFresh(at: now) { return value }
+        guard metric == .cpuFrequency, sample.availability == .stale,
+              now.timeIntervalSince(sample.sampledAt) <= HardwareMetricSample.cacheLifetime else {
+            return nil
+        }
+        return value
+    }
+
     static func sample(for metric: HardwareMonitorMetric, in snapshot: HardwareMetricsSnapshot,
                        auxiliary: [HardwareMonitorMetric: HardwareMetricSample] = [:]) -> HardwareMetricSample {
         if let extra = auxiliary[metric] { return extra }
```

**File**: `Sources/StatusTrioCore/UI/MenuBarIconPreviewGrid.swift` (modified, +2/-1)
```diff
@@ -326,7 +326,8 @@ struct HardwareRingStrip: View {
     /// Compact estimated CPU clock for the ring center, e.g. "3.2G".
     private func frequencyText() -> String {
         guard let frequency = hardware.snapshot.cpuFrequency else { return "--" }
-        let value = frequency.performanceGHz ?? frequency.efficiencyGHz ?? frequency.superGHz
+        let value = frequency.overallGHz
+            ?? frequency.performanceGHz ?? frequency.efficiencyGHz ?? frequency.superGHz
         guard let value, value.isFinite, value > 0 else { return "--" }
         return String(format: "%.1fG", value)
     }
```

**File**: `Tests/StatusTrioCoreTests/CPUFrequencyReaderTests.swift` (modified, +17/-0)
```diff
@@ -28,6 +28,23 @@ struct CPUFrequencyReaderTests {
         #expect(decoded == [1_020, 1_320, 1_704, 2_088, 2_484, 2_568])
     }
 
+    @Test func weightsClusterAveragesByPhysicalCoreCount() {
+        let counts = CPUClusterCoreCounts(efficiency: 4, performance: 12, superCluster: 0)
+        let overall = CPUFrequencyReader.overallFrequency(efficiency: 2.0,
+                                                         performance: 4.0,
+                                                         superCluster: nil,
+                                                         coreCounts: counts)
+        #expect(overall == 3.5)
+    }
+
+    @Test func keepsPerformanceFallbackWhenCoreCountsAreUnknown() {
+        let overall = CPUFrequencyReader.overallFrequency(efficiency: 2.0,
+                                                         performance: 3.5,
+                                                         superCluster: nil,
+                                                         coreCounts: CPUClusterCoreCounts())
+        #expect(overall == 3.5)
+    }
+
     @Test func decodesKilohertzEncodedTablesFromM4AndM5() throws {
         let m4Efficiency = try #require(CPUFrequencyReader.decodeFrequencyTable(
             voltageTable([912_000, 1_044_000, 1_200_000, 1_476_000,
```

---

### Incident Patch 3: `ce1366d1` (2026-12-15)
**Commit Message**: fix(sleep-control): keep lost-protection notice after cleanup

**File**: `Sources/StatusTrioCore/Monitoring/SleepControlController.swift` (modified, +0/-1)
```diff
@@ -1125,7 +1125,6 @@ final class SleepControlController: ObservableObject {
             lidExternalOwnerNames = []
             lidPendingRecovery = false
             lidDisableAttempts = 0
-            lidProtectionLost = false
             cancelLidReassertState()
             cancelLidTimer()
             clearLidErrorMessageIfOwned()
```

**File**: `Tests/StatusTrioCoreTests/SleepControlExternalResetTests.swift` (modified, +71/-0)
```diff
@@ -1039,4 +1039,75 @@ final class SleepControlExternalResetTests: XCTestCase {
         XCTAssertNil(control.notice)
         control.stop()
     }
+
+    // MARK: - Task 7: cleanup must not clear a lost-protection notice
+
+    func testAutoCleanupAfterLostReassertKeepsProtectionLostUntilReenabled() async {
+        let client = ExternalResetClient()
+        let owner = ExternalResetOwnership()
+        let control = make(
+            client: client,
+            owner: owner,
+            notifications: ManualPowerManagementNotifications(),
+            wakeCenter: NotificationCenter(),
+            clock: ExternalResetClock(Date(timeIntervalSince1970: 1_000_000)),
+            recoveryRetryDelay: 0
+        )
+        await startOwnedLidSleep(control)
+
+        client.setLandSetAndThrowOnce()
+        client.setFailReadOnCall(5)
+        client.setSuspendSetOnCall(3)
+        client.externalSet(false)
+        control.updatePowerState(battery: battery(connected: false, percentage: 99))
+
+        await waitUntil { client.pendingSetCount == 1 }
+        XCTAssertTrue(control.lidProtectionLost)
+        XCTAssertTrue(owner.ownsDisableSleep)
+        client.resumeSet(false)
+
+        await waitUntil { !owner.ownsDisableSleep && !control.isApplyingLidSleep }
+        XCTAssertFalse(client.disableSleep)
+        XCTAssertFalse(owner.ownsDisableSleep)
+        XCTAssertTrue(control.lidProtectionLost)
+        XCTAssertFalse(control.needsTerminationCleanup)
+
+        control.setLidSleep(true)
+        await waitUntil { control.isPreventingLidSleep && !control.isApplyingLidSleep }
+        XCTAssertTrue(control.isPreventingLidSleep)
+        XCTAssertFalse(control.lidProtectionLost)
+        XCTAssertTrue(client.disableSleep)
+        control.stop()
+    }
+
+    func testNormalDisableAndTimerEndNeverMarkProtectionLost() async {
+        let client = ExternalResetClient()
+        let owner = ExternalResetOwnership()
+        let control = make(
+            client: client,
+            owner: owner,
+            notifications: ManualPowerManagementNotifications(),
+            wakeCenter: NotificationCenter(),
+            clock: ExternalResetClock(Date(timeIntervalSince1970: 1_000_000))
+        )
+        await startOwnedLidSleep(control)
+
+        control.setLidSleep(false)
+        await waitUntil { !control.isPreventingLidSleep && !control.isApplyingLidSleep }
+        XCTAssertFalse(client.disableSleep)
+        XCTAssertFalse(owner.ownsDisableSleep)
+        XCTAssertFalse(control.lidProtectionLost)
+
+        control.setLidSleep(true)
+        await waitUntil { control.isPreventingLidSleep && !control.isApplyingLidSleep }
+        XCTAssertFalse(control.lidProtectionLost)
+
+        control.lidTimerFired()
+        await waitUntil { !control.isPreventingLidSleep && !control.isApplyingLidSleep }
+        XCTAssertFalse(client.disableSleep)
+        XCTAssertFalse(owner.ownsDisableSleep)
+        XCTAssertFalse(control.lidProtectionLost)
+        XCTAssertEqual(control.notice, .timerEnded)
+        control.stop()
+    }
 }
```

#### Recent Merged Pull Requests:
- **PR #447** (2026-12-15): fix(hardware): keep CPU frequency visible and weight it by core count (@lingyired)
- **PR #444** (closed): Place new menu-bar instances near the main icon on first show (@lingyired)
- **PR #442** (2026-12-14): Reduce disk sampling, menu bar rebuilds, and settings writes (@lingyired)
- **PR #441** (2026-12-14): Fix search verification and resume menu-bar sampling on display wake (@lingyired)
- **PR #440** (2026-12-14): Improve Settings search relevance and metric navigation (@lingyired)
- **PR #425** (2026-12-09): feat(battery): auto-disable Low Power Mode at a charge threshold (#423) (@lingyired)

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

## X. battery): bound blocking reads after timeouts

**RULE**:
When implementing operations in `Sources/StatusTrioCore/Monitoring/BatteryMonitor.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lingyired/status-trio. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `368d3682`: battery): bound blocking reads after timeouts. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Sources/StatusTrioCore/Monitoring/BatteryMonitor.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
private final class BatteryReadResources: @unchecked Sendable {
    let reader: any BatteryReadingProviding

    init(reader: any BatteryReadingProviding) {
        self.reader = reader
    }
}

    private static let maxOutstandingReads = 2
    /// The number of blocking reads whose threads have not returned yet.
    /// Timing a read out does not release its slot: the abandoned call may
    /// still be alive inside the system API.
    private var outstandingReadCount = 0
    /// The token whose result may still be published. A timed-out read clears
    /// this without freeing its slot, so its late result is dropped.
    private var currentReadToken: UInt64?
        currentReadToken = nil
        refreshPending = false
        // Coalesce bursts and keep at most one current read plus one
        // replacement whose predecessor timed out. A slot stays occupied until
        // its blocking call actually returns, so repeated timeouts cannot grow
        // an unbounded number of stuck driver threads.
        guard currentReadToken == nil, outstandingReadCount < Self.maxOutstandingReads else {
        startBlockingRead()
    }

    private func startBlockingRead() {
        guard 
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    private var readInFlight = false
        // Coalesce bursts, keep one read in flight, and let the watchdog
        // abandon a stuck read instead of freezing the main actor.
        guard !readInFlight else {
        readInFlight = true
        readQueue.async { [weak self] in
            guard let self else { return }
            let reading = self.reader.read()
                // A completion that arrives after the read was declared stuck
                // belongs to a retired token and must not release the latch of
                // the read that replaced it.
                guard let self, token == self.readToken else { return }
                self.readWatchdog.cancel()
                guard self.lifecycle != .stopped else { return }
                self.readWatchdog.recordSuccess()
                self.readInFlight = false
                self.apply(reading)
                if self.refreshPending {
                    self.refreshPending = false
                    self.refresh()
                }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `368d3682` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
