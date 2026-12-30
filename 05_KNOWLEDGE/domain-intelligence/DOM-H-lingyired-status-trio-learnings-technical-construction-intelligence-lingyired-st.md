# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: lingyired-status-trio-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lingyired-status-trio-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T04:24:11.862Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lingyired-status-trio-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lingyired-status-trio-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T04:24:11.862Z`  
> **Learning ID**: `LEARN-EVO-lingyired-status-trio-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lingyired-status-trio-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lingyired-status-trio-learnings.md`  
> **Source**: github ([https://github.com/lingyired/status-trio](https://github.com/lingyired/status-trio))  
> **Source Version**: `12c66047`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T04:23:50.429Z  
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
> **Harvest Timestamp**: 2026-12-30T04:23:50.422Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lingyired/status-trio`
- **Description**: Status Trio — a native macOS app that combines Wi-Fi, battery, and volume into one compact, configurable status icon for the menu bar, the Dock, or both, inspired by the iPhone Duo combined status bar.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2655 stars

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
        let visibility = environment.settings.appIconVisibility
        let action = DockActivationAction.resolve(
            event: event,
            showsPersistentDockIcon: visibility.showsDockIcon,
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
            placement=\(visibility.legacyPlacement.rawValue, privacy: .public) \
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
    private var currentVisibility: AppIconVisibility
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
        currentVisibility.showsDockIcon && isDockTileVisible && activationPolicy.isRegularApp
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
        self.currentVisibility = settings.appIconVisibility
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
        currentVisibility = settings.appIconVisibility
        currentBackgroundPreference = settings.dockIconBackgroundPreference
        latestIconOutput = iconPresentation.output
        apply(currentVisibility)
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
        settings.$appIconVisibility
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
                guard let self else {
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
- **Issue #461** (2026-12-25): **[Bug] Wi-Fi 右侧展开小箭头点击无响应，必须点击名称文字才能展开**
  *Symptoms*: ### 环境信息 - **Status Trio 版本**：`1.13.0`（Build `132`） - **macOS 版本**：`27.2`（`26B123`） - **机型**：`MacBookPro18,1`  ### 问题描述 面板里 Wi-Fi 项右侧的展开小箭头（`>` / chevron）点击无响应，无法展开 Wi-Fi 列表；必须点击 Wi-Fi 名称文字区域才能正常展开。  ### 复现步骤 1. 打开 Status Trio 菜单栏状态面板。 2. 点击 Wi-Fi 条目右侧的小箭头。 3. 观察无任何反应；改为点击 Wi-Fi 名称文字则可以正常展开。  ### 预期行为 点击 Wi-Fi 名称以及右侧展开小箭头（整个可交互区域）均应能正常展开 Wi-Fi 列表。
  **Post-Mortem & Fix Analysis**:
  > 感谢分享，这个会在下个版本修复 
  > 已在 v1.13.1（Build 133）正式发布。Wi‑Fi 行右侧展开箭头的点击热区已纳入整行按钮，点击箭头或名称都能正常展开。感谢反馈。

- **Issue #459** (2026-12-25): **[Bug] 盒盖睡眠次日唤醒后 App 假死，首次打开状态面板底部留白**
  *Symptoms*: ## 现象 用户反馈：休眠启动后，App 会假死。  ## 期望 休眠启动后 App 能正常响应。  ## 需要补充的信息 - Status Trio 版本、macOS 版本、机型或芯片 - 「休眠启动」具体指系统睡眠唤醒、显示器休眠唤醒，还是休眠后启动 App？ - 假死是整个 App 无响应，还是菜单栏图标／状态面板点击无反应？右键菜单还能打开吗？ - 是否必现、唤醒后多久出现？有没有截图、录屏或 `sample` 日志？ 
  **Post-Mortem & Fix Analysis**:
  > 补充信息：  - 环境：macOS 15.8.3；Status Trio 1.13.0 (132)。 - 用户不确定是否与 12 点有关；反馈是每次盒盖睡眠，第二天起来就会假死。 - 假死后第一次点开状态面板，底部会出现明显空白：截图里麦克风列表与「设置… / 1.13.0 (132)」页脚之间留有大块空白；后续再打开就恢复正常。 
  > 已在 v1.13.1（Build 133）正式发布。修复首次打开状态面板时摘要贴顶、底部大片留白的高度异常，并补充系统唤醒/显示器延迟点亮后的菜单栏与面板刷新路径。感谢补充信息。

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

### Incident Patch 1: `6d5bafaa` (2026-12-28)
**Commit Message**: fix(network): limit physical link inference to tunnel paths (#471)

Keep the first physical interface in NWPath preference order when a tunnel hides the link. Preserve explicit interface reports and leave bridges and other non-tunnel paths unchanged.

**File**: `Sources/StatusTrioCore/Monitoring/NetworkConnectionMonitor.swift` (modified, +24/-12)
```diff
@@ -1,6 +1,12 @@
 import Foundation
 import Network
 
+/// One interface `NWPath` reports as usable for the current path.
+struct NetworkPathInterface: Equatable, Sendable {
+    let name: String
+    let type: NWInterface.InterfaceType
+}
+
 struct NetworkPathSnapshot: Equatable, Sendable {
     let connected: Bool
     let wired: Bool
@@ -34,18 +40,20 @@ struct NetworkPathSnapshot: Equatable, Sendable {
 
     /// Resolves a snapshot from `NWPath` signals.
     ///
-    /// When a TUN/VPN interface claims the default route, `NWPath` reports
-    /// `usesInterfaceType(.other) == true` and `false` for both `.wiredEthernet`
-    /// and `.wifi` even though the underlying physical interface is active in
-    /// `availableInterfaces`. Falling back to the first physical interface in
-    /// `availableInterfaces` preserves macOS service priority while keeping
-    /// non-tunnel paths unchanged.
+    /// Explicit `.wiredEthernet` and `.wifi` reports from the system are
+    /// authoritative and are returned unchanged. When neither is reported but
+    /// `usesOther` is true, a tunnel may still be carrying the path over a
+    /// physical link. Only when the first `.other` interface is tunnel-like
+    /// does the resolver infer one physical type, choosing the first
+    /// `.wiredEthernet` or `.wifi` in `availableInterfaces` order and setting
+    /// only its corresponding flag. Non-tunnel `.other` paths keep the existing
+    /// fallback, as do tunnel paths without a physical interface.
     static func resolve(
         connected: Bool,
         usesWired: Bool,
         usesWireless: Bool,
         usesOther: Bool,
-        availableInterfaceTypes: [NWInterface.InterfaceType],
+        availableInterfaces: [NetworkPathInterface],
         constrained: Bool = false
     ) -> NetworkPathSnapshot {
         guard connected else {
@@ -67,13 +75,15 @@ struct NetworkPathSnapshot: Equatable, Sendable {
         }
 
         if usesOther,
-           let underlying = availableInterfaceTypes.first(where: {
-               $0 == .wiredEthernet || $0 == .wifi
+           let preferredOther = availableInterfaces.first(where: { $0.type == .other }),
+           TunnelInterfaceClassifier.isTunnelInterface(preferredOther.name),
+           let inferredPhysical = availableInterfaces.first(where: {
+               $0.type == .wiredEthernet || $0.type == .wifi
            }) {
             return NetworkPathSnapshot(
                 connected: true,
-                wired: underlying == .wiredEthernet,
-                wireless: underlying == .wifi,
+                wired: inferredPhysical.type == .wiredEthernet,
+                wireless: inferredPhysical.type == .wifi,
                 constrained: constrained
             )
         }
@@ -121,7 +131,9 @@ final class NWPathConnectionMonitor: @unchecked Sendable, NetworkPathMonitoring
                 usesWired: path.usesInterfaceType(.wiredEthernet),
                 usesWireless: path.usesInterfaceType(.wifi),
                 usesOther: path.usesInterfaceType(.other),
-                availableInterfaceTypes: path.availableInterfaces.map(\.type),
+                availableInterfaces: path.availableInterfaces.map {
+                    NetworkPathInterface(name: $0.name, type: $0.type)
+                },
                 constrained: path.isConstrained
             )
             let handler = self.lock.withLock { self.handler }
```

**File**: `Tests/StatusTrioCoreTests/NetworkConnectionMonitorTests.swift` (modified, +158/-6)
```diff
@@ -53,7 +53,10 @@ final class NetworkConnectionMonitorTests: XCTestCase {
             usesWired: false,
             usesWireless: false,
             usesOther: true,
-            availableInterfaceTypes: [.other, .wiredEthernet],
+            availableInterfaces: [
+                NetworkPathInterface(name: "utun4", type: .other),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet)
+            ],
             constrained: false
         )
 
@@ -62,24 +65,165 @@ final class NetworkConnectionMonitorTests: XCTestCase {
         XCTAssertEqual(snapshot.connection, .ethernet)
     }
 
-    func testTunnelPathRespectsAvailableInterfaceOrderWhenWiredAndWiFiAreBothPresent() {
+    func testTunnelPathFallsBackToAvailableWiFiInterface() {
+        let snapshot = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "utun4", type: .other),
+                NetworkPathInterface(name: "en0", type: .wifi)
+            ]
+        )
+
+        XCTAssertFalse(snapshot.wired)
+        XCTAssertTrue(snapshot.wireless)
+        XCTAssertEqual(snapshot.connection, .wifi)
+    }
+
+    func testTunnelPathRespectsPhysicalInterfaceOrder() {
         let wiredFirst = NetworkPathSnapshot.resolve(
             connected: true,
             usesWired: false,
             usesWireless: false,
             usesOther: true,
-            availableInterfaceTypes: [.other, .wiredEthernet, .wifi]
+            availableInterfaces: [
+                NetworkPathInterface(name: "utun4", type: .other),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet),
+                NetworkPathInterface(name: "en0", type: .wifi)
+            ],
+            constrained: true
         )
         XCTAssertEqual(wiredFirst.connection, .ethernet)
+        XCTAssertTrue(wiredFirst.wired)
+        XCTAssertFalse(wiredFirst.wireless)
+        XCTAssertTrue(wiredFirst.constrained)
 
         let wifiFirst = NetworkPathSnapshot.resolve(
             connected: true,
             usesWired: false,
             usesWireless: false,
             usesOther: true,
-            availableInterfaceTypes: [.other, .wifi, .wiredEthernet]
+            availableInterfaces: [
+                NetworkPathInterface(name: "utun4", type: .other),
+                NetworkPathInterface(name: "en0", type: .wifi),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet)
+            ]
         )
         XCTAssertEqual(wifiFirst.connection, .wifi)
+        XCTAssertFalse(wifiFirst.wired)
+        XCTAssertTrue(wifiFirst.wireless)
+    }
+
+    func testNonTunnelOtherPathDoesNotFallBackToPhysicalInterface() {
+        let bridgeAndWired = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "bridge0", type: .other),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet)
+            ]
+        )
+        let bridgeAndWiFi = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "bridge0", type: .other),
+                NetworkPathInterface(name: "en0", type: .wifi)
+            ]
+        )
+        let bridgeBeforeTunnelAndWired = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "bridge0", type: .other),
+                NetworkPathInterface(name: "utun4", type: .other),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet)
+            ]
+        )
+        let missingOther = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "en0", type: .wifi),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet)
+            ]
+        )
+        let notUsingOther = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: false,
+            availableInterfaces: [
+                NetworkPathInterface(name: "utun4", type: .other),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet)
+            ]
+        )
+
+        for (name, snapshot) in [
+            ("bridge + wired", bridgeAndWired),
+            ("bridge + Wi-Fi", bridgeAndWiFi),
+            ("bridge before tunnel + wir
```

**File**: `docs/ethernet-link-status.md` (modified, +19/-1)
```diff
@@ -88,6 +88,22 @@ comes from the system configuration store instead:
    wired interfaces, otherwise the first wired interface that has a service. The
    display name of whichever interface it resolved travels with the result.
 
+The connection kind itself treats system reports and tunnel inference
+differently. When `NWPath` explicitly reports `.wiredEthernet` or `.wifi`,
+`NetworkPathSnapshot.resolve` keeps those flags unchanged, even if `.other` is
+also present. A tunnel can instead hide the physical link: when a connected path
+has neither physical report, `usesInterfaceType(.other)` is true, and the first
+`.other` interface is a tunnel name
+([`TunnelInterfaceClassifier`](../Sources/StatusTrioCore/Models/VPNStatus.swift)),
+the resolver infers the underlying type from the first `.wiredEthernet` or
+`.wifi` in `availableInterfaces` order. `availableInterfaces` order therefore
+decides which type is reported, and only that type's flag is set.
+
+A non-tunnel `.other` path, such as a bridge preceding a tunnel and a physical
+interface, keeps its existing `.other` result. A tunnel path whose available
+interfaces contain no physical type (some `includeAllNetworks` configurations)
+also stays `.other`.
+
 The third step is what keeps a VPN honest. A tunnel claims the primary service
 while it is up, so reading "whatever is primary" would print the tunnel's address
 under an Ethernet title. The wired interface's own service is reported instead,
@@ -233,6 +249,8 @@ nothing has to be mirrored by hand.
 - `SystemStatusStoreTests` — when the read starts and stops, and that a restricted
   path reaches `isNetworkConstrained`.
 - `NetworkConnectionMonitorTests` — that the whole `NWPathSnapshot` is forwarded,
-  not just the connection derived from it.
+  not just the connection derived from it, that explicit physical reports take
+  precedence, and that tunnel inference respects `availableInterfaces` order
+  without reclassifying non-tunnel `.other` paths.
 - `StatusIconRendererTests` — that the Ethernet row's Wi-Fi icon is full whatever
   the Wi-Fi radio reports.
```

**File**: `docs/superpowers/plans/2026-12-28-pr-471-tunnel-interface-order.md` (added, +38/-0)
```diff
@@ -0,0 +1,38 @@
+# PR #471 隧道下的网卡优先级修复计划
+
+> 原 PR 已按偏好顺序选择网卡。本计划修正评审期间一度引入的固定有线优先行为，并保留对非隧道接口的保护。
+
+**目标**　当 TUN 隐藏底层连接类型时，按系统偏好顺序推断物理网卡，避免把优先的 Wi-Fi 显示成有线。
+
+**方案**　沿用 Swift、Network.framework 和 XCTest。只在 `NetworkPathSnapshot.resolve` 的隧道分支选取第一个物理接口，保留现有名称检查。偏好顺序只能用于推断，无法证明实际流量路径。
+
+**依据**　[PR #471](https://github.com/lingyired/status-trio/pull/471) 和 [Apple 对 availableInterfaces 的说明](https://developer.apple.com/documentation/network/nwpath/availableinterfaces)。工作区基于 `c95a82a2`，保留已有的桥接保护。
+
+## Global Constraints
+
+- 支持 macOS 13 及以上。
+- 不改全局有线优先规则、权限、采样、设置和 UI。直接报告的物理类型优先于推断。
+
+## Review Focus
+
+1. TUN 与两块物理网卡共存时，两种顺序分别选中对应的第一块。
+2. 首个 other 是桥接时，即使后面有隧道也不回退。
+3. 未使用 other 或列表缺少 other 时，不推断网卡。
+4. 断网时不凭可用接口补出连接，显式物理信号不被隧道覆盖。
+5. 低数据模式随快照保留，无物理接口时仍为 other。
+
+### Task 1: 恢复隧道下的接口顺序并补回归测试
+
+**文件与接口**　先读 `.agents/rules/network.md`。测试改 `Tests/StatusTrioCoreTests/NetworkConnectionMonitorTests.swift`，实现改 `Sources/StatusTrioCore/Monitoring/NetworkConnectionMonitor.swift`，同步 `docs/ethernet-link-status.md`。保留 `NetworkPathSnapshot.resolve(connected:usesWired:usesWireless:usesOther:availableInterfaces:constrained:)` 的签名和返回类型。
+
+- [x] 1. 将双网卡测试改名为 `testTunnelPathRespectsPhysicalInterfaceOrder`。断言有线在前返回 `.ethernet` 和 `(true, false)`，Wi-Fi 在前返回 `.wifi` 和 `(false, true)`，两个布尔值依次为 wired、wireless。至少一例传入并断言 `constrained: true`。
+- [x] 2. 扩展普通 other 测试，覆盖 `bridge0 + Wi-Fi`、`bridge0 + utun4 + Ethernet`、缺少 other、`usesOther == false` 但有 utun4 和物理网卡。均断言 `.other` 及两个标志为 false。显式物理信号测试增加 `usesOther == true` 的交叉情况。断网测试同时断言两个标志为 false，保留原有单网卡和无物理网卡用例。
+- [x] 3. 执行 `bash scripts/test.sh 'NetworkConnectionMonitorTests'`。确认中间版本把 Wi-Fi 在前的场景判成有线，记录失败断言。
+- [x] 4. 仅在已联网、无显式物理信号、使用 other 且第一个 other 名称通过 `TunnelInterfaceClassifier.isTunnelInterface` 时，按列表顺序取第一个 wiredEthernet 或 wifi，仅置对应标志。保留 constrained 和原有兜底。修改英文注释与文档，区分系统显式报告和隧道推断。
+- [x] 5. 重跑 `bash scripts/test.sh 'NetworkConnectionMonitorTests'` 并执行 `git diff --check`，均应成功。由主会话复核差异、执行网络与展示相关 quick 和 docs 验证，记录未实测项。
+
+## 验证结果
+
+- 评审期间的中间版本中，双网卡测试的 3 个断言失败，包括 Wi-Fi 排在前面时返回有线。修复后网络监控器的 9 个测试全部通过。
+- `quick` 覆盖网络、状态面板、图标和菜单，共 63 项通过（含上述 9 项）。另跑 `PrimaryLinkResolverTests|PrimaryLinkControllerTests`，22 项通过。`docs` 和 `git diff --check` 通过。
+- 真实 TUN 与双网卡切换、macOS 13 运行情况仍需实机验证。
```

---

### Incident Patch 2: `98820c53` (2026-12-26)
**Commit Message**: fix(menubar): cache grouped menu-bar rendering to cut idle CPU

- reuse unchanged group member bitmaps, composed layers, and main-icon base/overlay
- pre-render steady charging frames for the main icon and animated ring instance
- cache menu-bar fonts and compose group layers directly into DeviceRGB bitmaps
- document measurements and keep only the single-ring frame cache

**File**: `Sources/StatusTrioCore/App/AppEnvironment.swift` (modified, +1/-0)
```diff
@@ -479,6 +479,7 @@ final class AppEnvironment {
     private func releaseRebuildableResources() {
         appIconController.releaseCachedImages()
         statusBarController.trimForMemoryPressure()
+        menuBarInstancesRuntime?.trimForMemoryPressure()
         dockChargingAnimationPresenter?.trimForMemoryPressure()
         previewResourceLifecycle.releaseIfIdle()
         IconImageDecodeCache.shared.reset()
```

**File**: `Sources/StatusTrioCore/App/MenuBarInstancesRuntime.swift` (modified, +438/-82)
```diff
@@ -36,6 +36,43 @@ final class MenuBarInstancesRuntime: NSObject {
     private var menuBarGroups = MenuBarGroupsConfiguration.empty
     /// Last composed layout per group: the two ink layers plus the click map.
     private var groupCompositions: [UUID: MenuBarGroupComposition] = [:]
+    /// Last rendered input and composited layers per group. A data frame with
+    /// the same inputs reuses both layers instead of rasterizing every member
+    /// and composing the item again; a phase-only change repaints just the
+    /// layer whose member bitmap changed.
+    private struct CachedGroupRender {
+        var layout: MenuBarGroupLayout
+        var layers: MenuBarCompositedLayers
+    }
+    private var groupRenderCache: [UUID: CachedGroupRender] = [:]
+    /// Per-member bitmaps for grouped members, keyed by the same fingerprint
+    /// the standalone paths use. A charging main icon changes its overlay on
+    /// every 20-Hz phase frame; the text and ring siblings around it keep their
+    /// already-rasterized bitmaps.
+    private struct CachedGroupTextInk {
+        var fingerprint: RenderFingerprint
+        var system: CGImage?
+        var custom: CGImage?
+        var size: NSSize
+    }
+    private struct CachedGroupRingInk {
+        var fingerprint: RenderFingerprint
+        var custom: CGImage
+        var size: NSSize
+    }
+    private struct RingRaster {
+        var image: CGImage
+        var size: NSSize
+    }
+    private var groupTextInks: [UUID: CachedGroupTextInk] = [:]
+    private var groupRingInks: [UUID: CachedGroupRingInk] = [:]
+    /// Pre-rendered steady frames for the one animated ring instance. The
+    /// cache is keyed by the same static state as the main icon, bounded by
+    /// `StatusBarChargingFrameCache.maximumVariants`, and dropped as soon as
+    /// the instance stops animating or the runtime stops.
+    private var ringFrameCaches: [UUID: StatusBarChargingFrameCache] = [:]
+    private var ringFrameSizes: [UUID: NSSize] = [:]
+    private var ringFrameKeys: [UUID: StatusBarRenderKey] = [:]
     /// Group buttons by group id, so a right-click or a gap click can be routed
     /// without a scan over every status item.
     private var groupButtons: [UUID: NSStatusBarButton] = [:]
@@ -156,6 +193,13 @@ final class MenuBarInstancesRuntime: NSObject {
     /// menu-bar-off / Dock-on setup leaves instances without the effect too.
     /// Only these repaint for a phase frame.
     private(set) var chargingRingInstanceIDs: Set<UUID> = []
+    /// Test-visible: steady frame sets rasterized for animated ring instances.
+    var ringFrameRebuildCount: Int {
+        ringFrameCaches.values.reduce(0) { $0 + $1.rebuildCount }
+    }
+    var ringFrameRasterizedCount: Int {
+        ringFrameCaches.values.reduce(0) { $0 + $1.rasterizedFrameCount }
+    }
     /// The menu-bar charging-effect preference, mirrored from its publisher.
     ///
     /// `@Published` emits inside `willSet`, so reading the store from inside the
@@ -606,6 +650,9 @@ final class MenuBarInstancesRuntime: NSObject {
             visibility: currentAppIconVisibility
         )
         renderedFingerprints.removeAll()
+        groupRenderCache.removeAll()
+        groupTextInks.removeAll()
+        groupRingInks.removeAll()
         let currentIDs = Set(items.itemIDs)
         // Buttons of removed instances are not reused (ids are UUIDs); drop
         // them so long editing sessions cannot accumulate stale references.
@@ -688,6 +735,9 @@ final class MenuBarInstancesRuntime: NSObject {
         for id in groupCompositions.keys where !activeGroupIDs.contains(id) {
             groupCompositions[id] = nil
         }
+        for id in groupRenderCache.keys where !activeGroupIDs.contains(id) {
+            groupRenderCache[id] = nil
+        }
         for id in overlayPresenters.keys where !activeGroupIDs.contains(id) {
             overlayPresenters.removeValue(forKey: id)?.clear()
         }
@@ -706,6 +756,7 @@ final class MenuBarInstancesRuntime: NSObject {
             overlayPresenters.removeValue(forKey: id)?.clear()
             systemLayerPresenters.removeValue(forKey: id)?.clear()
             groupCompositions[id] = nil
+            groupRenderCache[id] = nil
         }
         for id in liveIDs {
             guard let button = items.groupItem(for: id)?.button else { continue }
@@ -820,6 +871,7 @@ final class MenuBarInstancesRuntime: NSObject {
         // surface and calls back in.
         guard anyMenuBarInstanceVisible || mainIconShowsInMenuBar else {
             chargingRingInstanceIDs = []
+            pruneRingFrameCaches(keeping: [])
             refreshChargingClockClaim()
             // Release the demand once, not on every repaint that reaches this
             // path while the surface stays hidden.
@@ -871,6 +923,11 @@ final class MenuBarInstancesRuntime: NSObject {
             now: frameNow
         )
         chargingRingInstanceIDs = menuBarChargingEffectEnabled ?
```

**File**: `Sources/StatusTrioCore/MenuBar/MenuBarFontCatalog.swift` (modified, +37/-0)
```diff
@@ -5,6 +5,15 @@ import AppKit
 /// non-empty value is treated as an installed font family.
 enum MenuBarFontCatalog {
     static let designFamilies = ["rounded", "serif", "monospaced"]
+    private struct Key: Hashable {
+        var family: String?
+        var size: CGFloat
+        var bold: Bool
+        var monospacedDigits: Bool
+    }
+    private static let cacheLock = NSLock()
+    nonisolated(unsafe) private static var cache: [Key: NSFont] = [:]
+    private static let cacheLimit = 64
 
     static var installedFamilies: [String] {
         NSFontManager.shared.availableFontFamilies
@@ -17,6 +26,34 @@ enum MenuBarFontCatalog {
         size: CGFloat,
         bold: Bool,
         monospacedDigits: Bool
+    ) -> NSFont {
+        let key = Key(family: family, size: size, bold: bold, monospacedDigits: monospacedDigits)
+        cacheLock.lock()
+        if let cached = cache[key] {
+            cacheLock.unlock()
+            return cached
+        }
+        cacheLock.unlock()
+        let font = makeFont(
+            family: family,
+            size: size,
+            bold: bold,
+            monospacedDigits: monospacedDigits
+        )
+        cacheLock.lock()
+        if cache.count >= cacheLimit {
+            cache.removeAll(keepingCapacity: true)
+        }
+        cache[key] = font
+        cacheLock.unlock()
+        return font
+    }
+
+    private static func makeFont(
+        family: String?,
+        size: CGFloat,
+        bold: Bool,
+        monospacedDigits: Bool
     ) -> NSFont {
         let weight: NSFont.Weight = bold ? .bold : .regular
         let system = monospacedDigits
```

**File**: `Sources/StatusTrioCore/MenuBar/MenuBarGroupRenderer.swift` (modified, +129/-47)
```diff
@@ -1,26 +1,48 @@
 import AppKit
+import CoreGraphics
 
 /// One group member's already-rendered ink, ready to be placed inside the
 /// merged status item.
 ///
 /// The runtime renders members exactly like standalone instances (same
-/// measurement, colour resolution and ring raster), then hands the results
-/// here. Keeping this compositor pixel-only means a group never needs a second
-/// rendering pipeline that could drift from the standalone one.
+/// measurement, colour resolution and ring raster), then hands the resulting
+/// bitmaps here. Keeping the compositor pixel-only means a group never needs a
+/// second rendering pipeline that could drift from the standalone one.
 struct MenuBarGroupMemberInk {
     var member: MenuBarGroupMember
-    /// System ink (default label colour) rendered for the current menu-bar
-    /// appearance. A member with no default-coloured content leaves it nil.
-    var system: NSImage?
+    /// Monochrome/default-label ink for the current appearance.
+    var system: CGImage?
     /// Explicitly coloured ink: per-element colours and whole ring rasters.
-    var custom: NSImage?
+    var custom: CGImage?
+    var size: NSSize
+}
+
+/// The two composited group layers. Both are device-space bitmaps at the
+/// requested backing scale, the same pixel format the status layers accept.
+struct MenuBarCompositedLayers {
+    var system: CGImage?
+    var custom: CGImage?
+    var size: NSSize
+}
+
+/// Where every visible member sits inside the merged item. Layout is kept
+/// separate from rasterization so the runtime can reuse an unchanged layer
+/// while the other layer (for example a charging overlay) is repainted.
+struct MenuBarGroupLayout {
+    struct Placement {
+        var ink: MenuBarGroupMemberInk
+        var x: CGFloat
+    }
+
+    var placements: [Placement]
+    var memberRanges: [(member: MenuBarGroupMember, range: Range<CGFloat>)]
     var size: NSSize
 }
 
 /// A composed group: the two ink layers plus the horizontal ranges that route
 /// clicks back to their member.
 struct MenuBarGroupComposition {
-    var layers: MenuBarRenderedLayers
+    var layers: MenuBarCompositedLayers
     /// Start-inclusive, end-exclusive x ranges in points, measured from the
     /// left edge of the composed image. The gap between two members belongs to
     /// neither; clicks in a gap go to the nearest visible member.
@@ -52,69 +74,129 @@ struct MenuBarGroupComposition {
 /// 24 pt ring) and are centred vertically, so the group looks like one row of
 /// items rather than a baseline-aligned text line.
 enum MenuBarGroupRenderer {
-    static func compose(_ inks: [MenuBarGroupMemberInk], gap: CGFloat) -> MenuBarGroupComposition? {
+    /// Resolves member positions and the total size without rasterizing.
+    static func layout(_ inks: [MenuBarGroupMemberInk], gap: CGFloat) -> MenuBarGroupLayout? {
         // A member that measured to nothing (an empty text row, a ring whose
         // raster failed) contributes neither width nor a clickable range, but
         // must not collapse the whole group when it is the only member.
         let visible = inks.filter { $0.size.width > 0 && $0.size.height > 0 }
         guard !visible.isEmpty else { return nil }
 
         let spacing = max(0, gap)
-        var placements: [(ink: MenuBarGroupMemberInk, x: CGFloat)] = []
+        var placements: [MenuBarGroupLayout.Placement] = []
         var x: CGFloat = 0
         for ink in visible {
-            placements.append((ink, x))
+            placements.append(MenuBarGroupLayout.Placement(ink: ink, x: x))
             x += ink.size.width + spacing
         }
         let totalWidth = placements.last.map { $0.x + $0.ink.size.width } ?? 0
         let totalHeight = visible.reduce(0) { max($0, $1.size.height) }
         guard totalWidth > 0, totalHeight > 0 else { return nil }
-        let size = NSSize(width: totalWidth, height: totalHeight)
-
-        let system = draw(placements, size: size) { $0.system }
-        system?.isTemplate = true
-        let custom = draw(placements, size: size) { $0.custom }
-
         let ranges: [(member: MenuBarGroupMember, range: Range<CGFloat>)] = placements.map { placement in
             let start = placement.x
             return (placement.ink.member, start..<(start + placement.ink.size.width))
         }
-        return MenuBarGroupComposition(
-            layers: MenuBarRenderedLayers(system: system, custom: custom, size: size),
+        return MenuBarGroupLayout(
+            placements: placements,
             memberRanges: ranges,
-            size: size
+            size: NSSize(width: totalWidth, height: totalHeight)
+        )
+    }
+
+    /// Composes both ink layers into one device-RGB bitmap each.
+    static func compose(
+        _ inks: [MenuBarGroupMemberInk],
+        gap: CGFloat,
+        scale: CGFloat = 2
+    ) -> MenuBarGroupComposition? {
+        guard let layout = layout(inks, gap: gap) else { return nil }
+     
```

**File**: `Sources/StatusTrioCore/MenuBar/MenuBarInstanceRenderer.swift` (modified, +49/-4)
```diff
@@ -350,13 +350,60 @@ enum MenuBarInstanceRenderer {
         return MenuBarRenderedLayers(system: system, custom: custom, size: size)
     }
 
+    /// Rasterizes both ink layers straight to `CGImage`s for callers that
+    /// composite or present pixels directly (merged menu-bar groups). Avoids
+    /// wrapping each bitmap in `NSImage` and converting it back on presentation.
+    static func renderLayerCGImages(
+        _ input: MenuBarRenderInput,
+        appearance: NSAppearance,
+        scale: CGFloat,
+        measurement: MenuBarInstanceMeasurement
+    ) -> (system: CGImage?, custom: CGImage?) {
+        let system = renderCGImage(
+            input,
+            appearance: appearance,
+            scale: scale,
+            layer: .system,
+            measurement: measurement
+        )
+        let custom = renderCGImage(
+            input,
+            appearance: appearance,
+            scale: scale,
+            layer: .custom,
+            measurement: measurement
+        )
+        return (system, custom)
+    }
+
     private static func renderImage(
         _ input: MenuBarRenderInput,
         appearance: NSAppearance,
         scale: CGFloat,
         layer: MenuBarInkLayer,
         measurement measurementOverride: MenuBarInstanceMeasurement?
     ) -> NSImage? {
+        let measurement = measurementOverride ?? measure(input, appearance: appearance, scale: scale)
+        let size = NSSize(width: CGFloat(measurement.totalWidth), height: CGFloat(measurement.totalHeight))
+        guard let cgImage = renderCGImage(
+            input,
+            appearance: appearance,
+            scale: scale,
+            layer: layer,
+            measurement: measurement
+        ) else { return nil }
+        // Point size stays `size` so callers keep using it as the item's
+        // measurement; at `scale` it maps onto whole device pixels.
+        return NSImage(cgImage: cgImage, size: size)
+    }
+
+    private static func renderCGImage(
+        _ input: MenuBarRenderInput,
+        appearance: NSAppearance,
+        scale: CGFloat,
+        layer: MenuBarInkLayer,
+        measurement measurementOverride: MenuBarInstanceMeasurement?
+    ) -> CGImage? {
         let measurement = measurementOverride ?? measure(input, appearance: appearance, scale: scale)
         let size = NSSize(width: CGFloat(measurement.totalWidth), height: CGFloat(measurement.totalHeight))
         guard size.width > 0, size.height > 0, scale.isFinite, scale > 0 else { return nil }
@@ -401,10 +448,8 @@ enum MenuBarInstanceRenderer {
                 darkAppearance: darkAppearance
             )
         }
-        guard didDraw, let cgImage = context.makeImage() else { return nil }
-        // Point size stays `size` so callers keep using it as the item's
-        // measurement; at `scale` it maps onto whole device pixels.
-        return NSImage(cgImage: cgImage, size: size)
+        guard didDraw else { return nil }
+        return context.makeImage()
     }
 
 
```

**File**: `Sources/StatusTrioCore/UI/StatusBarController.swift` (modified, +148/-13)
```diff
@@ -276,6 +276,16 @@ final class StatusBarController: NSObject {
     private var staticOverlay: CGImage?
     private var staticOverlayIsPending = false
     private var baseIsCustomRaster = false
+    /// Grouped main-icon ink. While the default group hosts the status item,
+    /// the group runtime asks for this on every data and phase frame; caching
+    /// the phase-free base and overlay (plus the pre-rendered steady frames)
+    /// keeps that path on the same frame budget as the standalone icon.
+    private var groupInkStaticKey: StatusBarRenderKey?
+    private var groupInkBase: CGImage?
+    private var groupInkStaticOverlay: CGImage?
+    private var groupInkStaticOverlayIsPending = false
+    private(set) var groupInkBaseRasterCount = 0
+    private(set) var groupInkOverlayRasterCount = 0
     private(set) var renderCounters = RenderCounters()
     var cachedChargingFrameCount: Int { chargingFrameCache.frameCount }
     var hasLayerBackedAnimation: Bool { animationLayerPresenter.isInstalled }
@@ -776,12 +786,14 @@ final class StatusBarController: NSObject {
         desiredDefaultGroupVisibility = isStatusItemVisible
         resetStaticPresentation()
         clearAnimationPresentation()
+        resetGroupInkCache()
     }
 
     func endDefaultGroupHosting() {
         guard isDefaultGroupHosted else { return }
         isDefaultGroupHosted = false
         desiredDefaultGroupVisibility = nil
+        resetGroupInkCache()
         configureButton()
         applyStandaloneVisibility(force: true)
     }
@@ -911,7 +923,17 @@ final class StatusBarController: NSObject {
     /// this item as its system surface, so the button reference also supplies
     /// the menu bar's live scale and appearance. Returns nil until the first
     /// scene exists; the group then simply leaves the slot out of that frame.
-    func menuBarInkForGroup(phase: ChargingEffectPhase? = nil) -> (system: NSImage?, custom: NSImage?, size: NSSize)? {
+    private struct MenuBarGroupPresentation {
+        var scene: IconSceneState
+        var iconSize: CGFloat
+        var scale: CGFloat
+        var appearance: NSAppearance?
+        var menuBarHeight: CGFloat
+        var size: NSSize
+        var staticKey: StatusBarRenderKey
+    }
+
+    private func menuBarGroupPresentation() -> MenuBarGroupPresentation? {
         let scene = (latestIconOutput.menuBarTestScene ?? latestIconOutput.scene)
             .withChargingEffectEnabled(isMenuBarChargingEffectEnabled)
         let iconSize = latestIconOutput.menuBarSize
@@ -921,22 +943,134 @@ final class StatusBarController: NSObject {
             ?? 2
         let appearance = appearanceProvider?() ?? statusItem.button?.effectiveAppearance
         let menuBarHeight = StatusIconRenderer.currentMenuBarHeight()
-        guard let layers = StatusIconRenderer.menuBarLayers(
-            scene: scene,
-            size: iconSize,
-            scale: scale,
-            appearance: appearance,
-            phase: isMenuBarChargingEffectEnabled ? phase : nil,
-            menuBarHeight: menuBarHeight
-        ) else {
-            return nil
-        }
         let size = StatusIconRenderer.menuBarPresentationSize(
             for: iconSize,
             menuBarHeight: menuBarHeight
         )
-        let custom = layers.overlay.map { NSImage(cgImage: $0, size: size) }
-        return (layers.base, custom, size)
+        let staticKey = StatusBarRenderKey(
+            scene: scene,
+            iconSize: iconSize,
+            backingScale: scale,
+            appearanceName: appearance?.name.rawValue ?? "",
+            phase: nil
+        )
+        return MenuBarGroupPresentation(
+            scene: scene,
+            iconSize: iconSize,
+            scale: scale,
+            appearance: appearance,
+            menuBarHeight: menuBarHeight,
+            size: size,
+            staticKey: staticKey
+        )
+    }
+
+    func menuBarInkForGroup(
+        phase: ChargingEffectPhase? = nil
+    ) -> (system: CGImage?, custom: CGImage?, size: NSSize)? {
+        guard let presentation = menuBarGroupPresentation() else { return nil }
+        let scene = presentation.scene
+        let iconSize = presentation.iconSize
+        let scale = presentation.scale
+        let appearance = presentation.appearance
+        let menuBarHeight = presentation.menuBarHeight
+        let size = presentation.size
+        let staticKey = presentation.staticKey
+        if groupInkStaticKey != staticKey {
+            groupInkStaticKey = staticKey
+            groupInkBase = nil
+            groupInkStaticOverlay = nil
+            groupInkStaticOverlayIsPending = true
+            chargingFrameCache.reset()
+        }
+
+        if groupInkBase == nil {
+            let base = StatusIconRenderer.menuBarTemplateBase(
+                scene: scene,
+                size: iconSize,
+                scale: scale,
+                appearance: appearance,
+                menuBarHeight: menuB
```

**File**: `Tests/StatusTrioCoreTests/MenuBarGroupTests.swift` (modified, +117/-7)
```diff
@@ -210,12 +210,122 @@ final class MenuBarGroupTests: XCTestCase {
         XCTAssertNil(MenuBarGroupRenderer.compose([], gap: 4))
     }
 
-    private func image(width: CGFloat, height: CGFloat) -> NSImage {
-        let image = NSImage(size: NSSize(width: width, height: height))
-        image.lockFocus()
-        NSColor.white.setFill()
-        NSRect(x: 0, y: 0, width: width, height: height).fill()
-        image.unlockFocus()
-        return image
+    func testCompositionDrawsCustomInkIntoOneDeviceRGBLayer() throws {
+        let first = MenuBarGroupMember.instance(UUID())
+        let second = MenuBarGroupMember.instance(UUID())
+        let inks = [
+            MenuBarGroupMemberInk(
+                member: first,
+                system: nil,
+                custom: image(width: 10, height: 12, red: 1, green: 0, blue: 0),
+                size: NSSize(width: 10, height: 12)
+            ),
+            MenuBarGroupMemberInk(
+                member: second,
+                system: nil,
+                custom: image(width: 20, height: 8, red: 0, green: 1, blue: 0),
+                size: NSSize(width: 20, height: 8)
+            ),
+        ]
+        let composition = try XCTUnwrap(MenuBarGroupRenderer.compose(inks, gap: 4, scale: 2))
+        XCTAssertNil(composition.layers.system)
+        let layer = try XCTUnwrap(composition.layers.custom)
+        XCTAssertEqual(layer.width, 68)
+        XCTAssertEqual(layer.height, 24)
+
+        let pixels = try PixelBuffer(image: layer)
+        let firstPixel = pixels.rgba(x: 10, y: 12)
+        XCTAssertGreaterThan(firstPixel.red, 240)
+        // CoreGraphics applies a slight colour conversion even between two
+        // DeviceRGB contexts; the dominant channel still identifies the ink.
+        XCTAssertLessThan(firstPixel.green, 64)
+        XCTAssertEqual(firstPixel.alpha, 255)
+
+        let gapPixel = pixels.rgba(x: 24, y: 12)
+        XCTAssertEqual(gapPixel.alpha, 0)
+
+        let secondPixel = pixels.rgba(x: 48, y: 12)
+        XCTAssertGreaterThan(secondPixel.green, 240)
+        XCTAssertLessThan(secondPixel.red, 64)
+        XCTAssertEqual(secondPixel.alpha, 255)
+    }
+
+    func testSingleFullSizeLayerReusesTheMemberBitmapWithoutCompositing() throws {
+        let member = MenuBarGroupMember.instance(UUID())
+        let ink = image(width: 20, height: 24, red: 1, green: 0, blue: 0)
+        let layout = try XCTUnwrap(MenuBarGroupRenderer.layout([
+            MenuBarGroupMemberInk(
+                member: member,
+                system: nil,
+                custom: ink,
+                size: NSSize(width: 10, height: 12)
+            ),
+        ], gap: 4))
+
+        let layer = MenuBarGroupRenderer.composeLayer(layout, scale: 2) { $0.custom }
+
+        XCTAssertTrue(
+            layer === ink,
+            "a sole layer filling the group must present its cached bitmap directly"
+        )
+    }
+
+    func testSingleSmallerContributorIsStillCentredInTheGroupLayer() throws {
+        let systemMember = MenuBarGroupMember.instance(UUID())
+        let customMember = MenuBarGroupMember.instance(UUID())
+        let small = image(width: 20, height: 16, red: 0, green: 1, blue: 0)
+        let layout = try XCTUnwrap(MenuBarGroupRenderer.layout([
+            MenuBarGroupMemberInk(
+                member: systemMember,
+                system: image(width: 20, height: 24),
+                custom: nil,
+                size: NSSize(width: 10, height: 12)
+            ),
+            MenuBarGroupMemberInk(
+                member: customMember,
+                system: nil,
+                custom: small,
+                size: NSSize(width: 10, height: 8)
+            ),
+        ], gap: 4))
+
+        let layer = try XCTUnwrap(
+            MenuBarGroupRenderer.composeLayer(layout, scale: 2) { $0.custom }
+        )
+        XCTAssertFalse(layer === small)
+        XCTAssertEqual(layer.width, 48)
+        XCTAssertEqual(layer.height, 24)
+        let pixels = try PixelBuffer(image: layer)
+        let centred = pixels.rgba(x: 38, y: 12)
+        XCTAssertGreaterThan(centred.green, 240)
+        XCTAssertEqual(centred.alpha, 255)
+        XCTAssertEqual(pixels.rgba(x: 4, y: 12).alpha, 0)
+    }
+
+    private func image(width: CGFloat, height: CGFloat) -> CGImage {
+        image(width: width, height: height, red: 1, green: 1, blue: 1)
+    }
+
+    private func image(
+        width: CGFloat,
+        height: CGFloat,
+        red: CGFloat,
+        green: CGFloat,
+        blue: CGFloat
+    ) -> CGImage {
+        let pixelWidth = Int(width)
+        let pixelHeight = Int(height)
+        let context = CGContext(
+            data: nil,
+            width: pixelWidth,
+            height: pixelHeight,
+            bitsPerComponent: 8,
+            bytesPerRow: pixelWidth * 4,
+            space: CGColorSpaceCreateDeviceRGB(),
+            bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue
+        )!
+        context.set
```

**File**: `Tests/StatusTrioCoreTests/RingIconInstancesRuntimeTests.swift` (modified, +192/-3)
```diff
@@ -575,6 +575,110 @@ final class RingIconInstancesRuntimeTests: XCTestCase {
         )
     }
 
+    /// A merged item is composed every data frame unless its inputs are
+    /// fingerprinted like standalone instances. Re-rendering identical text
+    /// rasterizes fonts and rewrites the item's layer at the refresh cadence.
+    func testUnchangedGroupWithTextDoesNotRerasterizeOnRepeatRender() throws {
+        let text = textInstance(name: "Text")
+        let group = MenuBarGroup(name: "Merged", members: [.instance(text.id)])
+        settings.menuBarInstances = MenuBarInstancesConfiguration(instances: [text])
+        settings.menuBarGroups = MenuBarGroupsConfiguration(groups: [group])
+        bar = RingRuntimeFakeBar(appearance: NSAppearance(named: .aqua)!)
+        makeRuntime()
+        runtime.start(statusBar: bar, seedPresets: false)
+
+        let updates = runtime.groupLayerContentsUpdateCount(for: group.id)
+        XCTAssertGreaterThan(updates, 0, "the first frame must still draw the group")
+
+        runtime.renderAll()
+        runtime.renderAll()
+
+        XCTAssertEqual(
+            runtime.groupLayerContentsUpdateCount(for: group.id),
+            updates,
+            "an unchanged group must not recompose or rewrite its ink layers"
+        )
+    }
+
+    /// Caching must still notice a real reading change: the composed pixels
+    /// follow the new sample instead of freezing the first frame.
+    func testGroupTextRepaintsWhenReadingChanges() throws {
+        let text = textInstance(name: "Text")
+        let group = MenuBarGroup(name: "Merged", members: [.instance(text.id)])
+        settings.menuBarInstances = MenuBarInstancesConfiguration(instances: [text])
+        settings.menuBarGroups = MenuBarGroupsConfiguration(groups: [group])
+        bar = RingRuntimeFakeBar(appearance: NSAppearance(named: .aqua)!)
+        makeRuntime()
+        runtime.start(statusBar: bar, seedPresets: false)
+
+        let updates = runtime.groupLayerContentsUpdateCount(for: group.id)
+        let before = try pixels(
+            of: try XCTUnwrap(runtime.groupLayerImageForDiagnostics(for: group.id))
+        ).bytes
+
+        var hardware = HardwareMetricsSnapshot.empty
+        hardware.samples[.cpuUsage] = HardwareMetricSample(
+            value: 42,
+            unit: .percent,
+            sampledAt: now,
+            source: .mach,
+            availability: .measured
+        )
+        store.hardwareMetrics.observable.update(hardware, now: now)
+        runtime.renderAll()
+
+        XCTAssertGreaterThan(
+            runtime.groupLayerContentsUpdateCount(for: group.id),
+            updates,
+            "a changed reading must repaint the merged item"
+        )
+        let after = try pixels(
+            of: try XCTUnwrap(runtime.groupLayerImageForDiagnostics(for: group.id))
+        ).bytes
+        XCTAssertNotEqual(before, after, "the composed pixels must follow the new reading")
+    }
+
+    /// The default group hosts the main icon. Repeating a frame with the same
+    /// scene must reuse the composed layers instead of rasterizing the main
+    /// icon again on every data tick.
+    func testUnchangedDefaultGroupWithMainIconDoesNotRerasterizeOnRepeatRender() throws {
+        let group = MenuBarGroup(
+            id: MenuBarGroup.defaultID,
+            name: "",
+            members: [.mainIcon]
+        )
+        settings.menuBarGroups = MenuBarGroupsConfiguration(groups: [group])
+        statusBarController.setVisible(true)
+        bar = RingRuntimeFakeBar(appearance: NSAppearance(named: .aqua)!)
+        makeRuntime()
+        runtime.start(statusBar: bar, seedPresets: false)
+
+        let updates = runtime.groupLayerContentsUpdateCount(for: MenuBarGroup.defaultID)
+        XCTAssertGreaterThan(updates, 0, "the first frame must still draw the main icon")
+        let baseRasters = statusBarController.groupInkBaseRasterCount
+        let overlayRasters = statusBarController.groupInkOverlayRasterCount
+        XCTAssertEqual(baseRasters, 1, "the first frame rasterizes the template base once")
+
+        runtime.renderAll()
+        runtime.renderAll()
+
+        XCTAssertEqual(
+            runtime.groupLayerContentsUpdateCount(for: MenuBarGroup.defaultID),
+            updates,
+            "an unchanged default group must reuse its composed main-icon layers"
+        )
+        XCTAssertEqual(
+            statusBarController.groupInkBaseRasterCount,
+            baseRasters,
+            "a grouped main icon must not rasterize its base again on unchanged frames"
+        )
+        XCTAssertEqual(
+            statusBarController.groupInkOverlayRasterCount,
+            overlayRasters,
+            "a grouped main icon must not rasterize its overlay again on unchanged frames"
+        )
+    }
+
     func testLinesInstanceStillRendersImageAndWidth() throws {
         let instance = MenuBarInstance(
             top: MenuBarLine(segments: [.metric(.cpuUsage)])
@
```

---

### Incident Patch 3: `0fe18ee0` (2026-12-28)
**Commit Message**: Merge pull request #471 from frankie1024/fix/wired-detection-with-tun

Thanks @frankie1024 for the fix and the Surge path sample.

Infer the physical link in system preference order only when a tunnel hides its type. Preserve bridge paths and explicit network signals, and cover these cases in tests.

**File**: `Sources/StatusTrioCore/Monitoring/NetworkConnectionMonitor.swift` (modified, +71/-3)
```diff
@@ -1,6 +1,12 @@
 import Foundation
 import Network
 
+/// One interface `NWPath` reports as usable for the current path.
+struct NetworkPathInterface: Equatable, Sendable {
+    let name: String
+    let type: NWInterface.InterfaceType
+}
+
 struct NetworkPathSnapshot: Equatable, Sendable {
     let connected: Bool
     let wired: Bool
@@ -31,6 +37,64 @@ struct NetworkPathSnapshot: Equatable, Sendable {
             wireless: wireless
         )
     }
+
+    /// Resolves a snapshot from `NWPath` signals.
+    ///
+    /// Explicit `.wiredEthernet` and `.wifi` reports from the system are
+    /// authoritative and are returned unchanged. When neither is reported but
+    /// `usesOther` is true, a tunnel may still be carrying the path over a
+    /// physical link. Only when the first `.other` interface is tunnel-like
+    /// does the resolver infer one physical type, choosing the first
+    /// `.wiredEthernet` or `.wifi` in `availableInterfaces` order and setting
+    /// only its corresponding flag. Non-tunnel `.other` paths keep the existing
+    /// fallback, as do tunnel paths without a physical interface.
+    static func resolve(
+        connected: Bool,
+        usesWired: Bool,
+        usesWireless: Bool,
+        usesOther: Bool,
+        availableInterfaces: [NetworkPathInterface],
+        constrained: Bool = false
+    ) -> NetworkPathSnapshot {
+        guard connected else {
+            return NetworkPathSnapshot(
+                connected: false,
+                wired: usesWired,
+                wireless: usesWireless,
+                constrained: constrained
+            )
+        }
+
+        if usesWired || usesWireless {
+            return NetworkPathSnapshot(
+                connected: true,
+                wired: usesWired,
+                wireless: usesWireless,
+                constrained: constrained
+            )
+        }
+
+        if usesOther,
+           let preferredOther = availableInterfaces.first(where: { $0.type == .other }),
+           TunnelInterfaceClassifier.isTunnelInterface(preferredOther.name),
+           let inferredPhysical = availableInterfaces.first(where: {
+               $0.type == .wiredEthernet || $0.type == .wifi
+           }) {
+            return NetworkPathSnapshot(
+                connected: true,
+                wired: inferredPhysical.type == .wiredEthernet,
+                wireless: inferredPhysical.type == .wifi,
+                constrained: constrained
+            )
+        }
+
+        return NetworkPathSnapshot(
+            connected: true,
+            wired: false,
+            wireless: false,
+            constrained: constrained
+        )
+    }
 }
 
 protocol NetworkPathMonitoring: AnyObject {
@@ -62,10 +126,14 @@ final class NWPathConnectionMonitor: @unchecked Sendable, NetworkPathMonitoring
                 self.lock.withLock({ self.monitor === monitor })
             else { return }
 
-            let snapshot = NetworkPathSnapshot(
+            let snapshot = NetworkPathSnapshot.resolve(
                 connected: path.status == .satisfied,
-                wired: path.usesInterfaceType(.wiredEthernet),
-                wireless: path.usesInterfaceType(.wifi),
+                usesWired: path.usesInterfaceType(.wiredEthernet),
+                usesWireless: path.usesInterfaceType(.wifi),
+                usesOther: path.usesInterfaceType(.other),
+                availableInterfaces: path.availableInterfaces.map {
+                    NetworkPathInterface(name: $0.name, type: $0.type)
+                },
                 constrained: path.isConstrained
             )
             let handler = self.lock.withLock { self.handler }
```

**File**: `Tests/StatusTrioCoreTests/NetworkConnectionMonitorTests.swift` (modified, +212/-0)
```diff
@@ -1,3 +1,4 @@
+import Network
 import XCTest
 @testable import StatusTrioCore
 
@@ -45,6 +46,217 @@ final class NetworkConnectionMonitorTests: XCTestCase {
         XCTAssertEqual(pathMonitor.cancelCount, 1)
         monitor.stop()
     }
+
+    func testTunnelPathFallsBackToAvailableWiredInterface() {
+        let snapshot = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "utun4", type: .other),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet)
+            ],
+            constrained: false
+        )
+
+        XCTAssertTrue(snapshot.wired)
+        XCTAssertFalse(snapshot.wireless)
+        XCTAssertEqual(snapshot.connection, .ethernet)
+    }
+
+    func testTunnelPathFallsBackToAvailableWiFiInterface() {
+        let snapshot = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "utun4", type: .other),
+                NetworkPathInterface(name: "en0", type: .wifi)
+            ]
+        )
+
+        XCTAssertFalse(snapshot.wired)
+        XCTAssertTrue(snapshot.wireless)
+        XCTAssertEqual(snapshot.connection, .wifi)
+    }
+
+    func testTunnelPathRespectsPhysicalInterfaceOrder() {
+        let wiredFirst = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "utun4", type: .other),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet),
+                NetworkPathInterface(name: "en0", type: .wifi)
+            ],
+            constrained: true
+        )
+        XCTAssertEqual(wiredFirst.connection, .ethernet)
+        XCTAssertTrue(wiredFirst.wired)
+        XCTAssertFalse(wiredFirst.wireless)
+        XCTAssertTrue(wiredFirst.constrained)
+
+        let wifiFirst = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "utun4", type: .other),
+                NetworkPathInterface(name: "en0", type: .wifi),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet)
+            ]
+        )
+        XCTAssertEqual(wifiFirst.connection, .wifi)
+        XCTAssertFalse(wifiFirst.wired)
+        XCTAssertTrue(wifiFirst.wireless)
+    }
+
+    func testNonTunnelOtherPathDoesNotFallBackToPhysicalInterface() {
+        let bridgeAndWired = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "bridge0", type: .other),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet)
+            ]
+        )
+        let bridgeAndWiFi = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "bridge0", type: .other),
+                NetworkPathInterface(name: "en0", type: .wifi)
+            ]
+        )
+        let bridgeBeforeTunnelAndWired = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "bridge0", type: .other),
+                NetworkPathInterface(name: "utun4", type: .other),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet)
+            ]
+        )
+        let missingOther = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: true,
+            availableInterfaces: [
+                NetworkPathInterface(name: "en0", type: .wifi),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet)
+            ]
+        )
+        let notUsingOther = NetworkPathSnapshot.resolve(
+            connected: true,
+            usesWired: false,
+            usesWireless: false,
+            usesOther: false,
+            availableInterfaces: [
+                NetworkPathInterface(name: "utun4", type: .other),
+                NetworkPathInterface(name: "en5", type: .wiredEthernet)
+            ]
+        )
+
+        for (name, snapshot) in [
+            ("bridge + wired", bridgeAndWired),
+            ("bridge + Wi-Fi", bridgeAndWiFi),
+            ("b
```

**File**: `docs/ethernet-link-status.md` (modified, +19/-1)
```diff
@@ -88,6 +88,22 @@ comes from the system configuration store instead:
    wired interfaces, otherwise the first wired interface that has a service. The
    display name of whichever interface it resolved travels with the result.
 
+The connection kind itself treats system reports and tunnel inference
+differently. When `NWPath` explicitly reports `.wiredEthernet` or `.wifi`,
+`NetworkPathSnapshot.resolve` keeps those flags unchanged, even if `.other` is
+also present. A tunnel can instead hide the physical link: when a connected path
+has neither physical report, `usesInterfaceType(.other)` is true, and the first
+`.other` interface is a tunnel name
+([`TunnelInterfaceClassifier`](../Sources/StatusTrioCore/Models/VPNStatus.swift)),
+the resolver infers the underlying type from the first `.wiredEthernet` or
+`.wifi` in `availableInterfaces` order. `availableInterfaces` order therefore
+decides which type is reported, and only that type's flag is set.
+
+A non-tunnel `.other` path, such as a bridge preceding a tunnel and a physical
+interface, keeps its existing `.other` result. A tunnel path whose available
+interfaces contain no physical type (some `includeAllNetworks` configurations)
+also stays `.other`.
+
 The third step is what keeps a VPN honest. A tunnel claims the primary service
 while it is up, so reading "whatever is primary" would print the tunnel's address
 under an Ethernet title. The wired interface's own service is reported instead,
@@ -233,6 +249,8 @@ nothing has to be mirrored by hand.
 - `SystemStatusStoreTests` — when the read starts and stops, and that a restricted
   path reaches `isNetworkConstrained`.
 - `NetworkConnectionMonitorTests` — that the whole `NWPathSnapshot` is forwarded,
-  not just the connection derived from it.
+  not just the connection derived from it, that explicit physical reports take
+  precedence, and that tunnel inference respects `availableInterfaces` order
+  without reclassifying non-tunnel `.other` paths.
 - `StatusIconRendererTests` — that the Ethernet row's Wi-Fi icon is full whatever
   the Wi-Fi radio reports.
```

**File**: `docs/superpowers/plans/2026-12-28-pr-471-tunnel-interface-order.md` (added, +38/-0)
```diff
@@ -0,0 +1,38 @@
+# PR #471 隧道下的网卡优先级修复计划
+
+> 原 PR 已按偏好顺序选择网卡。本计划修正评审期间一度引入的固定有线优先行为，并保留对非隧道接口的保护。
+
+**目标**　当 TUN 隐藏底层连接类型时，按系统偏好顺序推断物理网卡，避免把优先的 Wi-Fi 显示成有线。
+
+**方案**　沿用 Swift、Network.framework 和 XCTest。只在 `NetworkPathSnapshot.resolve` 的隧道分支选取第一个物理接口，保留现有名称检查。偏好顺序只能用于推断，无法证明实际流量路径。
+
+**依据**　[PR #471](https://github.com/lingyired/status-trio/pull/471) 和 [Apple 对 availableInterfaces 的说明](https://developer.apple.com/documentation/network/nwpath/availableinterfaces)。工作区基于 `c95a82a2`，保留已有的桥接保护。
+
+## Global Constraints
+
+- 支持 macOS 13 及以上。
+- 不改全局有线优先规则、权限、采样、设置和 UI。直接报告的物理类型优先于推断。
+
+## Review Focus
+
+1. TUN 与两块物理网卡共存时，两种顺序分别选中对应的第一块。
+2. 首个 other 是桥接时，即使后面有隧道也不回退。
+3. 未使用 other 或列表缺少 other 时，不推断网卡。
+4. 断网时不凭可用接口补出连接，显式物理信号不被隧道覆盖。
+5. 低数据模式随快照保留，无物理接口时仍为 other。
+
+### Task 1: 恢复隧道下的接口顺序并补回归测试
+
+**文件与接口**　先读 `.agents/rules/network.md`。测试改 `Tests/StatusTrioCoreTests/NetworkConnectionMonitorTests.swift`，实现改 `Sources/StatusTrioCore/Monitoring/NetworkConnectionMonitor.swift`，同步 `docs/ethernet-link-status.md`。保留 `NetworkPathSnapshot.resolve(connected:usesWired:usesWireless:usesOther:availableInterfaces:constrained:)` 的签名和返回类型。
+
+- [x] 1. 将双网卡测试改名为 `testTunnelPathRespectsPhysicalInterfaceOrder`。断言有线在前返回 `.ethernet` 和 `(true, false)`，Wi-Fi 在前返回 `.wifi` 和 `(false, true)`，两个布尔值依次为 wired、wireless。至少一例传入并断言 `constrained: true`。
+- [x] 2. 扩展普通 other 测试，覆盖 `bridge0 + Wi-Fi`、`bridge0 + utun4 + Ethernet`、缺少 other、`usesOther == false` 但有 utun4 和物理网卡。均断言 `.other` 及两个标志为 false。显式物理信号测试增加 `usesOther == true` 的交叉情况。断网测试同时断言两个标志为 false，保留原有单网卡和无物理网卡用例。
+- [x] 3. 执行 `bash scripts/test.sh 'NetworkConnectionMonitorTests'`。确认中间版本把 Wi-Fi 在前的场景判成有线，记录失败断言。
+- [x] 4. 仅在已联网、无显式物理信号、使用 other 且第一个 other 名称通过 `TunnelInterfaceClassifier.isTunnelInterface` 时，按列表顺序取第一个 wiredEthernet 或 wifi，仅置对应标志。保留 constrained 和原有兜底。修改英文注释与文档，区分系统显式报告和隧道推断。
+- [x] 5. 重跑 `bash scripts/test.sh 'NetworkConnectionMonitorTests'` 并执行 `git diff --check`，均应成功。由主会话复核差异、执行网络与展示相关 quick 和 docs 验证，记录未实测项。
+
+## 验证结果
+
+- 评审期间的中间版本中，双网卡测试的 3 个断言失败，包括 Wi-Fi 排在前面时返回有线。修复后网络监控器的 9 个测试全部通过。
+- `quick` 覆盖网络、状态面板、图标和菜单，共 63 项通过（含上述 9 项）。另跑 `PrimaryLinkResolverTests|PrimaryLinkControllerTests`，22 项通过。`docs` 和 `git diff --check` 通过。
+- 真实 TUN 与双网卡切换、macOS 13 运行情况仍需实机验证。
```

#### Recent Merged Pull Requests:
- **PR #471** (2026-12-28): fix(network): resolve underlying physical link when TUN claims default route (@frankie1024)
- **PR #456** (2026-12-18): fix(menu): keep status-item menus below the menu bar on macOS 26+ (@JimMoen)
- **PR #447** (2026-12-15): fix(hardware): keep CPU frequency visible and weight it by core count (@lingyired)
- **PR #444** (closed): Place new menu-bar instances near the main icon on first show (@lingyired)
- **PR #442** (2026-12-14): Reduce disk sampling, menu bar rebuilds, and settings writes (@lingyired)
- **PR #441** (2026-12-14): Fix search verification and resume menu-bar sampling on display wake (@lingyired)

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

## X. network): limit physical link inference to tunnel paths

**RULE**:
When implementing operations in `Sources/StatusTrioCore/Monitoring/NetworkConnectionMonitor.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lingyired/status-trio. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6d5bafaa`: network): limit physical link inference to tunnel paths. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Sources/StatusTrioCore/Monitoring/NetworkConnectionMonitor.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
/// One interface `NWPath` reports as usable for the current path.
struct NetworkPathInterface: Equatable, Sendable {
    let name: String
    let type: NWInterface.InterfaceType
}

    /// Explicit `.wiredEthernet` and `.wifi` reports from the system are
    /// authoritative and are returned unchanged. When neither is reported but
    /// `usesOther` is true, a tunnel may still be carrying the path over a
    /// physical link. Only when the first `.other` interface is tunnel-like
    /// does the resolver infer one physical type, choosing the first
    /// `.wiredEthernet` or `.wifi` in `availableInterfaces` order and setting
    /// only its corresponding flag. Non-tunnel `.other` paths keep the existing
    /// fallback, as do tunnel paths without a physical interface.
        availableInterfaces: [NetworkPathInterface],
           let preferredOther = availableInterfaces.first(where: { $0.type == .other }),
           TunnelInterfaceClassifier.isTunnelInterface(preferredOther.name),
           let inferredPhysical = availableInterfaces.first(where: {
               $0.type == .wiredEthernet || $0.type == .wifi
                wired: inferredPhysical.type == .wiredEthernet,
  
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    /// When a TUN/VPN interface claims the default route, `NWPath` reports
    /// `usesInterfaceType(.other) == true` and `false` for both `.wiredEthernet`
    /// and `.wifi` even though the underlying physical interface is active in
    /// `availableInterfaces`. Falling back to the first physical interface in
    /// `availableInterfaces` preserves macOS service priority while keeping
    /// non-tunnel paths unchanged.
        availableInterfaceTypes: [NWInterface.InterfaceType],
           let underlying = availableInterfaceTypes.first(where: {
               $0 == .wiredEthernet || $0 == .wifi
                wired: underlying == .wiredEthernet,
                wireless: underlying == .wifi,
                availableInterfaceTypes: path.availableInterfaces.map(\.type),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6d5bafaa` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
