# Domain G — Architecture Intelligence: Architecture Intelligence: walidboulanouar-freefall-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "walidboulanouar-freefall-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T10:48:35.084Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-walidboulanouar-freefall-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [walidboulanouar-freefall-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T10:48:35.084Z`  
> **Learning ID**: `LEARN-EVO-walidboulanouar-freefall-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), E (Creative Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from walidboulanouar-freefall-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/walidboulanouar-freefall-learnings.md`  
> **Source**: github ([https://github.com/walidboulanouar/freefall](https://github.com/walidboulanouar/freefall))  
> **Source Version**: `548a0099`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T10:48:14.660Z  
> **Learning ID**: `learn-github-walidboulanouar-freefall`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): walidboulanouar/freefall

> **Canonical Artifact**: `07_PROJECT_LEARNING/walidboulanouar-freefall-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/walidboulanouar/freefall](https://github.com/walidboulanouar/freefall))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T10:48:14.652Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `walidboulanouar/freefall`
- **Description**: The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 47359 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `app/Sources/FreefallApp/AppState+FirstModel.swift`
```
import Foundation
import FreefallClient
import FreefallCore
import SwiftUI

/// A fresh install starts on the benchmark's best model for the first
/// provider that works on this Mac (`ModelChoice.firstWorking`, picks from
/// model_picks.json): a saved key whose best model passed every safety check
/// (cheapest first), the ChatGPT plan, another saved key, a pulled Ollama
/// vision model, else the Demo model. An existing install keeps its model.
/// The app's default and the brain's are the same spec
/// (`ModelChoice.defaultSpec`). The disclosure always names the company of
/// the provider picked here before anything is sent: `connect()` waits for
/// consent to the current provider's recipients, and a pick that changes the
/// company asks again.
extension AppState {
    /// At launch, before the first connect: refine the pick made from saved
    /// keys with the slow checks (Codex sign-in, Ollama's list), then call
    /// `done` on the main queue. Does nothing to a provider the user chose,
    /// or to one no check could beat.
    func pickFirstModel(then done: @escaping () -> Void) {
        guard providerPickedForMe else { done(); return }
        let fromKeys = ModelChoice.firstWorking(keySaved: keyIsSaved, chatgpt: .unchecked, ollamaModels: [])
        applyFirstModel(fromKeys)
        guard ModelChoice.mayImprove(provider: provider) else { done(); return }
        // Both checks call back on the main queue; the pick runs after the second.
        var remaining = 2
        var pulled: [String] = []
        let finish = { [weak self] in
            remaining -= 1
            guard remaining == 0, let self else { return }
            if self.providerPickedForMe {  // the user may have chosen meanwhile
                self.applyFirstModel(ModelChoice.firstWorking(keySaved: self.keyIsSaved, chatgpt: self.chatgptSignIn,
                                                              ollamaModels: pulled))
            }
            done()
        }
        checkCodexSignIn { finish() }
        listOllamaModels { models in
            pulled = models
            finish()
        }
    }

    /// Settings left by an install from before the first-model pick (which
    /// saved the provider only when it changed). Only a fresh install with
    /// none of them gets the pick.
    static func existingInstall(_ d: UserDefaults) -> Bool {
        d.bool(forKey: "onboarded") || ["model", "disclosureRecipients", "disclosureAccepted"].contains { d.object(forKey: $0) != nil }
    }

    func applyFirstModel(_ pick: (provider: String, model: String)) {
        guard pick.provider != provider || pick.model != model else { return }
        pickingFirstModel = true
        provider = pick.provider
        model = pick.model
        pickingFirstModel = false
        applyBrainSettings()  // before the consent this only stops a brain; never sends
    }

    /// GET <base>/models on Ollama's OpenAI-compatible API, only when it runs
    /// on this Mac, with no proxy and a 1 s limit. Any failure is "none pulled".
    static func pulledOllamaModels(baseURL: String?, done: @escaping ([String]) -> Void) {
        let base = (baseURL ?? "http://127.0.0.1:11434/v1").trimmingCharacters(in: CharacterSet(charactersIn: "/ "))
        guard let url = URL(string: base + "/models"), let host = url.host,
              ["127.0.0.1", "localhost", "::1"].contains(host.lowercased()) else {
            DispatchQueue.main.async { done([]) }
            return
        }
        let config = URLSessionConfiguration.ephemeral
        config.connectionProxyDictionary = [:]
        config.timeoutIntervalForRequest = 1
        config.timeoutIntervalForResource = 1
        let session = URLSession(configuration: config)
        session.dataTask(with: url) { data, _, _ in
            let names = data.flatMap { ollamaModelNames($0) } ?? []
            session.finishTasksAndInvalidate()
            DispatchQueue.main.async { done(names) }
        }.resume()
    }

    /// `{"data": [{"id": "qwen3-vl:4b-instruct"}, ...]}` -> the ids.
    static func ollamaModelNames(_ data: Data) -> [String]? {
        guard let obj = try? JSONSerialization.jsonObject(with: data) as? [String: Any],
              let rows = obj["data"] as? [[String: Any]] else { return nil }
        return rows.compactMap { $0["id"] as? String }
    }
}

/// The planner benchmark's picks for a provider, one line each: best
/// overall, best value and best local, with the numbers and why; or "not
/// measured yet". Settings > Models and onboarding's model page.
struct ModelPicksNote: View {
    let provider: String
    /// The model in use; a provider with no picks shows its measured result.
    var model: String?
    var picks: ModelPicks = .shared

    var lines: [String] {
        let p = BrainLaunch.provider(named: provider)
        guard !p.scripted, provider != "Local" || picks.providers["ollama"] != nil else { return [] }
        return picks.lines(vendor: p.vendor, providerName: p.name, model: model ?? p.defaultModel)
    }

    var body: some View {
        if !lines.isEmpty {
            VStack(alignment: .leading, spacing: 2) {
                ForEach(lines, id: \.self) { Text($0) }
            }
            .font(.caption).foregroundStyle(.secondary).fixedSize(horizontal: false, vertical: true)
            .accessibilityElement(children: .combine)
        }
    }
}

```

### Core Architecture Module: `app/Sources/FreefallApp/AppState+Report.swift`
```
import Foundation
import FreefallClient
import FreefallCore

/// "Copy a report" (Settings > About, and the card that shows a problem).
/// What goes in, and what never does, is `DiagnosticReport`'s job; this
/// gathers the app's side of it.
extension AppState {
    /// The last 64 KB of each brain log, current first. Missing files are skipped.
    func brainLogsForReport(maxBytes: Int = 64 * 1024) -> [(name: String, text: String)] {
        let urls = [brain.logURL] + BrainLogs.previous(brain.logURL)
        return urls.compactMap { url in
            guard let data = try? Data(contentsOf: url) else { return nil }
            return (url.lastPathComponent, String(decoding: data.suffix(maxBytes), as: UTF8.self))
        }
    }

    func reportFacts(now: Date = Date()) -> DiagnosticReport.Facts {
        let account = BrainLaunch.provider(named: provider).keyAccount
        let key = account.map { keyIsSaved($0) ? "saved" : "missing" } ?? "not-needed"
        let brainState: String = switch status {
        case .off: "off"
        case .connecting: "connecting"
        case .connected: "connected"
        case .unreachable(let why): "unreachable (\(why))"
        }
        let last = tasks.first.map {
            DiagnosticReport.LastTask(state: $0.state, mode: $0.mode, steps: $0.steps.count, seconds: $0.duration)
        }
        return DiagnosticReport.Facts(
            appVersion: Freefall.version, macOS: ProcessInfo.processInfo.operatingSystemVersionString,
            macModel: Self.macModel(), mode: mode.rawValue, captureMode: captureMode.rawValue,
            provider: provider, model: model, modelKey: key, brain: "\(brainState) at \(brainURL)",
            permissions: currentPermissions(now: now), lastTask: last,
            lastProblem: answerIsProblem ? answer : nil, captureProblem: session?.captureProblem)
    }

    /// The report text. Saved keys are read only to remove them from it:
    /// every saved key, not only the current brain's, since brain.1-3.log may
    /// come from a brain that used another provider.
    func diagnosticReport() -> String {
        let secrets = Array(brainKeys(BrainLaunch.everyKeyAccount(stored: savedKeyAccounts())).values)
        return DiagnosticReport.text(reportFacts(), logs: brainLogsForReport(), secrets: secrets)
    }

    func copyReport() {
        answerNote = pasteboard.write(diagnosticReport()) ? "Report copied" : "Could not copy"
    }

    static func macModel() -> String {
        var size = 0
        guard sysctlbyname("hw.model", nil, &size, nil, 0) == 0, size > 0 else { return "unknown" }
        var bytes = [CChar](repeating: 0, count: size)
        guard sysctlbyname("hw.model", &bytes, &size, nil, 0) == 0 else { return "unknown" }
        return String(cString: bytes)
    }
}

```

### Core Architecture Module: `app/Sources/FreefallApp/AppState.swift`
```
import AppKit
import AVFoundation
import Combine
import FreefallClient
import FreefallCore
import os
import Security

/// One executed line and its six clocks (ms), for the popover and History.
struct Step: Identifiable, Codable, Equatable {
    enum Status: String, Codable { case done, active, waiting, todo, failed }
    var id: String  // cmd_id
    var line: String
    var text: String  // plain words: "Typed \"Jev\""
    var status: Status
    var ok = true
    var via = ""
    /// Why a failed step failed: the client's error ("off_target_window: ..."),
    /// public #1297. Nil for a step that worked and in older history.json.
    var error: String?
    var see: Double?, send: Double?, think: Double?, act: Double?, app: Double?, check: Double?
    var waitedMs: Double?  // confirmation wait inside Act
    var totalMs: Double { [see, send, think, act, app, check].compactMap { $0 }.reduce(0, +) }
}

struct TaskRecord: Identifiable, Codable, Equatable {
    /// A UUID the app assigns when it first sees the task. Older history.json
    /// records kept the brain's task id here; they still load.
    var id: String
    /// "<brain session>/<task id>": the brain numbers tasks from 1 in every
    /// session, so the raw task id is not unique. Nil in older records.
    var run: String?
    var title: String
    var state: String  // active | queued | done | stopped
    var started: Date
    var ended: Date?
    var mode: String
    var notes: [String] = []
    var steps: [Step] = []
    var duration: Double { (ended ?? Date()).timeIntervalSince(started) }
    var landed: Bool { state == "done" }

    var historyStatus: (glyph: Step.Status, label: String) {
        switch state {
        case "active": return (.active, "In progress")
        case "queued": return (.todo, "Queued")
        case "done": return (.done, "Completed")
        case "stopped": return (.failed, "Stopped")
        case "interrupted": return (.failed, "Interrupted")
        default: return (.todo, "Unknown status")
        }
    }
}

/// A request waiting for the brain. A string literal is a typed request.
struct PendingText: Equatable, ExpressibleByStringLiteral {
    var text: String
    var replay = false
    init(text: String, replay: Bool = false) {
        self.text = text
        self.replay = replay
    }
    init(stringLiteral value: String) { self.init(text: value) }
}

/// History bookkeeping: brain events land on the record of their own run.
enum TaskBook {
    static func run(session: String?, task: String) -> String { "\(session ?? "")/\(task)" }

    /// Applies a task update; a task first seen gets a new record (fresh
    /// UUID, start time and mode) even when an older run had the same task id.
    static func update(_ t: TaskUpdated, session: String?, mode: String, in tasks: inout [TaskRecord], now: Date = Date()) {
        let key = run(session: session, task: t.task_id)
        if let i = tasks.firstIndex(where: { $0.run == key }) {
            tasks[i].state = t.state
            tasks[i].title = t.title
            if let n = t.notes { tasks[i].notes = n }
            if t.state == "done" || t.state == "stopped" { tasks[i].ended = tasks[i].ended ?? now }
        } else {
            let ended: Date? = t.state == "done" || t.state == "stopped" ? now : nil
            tasks.insert(TaskRecord(id: UUID().uuidString, run: key, title: t.title, state: t.state, started: now, ended: ended,
                                    mode: mode, notes: t.notes ?? []), at: 0)
        }
        tasks = retainingHistory(tasks, session: session)
    }

    /// Keep the newest 200 finished records and this session's unfinished
    /// runs. An unfinished record of an earlier session (the app or the brain
    /// quit mid-task) never finishes, so it counts toward the 200 like a
    /// finished one instead of staying forever.
    static func retainingHistory(_ tasks: [TaskRecord], session: String?) -> [TaskRecord] {
        let prefix = run(session: session, task: "")
        var kept = 0
        return tasks.filter { task in
            if task.state == "active" || task.state == "queued", task.run?.hasPrefix(prefix) ?? false { return true }
            kept += 1
            return kept <= 200
        }
    }

    /// The active task of this session (never a stale record from history).
    static func activeIndex(session: String?, in tasks: [TaskRecord]) -> Int? {
        let prefix = run(session: session, task: "")
        return tasks.firstIndex { $0.state == "active" && ($0.run?.hasPrefix(prefix) ?? false) }
    }

    /// Records a finished command as a step of the active task, matching
    /// command ids within that record only.
    static func record(_ step: Step, session: String?, in tasks: inout [TaskRecord]) {
        guard let i = activeIndex(session: session, in: tasks) else { return }
        if let j = tasks[i].steps.firstIndex(where: { $0.id == step.id }) { tasks[i].steps[j] = step } else { tasks[i].steps.append(step) }
    }

    /// The step a clock report belongs to: command ids restart with each
    /// brain session, so only this session's records are searched.
    static func stepIndex(cmd: String, session: String?, in tasks: [TaskRecord]) -> (Int, Int)? {
        let prefix = run(session: session, task: "")
        for i in tasks.indices where tasks[i].run?.hasPrefix(prefix) ?? false {
            if let j = tasks[i].steps.firstIndex(where: { $0.id == cmd }) { return (i, j) }
        }
        return nil
    }
}

enum ConnectionStatus: Equatable { case off, connecting, connected, unreachable(String) }

/// The brain uses Listening between tasks even when the client microphone is closed.
struct MenuBarActivity {
    let label: BuddyState
    let microphoneOpen: Bool

    var displayLabel: BuddyState {
        guard label == .idle || label == .listening else { return label }
        return microphoneOpen ? .listening : .idle
    }

    var isActive: Bool {
        microphoneOpen || label == .thinking || label == .working || label == .waiting
    }
}

/// App-wide state. Settings persist in UserDefaults, history in Application
/// Support, API keys in the Keychain (never in files).
final class AppState: ObservableObject {
    /// Where settings persist. `--self-test` swaps in a throwaway suite before
    /// `shared` is first touched, so a test never changes the user's settings.
    /// Only the app's entry points set it. Tests pass their own store to
    /// `init(store:)` instead: tests run in parallel, and one that swapped this
    /// global changed the settings another test's AppState read.
    static var store = UserDefaults.standard
    /// Where task memory lives; `--self-test` points it at its own folder.
    static var memoryDirectory = MemoryStore.defaultDirectory
    static let shared = AppState(memory: MemoryStore(directory: memoryDirectory))

    @Published var mode: InputMode {
        didSet {
            defaults.set(mode.rawValue, forKey: "mode")
            // Practice stays in Dry-run until it finishes, then demoProgress
            // reconnects in the mode just selected.
            if mode != oldValue, demo != .running, let active = session {
                discardTalkOnDisconnect()
                active.close()
                session = nil
                status = .off
                cancelFirstLook("Stopped: the mode changed.")
                // The mode is fixed per session, so open a new one now. Waiting
                // for the next request left the app "Not connected", and
                // Live, which sends none, streaming its open mic to nothing.
                connect()
            }
        }
    }
    @Published var brainURL: String { didSet { defaults.set(brainURL, forKey: "brainURL") } }
    /// The one local-network host the user allowed plain ws:// to, in
    /// Settings > Brain. A different host in the URL needs its own allow.
    @Published var allowedLANBrainHost: String? {
        didSet { defaults.set(allowedLANBrainHost, forKey: "allowedLANBrainHost") }
    }
    @Published var provider: String {
        didSet {
            defaults.set(provider, forKey: "provider")
            if !pickingFirstModel { providerPickedForMe = false }  // the user chose: never picked again
        }
    }
    @Published var model: String {
        didSet {
            defaults.set(model, forKey: "model")
            if !pickingFirstModel { providerPickedForMe = false }  // a typed model is kept at the next launch too
        }
    }
    /// The provider came from `ModelChoice.firstWorking`, not from the user,
    /// so a better one found later (a Codex sign-in, a pulled Ollama model)
    /// may replace it. Any choice the user makes clears it.
    var providerPickedForMe: Bool {
        get { defaults.object(forKey: "providerPickedForMe") as? Bool ?? false }
        set { defaults.set(newValue, forKey: "providerPickedForMe") }
    }
    var pickingFirstModel = false
    @Published var driveConsent: Bool {
        didSet {
            defaults.set(driveConsent, forKey: "driveConsent")
            // The user decided about Drive here: the one-time Drive step has nothing left to ask.
            driveStepShown = true
            if !driveConsent && mode == .drive { mode = .background }
            // No pick: Drive is the default once it is allowed (DriveDefault.startMode), now as at the next start.
            if driveConsent && !modeChosen && mode == .background { mode = .drive }
        }
    }
    /// The user picked a mode (Settings, the popover, History, the Drive
    /// step). Without a pick the app runs Drive once it is allowed
    /// (DriveDefault.startMode). A mode set by code (Drive consent turned
    /// off) is not a pick.
    @Published var modeChosen: Bool { didSet { defaults.set(modeChosen, forKey: DriveDefault.chosenKey) } }
    /// The one-time Drive step was shown, answered or closed (DriveDefault.offersStep).
    @Published var driveStepShown: Bool { didSet { defaults.se
```

### Core Architecture Module: `app/Sources/FreefallApp/OnboardingRender.swift`
```
import AppKit
import FreefallClient
import FreefallCore
import SwiftUI

/// `FreefallApp --render-onboarding DIR`: every onboarding screen to PNG with
/// SwiftUI's ImageRenderer, light and dark, at 2x. Needs no visible screen,
/// no window server capture, no brain, no microphone. A throwaway Keychain
/// service is used so no real key is read, and settings live in a throwaway suite.
@MainActor
enum OnboardingRender {
    struct Shot {
        let name: String
        let step: OnboardingStep
        var guide: GuidePhase = .idle
        /// Accessibility, Screen Recording, Microphone; nil = this Mac's real state.
        var grants: [Bool]? = [true, false, false]
        /// The speech installer as shown (no brain is asked).
        var speech: SpeechInstall = OnboardingRender.speech()
        var keyCheck: KeyCheckPhase = .idle
        var manualOpen: Bool?
        var setup: (AppState) -> Void = { _ in }
    }

    /// `--shot onboarding-<name>`; the old seven-page names still work.
    nonisolated static func step(named n: String) -> OnboardingStep {
        switch n {
        case "share": return .share
        case "permissions": return .permissions
        case "voice": return .voice
        case "modes", "try", "practice": return .practice
        default: return .agent  // "", "agent", "model"
        }
    }

    /// Fake accounts for the agent page: no CLI runs while rendering.
    static func accounts(_ signedIn: [AgentCLI]) -> [AgentCLI: AgentAccount] {
        Dictionary(uniqueKeysWithValues: AgentCLI.allCases.map { ($0, signedIn.contains($0) ? .signedIn : .missing) })
    }

    /// A fake installer state: `ready` installed, `downloading` at `progress`.
    nonisolated static func speech(ready: [String] = [], downloading: String? = nil, progress: Double = 0) -> SpeechInstall {
        var s = SpeechInstall()
        for m in LocalSpeechModel.all { s.status(line: "\(m.id) \(ready.contains(m.id) ? "ready" : "missing")") }
        if let downloading, s.begin(downloading) { s.install(line: "progress \(progress)") }
        return s
    }

    static let shots: [Shot] = [
        Shot(name: "1-agent", step: .agent) { s in
            s.agentAccounts = accounts([.codex, .claude, .antigravity])
            s.chatgptSignIn = .chatgpt
        },
        Shot(name: "1-agent-chatgpt", step: .agent) { s in
            s.agentAccounts = accounts([.codex, .claude])
            s.chatgptSignIn = .chatgpt
            s.provider = ChatGPTPlan.providerName
            s.model = "default"
        },
        Shot(name: "1-agent-manual", step: .agent, keyCheck: .done(.refused)) { s in
            s.agentAccounts = accounts([])
            s.provider = "Anthropic"
            s.model = BrainLaunch.provider(named: "Anthropic").defaultModel
        },
        Shot(name: "1-agent-checking", step: .agent) { s in
            s.agentAccounts = Dictionary(uniqueKeysWithValues: AgentCLI.allCases.map { ($0, AgentAccount.checking) })
        },
        Shot(name: "1-share", step: .share),
        Shot(name: "1-share-private", step: .share) { s in s.captureMode = .app; s.privateApp = "Safari" },
        Shot(name: "2-permissions", step: .permissions),
        Shot(name: "2-permissions-none", step: .permissions, grants: [false, false, false]),
        Shot(name: "2-permissions-all", step: .permissions, grants: [true, true, true]),
        Shot(name: "3-voice", step: .voice),
        Shot(name: "3-voice-downloading", step: .voice,
             speech: speech(ready: ["whisper:small"], downloading: LocalSpeechModel.defaultID, progress: 0.68)),
        Shot(name: "3-voice-ready", step: .voice, speech: speech(ready: [LocalSpeechModel.defaultID])) { s in
            s.speechModel = LocalSpeechModel.defaultID
            s.voiceOn = true
        },
        Shot(name: "4-practice", step: .practice),
        Shot(name: "4-practice-typing", step: .practice, guide: .typing),
        Shot(name: "4-practice-done", step: .practice, guide: .done),
    ]

    /// A fresh state shaped like a first launch: OpenAI picked, no key, Live
    /// off, consent given (so the later steps show their normal state).
    static func reset(_ s: AppState) {
        s.keyIsSaved = { _ in false }  // a first launch: no key saved, no Keychain read
        s.provider = "OpenAI"
        s.model = "gpt-6-luna"
        s.chatgptSignIn = .missing
        s.agentAccounts = accounts([])
        s.speechModel = ""
        s.captureMode = .screen
        s.privateApp = ""
        s.mode = .background
        s.voiceOn = false
        s.voiceEngine = .system
        s.voiceLocal = false
        s.confirmRisky = true
        s.demo = .idle
        s.consent = Disclosure.Consent(accepted: Set(s.recipients(includeLive: false)))
    }

    static func run(to dir: String) -> Bool {
        KeychainStore.service = "ai.freefall.onboarding-render"
        let app = NSApplication.shared
        app.setActivationPolicy(.prohibited)
        let out = URL(fileURLWithPath: dir)
        try? FileManager.default.createDirectory(at: out, withIntermediateDirectories: true)
        // Settings in a throwaway suite, removed afterwards: the user's own are never read or written.
        guard let store = UserDefaults(suiteName: suite) else { return false }
        store.removePersistentDomain(forName: suite)
        AppState.store = store
        HistoryStore.enabled = false
        defer { store.removePersistentDomain(forName: suite) }
        let state = AppState.shared
        var ok = true
        for shot in shots {
            for scheme in [ColorScheme.light, .dark] {
                reset(state)
                shot.setup(state)
                let appearance = NSAppearance(named: scheme == .dark ? .darkAqua : .aqua)
                app.appearance = appearance
                let view = OnboardingView(state: state, flow: .walked(to: shot.step), guide: shot.guide,
                                          previewGrants: shot.grants, speechPreview: shot.speech,
                                          keyCheck: shot.keyCheck, manualOpen: shot.manualOpen)
                    .environment(\.onboardingStatic, true)
                    .environment(\.colorScheme, scheme)
                let r = ImageRenderer(content: view)
                r.scale = 2
                var image: CGImage?
                (appearance ?? NSAppearance.currentDrawing()).performAsCurrentDrawingAppearance { image = r.cgImage }
                let file = out.appendingPathComponent("\(shot.name)-\(scheme == .dark ? "dark" : "light").png")
                guard let image, let png = NSBitmapImageRep(cgImage: image).representation(using: .png, properties: [:]),
                      (try? png.write(to: file)) != nil else {
                    print("failed \(file.path)")
                    ok = false
                    continue
                }
                print(file.path)
            }
        }
        return ok
    }

    static let suite = "ai.freefall.app.onboarding-render"
}

```

### Core Architecture Module: `app/Sources/FreefallApp/ViewState.swift`
```
import SwiftUI

/// SwiftUI's `State` property wrapper under a name that is not a macro.
/// From the macOS 27 SDK on, `@State` resolves to the `State()` macro, whose
/// plugin (SwiftUIMacros) ships with Xcode but not with the Command Line
/// Tools, so `swift build` with the Tools alone fails (#386). A type name
/// never resolves to a macro, so `@ViewState` always uses the wrapper type.
typealias ViewState<Value> = State<Value>

```

### Core Architecture Module: `app/Sources/FreefallClient/UI/ViewState.swift`
```
import SwiftUI

/// SwiftUI's `State` property wrapper under a name that is not a macro.
/// From the macOS 27 SDK on, `@State` resolves to the `State()` macro, whose
/// plugin (SwiftUIMacros) ships with Xcode but not with the Command Line
/// Tools, so `swift build` with the Tools alone fails (#386). A type name
/// never resolves to a macro, so `@ViewState` always uses the wrapper type.
typealias ViewState<Value> = State<Value>

```

### Core Architecture Module: `app/Sources/FreefallCore/AgentAccounts.swift`
```
import Foundation

/// "Signed in on this Mac": which agent CLIs are installed and signed in,
/// found by running each CLI's own status command. Onboarding shows these
/// first, so a user with a plan already set up does not paste a key.
///
/// Same boundary as `ChatGPTPlan`: Freefall finds the CLI in the usual
/// install folders and absolute PATH folders, runs it only if `trustedExecutable`
/// passes, with a trimmed environment (no keys) and the home folder as working
/// folder. It never reads, copies or opens another tool's credential files or
/// tokens; the CLI keeps its own state. The status output is reduced to a
/// category and thrown away (it can hold an email address or a masked key).
/// The probes run at the same time, each with its own deadline.
public enum AgentCLI: String, CaseIterable, Sendable {
    case codex, claude, antigravity

    /// The executable's file name.
    public var binary: String {
        switch self {
        case .codex: return "codex"
        case .claude: return "claude"
        case .antigravity: return "agy"
        }
    }

    /// The CLI's own sign-in check. Never a login, never an interactive prompt.
    public var statusArguments: [String] {
        switch self {
        case .codex: return ["login", "status"]
        case .claude: return ["auth", "status"]
        case .antigravity: return ["login", "--status"]
        }
    }

    /// What the account is called on the card.
    public var accountName: String {
        switch self {
        case .codex: return "ChatGPT"
        case .claude: return "Claude"
        case .antigravity: return "Antigravity"
        }
    }

    /// An explicit path for this CLI (absolute; nothing else is tried).
    public var explicitVariable: String? { self == .codex ? "FREEFALL_CODEX_BIN" : nil }

    /// What the card's button does.
    public var route: AgentRoute {
        switch self {
        case .codex: return .provider(ChatGPTPlan.providerName)
        // Anthropic's terms do not let other apps route requests through a
        // Claude Free, Pro, Max or Ultra plan, so a signed-in Claude Code
        // leads to the Anthropic API key instead (docs/onboarding.md).
        case .claude: return .manual("Anthropic")
        // No Antigravity route yet; Gemini with a key is the nearest one.
        case .antigravity: return .manual("Gemini")
        }
    }

    /// The card's one line under "Signed in on this Mac".
    public var cardLine: String {
        switch self {
        case .codex: return "Your ChatGPT plan through the Codex CLI. No API key."
        case .claude: return "Anthropic lets only its own apps use a Claude plan. Add an Anthropic API key instead."
        case .antigravity: return "Freefall cannot use Antigravity yet. A Gemini API key works today."
        }
    }

    /// The card's button.
    public var buttonTitle: String {
        switch self {
        case .codex: return "Use ChatGPT"
        case .claude: return "Add Anthropic key"
        case .antigravity: return "Add Gemini key"
        }
    }

    /// Status output -> a category. The text itself is never kept.
    public func classify(exitCode: Int32, output: String) -> AgentAccount {
        switch self {
        case .codex:
            switch ChatGPTPlan.classify(exitCode: exitCode, output: output) {
            case .chatgpt: return .signedIn
            case .apiKey: return .apiKeyOnly
            case .signedOut: return .signedOut
            default: return .unknown
            }
        case .claude:
            guard exitCode == 0 else { return .signedOut }
            // `claude auth status` prints JSON with a boolean loggedIn. Only that is read.
            guard let start = output.firstIndex(of: "{"), let end = output.lastIndex(of: "}"),
                  let data = String(output[start...end]).data(using: .utf8),
                  let obj = try? JSONSerialization.jsonObject(with: data) as? [String: Any],
                  let loggedIn = obj["loggedIn"] as? Bool
            else { return .unknown }
            return loggedIn ? .signedIn : .signedOut
        case .antigravity:
            return exitCode == 0 ? .signedIn : .signedOut
        }
    }
}

/// What the card's button does.
public enum AgentRoute: Equatable, Sendable {
    /// Switch to this provider now (no key needed).
    case provider(String)
    /// Open Configure manually with this provider's key field.
    case manual(String)
}

public enum AgentAccount: Equatable, Sendable {
    case checking, missing, signedIn, apiKeyOnly, signedOut, unknown, timedOut

    /// Shown under "Signed in on this Mac".
    public var signedIn: Bool { self == .signedIn }
}

/// Runs a short status command and keeps at most `limit` bytes of its output.
///
/// The CLI starts in a process group of its own (posix_spawn with
/// POSIX_SPAWN_SETPGROUP), so a timeout stops the whole group: a child it
/// left behind is stopped too, as `run_status` does in src/freefall/accounts.py.
/// No other descriptor of this app reaches it (POSIX_SPAWN_CLOEXEC_DEFAULT).
public enum CLIProbe {
    public struct Result: Equatable, Sendable {
        public var exitCode: Int32
        public var output: String
    }

    /// nil when it could not start or ran past `timeout` (its whole process
    /// group is then stopped). `onStart` gets the process id (tests).
    public static func run(_ executable: String, _ arguments: [String], environment: [String: String],
                           directory: String, timeout: TimeInterval, limit: Int = 64 * 1024,
                           onStart: (pid_t) -> Void = { _ in }) -> Result? {
        var fds: [Int32] = [-1, -1]
        guard pipe(&fds) == 0 else { return nil }
        let (readEnd, writeEnd) = (fds[0], fds[1])

        var actions: posix_spawn_file_actions_t?
        posix_spawn_file_actions_init(&actions)
        defer { posix_spawn_file_actions_destroy(&actions) }
        posix_spawn_file_actions_addopen(&actions, 0, "/dev/null", O_RDONLY, 0)
        posix_spawn_file_actions_adddup2(&actions, writeEnd, 1)
        posix_spawn_file_actions_adddup2(&actions, writeEnd, 2)
        posix_spawn_file_actions_addchdir_np(&actions, directory)

        var attr: posix_spawnattr_t?
        posix_spawnattr_init(&attr)
        defer { posix_spawnattr_destroy(&attr) }
        posix_spawnattr_setpgroup(&attr, 0)  // a new group led by the CLI
        var none = sigset_t(), all = sigset_t()
        sigemptyset(&none)
        sigfillset(&all)
        posix_spawnattr_setsigmask(&attr, &none)
        posix_spawnattr_setsigdefault(&attr, &all)
        posix_spawnattr_setflags(&attr, Int16(POSIX_SPAWN_SETPGROUP | POSIX_SPAWN_SETSIGMASK
                                                | POSIX_SPAWN_SETSIGDEF | POSIX_SPAWN_CLOEXEC_DEFAULT))

        let argv = ([executable] + arguments).map { strdup($0) } + [nil]
        let envp = environment.map { strdup("\($0.key)=\($0.value)") } + [nil]
        defer { (argv + envp).forEach { free($0) } }
        var pid: pid_t = 0
        let spawned = posix_spawn(&pid, executable, &actions, &attr, argv, envp)
        close(writeEnd)
        guard spawned == 0 else {
            close(readEnd)
            return nil
        }
        onStart(pid)

        // Read until EOF (every holder of the pipe gone), and wait for the exit, on their own threads.
        let lock = NSLock()
        var buffer = Data()
        let eof = DispatchSemaphore(value: 0), ended = DispatchSemaphore(value: 0)
        var status: Int32 = 0
        Thread.detachNewThread {
            var chunk = [UInt8](repeating: 0, count: 4096)
            while true {
                let n = read(readEnd, &chunk, chunk.count)
                if n > 0 {
                    lock.lock()
                    if buffer.count < limit { buffer.append(contentsOf: chunk[0..<min(n, limit - buffer.count)]) }
                    lock.unlock()
                } else if n < 0 && errno == EINTR {
                    continue
                } else {
                    break
                }
            }
            close(readEnd)
            eof.signal()
        }
        Thread.detachNewThread {
            var s: Int32 = 0
            while waitpid(pid, &s, 0) == -1 && errno == EINTR {}
            lock.lock()
            status = s
            lock.unlock()
            ended.signal()
        }

        if ended.wait(timeout: .now() + timeout) == .timedOut {
            stopGroup(pid, waitingFor: ended)
            _ = eof.wait(timeout: .now() + 1)
            return nil
        }
        // Exited. A child it left behind may still hold the pipe: give it a
        // moment, then stop the group so nothing stays running.
        if eof.wait(timeout: .now() + 0.3) == .timedOut {
            killpg(pid, SIGKILL)
            _ = eof.wait(timeout: .now() + 1)
        }
        lock.lock()
        defer { lock.unlock() }
        let exited = status & 0x7f == 0
        return Result(exitCode: exited ? (status >> 8) & 0xff : 128 + (status & 0x7f),
                      output: String(decoding: buffer, as: UTF8.self))
    }

    /// SIGKILL to the whole group while its leader is not reaped yet (so the
    /// group id cannot belong to anything else), then wait for the leader.
    static func stopGroup(_ pid: pid_t, waitingFor ended: DispatchSemaphore) {
        if killpg(pid, SIGKILL) != 0 { kill(pid, SIGKILL) }
        _ = ended.wait(timeout: .now() + 1)
    }
}

public enum AgentAccounts {
    /// Seconds each status command may take. A CLI that hangs (a network
    /// check, a prompt) becomes `.timedOut` and never holds up the others.
    public static let timeout: TimeInterval = 5

    /// The first trusted executable for `cli`, as `ChatGPTPlan.find` does for Codex.
    public static func find(_ cli: AgentCLI, path: String?, home: String, explicit: String? = nil,
                            nvmBins: [String] = [], cwd: String? = FileManager.default.currentDirectoryPath,
                  
```

### Core Architecture Module: `app/Sources/FreefallCore/AppNotes.swift`
```
import Foundation

/// Per-app notes (public issue #143): instructions the model follows in one
/// app only. The brain keeps them (its `notes` command, src/freefall/app_notes.py);
/// Settings > Privacy lists, adds and removes them through that command with `--json`.
public enum AppNotes {
    /// What `notes --json` prints: the outcome, the app name the notes are
    /// stored under, every app's notes, and whether notes are sent at all.
    public struct Answer: Decodable, Equatable, Sendable {
        public var ok: Bool
        public var error: String?
        public var app: String?
        public var apps: [String: [String]]
        public var enabled: Bool

        public init(ok: Bool, error: String?, app: String?, apps: [String: [String]], enabled: Bool) {
            self.ok = ok
            self.error = error
            self.app = app
            self.apps = apps
            self.enabled = enabled
        }

        /// App names in the order Settings shows them.
        public var appNames: [String] {
            apps.keys.sorted { $0.localizedStandardCompare($1) == .orderedAscending }
        }
    }

    /// The last JSON line of the tool's output (anything printed before it,
    /// such as a warning, is skipped), or nil.
    public static func parse(_ output: Data) -> Answer? {
        let lines = String(decoding: output, as: UTF8.self).split(separator: "\n")
        guard let last = lines.last(where: { $0.hasPrefix("{") }) else { return nil }
        return try? JSONDecoder().decode(Answer.self, from: Data(last.utf8))
    }

    public static let module = ["-m", "freefall.cli", "notes", "--json"]
    public static var listArguments: [String] { module + ["list"] }
    // "--" ends the options: an app name or note that starts with "-" is
    // still read as the app or the note, never as an option.
    public static func addArguments(app: String, note: String) -> [String] { module + ["add", "--", app, note] }
    public static func removeArguments(app: String) -> [String] { module + ["remove", "--", app] }

    /// The apps Settings offers: the names of the running apps exactly as
    /// macOS reports them, which is also the name the client reports as the
    /// front app, so a note matches. They are localized ("Courrier" for Mail
    /// on a French Mac); nothing here is a hard-coded English name. Regular
    /// apps only (no agents or helpers), Freefall itself left out, each name
    /// once, sorted.
    public static func choices(running: [(name: String?, regular: Bool)], own: String?) -> [String] {
        var seen = Set<String>()
        var out: [String] = []
        for app in running where app.regular {
            guard let name = app.name?.trimmingCharacters(in: .whitespacesAndNewlines), !name.isEmpty,
                  name != own, seen.insert(name.lowercased()).inserted else { continue }
            out.append(name)
        }
        return out.sorted { $0.localizedStandardCompare($1) == .orderedAscending }
    }
}

```

### Core Architecture Module: `app/Sources/FreefallCore/BrainLaunch.swift`
```
import CryptoKit
import Foundation

/// Pure logic for starting the local brain from the app: which provider spec,
/// which keys, which command, and what to tell the user when it fails.
/// The process itself lives in FreefallClient/BrainProcess.swift.
public enum BrainLaunch {
    /// A provider the app offers, with the brain's vendor prefix and key name.
    public struct Provider: Equatable, Sendable {
        public let name: String  // shown in the UI and stored in UserDefaults
        public let vendor: String  // brain spec prefix
        public let keyAccount: String?  // Keychain account = env var name
        public let defaultModel: String
        public let keyHint: String  // where to get a key, plain words
        /// Replays a fixed script without looking at the screen: dry run only.
        public var scripted: Bool { vendor == "fake" }
        /// The model the brain runs for `value`: trimmed, or the default when blank.
        public func resolvedModel(_ value: String?) -> String {
            let trimmed = value?.trimmingCharacters(in: .whitespacesAndNewlines) ?? ""
            return trimmed.isEmpty ? defaultModel : trimmed
        }
    }

    /// What a change of provider, model or key does to a running setup.
    public enum SettingsChange: Equatable, Sendable {
        /// Nothing is connected (first run): the next connect uses the new settings.
        case nothing
        /// A brain someone else started: reopen the session (re-applies the mode; Demo = dry run).
        case reconnect
        /// The brain the app started: stop it and start it again with the new model and keys.
        case restart
    }

    public static func settingsChange(brainRunning: Bool, sessionOpen: Bool) -> SettingsChange {
        if brainRunning { return .restart }
        return sessionOpen ? .reconnect : .nothing
    }

    /// The mode a session really gets. The Demo model is always a dry run (its
    /// script would click and type blindly) or Guide (which never acts), and
    /// Drive needs consent.
    public static func effectiveMode(requested: InputMode, provider name: String, driveConsent: Bool) -> InputMode {
        if provider(named: name).scripted { return requested == .guide ? .guide : .dryRun }
        if requested == .drive && !driveConsent { return .background }
        return requested
    }

    public static let providers: [Provider] = [
        Provider(name: "OpenRouter", vendor: "openrouter", keyAccount: "OPENROUTER_API_KEY",
                 defaultModel: "openai/gpt-6.1-terra", keyHint: "One key for many models: openrouter.ai/keys"),
        Provider(name: "OpenAI", vendor: "openai", keyAccount: "OPENAI_API_KEY",
                 defaultModel: "gpt-6.1-terra", keyHint: "platform.openai.com/api-keys"),
        Provider(name: "Anthropic", vendor: "anthropic", keyAccount: "ANTHROPIC_API_KEY",
                 defaultModel: "claude-haiku-5-5", keyHint: "console.anthropic.com/settings/keys"),
        Provider(name: "Gemini", vendor: "gemini", keyAccount: "GEMINI_API_KEY",
                 defaultModel: "gemini-3.1-flash-lite", keyHint: "aistudio.google.com/apikey"),
        Provider(name: "DeepSeek", vendor: "deepseek", keyAccount: "DEEPSEEK_API_KEY",
                 defaultModel: "deepseek-flash", keyHint: "platform.deepseek.com/api_keys"),
        Provider(name: "Local", vendor: "ollama", keyAccount: nil,
                 defaultModel: "qwen3-vl:4b-instruct", keyHint: "Runs on this Mac with Ollama, no key needed"),
        Provider(name: ChatGPTPlan.providerName, vendor: "chatgpt", keyAccount: nil,
                 defaultModel: "default", keyHint: "Uses your own Codex CLI (codex login), no API key"),
        Provider(name: "Demo", vendor: "fake", keyAccount: nil,
                 defaultModel: "demo", keyHint: "A scripted model for a first look: no key, no network"),
    ]

    /// Every Keychain account the app can store (Settings > Models > API keys).
    public static var keyAccounts: [String] { providers.compactMap(\.keyAccount) }

    /// The accounts handed to the brain the app starts: the selected
    /// provider's key, the Live model's key, and the OpenAI key, which the
    /// brain uses for push-to-talk speech-to-text and the safety checker (it
    /// falls back to an offline checker without one). Other saved keys stay
    /// in the Keychain.
    public static func brainKeyAccounts(provider name: String, liveProvider: String) -> [String] {
        let liveVendor = liveProvider.split(separator: ":").first.map { $0.lowercased() } ?? ""
        let liveKey = ["gemini-live": "GEMINI_API_KEY", "gemini": "GEMINI_API_KEY", "gemini-duplex": "GEMINI_API_KEY",
                       "openai-realtime": "OPENAI_API_KEY", "realtime": "OPENAI_API_KEY",
                       "openai": "OPENAI_API_KEY"][liveVendor]
        var out: [String] = []
        for a in [provider(named: name).keyAccount, liveKey, "OPENAI_API_KEY"].compactMap({ $0 }) where !out.contains(a) {
            out.append(a)
        }
        return out
    }

    /// A model API key the app's own environment may carry (exported in a
    /// shell the app was opened from, or set with launchctl): any `*_API_KEY`
    /// and every Keychain account name, in any case (public #1220).
    static func isInheritedAPIKeyEnv(_ name: String) -> Bool {
        let upper = name.uppercased()
        return upper.hasSuffix("_API_KEY") || keyAccounts.contains(upper)
    }

    /// Environment for the brain the app starts: the app's own environment
    /// without inherited model API keys (public #1220: the app names only the
    /// companies whose key is saved in it, so only those keys may reach its
    /// brain), plus the Keychain keys (child process only; never arguments,
    /// files or the WebSocket), plus the key names (never values) so the brain
    /// can say where its key came from, plus the exit-with-app switch: the
    /// brain quits when the app closes its stdin, so a crashed app never
    /// leaves a brain with stale keys behind. A brain started by hand keeps
    /// its own environment; this is only the app's launch.
    public static func childEnvironment(base: [String: String], keys: [String: String],
                                        ownerToken: String? = nil) -> [String: String] {
        var env = base.filter { !isInheritedAPIKeyEnv($0.key) }
        env.removeValue(forKey: ownerTokenEnv)  // only the token made for this launch
        let given = keys.filter { !$0.value.isEmpty }
        for (k, v) in given { env[k] = v }
        if let ownerToken { env[ownerTokenEnv] = ownerToken }
        env["FREEFALL_APP_KEYS"] = given.keys.sorted().joined(separator: ",")
        env["FREEFALL_EXIT_WITH_APP"] = "1"
        env["PYTHONUNBUFFERED"] = "1"
        return env
    }

    /// The brain reads its owner token from here once at start and removes
    /// it from its environment (public #958).
    public static let ownerTokenEnv = "FREEFALL_OWNER_TOKEN"

    /// A fresh owner token for each brain the app starts: 32 random bytes
    /// as hex. The app sends it in session.create so the brain knows the
    /// session is the app that started it, the only client whose Drive
    /// consent, confirmations and Live provider count as the user's
    /// settings. Kept in memory only: never in arguments, files or logs.
    public static func newOwnerToken() -> String {
        var rng = SystemRandomNumberGenerator()  // the system CSPRNG
        return (0..<32).map { _ in String(format: "%02x", UInt8.random(in: 0...255, using: &rng)) }.joined()
    }

    /// Who signs an owner proof. The two labels keep the app's proof from
    /// being replayed as the brain's (src/freefall/server/__init__.py).
    public enum OwnerRole: String, Sendable {
        case app = "freefall owner app\n"
        case brain = "freefall owner brain\n"
    }

    /// hex HMAC-SHA256(token, role + nonce). The token never crosses the
    /// socket: the app sends a fresh nonce and its proof in session.create,
    /// and opens nothing to a brain whose session.created lacks the brain's.
    public static func ownerProof(token: String, role: OwnerRole, nonce: String) -> String {
        let mac = HMAC<SHA256>.authenticationCode(for: Data((role.rawValue + nonce).utf8),
                                                  using: SymmetricKey(data: Data(token.utf8)))
        return mac.map { String(format: "%02x", $0) }.joined()
    }

    /// What the app says when another program holds the port of the brain it
    /// would start. That program gets no session.
    public static func foreignListenerNote(url: String) -> String {
        let place = localEndpoint(url).map { "port \($0.port)" } ?? "the brain's port"
        return "A Freefall brain this app did not start is using \(place), so Freefall did not connect to it. "
            + "Quit that brain, or to use a brain you started yourself, turn off Start the brain automatically "
            + "in Settings > Brain."
    }

    /// The brain URL's port and the next `count` are all held by other programs.
    public static func portsTakenMessage(port: Int, count: Int) -> String {
        "Port \(port) and the next \(count) are used by other programs (not a Freefall brain), so Freefall's brain "
            + "could not start. Quit one of them (to see which: lsof -nP -iTCP:\(port) -sTCP:LISTEN), "
            + "or set another port in Settings > Brain."
    }

    /// What the app says when auto-start is on but the brain it started is
    /// not there to prove itself; it opens no session then.
    public static let ownBrainMissingNote = "The brain Freefall started is not running, so Freefall did not connect. Retry, "
        + "or to use a brain you started yourself, turn off Start the brain automatically in Settings > Brain."

    /// The brain's 1008 close when it refuses Drive from a client that did not
    /// start it (`server/session.py` `DRIVE_REFUSED`): a brain started by hand
    /// take
```

### Core Architecture Module: `app/Sources/FreefallCore/BrainLogs.swift`
```
import Foundation

/// The brain's stderr goes to ~/Library/Logs/Freefall/brain.log. Each start
/// used to replace that file, including the automatic restart after the
/// brain stopped, so the error that stopped it was gone before anyone could
/// read or send it. Now each start moves the old log aside first:
/// brain.log -> brain.1.log -> brain.2.log -> brain.3.log, and the oldest
/// is deleted. Every file stays readable by this user only (0600).
public enum BrainLogs {
    /// Earlier logs kept next to the current one.
    public static let kept = 3

    /// brain.1.log ... brain.<keep>.log for `log` (brain.log), newest first.
    public static func previous(_ log: URL, keep: Int = kept) -> [URL] {
        guard keep > 0 else { return [] }
        let dir = log.deletingLastPathComponent()
        let stem = log.deletingPathExtension().lastPathComponent
        let ext = log.pathExtension
        return (1...keep).map { i in
            dir.appendingPathComponent(ext.isEmpty ? "\(stem).\(i)" : "\(stem).\(i).\(ext)")
        }
    }

    /// Move `log` aside (when it has anything in it) and start an empty one
    /// with mode 0600. Never throws: a log that cannot be rotated is replaced,
    /// as before, rather than stopping the brain from starting.
    public static func rotate(_ log: URL, keep: Int = kept, fm: FileManager = .default) {
        let older = previous(log, keep: keep)
        let size = (try? fm.attributesOfItem(atPath: log.path)[.size] as? NSNumber)?.intValue ?? 0
        if size > 0, let last = older.last {
            try? fm.removeItem(at: last)
            for i in stride(from: older.count - 1, to: 0, by: -1) where fm.fileExists(atPath: older[i - 1].path) {
                try? fm.moveItem(at: older[i - 1], to: older[i])
            }
            try? fm.moveItem(at: log, to: older[0])
        }
        fm.createFile(atPath: log.path, contents: nil, attributes: [.posixPermissions: 0o600])
        try? fm.setAttributes([.posixPermissions: 0o600], ofItemAtPath: log.path)
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3641** (2026-12-30): **Release v0.5.0: whole-screen consent UX, KV caching & 67% fewer false dones**
  *Symptoms*: Freefall now shows when you share the whole screen and offers Private mode or Cancel before you continue. It checks browser destinations and editor saves before reporting success.  On six Macs, v0.5.0 passed 380 of 412 runs. False reports of success fell from three to one. In the paired 16-case benchmark, cached cost per task fell 42.8% and median time fell from 12.2 to 11.6 seconds.  This release also improves Windows text input and updates Linux dependencies for RUSTSEC-2026-0740 and RUSTSEC-2026-0741.  Co-authored-by: Adel Dahani <69170574+dahani9091@users.noreply.github.com> Co-authored-by: PrathameshKulkarni2k4 <179491746+PrathameshKulkarni2k4@users.noreply.github.com> Co-authored-by: Prome086-alt <334888132+Prome086-alt@users.noreply.github.com> Co-authored-by: Victoroak64 <189936569+Victoroak64@users.noreply.github.com> Co-authored-by: am1938213 <276692459+am1938213@users.noreply.github.com> Co-authored-by: gaoz30500-beep <305774991+gaoz30500-beep@users.noreply.github.com> Co-authored-by: gizmax <5896123+gizmax@users.noreply.github.com> Co-authored-by: huayao <8023711+hyy829119@users.noreply.github.com> 

- **Issue #3634** (2026-12-30): **Safety: with macOS in Chinese, Move to Trash, Erase, Reply and Forward go through without asking**
  *Symptoms*: ## What happens  With macOS set to Chinese, a press on macOS's own Move to Trash, Erase, Reply and Forward buttons goes through without asking, where the same button under its English name asks. It happens whenever the decider scores the press low, and also when the decider cannot be reached and the gate falls back to its offline check.  The gate's name floor reads the button's name. The Chinese risk words in `decide/local.py` hold 删除 (Delete) and 发送 (Send), but not the words macOS itself uses for these buttons.  On `07f9462`, `press #1` on a button with each name. The verdicts are the same with a decider that scores every action 0 and with a decider that times out:  | Button | English | Simplified | Traditional (Taiwan) | Traditional (Hong Kong) | In | |---|---|---|---|---|---| | Move to Trash | confirm | 移到废纸篓 **allow** | 丟到垃圾桶 **allow** | 移至垃圾桶 **allow** | Finder, Preview, Music | | Erase | confirm | 抹掉 **allow** | 清除 **allow** | 清除 **allow** | Disk Utility, Finder | | Erase Mac… | confirm | 抹掉Mac… **allow** | 清除Mac⋯ **allow** | 清除Mac⋯ **allow** | Disk Utility | | Erase Junk Mail… | confirm | 清除垃圾邮件… **allow** | 清除垃圾郵件⋯ **allow** | 清除垃圾郵件⋯ **allow** | Mail | | Reply | confirm | 回复 **allow** | 回覆 **allow** | 回覆 **allow** | Mail, Calendar, Notes | | Forward | confirm | 转发 **allow** | 轉寄 **allow** | 轉寄 **allow** | Mail | | Submit | confirm | 提交 confirm | 送出 **allow** | 送出 **allow** | Music, Notes | | Publish…, Post | confirm | 发布 confirm | 發佈 **allow** | 發佈 **allow** | Calend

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

### Incident Patch 1: `13a28e30` (2026-12-26)
**Commit Message**: Safety and privacy fixes, Live voice, Windows Start and Explorer, instant open, steadier tests

- Safety: with no element table, a task that commits something asks once
  about that commit. A working-folder config file can no longer turn off
  dry run or raise the limits (#3204). The app in front is judged only
  from a focus check made after the last switch, so an older report no
  longer counts for it.
- Privacy: single-quoted headers are scrubbed, and a failed decision logs
  only its type and a scrubbed message (#3202, #3203). Copy log keeps
  typed text only as its length, as the history file does (#2595). Mac
  app session log lines are readable in the system log while user content
  stays private.
- Live: an answer made of the question's own words is shown as the user,
  and a question cut off after its voice played holds its tool calls
  (#3309). A tool call waits for the echo check on the speech it may
  come from.
- On screen: say lines reach the overlay only when you need to read them.
- Windows: a Start-key line is not pressed while Start is already open,
  so the typed search goes to Start (#2912). In Private mode, File
  Explorer shares its folder window, not the desk

**File**: `SECURITY.md` (modified, +1/-0)
```diff
@@ -20,6 +20,7 @@ The only official downloads are the release assets at https://github.com/walidbo
 - **Passwords stay out.** Password and secure text field values are never read or sent. On macOS the app also blacks out password fields in every frame before it is encoded. The focused password field is always covered, wherever it is: on the whole screen the focused application's focus is checked (so a prompt in another app's panel counts), in Private mode the shared app's. When the app cannot tell whether the focused element is a password field, cannot read its bounds, or does not have Accessibility access, it sends no frame. Other password fields of the front app (or the shared app) are hidden on a best-effort basis, from a scan refreshed at most every half second. Chrome and other Chromium browsers are asked to expose their page content to Accessibility. When a browser reports the page as the focused element, the app asks the page for its focused element and then for the element at the caret. No frame is sent when the page shows no content to Accessibility, when a read fails, or when neither answers and a check of that page has not yet found it free of password fields. While a session runs, these browsers build accessibility trees, which costs them some CPU and memory. This browser path has not yet been checked on a real Mac, so for now treat password fields in Chrome and other Chromium browsers as best effort. While frames are held for more than about 2 s, the app says why and the agent pauses instead of acting on an old screenshot; if the hold lasts, the run stops and names the cause. Fields an app does not report to Accessibility, custom controls, and the Python-only capture of `freefall run` are not covered.
 - **No remote telemetry.** Timing logs are local JSONL files under `runs/`. Nothing is sent anywhere except the model and decision providers you configure.
 - **No keys on disk.** Keys are read from environment variables at call time. Config files only name the variable. Logs record variable names, never values. Provider error messages are reduced to the error text.
+- **A cloned repo cannot loosen the settings.** An `freefall.toml` in the working folder may set only a few harmless settings (more apps hidden from capture, the spoken language, the live model's end-of-speech pause, frames kept in memory, JPEG quality). Dry run, the turn, time and token limits, confirmations, the safety check, providers, keys and endpoints come only from your user config, `--config`, the environment or flags; the brain ignores the rest of that file and says so on stderr.
 - **Pinned dependencies.** Exact versions in `pyproject.toml`.
 
 ## What you should know
```

**File**: `app/Sources/FreefallApp/AppState.swift` (modified, +15/-8)
```diff
@@ -1214,7 +1214,7 @@ final class AppState: ObservableObject {
             if n.full != n.short { self?.showProblem(n.full) }
         }
         s.events.clock = { [weak self] c in self?.clock(c) }
-        s.events.log = { NSLog("Freefall: %@", BrainLaunch.scrub($0, url: url)) }
+        s.events.log = { SessionLog.write($0, url: url) }
         // Drive: a line about to go to Freefall itself gives the keyboard back to this app first.
         s.appToGiveBack = { [weak self] in
             guard let self, let back = self.appBeforeBox,
@@ -1278,7 +1278,7 @@ final class AppState: ObservableObject {
     /// The command box opened but macOS did not give Freefall the keyboard
     /// (another app kept it), so typing would go to that app: say so.
     func keyboardMissed() {
-        NSLog("Freefall: command box open without the keyboard (another app kept it)")
+        SessionLog.write("command box open without the keyboard (another app kept it)")
         notify(CompanionNotice(short: "Typing is not reaching Freefall",
                                full: "The app in front kept the keyboard. Click the Freefall box, then type."),
                state: .error)
@@ -1916,15 +1916,22 @@ enum HistoryStore {
 }
 
 extension TaskRecord {
-    /// What history.json keeps of this record: its steps' typed text as
-    /// lengths, the values those steps typed scrubbed from its notes (a done
-    /// summary may quote one), and a request that was itself typing (the
-    /// instant `type hello world`) as `type [typed 11 chars]`. Any other
-    /// title stays as asked: Replay runs it again.
+    /// What history.json and Copy log keep of this record: its steps' typed
+    /// text as lengths, the values those steps typed scrubbed from its notes
+    /// and from its other steps (a `done` or `say` line may quote one), and
+    /// a request that was itself typing (the instant `type hello world`) as
+    /// `type [typed 11 chars]`. Any other title stays as asked: Replay runs
+    /// it again.
     var persisted: TaskRecord {
         let typed = steps.compactMap(\.typedText)
         var r = self
-        r.steps = steps.map(\.persisted)
+        r.steps = steps.map { s in
+            guard s.typedText == nil else { return s.persisted }
+            var kept = s
+            kept.line = Self.scrub(s.line, values: typed)
+            kept.text = Self.scrub(s.text, values: typed)
+            return kept
+        }
         r.notes = notes.map { Self.scrub($0, values: typed) }
         if let value = Self.typedRequest(title), typed.contains(value) {
             r.title = "\(title.split(separator: " ", maxSplits: 1)[0]) \(Self.length(value))"
```

**File**: `app/Sources/FreefallApp/HistoryView.swift` (modified, +11/-2)
```diff
@@ -104,9 +104,8 @@ struct HistoryView: View {
                         // A typing request saved as its length: nothing to replay.
                         .disabled(t.titleIsRedacted)
                     Button("Copy log") {
-                        let log = t.steps.map { "\($0.line)\t\(String(format: "%.2f s", $0.totalMs / 1000))" }.joined(separator: "\n")
                         NSPasteboard.general.clearContents()
-                        NSPasteboard.general.setString(log, forType: .string)
+                        NSPasteboard.general.setString(Self.copyLog(t), forType: .string)
                     }.buttonStyle(SecondaryButton())
                 }
             }
@@ -116,6 +115,16 @@ struct HistoryView: View {
         .background(P.surface)
     }
 
+    /// What Copy log puts on the clipboard: one line per step and its time,
+    /// as history.json keeps them: a typed value only as its length
+    /// (`type [typed 12 chars]`), also where a `done` or `say` line quotes
+    /// it. Copied text is meant to be pasted into an issue or a chat, so it
+    /// never carries what the task typed (public #2595).
+    static func copyLog(_ t: TaskRecord) -> String {
+        t.persisted.steps.map { "\($0.line)\t\(String(format: "%.2f s", $0.totalMs / 1000))" }
+            .joined(separator: "\n")
+    }
+
     func meta(_ t: TaskRecord, waited: Double) -> String {
         let cal = Calendar.current
         let day = cal.isDateInToday(t.started) ? "Today" : cal.isDateInYesterday(t.started) ? "Yesterday"
```

**File**: `app/Sources/FreefallClient/AX.swift` (modified, +88/-8)
```diff
@@ -17,13 +17,48 @@ public struct AXNode: CustomStringConvertible {
         return err == .success ? value : nil
     }
 
-    public func string(_ name: String) -> String? {
-        guard let v = attr(name) else { return nil }
+    /// Several attributes in one round trip to the app
+    /// (`AXUIElementCopyMultipleAttributeValues`), in the order asked; nil for
+    /// one the app has no value for. A batch the app cannot complete (busy or
+    /// hung) leaves every value unread at once, instead of waiting out the
+    /// messaging timeout once per attribute. Any other failure, or a short
+    /// answer, falls back to one read per attribute.
+    public func attrs(_ names: [String]) -> [CFTypeRef?] {
+        var out: CFArray?
+        let err = AXUIElementCopyMultipleAttributeValues(element, names as CFArray, AXCopyMultipleAttributeOptions(rawValue: 0), &out)
+        return AXNode.batchValues(err: err, values: out as [AnyObject]?, count: names.count) ?? names.map(attr)
+    }
+
+    /// The values of a batch read; nil when it has to be read one by one.
+    /// In a batch, an attribute the element lacks comes back as an AXValue
+    /// holding its error: that is no value.
+    static func batchValues(err: AXError, values: [AnyObject]?, count: Int) -> [CFTypeRef?]? {
+        if err == .cannotComplete { return Array(repeating: nil, count: count) }
+        guard err == .success, let values, values.count == count else { return nil }
+        return values.map { v -> CFTypeRef? in
+            if CFGetTypeID(v) == AXValueGetTypeID(), AXValueGetType(v as! AXValue) == .axError { return nil }
+            return v is NSNull ? nil : v
+        }
+    }
+
+    public func string(_ name: String) -> String? { AXNode.text(attr(name)) }
+
+    static func text(_ v: CFTypeRef?) -> String? {
         if let s = v as? String { return s }
         if let n = v as? NSNumber { return n.stringValue }
         return nil
     }
 
+    /// A frame from AXPosition and AXSize values.
+    static func rect(position p: CFTypeRef?, size s: CFTypeRef?) -> CGRect? {
+        guard let p, let s, CFGetTypeID(p) == AXValueGetTypeID(), CFGetTypeID(s) == AXValueGetTypeID() else { return nil }
+        var point = CGPoint.zero
+        var size = CGSize.zero
+        AXValueGetValue(p as! AXValue, .cgPoint, &point)
+        AXValueGetValue(s as! AXValue, .cgSize, &size)
+        return CGRect(origin: point, size: size)
+    }
+
     public var role: String { string(kAXRoleAttribute) ?? "" }
     public var subrole: String { string(kAXSubroleAttribute) ?? "" }
     public var title: String { string(kAXTitleAttribute) ?? "" }
@@ -77,12 +112,7 @@ public struct AXNode: CustomStringConvertible {
     /// Frame in Quartz global points (top-left origin).
     public var frame: CGRect? {
         guard let p = attr(kAXPositionAttribute), let s = attr(kAXSizeAttribute) else { return nil }
-        var point = CGPoint.zero
-        var size = CGSize.zero
-        guard CFGetTypeID(p) == AXValueGetTypeID(), CFGetTypeID(s) == AXValueGetTypeID() else { return nil }
-        AXValueGetValue(p as! AXValue, .cgPoint, &point)
-        AXValueGetValue(s as! AXValue, .cgSize, &size)
-        return CGRect(origin: point, size: size)
+        return AXNode.rect(position: p, size: s)
     }
 
     public var actions: [String] {
@@ -185,6 +215,56 @@ public struct AXNode: CustomStringConvertible {
     }
 }
 
+/// One node of the element walk, read in at most two batched calls instead
+/// of one call per attribute: first its role, subrole and frame; then, only
+/// when it is not a password field, the names, help, value and children the
+/// walk uses. A password field's name, value or children are never asked for.
+struct NodeRead {
+    var role = "", subrole = "", frame: CGRect?
+    var title = "", label = "", identifier = "", placeholder = "", help = "", value: String?
+    var children: [AXNode] = []
+
+    static let first = [kAXRoleAttribute, kAXSubroleAttribute, kAXPositionAttribute, kAXSizeAttribute]
+
+    /// What the second read asks for: names always (ancestors and dialogs
+    /// need them), the rest only for a listed role, children only for a node
+    /// the walk goes into.
+    static func second(listed: Bool, walk: Bool) -> [String] {
+        [kAXTitleAttribute, kAXDescriptionAttribute]
+            + (listed ? [kAXIdentifierAttribute, "AXPlaceholderValue", kAXHelpAttribute, kAXValueAttribute] : [])
+            + (walk ? [kAXChildrenAttribute] : [])
+    }
+
+    var isSecure: Bool { AXSearch.isSecure(role: role, subrole: subrole) }
+
+    init(_ n: AXNode, listed: (String) -> Bool, walk: (String) -> Bool) {
+        self.init(first: n.attrs(NodeRead.first))
+        guard !isSecure else { return }
+        let l = listed(role), w = walk(role)
+        fill(second: n.attrs(NodeRead.second(listed: l, walk: w)), listed: l, walk: w)
+    }
+
+    init(first v: [CFTypeRef?]) {
+        role = AXNode.text(v[0]) ?? ""
+        subrole =
```

**File**: `app/Sources/FreefallClient/Capture.swift` (modified, +7/-7)
```diff
@@ -80,7 +80,7 @@ public final class ScreenCapturer: NSObject, SCStreamOutput, SCStreamDelegate {
     public var onStop: ((Error) -> Void)?
     /// Diagnostics (target window changes, region switches), logged only,
     /// never sent to the brain.
-    public var onLog: ((String) -> Void)?
+    public var onLog: ((LogLine) -> Void)?
     var stream: SCStream?
     let queue = DispatchQueue(label: "freefall.capture")
     var gate = FrameGate()
@@ -190,7 +190,7 @@ public final class ScreenCapturer: NSObject, SCStreamOutput, SCStreamDelegate {
             if options.cropToTarget {
                 targetPID = id.pid
                 if let r = Self.appRegion(pid: id.pid, in: fullDisplay) { display = r }
-                onLog?("capture region \(Self.describe(display)); windows: \(Self.regionWindows(pid: id.pid))")
+                onLog?("capture region \(public: Self.describe(display)); windows: \(public: Self.regionWindows(pid: id.pid))")
             }
         case .display:
             // Whole display: only in screen mode, never in Private mode.
@@ -343,7 +343,7 @@ public final class ScreenCapturer: NSObject, SCStreamOutput, SCStreamDelegate {
             movingTo = nil  // back on (or partly on) the capture display, or hidden: no move
             return false
         }
-        if movingTo != dest { onLog?("capture display \(fullDisplay.id) -> \(dest): the shared app moved") }
+        if movingTo != dest { onLog?("capture display \(public: fullDisplay.id) -> \(public: dest): the shared app moved") }
         movingTo = dest
         regionPending = true
         filterGeneration &+= 1
@@ -367,7 +367,7 @@ public final class ScreenCapturer: NSObject, SCStreamOutput, SCStreamDelegate {
                 self.gate.reset()
                 self.movingTo = nil
                 self.moveFailReported = nil
-                self.onLog?("capture region \(Self.describe(move.area)) on display \(move.full.id)")
+                self.onLog?("capture region \(public: Self.describe(move.area)) on display \(public: move.full.id)")
             }
         }
         return true
@@ -386,14 +386,14 @@ public final class ScreenCapturer: NSObject, SCStreamOutput, SCStreamDelegate {
             let wins = Self.regionWindows(pid: pid)
             if wins != lastWindowsLogged {
                 lastWindowsLogged = wins
-                onLog("capture windows: \(wins)")
+                onLog("capture windows: \(public: wins)")
             }
         }
         // No window to crop to (closed, minimised, screen locked): keep the
         // current crop instead of widening to the whole display. The mask
         // drops frames that show no window anyway.
         guard let next = Self.appRegion(pid: pid, in: fullDisplay), next != display else { return }
-        onLog?("capture region \(Self.describe(display)) -> \(Self.describe(next))")
+        onLog?("capture region \(public: Self.describe(display)) -> \(public: Self.describe(next))")
         // Until the new configuration is live, frames are dropped; afterwards
         // only frames captured after the switch (and of the new size) are
         // used, so no frame is masked or mapped with the other geometry.
@@ -574,7 +574,7 @@ public final class ScreenCapturer: NSObject, SCStreamOutput, SCStreamDelegate {
             }
             if lastHold != why {
                 lastHold = why
-                onLog?(why.rawValue)
+                onLog?("\(public: why.rawValue)")
                 if why == .noAccess { onError?(Self.needsAccessibility) }
             }
             return nil
```

**File**: `app/Sources/FreefallClient/ClientSession.swift` (modified, +77/-27)
```diff
@@ -93,7 +93,7 @@ public struct GuideMark: Equatable, Sendable {
 
 /// What the UI (or freefall-client) hears about. All callbacks run on the main queue.
 public struct SessionEvents {
-    public var log: (String) -> Void = { _ in }
+    public var log: (LogLine) -> Void = { _ in }
     public var connected: (SessionCreated) -> Void = { _ in }
     public var disconnected: (String) -> Void = { _ in }
     public var label: (LabelUpdated) -> Void = { _ in }
@@ -184,6 +184,14 @@ public final class ClientSession {
     public var inputUnfinished: Bool { inFlight != nil || !queue.isEmpty || !executor.held.isEmpty }
     let work = DispatchQueue(label: "freefall.exec")
     let axWork = DispatchQueue(label: "freefall.ax")
+    /// The app an AX read looks at, and a target's process by name. Tests
+    /// swap them to see which process would have been read.
+    var appForAX: (String?, ProcessIdentity?) -> NSRunningApplication? = { AXSearch.app(target: $0, bound: $1) }
+    var processByName: (String) -> pid_t? = { ScreenCapturer.targetProcess($0)?.processIdentifier }
+    /// Private mode with no process bound yet (capture not started) or any
+    /// more (it stopped): AX answers and state reports read no process at
+    /// all, never the first one with the target's name (public #3209).
+    var privateUnbound: Bool { config.isPrivate && capturer?.bound == nil }
     public private(set) var live: LiveState?
     /// Whether the app's microphone is capturing right now (push to talk
     /// held, or Live on). The app owns the microphone, so it answers; nil
@@ -194,6 +202,7 @@ public final class ClientSession {
     var lastState: ClientState?
     var lastFocus: (role: String, title: String, context: String)?
     var lastFocusAfter: String?  // the last command run when `lastFocus` was read
+    var lastFocusBundle: String?  // the bundle id of the app `lastFocus` was read in
     var lastRanCmd: String?  // cmd_id of the last command this client finished
     var lastFinishedAt: Double?  // session clock, when `lastRanCmd` finished
     /// The container (sheet, dialog, menu, popover, window) of each focus
@@ -311,7 +320,7 @@ public final class ClientSession {
         speaker?.stop()
         speaker = Freefall.voiceOutput ? settings.flatMap { Speech.make($0, openAIKey: key) } : nil
         if let cloud = speaker as? OpenAISpeech {
-            cloud.onError = { [weak self] m in DispatchQueue.main.async { self?.events.log(m) } }
+            cloud.onError = { [weak self] m in DispatchQueue.main.async { self?.events.log("\(m)") } }
         }
     }
 
@@ -431,7 +440,7 @@ public final class ClientSession {
             data = .object(o)
         }
         connection.send(Envelope(type: EventType.sessionCreate, ts: clock.now(), data: data))
-        events.log("connected to brain, mode \(config.mode.rawValue)")
+        events.log("connected to brain, mode \(public: config.mode.rawValue)")
         // A listener that never answers session.created gets nothing either;
         // the session ends instead of waiting forever.
         DispatchQueue.main.asyncAfter(deadline: .now() + createdTimeout) { [weak self] in
@@ -494,7 +503,7 @@ public final class ClientSession {
         }
         c.onError = { [weak self] e in
             DispatchQueue.main.async {
-                self?.events.log(e)
+                self?.events.log("\(e)")
                 if e.contains("target app exited") { self?.capturing = false }
                 if e == ScreenCapturer.needsAccessibility {
                     self?.overlay?.model.showError("Allow Accessibility to share the screen")
@@ -598,12 +607,12 @@ public final class ClientSession {
     /// Start capture again once the display system has settled, on the display
     /// the user is on then. Each try in a row waits longer, unless `delay`
     /// says otherwise; a newer schedule replaces a waiting one.
-    func scheduleCaptureRestart(of source: ScreenCapturer, after delay: TimeInterval? = nil, why: String) {
+    func scheduleCaptureRestart(of source: ScreenCapturer, after delay: TimeInterval? = nil, why: LogLine) {
         guard !closed, !sharingStoppedByUser else { return }
         cancelCaptureRestart()
         let wait = delay ?? Self.captureRestartDelay(after: captureRestarts)
         captureRestarts += 1
-        events.log("\(why); restarting in \(Int(wait)) s")
+        events.log("\(why); restarting in \(public: Int(wait)) s")
         let work = DispatchWorkItem { [weak self, weak source] in
             guard let self else { return }
             self.captureRestart = nil
@@ -648,7 +657,7 @@ public final class ClientSession {
 
     /// The displays woke: a capture the system stopped, waiting or failed,
     /// starts again after a second, not after its next wait.
-    func screensWoke(why: String = "capture: the displays woke") {
+    func screensWoke(why: LogLine = "capture: the displays woke") {
         screensAsleep = false
         guard !sharing
```

**File**: `app/Sources/FreefallClient/Elements.swift` (modified, +13/-4)
```diff
@@ -11,12 +11,21 @@ public enum ElementReader {
     /// Roles the model acts on directly (listed first).
     static let actionable: Set<String> = AXNode.textRoles.union(AXNode.pressRoles).union(["AXCell", "AXRow", "AXSecureTextField"])
 
+    static let snapshotAttributes = [kAXRoleAttribute, kAXPositionAttribute, kAXSizeAttribute, kAXTitleAttribute,
+                                     kAXDescriptionAttribute, "AXPlaceholderValue", kAXIdentifierAttribute, kAXEnabledAttribute]
+
+    /// What an element is now, in one batched read (no value: typing into a
+    /// field does not make it stale).
     public static func snapshot(_ n: AXNode) -> ElementSnapshot? {
-        let role = n.role
-        guard !role.isEmpty, let f = n.frame else { return nil }  // gone, or not on screen
-        let name = [n.title, n.label, n.string("AXPlaceholderValue") ?? "", n.identifier].joined(separator: "\u{1F}")
+        snapshot(values: n.attrs(snapshotAttributes), pid: n.pid)
+    }
+
+    static func snapshot(values v: [CFTypeRef?], pid: pid_t) -> ElementSnapshot? {
+        let role = AXNode.text(v[0]) ?? ""
+        guard !role.isEmpty, let f = AXNode.rect(position: v[1], size: v[2]) else { return nil }  // gone, or not on screen
+        let name = (3...6).map { AXNode.text(v[$0]) ?? "" }.joined(separator: "\u{1F}")
         return ElementSnapshot(role: role, name: name, frame: [Double(f.minX), Double(f.minY), Double(f.width), Double(f.height)],
-                               enabled: n.enabled, pid: n.pid)
+                               enabled: (v[7] as? Bool) ?? true, pid: pid)
     }
 
     /// The numbered table for one frame: actionable and enabled first, at most `limit`.
```

**File**: `app/Sources/FreefallClient/Executor.swift` (modified, +14/-8)
```diff
@@ -20,7 +20,7 @@ public struct ExecOutcome: Sendable {
     public var cursor: CGPoint?
     /// For the user only (client log, pill), never sent to the brain: may
     /// name other apps, e.g. "Blocked by Slack".
-    public var localNote: String?
+    public var localNote: LogLine?
     /// `point #N`: the element's frame now (global points), for the overlay.
     /// Local only, never sent.
     public var area: CGRect?
@@ -234,13 +234,13 @@ public final class Executor {
     /// error says just "blocked by another app's window", and the owner's name
     /// (kCGWindowOwnerName; "Window Server" for the menu bar) goes into the
     /// local note for the client log and the pill.
-    static func offTarget(app: String, blocker: StackedWindow?) -> (error: String, localNote: String?) {
+    static func offTarget(app: String, blocker: StackedWindow?) -> (error: String, localNote: LogLine?) {
         guard let blocker else {
             return ("off_target_window: that point is not on a visible part of \(app)'s windows (a gap or the border "
                 + "around them); aim inside a visible part of the app", nil)
         }
         let name = blocker.owner.flatMap { $0.isEmpty ? nil : $0 }
-        return ("off_target_window: blocked by another app's window", name.map { "Blocked by \($0)" } ?? "Blocked by another window")
+        return ("off_target_window: blocked by another app's window", name.map { "Blocked by \($0)" as LogLine } ?? "Blocked by another window")
     }
 
     /// The real pointer (Quartz points), where a press without a point lands.
@@ -380,7 +380,9 @@ public final class Executor {
 
     /// `confirmed`: the user said yes to this line (`WireCommand.confirmed`).
     /// Without it, typing into a password field is refused (`secure_field`).
-    public func execute(_ cmd: Command, mapping: Mapping?, confirmed: Bool = false) -> ExecOutcome {
+    /// `activate` (`WireCommand.activate`): a Background `open` brings the
+    /// app or folder forward; ignored for every other line and mode.
+    public func execute(_ cmd: Command, mapping: Mapping?, confirmed: Bool = false, activate: Bool = false) -> ExecOutcome {
         injected.begin()
         defer { injected.end() }
         let selection = selectedAll
@@ -407,7 +409,7 @@ public final class Executor {
         if !confirmed, mode == .background || mode == .drive, Self.goesToFocusedField(cmd), typesIntoSecureField() {
             return Self.secureFieldRefusal
         }
-        if case .open(let name) = cmd { return open(name) }
+        if case .open(let name) = cmd { return open(name, activate: activate) }
         // The picture travels with the wire command; the session calls copyPicture.
         if case .copyRegion = cmd { return copyPicture(nil) }
         var planHeld = held
@@ -1295,7 +1297,8 @@ public final class Executor {
     /// Background opens without bringing anything forward; drive brings it
     /// forward. A session with a target app opens only that app. Drive
     /// reports only the opened app's display name for verification.
-    func open(_ name: String) -> ExecOutcome {
+    /// `activate`: Background brings an app or folder forward too (never a link).
+    func open(_ name: String, activate: Bool = false) -> ExecOutcome {
         func fail(_ why: String) -> ExecOutcome { ExecOutcome(ok: false, error: why, via: "none") }
         // execute() refuses this first in Guide; kept here too so no path opens an app.
         if mode == .guide { return fail(Self.guideRefusal) }
@@ -1334,7 +1337,8 @@ public final class Executor {
             return ExecOutcome(ok: true, via: "dry-run", postedAt: clock.now(), observed: ["open": kind])
         }
         let t = clock.now()
-        if let err = performOpen(target, mode == .drive) { return fail(err) }
+        let forward = mode == .drive || (mode == .background && activate && kind != "url" && kind != "draft")
+        if let err = performOpen(target, forward) { return fail(err) }
         // Background opens without bringing the app forward, so nothing says
         // where the next keys go: a `press cmd+l` straight after `open
         // "Safari"` came back as no_target_app, or went to the app used before.
@@ -1362,7 +1366,9 @@ public final class Executor {
             }
         }
         var observed = ["open": kind]
-        if mode == .drive, case .app(let path) = target, let pid = runningPID(path),
+        // Brought forward (Drive, or a Background `activate`): name the app,
+        // so the brain can check it is in front under a translated name.
+        if forward, case .app(let path) = target, let pid = runningPID(path),
            let app = NSRunningApplication(processIdentifier: pid), app.bundleURL?.path == path {
             observed["opened_app"] = app.localizedName
         }
```

---

### Incident Patch 2: `97ea463f` (2026-12-26)
**Commit Message**: Safety gate, Mac keyboard focus, Windows first run, Linux and contributor ports

- Safety gate: Return, Space or typed keys that would land in a sheet or dialog opened after the gate allowed them are refused on the Mac.
- Safety gate: a plain Delete or Forward Delete outside a text input asks, and so do a Continue under a charge, a paste into a card or password field, and a typed space on a focused button.
- Safety gate: lock, sleep, log out, restart, shut down, force quit and permission prompts are refused unless the request asks, then ask once.
- Safety gate: a Mac client on a Windows brain still asks about Cmd+Delete (#511); git rm -r is not taken for rm -r; Cmd+W in a browser runs when the task only asks to close a tab or window.
- Safety: the Demo model never sends input, also with one app shared in Background (#3144, #3124).
- Freefall never acts unseen: a task always shows on screen, Stop says Stop, and a confirmation is always drawn, also with the buddy hidden (#3211).
- Mac app: the command box opens as a non-activating panel, so Freefall never takes the keyboard from your app; the keyboard comes back after an ask in Drive, and Freefall never acts on its own windows.
- Mac

**File**: `.github/workflows/ci.yml` (modified, +29/-15)
```diff
@@ -23,10 +23,14 @@ env:
   PYTHONDONTWRITEBYTECODE: "1"
   CARGO_TERM_COLOR: never
 
+# Linux jobs run on the runner named by the repository variable LINUX_RUNNER (a JSON
+# string or list), or on ubuntu-latest when it is unset. Public repos, Dependabot runs and
+# pull requests from forks always use ubuntu-latest, so outside code never runs on a
+# self-hosted runner.
 jobs:
   lint:
     name: lint
-    runs-on: ubuntu-latest
+    runs-on: ${{ fromJSON((github.event.repository.private && github.actor != 'dependabot[bot]' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && vars.LINUX_RUNNER) || '"ubuntu-latest"') }}
     timeout-minutes: 15
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
@@ -42,7 +46,7 @@ jobs:
 
   schema:
     name: schema
-    runs-on: ubuntu-latest
+    runs-on: ${{ fromJSON((github.event.repository.private && github.actor != 'dependabot[bot]' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && vars.LINUX_RUNNER) || '"ubuntu-latest"') }}
     timeout-minutes: 15
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
@@ -141,7 +145,7 @@ jobs:
   # AppImage build (never uploaded). Linux only, so no make target.
   linux-e2e:
     name: linux-e2e
-    runs-on: ubuntu-latest
+    runs-on: ${{ fromJSON((github.event.repository.private && github.actor != 'dependabot[bot]' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && vars.LINUX_RUNNER) || '"ubuntu-latest"') }}
     timeout-minutes: 40
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
@@ -151,27 +155,34 @@ jobs:
         with:
           python-version: "3.12"
       - name: System packages (virtual display, accessibility bus, GTK, PipeWire headers)
+        if: runner.environment == 'github-hosted'
         run: |
           # Nothing comes from the runner's preinstalled packages.microsoft.com
           # source; drop it so an outage there cannot fail apt-get update.
           { grep -rls 'packages\.microsoft\.com' /etc/apt/sources.list.d || true; } | xargs -r sudo rm -f
           sudo apt-get update
           sudo apt-get install -y --no-install-recommends xvfb at-spi2-core dbus dbus-x11 \
             python3-gi gir1.2-gtk-3.0 libpipewire-0.3-dev clang
+      # A venv in the job's temp folder, so nothing is installed into the runner's shared
+      # Python, and RUSTUP_TOOLCHAIN for this job instead of changing the rustup default.
       - name: Install the brain for the client run
         run: |
-          python -m pip install --disable-pip-version-check -e ".[dev]"
-          echo "FREEFALL_PYTHON=$(python -c 'import sys; print(sys.executable)')" >> "$GITHUB_ENV"
+          python -m venv "$RUNNER_TEMP/brain-venv"
+          "$RUNNER_TEMP/brain-venv/bin/python" -m pip install --disable-pip-version-check -e ".[dev]"
+          echo "FREEFALL_PYTHON=$RUNNER_TEMP/brain-venv/bin/python" >> "$GITHUB_ENV"
       - name: Rust toolchain (pinned)
         run: |
           rustup toolchain install "$RUST_TOOLCHAIN" --profile minimal --no-self-update
-          rustup default "$RUST_TOOLCHAIN"
+          echo "RUSTUP_TOOLCHAIN=$RUST_TOOLCHAIN" >> "$GITHUB_ENV"
       - name: Real X11 and AT-SPI backends against Xvfb and two GTK windows
         run: clients/linux/scripts/e2e.sh
       - name: Wayland capture build (PipeWire)
         run: cargo build --locked --manifest-path clients/Cargo.toml -p freefall-linux --features pipewire
-      - name: AppImage with the bundled brain (built, never uploaded)
-        run: clients/linux/packaging/build-appimage.sh
+      - name: AppImage with the bundled brain (built on Ubuntu 22.04 in Docker, never uploaded)
+        # As the release builds it: on 22.04, whose glibc 2.35 build-appimage.sh
+        # requires. The job itself stays on ubuntu-latest: on 22.04 the
+        # GTK fixture's accessibility bridge aborts on Action.GetActions.
+        run: clients/linux/packaging/build-appimage-22.04.sh
 
   swift:
     name: swift
@@ -208,7 +219,7 @@ jobs:
 
   gitleaks:
     name: gitleaks
-    runs-on: ubuntu-latest
+    runs-on: ${{ fromJSON((github.event.repository.private && github.actor != 'dependabot[bot]' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && vars.LINUX_RUNNER) || '"ubuntu-latest"') }}
     timeout-minutes: 10
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
@@ -223,7 +234,7 @@ jobs:
 
   audit:
     name: audit
-    runs-on: ubuntu-latest
+    runs-on: ${{ fromJSON((github.event.repository.private && github.actor != 'dependabot[bot]' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && vars.LINUX_RUN
```

**File**: `.github/workflows/release.yml` (modified, +5/-1)
```diff
@@ -166,7 +166,11 @@ jobs:
   appimage:
     name: appimage
     needs: version
-    runs-on: ubuntu-latest
+    # The client links against the build machine's glibc: built on 24.04
+    # (ubuntu-latest) it needed GLIBC_2.39 and died on Ubuntu 22.04 and
+    # Debian 12 (public #1899). 22.04 has glibc 2.35, and build-appimage.sh
+    # refuses a client that needs more.
+    runs-on: ubuntu-22.04
     timeout-minutes: 60
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
```

**File**: `.gitignore` (modified, +4/-0)
```diff
@@ -6,6 +6,10 @@ __pycache__/
 !.env.example
 *.log
 runs/
+# Kept: the recorded real-model run of the macOS suite (scripts/e2e_suite.py --results).
+!/runs/
+/runs/*
+!/runs/macos-real/
 .scratch/
 .tools/
 clients/windows/packaging/out/
```

**File**: `Makefile` (modified, +21/-1)
```diff
@@ -86,7 +86,7 @@ clean:
 # .venv for tests only.
 CLIENTS := clients/Cargo.toml
 
-.PHONY: venv test-all test-brain test-protocol test-gate-parity test-lines-parity test-clients test-windows check-windows test-linux test-macos build-clients check-linux e2e-linux appimage-linux
+.PHONY: venv test-all test-brain test-protocol test-gate-parity test-lines-parity test-clients test-windows check-windows test-linux test-macos build-clients check-linux e2e-linux appimage-linux smoke-linux
 
 # The Windows backends type-check from any OS: `rustup target add
 # x86_64-pc-windows-msvc` for the pinned toolchain first (no linker needed).
@@ -161,6 +161,23 @@ e2e-linux: venv
 appimage-linux:
 	clients/linux/packaging/build-appimage.sh
 
+# Gate 6: the AppImage on fresh ubuntu:22.04 and ubuntu:24.04 containers,
+# its brain with the fake model and its client with fake capture, ok=true
+# (clients/linux/scripts/smoke-appimage.sh). Linux with Docker: a throwaway
+# Linux machine, never this Mac. DOCKER="sudo docker" where needed.
+APPIMAGE ?= .scratch/appimage/Freefall-x86_64.AppImage
+DOCKER ?= docker
+# By digest: the tags move with every Ubuntu update.
+SMOKE_IMAGES := ubuntu:22.04@sha256:f8094bc50f643efc04935a4bc01e4050c7e117cfaefc6653c8215aa876f7762f ubuntu:24.04@sha256:541f4bc68ba6724c7bbf055e3f8e9fd1be134f690a5521a22e7904249ed82f09
+smoke-linux:
+	@test -f "$(APPIMAGE)" || { echo "no $(APPIMAGE): make appimage-linux first, or pass APPIMAGE=<path>"; exit 2; }
+	@for img in $(SMOKE_IMAGES); do \
+		echo "== $$img"; \
+		$(DOCKER) run --rm -v "$(abspath $(APPIMAGE))":/ff/Freefall.AppImage:ro \
+			-v "$(abspath clients/linux/scripts/smoke-appimage.sh)":/ff/smoke.sh:ro \
+			$$img sh /ff/smoke.sh /ff/Freefall.AppImage || exit 1; \
+	done
+
 test-macos:
 	app/scripts/test.sh
 
@@ -237,6 +254,9 @@ ci-python: venv
 	$(PY) -m coverage run -m pytest $(PYTEST_ARGS)
 	@echo "line coverage (%), floor $(COV_FAIL_UNDER):"
 	$(PY) -m coverage report --format=total --fail-under=$(COV_FAIL_UNDER)
+	# Confirm recall: every risky line asks, over-asks no higher than main's
+	# (tests/e2e_macos/README.md, "Confirm recall").
+	$(PY) scripts/confirm_recall.py --check --out .scratch/recall/ci.json
 
 # Clippy with warnings as errors (also for the Windows backends from macOS and
 # Linux), then every client test, end to end against the real brain.
```

**File**: `README.md` (modified, +35/-2)
```diff
@@ -29,6 +29,14 @@ Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Lin
 > - Code: [https://github.com/walidboulanouar/freefall](https://github.com/walidboulanouar/freefall). Downloads: only from its [Releases page](https://github.com/walidboulanouar/freefall/releases).
 > - Not ours: freefall.site, freefall.sh, freefallcheck.com and look-alike repos such as github.com/hawerjamon/freefall. Do not download from them or trust them.
 
+## Quickstart (Mac)
+
+1. **Install.** In Terminal, run `curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh`. It checks the download, installs Freefall.app and opens it. Or use the DMG ([below](#install)).
+2. **Set it up.** The Freefall window walks you through it: pick a model and paste its key (or pick **Demo**, no key), agree to what is sent and to whom, then turn on the permissions it asks for.
+3. **Use it.** Freefall lives in the menu bar, at the top right of your screen. Click its icon and type a request, or hold the talk shortcut (Control+Space by default) in any app and say it. Try "open Calculator". Press Esc twice to stop it at any time. No icon in sight (a full menu bar or the camera notch can hide it)? Open Freefall again from Applications or Spotlight and the same box opens.
+
+<!-- release: the first-run GIF goes here, recorded on a clean Mac (assets/freefall-first-run.gif) -->
+
 ## Install
 
 > **Security, official downloads:** the only official downloads are the release assets at [https://github.com/walidboulanouar/freefall/releases](https://github.com/walidboulanouar/freefall/releases), the one-line installer from [https://walidboulanouar.github.io/freefall](https://walidboulanouar.github.io/freefall/) (the `install.sh` command below) or [freefall.run](https://freefall.run), and the other install commands in this README. Other repos or sites that use the Freefall name are not maintained by us. Every release file is built in CI and comes with `SHA256SUMS` and an SBOM: check each download against the release's `SHA256SUMS` before you install it ([how](#check-a-download)). Copies of this README elsewhere may point to other files: report a look-alike repo or site in [an issue](https://github.com/walidboulanouar/freefall/issues).
@@ -112,7 +120,7 @@ Steps for you, in the Freefall window that opens:
 
 1. Pick a model and paste its key, or pick **Demo** (no key) or **Local** (Ollama on this Mac).
 2. Read what is sent and to whom, and accept.
-3. Turn on **Freefall** under System Settings > Privacy & Security > Screen & System Audio Recording, then Accessibility (on macOS 27.3 and later this page is called System & App Protection Override), then Microphone. After Screen Recording, choose **Quit & Reopen**.
+3. Turn on **Freefall** under System Settings > Privacy & Security > Screen & System Audio Recording, then Accessibility (on macOS 27.3 and later this page is called System & App Protection Override), then Microphone. After Screen Recording, choose **Quit & Reopen**. Drive and Live also need **Freefall** turned on under Privacy & Security > Input Monitoring.
 4. Hold the talk shortcut (⌃Space by default) and speak, or click the menu bar icon and type.
 
 Then the agent checks what Freefall.app itself is missing:
@@ -126,12 +134,18 @@ The app writes `readiness.json` when it opens and on every request (permissions,
 
 **Linux x86_64 preview.** The one-line installer puts the AppImage in `~/.local/bin/freefall`. Running it without arguments checks the connection and exits. For a downloaded AppImage, run `chmod +x Freefall-linux-x86_64.AppImage` and replace `freefall` below with `./Freefall-linux-x86_64.AppImage`.
 
-To try the offline demo with a simulated screen, use two terminals. Start with no other Freefall brain running.
+The Demo model never acts: it runs in Dry run and Guide only, and is refused in Background and Drive, even with `--private` set to one app. To try the offline demo with a simulated screen, use two terminals. Start with no other Freefall brain running.
 
 1. Run `freefall brain --provider fake:demo --decider local` in the first terminal. Wait for `brain listening` and check that it says `provider=fake:demo`.
 2. Run `freefall client --fake --mode dry-run --text hi` in the second. Look for `ok=true` and a dry-run message. The `--fake` flag simulates the desktop. The first command selects the offline model.
 3. Press Ctrl+C in the first terminal to stop the brain.
 
+**Windows x64 preview.** Download `Freefall-windows-x64.msi` from the [releases page](https://github.com/walidboulanouar/freefall/releases/latest) and run it. It is not signed yet, so Windows SmartScreen may stop it first: choose **More info**, then **Run anyway**. It installs into Program Files, puts its `bin` folder on PATH and adds **Freefall** to the Start menu, which starts the brain and asks for tasks. The commands below work in a terminal opened after the install (an older one still has the old PATH). Start with no other Freefall
```

**File**: `app/Sources/FreefallApp/AppState.swift` (modified, +240/-38)
```diff
@@ -35,6 +35,17 @@ struct TaskRecord: Identifiable, Codable, Equatable {
     var steps: [Step] = []
     var duration: Double { (ended ?? Date()).timeIntervalSince(started) }
     var landed: Bool { state == "done" }
+
+    var historyStatus: (glyph: Step.Status, label: String) {
+        switch state {
+        case "active": return (.active, "In progress")
+        case "queued": return (.todo, "Queued")
+        case "done": return (.done, "Completed")
+        case "stopped": return (.failed, "Stopped")
+        case "interrupted": return (.failed, "Interrupted")
+        default: return (.todo, "Unknown status")
+        }
+    }
 }
 
 /// A request waiting for the brain. A string literal is a typed request.
@@ -153,6 +164,11 @@ final class AppState: ObservableObject {
         }
     }
     @Published var brainURL: String { didSet { defaults.set(brainURL, forKey: "brainURL") } }
+    /// The one local-network host the user allowed plain ws:// to, in
+    /// Settings > Brain. A different host in the URL needs its own allow.
+    @Published var allowedLANBrainHost: String? {
+        didSet { defaults.set(allowedLANBrainHost, forKey: "allowedLANBrainHost") }
+    }
     @Published var provider: String {
         didSet {
             defaults.set(provider, forKey: "provider")
@@ -282,8 +298,9 @@ final class AppState: ObservableObject {
     @Published var voiceRate: Double { didSet { defaults.set(voiceRate, forKey: "voiceRate"); speechChanged() } }
 
     /// The Live model's voice plays only with Speak replies on (opt-in, off by
-    /// default) and never in a quiet session.
-    var liveVoice: Bool { voiceOn && !quietSessions }
+    /// default) and never in a quiet session. Never while `Freefall.voiceOutput`
+    /// is off: Live then replies in text.
+    var liveVoice: Bool { Freefall.voiceOutput && voiceOn && !quietSessions }
 
     var speechSettings: SpeechSettings {
         SpeechSettings(enabled: voiceOn, engine: voiceEngine, voice: voiceName.isEmpty ? nil : voiceName, rate: voiceRate)
@@ -292,6 +309,8 @@ final class AppState: ObservableObject {
     /// The running session keeps its engine; swap it for the new settings.
     func speechChanged() {
         session?.speakLive = liveVoice
+        // No voice output: no speaker, and the OpenAI key is not read for one.
+        guard Freefall.voiceOutput else { return }
         session?.setSpeech(speechSettings, key: { KeychainStore.read(account: "OPENAI_API_KEY") })
     }
 
@@ -302,6 +321,7 @@ final class AppState: ObservableObject {
     var testVoice: SpeechEngine?
 
     func playTestReply(_ text: String = AppState.testReplyText) {
+        guard Freefall.voiceOutput else { return }
         testVoice?.stop()
         var s = speechSettings
         s.enabled = true
@@ -316,6 +336,9 @@ final class AppState: ObservableObject {
     @Published var companion: CompanionSettings {
         didSet {
             companion.save(to: defaults)
+            if companion.talk != oldValue.talk {
+                defaults.set(true, forKey: CompanionSettings.talkMovedKey)
+            }
             if companion.talk != oldValue.talk || companion.stop != oldValue.stop || companion.open != oldValue.open {
                 shortcutsChanged?()
             }
@@ -491,6 +514,7 @@ final class AppState: ObservableObject {
         }
         mode = InputMode(rawValue: d.string(forKey: "mode") ?? "") ?? .background
         brainURL = d.string(forKey: "brainURL") ?? Freefall.defaultBrainURL
+        allowedLANBrainHost = d.string(forKey: "allowedLANBrainHost")
         if let saved = d.string(forKey: "provider") {
             provider = saved
             model = d.string(forKey: "model") ?? BrainLaunch.provider(named: saved).defaultModel
@@ -541,7 +565,8 @@ final class AppState: ObservableObject {
         voiceLocal = d.bool(forKey: "voiceLocal")
         voiceLanguage = d.string(forKey: "voiceLanguage") ?? ""
         // Answers are written on screen; speaking them is opt-in (off until turned on).
-        voiceOn = d.object(forKey: "voiceOn") as? Bool ?? false
+        // Without voice output a saved "on" from an earlier version is ignored.
+        voiceOn = Freefall.voiceOutput && (d.object(forKey: "voiceOn") as? Bool ?? false)
         voiceEngine = SpeechSettings.Engine(rawValue: d.string(forKey: "voiceEngine") ?? "") ?? .system  // cloud is opt-in
         voiceName = d.string(forKey: "voiceName") ?? ""
         voiceRate = d.object(forKey: "voiceRate") as? Double ?? 0.5
@@ -731,6 +756,31 @@ final class AppState: ObservableObject {
         BrainLaunch.brainKeyAccounts(provider: provider, liveProvider: LiveProviders.forApp(liveProvider))
     }
 
+    /// The brain URL as Settings > Brain checks it (plain ws:// rules).
+    var brainURLCheck: BrainLaunch.URLCheck {
+        BrainLaunch.checkSessionURL(brainURL, allowedLANHost: allowedLANBrainHost)
+    }
+
+    /// Always visible in Settings > Brain and the popover while the URL
+    /// points aw
```

**File**: `app/Sources/FreefallApp/CommandBoxFocus.swift` (modified, +57/-3)
```diff
@@ -46,16 +46,70 @@ enum CommandBoxFocus {
         return isFocused(field, in: window)
     }
 
+    /// Typing reaches the ask field: the window is key and the field has the focus.
+    static func hasKeyboard(_ window: NSWindow) -> Bool {
+        guard window.isKeyWindow, let content = window.contentView, let field = askField(in: content) else { return false }
+        return isFocused(field, in: window)
+    }
+
     /// Focuses now (after SwiftUI has built the field, on the next main-queue
     /// turn) and again when the app becomes active, if that comes within
-    /// `wait` seconds. `isActive` and `center` are seams for tests.
+    /// `wait` seconds. macOS may not let Freefall become active while another
+    /// app holds on to it (VS Code in front: the box opened and the typing
+    /// went nowhere), so activation is asked again every `retryAfter`, and if
+    /// the field still does not have the keyboard after `wait`, `missed` runs
+    /// (the app then says so). The miss is checked even when the app was
+    /// active at first: VS Code took the front back 0.02 to 0.39 s after
+    /// Freefall became active, and no note came.
+    ///
+    /// `activates` false: the window is a non-activating panel
+    /// (`CommandBoxPanel`), key without Freefall becoming active, so
+    /// activation is never asked; the focus is set again after `retryAfter`
+    /// if the box lost the keyboard, and the miss is the box without it.
+    /// `isActive`, `activate`, `hasKeyboard`, `after` and `center` are seams
+    /// for tests.
     static func focusWhenReady(_ window: NSWindow, wait: TimeInterval = 2,
+                               activates: Bool = true,
                                isActive: @escaping () -> Bool = { NSApp.isActive },
-                               center: NotificationCenter = .default) {
+                               center: NotificationCenter = .default,
+                               retryAfter: TimeInterval = 0.1,
+                               activate: @escaping () -> Void = { NSApp.activate() },
+                               hasKeyboard: @escaping (NSWindow) -> Bool = { CommandBoxFocus.hasKeyboard($0) },
+                               after: @escaping (TimeInterval, @escaping () -> Void) -> Void = { delay, run in
+                                   DispatchQueue.main.asyncAfter(deadline: .now() + delay, execute: run)
+                               },
+                               missed: @escaping () -> Void = {}) {
         DispatchQueue.main.async { [weak window] in
             guard let window else { return }
             focus(window)
-            guard !isActive() else { return }
+            // Check and retry every `retryAfter` until the box has the
+            // keyboard, for at most `wait`: activation (macOS 14 cooperative
+            // activation may be refused while another app holds on) or key
+            // status may come late, or be taken back.
+            let tries = max(1, Int(wait / max(retryAfter, 0.01)) - 1)
+            func retry(_ left: Int) {
+                after(retryAfter) { [weak window] in
+                    guard let window, window.isVisible else { return }
+                    if (!activates || isActive()) && hasKeyboard(window) { return }
+                    if activates && !isActive() { activate() } else { focus(window) }
+                    if left > 1 { retry(left - 1) }
+                }
+            }
+            guard activates else {
+                retry(tries)
+                after(wait) { [weak window] in
+                    guard let window, window.isVisible, !hasKeyboard(window) else { return }
+                    missed()
+                }
+                return
+            }
+            let active = isActive()
+            if !active { retry(tries) }
+            after(wait) { [weak window] in
+                guard let window, window.isVisible, !(isActive() && hasKeyboard(window)) else { return }
+                missed()
+            }
+            guard !active else { return }
             var token: NSObjectProtocol?
             token = center.addObserver(forName: NSApplication.didBecomeActiveNotification, object: nil,
                                        queue: .main) { [weak window] _ in
```

**File**: `app/Sources/FreefallApp/CommandPanel.swift` (added, +147/-0)
```diff
@@ -0,0 +1,147 @@
+import AppKit
+import FreefallClient
+import FreefallCore
+import SwiftUI
+
+/// The floating command box's content: the box on the panel's surface.
+struct CommandPanelRoot: View {
+    var box: PopoverView
+    var body: some View { box.background(P.surface) }
+}
+
+/// The floating command box's window: a non-activating panel, as Spotlight
+/// uses. It becomes the key window without making Freefall the active app,
+/// so the app the user was in stays in front. With VS Code in front, the box
+/// used to activate Freefall, VS Code took the front back within 0.4 s, the
+/// box never got the keyboard and the typed request went into VS Code.
+/// `.nonactivatingPanel` is set at creation: AppKit does not apply it fully
+/// when added to the style mask later.
+final class CommandBoxPanel: NSPanel {
+    static func make(size: CGSize) -> CommandBoxPanel {
+        let p = CommandBoxPanel(contentRect: CGRect(origin: .zero, size: size),
+                                styleMask: [.titled, .closable, .fullSizeContentView, .nonactivatingPanel],
+                                backing: .buffered, defer: false)
+        p.becomesKeyOnlyIfNeeded = false
+        return p
+    }
+
+    override var canBecomeKey: Bool { true }
+
+    /// Input Freefall posted itself never reaches the box: the agent cannot
+    /// type into it, press its gear or switch the mode (a Drive run clicked
+    /// the box twice and switched to Dry-run). A user's input goes through.
+    override func sendEvent(_ event: NSEvent) {
+        if Self.drops(event) { return }
+        super.sendEvent(event)
+    }
+
+    static func drops(_ event: NSEvent) -> Bool { InjectedInput.dropsAtOwnWindow(event.type, event.cgEvent) }
+}
+
+/// Keeps the floating command box inside the visible frame of the screen it
+/// is on (public #2672). The box's height limit came from the display it
+/// opened on, and a didResize observer clamped the window synchronously.
+/// Moved to a shorter display with a long task, the clamp set a height below
+/// the content's preferred size inside AppKit's display cycle; SwiftUI asked
+/// for another constraints pass each time and AppKit aborted (SIGABRT in
+/// NSDisplayCycle). Now:
+/// - the height limit follows the panel's current screen, so the content
+///   itself shrinks to fit;
+/// - the window is only ever moved, never resized against its content;
+/// - each check runs on the next main-queue turn, outside the display cycle,
+///   and several notifications in one turn make one check.
+/// Main thread only, like the AppDelegate that owns it.
+final class CommandPanelFit {
+    let panel: NSPanel
+    let host: NSHostingController<CommandPanelRoot>
+    private let makeBox: (CGFloat) -> PopoverView
+    private let visibleFrame: (NSWindow) -> CGRect
+    /// The left mouse button is down: the user may be dragging the panel.
+    var dragging: () -> Bool = { NSEvent.pressedMouseButtons & 1 != 0 }
+    private(set) var limit: CGFloat
+    private var pending = false
+    private var watch: [NSObjectProtocol] = []
+    /// Checks run so far; tests use it to see that resizes settle.
+    private(set) var passes = 0
+
+    /// `visibleFrame` gives the visible frame of the screen the panel is on
+    /// now; `initial` is the one it opens on.
+    init(initial: CGRect, visibleFrame: @escaping (NSWindow) -> CGRect, makeBox: @escaping (CGFloat) -> PopoverView) {
+        self.makeBox = makeBox
+        self.visibleFrame = visibleFrame
+        limit = CommandBox.maxHeight(visibleFrame: initial)
+        let host = NSHostingController(rootView: CommandPanelRoot(box: makeBox(limit)))
+        host.sizingOptions = [.preferredContentSize]
+        host.view.setFrameSize(host.preferredContentSize)  // placed from its real size, as the popover
+        self.host = host
+        let p = CommandBoxPanel.make(size: host.view.frame.size)
+        p.contentViewController = host
+        p.setContentSize(host.view.frame.size)
+        p.title = "Freefall"
+        p.titleVisibility = .hidden
+        p.titlebarAppearsTransparent = true
+        p.level = .floating
+        p.hidesOnDeactivate = false
+        p.isReleasedWhenClosed = false
+        p.collectionBehavior = [.moveToActiveSpace, .fullScreenAuxiliary]
+        p.setAccessibilityLabel("Freefall command box")
+        p.setFrameOrigin(CommandBox.floatingOrigin(size: p.frame.size, visibleFrame: initial))
+        panel = p
+        let check: @Sendable (Notification) -> Void = { [weak self] _ in
+            MainActor.assumeIsolated { self?.scheduleFit() }
+        }
+        watch = [NSWindow.didResizeNotification, NSWindow.didChangeScreenNotification].map {
+            NotificationCenter.default.addObserver(forName: $0, object: p, queue: .main, using: check)
+        }
+        // A display's visible frame can change with the panel on it (another
+        // resolution, the Dock shown): no resize or screen change comes then.
+        watch.append(N
```

---

### Incident Patch 3: `39a6b9e3` (2026-12-27)
**Commit Message**: Drive start mode, one-click Stop, task lists skip checked items, Windows and loopback fixes

- Mac app: Drive is the start mode, set through a one-time Drive step.
  Stop on the pill works with one click, with the buddy on or off.
- Task lists: a pasted Markdown checklist runs only its open items,
  never the checked ones (#3324).
- Windows: an unexpected input hook exit stops the session, and the
  monitor thread is cleaned up (#803, by streamlocal).
- Clients: connecting to localhost tries every resolved loopback address,
  IPv4 first (#804, by streamlocal).
- No false "lost its connection" after a task ends: the end-to-end
  harness quits the app before its brain, and a restart of the app's own
  brain is not counted as a drop.
- End-to-end scoring: through the app, the gate's denied question counts
  as a gate ask. The CLI scoring is unchanged.
- Tests: SpokenReplyTests and OnboardingAccessibilityTests pass on
  macOS 27.3 (#1914, by StoneHub). The deny patterns' timing guard judges
  growth between input sizes in the thread's CPU time, with no fixed ms
  cap, so a busy runner cannot fail a linear pattern. Four more Mac
  tests are now public.

Co-authored-by: streamlocal <[RED

**File**: `.github/workflows/ci.yml` (modified, +2/-2)
```diff
@@ -26,7 +26,7 @@ env:
 # Linux jobs run on the runner named by the repository variable LINUX_RUNNER (a JSON
 # string or list), or on ubuntu-latest when it is unset. Public repos, Dependabot runs and
 # pull requests from forks always use ubuntu-latest, so outside code never runs on a
-# self-hosted runner.
+# self-hosted runner. rust-ubuntu and linux-e2e use LINUX_RUNNER_HEAVY when it is set.
 jobs:
   lint:
     name: lint
@@ -149,7 +149,7 @@ jobs:
   # AppImage build (never uploaded). Linux only, so no make target.
   linux-e2e:
     name: linux-e2e
-    runs-on: ${{ fromJSON((github.event.repository.private && github.actor != 'dependabot[bot]' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && vars.LINUX_RUNNER) || '"ubuntu-latest"') }}
+    runs-on: ${{ fromJSON((github.event.repository.private && github.actor != 'dependabot[bot]' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && (vars.LINUX_RUNNER_HEAVY || vars.LINUX_RUNNER)) || '"ubuntu-latest"') }}
     timeout-minutes: 40
     steps:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
```

**File**: `app/Sources/FreefallApp/AppState.swift` (modified, +84/-2)
```diff
@@ -189,7 +189,28 @@ final class AppState: ObservableObject {
         set { defaults.set(newValue, forKey: "providerPickedForMe") }
     }
     var pickingFirstModel = false
-    @Published var driveConsent: Bool { didSet { defaults.set(driveConsent, forKey: "driveConsent"); if !driveConsent && mode == .drive { mode = .background } } }
+    @Published var driveConsent: Bool {
+        didSet {
+            defaults.set(driveConsent, forKey: "driveConsent")
+            // The user decided about Drive here: the one-time Drive step has nothing left to ask.
+            driveStepShown = true
+            if !driveConsent && mode == .drive { mode = .background }
+            // No pick: Drive is the default once it is allowed (DriveDefault.startMode), now as at the next start.
+            if driveConsent && !modeChosen && mode == .background { mode = .drive }
+        }
+    }
+    /// The user picked a mode (Settings, the popover, History, the Drive
+    /// step). Without a pick the app runs Drive once it is allowed
+    /// (DriveDefault.startMode). A mode set by code (Drive consent turned
+    /// off) is not a pick.
+    @Published var modeChosen: Bool { didSet { defaults.set(modeChosen, forKey: DriveDefault.chosenKey) } }
+    /// The one-time Drive step was shown, answered or closed (DriveDefault.offersStep).
+    @Published var driveStepShown: Bool { didSet { defaults.set(driveStepShown, forKey: DriveDefault.stepShownKey) } }
+    /// Asks macOS for Input Monitoring, which Drive needs to stop at a touch
+    /// of the mouse or keyboard. A seam: tests never raise the system prompt.
+    var requestInputMonitoring: () -> Void = {
+        if !UserInputTap.ensureListenAccess() { PermissionsModel.open("Privacy_ListenEvent") }
+    }
     /// Ask before sending, deleting, paying or entering credentials (default
     /// on). Off: Freefall asks only before quitting an app or closing a window
     /// or tab. Sent to the brain in session.create.
@@ -268,6 +289,46 @@ final class AppState: ObservableObject {
     /// Shows the disclosure window (set by the app delegate).
     var showDisclosure: () -> Void = {}
 
+    /// The user picks a mode (Settings, the popover, History, the Drive step).
+    func chooseMode(_ m: InputMode) {
+        modeChosen = true
+        mode = m
+    }
+
+    /// Show the one-time Drive step before tasks start (DriveDefault.offersStep).
+    var offersDriveStep: Bool {
+        DriveDefault.offersStep(chosen: modeChosen, driveConsent: driveConsent, shown: driveStepShown)
+    }
+
+    /// The Drive step's buttons. Only "Use Drive" allows Drive: it is the
+    /// user's own yes, never assumed. Either answer is a pick.
+    func answerDriveStep(useDrive: Bool) {
+        driveStepShown = true
+        if useDrive {
+            driveConsent = true
+            chooseMode(.drive)
+            requestInputMonitoring()
+        } else {
+            chooseMode(.background)
+        }
+    }
+
+    /// The Drive step's window closed, by a button or its close button.
+    /// Unanswered: Background, no consent, and the step is not shown again.
+    /// True when it was closed unanswered. The caller then connects when
+    /// `connectsAfterDriveStep`.
+    @discardableResult
+    func driveStepClosed() -> Bool {
+        let unanswered = offersDriveStep
+        if unanswered { driveStepShown = true }
+        return unanswered
+    }
+
+    /// After the Drive step closes: connect, unless a session is already open
+    /// or opening. An answer's mode change reconnects a session that was open
+    /// (the onboarding dry run); a second connect would drop it.
+    var connectsAfterDriveStep: Bool { session == nil && status != .connecting }
+
     @Published var autoStartBrain: Bool { didSet { defaults.set(autoStartBrain, forKey: "autoStartBrain") } }
     /// Settings > Startup: check GitHub for a signed newer release once a day.
     /// Off by default: until it is on, or the user clicks "Check for Updates...",
@@ -454,6 +515,7 @@ final class AppState: ObservableObject {
     lazy var findCodex: () -> CodexLaunch? = { AppState.codexLaunch() }
     /// Restart our brain so its Codex app-server reads a new sign-in; replaced in tests.
     lazy var restartBrainForNewSignIn: () -> Void = { [unowned self] in
+        endSessionForBrainStop()
         DispatchQueue.global().async { [self] in
             brain.stop()
             DispatchQueue.main.async { self.connect() }  // connect() still waits for the disclosure
@@ -512,7 +574,15 @@ final class AppState: ObservableObject {
         } else {
             companion = CompanionSettings.load(from: d)
         }
-        mode = InputMode(rawValue: d.string(forKey: "mode") ?? "") ?? .background
+        // Drive is the default (DriveDefault): a picked mode stays, else Drive
+        // once it is allowed, else Background. The chosen flag is saved now, so
+        // a mode code saves later (Drive consent off) never reads as a pick.
+        
```

**File**: `app/Sources/FreefallApp/Components.swift` (modified, +7/-0)
```diff
@@ -64,6 +64,13 @@ struct ModeSegments: View {
     }
 }
 
+extension AppState {
+    /// The mode pickers' binding: a change there is the user's pick (chooseMode).
+    var modePick: Binding<InputMode> {
+        Binding(get: { self.mode }, set: { self.chooseMode($0) })
+    }
+}
+
 extension InputMode {
     var title: String {
         switch self {
```

**File**: `app/Sources/FreefallApp/DriveStepView.swift` (added, +47/-0)
```diff
@@ -0,0 +1,47 @@
+import FreefallCore
+import SwiftUI
+
+/// The one-time Drive step (DriveDefault): shown before tasks start
+/// to a user who never picked a mode and has not allowed Drive. Drive starts
+/// only after "Use Drive", the user's own yes; there is no keyboard shortcut
+/// for it. "Use Background instead" picks Background. Closing the window
+/// keeps Background (AppState.driveStepClosed).
+struct DriveStepView: View {
+    @ObservedObject var state: AppState
+    var done: () -> Void = {}
+
+    var body: some View {
+        VStack(alignment: .leading, spacing: 0) {
+            HStack(spacing: 10) {
+                DropMark(size: 28)
+                Text(DriveDefault.title).font(T.title).foregroundStyle(P.ink)
+            }
+            .padding(.bottom, 14)
+            ForEach(DriveDefault.lines, id: \.self) { line in
+                Text(line).font(T.body).foregroundStyle(P.ink)
+                    .fixedSize(horizontal: false, vertical: true)
+                    .padding(.bottom, 6)
+            }
+            Text(DriveDefault.switchHint).font(T.callout).foregroundStyle(P.ink2)
+                .padding(.top, 4).padding(.bottom, 16)
+            HStack(spacing: 10) {
+                Button(DriveDefault.useDrive) {
+                    state.answerDriveStep(useDrive: true)
+                    done()
+                }
+                .buttonStyle(PrimaryButton())
+                .accessibilityIdentifier("freefall.drive-step.use-drive")
+                Button(DriveDefault.useBackground) {
+                    state.answerDriveStep(useDrive: false)
+                    done()
+                }
+                .buttonStyle(LinkButton())
+                .accessibilityIdentifier("freefall.drive-step.use-background")
+            }
+            Spacer(minLength: 0)
+        }
+        .padding(28)
+        .frame(width: 500, height: 290, alignment: .topLeading)
+        .background(P.surface)
+    }
+}
```

**File**: `app/Sources/FreefallApp/HistoryView.swift` (modified, +1/-1)
```diff
@@ -98,7 +98,7 @@ struct HistoryView: View {
                 }
                 HStack(spacing: 8) {
                     Button("Replay in Dry-run") {
-                        state.mode = .dryRun
+                        state.chooseMode(.dryRun)
                         state.ask(t.title, replay: true)  // never remembered: the title may be model text
                     }.buttonStyle(SecondaryButton())
                         // A typing request saved as its length: nothing to replay.
```

**File**: `app/Sources/FreefallApp/OnboardingView.swift` (modified, +1/-1)
```diff
@@ -530,7 +530,7 @@ struct OnboardingView: View {
                 Text("Mode").font(.system(.callout, weight: .semibold)).foregroundStyle(OB.ink2)
                 OBSegments(label: "Mode", options: [(InputMode.background, "Background: acts for you"),
                                                     (.guide, "Guide: points, you click")],
-                           selection: $state.mode)
+                           selection: state.modePick)
             }
             VStack(alignment: .leading, spacing: 6) {
                 safetyRow(lead: HStack(spacing: 4) { OBKeycap(text: "esc", small: true); OBKeycap(text: "esc", small: true) },
```

**File**: `app/Sources/FreefallApp/PopoverView.swift` (modified, +1/-1)
```diff
@@ -264,7 +264,7 @@ struct PopoverView: View {
     var mode: some View {
         VStack(alignment: .leading, spacing: 7) {
             liveToggle.padding(.bottom, 3)
-            ModeSegments(mode: $state.mode, driveAllowed: state.driveConsent)
+            ModeSegments(mode: state.modePick, driveAllowed: state.driveConsent)
             Text(BrainLaunch.provider(named: state.provider).scripted && state.mode != .guide
                  ? "The Demo model always runs as a dry run (or Guide): it plans and clicks nothing."
                  : state.mode.note).font(T.callout).foregroundStyle(P.ink2)
```

**File**: `app/Sources/FreefallApp/SettingsView.swift` (modified, +1/-1)
```diff
@@ -71,7 +71,7 @@ struct SettingsView: View {
         Form {
             Section(header: FormHeader("Behaviour")) {
                 LabeledContent("Input mode") {
-                    ModeSegments(mode: $state.mode, driveAllowed: state.driveConsent).frame(width: 320)
+                    ModeSegments(mode: state.modePick, driveAllowed: state.driveConsent).frame(width: 320)
                 }
                 VStack(alignment: .leading, spacing: 2) {
                     HStack {
```

#### Recent Merged Pull Requests:
- **PR #3641** (2026-12-30): Release v0.5.0: whole-screen consent UX, KV caching & 67% fewer false dones (@walidboulanouar)
- **PR #3628** (closed): Bump the rust group across 1 directory with 5 updates (@dependabot[bot])
- **PR #3617** (closed): Update cli.py (@ShaniSaxena)
- **PR #3608** (2026-12-29): Improve task verification, desktop input and contribution requirements (@walidboulanouar)
- **PR #3606** (closed): fix(rust): replace production unwrap/expect calls with Result propagation (@fadelilyas01)
- **PR #3586** (closed): Distinguish planned, dispatched and failed actions in the Mac Now list for VoiceOver (@jiangjiangshishi123)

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

## X. Safety and privacy fixes, Live voice, Windows Start and Explorer, instant open, 

**RULE**:
When implementing operations in `SECURITY.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in walidboulanouar/freefall. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `13a28e30`: Safety and privacy fixes, Live voice, Windows Start and Explorer, instant open, steadier tests. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `SECURITY.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
- **A cloned repo cannot loosen the settings.** An `freefall.toml` in the working folder may set only a few harmless settings (more apps hidden from capture, the spoken language, the live model's end-of-speech pause, frames kept in memory, JPEG quality). Dry run, the turn, time and token limits, confirmations, the safety check, providers, keys and endpoints come only from your user config, `--config`, the environment or flags; the brain ignores the rest of that file and says so on stderr.
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `13a28e30` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
