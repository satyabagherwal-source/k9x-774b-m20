# Domain G — Architecture Intelligence: Architecture Intelligence: gauthierpiarrette-highball-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gauthierpiarrette-highball-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T00:59:23.876Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gauthierpiarrette-highball-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gauthierpiarrette-highball-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T00:59:23.876Z`  
> **Learning ID**: `LEARN-EVO-gauthierpiarrette-highball-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gauthierpiarrette-highball-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gauthierpiarrette-highball-learnings.md`  
> **Source**: github ([https://github.com/gauthierpiarrette/highball](https://github.com/gauthierpiarrette/highball))  
> **Source Version**: `7aa738d8`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T00:58:58.491Z  
> **Learning ID**: `learn-github-gauthierpiarrette-highball`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): gauthierpiarrette/highball

> **Canonical Artifact**: `07_PROJECT_LEARNING/gauthierpiarrette-highball-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/gauthierpiarrette/highball](https://github.com/gauthierpiarrette/highball))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T00:58:58.483Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `gauthierpiarrette/highball`
- **Description**: Run Windows games on Apple Silicon — free, open source, with an open compatibility database that tells you what actually works.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2582 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Scripts/validate-engine-manifests.py`
```
#!/usr/bin/env python3
"""Validate shipped manifests against the repository-owned v0 JSON Schema.

Run with jsonschema==4.25.1 installed. Optional arguments select other manifests.
No remote schemas or engine archives are fetched.
"""

from copy import deepcopy
import json
from pathlib import Path
import sys

from jsonschema import Draft202012Validator


def main():
    root = Path(__file__).resolve().parent.parent
    schema = json.loads((root / "schemas/engine-manifest-v0.schema.json").read_text())
    Draft202012Validator.check_schema(schema)
    validator = Draft202012Validator(schema, format_checker=Draft202012Validator.FORMAT_CHECKER)
    fixture = json.loads((root / "Tests/Fixtures/engine-manifest-validation.json").read_text())
    failed = False
    for case in fixture["cases"]:
        document = deepcopy(fixture["base"])
        for change in case["changes"]:
            target = document
            for key in change["path"][:-1]:
                target = target[key]
            key = change["path"][-1]
            if change.get("remove"):
                target.pop(key)
            else:
                target[key] = change["value"]
        if validator.is_valid(document) != case["valid"]:
            print(f"Schema contract regression: {case['name']}", file=sys.stderr)
            failed = True
    files = [Path(arg) for arg in sys.argv[1:]] if sys.argv[1:] else [
        root / "spike/engine-manifest.json", *sorted((root / "spike/engines").glob("*.json"))
    ]
    for file in files:
        try:
            manifest = json.loads(file.read_text())
        except (OSError, ValueError) as error:
            print(f"{file}: {error}", file=sys.stderr)
            failed = True
            continue
        for error in sorted(validator.iter_errors(manifest), key=lambda e: str(list(e.absolute_path))):
            location = ".".join(map(str, error.absolute_path)) or "<root>"
            print(f"{file}: {location}: {error.message}", file=sys.stderr)
            failed = True
    if failed:
        return 1
    print(f"Validated {len(files)} engine manifests and {len(fixture['cases'])} contract cases against the v0 schema.")
    return 0


if __name__ == "__main__":
    sys.exit(main())

```

### Core Architecture Module: `Sources/HighballApp/AppState.swift`
```
import AppKit
import Foundation
import HighballKit
import Observation
import os

/// The Settings tabs, so a deep link can select one.
enum SettingsTab: Hashable { case general, environments, engine, troubleshooting }

/// A cloud-save conflict: this Mac's saves and the cloud's both changed since the last sync, so
/// nothing moved and the player picks which copy wins (GOGSaves, EpicSaves).
struct GOGSaveConflict: Identifiable {
    enum Choice { case useCloud, keepMac, skip }
    let id = UUID()
    let title: String
    /// Asked before Play (the launch waits) or after the game ended.
    let beforePlay: Bool
    /// An Epic game's (EpicSaves), and whether it is the first sync of saves on both sides.
    var epic = false
    var firstSync = false
    let resolve: (Choice) -> Void
}

@Observable @MainActor
final class AppState {
    var engines: [InstalledEngine] = []
    /// frame generation shim directory per engine id, resolved once in refresh() so the settings view does not repair links on every redraw
    var lsfgShimDirs: [String: URL] = [:]
    var bottles: [Bottle] = []
    /// Directories under bottles/ that aren't loadable bottles. Shown alongside the real
    /// ones so a bottle whose settings file is gone still has somewhere to be acted on (#38).
    var damagedBottles: [DamagedBottle] = []
    /// Bottles with a delete in flight. Their rows show it and refuse a second click.
    var deletingBottles: Set<String> = []
    var selectedBottle: String?
    /// Which Settings tab to show. A deep link (the library's "Open Troubleshooting") sets it
    /// before opening the window; the TabView binds its selection to it.
    var settingsTab: SettingsTab = .general
    var gamesByBottle: [String: [SteamGame]] = [:]
    /// The library can look empty while its first store scans are still running. Keep the
    /// connect/install empty state out of view until those scans have had a chance to populate it.
    private(set) var steamOwnedLibraryLoaded = false
    private(set) var epicLibraryLoaded = false
    private(set) var gogLibraryLoaded = false
    private(set) var gogMacLibraryLoaded = false
    var libraryLoading: Bool {
        !steamOwnedLibraryLoaded || !epicLibraryLoaded || !gogLibraryLoaded || !gogMacLibraryLoaded || epicLoading || gogLoading
    }
    /// What Battle.net installed in each bottle, from its own records (BattleNetLibrary, highball#417).
    var battleNetByBottle: [String: [BattleNetGame]] = [:]
    /// The Steam account's games per bottle, installed or not (SteamOwnedLibrary, highball#199).
    var steamOwnedByBottle: [String: [OwnedSteamGame]] = [:]
    /// What Steam's app data says about each owned game's Mac build (MacAppInfoBuild), by appid.
    /// Built with steamOwnedByBottle, so the library's tiles look it up instead of searching.
    var macAppInfoByAppID: [Int: MacAppInfoBuild] = [:]
    var gameDB = GameDB(directories: [])

    // Long-running work
    var busy = false
    var busyTitle = ""
    var stage = ""
    var logLines: [String] = []
    var showLog = false
    // Onboarding legibility (#31): a first-time user should never have to guess whether
    // something is working, finished, or stuck.
    var stageHint = ""                  // recipe-declared "slow step, this is normal" text
    var busyStartedAt: Date?            // drives the "running for N min" row
    var busyExpected: String?           // human duration ("usually 20–40 minutes")
    var lastOutputAt: Date?             // liveness: when the task last produced output
    var doneState: DoneState?           // explicit success panel with an optional next step
    struct DoneState {
        var title: String
        var ctaTitle: String?
        var cta: (() -> Void)?
        /// No done row: a session or the Steam row took over from the busy operation.
        var silent = false
        static let handedOff = DoneState(title: "", ctaTitle: nil, cta: nil, silent: true)
    }
    // The activity strip (UX plan 0.5): what the busy operation can show beyond its title.
    struct Transfer: Equatable { var received: Int64; var total: Int64? }
    var busyProgress: Transfer?         // bytes of the current download, for the bar
    var transferRate: Double?           // measured bytes per second, never a prediction
    /// How a busy operation can be stopped, and what stopping does. A download stops cleanly
    /// (the partial file stays); a launch stops by ending the bottle's processes.
    enum BusyStop {
        case cancelTask(label: String)
        case killBottle(Bottle, label: String)
        /// A Windows step (installer, recipe) cannot stop cleanly: the bottle is ended and the
        /// repair path runs right after, and the button says so (UX plan §3.3).
        case killBottleThenRepair(Bottle, label: String)
        var label: String {
            switch self {
            case .cancelTask(let l), .killBottle(_, let l), .killBottleThenRepair(_, let l): return l
            }
        }
        var stoppedTitle: String {
            switch self {
            case .cancelTask: return L("Stopped. Nothing already downloaded is lost.")
            case .killBottle: return L("Stopped.")
            case .killBottleThenRepair: return L("Stopped. Repairing the environment so nothing half-installed stays behind.")
            }
        }
        var bottleToRepair: Bottle? {
            if case .killBottleThenRepair(let b, _) = self { return b }
            return nil
        }
    }
    var busyStop: BusyStop?
    @ObservationIgnored private var busyTask: Task<Void, Never>?
    @ObservationIgnored private var transferSamples: [ActivityText.Sample] = []
    @ObservationIgnored private var stopRequested = false

    // Onboarding
    var rosettaInstalled = true
    /// Rosetta stopped working on a Mac that already has an engine that needs it: the app asks to install it.
    var rosettaMissing = false
    /// Get started will install Rosetta first: the Mac lacks it and the bundled engine needs it.
    var setupInstallsRosetta = false
    /// Whether the engine Get started installs is Intel code. Every engine shipped so far is; the
    /// arm64 line (private/notes/rosetta-transition-plan.md) says `requires: []` and skips Rosetta.
    static var bundledEngineRequiresRosetta: Bool {
        guard let url = bundledManifest, let m = try? EngineManifest.load(from: url) else { return true }
        return m.requiresRosetta
    }

    /// Installs Rosetta for an existing install, from the ask that rosettaMissing raises.
    func installRosettaNow() {
        rosettaMissing = false
        runBusy(L("Installing Rosetta, Apple's compatibility layer"), expected: L("a minute or two")) { [self] in
            try await Self.installRosetta()
            await MainActor.run { self.rosettaInstalled = true; self.appendLog("Rosetta installed"); self.refresh() }
        }
    }
    var needsOnboarding = false
    var showGPTKLicense = false
    var gptkLicenseText = ""

    // Crash follow-up
    var crashSuggestion: CrashSuggestion?
    struct CrashSuggestion {
        let program: String
        /// The bottle that was actually launched. The alert used to edit `selectedBottle`, which
        /// `launchGame` never sets — so accepting could rewrite an unrelated bottle, or none.
        let bottleName: String
        /// The renderer to offer next.
        let renderer: Renderer
        let logPath: String
        /// The renderer the program actually ran under, and how long it lived: the facts the
        /// alert can state as detected.
        var current: Renderer
        var seconds: Int
        /// Another installed engine to offer as the second way out, when there is one.
        var alternateEngine: InstalledEngine? = nil
        /// The library item this launch belongs to, when it is a game: accepting then changes the
        /// mode for that game alone, never the whole environment.
        var itemID: String? = nil
    }

    /// A game that ran, badly by the player's account, with another mode to try next time (the
    /// guided renderer trial, ux-plan item 1). One click sets it for this game only.
    struct RendererTrial {
        let itemID: String
        let title: String
        let current: Renderer
        let next: Renderer
    }
    var rendererTrial: RendererTrial?

    /// Graphics modes chosen per game (library id), the store's copy for the views.
    var libraryOverrides: [String: Renderer] = [:]
    func rendererOverride(for item: LibraryItem) -> Renderer? { libraryOverrides[item.id] }
    /// Launch arguments the player set for a game (highball#236), by library id.
    var libraryLaunchArgs: [String: [String]] = [:]
    func launchArguments(for item: LibraryItem) -> [String] { libraryLaunchArgs[item.id] ?? [] }
    func setLaunchArguments(_ line: String, for item: LibraryItem) {
        let args = ArgumentLine.split(line)
        guard args != launchArguments(for: item) else { return }
        libraryStore.setLaunchArguments(args, for: item.id)
        libraryLaunchArgs = libraryStore.launchArguments()
        appendLog(args.isEmpty ? "\(item.id): launch arguments cleared" : "\(item.id): launch arguments set to \(ArgumentLine.join(args))")
    }
    /// The display (CoreGraphics UUID) a game's window moves to, by library id.
    var libraryDisplays: [String: String] = [:]
    func displayChoice(for item: LibraryItem) -> String? { libraryDisplays[item.id] }
    func setDisplay(_ uuid: String?, for item: LibraryItem) {
        guard uuid != displayChoice(for: item) else { return }
        if uuid != nil { _ = WindowMover.ensureTrusted(prompt: true) }
        libraryStore.setDisplay(uuid, for: item.id)
        libraryDisplays = libraryStore.displayChoices()
        let name = uuid.flatMap { u in Monitor.connected().first { $0.id == u }?.name }
        appendLog(uuid == nil ? "\(item.id): display back to the main one" : "\(item.id): display set to \(name ?? "a disconnected display")")
    }
    func
```

### Core Architecture Module: `Sources/HighballApp/EngineChooser.swift`
```
import AppKit
import SwiftUI
import HighballKit

/// Displays the engine selected for a new environment.
struct EngineSummary: View {
    let choice: EngineChoice?
    let isDefault: Bool

    var body: some View {
        if let choice {
            VStack(alignment: .leading, spacing: 6) {
                Text(verbatim: choice.displayName).font(.headline).textSelection(.enabled)
                if choice.displayName != choice.id {
                    Text(verbatim: choice.id).font(.caption.monospaced()).foregroundStyle(.secondary).textSelection(.enabled)
                }
                EngineChoiceDetails(choice: choice, isDefault: isDefault)
            }
            .fixedSize(horizontal: false, vertical: true)
        } else {
            Text(L("No engine is installed yet. Reinstall Highball, or restart it to finish setup."))
                .font(.callout).foregroundStyle(.secondary)
        }
    }
}

private struct EngineChoiceDetails: View {
    let choice: EngineChoice
    let isDefault: Bool

    var body: some View {
        VStack(alignment: .leading, spacing: 4) {
            if choice.arch != nil {
                Text(choice.arch == "arm64" ? L("Native Apple silicon") : L("Runs through Rosetta"))
                    .foregroundStyle(.secondary)
            }
            ViewThatFits(in: .horizontal) {
                HStack(spacing: 8) { EngineChoiceBadges(choice: choice, isDefault: isDefault) }
                VStack(alignment: .leading, spacing: 4) { EngineChoiceBadges(choice: choice, isDefault: isDefault) }
            }
            if !choice.supported, let floor = choice.minMacOS {
                Text(String(format: L("This engine requires macOS %@ or later."), floor)).foregroundStyle(HB.amber)
            }
        }.font(.caption)
    }
}

private struct EngineChoiceBadges: View {
    let choice: EngineChoice
    let isDefault: Bool

    var body: some View {
        Text(choice.missing ? L("Missing") : choice.installed ? L("Installed") : L("Download"))
        if !choice.installed, !choice.missing, choice.downloadBytes > 0 {
            Text(verbatim: ByteCountFormatter.string(fromByteCount: Int64(choice.downloadBytes), countStyle: .file))
        }
        if isDefault { Text(L("Default")) }
        if choice.custom { Text(L("Custom")) }
        if choice.channel == EngineChannels.preview { Text(L("Preview")) }
        if choice.channel == EngineChannels.beta { Text(L("Beta")) }
    }
}

/// Creation keeps the selected engine as a draft until the user applies it.
struct EngineChooser: View {
    @Environment(AppState.self) private var state
    @Environment(\.dismiss) private var dismiss
    let onSelect: (String) -> Void
    @State private var draftID: String
    @AppStorage(EngineStore.showOlderRevisionsKey) private var showOlderRevisions = false

    init(selectionID: String, onSelect: @escaping (String) -> Void) {
        self.onSelect = onSelect
        _draftID = State(initialValue: selectionID)
    }

    var body: some View {
        let choices = state.engineChoices(selectedID: draftID, allRevisions: showOlderRevisions)
        let selected = choices.first { $0.id == draftID }
        VStack(alignment: .leading, spacing: 16) {
            Text(L("Choose an engine")).font(.title2.bold())
            Text(L("Choose what this environment will run with."))
                .font(.callout).foregroundStyle(.secondary).fixedSize(horizontal: false, vertical: true)
            ScrollView {
                VStack(alignment: .leading, spacing: 16) {
                    EngineChoiceList(choices: choices, selection: $draftID, defaultID: state.defaultEngine?.id)
                    if !choices.contains(where: { $0.selectable && $0.id != draftID }) {
                        Text(L("No other compatible engines are available for this Mac."))
                            .font(.caption).foregroundStyle(.secondary)
                    }
                    Toggle(L("Show older engine revisions"), isOn: $showOlderRevisions)
                }.padding(2)
            }
            .frame(maxHeight: 390)
            EngineChooserActivity()
            HStack {
                Button(L("Cancel")) { dismiss() }.keyboardShortcut(.cancelAction)
                Spacer()
                Button(L("Use engine")) {
                    guard let selected, selected.selectable else { return }
                    onSelect(selected.id)
                    dismiss()
                }
                .keyboardShortcut(.defaultAction)
                .disabled(state.busy || selected?.selectable != true)
            }
        }
        .padding(22)
        .frame(width: 560)
    }
}

private struct EngineChoiceList: View {
    let choices: [EngineChoice]
    @Binding var selection: String
    let defaultID: String?

    var body: some View {
        VStack(spacing: 8) {
            ForEach(choices) { choice in
                EngineChoiceRow(choice: choice, selected: choice.id == selection,
                                isDefault: choice.id == defaultID) {
                    selection = choice.id
                    NSAccessibility.post(element: NSApp as Any, notification: .announcementRequested,
                                         userInfo: [.announcement: String(format: L("Selected engine: %@"), choice.displayName), .priority: NSAccessibilityPriorityLevel.medium.rawValue])
                }
            }
        }
    }
}

private struct EngineChoiceRow: View {
    let choice: EngineChoice
    let selected: Bool
    let isDefault: Bool
    let select: () -> Void

    var body: some View {
        Button(action: select) {
            HStack(alignment: .top, spacing: 12) {
                Image(systemName: selected ? "largecircle.fill.circle" : "circle").padding(.top, 2).accessibilityHidden(true)
                EngineSummary(choice: choice, isDefault: isDefault)
                    .frame(maxWidth: .infinity, alignment: .leading)
            }
            .padding(12)
            .contentShape(Rectangle())
            .background(RoundedRectangle(cornerRadius: 10).fill(selected ? HB.amber.opacity(0.12) : HB.card))
            .overlay(RoundedRectangle(cornerRadius: 10).stroke(selected ? HB.amber : HB.cardStroke))
        }
        .buttonStyle(.plain)
        .disabled(!choice.selectable)
        .accessibilityElement(children: .combine)
        .accessibilityAddTraits(selected ? .isSelected : [])
    }
}

struct EnvironmentEnginePicker: View {
    @Environment(AppState.self) private var state
    @Environment(\.dismiss) private var dismiss
    let engineID: String
    let bottleName: String
    @AppStorage(EngineStore.showOlderRevisionsKey) private var showOlderRevisions = false
    @State private var newEnvironmentEngine: EngineChoice?

    var body: some View {
        let choices = state.engineChoices(currentID: engineID, allRevisions: showOlderRevisions)
        let current = choices.first { $0.id == engineID }
        Picker(L("Engine"), selection: Binding(
            get: { engineID },
            set: { id in
                guard !state.busy, id != engineID,
                      let choice = choices.first(where: { $0.id == id }), choice.selectable else { return }
                if choice.requiresNewEnvironment {
                    newEnvironmentEngine = choice
                } else {
                    // The main window hosts the switch review, progress and any error.
                    dismiss()
                    MainWindow.ensureOpen()
                    state.engineTransition = .init(bottleName: bottleName, targetID: choice.id)
                }
            }
        )) {
            ForEach(choices) { choice in
                Text(verbatim: label(for: choice))
                    .tag(choice.id)
                    .disabled(!choice.selectable)
            }
        }
        .pickerStyle(.menu)
        .disabled(state.busy)
        .sheet(item: $newEnvironmentEngine) { choice in
            CreateBottleSheet(engineID: choice.id, suggestedName: state.availableEnvironmentName(bottleName + " - " + choice.displayName),
                              sourceEnvironment: bottleName)
        }

        Toggle(L("Show older engine revisions"), isOn: $showOlderRevisions)
        if current?.installed == false {
            Button(L("Install again")) { state.reinstallEngine(engineID) }
                .disabled(state.busy || current?.supported != true)
        }
        Text(L("Changing the engine affects every program in this environment. You’ll review the switch before anything changes."))
            .font(.caption).foregroundStyle(.secondary)
    }

    private func label(for choice: EngineChoice) -> String {
        var details: [String] = []
        if choice.missing { details.append(L("Missing")) }
        else if !choice.installed { details.append(L("Download")) }
        if choice.custom { details.append(L("Custom")) }
        if choice.requiresNewEnvironment { details.append(L("Requires a new environment")) }
        if !choice.supported, let floor = choice.minMacOS {
            details.append(String(format: L("This engine requires macOS %@ or later."), floor))
        }
        let name = choice.displayName == choice.id ? choice.id : "\(choice.displayName) · \(choice.id)"
        guard !details.isEmpty else { return name }
        return "\(name) (\(details.joined(separator: " · ")))"
    }
}

/// Keep ongoing work visible while the chooser is open for inspection.
private struct EngineChooserActivity: View {
    @Environment(AppState.self) private var state

    var body: some View {
        if state.busy {
            HStack {
                ProgressView().controlSize(.small)
                Text(L(state.busyTitle)).font(.caption)
                Spacer()
                if let stop = state.busyStop { Button(stop.label) { state.stopBusy() } }
            }
        }
    }
}

```

### Core Architecture Module: `Sources/HighballApp/EnginePane.swift`
```
import SwiftUI
import HighballKit

/// Highball chooses the default for new environments. Each existing environment
/// has its own engine, so selecting a row here must never switch it.
struct EnginePane: View {
    @Environment(AppState.self) private var state
    @State private var removing: InstalledEngine?
    @State private var sizes: [String: String] = [:]

    var body: some View {
        if let engine = state.defaultEngine {
            let removable = state.removableEngines
            let unusedIDs = Set(removable.map(\.id))
            let used = state.engines.filter { $0.id != engine.id && !unusedIDs.contains($0.id) }
            let update = state.engineUpdate
            let names = Dictionary(grouping: state.bottles, by: \.settings.engineID).mapValues { $0.map(\.name) }
            ScrollView {
                VStack(alignment: .leading, spacing: 20) {
                    PreferenceSection(title: L("Default engine"),
                                      subtitle: L("Highball uses Wine to run Windows games on your Mac. New environments start with this version.")) {
                        InstalledEngineRow(engine: engine, users: names[engine.id] ?? [], isDefault: true,
                                           upToDate: update == nil && engine.id == AppState.bundledManifestID)
                            .id(engine.id)
                        if let update {
                            Divider()
                            EngineUpdateRow(update: update, repair: update.id == engine.id)
                        }
                        if update?.id != engine.id, engine.ships("d3dmetal") {
                            Divider()
                            DirectXSupportRow(engine: engine)
                        }
                    }
                    if !used.isEmpty || !removable.isEmpty {
                        PreferenceSection(title: L("Other installed engines")) {
                            ForEach(used, id: \.id) { other in
                                InstalledEngineRow(engine: other, users: names[other.id] ?? [], isDefault: false)
                                if other.id != used.last?.id || !removable.isEmpty { Divider() }
                            }
                            ForEach(removable, id: \.id) { unused in
                                InstalledEngineRow(engine: unused, users: [], isDefault: false, size: sizes[unused.id]) {
                                    removing = unused
                                }
                                if unused.id != removable.last?.id { Divider() }
                            }
                        }
                    }
                    if !state.bottles.isEmpty {
                        HStack(spacing: 16) {
                            Text(L("To switch engines, open an environment’s settings and choose Advanced."))
                                .font(.callout).foregroundStyle(.secondary)
                                .fixedSize(horizontal: false, vertical: true)
                            Spacer(minLength: 0)
                            Button(L("Open Environments")) { state.settingsTab = .environments }
                        }
                    }
                }
                .padding(.horizontal, 28)
                .padding(.vertical, 24)
                .frame(maxWidth: 820)
            }
            .task(id: removable.map(\.root)) {
                // Walk unused engines one at a time, away from the main thread.
                sizes = [:]
                for unused in removable {
                    let root = unused.root
                    let bytes = await Task.detached(priority: .utility) { EngineStore.diskBytes(of: root) }.value
                    guard !Task.isCancelled else { return }
                    if bytes > 0 {
                        sizes[unused.id] = ByteCountFormatter.string(fromByteCount: bytes, countStyle: .file)
                    }
                }
            }
            .confirmationDialog(String(format: L("Remove %@?"), removing?.manifest.settingsTitle ?? ""),
                                isPresented: Binding(get: { removing != nil }, set: { if !$0 { removing = nil } }),
                                titleVisibility: .visible, presenting: removing) { target in
                Button(L("Remove"), role: .destructive) { state.removeEngine(target.id) }.disabled(state.busy)
                Button(L("Cancel"), role: .cancel) {}
            } message: { target in
                Text(String(format: L("No environment uses %@. Highball can download it again if a game needs it."), target.id))
            }
        } else if let missing = state.homeUnavailable {
            // The engines are on a drive that is not connected, not missing (#24).
            ContentUnavailableView(L("Your Highball folder is not connected"), systemImage: "externaldrive.badge.questionmark",
                                   description: Text(String(format: L("Highball keeps its engines and environments in %@, and that location is not available right now. Connect the drive and relaunch, or go back to the default location on this Mac."), missing.path)))
        } else {
            ContentUnavailableView(L("No engine installed"), systemImage: "gearshape.2",
                                   description: Text(L("Finish setup in the main Highball window to run Windows games.")))
        }
    }
}

private extension EngineManifest {
    // Older manifests list their components after the name and omit the revision.
    // Keep revisions distinct in the list and the complete name in Details.
    var settingsTitle: String {
        guard let separator = displayName.range(of: " + "),
              let revision = EngineManifest.revision(of: id) else { return displayName }
        return "\(displayName[..<separator.lowerBound]) r\(revision)"
    }
}

private struct InstalledEngineRow: View {
    @Environment(AppState.self) private var state
    let engine: InstalledEngine
    let users: [String]
    let isDefault: Bool
    var upToDate = false
    var size: String? = nil
    var remove: (() -> Void)? = nil
    @State private var expanded = false

    private var usage: String {
        if let name = users.first, users.count == 1 {
            return String(format: L("Used by the “%@” environment"), name)
        }
        if users.count > 1 { return String(format: L("Used by %d environments"), users.count) }
        if isDefault { return L("No environments use this engine yet.") }
        if let size { return String(format: L("Unused · %@"), size) }
        return L("Unused")
    }

    var body: some View {
        VStack(alignment: .leading, spacing: 12) {
            HStack(spacing: 14) {
                Image(systemName: isDefault ? "gearshape.2.fill" : "shippingbox")
                    .font(.system(size: isDefault ? 24 : 17))
                    .foregroundStyle(isDefault ? HB.amber : .secondary)
                    .frame(width: 38, height: 38)
                    .background(HB.amber.opacity(isDefault ? 0.12 : 0), in: RoundedRectangle(cornerRadius: 9))
                    .accessibilityHidden(true)
                VStack(alignment: .leading, spacing: 4) {
                    Text(engine.manifest.settingsTitle)
                        .font(isDefault ? .title2.weight(.semibold) : .body.weight(.medium))
                        .textSelection(.enabled)
                    Text(usage).font(.callout).foregroundStyle(.secondary)
                }
                .fixedSize(horizontal: false, vertical: true)
                Spacer(minLength: 0)
                if upToDate {
                    Label(L("Up to date"), systemImage: "checkmark.circle.fill").foregroundStyle(HB.good).fixedSize()
                }
                if let remove {
                    Button(L("Remove…"), role: .destructive, action: remove)
                        .disabled(state.busy)
                        .accessibilityLabel(String(format: L("Remove %@…"), engine.manifest.settingsTitle))
                }
                Button {
                    expanded.toggle()
                } label: {
                    HStack(spacing: 5) {
                        Text(L("Details"))
                        Image(systemName: expanded ? "chevron.up" : "chevron.down").font(.caption.weight(.semibold))
                    }
                    .frame(minHeight: 24).contentShape(Rectangle())
                }
                .buttonStyle(.plain)
                .foregroundStyle(.secondary)
                .help(String(format: L("Details for %@"), engine.manifest.settingsTitle))
                .accessibilityLabel(String(format: L("Details for %@"), engine.manifest.settingsTitle))
                .accessibilityValue(expanded ? L("Expanded") : L("Collapsed"))
            }
            if expanded { EngineDetails(engine: engine, users: users).padding(.leading, 52) }
        }
        .padding(.vertical, isDefault ? 14 : 10)
    }
}

private struct EngineDetails: View {
    let engine: InstalledEngine
    let users: [String]

    var body: some View {
        let renderers: [Renderer] = [.dxmt, .dxvk, .d3dmetal, .vkd3d]
        let layers = renderers.filter { engine.rendererDir($0.rawValue) != nil }.map(GamePageCopy.plainName)
        Grid(alignment: .leading, horizontalSpacing: 18, verticalSpacing: 6) {
            GridRow {
                Text(L("Engine ID")).foregroundStyle(.secondary)
                Text(engine.id).monospaced()
            }
            if engine.manifest.settingsTitle != engine.manifest.displayName {
                GridRow {
                    Text(L("Full name")).foregroundStyle(.secondary)
                    Text(engine.manifest.displayName)
                }
            }
            if users.count > 1 {
                GridRow {
                    Text(L("Environments")).foregroundStyle(.secondary)
                    Text(users.formatted(.list(type: .and).locale(Locale(identifier: L10n.currentLan
```

### Core Architecture Module: `Sources/HighballApp/EngineTransitionSheet.swift`
```
import SwiftUI
import HighballKit

/// The page a player sees after picking another engine on an environment's page (highball#254,
/// from PR #230 by @matiasmg-ok): what moves, what stays, the steps, and then the steps as they
/// happen. The work itself is the usual move on the activity strip, so closing the page never
/// stops anything (UX plan 0.5: what takes time lives on the strip, never modal).
struct EngineTransitionSheet: View {
    @Environment(AppState.self) private var state
    @Environment(\.dismiss) private var dismiss
    let transition: AppState.EngineTransition
    @State private var started = false
    /// The steps as they were when Switch was pressed: afterwards the environment is on the new
    /// engine and the engine is installed, so a fresh plan would drop the steps that just ran.
    @State private var frozen: EngineSwitchPlan?
    /// The engine the environment had when Switch was pressed. Once the move saves, the bottle
    /// reads the new engine, and the line below would name it twice.
    @State private var fromID: String?

    private var bottle: Bottle? { state.bottles.first { $0.name == transition.bottleName } }
    private var target: EngineManifest? {
        state.engines.first { $0.id == transition.targetID }?.manifest
            ?? AppState.knownManifests.first { $0.id == transition.targetID }
    }
    private var installed: Bool { state.engines.contains { $0.id == transition.targetID } }
    private var plan: EngineSwitchPlan { frozen ?? livePlan }
    private var livePlan: EngineSwitchPlan {
        let current = bottle.flatMap { b in state.engines.first { $0.id == b.settings.engineID }?.manifest }
        let refreshes = target.map { EngineManifest.needsPrefixRefresh(from: current, to: $0) } ?? true
        return EngineSwitchPlan(engineInstalled: installed, refreshesWindows: refreshes)
    }
    private var programs: [String] { bottle.map { state.programNames(in: $0) } ?? [] }

    var body: some View {
        VStack(alignment: .leading, spacing: 16) {
            VStack(alignment: .leading, spacing: 4) {
                HB.eyebrow(L("Engine"))
                Text(String(format: L("Switch '%@' to %@"), transition.bottleName, targetName))
                    .font(.title2.bold())
                Text(verbatim: transition.targetID).font(.caption.monospaced()).foregroundStyle(.tertiary)
                if let currentID = fromID ?? bottle?.settings.engineID {
                    Text(String(format: L("From %@ to %@"), currentID, transition.targetID))
                        .font(.caption).foregroundStyle(.secondary).fixedSize(horizontal: false, vertical: true)
                }
            }

            section(L("What moves"), programs.isEmpty
                    ? L("The environment and everything in it. Programs installed later run on the new engine too.")
                    : String(format: L("Everything in this environment moves to the new engine, including %@."), programList))
            section(L("What stays"), L("Everything installed, your saves and Steam's sign-in. The engine you leave stays installed, so switching back is the same step."))

            VStack(alignment: .leading, spacing: 8) {
                Text(L("Steps")).font(.callout.weight(.medium))
                ForEach(plan.steps, id: \.self) { step in
                    stepRow(step)
                }
            }
            .padding(12)
            .frame(maxWidth: .infinity, alignment: .leading)
            .background(RoundedRectangle(cornerRadius: 10).fill(HB.card))
            .overlay(RoundedRectangle(cornerRadius: 10).stroke(HB.cardStroke))

            if started, state.engineSwitchSucceeded == false {
                Text(L("The switch did not finish. The environment keeps the engine it had, and the message at the bottom of the window says why."))
                    .font(.callout).foregroundStyle(HB.bad).fixedSize(horizontal: false, vertical: true)
            } else if !started, state.busy {
                Text(L("Something else is running. The switch can start once it finishes."))
                    .font(.caption).foregroundStyle(.secondary)
            }

            HStack {
                if started && state.engineSwitchSucceeded == nil {
                    Text(L("You can close this page, the switch carries on at the bottom of the window."))
                        .font(.caption).foregroundStyle(.secondary)
                }
                Spacer()
                if !started {
                    Button(L("Cancel")) { dismiss() }.keyboardShortcut(.cancelAction)
                    Button(L("Switch")) {
                        frozen = livePlan
                        fromID = bottle?.settings.engineID
                        started = true
                        state.startEngineTransition(transition)
                    }
                    .keyboardShortcut(.defaultAction)
                    .buttonStyle(.borderedProminent)
                    .disabled(state.busy || bottle == nil || target == nil)
                } else if state.engineSwitchSucceeded == nil {
                    Button(L("Hide")) { dismiss() }.keyboardShortcut(.cancelAction)
                } else {
                    Button(L("Done")) { dismiss() }
                        .keyboardShortcut(.defaultAction)
                        .buttonStyle(.borderedProminent)
                }
            }
        }
        .padding(22)
        .frame(width: 520)
        .onChange(of: state.debugStartEngineTransition) { _, go in
            guard go, !started else { return }
            state.debugStartEngineTransition = false
            frozen = livePlan
            fromID = bottle?.settings.engineID
            started = true
            state.startEngineTransition(transition)
        }
    }

    private var targetName: String { target.map(GamePageCopy.shortEngineName) ?? transition.targetID }

    /// Up to four names, then how many more, so a big library does not turn into a wall of text.
    private var programList: String {
        let shown = programs.prefix(4).joined(separator: ", ")
        let rest = programs.count - min(programs.count, 4)
        return rest > 0 ? String(format: L("%@ and %d more"), shown, rest) : shown
    }

    @ViewBuilder private func section(_ title: String, _ body: String) -> some View {
        VStack(alignment: .leading, spacing: 3) {
            Text(title).font(.callout.weight(.medium))
            Text(body).font(.callout).foregroundStyle(.secondary).fixedSize(horizontal: false, vertical: true)
        }
    }

    private func label(_ step: EngineSwitchPlan.Step) -> String {
        switch step {
        case .download:
            let size = target.map(GamePageCopy.downloadSize) ?? ""
            return size.isEmpty ? L("Download the engine") : String(format: L("Download the engine, about %@"), size)
        case .stopPrograms: return L("Stop what runs in this environment and switch")
        case .windowsSetup: return L("Run the Windows setup again, a minute or two")
        case .done: return L("Ready to play")
        }
    }

    @ViewBuilder private func stepRow(_ step: EngineSwitchPlan.Step) -> some View {
        let steps = plan.steps
        let currentIndex = state.engineSwitchStep.flatMap { steps.firstIndex(of: $0) }
        let index = steps.firstIndex(of: step) ?? 0
        let finished = state.engineSwitchSucceeded == true
        let isDone = started && (finished || (currentIndex.map { index < $0 } ?? false))
        let isCurrent = started && !finished && currentIndex == index && state.engineSwitchSucceeded == nil
        HStack(spacing: 10) {
            Group {
                if isDone {
                    Image(systemName: "checkmark.circle.fill").foregroundStyle(HB.good)
                } else if isCurrent {
                    ProgressView().controlSize(.small)
                } else {
                    Image(systemName: "circle").foregroundStyle(.tertiary)
                }
            }
            .frame(width: 18)
            Text(label(step))
                .font(.callout)
                .foregroundStyle(isCurrent ? .primary : (isDone ? .secondary : .secondary))
            if isCurrent, step == .download, let p = state.busyProgress, let total = p.total, total > 0 {
                Spacer()
                Text(verbatim: "\(Int(Double(p.received) / Double(total) * 100)) %")
                    .font(.caption.monospacedDigit()).foregroundStyle(.secondary)
            }
        }
    }
}

```

### Core Architecture Module: `Sources/HighballKit/EngineAsk.swift`
```
import Foundation

// MARK: - An engine a recipe needs (#60)

extension GamePageCopy {
    /// "Wine 11.0 (CrossOver 26.3 tree, …) + DXMT …" → "Wine 11.0".
    public static func shortEngineName(_ m: EngineManifest) -> String {
        String(m.displayName.prefix { $0 != "(" && $0 != "+" }).trimmingCharacters(in: .whitespaces)
    }

    /// The engine an ask names for an environment on `current`: its short name ("Wine 11.0"), with its revision
    /// ("Wine 11.0 r36") when the environment's engine is another revision of the same line. Without it a player on r34,
    /// r35 or r37 was told Drunken Goddess Reflux needs the Wine 11.0 engine, the one they run (2026-12-25). Another
    /// line with the same short name gets its full display name, so the native arm64 line's KosmicKrisp revisions do not
    /// read as revisions of the player's own line.
    public static func engineName(_ m: EngineManifest, besides current: EngineManifest?) -> String {
        let short = shortEngineName(m)
        guard let current, current.id != m.id, shortEngineName(current) == short else { return short }
        guard let line = EngineManifest.line(of: m.id), line == EngineManifest.line(of: current.id) else { return m.displayName }
        return "\(short) \(revisionName(m))"
    }

    /// What the display name of the engine an ask names adds after its revision ("D3DMetal 4.0 beta 3" in "Wine 11.0
    /// (CrossOver 26.3) r36, D3DMetal 4.0 beta 3"), when the environment's engine is another revision of the same line
    /// and its own display name does not carry it: r35 and r37 have D3DMetal 3, so it is what they lack. Nil otherwise,
    /// as on r34, which has it too.
    public static func engineDifference(_ m: EngineManifest, besides current: EngineManifest?) -> String? {
        guard let current, current.id != m.id, let line = EngineManifest.line(of: m.id), line == EngineManifest.line(of: current.id),
              let range = m.displayName.range(of: " \(revisionName(m)), ") else { return nil }
        let extra = m.displayName[range.upperBound...].trimmingCharacters(in: .whitespaces)
        guard !extra.isEmpty, !current.displayName.contains(extra) else { return nil }
        return extra
    }

    /// One sentence on what the engine an ask names has and the environment's does not (engineDifference), empty otherwise.
    static func differenceNote(_ m: EngineManifest, besides current: EngineManifest?) -> String {
        guard let current, let extra = engineDifference(m, besides: current) else { return "" }
        return " " + String(format: L10n.translate("Unlike this environment's %@, %@ comes with %@."), revisionName(current), revisionName(m), extra)
    }

    /// The engine ask's title, naming the engine its message names (engineName): the one an environment that already
    /// fits is on (`existing`), else the one the ask sets up.
    public static func engineAskTitle(recipe: Recipe, manifest: EngineManifest, current: EngineManifest?,
                                      existing: EngineManifest? = nil) -> String {
        String(format: L10n.translate("%@ needs the %@ engine"), recipe.title, engineName(existing ?? manifest, besides: current))
    }

    /// True when the recipe records a run (lastVerified) that matches the engine an ask names as `name`. The asks say
    /// "verified on" only then, and "set up for" otherwise: Drunken Goddess Reflux's recipe was written before anyone ran
    /// the game on r36 (2026-12-25). A name with a revision in it holds only for a run on that very manifest, since the
    /// offer is the newest revision that carries the pin (Recipe.engineToOffer), not the one the game ran on: Forza
    /// Horizon 6 was verified on r18 and an environment on r35 is offered r36. The engine of a run is the first word of
    /// its engine field ("x64-crossover26.3-r18 (Wine 11 with patches ...)"). A short name ("Wine 11.0") counts any run.
    static func isVerified(_ recipe: Recipe, on m: EngineManifest, named name: String) -> Bool {
        guard let run = recipe.lastVerified else { return false }
        return name == shortEngineName(m) || run.engine.split(separator: " ").first.map(String.init) == m.id
    }

    public static func downloadSize(_ m: EngineManifest) -> String {
        ByteCountFormatter.string(fromByteCount: Int64(m.downloadBytes), countStyle: .file)
    }

    /// The fix names an engine this build does not ship: the database moved ahead of the app.
    public static func updateAsk(recipe: Recipe, engineID: String, canPlay: Bool) -> String {
        let play = canPlay ? " " + L10n.translate("You can also play without the fix, as before.") : ""
        return String(format: L10n.translate("%@'s fix runs on the %@ engine, and this version of Highball does not ship it yet. Check for Updates gets the version that does.%@"),
                      recipe.title, engineID, play)
    }

    /// `others` is how many other programs the environment has installed (Steam games and added
    /// programs): moving the environment moves them all onto the engine, which a player found out
    /// the hard way when an old revision could not show Steam's window (highball#262).
    /// `existing` names an environment already on that engine and whether the game is installed
    /// in it; the ask then offers it first (highball-db#318).
    /// `canMove` is false when the environment's engine is of another architecture than the
    /// recipe's (EngineStore.sameArch): only a new environment is offered then.
    /// `carriesGame` is true when the game installed in this environment can come along to a new one as an APFS
    /// clone (SteamGameCarryOver): no second download, no extra disk. `memoryMB` is this Mac's memory, checked
    /// against the recipe's minMemoryGB. `current` is the manifest of the environment's engine, which names the
    /// engine's revision and what it adds when both share a line (engineName, engineDifference). `existingEngine` is
    /// the manifest of the engine `existing` is on, any that satisfies the pin and not always the one offered, so its
    /// sentence names that engine.
    public static func engineAsk(recipe: Recipe, manifest: EngineManifest, installed: Bool, others: Int,
                          existing: (name: String, holdsGame: Bool)? = nil, canMove: Bool = true,
                          carriesGame: Bool = false, memoryMB: Int = Machine.memoryMB, current: EngineManifest? = nil,
                          existingEngine: EngineManifest? = nil) -> String {
        let name = engineName(manifest, besides: current)
        guard let existing else {
            guard canMove else {
                return engineAskOtherArch(recipe: recipe, manifest: manifest, name: name, installed: installed, carriesGame: carriesGame)
                    + memoryNote(recipe: recipe, memoryMB: memoryMB)
            }
            return engineAskBody(recipe: recipe, manifest: manifest, name: name, installed: installed, others: others, carriesGame: carriesGame)
                + differenceNote(manifest, besides: current) + memoryNote(recipe: recipe, memoryMB: memoryMB)
        }
        // Without the manifest of the fitting environment's engine, its short name, as before: never a revision it may not be on.
        let fitName = existingEngine.map { engineName($0, besides: current) } ?? shortEngineName(manifest)
        return (existing.holdsGame
            ? String(format: L10n.translate("'%@' is already on the %@ engine and has the game installed, so it plays there. This environment stays as it is."), existing.name, fitName)
            : carriesGame
            ? String(format: L10n.translate("'%@' is already on the %@ engine. Using it brings the game installed here along, without a new download or extra disk space, adds what it needs, and this environment stays as it is."), existing.name, fitName)
            : String(format: L10n.translate("'%@' is already on the %@ engine. Using it installs the game there, with what it needs, and this environment stays as it is."), existing.name, fitName))
            + memoryNote(recipe: recipe, memoryMB: memoryMB)
    }

    private static func engineAskOtherArch(recipe: Recipe, manifest: EngineManifest, name: String, installed: Bool,
                                           carriesGame: Bool) -> String {
        let download = installed ? "" : String(format: L10n.translate(", after a download of about %@"), downloadSize(manifest))
        let text: String
        switch (carriesGame, manifest.isNativeARM64, isVerified(recipe, on: manifest, named: name)) {
        case (true, true, true):
            text = L10n.translate("%@ is verified on the %@ engine, which runs natively on Apple silicon. This environment's engine runs through Rosetta, so the environment cannot move to it. A new environment gets a Steam of its own%@, and the game installed here comes along without a new download or extra disk space. This environment stays as it is.")
        case (true, false, true):
            text = L10n.translate("%@ is verified on the %@ engine, which runs through Rosetta. This environment's engine runs natively on Apple silicon, so the environment cannot move to it. A new environment gets a Steam of its own%@, and the game installed here comes along without a new download or extra disk space. This environment stays as it is.")
        case (true, true, false):
            text = L10n.translate("%@ is set up for the %@ engine, which runs natively on Apple silicon. This environment's engine runs through Rosetta, so the environment cannot move to it. A new environment gets a Steam of its own%@, and the game installed here comes along without a new download or extra disk space. This environment stays as it is.")
        case (true, false, false):
            text = L10n.translate("%@ is set up for the %@ engine, which runs through Rosetta. This environment's engine runs natively on Apple silicon, so the environment cannot move to it. A n
```

### Core Architecture Module: `Sources/HighballKit/EngineChannels.swift`
```
import Foundation

/// Which bundled engine manifests an install may see. Manifests ship inside the app, so an engine
/// line that is still being proven (the native arm64 line, first for Microsoft Flight Simulator 2024)
/// ships with a `channel`: "preview" shows it only where the preview key is set, "beta" also to
/// installs that get beta builds, and no channel shows it to everyone. Opening a line to players is
/// then a data change. An unknown channel stays hidden, so a typo cannot hand an engine to everyone.
public enum EngineChannels {
    public static let preview = "preview"
    public static let beta = "beta"
    /// The UserDefaults key that shows preview engines. No UI on purpose:
    /// `defaults write app.highball.Highball previewEngines -bool true`.
    public static let previewDefaultsKey = "previewEngines"
    /// Preview engines a player took from Play for a game whose recipe asks for one (the ask's "Use the
    /// preview engine"), by engine id: seen from then on as with the preview key, for those engines only.
    public static let optInDefaultsKey = "previewEngineOptIns"

    public static func visible(channel: String?, beta: Bool, preview: Bool) -> Bool {
        switch channel {
        case nil: return true
        case Self.beta?: return beta || preview
        default: return preview
        }
    }

    /// The same rule for one engine, counting the player's opt-ins: a preview engine they took for a game, and the
    /// later revisions of its line. A player who took r4 for Forza Horizon 6 never saw r5, which carried the sound fix
    /// the game needed: the environment's Engine picker listed r4 alone and so stayed hidden (highball#672).
    public static func visible(_ manifest: EngineManifest, beta: Bool, preview: Bool, optedIn: Set<String>) -> Bool {
        visible(channel: manifest.channel, beta: beta, preview: preview)
            || (manifest.channel == Self.preview && optedIn.contains { EngineManifest.isAtOrAfter(current: manifest.id, wanted: $0) })
    }

    /// Whether a recipe's engine pin names a bundled engine this install may not see. Such a recipe
    /// is not offered at all: without this, Play would find the pin missing from the visible engines
    /// and tell the player to update Highball, though no update would show it either. A pin no
    /// bundled manifest carries is not hidden; that case keeps its own "update Highball" answer.
    public static func hidesPin(_ pin: String?, bundled: [EngineManifest], beta: Bool, preview: Bool,
                                optedIn: Set<String> = []) -> Bool {
        guard let pin, let manifest = bundled.first(where: { $0.id == pin }) else { return false }
        return !visible(manifest, beta: beta, preview: preview, optedIn: optedIn)
    }

    /// The preview engine a recipe pins while this install does not see it: Play offers it instead of
    /// launching the game as if the recipe did not exist, which for Microsoft Flight Simulator 2024 meant
    /// a Rosetta engine the game cannot start on (2026-10-18). nil for a visible pin, a pin on another
    /// hidden channel (beta lines reach players through beta builds) or a pin no bundled manifest carries.
    public static func previewToOffer(pin: String?, bundled: [EngineManifest], beta: Bool, preview: Bool,
                                      optedIn: Set<String>) -> EngineManifest? {
        guard let pin, let manifest = bundled.first(where: { $0.id == pin }), manifest.channel == Self.preview,
              !visible(manifest, beta: beta, preview: preview, optedIn: optedIn) else { return nil }
        return manifest
    }

    /// Whether an environment on `current` already runs the preview line `offer` belongs to: an earlier revision the
    /// player took for the game. Play then counts the later revision as theirs too and offers the move
    /// (Recipe.previewRevisionToOffer) instead of asking whether to use a preview engine they already use. The line
    /// decides, with the bundled offer's channel saying it is in preview, whatever the installed copy of the current
    /// engine's manifest carries.
    public static func runsLine(current: EngineManifest, of offer: EngineManifest) -> Bool {
        guard offer.channel == Self.preview, let line = EngineManifest.line(of: current.id) else { return false }
        return line == EngineManifest.line(of: offer.id)
    }
}

```

### Core Architecture Module: `Sources/HighballKit/EngineChoice.swift`
```
import Foundation

/// Presentation data shared by creation and switching. Installed engines keep their own
/// manifest metadata; a bundled manifest describes a download only when it is not installed.
public struct EngineChoice: Identifiable, Equatable, Sendable {
    public let id: String
    public let displayName: String
    public let arch: String?
    public let requiresRosetta: Bool
    public let installed: Bool
    public let custom: Bool
    public let channel: String?
    public let minMacOS: String?
    public let downloadBytes: Int
    public let supported: Bool
    public let requiresNewEnvironment: Bool
    public let missing: Bool
    public var selectable: Bool { arch != nil && supported }
}

extension EngineStore {
    /// `known` is already channel-filtered by the caller. Unlike the old creation picker,
    /// both architectures and every installed custom engine are represented. Current and
    /// draft choices survive revision filtering, including a missing current engine.
    public static func engineChoices(installed: [InstalledEngine], known: [EngineManifest], bundledIDs: Set<String>? = nil,
                                     currentID: String? = nil, selectedID: String? = nil,
                                     allRevisions: Bool = false, macOS: String = EngineManifest.currentMacOS) -> [EngineChoice] {
        let manifests = installed.map(\.manifest) + known
        // Include installed builds outside this app's shipped catalog, such as CLI-installed engines.
        let catalogIDs = bundledIDs ?? Set(known.map(\.id))
        let customIDs = Set(installed.map(\.id)).subtracting(catalogIDs)
        let currentArch = manifests.first { $0.id == currentID }?.arch
        var rows = offeredEngines(installed: installed, known: known, macOS: macOS, allRevisions: allRevisions)
        for id in [currentID, selectedID].compactMap({ $0 }) where !rows.contains(where: { $0.id == id }) {
            // Pin an older visible manifest, but never add a hidden download by ID alone.
            if let m = manifests.first(where: { $0.id == id }) {
                rows.append(OfferedEngine(id: id, installed: false, displayName: m.displayName))
            } else {
                rows.append(OfferedEngine(id: id, installed: false, missing: true))
            }
        }
        let firstID = selectedID ?? currentID
        var seen = Set<String>()
        rows = rows.filter { seen.insert($0.id).inserted }
        rows.sort {
            if ($0.id == firstID) != ($1.id == firstID) { return $0.id == firstID }
            if ($0.id == currentID) != ($1.id == currentID) { return $0.id == currentID }
            if $0.installed != $1.installed { return $0.installed }
            return $0.id.compare($1.id, options: .numeric) == .orderedDescending
        }
        return rows.map { row in
            let m = manifests.first { $0.id == row.id }
            return EngineChoice(id: row.id, displayName: m?.displayName ?? row.id,
                                arch: m?.arch, requiresRosetta: m?.requiresRosetta ?? false,
                                installed: row.installed, custom: customIDs.contains(row.id),
                                channel: m?.channel, minMacOS: m?.minMacOS, downloadBytes: m?.downloadBytes ?? 0,
                                supported: m?.runs(onMacOS: macOS) ?? false,
                                requiresNewEnvironment: m.map { !sameArch(current: currentArch, target: $0.arch) } ?? false,
                                missing: row.missing || (row.id == currentID && !row.installed))
        }
    }
}

```

### Core Architecture Module: `Sources/HighballKit/EngineIntegrity.swift`
```
import Foundation

/// Files that left the engine folder after it was installed.
///
/// Wine prints `err:module:import_dll Library shcore.dll (which is needed by ...) not found`
/// for two unrelated reasons. A program can ask for a DLL it was supposed to ship itself —
/// Steam's `gldriverquery.exe` asks for SDL2.dll on every launch and nothing is wrong — or Wine
/// can fail to find one of its own builtins, which every build of it ships, and that means files
/// are gone from the installed engine. An antivirus quarantine is what that looks like from the
/// inside: highball#151 and #153 both arrived as `exit=53` with five of Wine's own DLLs not
/// found, and both took a round of questions before anyone could say so. The app said
/// "SteamSetup.exe didn't finish. Highball can try again with a fresh copy", which is advice
/// that can never work, because the download was never the problem.
///
/// A name counts only when it is one of Wine's own DLLs AND it really is absent from this
/// engine's lib folders, so a game's missing SDL2.dll stays what it is: the game's business.
public enum EngineIntegrity {
    /// Wine's own DLLs. Every build ships all of these, and nothing installed into a bottle
    /// replaces the copy in the engine's lib folders. Deliberately short: a name here that an
    /// engine legitimately lacks would turn an ordinary failure into a false "engine damaged".
    public static let builtins: Set<String> = [
        "ntdll.dll", "kernel32.dll", "kernelbase.dll", "user32.dll", "gdi32.dll", "advapi32.dll",
        "ole32.dll", "oleaut32.dll", "combase.dll", "shell32.dll", "shlwapi.dll", "shcore.dll",
        "rpcrt4.dll", "msvcrt.dll", "ws2_32.dll", "setupapi.dll", "version.dll", "imm32.dll",
        "comctl32.dll", "comdlg32.dll", "winmm.dll", "win32u.dll", "sechost.dll", "crypt32.dll",
    ]

    /// Where an engine keeps its builtins, 64-bit half first. The 64-bit directory follows the
    /// engine's architecture (`aarch64-windows` on the arm64 line).
    public static func libraryDirectories(engineRoot: URL, arch: String = "x86_64") -> [URL] {
        ["engine/lib/wine/\(EngineManifest.pe64LibDir(arch: arch))", "engine/lib/wine/\(EngineManifest.pe32LibDir)"]
            .map { engineRoot.appending(path: $0, directoryHint: .isDirectory) }
    }

    /// The DLL names in Wine's `Library <name> ... not found` lines, lowercased, in the order
    /// they appeared and without repeats. Pure, so the parsing is tested without a Wine run.
    public static func librariesNotFound(in output: String) -> [String] {
        var seen = Set<String>(), names: [String] = []
        for line in output.split(separator: "\n") where line.contains("import_dll") && line.contains("not found") {
            guard let range = line.range(of: "Library [A-Za-z0-9_.+-]+", options: .regularExpression) else { continue }
            let name = line[range].dropFirst("Library ".count).lowercased()
            guard !name.isEmpty, seen.insert(String(name)).inserted else { continue }
            names.append(String(name))
        }
        return names
    }

    /// Of the DLLs Wine could not find, its own that are absent from this engine on disk.
    /// Empty when the engine is intact, which is the normal answer. Every engine ships each of
    /// `builtins` in both halves (all 31 on the M4, x86-64 and arm64, 2026-10-25), and a 32-bit
    /// program only ever loads the 32-bit copy, so a name missing from either half counts:
    /// SteamSetup.exe died on missing 32-bit shcore.dll and combase.dll while the 64-bit copies
    /// made the engine look whole, and the app offered a fresh installer again (highball#494).
    public static func gone(fromEngineAt root: URL, notFound: [String], arch: String = "x86_64") -> [String] {
        let dirs = libraryDirectories(engineRoot: root, arch: arch)
        return notFound.filter { name in
            builtins.contains(name) && !dirs.allSatisfy { FileManager.default.fileExists(atPath: $0.appending(path: name).path) }
        }
    }

    /// "shcore.dll, shlwapi.dll and three others", for a sentence.
    public static func list(_ files: [String]) -> String {
        switch files.count {
        case 0: return "Files"
        case 1: return files[0]
        case 2: return "\(files[0]) and \(files[1])"
        default: return "\(files[0]), \(files[1]) and \(files.count - 2) more"
        }
    }
}

```

### Core Architecture Module: `Sources/HighballKit/EngineManifestValidation.swift`
```
import Foundation

extension EngineManifest {
    /// Checks the v0 installation contract without reading archives or changing disk state.
    /// Unknown JSON fields remain compatible; descriptive metadata is not a file inventory.
    /// Callers that only read installed manifests may decode without validating them again.
    public func validate() throws {
        guard Self.isManifestName(id) else {
            throw HighballError.failed("The engine ID must start with a letter or number and contain only letters, numbers, periods, underscores or hyphens.")
        }
        guard !displayName.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty else {
            throw HighballError.failed("The engine displayName must not be blank.")
        }
        guard arch == "x86_64" || arch == "arm64" else {
            throw HighballError.failed("This engine architecture is not supported. Use x86_64 or arm64.")
        }
        guard minMacOS.range(of: #"\A[0-9]+(?:\.[0-9]+){0,2}\z"#, options: .regularExpression) != nil,
              minMacOS.split(separator: ".").allSatisfy({ Int($0) != nil }) else {
            throw HighballError.failed("The engine minMacOS must be a numeric version, such as 14, 14.0 or 14.0.1.")
        }
        guard let wine = components["wine"] else {
            throw HighballError.failed("This manifest does not describe a complete engine. It must include a Wine component.")
        }
        guard wine.kind == "engine", !wine.isOptional, wine.extract?.into == "engine" else {
            throw HighballError.failed("The Wine component must have kind 'engine', be required, and extract into 'engine'.")
        }
        let kinds: Set<String> = ["engine", "frameworks", "runtime", "renderer", "patch", "tool"]
        for name in components.keys.sorted() {
            let component = components[name]!
            guard Self.isManifestName(name) else {
                throw HighballError.failed("The manifest contains an invalid component name.")
            }
            guard kinds.contains(component.kind) else {
                throw HighballError.failed("Component '\(name)' has an unsupported kind '\(component.kind)'.")
            }
            guard Self.isComponentURL(component.url) else {
                throw HighballError.failed("Component '\(name)' must use an HTTP or HTTPS URL with a host, or an absolute local file URL.")
            }
            guard component.sha256.range(of: #"\A[0-9A-Fa-f]{64}\z"#, options: .regularExpression) != nil else {
                throw HighballError.failed("Component '\(name)' must have a 64-character hexadecimal SHA-256 checksum.")
            }
            guard component.size.map({ $0 >= 0 }) ?? true else {
                throw HighballError.failed("Component '\(name)' size must not be negative.")
            }
            if let extract = component.extract {
                let paths = [extract.into, extract.subpath, extract.strip].compactMap { $0 }
                guard paths.allSatisfy(Self.isManifestPath) else {
                    throw HighballError.failed("Component extraction paths must be relative and stay inside the engine folder.")
                }
            }
        }
    }

    private static func isManifestName(_ name: String) -> Bool {
        name.range(of: #"\A[A-Za-z0-9][A-Za-z0-9._-]*\z"#, options: .regularExpression) != nil
    }

    private static func isManifestPath(_ path: String) -> Bool {
        !path.isEmpty && !path.hasPrefix("/") && !path.contains("\\")
            && !path.utf8.contains(0) && !path.split(separator: "/").contains("..")
    }

    private static func isComponentURL(_ url: URL) -> Bool {
        if url.isFileURL {
            return url.path.hasPrefix("/") && [nil, "", "localhost"].contains(url.host?.lowercased())
        }
        return ["http", "https"].contains(url.scheme?.lowercased() ?? "") && !(url.host ?? "").isEmpty
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #964** (2026-12-24): **Sea of Starts maximum resolution on MacOS below the ideal**
  *Symptoms*: ### What happened  # Description  I tried to run Sea of Stars via Epic Games (they gifted it for free on 2026/12/24) and the resolution is terrible :( I have loved using Highball, though. Very simple to install games and play it!  ### Chip and macOS  Apple M3, macOS 26.6.2  ### Highball version  0.10.31  ### Log  ~/Library/Application Support/Highball/logs/2026-12-24T204403Z-Games-SeaOfStars.exe.log: # gin x64-sikarugir10.0_6-r30 bottle=Games renderer=dxmt # wine ~/Library/Application Support/Highball/bottles/Games/drive_c/Games/SeaofStarsSunsetEdition/SeaOfStars.exe -AUTH_LOGIN=unused -AUTH_PASSWORD=[redacted] -AUTH_TYPE=exchangecode -epicapp=fbaa73b780e84f7d81f6d1bfff910b0c -epicenv=Prod -EpicPortal -epicusername=[redacted] -epicus… ( 129 chars) # sync=msync winver=win10 dpi=96 dxvkAsync=false frameGen=off # audio out=44100 Hz (most games mix at 48000 Hz) # WINEDLLPATH_PREPEND=~/Library/Application Support/Highball/engines/x64-sikarugir10.0_6-r30/renderers/dxmt/wine:~/Library/Application Support/Highball/engines/x64-sikarugir10.0_6-r30/frameworks/renderer/d9vk/wine # WINEDLLOVERRIDES=winemenubuilder.exe=d # CX_FWD_COMPAT_GL_CTX=1 # DXVK_CONFIG_FILE=C:\highball\dxvk.conf # DXVK_LOG_PATH=C:\highball\logs # DXMT_LOG_PATH=C:\highball\logs # MVK_CONFIG_LOG_LEVEL=2 #   dxvk.enableAsync = False # note: restarted the environment before the launch so its Windows services get this stack: it runs with a different renderer than dxmt … 2 lines … 002c:err:wineboot:process_run_key Error r

- **Issue #962** (2026-12-25): **Fall Guys FAILED**
  *Symptoms*: ### What happened  Failed to upload the anti cheat   ### Chip and macOS  Apple M5, macOS 27.3.1  ### Highball version  0.10.31  ### Log  ~/Library/Application Support/Highball/logs/2026-12-24T201915Z-Games-steam.exe.log: # gin x64-sikarugir10.0_6-r30 bottle=Games renderer=dxmt # wine ~/Library/Application Support/Highball/bottles/Games/drive_c/Program Files (x86)/Steam/steam.exe # sync=none (bottle asks msync) winver=win10 dpi=96 dxvkAsync=false frameGen=off # audio out=48000 Hz # WINEDLLPATH_PREPEND=~/Library/Application Support/Highball/engines/x64-sikarugir10.0_6-r30/renderers/dxmt/wine:~/Library/Application Support/Highball/engines/x64-sikarugir10.0_6-r30/frameworks/renderer/d9vk/wine # WINEDLLOVERRIDES=winemenubuilder.exe=d # CX_FWD_COMPAT_GL_CTX=1 # DXVK_CONFIG_FILE=C:\highball\dxvk.conf # DXVK_LOG_PATH=C:\highball\logs # DXMT_LOG_PATH=C:\highball\logs # MVK_CONFIG_LOG_LEVEL=2 #   dxvk.enableAsync = False … 19 lines … 0024:err:environ:init_peb starting L"C:\\Program Files (x86)\\Steam\\steam.exe" in experimental wow64 mode … 7 lines … 01f4:err:environ:init_peb starting L"C:\\Program Files (x86)\\Common Files\\Steam\\steamservice.exe" in experimental wow64 mode  (x3) … 1 lines … 028c:err:environ:init_peb starting L"C:\\Program Files (x86)\\Common Files\\Steam\\SteamServiceTmp.exe" in experimental wow64 mode 01ec:err:service:process_send_start_message service L"Steam Client Service" failed to start … 2 lines … # the line above repeated 1 more times … 13 lines … 0190:err:o
  **Post-Mortem & Fix Analysis**:
  > Thanks for the report. Fall Guys uses EasyAntiCheat, which runs on Linux through a Linux version of it that Proton loads beside the game. That's why the game runs on Linux, Steam Deck included. There is no Mac version of that part, and Wine on a Mac can't load a Linux library, so the anticheat stops before the game starts whatever the engine or graphics mode. Only Epic can change that. I've marked Fall Guys as blocked by EasyAntiCheat in the database so the next person sees it before downloading. Closing since there's nothing we can fix on our side, comment here if that changes.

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

### Incident Patch 1: `1c12b238` (2026-12-25)
**Commit Message**: Wine 11 engines r36 and r37 take the Wine from highball-engine main 0ec3491 with patches 0055 to 0058 and a MoltenVK with idtech-features. Neither revision has shipped (v0.10.32 carries r34 and r35 only, and the app reads engine manifests from its bundle), so they change in place as on the morning of 2026-12-25. The Wine (build-engine run 51853265097, engine-wine-11.0-20261225T230017Z-main-0055-0058, sha256 ac3212fd, 335,795,010 bytes) adds four patches to the build they had: 0055 lets an msync WaitAll on an abandoned mutex return instead of spinning, 0056 is upstream Wine a55cddce98 (Paul Gofman), RtlVirtualUnwind2 with NULL outputs, one of the changes a player needed for Forza Horizon 4 (highball#268), 0057 runs a rotate or shift with an F2 or F3 prefix under Rosetta as x86 does (Men of War, highball-db#1480), and 0058 lets HB_VK_VENDOR_ID, HB_VK_DEVICE_ID and HB_VK_DRIVER_VERSION change the GPU identity Vulkan reports for an Apple GPU (DOOM Eternal, highball#666), nothing without them. The MoltenVK (build-moltenvk run 51853196073, sha256 07e2d3be, 1,736,932 bytes) is r34's and r35's with idtech-features from #985, nothing unless HB_MVK_IDTECH_FEATURES=1. Its dylib is byte for by

**File**: `Tests/HighballKitTests/BundledEngineTests.swift` (modified, +27/-15)
```diff
@@ -315,24 +315,35 @@ final class BundledEngineTests: XCTestCase {
         XCTAssertFalse(EngineManifest.satisfies(current: r35, wanted: try one("x64-crossover26.3-r18")), "r35 lacks D3DMetal 4")
     }
 
-    /// r36 and r37 are r34 and r35 with one rebuilt Wine and the newer x87 helper. The Wine adds patches 0032 to 0035,
-    /// 0037 and 0043 to 0047: 0044 (AES-ECB decryption divided by zero, Astroneer, highball#912), 0045
-    /// (HB_MF_SYSMEM_VIDEO=1, Drunken Goddess Reflux, highball#903), 0046 (a TCP socket's port read again under a content
-    /// filter, highball#953) and 0047 (no wineserver assert when TCP sockets change state during a table read). The helper
-    /// is athei's x87sidecar at 052944f with x87sidecar patch 0003, which Age of Empires IV's 0032 and 0043 need. Nothing
-    /// else differs, not even the Steam browser defaults or the Direct3D 9 rule, so only those two download.
-    func testR36AndR37AreR34AndR35WithTheNewWineAndX87Helper() throws {
+    /// r36 and r37 are r34 and r35 with one rebuilt Wine, the newer x87 helper and one more MoltenVK patch. The Wine adds
+    /// patches 0032 to 0035, 0037, 0043 to 0047 and 0055 to 0058: 0044 (AES-ECB decryption divided by zero, Astroneer,
+    /// highball#912), 0045 (HB_MF_SYSMEM_VIDEO=1, Drunken Goddess Reflux, highball#903), 0046 (a TCP socket's port read
+    /// again under a content filter, highball#953), 0047 (no wineserver assert when TCP sockets change state during a
+    /// table read), 0055 (an msync WaitAll on an abandoned mutex returns), 0056 (upstream RtlVirtualUnwind2 with NULL
+    /// outputs, highball#268), 0057 (F2 and F3 on a rotate or shift under Rosetta, highball-db#1480) and 0058
+    /// (HB_VK_VENDOR_ID and its companions, highball#666). The helper is athei's x87sidecar at 052944f with x87sidecar
+    /// patch 0003, which Age of Empires IV's 0032 and 0043 need. The MoltenVK adds idtech-features (HB_MVK_IDTECH_FEATURES=1,
+    /// highball#985) to r34's and r35's patches. Nothing else differs, not even the Steam browser defaults or the
+    /// Direct3D 9 rule, so only those three download.
+    func testR36AndR37AreR34AndR35WithTheNewWineX87HelperAndMoltenVK() throws {
         let all = try manifests()
         func one(_ id: String) throws -> EngineManifest { try XCTUnwrap(all.first { $0.id == id }, "\(id) missing") }
         let encoder = JSONEncoder(); encoder.outputFormatting = [.sortedKeys]
         for (old, new) in [("x64-crossover26.3-r34", "x64-crossover26.3-r36"), ("x64-crossover26.3-r35", "x64-crossover26.3-r37")] {
             let o = try one(old), n = try one(new)
             let wine = try XCTUnwrap(n.components["wine"])
             XCTAssertNotEqual(wine.sha256, o.components["wine"]?.sha256, "\(new) carries the rebuilt Wine")
-            XCTAssertEqual(wine.sha256, "5b164caf057aa6900e95c5ed82c4c2723c432fdcd465a237e53ed41e20834db9")
-            XCTAssertEqual(wine.size, 335_793_431)
+            XCTAssertEqual(wine.sha256, "ac3212fd95b20b1460c3e9a73c5f3a49ad8a761744733840f9f47f7088837e43")
+            XCTAssertEqual(wine.size, 335_795_010)
             XCTAssertEqual(wine.url.absoluteString,
-                           "https://github.com/gauthierpiarrette/highball-engine/releases/download/engine-wine-11.0-20261225T104927Z-main-0043-0046-0047/engine-wine-11.0-20261225T104927Z-main-0043-0046-0047.tar.gz")
+                           "https://github.com/gauthierpiarrette/highball-engine/releases/download/engine-wine-11.0-20261225T230017Z-main-0055-0058/engine-wine-11.0-20261225T230017Z-main-0055-0058.tar.gz")
+            let mvk = try XCTUnwrap(n.components["moltenvk"])
+            XCTAssertNotEqual(mvk.sha256, o.components["moltenvk"]?.sha256, "\(new) carries the MoltenVK with idtech-features")
+            XCTAssertEqual(mvk.sha256, "07e2d3be1cb13697eb88801b7db007b37f878d9c2bf723d982bddcc9dd690cc9")
+            XCTAssertEqual(mvk.size, 1_736_932)
+            XCTAssertEqual(mvk.url.absoluteString,
+                           "https://github.com/gauthierpiarrette/highball/releases/download/engine-components/moltenvk-1.4.2-shadow-import-1-linear-fallback-1-shadow-readback-1-device-memory-cap-1-cache-drawid-present-1-lenient-interfaces-1-idtech-features-1-x86_64.tar.gz")
+            XCTAssertEqual(mvk.version, (o.components["moltenvk"]?.version ?? "") + "+idtech-features-1", "the base's patches plus one")
             let x87 = try XCTUnwrap(n.components["x87sidecar"])
             XCTAssertEqual(x87.sha256, "14fcf1baa0f8b74dc816cc74c3412250cf9c87d9381c3920a54a93d761020588", "\(new) carries the 052944f helper with patch 0003")
             XCTAssertEqual(x87.size, 195_040)
@@ -341,25 +352,26 @@ final class BundledEngineTests: XCTestCase {
             XCTAssertEqual(n.displayName, o.displayName.replacingOccurrences(of: String(old.suffix(3)), with: String(new.suffix(3))))
             XCTAssertEqual(n.notes?.dropFirst().map { $0 }, o.notes, "\(new)'s notes are \(old)'s under one new 
```

**File**: `spike/engines/x64-crossover26.3-r36.json` (modified, +11/-11)
```diff
@@ -46,12 +46,12 @@
       },
       "kind": "runtime",
       "license": "Apache-2.0",
-      "note": "MoltenVK 1.4.2 rebuilt with three Highball patches (spike/patches/moltenvk-shadow-import.patch, moltenvk-linear-fallback.patch and moltenvk-shadow-readback.patch, Scripts/build-moltenvk.sh). Shadow import is off unless a launch sets MVK_SHADOW_IMPORT=1 (32-bit native-Vulkan games such as The Sims Legacy Collection). Linear fallback is always on: a linear-tiled image that Metal cannot back with linear memory (3D, mipmapped or array images) is created with optimal tiling instead of failing vkCreateImage, which is what takes Red Dead Redemption 2 from an exit at 98 per cent to the main menu and the story. Shadow readback (highball#283) copies what the GPU writes into shadowed memory back to the game's pages when a submission completes, so a 32-bit game's readbacks under MVK_SHADOW_IMPORT=1 stop being stale (The Sims' thumbnails); without the variable it does nothing. Since r30 and r31 also: device-memory-cap (HB_MVK_DEVICE_MEMORY_PERCENT caps the heap and its budget, highball#398) and two changes from DiAvisoo's MoltenVK-Detroit (cache-drawid-present, lenient-interfaces, highball#125), CI build run 41367170976.",
+      "note": "MoltenVK 1.4.2 rebuilt with three Highball patches (spike/patches/moltenvk-shadow-import.patch, moltenvk-linear-fallback.patch and moltenvk-shadow-readback.patch, Scripts/build-moltenvk.sh). Shadow import is off unless a launch sets MVK_SHADOW_IMPORT=1 (32-bit native-Vulkan games such as The Sims Legacy Collection). Linear fallback is always on: a linear-tiled image that Metal cannot back with linear memory (3D, mipmapped or array images) is created with optimal tiling instead of failing vkCreateImage, which is what takes Red Dead Redemption 2 from an exit at 98 per cent to the main menu and the story. Shadow readback (highball#283) copies what the GPU writes into shadowed memory back to the game's pages when a submission completes, so a 32-bit game's readbacks under MVK_SHADOW_IMPORT=1 stop being stale (The Sims' thumbnails). Without the variable it does nothing. Since r30 and r31 also: device-memory-cap (HB_MVK_DEVICE_MEMORY_PERCENT caps the heap and its budget, highball#398) and two changes from DiAvisoo's MoltenVK-Detroit (cache-drawid-present, lenient-interfaces, highball#125), CI build run 41367170976. Since r36 and r37 also idtech-features (highball#666, highball#985), which does nothing unless a launch sets HB_MVK_IDTECH_FEATURES=1. Then MoltenVK reports subgroup operations in the vertex, geometry and tessellation evaluation stages and the geometryShader, depthBounds, wideLines and shaderCullDistance features, which DOOM Eternal is said to check for, on any GPU. It claims more than MoltenVK implements: a pipeline's geometry shader is left out, the depth bounds test does nothing unless the GPU already has it, lines stay one pixel wide, a shader that writes cull distances may fail to compile, and so does a vertex shader outside tessellation that uses its subgroup size or invocation ID, or a tessellation evaluation shader that uses its invocation ID, so it is only for games that check and do not use them. CI build run 51853196073.",
       "order": 1,
-      "sha256": "662d7c064ad51bbb20b96b3f13415462cfa89a2deb8a57cf651d068bbfbcdf69",
-      "size": 1736604,
-      "url": "https://github.com/gauthierpiarrette/highball/releases/download/engine-components/moltenvk-1.4.2-shadow-import-1-linear-fallback-1-shadow-readback-1-device-memory-cap-1-cache-drawid-present-1-lenient-interfaces-1-x86_64.tar.gz",
-      "version": "1.4.2+shadow-import-1+linear-fallback-1+shadow-readback-1+device-memory-cap-1+cache-drawid-present-1+lenient-interfaces-1"
+      "sha256": "07e2d3be1cb13697eb88801b7db007b37f878d9c2bf723d982bddcc9dd690cc9",
+      "size": 1736932,
+      "url": "https://github.com/gauthierpiarrette/highball/releases/download/engine-components/moltenvk-1.4.2-shadow-import-1-linear-fallback-1-shadow-readback-1-device-memory-cap-1-cache-drawid-present-1-lenient-interfaces-1-idtech-features-1-x86_64.tar.gz",
+      "version": "1.4.2+shadow-import-1+linear-fallback-1+shadow-readback-1+device-memory-cap-1+cache-drawid-present-1+lenient-interfaces-1+idtech-features-1"
     },
     "runtime": {
       "extract": {
@@ -71,11 +71,11 @@
       },
       "kind": "engine",
       "license": "LGPL-2.1+",
-      "note": "Built from CodeWeavers' crossover-sources-26.3.0.tar.gz by highball-engine's build workflow (run 51760419000, engine main 98195a8): r35's series through 0031 and its Unix side with no Homebrew paths, plus 0032 to 0035, 0037 and 0043 to 0047. 0044 gives an AES key in a block mode that has no IV a zero IV of one block: GnuTLS took CBC's block size from the IV it was given, so with none it divided by zero on the Unix side, and every AES-ECB decryption, AES key unwrap included, ended the program (Astroneer's dedicated server sign-in, highball#912). 0045: with HB_MF_SYSMEM_VIDEO=1 in a
```

**File**: `spike/engines/x64-crossover26.3-r37.json` (modified, +11/-11)
```diff
@@ -45,12 +45,12 @@
       },
       "kind": "runtime",
       "license": "Apache-2.0",
-      "note": "MoltenVK 1.4.2 rebuilt with three Highball patches (spike/patches/moltenvk-shadow-import.patch, moltenvk-linear-fallback.patch and moltenvk-shadow-readback.patch, Scripts/build-moltenvk.sh). Shadow import is off unless a launch sets MVK_SHADOW_IMPORT=1 (32-bit native-Vulkan games such as The Sims Legacy Collection). Linear fallback is always on: a linear-tiled image that Metal cannot back with linear memory (3D, mipmapped or array images) is created with optimal tiling instead of failing vkCreateImage, which is what takes Red Dead Redemption 2 from an exit at 98 per cent to the main menu and the story. Shadow readback (highball#283) copies what the GPU writes into shadowed memory back to the game's pages when a submission completes, so a 32-bit game's readbacks under MVK_SHADOW_IMPORT=1 stop being stale (The Sims' thumbnails); without the variable it does nothing. Since r30 and r31 also: device-memory-cap (HB_MVK_DEVICE_MEMORY_PERCENT caps the heap and its budget, highball#398) and two changes from DiAvisoo's MoltenVK-Detroit (cache-drawid-present, lenient-interfaces, highball#125), CI build run 41367170976.",
+      "note": "MoltenVK 1.4.2 rebuilt with three Highball patches (spike/patches/moltenvk-shadow-import.patch, moltenvk-linear-fallback.patch and moltenvk-shadow-readback.patch, Scripts/build-moltenvk.sh). Shadow import is off unless a launch sets MVK_SHADOW_IMPORT=1 (32-bit native-Vulkan games such as The Sims Legacy Collection). Linear fallback is always on: a linear-tiled image that Metal cannot back with linear memory (3D, mipmapped or array images) is created with optimal tiling instead of failing vkCreateImage, which is what takes Red Dead Redemption 2 from an exit at 98 per cent to the main menu and the story. Shadow readback (highball#283) copies what the GPU writes into shadowed memory back to the game's pages when a submission completes, so a 32-bit game's readbacks under MVK_SHADOW_IMPORT=1 stop being stale (The Sims' thumbnails). Without the variable it does nothing. Since r30 and r31 also: device-memory-cap (HB_MVK_DEVICE_MEMORY_PERCENT caps the heap and its budget, highball#398) and two changes from DiAvisoo's MoltenVK-Detroit (cache-drawid-present, lenient-interfaces, highball#125), CI build run 41367170976. Since r36 and r37 also idtech-features (highball#666, highball#985), which does nothing unless a launch sets HB_MVK_IDTECH_FEATURES=1. Then MoltenVK reports subgroup operations in the vertex, geometry and tessellation evaluation stages and the geometryShader, depthBounds, wideLines and shaderCullDistance features, which DOOM Eternal is said to check for, on any GPU. It claims more than MoltenVK implements: a pipeline's geometry shader is left out, the depth bounds test does nothing unless the GPU already has it, lines stay one pixel wide, a shader that writes cull distances may fail to compile, and so does a vertex shader outside tessellation that uses its subgroup size or invocation ID, or a tessellation evaluation shader that uses its invocation ID, so it is only for games that check and do not use them. CI build run 51853196073.",
       "order": 1,
-      "sha256": "662d7c064ad51bbb20b96b3f13415462cfa89a2deb8a57cf651d068bbfbcdf69",
-      "size": 1736604,
-      "url": "https://github.com/gauthierpiarrette/highball/releases/download/engine-components/moltenvk-1.4.2-shadow-import-1-linear-fallback-1-shadow-readback-1-device-memory-cap-1-cache-drawid-present-1-lenient-interfaces-1-x86_64.tar.gz",
-      "version": "1.4.2+shadow-import-1+linear-fallback-1+shadow-readback-1+device-memory-cap-1+cache-drawid-present-1+lenient-interfaces-1"
+      "sha256": "07e2d3be1cb13697eb88801b7db007b37f878d9c2bf723d982bddcc9dd690cc9",
+      "size": 1736932,
+      "url": "https://github.com/gauthierpiarrette/highball/releases/download/engine-components/moltenvk-1.4.2-shadow-import-1-linear-fallback-1-shadow-readback-1-device-memory-cap-1-cache-drawid-present-1-lenient-interfaces-1-idtech-features-1-x86_64.tar.gz",
+      "version": "1.4.2+shadow-import-1+linear-fallback-1+shadow-readback-1+device-memory-cap-1+cache-drawid-present-1+lenient-interfaces-1+idtech-features-1"
     },
     "runtime": {
       "extract": {
@@ -70,11 +70,11 @@
       },
       "kind": "engine",
       "license": "LGPL-2.1+",
-      "note": "Built from CodeWeavers' crossover-sources-26.3.0.tar.gz by highball-engine's build workflow (run 51760419000, engine main 98195a8): r35's series through 0031 and its Unix side with no Homebrew paths, plus 0032 to 0035, 0037 and 0043 to 0047. 0044 gives an AES key in a block mode that has no IV a zero IV of one block: GnuTLS took CBC's block size from the IV it was given, so with none it divided by zero on the Unix side, and every AES-ECB decryption, AES key unwrap included, ended the program (Astroneer's dedicated server sign-in, highball#912). 0045: with HB_MF_SYSMEM_VIDEO=1 in a
```

---

### Incident Patch 2: `5a76bfd6` (2026-12-27)
**Commit Message**: Wine 11 engines r36 and r37 take the MoltenVK with fragment-inputs (highball#882, #1002). Neither revision has shipped (v0.10.32 carries r34 and r35 only, and the app reads engine manifests from its bundle), so they change in place as #987 did. The MoltenVK is the archive build-moltenvk run 52023482625 published from main 766e8c4 (sha256 169f4b1f, 1,738,427 bytes, dylib sha256 42fffddd with all nine Highball patch strings), r34's and r35's patches plus idtech-features and fragment-inputs. With HB_MVK_LENIENT_INTERFACES=1 an unwritten 32-bit float, int or uint fragment input gets a vertex output of its type, so Metal links the pipeline Detroit: Become Human crashed at. Every other archive is unchanged.

Measured on an M1 Pro, macOS 27.0. A test program that loads the published dylib on its own and builds 11 small pipelines gives r35's results, the same Metal shaders and the same log with the variable unset. With it set, the unwritten vec4, ivec4, uvec4, vec2, vec4[2] and location 1 cases link where r35 fails with the #882 error, and a 16-bit input and a location written with another type still fail. A pipeline cache r35 saved with the variable set loads, and its unpadded vertex libr

**File**: `Tests/HighballKitTests/BundledEngineTests.swift` (modified, +8/-8)
```diff
@@ -315,16 +315,16 @@ final class BundledEngineTests: XCTestCase {
         XCTAssertFalse(EngineManifest.satisfies(current: r35, wanted: try one("x64-crossover26.3-r18")), "r35 lacks D3DMetal 4")
     }
 
-    /// r36 and r37 are r34 and r35 with one rebuilt Wine, the newer x87 helper and one more MoltenVK patch. The Wine adds
+    /// r36 and r37 are r34 and r35 with one rebuilt Wine, the newer x87 helper and two more MoltenVK patches. The Wine adds
     /// patches 0032 to 0035, 0037, 0043 to 0047 and 0055 to 0058: 0044 (AES-ECB decryption divided by zero, Astroneer,
     /// highball#912), 0045 (HB_MF_SYSMEM_VIDEO=1, Drunken Goddess Reflux, highball#903), 0046 (a TCP socket's port read
     /// again under a content filter, highball#953), 0047 (no wineserver assert when TCP sockets change state during a
     /// table read), 0055 (an msync WaitAll on an abandoned mutex returns), 0056 (upstream RtlVirtualUnwind2 with NULL
     /// outputs, highball#268), 0057 (F2 and F3 on a rotate or shift under Rosetta, highball-db#1480) and 0058
     /// (HB_VK_VENDOR_ID and its companions, highball#666). The helper is athei's x87sidecar at 052944f with x87sidecar
     /// patch 0003, which Age of Empires IV's 0032 and 0043 need. The MoltenVK adds idtech-features (HB_MVK_IDTECH_FEATURES=1,
-    /// highball#985) to r34's and r35's patches. Nothing else differs, not even the Steam browser defaults or the
-    /// Direct3D 9 rule, so only those three download.
+    /// highball#985) and fragment-inputs (HB_MVK_LENIENT_INTERFACES=1, highball#882) to r34's and r35's patches. Nothing
+    /// else differs, not even the Steam browser defaults or the Direct3D 9 rule, so only those three download.
     func testR36AndR37AreR34AndR35WithTheNewWineX87HelperAndMoltenVK() throws {
         let all = try manifests()
         func one(_ id: String) throws -> EngineManifest { try XCTUnwrap(all.first { $0.id == id }, "\(id) missing") }
@@ -338,12 +338,12 @@ final class BundledEngineTests: XCTestCase {
             XCTAssertEqual(wine.url.absoluteString,
                            "https://github.com/gauthierpiarrette/highball-engine/releases/download/engine-wine-11.0-20261225T230017Z-main-0055-0058/engine-wine-11.0-20261225T230017Z-main-0055-0058.tar.gz")
             let mvk = try XCTUnwrap(n.components["moltenvk"])
-            XCTAssertNotEqual(mvk.sha256, o.components["moltenvk"]?.sha256, "\(new) carries the MoltenVK with idtech-features")
-            XCTAssertEqual(mvk.sha256, "07e2d3be1cb13697eb88801b7db007b37f878d9c2bf723d982bddcc9dd690cc9")
-            XCTAssertEqual(mvk.size, 1_736_932)
+            XCTAssertNotEqual(mvk.sha256, o.components["moltenvk"]?.sha256, "\(new) carries the MoltenVK with idtech-features and fragment-inputs")
+            XCTAssertEqual(mvk.sha256, "169f4b1f1d03578aba2ca9bd60b0158b060a32314a7cb18504e545984f61c183")
+            XCTAssertEqual(mvk.size, 1_738_427)
             XCTAssertEqual(mvk.url.absoluteString,
-                           "https://github.com/gauthierpiarrette/highball/releases/download/engine-components/moltenvk-1.4.2-shadow-import-1-linear-fallback-1-shadow-readback-1-device-memory-cap-1-cache-drawid-present-1-lenient-interfaces-1-idtech-features-1-x86_64.tar.gz")
-            XCTAssertEqual(mvk.version, (o.components["moltenvk"]?.version ?? "") + "+idtech-features-1", "the base's patches plus one")
+                           "https://github.com/gauthierpiarrette/highball/releases/download/engine-components/moltenvk-1.4.2-shadow-import-1-linear-fallback-1-shadow-readback-1-device-memory-cap-1-cache-drawid-present-1-lenient-interfaces-1-idtech-features-1-fragment-inputs-1-x86_64.tar.gz")
+            XCTAssertEqual(mvk.version, (o.components["moltenvk"]?.version ?? "") + "+idtech-features-1+fragment-inputs-1", "the base's patches plus two")
             let x87 = try XCTUnwrap(n.components["x87sidecar"])
             XCTAssertEqual(x87.sha256, "14fcf1baa0f8b74dc816cc74c3412250cf9c87d9381c3920a54a93d761020588", "\(new) carries the 052944f helper with patch 0003")
             XCTAssertEqual(x87.size, 195_040)
```

**File**: `spike/engines/x64-crossover26.3-r36.json` (modified, +6/-6)
```diff
@@ -46,12 +46,12 @@
       },
       "kind": "runtime",
       "license": "Apache-2.0",
-      "note": "MoltenVK 1.4.2 rebuilt with three Highball patches (spike/patches/moltenvk-shadow-import.patch, moltenvk-linear-fallback.patch and moltenvk-shadow-readback.patch, Scripts/build-moltenvk.sh). Shadow import is off unless a launch sets MVK_SHADOW_IMPORT=1 (32-bit native-Vulkan games such as The Sims Legacy Collection). Linear fallback is always on: a linear-tiled image that Metal cannot back with linear memory (3D, mipmapped or array images) is created with optimal tiling instead of failing vkCreateImage, which is what takes Red Dead Redemption 2 from an exit at 98 per cent to the main menu and the story. Shadow readback (highball#283) copies what the GPU writes into shadowed memory back to the game's pages when a submission completes, so a 32-bit game's readbacks under MVK_SHADOW_IMPORT=1 stop being stale (The Sims' thumbnails). Without the variable it does nothing. Since r30 and r31 also: device-memory-cap (HB_MVK_DEVICE_MEMORY_PERCENT caps the heap and its budget, highball#398) and two changes from DiAvisoo's MoltenVK-Detroit (cache-drawid-present, lenient-interfaces, highball#125), CI build run 41367170976. Since r36 and r37 also idtech-features (highball#666, highball#985), which does nothing unless a launch sets HB_MVK_IDTECH_FEATURES=1. Then MoltenVK reports subgroup operations in the vertex, geometry and tessellation evaluation stages and the geometryShader, depthBounds, wideLines and shaderCullDistance features, which DOOM Eternal is said to check for, on any GPU. It claims more than MoltenVK implements: a pipeline's geometry shader is left out, the depth bounds test does nothing unless the GPU already has it, lines stay one pixel wide, a shader that writes cull distances may fail to compile, and so does a vertex shader outside tessellation that uses its subgroup size or invocation ID, or a tessellation evaluation shader that uses its invocation ID, so it is only for games that check and do not use them. CI build run 51853196073.",
+      "note": "MoltenVK 1.4.2 rebuilt with three Highball patches (spike/patches/moltenvk-shadow-import.patch, moltenvk-linear-fallback.patch and moltenvk-shadow-readback.patch, Scripts/build-moltenvk.sh). Shadow import is off unless a launch sets MVK_SHADOW_IMPORT=1 (32-bit native-Vulkan games such as The Sims Legacy Collection). Linear fallback is always on: a linear-tiled image that Metal cannot back with linear memory (3D, mipmapped or array images) is created with optimal tiling instead of failing vkCreateImage, which is what takes Red Dead Redemption 2 from an exit at 98 per cent to the main menu and the story. Shadow readback (highball#283) copies what the GPU writes into shadowed memory back to the game's pages when a submission completes, so a 32-bit game's readbacks under MVK_SHADOW_IMPORT=1 stop being stale (The Sims' thumbnails). Without the variable it does nothing. Since r30 and r31 also: device-memory-cap (HB_MVK_DEVICE_MEMORY_PERCENT caps the heap and its budget, highball#398) and two changes from DiAvisoo's MoltenVK-Detroit (cache-drawid-present, lenient-interfaces, highball#125), CI build run 41367170976. Since r36 and r37 also idtech-features (highball#666, highball#985), which does nothing unless a launch sets HB_MVK_IDTECH_FEATURES=1. Then MoltenVK reports subgroup operations in the vertex, geometry and tessellation evaluation stages and the geometryShader, depthBounds, wideLines and shaderCullDistance features, which DOOM Eternal is said to check for, on any GPU. It claims more than MoltenVK implements: a pipeline's geometry shader is left out, the depth bounds test does nothing unless the GPU already has it, lines stay one pixel wide, a shader that writes cull distances may fail to compile, and so does a vertex shader outside tessellation that uses its subgroup size or invocation ID, or a tessellation evaluation shader that uses its invocation ID, so it is only for games that check and do not use them. CI build run 51853196073. r36 and r37 also carry fragment-inputs (highball#882, spike/patches/moltenvk-fragment-inputs.patch), which does nothing unless a launch sets HB_MVK_LENIENT_INTERFACES=1, the variable lenient-interfaces already reads. Then a fragment shader input of 32-bit float, int or uint type that the vertex shader never writes gets a vertex output of the same type, which nothing writes, so Metal links a pipeline it used to refuse. It is alexdremov's fragment input matching from his MoltenVK fork, narrowed to those 32-bit types. In highball#882, Detroit: Become Human crashed at such a pipeline in the chapter Fugitives. The fragment shader is left as it is, and a pipeline with nothing to pad converts as before. A vertex library cached without the new output does not serve a pipeline that needs it, so a pipeline cache an earlier MoltenVK saved does not hide the change. It needs a changed SPIRV-Cross, so this MoltenVK is built on SPIRV-Cross
```

**File**: `spike/engines/x64-crossover26.3-r37.json` (modified, +6/-6)
```diff
@@ -45,12 +45,12 @@
       },
       "kind": "runtime",
       "license": "Apache-2.0",
-      "note": "MoltenVK 1.4.2 rebuilt with three Highball patches (spike/patches/moltenvk-shadow-import.patch, moltenvk-linear-fallback.patch and moltenvk-shadow-readback.patch, Scripts/build-moltenvk.sh). Shadow import is off unless a launch sets MVK_SHADOW_IMPORT=1 (32-bit native-Vulkan games such as The Sims Legacy Collection). Linear fallback is always on: a linear-tiled image that Metal cannot back with linear memory (3D, mipmapped or array images) is created with optimal tiling instead of failing vkCreateImage, which is what takes Red Dead Redemption 2 from an exit at 98 per cent to the main menu and the story. Shadow readback (highball#283) copies what the GPU writes into shadowed memory back to the game's pages when a submission completes, so a 32-bit game's readbacks under MVK_SHADOW_IMPORT=1 stop being stale (The Sims' thumbnails). Without the variable it does nothing. Since r30 and r31 also: device-memory-cap (HB_MVK_DEVICE_MEMORY_PERCENT caps the heap and its budget, highball#398) and two changes from DiAvisoo's MoltenVK-Detroit (cache-drawid-present, lenient-interfaces, highball#125), CI build run 41367170976. Since r36 and r37 also idtech-features (highball#666, highball#985), which does nothing unless a launch sets HB_MVK_IDTECH_FEATURES=1. Then MoltenVK reports subgroup operations in the vertex, geometry and tessellation evaluation stages and the geometryShader, depthBounds, wideLines and shaderCullDistance features, which DOOM Eternal is said to check for, on any GPU. It claims more than MoltenVK implements: a pipeline's geometry shader is left out, the depth bounds test does nothing unless the GPU already has it, lines stay one pixel wide, a shader that writes cull distances may fail to compile, and so does a vertex shader outside tessellation that uses its subgroup size or invocation ID, or a tessellation evaluation shader that uses its invocation ID, so it is only for games that check and do not use them. CI build run 51853196073.",
+      "note": "MoltenVK 1.4.2 rebuilt with three Highball patches (spike/patches/moltenvk-shadow-import.patch, moltenvk-linear-fallback.patch and moltenvk-shadow-readback.patch, Scripts/build-moltenvk.sh). Shadow import is off unless a launch sets MVK_SHADOW_IMPORT=1 (32-bit native-Vulkan games such as The Sims Legacy Collection). Linear fallback is always on: a linear-tiled image that Metal cannot back with linear memory (3D, mipmapped or array images) is created with optimal tiling instead of failing vkCreateImage, which is what takes Red Dead Redemption 2 from an exit at 98 per cent to the main menu and the story. Shadow readback (highball#283) copies what the GPU writes into shadowed memory back to the game's pages when a submission completes, so a 32-bit game's readbacks under MVK_SHADOW_IMPORT=1 stop being stale (The Sims' thumbnails). Without the variable it does nothing. Since r30 and r31 also: device-memory-cap (HB_MVK_DEVICE_MEMORY_PERCENT caps the heap and its budget, highball#398) and two changes from DiAvisoo's MoltenVK-Detroit (cache-drawid-present, lenient-interfaces, highball#125), CI build run 41367170976. Since r36 and r37 also idtech-features (highball#666, highball#985), which does nothing unless a launch sets HB_MVK_IDTECH_FEATURES=1. Then MoltenVK reports subgroup operations in the vertex, geometry and tessellation evaluation stages and the geometryShader, depthBounds, wideLines and shaderCullDistance features, which DOOM Eternal is said to check for, on any GPU. It claims more than MoltenVK implements: a pipeline's geometry shader is left out, the depth bounds test does nothing unless the GPU already has it, lines stay one pixel wide, a shader that writes cull distances may fail to compile, and so does a vertex shader outside tessellation that uses its subgroup size or invocation ID, or a tessellation evaluation shader that uses its invocation ID, so it is only for games that check and do not use them. CI build run 51853196073. r36 and r37 also carry fragment-inputs (highball#882, spike/patches/moltenvk-fragment-inputs.patch), which does nothing unless a launch sets HB_MVK_LENIENT_INTERFACES=1, the variable lenient-interfaces already reads. Then a fragment shader input of 32-bit float, int or uint type that the vertex shader never writes gets a vertex output of the same type, which nothing writes, so Metal links a pipeline it used to refuse. It is alexdremov's fragment input matching from his MoltenVK fork, narrowed to those 32-bit types. In highball#882, Detroit: Become Human crashed at such a pipeline in the chapter Fugitives. The fragment shader is left as it is, and a pipeline with nothing to pad converts as before. A vertex library cached without the new output does not serve a pipeline that needs it, so a pipeline cache an earlier MoltenVK saved does not hide the change. It needs a changed SPIRV-Cross, so this MoltenVK is built on SPIRV-Cross
```

---

### Incident Patch 3: `9d1fe275` (2026-12-26)
**Commit Message**: The report button samples the live game it finds among Wine processes, not only command lines with drive_c in them (highball#910). Wine shows the Mac a process's Windows command line, so a game Steam started reads C:\...\Game.exe, one a launcher started .\lib\Game.exe, one a batch file started Game -windowed, and a game on an external disk started by its Mac path has no drive_c at all. The old rule missed all of these, and a frozen Spider-Man 2 on an external disk got a report with no sample. Now every readable process with a WINEPREFIX is weighed. Its program is the first word, or the words of an unquoted split Windows path up to its .exe. A name without .exe counts only for a process started by a Wine loader (bin/wine, lib/wine/x86_64-unix/wine, the arm64 helper, CrossOver's winetemp link). Wine's services, Windows' own folder and tools (also a bare-named file of the prefix's Windows folder, such as ping from cmd /c), Steam's programs and the EA app, Ubisoft Connect, Battle.net, Rockstar and GOG Galaxy clients are left out. The rest is ranked by memory footprint, so a crash reporter beside the game (crs-video.exe next to Spider-Man2.exe) cannot take its sample. The footprint is u

**File**: `Sources/HighballApp/HighballApp.swift` (modified, +24/-6)
```diff
@@ -20,6 +20,27 @@ enum HighballEntryPoint {
     }
 }
 
+/// The app's report buttons, which all open the same pre-filled issue (BugReport.url). Building it
+/// samples a live game for seconds (BugReport.sampleRunningGames), so it runs off the main thread,
+/// and while one is being built a further click does nothing: each would start another sampling
+/// run beside it.
+@MainActor enum ProblemReport {
+    private static var building = false
+
+    static func open() {
+        guard !building else { return }
+        building = true
+        let version = Bundle.main.infoDictionary?["CFBundleShortVersionString"] as? String ?? "dev"
+        Task.detached {
+            let url = BugReport.url(version: version)
+            await MainActor.run {
+                building = false
+                NSWorkspace.shared.open(url)
+            }
+        }
+    }
+}
+
 struct HighballApp: App {
     @NSApplicationDelegateAdaptor(AppDelegate.self) var delegate
     @State private var state = AppState()
@@ -75,9 +96,7 @@ struct HighballApp: App {
                 // Cleanup after a crash or a "leave running" quit — no Activity Monitor needed.
                 Button(L("Stop All Windows Processes")) { state.killAllBottles() }
                 // Pre-filled GitHub issue: version, chip/macOS, newest log tail (issue #7).
-                Button(L("Report a Problem…")) {
-                    NSWorkspace.shared.open(BugReport.url(version: Bundle.main.infoDictionary?["CFBundleShortVersionString"] as? String ?? "dev"))
-                }
+                Button(L("Report a Problem…")) { ProblemReport.open() }
             }
         }
         Settings { SettingsView().environment(state).preferredColorScheme(.dark) }
@@ -758,8 +777,7 @@ private extension View {
             Button(String(format: L("Use %@ for this game"), GamePageCopy.plainName(trial.next))) { state.acceptRendererTrial() }
             Button(L("Report how it went…")) {
                 state.rendererTrial = nil
-                let version = Bundle.main.infoDictionary?["CFBundleShortVersionString"] as? String ?? "dev"
-                Task.detached { let url = BugReport.url(version: version); await MainActor.run { NSWorkspace.shared.open(url) } }
+                ProblemReport.open()
             }
             Button(L("Not now"), role: .cancel) { state.rendererTrial = nil }
         } message: { trial in
@@ -815,7 +833,7 @@ private extension View {
             if !state.errorIsPartialSuccess {
                 Button(L("Report this problem…")) {
                     state.errorMessage = nil
-                    NSWorkspace.shared.open(BugReport.url(version: Bundle.main.infoDictionary?["CFBundleShortVersionString"] as? String ?? "dev"))
+                    ProblemReport.open()
                 }
             }
             Button(L("OK"), role: .cancel) { state.errorMessage = nil }
```

**File**: `Sources/HighballApp/SettingsView.swift` (modified, +1/-7)
```diff
@@ -283,13 +283,7 @@ struct TroubleshootingPane: View {
                 .font(.callout).foregroundStyle(.secondary).fixedSize(horizontal: false, vertical: true)
             HStack(spacing: 10) {
                 Button(L("Show the logs folder")) { NSWorkspace.shared.open(state.paths.logs) }
-                Button(L("Report a problem…")) {
-                    let version = Bundle.main.infoDictionary?["CFBundleShortVersionString"] as? String ?? "dev"
-                    Task.detached {
-                        let url = BugReport.url(version: version)
-                        await MainActor.run { NSWorkspace.shared.open(url) }
-                    }
-                }
+                Button(L("Report a problem…")) { ProblemReport.open() }
                 Button(L("Show the last background task")) { showLog = true }
             }
             if let b = state.defaultBottle {
```

**File**: `Sources/HighballKit/Paths.swift` (modified, +198/-27)
```diff
@@ -264,53 +264,224 @@ public enum BugReport {
     static let maxHeadBytes = 1 << 20
     static let maxTailBytes = 256 << 10
 
-    /// Wine infrastructure and launcher processes that are never the frozen game. Anything
-    /// else running from a bottle's drive_c with an .exe suffix is a candidate.
+    /// Wine's services, Windows' tools, store clients and their helpers, which are never the
+    /// frozen game, by file name wherever they lie. Besides Steam's and Epic's, the EA app's
+    /// (EADesktop.exe, EABackgroundService.exe), Ubisoft Connect's (upc.exe, UplayWebCore.exe),
+    /// Battle.net's, Rockstar's (RockstarService.exe, SocialClubHelper.exe) and GOG Galaxy's
+    /// (GalaxyClient.exe, GalaxyCommunication.exe). A store client's generic names count by its
+    /// folder instead (`storeFolders`). Windows' own folder and Steam's own programs are left out
+    /// besides, the folder by its path and Steam's programs by their path and name
+    /// (`mayBeTheGame`).
     static let infraExes: Set<String> = [
         "steam.exe", "steamwebhelper.exe", "steamservice.exe", "steamerrorreporter.exe",
         "services.exe", "svchost.exe", "winedevice.exe", "plugplay.exe", "rpcss.exe",
         "explorer.exe", "wineboot.exe", "conhost.exe", "rundll32.exe", "reg.exe",
         "gameoverlayui.exe", "gameoverlayui64.exe", "x86launcher.exe", "cmd.exe",
         "epicgameslauncher.exe", "epicwebhelper.exe", "unrealcefsubprocess.exe",
+        "eadesktop.exe", "eabackgroundservice.exe", "upc.exe", "uplaywebcore.exe",
+        "battle.net.exe", "battle.net launcher.exe", "rockstarservice.exe", "socialclubhelper.exe",
+        "galaxyclient.exe", "galaxycommunication.exe",
     ]
 
-    /// Parses `ps -Ao pid=,command=` output into candidate game processes: anything running
-    /// out of a bottle's drive_c that isn't wine plumbing or a launcher. Pure for testability.
-    public static func gameProcesses(fromPS ps: String) -> [(pid: Int32, exe: String)] {
-        var out: [(Int32, String)] = []
-        for line in ps.split(separator: "\n") {
-            let trimmed = line.trimmingCharacters(in: .whitespaces)
-            guard let sp = trimmed.firstIndex(of: " "), let pid = Int32(trimmed[..<sp]) else { continue }
-            let command = String(trimmed[trimmed.index(after: sp)...])
-            guard command.contains("/drive_c/") else { continue }
-            // The executable path ends at ".exe"; what follows are the game's own arguments.
-            guard let range = command.range(of: ".exe", options: [.caseInsensitive]) else { continue }
-            let exePath = String(command[..<range.upperBound])
-            let exe = (exePath as NSString).lastPathComponent.lowercased()
-            guard !infraExes.contains(exe) else { continue }
-            out.append((pid, exe))
+    /// Store clients' own folders, in `SessionWatch.pathForm`, whose programs are never the game:
+    /// Rockstar's launcher (Launcher.exe, with RockstarService.exe beside it) and Battle.net's
+    /// update agent (Agent.exe, under `C:\ProgramData\Battle.net\Agent`). A game can ship a file
+    /// of either name, so these count by the folder alone.
+    static let storeFolders = ["/rockstar games/launcher/", "/battle.net/agent/"]
+
+    /// How many words of a command line the program's name is looked for in
+    /// (`program(of:wineLoaded:)`).
+    static let maxProgramWords = 32
+
+    /// A process as the report weighs it: what ProcessTable read of it, the path it was started by
+    /// (`ProcessTable.isWineLoader`), the Wine prefix its environment names, its memory footprint
+    /// and its resident memory (`ProcessTable.memory`).
+    public typealias LiveProcess = (facts: ProcessFacts, executablePath: String, prefix: String?,
+                                    footprintBytes: UInt64, residentBytes: UInt64)
+
+    /// The processes to sample, best first. A candidate is a Wine process (a WINEPREFIX in its
+    /// environment) whose program (`program(of:wineLoaded:)`) may be the game (`mayBeTheGame`).
+    /// The program counts in whatever form its starter wrote it, because Wine shows the Mac a
+    /// process's Windows command line. A game Steam started reads
+    /// `C:\Program Files (x86)\Steam\steamapps\common\Game\Game.exe`, one a launcher started
+    /// `.\lib\windows-i686\Game.exe`, one a batch file started `Game -windowed`, since cmd starts a
+    /// program it found on disk by the command as typed (spawn_external_full_path). Only a program
+    /// started by its Mac path shows that path, and a game on an external disk has no drive_c in
+    /// it. The rule this replaced kept only lines with drive_c and an .exe, so it missed all of
+    /// them (highball#910, a frozen game whose report had no sample). A name without .exe counts
+    /// only for a process started by a Wine loader (`ProcessTable.isWineLoader`), which runs a
+    /// Windows program. A Mac program Wine started (a shell, mono) ca
```

**File**: `Sources/HighballKit/ProcessTable.swift` (modified, +64/-18)
```diff
@@ -71,6 +71,21 @@ public enum ProcessTable {
         }
     }
 
+    /// A process's memory in bytes, or nil when it cannot be read (not ours, gone). The footprint
+    /// (`ri_phys_footprint`) is Activity Monitor's Memory column: the memory the process has
+    /// written, its compressed and swapped pages included. The resident size (`ri_resident_size`)
+    /// counts only the pages in memory now, and under memory pressure a process that touches
+    /// nothing has its pages compressed first (`BugReport.gameProcesses(among:)`).
+    static func memory(of pid: pid_t) -> (footprint: UInt64, resident: UInt64)? {
+        var info = rusage_info_v2()
+        // proc_pid_rusage takes the struct's address as its rusage_info_t pointer.
+        let status = withUnsafeMutablePointer(to: &info) {
+            $0.withMemoryRebound(to: rusage_info_t?.self, capacity: 1) { proc_pid_rusage(pid, RUSAGE_INFO_V2, $0) }
+        }
+        guard status == 0 else { return nil }
+        return (info.ri_phys_footprint, info.ri_resident_size)
+    }
+
     /// Resolves symlinks and private/tmp aliases the way the kernel reports them.
     static func canonical(_ path: String) -> String {
         URL(fileURLWithPath: path).resolvingSymlinksInPath().path
@@ -155,11 +170,11 @@ public enum ProcessTable {
         return matches
     }
 
-    /// Command line and environment of a process we own, from `KERN_PROCARGS2`. Nil when the
-    /// kernel refuses (not ours, restricted) or the process is gone. The environment comes back
-    /// empty for Apple platform binaries (`/bin/sleep`, `/bin/sh`); Wine's binaries are not
-    /// platform binaries, so theirs is readable.
-    public static func commandLineAndEnvironment(of pid: pid_t) -> (arguments: [String], environment: [String: String])? {
+    /// Command line, environment and executable path of a process we own, from `KERN_PROCARGS2`.
+    /// Nil when the kernel refuses (not ours, restricted) or the process is gone. The environment
+    /// comes back empty for Apple platform binaries (`/bin/sleep`, `/bin/sh`). Wine's binaries are
+    /// not platform binaries, so theirs is readable.
+    public static func commandLineAndEnvironment(of pid: pid_t) -> (arguments: [String], environment: [String: String], executablePath: String)? {
         var mib: [Int32] = [CTL_KERN, KERN_PROCARGS2, pid]
         var size = 0
         guard sysctl(&mib, 3, nil, &size, nil, 0) == 0, size > MemoryLayout<Int32>.size else { return nil }
@@ -169,17 +184,22 @@ public enum ProcessTable {
     }
 
     /// The `KERN_PROCARGS2` bytes read in order: argc as an Int32, the executable path and the NULs
-    /// that pad it, argc strings, then the environment. An empty argument is kept where it stands.
-    /// Wine leaves a hole there: its loader moves the program's command line left over its own
-    /// path and zero fills the rest (ntdll's rebuild_argv), so the kernel's argc counts one string
-    /// more than the program has, and some 125 NULs sit before the environment. Split at every
-    /// NUL, the first environment entry came back as the last argument and was missing from the
-    /// environment (`["ProbeGame.exe", "COMMAND_MODE=unix2003"]` on Wine 10 r30 and Wine 11 r35),
-    /// and a WINEPREFIX that came first made a Wine process look like none (`ping -n 150 127.0.0.1`
-    /// read as five arguments, the fifth `WINEPREFIX=...`, Wine 10 r30, 2026-12-26). Empty
-    /// arguments at the end are dropped, entries without `=` left out of the environment. Nil for
-    /// a buffer that ends before its arguments do. Pure, so it is tested on bytes.
-    static func commandLineAndEnvironment(procargs bytes: [UInt8]) -> (arguments: [String], environment: [String: String])? {
+    /// that pad it, argc strings, then the environment. The executable path is the one the process
+    /// was started by, as it was given and not resolved: Wine 11's server read
+    /// `.../engine/lib/wine/../../bin/wineserver` there, `.../engine/bin/wineserver` from
+    /// proc_pidpath (measured 2026-12-26). For a Wine process it is the loader's path, whatever
+    /// command line Wine put in place of the loader's own (`isWineLoader`). An empty argument is
+    /// kept where it stands. Wine leaves a hole there: its loader moves the program's command line
+    /// left over its own path and zero fills the rest (ntdll's rebuild_argv), so the kernel's argc
+    /// counts one string more than the program has, and some 125 NULs sit before the environment.
+    /// Split at every NUL, the first environment entry came back as the last argument and was
+    /// missing from the environment (`["ProbeGame.exe", "COMMAND_MODE=unix2003"]` on Wine 10 r30
+    /// and Wine 11 r35), and a WINEPREFIX that came first made a Wine process look like none
+    /// (`ping -n 150 127.0.0.1` read as five arguments, the fifth `WINEPREFIX=...`, Wine 10 r30,
+    /// 2026-12-26). Empty arguments at the end are dropped, entries without `
```

**File**: `Tests/HighballKitTests/ProcessTableCommandLineTests.swift` (modified, +31/-1)
```diff
@@ -23,6 +23,7 @@ final class ProcessTableCommandLineTests: XCTestCase {
                                        z("COMMAND_MODE=unix2003"), z("WINEMSYNC=1"), z("HOME=/Users/x"),
                                        nuls(2), z("executable_path=\(loader)")])
         let parsed = try XCTUnwrap(ProcessTable.commandLineAndEnvironment(procargs: bytes))
+        XCTAssertEqual(parsed.executablePath, loader)
         XCTAssertEqual(parsed.arguments, ["ProbeGame.exe"])
         XCTAssertEqual(parsed.environment["WINEPREFIX"], "/Users/x/Library/Application Support/Highball/bottles/Games")
         XCTAssertEqual(parsed.environment["COMMAND_MODE"], "unix2003")
@@ -43,6 +44,7 @@ final class ProcessTableCommandLineTests: XCTestCase {
         let bytes = procargs(argc: 3, [z("/bin/sleep"), nuls(6), z("sleep"), z("-x"), z("10"),
                                        z("PATH=/usr/bin:/bin"), z("LANG=C"), z("NOEQUALS"), z("EMPTY=")])
         let parsed = try XCTUnwrap(ProcessTable.commandLineAndEnvironment(procargs: bytes))
+        XCTAssertEqual(parsed.executablePath, "/bin/sleep")
         XCTAssertEqual(parsed.arguments, ["sleep", "-x", "10"])
         XCTAssertEqual(parsed.environment, ["PATH": "/usr/bin:/bin", "LANG": "C", "EMPTY": ""], "an entry without = is left out")
     }
@@ -83,10 +85,38 @@ final class ProcessTableCommandLineTests: XCTestCase {
         }
     }
 
-    /// The real thing for an ordinary process: this test's own command line.
+    /// The paths a Wine loader runs under. The Wine 11 engine r35's were measured, for the first
+    /// process and its children alike, Wine 10's comes from its source, an arm64 engine's is a link
+    /// to the signed helper (WineLoaderHelper). The server, the x87 sidecar and Mac programs are none.
+    func testWineLoaderPaths() {
+        let engines = "/Users/x/Library/Application Support/Highball/engines"
+        let helper = WineLoaderHelper.binary(inAppBundle: URL(fileURLWithPath: "/Applications/Highball.app")).path
+        for path in ["\(engines)/x64-crossover26.3-r35/engine/lib/wine/x86_64-unix/wine",
+                     "\(engines)/x64-crossover26.3-r35/engine/bin/wine",
+                     "\(engines)/x64-sikarugir10.0_6-r30/engine/lib/wine/../../bin/wine",
+                     "\(engines)/arm64-wine11.18-r1/engine/lib/wine/aarch64-unix/wine", helper,
+                     "/usr/local/bin/wine64", "/opt/wine/bin/wine-preloader", "/opt/wine/bin/wine64-preloader",
+                     // CrossOver's link to its loader under the program's name, with WINEDLLPATH set.
+                     "/var/folders/ab/cd/T/winetemp-16777229-123456-501-20/Spider-Man2.exe"] {
+            XCTAssertTrue(ProcessTable.isWineLoader(executablePath: path), path)
+        }
+        for path in ["\(engines)/x64-crossover26.3-r35/engine/lib/wine/../../bin/wineserver",
+                     "\(engines)/x64-crossover26.3-r35/x87sidecar/x87sidecar", "/bin/zsh", "/usr/local/bin/mono",
+                     "/Users/x/.build/debug/highball", "C:\\Games\\Wine\\Game.exe", "",
+                     "/var/folders/ab/cd/T/winetemp-notes.txt", "/Users/x/winetemplates/Game"] {
+            XCTAssertFalse(ProcessTable.isWineLoader(executablePath: path), path)
+        }
+    }
+
+    /// The real thing for an ordinary process: this test's own command line, and the path it was
+    /// started by, which is the file proc_pidpath names once both are resolved.
     func testOurOwnProcessReadsBack() throws {
         let parsed = try XCTUnwrap(ProcessTable.commandLineAndEnvironment(of: getpid()))
         XCTAssertEqual(parsed.arguments, CommandLine.arguments)
+        var buffer = [CChar](repeating: 0, count: 4 * Int(MAXPATHLEN))
+        XCTAssertGreaterThan(proc_pidpath(getpid(), &buffer, UInt32(buffer.count)), 0)
+        XCTAssertEqual(URL(fileURLWithPath: parsed.executablePath).resolvingSymlinksInPath().path,
+                       URL(fileURLWithPath: String(cString: buffer)).resolvingSymlinksInPath().path)
         if !parsed.environment.isEmpty {   // empty when the kernel hides it, as for Apple's own programs
             XCTAssertEqual(parsed.environment["PATH"], ProcessInfo.processInfo.environment["PATH"])
         }
```

**File**: `Tests/HighballKitTests/RegressionTests.swift` (modified, +280/-12)
```diff
@@ -509,21 +509,289 @@ extension RegressionTests {
 
 extension RegressionTests {
     // Issue #21 cost five diagnostic rounds because a frozen game leaves no evidence: no crash,
-    // no exit, no fresh log lines. The report flow now samples live game processes. The parser
-    // must find the game and never the wine plumbing or launchers around it.
+    // no exit, no fresh log lines. The report flow now samples live game processes. The rule
+    // must find the game and never the Wine plumbing or launchers around it, in whatever form
+    // Wine shows its command line: the Windows one for a program another Windows program
+    // started, the Mac path only for one started by its Mac path (highball#910, a game on an
+    // external disk whose report had no sample).
+    /// The path every Windows process of the Wine 11 engine r35 was started by, measured from
+    /// KERN_PROCARGS2 (ProcessTable.isWineLoader).
+    private static let r35Loader = "/Users/u/Library/Application Support/Highball/engines/x64-crossover26.3-r35/engine/lib/wine/x86_64-unix/wine"
+    private static let reportPrefix = "/Users/u/Library/Application Support/Highball/bottles/B"
+
+    /// A Windows program a Wine loader started. Memory in KB: a footprint, and a resident size
+    /// that is the footprint unless given.
+    private func wine(_ pid: Int32, _ arguments: [String], _ footprint: UInt64 = 100 << 10, resident: UInt64? = nil,
+                      prefix: String = RegressionTests.reportPrefix) -> BugReport.LiveProcess {
+        (ProcessFacts(pid: pid, arguments: arguments, workingDirectory: nil, isWine: true), Self.r35Loader, prefix,
+         footprint << 10, (resident ?? footprint) << 10)
+    }
+    /// A Mac program Wine started: the prefix in its environment, its own executable.
+    private func wineStarted(_ pid: Int32, _ executable: String, _ arguments: [String]) -> BugReport.LiveProcess {
+        (ProcessFacts(pid: pid, arguments: arguments, workingDirectory: nil, isWine: true), executable, Self.reportPrefix, 900 << 20, 900 << 20)
+    }
+    /// A Mac program outside every prefix.
+    private func mac(_ pid: Int32, _ arguments: [String]) -> BugReport.LiveProcess {
+        (ProcessFacts(pid: pid, arguments: arguments, workingDirectory: nil, isWine: false), arguments.first ?? "", nil, 900 << 20, 900 << 20)
+    }
+
     func testGameProcessParserFindsTheGameNotThePlumbing() {
-        let ps = """
-          312 /Users/u/Library/Application Support/Highball/bottles/B/drive_c/Program Files (x86)/Steam/steam.exe -silent
-          410 /Users/u/Library/Application Support/Highball/bottles/B/drive_c/Program Files (x86)/Steam/steamapps/common/csgo legacy/csgo.exe -steam -novid
-          411 C:\\windows\\system32\\winedevice.exe
-          500 /Users/u/Library/Application Support/Highball/bottles/B/drive_c/windows/system32/rundll32.exe d3d9.dll,Direct3DCreate9
-          600 /Users/u/.build/debug/highball run B something
-          700 /bin/zsh -c grep csgo.exe somewhere
-          801 /Users/u/Library/Application Support/Highball/bottles/B/drive_c/Games/Some Game/Game.exe -windowed
-        """
-        let found = BugReport.gameProcesses(fromPS: ps)
+        let bottle = Self.reportPrefix + "/drive_c"
+        let processes: [BugReport.LiveProcess] = [
+            // Steam's client and helpers, by Mac path and by Windows path.
+            wine(312, ["\(bottle)/Program Files (x86)/Steam/steam.exe", "-silent"]),
+            wine(313, [#"C:\Program Files (x86)\Steam\bin\cef\cef.win64\steamwebhelper.exe"#, "-lang=en_US"]),
+            wine(314, [#"C:\Program Files (x86)\Steam\steam.exe"#]),
+            wine(315, [#"c:\program files (x86)\steam\x86launcher.exe"#, "4465480"]),
+            wine(316, [#"C:\Program Files (x86)\Steam\gameoverlayui64.exe"#, "-pid", "410"]),
+            wine(317, [#"C:\Program Files (x86)\Steam\bin\steamservice.exe"#, "/RunAsService"]),
+            wine(318, ["\(bottle)/Program Files (x86)/Steam/bin/SomethingSteamAddsLater.exe"]),
+            // The old cases: a Steam game by Mac path, Wine's services and Windows' programs.
+            wine(410, ["\(bottle)/Program Files (x86)/Steam/steamapps/common/csgo legacy/csgo.exe", "-steam", "-novid"]),
+            wine(411, [#"C:\windows\system32\winedevice.exe"#]),
+            wine(500, ["\(bottle)/windows/system32/rundll32.exe", "d3d9.dll,Direct3DCreate9"]),
+            wineStarted(600, "/Users/u/.build/debug/highball", ["/Users/u/.build/debug/highball", "run", "B", "something"]),
+            mac(700, ["/bin/zsh", "-c", "grep csgo.exe somewhere"]),
+            wine(801, ["\(bottle)/Games/Some Game/Game.exe", "-windowed"]),
+            // Wine's services and plumbing by their Windows path, as Wine shows them.
+            wine(900, [#"C:\windows\system32\plugplay.exe"#]),
+            wine(901, [#"C:\windows\system32\services.exe"#]),
+            wine(902, [#"C:\windows\system32\svchost.exe"#, "-k", "LocalServiceNetworkRestrict
```

#### Recent Merged Pull Requests:
- **PR #1003** (2026-12-27): Wine 11 engines r36 and r37 take the MoltenVK with fragment-inputs (Detroit, #882) (@gauthierpiarrette)
- **PR #1002** (2026-12-26): MoltenVK patch fragment-inputs gives an unwritten fragment input a vertex output, so Metal links the pipeline (Detroit, #882) (@gauthierpiarrette)
- **PR #1001** (2026-12-26): The Steam wait notice judges each launch on its own and waits out Steam's own slow steps (@gauthierpiarrette)
- **PR #1000** (2026-12-26): Bug reports for Steam launches carry Steam's own record of its newest launches (@gauthierpiarrette)
- **PR #999** (2026-12-26): Opening Steam's window no longer stops a busy environment, and the live server is the lock holder (@gauthierpiarrette)
- **PR #997** (2026-12-26): The report button samples the live game found among Wine processes (@gauthierpiarrette)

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

## X. Wine 11 engines r36 and r37 take the Wine from highball-engine main 0ec3491 with

**RULE**:
When implementing operations in `Tests/HighballKitTests/BundledEngineTests.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in gauthierpiarrette/highball. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1c12b238`: Wine 11 engines r36 and r37 take the Wine from highball-engine main 0ec3491 with patches 0055 to 0058 and a MoltenVK with idtech-features. Neither revision has shipped (v0.10.32 carries r34 and r35 only, and the app reads engine manifests from its bundle), so they change in place as on the morning of 2026-12-25. The Wine (build-engine run 51853265097, engine-wine-11.0-20261225T230017Z-main-0055-0058, sha256 ac3212fd, 335,795,010 bytes) adds four patches to the build they had: 0055 lets an msync WaitAll on an abandoned mutex return instead of spinning, 0056 is upstream Wine a55cddce98 (Paul Gofman), RtlVirtualUnwind2 with NULL outputs, one of the changes a player needed for Forza Horizon 4 (highball#268), 0057 runs a rotate or shift with an F2 or F3 prefix under Rosetta as x86 does (Men of War, highball-db#1480), and 0058 lets HB_VK_VENDOR_ID, HB_VK_DEVICE_ID and HB_VK_DRIVER_VERSION change the GPU identity Vulkan reports for an Apple GPU (DOOM Eternal, highball#666), nothing without them. The MoltenVK (build-moltenvk run 51853196073, sha256 07e2d3be, 1,736,932 bytes) is r34's and r35's with idtech-features from #985, nothing unless HB_MVK_IDTECH_FEATURES=1. Its dylib is byte for by. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Tests/HighballKitTests/BundledEngineTests.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    /// r36 and r37 are r34 and r35 with one rebuilt Wine, the newer x87 helper and one more MoltenVK patch. The Wine adds
    /// patches 0032 to 0035, 0037, 0043 to 0047 and 0055 to 0058: 0044 (AES-ECB decryption divided by zero, Astroneer,
    /// highball#912), 0045 (HB_MF_SYSMEM_VIDEO=1, Drunken Goddess Reflux, highball#903), 0046 (a TCP socket's port read
    /// again under a content filter, highball#953), 0047 (no wineserver assert when TCP sockets change state during a
    /// table read), 0055 (an msync WaitAll on an abandoned mutex returns), 0056 (upstream RtlVirtualUnwind2 with NULL
    /// outputs, highball#268), 0057 (F2 and F3 on a rotate or shift under Rosetta, highball-db#1480) and 0058
    /// (HB_VK_VENDOR_ID and its companions, highball#666). The helper is athei's x87sidecar at 052944f with x87sidecar
    /// patch 0003, which Age of Empires IV's 0032 and 0043 need. The MoltenVK adds idtech-features (HB_MVK_IDTECH_FEATURES=1,
    /// highball#985) to r34's and r35's patches. Nothing else differs, not even the Steam browser defaults or the
    /// Direct3D 9 rule, so only those three download.
    func testR36AndR37AreR34AndR35WithTheNewWineX87HelperAndMoltenVK()
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    /// r36 and r37 are r34 and r35 with one rebuilt Wine and the newer x87 helper. The Wine adds patches 0032 to 0035,
    /// 0037 and 0043 to 0047: 0044 (AES-ECB decryption divided by zero, Astroneer, highball#912), 0045
    /// (HB_MF_SYSMEM_VIDEO=1, Drunken Goddess Reflux, highball#903), 0046 (a TCP socket's port read again under a content
    /// filter, highball#953) and 0047 (no wineserver assert when TCP sockets change state during a table read). The helper
    /// is athei's x87sidecar at 052944f with x87sidecar patch 0003, which Age of Empires IV's 0032 and 0043 need. Nothing
    /// else differs, not even the Steam browser defaults or the Direct3D 9 rule, so only those two download.
    func testR36AndR37AreR34AndR35WithTheNewWineAndX87Helper() throws {
            XCTAssertEqual(wine.sha256, "5b164caf057aa6900e95c5ed82c4c2723c432fdcd465a237e53ed41e20834db9")
            XCTAssertEqual(wine.size, 335_793_431)
                           "https://github.com/gauthierpiarrette/highball-engine/releases/download/engine-wine-11.0-20261225T104927Z-main-0043-0046-0047/engine-wine-11.0-20261225T104927Z-main-0043-0046-0047.tar.gz")
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1c12b238` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
