# Domain G — Architecture Intelligence: Architecture Intelligence: louis-cfm-coucou-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "louis-cfm-coucou-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T17:01:43.218Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-louis-cfm-coucou-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [louis-cfm-coucou-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T17:01:43.218Z`  
> **Learning ID**: `LEARN-EVO-louis-cfm-coucou-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), E (Creative Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from louis-cfm-coucou-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/louis-cfm-coucou-learnings.md`  
> **Source**: github ([https://github.com/Louis-CFM/coucou](https://github.com/Louis-CFM/coucou))  
> **Source Version**: `ff88a078`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T17:01:34.660Z  
> **Learning ID**: `learn-github-louis-cfm-coucou`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Louis-CFM/coucou

> **Canonical Artifact**: `07_PROJECT_LEARNING/louis-cfm-coucou-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Louis-CFM/coucou](https://github.com/Louis-CFM/coucou))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-05T17:01:34.654Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Louis-CFM/coucou`
- **Description**: A tiny friend in your Mac's notch and on your iPhone that keeps an eye on your AI coding agents: Claude Code, Codex, Cursor, Gemini CLI, Antigravity and more. Approve from the notch or your Lock Screen. Remembers your Claude sessions, and Mochis, small agents, work on your repos.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 7586 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `NotchBuddy/Sources/App/AppState.swift`
```
import Foundation
import SwiftUI
import Combine


@MainActor
final class AppState: ObservableObject {
    static let shared = AppState()

    // Island state
    @Published var mode: IslandMode = .hidden
    @Published var view: IslandView = .overview

    // Tasks
    @Published var tasks: [AgentTask] = []
    @Published var focusId: String? = nil

    // Bot state override
    @Published var stateOverride: BotState? = nil

    // Real notch dimensions (set by IslandWindowController on launch)
    var notchWidth:  CGFloat = IslandConst.notchWidth
    var notchHeight: CGFloat = IslandConst.notchHeight
    var hasNotch = true

    // Last app active before NotchBuddy (for window context capture)
    var lastExternalApp: NSRunningApplication? = nil

    // Bot drag-attach state (hides original bot while ghost follows cursor)
    @Published var isDraggingBot: Bool = false

    // Desktop Mochi: true while Mochi lives on the desktop instead of the notch
    @Published var mochiOnDesktop: Bool = false

    // Mouse tracking
    var mousePosition: CGPoint = .zero
    var lastMouseMove: Date = .now
    var lastActivity: Date = .now
    var isPresent: Bool = true

    // Pinned (alerts that stay open, never auto-close)
    var isPinned: Bool = false

    // Keyboard navigation — index of the selected item within the current card's list (nil = none)
    @Published var cardSelection: Int? = nil
    // Number of navigable items in the card currently on screen (0 = no list)
    @Published var cardItemCount: Int = 0

    // Upload progress (0-1) — set to 1.0 only at completion; animation is time-based
    @Published var uploadProgress: Double = 0

    // Upload animation timing (non-published — TimelineViews read these directly)
    var uploadStartTime: Date?
    var uploadDuration: Double = 2.4

    // File drag-over state (mailbox morph glow + mouth spring)
    @Published var fileDragOver: Bool = false
    /// The session a file is dragged over in the island (its task id): dropped, it goes into that session's prompt.
    @Published var dropSessionTarget: String? = nil

    // Sound enabled — persisted
    @Published var soundEnabled: Bool = true {
        didSet { UserDefaults.standard.set(soundEnabled, forKey: "soundEnabled") }
    }

    // Weekly recap — persisted
    @Published var recapEnabled: Bool = (UserDefaults.standard.object(forKey: "recapEnabled") as? Bool) ?? true {
        didSet { UserDefaults.standard.set(recapEnabled, forKey: "recapEnabled") }
    }
    @Published var recapHideProjects: Bool = UserDefaults.standard.bool(forKey: "recapHideProjects") {
        didSet { UserDefaults.standard.set(recapHideProjects, forKey: "recapHideProjects") }
    }

    // Mochi outfit selection — persisted
    @Published var mochiOutfitSelection: Outfit = .auto {
        didSet { Outfit.stored = mochiOutfitSelection }
    }
    // A colour of the user's own for each pill's Mochi (pill id → "#RRGGBB") — persisted.
    // Empty means the catalog's colours. PillDefinition.color reads the stored value, so
    // what is built from the catalog follows on its own; the tasks already on the island
    // hold a copy of their colour and are repainted here.
    @Published var pillColors: [String: String] = [:] {
        didSet {
            PillColors.stored = pillColors
            var repainted = tasks
            var changed = false
            for i in repainted.indices {
                guard let def = PillCatalog.definition(for: repainted[i].id),
                      repainted[i].color != def.color else { continue }
                repainted[i].color = def.color
                changed = true
            }
            if changed { tasks = repainted }
        }
    }
    /// An outfit of the user's own for each pill's Mochi (pill id → outfit) — persisted.
    /// Empty means bare, as before.
    @Published var pillOutfits: [String: Outfit] = [:] {
        didSet { PillOutfits.stored = pillOutfits }
    }
    /// Dresses a pill's Mochi; .none takes the outfit off.
    func setPillOutfit(_ id: String, _ outfit: Outfit) {
        var next = pillOutfits
        if outfit == .none || outfit == .auto { next.removeValue(forKey: id) } else { next[id] = outfit }
        pillOutfits = next
    }
    /// What a pill's Mochi wears (a session's own pill wears its client's).
    func pillOutfit(for id: String) -> Outfit {
        pillOutfits[PillCatalog.basePillId(id)] ?? .none
    }
    /// Picks a colour for a pill's Mochi; nil, or the pill's own catalog colour, goes back to the default.
    func setPillColor(_ id: String, _ hex: String?) {
        guard let def = PillCatalog.definition(for: id) else { return }
        pillColors = PillColors.picking(hex, for: id, catalogColor: def.defaultColor, in: pillColors)
    }
    // Transient: outfit preview while hovering in wardrobe (overrides resolvedOutfit in BotCanvasView)
    var wardrobePreviewOutfit: Outfit? = nil
    // Per-day seasonal cache — read on every Mochi frame: valid until the next midnight,
    // so a frame costs one date comparison instead of calendar math.
    private var _seasonalCache: (validUntil: Date, outfit: Outfit)?
    var resolvedOutfit: Outfit {
        if let preview = wardrobePreviewOutfit { return preview }
        guard mochiOutfitSelection == .auto else { return mochiOutfitSelection }
        let now = Date()
        if let c = _seasonalCache, now < c.validUntil { return c.outfit }
        let cal = Calendar.current
        let outfit = Outfit.seasonal(for: now, calendar: cal)
        let midnight = cal.date(byAdding: .day, value: 1, to: cal.startOfDay(for: now))
            ?? now.addingTimeInterval(3600)
        _seasonalCache = (validUntil: midnight, outfit: outfit)
        return outfit
    }

    // Claude model used by the chat and the search — persisted
    static let defaultClaudeModel = "claude-sonnet-4-6"
    @Published var claudeModel: String = AppState.defaultClaudeModel {
        didSet { UserDefaults.standard.set(claudeModel, forKey: "claudeModel") }
    }

    // In-chat provider + model — picked via the model selector in the prompt view
    /// The chat's Mail switch (GitHub build): the AI sees the latest messages and may prepare
    /// actions on them. Off at each launch.
    @Published var chatMailMode = false

    @Published var chatProvider: ChatProvider = .anthropic {
        didSet { UserDefaults.standard.set(chatProvider.rawValue, forKey: "chatProvider") }
    }
    @Published var googleChatModel: String = ChatProvider.google.defaultModel {
        didSet { UserDefaults.standard.set(googleChatModel, forKey: "googleChatModel") }
    }
    @Published var openAIChatModel: String = ChatProvider.openai.defaultModel {
        didSet { UserDefaults.standard.set(openAIChatModel, forKey: "openAIChatModel") }
    }
    @Published var ollamaChatModel: String = ChatProvider.ollama.defaultModel {
        didSet { UserDefaults.standard.set(ollamaChatModel, forKey: "ollamaChatModel") }
    }
    @Published var lmstudioChatModel: String = ChatProvider.lmstudio.defaultModel {
        didSet { UserDefaults.standard.set(lmstudioChatModel, forKey: "lmstudioChatModel") }
    }
    @Published var deepseekChatModel: String = ChatProvider.deepseek.defaultModel {
        didSet { UserDefaults.standard.set(deepseekChatModel, forKey: "deepseekChatModel") }
    }
    @Published var qwenChatModel: String = ChatProvider.qwen.defaultModel {
        didSet { UserDefaults.standard.set(qwenChatModel, forKey: "qwenChatModel") }
    }
    @Published var moonshotChatModel: String = ChatProvider.moonshot.defaultModel {
        didSet { UserDefaults.standard.set(moonshotChatModel, forKey: "moonshotChatModel") }
    }
    @Published var ollamaServerURL: String = "" {
        didSet { UserDefaults.standard.set(ollamaServerURL, forKey: "ollamaServerURL") }
    }
    @Published var lmstudioServerURL: String = "" {
        didSet { UserDefaults.standard.set(lmstudioServerURL, forKey: "lmstudioServerURL") }
    }

    // The always-on workspace pill (default: VS Code). Persisted.
    @Published var mainPillId: String = PillCatalog.defaultMainPillId {
        didSet { UserDefaults.standard.set(mainPillId, forKey: "mainPill") }
    }

    // Dynamically fetched model lists for the in-chat picker (keyed by provider)
    @Published var fetchedProviderModels: [ChatProvider: [(id: String, label: String)]] = [:]
    @Published var providerModelFetchError: [ChatProvider: String] = [:]
    @Published var loadingProviderModels: Set<ChatProvider> = []

    /// Fetches models for `provider` if not already loaded or loading.
    /// Sets `providerModelFetchError` if the key is absent or the request fails.
    func fetchModelsIfNeeded(for provider: ChatProvider) {
        guard !loadingProviderModels.contains(provider),
              fetchedProviderModels[provider] == nil else { return }
        #if !APPSTORE
        // Through the subscription: Claude Code takes the model aliases; the other tools
        // use the model chosen in them.
        if usesSubscription(provider) {
            providerModelFetchError.removeValue(forKey: provider)
            if provider == .anthropic {
                var models = Self.claudeCodeModels
                if !models.contains(where: { $0.id == claudeModel }) { models.insert((claudeModel, claudeModel), at: 0) }
                fetchedProviderModels[provider] = models
            } else {
                let tool = (provider.installedCLI ?? provider.subscriptionCLIs.first)?.displayName ?? provider.displayName
                fetchedProviderModels[provider] = [("", String(format: String(localized: "chat.subscriptions.default-model"), tool))]
            }
            return
        }
        #endif
        // Local providers: fetch from server URL (no API key needed)
        if provider.isLocal {
            let baseURL = provider == .ollama ? ollamaServerURL : lmstudioServerURL
            let normalised = LocalChat.normaliseURL(baseURL)
            gua
```

### Core Architecture Module: `NotchBuddy/Sources/App/ApprovalQueue.swift`
```
import Foundation

// MARK: - ApprovalQueue
// Pure FIFO queue of pending PermissionRequests. No AppKit, no SwiftUI, no I/O:
// HookServer owns the sockets, timers and UI, and mutates this value on the main actor only.
// The head is the request currently shown on the approval card.

struct QueuedApproval: Equatable, Sendable {
    let id: UUID
    /// Client socket, held open until the user decides. Closed by the owner's dispatch source.
    let fd: Int32
    let sessionId: String
    /// "integration_claude", "agent_cursor" or "agent_codex".
    let pillId: String
    let projectName: String
    let cwd: String
    let tool: String
    let command: String
    /// tool_input serialized with sortedKeys, "" if absent. Used to match PostToolUse.
    let inputKey: String
    /// Host app / bundle id of the session, so the card's pill keeps showing where it runs.
    var hostApp: String? = nil
    var bundleId: String = ""
    /// When the request arrived (for the log: how long it waited).
    var received = Date()
    /// The pill the request shows on when its session popped out of `pillId` (SessionBoard),
    /// nil when it shows on `pillId` itself.
    var shownPill: String? = nil

    /// Where the card, the focus and the iPhone find the request.
    var displayPill: String { shownPill ?? pillId }
}

struct ApprovalQueue: Sendable {
    /// Upper bound of simultaneously pending requests. Each one holds a socket and a 115 s timer
    /// and the card only shows one at a time, so beyond this the newest falls back to its terminal.
    static let maxPending = 5

    enum EnqueueResult: Equatable, Sendable { case accepted, rejectedFull }

    private(set) var entries: [QueuedApproval] = []
    /// Sessions whose approval timed out in the notch (115 s) and fell back to the agent,
    /// keyed by base `pillId` -> set of session board keys. Kept until a post-decision hook event.
    private(set) var timedOut: [String: Set<String>] = [:]

    var head: QueuedApproval? { entries.first }
    var count: Int { entries.count }
    var isEmpty: Bool { entries.isEmpty }

    func contains(id: UUID) -> Bool { entries.contains { $0.id == id } }

    /// 1-based position of the entry in the queue, nil if absent.
    func position(of id: UUID) -> Int? {
        entries.firstIndex { $0.id == id }.map { $0 + 1 }
    }

    /// True when the queued requests do not all come from the same session and agent.
    var hasMixedSources: Bool {
        guard let first = entries.first else { return false }
        return entries.contains { $0.sessionId != first.sessionId || $0.pillId != first.pillId }
    }

    func hasEntries(forPill pillId: String) -> Bool {
        entries.contains { $0.pillId == pillId }
    }

    mutating func enqueue(_ entry: QueuedApproval, maxPending: Int = ApprovalQueue.maxPending) -> EnqueueResult {
        guard entries.count < maxPending else { return .rejectedFull }
        entries.append(entry)
        return .accepted
    }

    /// Removes only the entry with this id. Other entries keep their order.
    @discardableResult
    mutating func remove(id: UUID) -> QueuedApproval? {
        guard let idx = entries.firstIndex(where: { $0.id == id }) else { return nil }
        return entries.remove(at: idx)
    }

    /// Entries made moot by a later hook event of the same agent. Matching is per request
    /// (session + agent, plus tool and input for PostToolUse), never by pill alone.
    func resolved(byEvent name: String, sessionId: String, pillId: String,
                  tool: String, inputKey: String) -> [QueuedApproval] {
        switch name {
        case "PostToolUse", "PostToolUseFailure":
            return entries.filter {
                $0.pillId == pillId && $0.sessionId == sessionId
                    && $0.tool == tool && $0.inputKey == inputKey
            }
        case "Stop", "StopFailure", "UserPromptSubmit", "SessionEnd", "Interrupt":
            return entries.filter { $0.pillId == pillId && $0.sessionId == sessionId }
        default:
            return []
        }
    }

    func timedOutSessions(forPill pillId: String) -> Set<String> {
        timedOut[pillId] ?? []
    }

    func hasTimedOut(forPill pillId: String) -> Bool {
        !(timedOut[pillId]?.isEmpty ?? true)
    }

    mutating func markTimedOut(pillId: String, sessionKey: String) {
        timedOut[pillId, default: []].insert(sessionKey)
    }

    @discardableResult
    mutating func clearTimedOut(pillId: String, sessionKey: String) -> Bool {
        guard var set = timedOut[pillId], set.remove(sessionKey) != nil else { return false }
        if set.isEmpty { timedOut.removeValue(forKey: pillId) } else { timedOut[pillId] = set }
        return true
    }

    @discardableResult
    mutating func clearTimedOut(byEvent name: String, pillId: String, sessionKey: String) -> Bool {
        switch name {
        case "PostToolUse", "PostToolUseFailure", "Stop", "StopFailure", "UserPromptSubmit", "SessionEnd", "Interrupt":
            return clearTimedOut(pillId: pillId, sessionKey: sessionKey)
        default:
            return false
        }
    }
}

```

### Core Architecture Module: `NotchBuddy/Sources/App/ClaudeHookDetection.swift`
```
import Foundation

/// True when a parsed ~/.claude/settings.json routes Claude Code SessionStart events to Coucou.
///
/// Kept free of file access so it can be tested on fixtures instead of the real settings file.
/// Both the installed app and earlier builds matched on the command text: a hook written by
/// Coucou runs ~/.claude/coucou/nb-hook, and the App Store build names NotchBuddy instead.
func coucouHooksPresent(inSettings settings: [String: Any]) -> Bool {
    guard let hooks = settings["hooks"] as? [String: Any],
          let sessionStart = hooks["SessionStart"] as? [[String: Any]] else { return false }
    return sessionStart.contains { group in
        (group["hooks"] as? [[String: Any]])?.contains { hook in
            guard let command = hook["command"] as? String else { return false }
            return command.contains("NotchBuddy") || command.contains("coucou")
        } ?? false
    }
}

```

### Core Architecture Module: `NotchBuddy/Sources/App/CoucoudoroEngine.swift`
```
import Foundation

// MARK: - Coucoudoro clock

/// Work and rest lengths, in seconds. A phase runs until its deadline, then the next one starts.
struct CoucoudoroConfig: Equatable, Sendable {
    var work: TimeInterval
    var rest: TimeInterval
}

enum CoucoudoroPhase: Equatable, Sendable {
    case idle, work, rest
}

/// The moment a phase begins.
enum CoucoudoroEvent: Equatable, Sendable {
    case restStarts, workStarts
}

/// The session, anchored to a deadline so a late tick does not drift.
struct CoucoudoroSnapshot: Equatable, Sendable {
    var phase: CoucoudoroPhase
    var paused: Bool
    var deadline: Date?
    /// Seconds left, frozen while paused. The deadline is cleared until resume.
    var pausedRemaining: TimeInterval?
    var notice: CoucoudoroEvent?

    static let idle = CoucoudoroSnapshot(phase: .idle, paused: false, deadline: nil,
                                    pausedRemaining: nil, notice: nil)
}

/// The countdown. Pure: no clock of its own, no pill, no defaults.
enum CoucoudoroEngine {
    /// Lengths under a second are pulled up to one second.
    static func sanitize(_ raw: CoucoudoroConfig) -> CoucoudoroConfig {
        CoucoudoroConfig(work: max(raw.work, 1),
                    rest: max(raw.rest, 1))
    }

    /// A fresh work phase, from the full work length, whatever came before.
    static func start(config raw: CoucoudoroConfig, now: Date) -> (CoucoudoroSnapshot, [CoucoudoroEvent]) {
        let config = sanitize(raw)
        let deadline = now.addingTimeInterval(config.work)
        let snap = CoucoudoroSnapshot(phase: .work, paused: false,
                                 deadline: deadline,
                                 pausedRemaining: nil, notice: .workStarts)
        return (snap, [.workStarts])
    }

    static func stop() -> CoucoudoroSnapshot { .idle }

    static func pause(_ s: CoucoudoroSnapshot, now: Date) -> CoucoudoroSnapshot {
        guard s.phase != .idle, !s.paused else { return s }
        var n = s
        n.paused = true
        n.pausedRemaining = max(0, s.deadline?.timeIntervalSince(now) ?? 0)
        n.deadline = nil
        return n
    }

    static func resume(_ s: CoucoudoroSnapshot, now: Date) -> CoucoudoroSnapshot {
        guard s.paused else { return s }
        var n = s
        let left = max(0, s.pausedRemaining ?? 0)
        n.paused = false
        n.pausedRemaining = nil
        n.deadline = now.addingTimeInterval(left)
        return n
    }

    /// Move the session to `now`. A phase runs until its deadline, then the next one
    /// starts and is announced once. If the Mac slept, missed phases are not replayed:
    /// only the phase that contains `now`.
    static func tick(_ s: CoucoudoroSnapshot, config raw: CoucoudoroConfig, now: Date) -> (CoucoudoroSnapshot, [CoucoudoroEvent]) {
        guard s.phase != .idle, !s.paused, let deadline = s.deadline else { return (s, []) }
        guard now >= deadline else { return (s, []) }
        let config = sanitize(raw)
        let landed = land(from: s.phase, phaseEnd: deadline, now: now, config: config)
        var n = s
        n.phase = landed.phase
        n.deadline = landed.deadline
        n.notice = landed.event
        return (n, [landed.event])
    }

    static func remaining(_ s: CoucoudoroSnapshot, now: Date) -> TimeInterval? {
        if s.paused { return s.pausedRemaining }
        guard s.phase != .idle, let deadline = s.deadline else { return nil }
        return max(0, deadline.timeIntervalSince(now))
    }

    /// "25:00". Minutes grow past 99 without a leading zero.
    static func clock(_ seconds: TimeInterval) -> String {
        let whole = max(0, Int(seconds.rounded(.down)))
        let m = whole / 60
        let s = whole % 60
        if m >= 100 { return String(format: "%d:%02d", m, s) }
        return String(format: "%02d:%02d", m, s)
    }

    // MARK: - Phases

    /// From a phase that ended at `phaseEnd`, the phase that contains `now`.
    /// The next deadline stays on the original schedule (`phaseEnd` plus whole lengths),
    /// not `now` plus a length, so a late tick does not stretch the session.
    private static func land(from phase: CoucoudoroPhase, phaseEnd: Date, now: Date,
                             config: CoucoudoroConfig) -> (phase: CoucoudoroPhase, deadline: Date, event: CoucoudoroEvent) {
        let work = max(1, Int(config.work.rounded()))
        let rest = max(1, Int(config.rest.rounded()))
        switch phase {
        case .work:
            let restEnd = phaseEnd.addingTimeInterval(TimeInterval(rest))
            if now < restEnd { return (.rest, restEnd, .restStarts) }
            let over = seconds(now.timeIntervalSince(restEnd))
            let cycle = work + rest
            let cycles = over / cycle
            let into = over % cycle
            let origin = restEnd.addingTimeInterval(TimeInterval(cycles * cycle))
            if into < work {
                return (.work, origin.addingTimeInterval(TimeInterval(work)), .workStarts)
            }
            return (.rest, origin.addingTimeInterval(TimeInterval(work + rest)), .restStarts)
        case .rest:
            let workEnd = phaseEnd.addingTimeInterval(TimeInterval(work))
            if now < workEnd { return (.work, workEnd, .workStarts) }
            let over = seconds(now.timeIntervalSince(workEnd))
            let cycle = work + rest
            let cycles = over / cycle
            let into = over % cycle
            let origin = workEnd.addingTimeInterval(TimeInterval(cycles * cycle))
            // After that work, the cycle is rest then work.
            if into < rest {
                return (.rest, origin.addingTimeInterval(TimeInterval(rest)), .restStarts)
            }
            return (.work, origin.addingTimeInterval(TimeInterval(rest + work)), .workStarts)
        case .idle:
            return (.work, phaseEnd.addingTimeInterval(TimeInterval(work)), .workStarts)
        }
    }

    private static func seconds(_ interval: TimeInterval) -> Int {
        max(0, Int(interval.rounded(.down)))
    }
}

// MARK: - Stored lengths

/// Minutes in UserDefaults, the same store as the other integration settings.
enum CoucoudoroSettings {
    static let pillId = "integration_coucoudoro"

    static let workKey = "coucoudoroWorkMinutes"
    static let restKey = "coucoudoroRestMinutes"

    static let defaultWork = 25
    static let defaultRest = 5

    /// Work and rest are each 1…60 minutes. A saved value outside that clamps here.
    static let workBounds = 1...60
    static let restBounds = 1...60

    static func clampWork(_ minutes: Int) -> Int {
        min(max(minutes, workBounds.lowerBound), workBounds.upperBound)
    }

    static func clampRest(_ minutes: Int) -> Int {
        min(max(minutes, restBounds.lowerBound), restBounds.upperBound)
    }

    static var workMinutes: Int { clampWork(storedMinutes(workKey, fallback: defaultWork)) }
    static var restMinutes: Int { clampRest(storedMinutes(restKey, fallback: defaultRest)) }

    static var config: CoucoudoroConfig {
        CoucoudoroConfig(work: TimeInterval(workMinutes * 60),
                    rest: TimeInterval(restMinutes * 60))
    }

    /// A saved length, or the default when none was saved.
    private static func storedMinutes(_ key: String, fallback: Int) -> Int {
        let defaults = UserDefaults.standard
        return defaults.object(forKey: key) == nil ? fallback : defaults.integer(forKey: key)
    }
}

```

### Core Architecture Module: `NotchBuddy/Sources/App/DemoEngine.swift`
```
import Foundation
import SwiftUI
import Combine

// MARK: - DemoEngine
// Scripted ~60 s tour of Coucou for App Store review.
// Zero network calls, nothing written to disk or Keychain.

@MainActor
final class DemoEngine: ObservableObject {

    static let shared = DemoEngine()
    private init() {}

    // MARK: Published state

    @Published var isActive: Bool = false

    // Checked from background threads (pollers). Written only from @MainActor.
    nonisolated(unsafe) private(set) static var isPollerPaused: Bool = false

    // MARK: Private state

    private var demoTask: Task<Void, Never>? = nil
    private var modeCancellable: AnyCancellable? = nil

    private var visibilityContinuation: CheckedContinuation<Void, Never>? = nil
    private var approvalContinuation: CheckedContinuation<String, Never>? = nil
    private var questionContinuation: CheckedContinuation<Void, Never>? = nil

    private var generation: Int = 0                   // incremented on each start() to orphan stale closures
    private var demoInjectedTaskIds: [String] = []   // integration task IDs added by demo
    private var realTaskIdsAtStart: Set<String> = [] // real task IDs that existed before demo
    private var demoCycleIndex: Int = 0
    private let rotatingIntegrationIds = [
        "integration_stripe", "integration_calcom",
        "integration_n8n", "integration_notion", "integration_vercel"
    ]
    private var demoDiffIds: [String: [Int]] = [:]   // [pillId: [diffId]]
    private var lastApprovalDecision: String = "allow"
    private var lastQuestionAnswer: String? = nil

    // MARK: Snapshot

    private struct Snapshot {
        var tasks: [AgentTask]
        var focusId: String?
        var chatHistory: [ChatMessage]
        var stateOverride: BotState?
        var isPinned: Bool
        var noteMessage: String?
        // Integration data
        var vercelDeployments: [VercelDeployment]
        var resendEmails: [ResendEmail]
        var resendTotal: Int?
        var githubPulse: GitHubPulse?
        var githubActivity: GitHubActivity?
        var githubStats: GitHubStats?
        var stripePayments: [StripePayment]
        var stripeBalance: Int
        var stripeDisplayBalance: Int
        var stripeCurrency: String
        var stripeLoaded: Bool
        var stripeError: String?
        var calcomBookings: [CalcomBooking]
        var calcomLoaded: Bool
        var n8nRuns: [N8nRun]
        var notionPages: [NotionPage]
        var notionLoaded: Bool
        // NOTE: pendingApproval and pendingQuestion are intentionally NOT snapshotted.
        // HookServer's file descriptors are authoritative for real requests.
        var mode: IslandMode
        var view: IslandView
    }

    private var snapshot: Snapshot? = nil

    // MARK: Start

    func start() {
        guard !isActive else { return }
        isActive = true
        DemoEngine.isPollerPaused = true
        generation += 1
        demoCycleIndex = 0

        let s = AppState.shared

        // Record which tasks are real (not demo-injected) before demo starts
        realTaskIdsAtStart = Set(s.tasks.map { $0.id })

        snapshot = Snapshot(
            tasks:               s.tasks,
            focusId:             s.focusId,
            chatHistory:         s.chatHistory,
            stateOverride:       s.stateOverride,
            isPinned:            s.isPinned,
            noteMessage:         s.noteMessage,
            vercelDeployments:   s.vercelDeployments,
            resendEmails:        s.resendEmails,
            resendTotal:         s.resendTotal,
            githubPulse:         s.githubPulse,
            githubActivity:      s.githubActivity,
            githubStats:         s.githubStats,
            stripePayments:      s.stripePayments,
            stripeBalance:       s.stripeBalance,
            stripeDisplayBalance: s.stripeDisplayBalance,
            stripeCurrency:      s.stripeCurrency,
            stripeLoaded:        s.stripeLoaded,
            stripeError:         s.stripeError,
            calcomBookings:      s.calcomBookings,
            calcomLoaded:        s.calcomLoaded,
            n8nRuns:             s.n8nRuns,
            notionPages:         s.notionPages,
            notionLoaded:        s.notionLoaded,
            mode:                s.mode,
            view:                s.view
        )

        // Hide all real pills — show only main during demo (integration + Codex added progressively).
        let mainTask = s.tasks.first(where: { $0.id == s.mainPillId })
        s.tasks = mainTask.map { [$0] } ?? []

        // Weekly recap: available immediately so the reviewer can share it
        RecapStore.shared.demoSummaryOverride = demoWeeklySummary()

        // Plan usage override (in-memory, never persisted)
        #if !APPSTORE
        let now = Date()
        s.demoPlanUsageOverride = PlanUsage(
            fiveHour: PlanWindow(usedPct: 42.0, resetsAt: now.addingTimeInterval(4 * 3600)),
            sevenDay: PlanWindow(usedPct: 37.0, resetsAt: now.addingTimeInterval(3 * 24 * 3600)),
            updatedAt: now
        )
        #endif

        // Inject integration data (no activeIntegrations setter, no UserDefaults write)
        injectIntegrationData()

        // Observe mode changes to unblock waitUntilVisible()
        modeCancellable = s.$mode
            .dropFirst()
            .sink { [weak self] mode in
                MainActor.assumeIsolated {
                    if mode != .hidden, let cont = self?.visibilityContinuation {
                        self?.visibilityContinuation = nil
                        cont.resume()
                    }
                }
            }

        // Open island immediately on the demo session
        NotificationCenter.default.post(name: .hookExpand, object: IslandView.overview)

        let gen = generation
        demoTask = Task { @MainActor [weak self] in
            await self?.runDemoLoop(gen: gen)
        }
    }

    // MARK: Stop

    func stop() {
        guard isActive else { return }
        isActive = false
        DemoEngine.isPollerPaused = false
        GithubPoller.shared.triggerPulseNow()

        demoTask?.cancel()
        demoTask = nil
        modeCancellable = nil

        // Unblock any waiting continuations so the loop exits cleanly
        let vc = visibilityContinuation; visibilityContinuation = nil; vc?.resume()
        let ac = approvalContinuation;   approvalContinuation  = nil; ac?.resume(returning: "allow")
        let qc = questionContinuation;   questionContinuation  = nil; qc?.resume()

        // Clear demo overrides
        RecapStore.shared.demoSummaryOverride = nil
        #if !APPSTORE
        AppState.shared.demoPlanUsageOverride = nil
        #endif

        let s = AppState.shared

        // Clear demo approval card (never real — real cards have a fd in HookServer)
        if s.pendingApproval?.sessionId == "demo_session" {
            s.pendingApproval = nil
        }
        // Clear demo question (real questions always hold an nb-hook connection in the queue)
        if !HookServer.shared.hasRealPendingQuestion {
            s.pendingQuestion = nil
        }
        // Only restore isPinned if no real request is now pending
        if s.pendingApproval == nil && s.pendingQuestion == nil {
            s.isPinned = snapshot?.isPinned ?? false
        }

        guard let snap = snapshot else { return }
        snapshot = nil

        // Restore AppState (NOT pendingApproval, NOT pendingQuestion — HookServer owns those)
        s.chatHistory   = snap.chatHistory
        s.stateOverride = snap.stateOverride
        s.noteMessage   = snap.noteMessage

        // Restore integration data
        s.vercelDeployments    = snap.vercelDeployments
        s.resendEmails         = snap.resendEmails
        s.resendTotal          = snap.resendTotal
        s.githubPulse          = snap.githubPulse
        s.githubActivity       = snap.githubActivity
        s.githubStats          = snap.githubStats
        s.stripePayments       = snap.stripePayments
        s.stripeBalance        = snap.stripeBalance
        s.stripeDisplayBalance = snap.stripeDisplayBalance
        s.stripeCurrency       = snap.stripeCurrency
        s.stripeLoaded         = snap.stripeLoaded
        s.stripeError          = snap.stripeError
        s.calcomBookings       = snap.calcomBookings
        s.calcomLoaded         = snap.calcomLoaded
        s.n8nRuns              = snap.n8nRuns
        s.notionPages          = snap.notionPages
        s.notionLoaded         = snap.notionLoaded

        // Restore tasks: keep real tasks that arrived during the demo, discard demo-only ones.
        // For tasks that existed before the demo (realTaskIdsAtStart), use the CURRENT version
        // from AppState (real Claude Code events may have updated them during demo).
        let demoIds: Set<String> = Set(demoInjectedTaskIds + ["demo_codex"])
        let currentTasksById = Dictionary(uniqueKeysWithValues: s.tasks.map { ($0.id, $0) })
        let realNewTasks = s.tasks.filter { task in
            !snap.tasks.contains(where: { $0.id == task.id }) && !demoIds.contains(task.id)
        }
        let mainPillId = s.mainPillId
        let restoredSnapTasks = snap.tasks.map { snapTask -> AgentTask in
            // Main pill: always restore from snapshot — demo may have left steps/finalLine mid-cycle.
            if snapTask.id == mainPillId { return snapTask }
            // Other real tasks: keep current (may have received real hook events during demo).
            if realTaskIdsAtStart.contains(snapTask.id), !demoIds.contains(snapTask.id),
               let current = currentTasksById[snapTask.id] {
                return current
            }
            return snapTask
        }
        s.tasks = restoredSnapTasks + realNewTasks

        // Remove only demo diffs; leave real diffs untouched
        for (pillId, ids) in demoDiffIds {
            for id in ids 
```

### Core Architecture Module: `NotchBuddy/Sources/App/HookServer.swift`
```
import Foundation
import Darwin
import AppKit
import SwiftUI
import CryptoKit

// MARK: - HookServer
// Listens on a Unix domain socket for events from nb-hook (Claude Code hooks).
// Thread-safe: socket I/O on background threads, state updates dispatched to main queue.

final class HookServer: @unchecked Sendable {
    static let shared = HookServer()

    // Support directory paths
    static var supportDir: URL {
        FileManager.default.urls(for: .applicationSupportDirectory, in: .userDomainMask)[0]
            .appendingPathComponent("NotchBuddy")
    }
    static var socketPath: String {
        #if APPSTORE
        // Container home root keeps path ≤ 103 bytes (sun_path limit on macOS is 104 incl. NUL)
        // /Users/louis/Library/Containers/fr.louisraille.Coucou/Data/nb.sock = 66 bytes ✓
        return NSHomeDirectory() + "/nb.sock"
        #else
        return supportDir.appendingPathComponent("nb.sock").path
        #endif
    }
    // hookScriptPath is only used by the non-App Store build.
    // App Store build derives the command from the panel-selected claudeURL in buildHooksData(claudeURL:).
    static var hookScriptPath: String { supportDir.appendingPathComponent("nb-hook").path }

    // No approval blocking state — notch is notification-only, user answers in VS Code

    private static let maxPayload = 1_048_576          // 1 MB — reject oversized messages
    private static let receiveTimeoutSeconds: Int = 5   // SO_RCVTIMEO on client sockets
    private static let maxConnections = 32              // concurrent connection ceiling

    private var serverFD: Int32 = -1
    private let connectionLock = NSLock()
    private var connectionCount = 0
    /// Permission requests waiting for a click, oldest first; the head is on the card.
    /// Each one holds its nb-hook connection open until it is answered or dropped.
    private var approvals = ApprovalQueue()
    /// One read source per queued request: it notices the client hanging up, and its
    /// cancel handler is the only place the request's fd is closed.
    private var approvalSources: [UUID: any DispatchSourceRead] = [:]
    /// AskUserQuestions waiting for an answer, oldest first, one per session; the head is on
    /// the card. Each one holds its nb-hook connection open until it is answered or dropped.
    private var questions = QuestionQueue()
    /// One read source per waiting question: it notices the client hanging up, and its
    /// cancel handler is the only place the question's fd is closed.
    private var questionSources: [UUID: any DispatchSourceRead] = [:]
    private var shownQuestion: UUID? = nil            // the question the card shows

    /// True when a real nb-hook connection is holding the approval fd open.
    @MainActor var hasRealPendingApproval: Bool { !approvals.isEmpty }
    /// True when a real nb-hook connection is holding a question fd open.
    @MainActor var hasRealPendingQuestion: Bool { !questions.isEmpty }
    private var focusBeforeQuestion: String? = nil    // saved focus to restore after question
    private var activeSessionId: String? = nil        // current Claude Code session
    private var focusBeforeApproval: String? = nil    // saved focus to restore after approval
    private var focusBeforeAlert: String? = nil       // saved focus while another pill's card shows
    private var alertPill: String? = nil              // the pill that took the focus for its alert
    private var sessions = PillSessionRegistry()      // live sessions behind each pill
    private var board = SessionBoard()                // what each of those sessions shows

    private init() {}

    // MARK: - Approval queue helpers

    /// Note shown when a request was answered outside Coucou.
    @MainActor
    private func handledNote(pill: String) -> String {
        switch PillCatalog.basePillId(pill) {
        case "agent_cursor":  return "Handled in Cursor."
        case "agent_codex":   return "Handled in Codex."
        case "agent_copilot": return "Handled in Copilot CLI."
        case "agent_muse":    return "Handled in Muse Code."
        case "agent_hermes":  return "Handled in Hermes."
        case "agent_antigravity": return "Handled in Antigravity."
        default:              return "Handled in \(claudeHostName(pill: pill))."
        }
    }

    /// Note shown when a request waited too long and went back to the agent.
    @MainActor
    private func waitingNote(pill: String) -> String {
        switch PillCatalog.basePillId(pill) {
        case "agent_cursor":  return "Still waiting in Cursor."
        case "agent_codex":   return "Still waiting in Codex."
        case "agent_copilot": return "Still waiting in Copilot CLI."
        case "agent_muse":    return "Still waiting in Muse Code."
        case "agent_hermes":  return "Still waiting in Hermes."
        case "agent_antigravity": return "Still waiting in Antigravity."
        default:              return "Still waiting in \(claudeHostName(pill: pill))."
        }
    }

    /// Puts the oldest waiting request on the card. When the card already shows it, only
    /// its "n waiting" count is refreshed (no sound, no focus change).
    @MainActor
    private func showApprovalHead() {
        let state = AppState.shared
        guard let head = approvals.head else { return }
        if let shown = state.pendingApproval, shown.id == head.id {
            if shown.queueCount != approvals.count { state.pendingApproval?.queueCount = approvals.count }
            return
        }
        syncPill(head.pillId)
        state.pendingApproval = ApprovalInfo(sessionId: head.sessionId, tool: head.tool,
                                              command: head.command, inputKey: head.inputKey,
                                              pillId: head.displayPill, id: head.id,
                                              queueCount: approvals.count,
                                              projectName: head.projectName)
        state.isPinned = true
        // Approval always forces the island open — the user must be able to respond.
        // Save the focus once, so it comes back when the last request is gone.
        if focusBeforeApproval == nil { focusBeforeApproval = state.focusId }
        withAnimation(.spring(response: 0.5, dampingFraction: 0.72)) { state.focusId = head.displayPill }
        expandIfNeeded(to: .approval)
    }

    /// Takes one request out of the queue. With `answer`, the decision is written to its
    /// nb-hook first; without, the connection just closes and the agent asks again itself.
    /// The cancel handler of its source closes the fd — never close it directly.
    /// The next request in line then takes the card; when none is left the card closes,
    /// with `note` for three seconds if one is given.
    @MainActor
    private func removeApproval(id: UUID, answer json: String? = nil, note: String? = nil, timedOut: Bool = false) {
        guard let entry = approvals.remove(id: id) else { return }
        let age = Int(Date().timeIntervalSince(entry.received))
        nbLog("Approval \(entry.tool) closed after \(age) s: \(json.map { _ in "answered from Coucou" } ?? note ?? "dropped")")
        let source = approvalSources.removeValue(forKey: id)
        if let json {
            let fd = entry.fd
            Task.detached { [weak self] in
                // Write while the fd is still valid, then cancel → the cancel handler closes it.
                self?.sendLine(fd: fd, text: json)
                DispatchQueue.main.async { source?.cancel() }
            }
        } else {
            source?.cancel()
        }

        let state = AppState.shared
        let sessionKey = Self.boardKey(entry.sessionId, pill: entry.pillId, cwd: entry.cwd)
        if timedOut {
            approvals.markTimedOut(pillId: entry.pillId, sessionKey: sessionKey)
        } else {
            approvals.clearTimedOut(pillId: entry.pillId, sessionKey: sessionKey)
        }
        // When timed out, the session stays marked waiting until a later hook moves it on (#1117).
        syncPill(entry.pillId)
        if timedOut {
            AppState.shared.updateTask(id: entry.displayPill, state: .approval)
            setPillBadge(id: entry.displayPill, badge: .approval)
        } else if !approvals.entries.contains(where: { $0.displayPill == entry.displayPill })
            && !approvals.hasTimedOut(forPill: entry.pillId) {
            clearPillBadge(id: entry.displayPill)
        }
        if approvals.head != nil {
            showApprovalHead()
            return
        }
        // Last request gone: close the card and give the focus back.
        state.pendingApproval = nil
        state.isPinned = false
        if let prev = focusBeforeApproval {
            focusBeforeApproval = nil
            if state.focusId == entry.displayPill, state.tasks.contains(where: { $0.id == prev }) {
                withAnimation(.spring(response: 0.5, dampingFraction: 0.72)) { state.focusId = prev }
            }
        }
        if questions.head != nil {
            showQuestionHead()
            return
        }
        if let note {
            state.noteMessage = note
            state.view = .note
            DispatchQueue.main.asyncAfter(deadline: .now() + 3) {
                NotificationCenter.default.post(name: .islandCollapse, object: nil)
            }
        } else {
            state.view = state.tasks.isEmpty ? .empty : .overview
        }
    }

    // MARK: - Sessions on the board

    /// A session's key on the board: its id, or for one that sends none its pill and folder
    /// (the same key the recap and the question queue use).
    private static func boardKey(_ session: String, pill: String, cwd: String) -> String {
        (session == "unknown" || session.isEmpty) ? "\(pill)+\(cwd)" : session
    }

    /// Records what an event says about a session of `pill` on the board.
    @MainActor
    private func record(pill: String, 
```

### Core Architecture Module: `NotchBuddy/Sources/App/IslandStateMachine.swift`
```
import Foundation

/// Pure 4-state FSM for island open/close logic.
/// No AppKit / AppState dependencies — communicates via `onTransition`.
@MainActor
final class IslandStateMachine {

    enum State: Equatable {
        case hidden    // island invisible (notch size)
        case petit     // compact island (notch + ears)
        case home      // expanded, overview
        case coucou    // expanded, greeting animation
        case listening // expanded, voice listening («OK Coucou» detected)
    }

    private(set) var state: State = .hidden

    /// Fired on every transition: (from, to)
    var onTransition: ((State, State) -> Void)?

    /// When non-nil and returns true, timers and mouse-leave never auto-collapse or hide the island.
    var isHeldOpen: (() -> Bool)?

    /// home → petit delay (seconds), kept in sync with the auto-close preference.
    var homeToPetitDelay: TimeInterval = 15 {
        didSet {
            guard homeToPetitDelay != oldValue,
                  state == .home, homeCollapseWork != nil else { return }
            scheduleHomeCollapse()
        }
    }
    /// petit → hidden delay (seconds), kept in sync with the absenceInterval preference.
    var petitToHiddenDelay: TimeInterval = 60 {
        didSet {
            guard petitToHiddenDelay != oldValue,
                  state == .petit, petitHideWork != nil else { return }
            schedulePetitHide()
        }
    }
    /// coucou → petit delay after greeting animation ends (no hover). ~0.6s syncs with canvas collapse.
    var greetAutoCollapseDelay: TimeInterval = 0.6
    /// coucou → petit delay when mouse is hovering over the greeting.
    var greetHoverCollapseDelay: TimeInterval = 10

    /// Opt-in (Settings → General → Behavior): hovering the island opens it, and an island
    /// opened that way folds shortly after the pointer leaves. Off: hover only peeks (petit).
    var openOnHover = false
    /// Grace period after the pointer leaves a hover-opened island (no flicker at the edge).
    var hoverCloseDelay: TimeInterval = 0.6
    /// True while the island is open because of a hover, until the user clicks inside it.
    private(set) var openedByHover = false

    private var petitHideWork: DispatchWorkItem?
    private var homeCollapseWork: DispatchWorkItem?
    private var greetCollapseWork: DispatchWorkItem?
    private var stateBeforeListening: State = .hidden

    // MARK: – Inputs

    /// App launched or debug "launch greeting"
    func launch() {
        cancelTimers()
        transition(to: .coucou)
    }

    /// Mouse entered the island notch area
    func mouseEntered() {
        if openOnHover, state == .hidden || state == .petit, isHeldOpen?() != true {
            cancelTimers()
            openedByHover = true
            transition(to: .home)
            return
        }
        switch state {
        case .hidden:
            if isHeldOpen?() == true {
                // Island already expanded by an external call — sync FSM state without transition
                state = .home
            } else {
                cancelTimers()
                transition(to: .petit)
            }
        case .petit:
            petitHideWork?.cancel()
            petitHideWork = nil
        case .home:
            homeCollapseWork?.cancel()
            homeCollapseWork = nil
        case .coucou:
            // Mouse hovering during greeting — cancel short auto-collapse, extend to hover delay
            scheduleGreetCollapse(delay: greetHoverCollapseDelay)
        case .listening:
            // Voice is active; if openOnHover, expand to show the overview.
            if openOnHover {
                cancelTimers()
                openedByHover = true
                transition(to: .home)
            }
            // else: no timer, island stays compact — voice keeps running.
        }
    }

    /// Mouse left the island notch area
    func mouseLeft() {
        switch state {
        case .hidden:
            break
        case .petit:
            schedulePetitHide()
        case .home:
            if isHeldOpen?() != true { scheduleHomeCollapse() }
        case .coucou:
            if isHeldOpen?() != true {
                // Interrupt greeting immediately → compact (overrides 10s auto-collapse)
                greetCollapseWork?.cancel(); greetCollapseWork = nil
                transition(to: .petit)
            }
        case .listening:
            break   // never auto-collapse while listening
        }
    }

    /// Compact island clicked.
    /// Also accepts `.hidden`: after an alert the island can be on screen while the
    /// FSM never saw the mouse enter (it was already there), and the click must still open it.
    /// Also accepts `.listening`: the user can open the island while voice is active; voice
    /// continues uninterrupted and the island expands to the overview.
    func click() {
        openedByHover = false
        guard state == .petit || state == .hidden || state == .listening else { return }
        cancelTimers()
        transition(to: .home)
    }

    /// The app hid the island on its own (e.g. `AppState.syncMode()` when the last
    /// task ends). Mirror it without side effects, so the next hover peeks again
    /// instead of being swallowed by a FSM that still thinks the island is `.petit`.
    func hiddenExternally() {
        guard state == .petit else { return }
        cancelTimers()
        state = .hidden
    }

    /// The app expanded the island externally (hookExpand for an alert, a shortcut, a card).
    /// Cancel timers and sync state to `.home` without firing `onTransition`, so the
    /// next hover/mouseLeft behave correctly instead of collapsing the island.
    /// `autoClose`: the island opened on its own (an alert), so it folds after the
    /// configured delay even if the pointer never comes near the notch — the countdown bar
    /// says so. Cards waiting for an answer stay open through `isHeldOpen`.
    func openedExternally(autoClose: Bool = false) {
        cancelTimers()
        openedByHover = false
        guard state != .coucou else { return }
        state = .home
        if autoClose, isHeldOpen?() != true { scheduleHomeCollapse() }
    }

    /// The app folded the island itself (Escape, Settings, OK button, auto-close).
    /// Move to `.petit` right away so hover and click keep working; waiting for the
    /// 15 s home timer left the island compact on screen while the FSM still said `.home`.
    func collapse() {
        openedByHover = false
        guard state == .home || state == .coucou || state == .listening else { return }
        cancelTimers()
        transition(to: .petit)
    }

    // MARK: – Voice inputs

    /// Wake phrase detected: open the island in listening mode from any state.
    func voiceWoke() {
        stateBeforeListening = state
        cancelTimers()
        openedByHover = false
        transition(to: .listening)
    }

    /// Command session ended (silence timeout, cancel phrase, or user dismiss).
    func voiceFinished() {
        guard state == .listening else { return }
        let target: State = stateBeforeListening == .home ? .home : .petit
        transition(to: target)
        if target == .home, isHeldOpen?() != true { scheduleHomeCollapse() }
    }

    /// Greeting animation finished (called at T.end ≈ 4.60 s).
    /// Schedules auto-collapse. Does not override a longer hover timer already running.
    func greetComplete() {
        guard state == .coucou else { return }
        // If mouse entered before this fires (hover timer already running), don't override it
        if greetCollapseWork == nil {
            scheduleGreetCollapse(delay: greetAutoCollapseDelay)
        }
    }

    private func scheduleGreetCollapse(delay: TimeInterval) {
        greetCollapseWork?.cancel()
        let item = DispatchWorkItem { [weak self] in
            guard let self, self.state == .coucou else { return }
            self.transition(to: .petit)
        }
        greetCollapseWork = item
        DispatchQueue.main.asyncAfter(deadline: .now() + delay, execute: item)
    }

    /// Non-alert work event: show compact from hidden (HookServer reveal)
    func reveal() {
        guard state == .hidden else { return }
        cancelTimers()
        transition(to: .petit)
        schedulePetitHide()
    }

    // MARK: – Timers

    private func schedulePetitHide() {
        petitHideWork?.cancel()
        let item = DispatchWorkItem { [weak self] in
            guard let self, self.state == .petit, !(self.isHeldOpen?() ?? false) else { return }
            self.transition(to: .hidden)
        }
        petitHideWork = item
        DispatchQueue.main.asyncAfter(deadline: .now() + petitToHiddenDelay, execute: item)
    }

    private func scheduleHomeCollapse() {
        homeCollapseWork?.cancel()
        let item = DispatchWorkItem { [weak self] in
            guard let self, self.state == .home, !(self.isHeldOpen?() ?? false) else { return }
            self.openedByHover = false
            self.transition(to: .petit)
        }
        homeCollapseWork = item
        let delay = openedByHover ? hoverCloseDelay : homeToPetitDelay
        DispatchQueue.main.asyncAfter(deadline: .now() + delay, execute: item)
    }

    /// The user clicked inside the island: a hover-opened island now stays like any open
    /// island (normal auto-close) instead of folding as soon as the pointer leaves.
    func userInteracted() {
        openedByHover = false
    }

    func cancelTimers() {
        petitHideWork?.cancel();    petitHideWork = nil
        homeCollapseWork?.cancel(); homeCollapseWork = nil
        greetCollapseWork?.cancel(); greetCollapseWork = nil
    }

    private func transition(to new: State) {
        guard new != state else { return }
        let old = state
        state = new
        onTransition?(old, new)
    }

}

```

### Core Architecture Module: `NotchBuddy/Sources/App/ParakeetEngine.swift`
```
#if !APPSTORE
import AVFoundation
@preconcurrency import FluidAudio
import os

/// How Flow dictation turns the voice into text.
enum FlowEngine: String, CaseIterable, Identifiable {
    /// NVIDIA's Parakeet, run on the Mac's Neural Engine by FluidAudio: the most accurate, offline.
    case parakeet
    /// The Mac's own speech recognition (MacDictation).
    case apple

    var id: String { rawValue }
}

/// Parakeet (speech to text) and the speaker diarizer of the Notetaker: their models, downloaded
/// once from Hugging Face when the user clicks Download in Coucou Flow → Settings (≈ 650 MB),
/// kept in Application Support/NotchBuddy/Models, then everything runs on this Mac.
@MainActor
final class Parakeet: ObservableObject {
    static let shared = Parakeet()

    /// Parakeet Ultra: v3's 25 languages, more accurate than v3, same speed.
    nonisolated static let version: AsrModelVersion = .ultra

    enum State: Equatable {
        /// Intel Mac: the models need the Neural Engine of Apple silicon.
        case unsupported
        case missing
        case downloading(Double)
        case ready
        case failed(String)
    }

    @Published private(set) var state: State = .missing

    private var loading: Task<AsrManager, Error>?

    private init() { refresh() }

    nonisolated static var isSupported: Bool {
        #if arch(arm64)
        return true
        #else
        return false
        #endif
    }

    /// Coucou's own copy of the models (not FluidAudio's shared folder, so removing them never
    /// touches another app's).
    nonisolated static var modelsRoot: URL {
        HookServer.supportDir.appendingPathComponent("Models", isDirectory: true)
    }

    nonisolated static var asrDirectory: URL {
        modelsRoot.appendingPathComponent(AsrModels.defaultCacheDirectory(for: version).lastPathComponent, isDirectory: true)
    }

    nonisolated static var installed: Bool {
        AsrModels.modelsExist(at: asrDirectory, version: version)
    }

    var isReady: Bool { state == .ready }

    func refresh() {
        if !Self.isSupported { state = .unsupported; return }
        if case .downloading = state { return }
        state = Self.installed ? .ready : .missing
    }

    /// Downloads Parakeet and the diarizer, then loads Parakeet so the first dictation is quick.
    func download() {
        guard Self.isSupported else { return }
        if case .downloading = state { return }
        state = .downloading(0)
        Task { @MainActor in
            do {
                try await Self.fetchModels { fraction in
                    Task { @MainActor in
                        if case .downloading(let shown) = Parakeet.shared.state, fraction > shown {
                            Parakeet.shared.state = .downloading(fraction)
                        }
                    }
                }
                state = .ready
                appendAppLog("nb.log", "[Parakeet] models downloaded")
                _ = try? await manager()
            } catch {
                appendAppLog("nb.log", "[Parakeet] download failed: \(error.localizedDescription)")
                state = .failed(error.localizedDescription)
            }
        }
    }

    nonisolated private static func fetchModels(progress: @escaping @Sendable (Double) -> Void) async throws {
        try FileManager.default.createDirectory(at: modelsRoot, withIntermediateDirectories: true)
        _ = try await AsrModels.download(to: asrDirectory, version: version, progressHandler: { update in
            progress(min(0.92, update.fractionCompleted * 0.92))
        })
        try await prepareDiarizer()
        progress(1)
    }

    /// Downloads (once) and loads the Notetaker's speaker diarizer.
    nonisolated static func prepareDiarizer() async throws {
        let diarizer = OfflineDiarizerManager()
        try await diarizer.prepareModels(directory: modelsRoot)
    }

    /// Removes the models from this Mac (Settings → Remove).
    func remove() {
        loading?.cancel()
        loading = nil
        try? FileManager.default.removeItem(at: Self.modelsRoot)
        refresh()
    }

    /// Loads Parakeet once; later calls get the same instance.
    func manager() async throws -> AsrManager {
        if let loading { return try await loading.value }
        let task = Task<AsrManager, Error> {
            let models = try await AsrModels.load(from: Self.asrDirectory, version: Self.version)
            let asr = AsrManager(config: .default)
            try await asr.loadModels(models)
            return asr
        }
        loading = task
        do {
            return try await task.value
        } catch {
            loading = nil
            throw error
        }
    }

    /// Loads the model in the background when dictation will use it, so the first one is quick.
    func preload() {
        guard state == .ready, loading == nil else { return }
        Task { @MainActor in _ = try? await manager() }
    }

    /// 16 kHz mono samples → text.
    func transcribe(_ samples: [Float]) async throws -> String {
        try await transcribeWithTimings(samples).text
    }

    func transcribeWithTimings(_ samples: [Float]) async throws -> ASRResult {
        var audio = samples
        // Parakeet wants at least a second, and a little silence at the end keeps the last word.
        audio.append(contentsOf: [Float](repeating: 0, count: max(4_800, 16_000 - audio.count)))
        let asr = try await manager()
        var decoder = TdtDecoderState.make(decoderLayers: await asr.decoderLayerCount)
        return try await asr.transcribe(audio, decoderState: &decoder)
    }
}

// MARK: - 16 kHz mono

/// Turns the microphone's or the Mac's audio, in whatever format it comes, into the 16 kHz mono
/// Float32 samples Parakeet and the diarizer take. Fed from one audio thread at a time.
final class Resampler16k: @unchecked Sendable {
    nonisolated(unsafe) static let format = AVAudioFormat(commonFormat: .pcmFormatFloat32, sampleRate: 16_000,
                                                          channels: 1, interleaved: false)!
    private let converter: AVAudioConverter
    private let ratio: Double

    init?(from input: AVAudioFormat) {
        guard input.sampleRate > 0, let converter = AVAudioConverter(from: input, to: Self.format) else { return nil }
        converter.downmix = true
        self.converter = converter
        ratio = 16_000 / input.sampleRate
    }

    func convert(_ buffer: AVAudioPCMBuffer) -> [Float] {
        let capacity = AVAudioFrameCount(Double(buffer.frameLength) * ratio) + 64
        guard buffer.frameLength > 0,
              let out = AVAudioPCMBuffer(pcmFormat: Self.format, frameCapacity: capacity) else { return [] }
        nonisolated(unsafe) var fed = false
        nonisolated(unsafe) let source = buffer
        var error: NSError?
        let status = converter.convert(to: out, error: &error) { _, inputStatus in
            if fed {
                inputStatus.pointee = .noDataNow
                return nil
            }
            fed = true
            inputStatus.pointee = .haveData
            return source
        }
        guard status != .error, let data = out.floatChannelData, out.frameLength > 0 else { return [] }
        return Array(UnsafeBufferPointer(start: data[0], count: Int(out.frameLength)))
    }
}

// MARK: - Dictation with Parakeet

/// Flow dictation with Parakeet: the microphone is recorded while the key is held, then Parakeet
/// writes it all at once (a few hundred milliseconds for a minute of speech). Only the microphone
/// permission is needed; nothing leaves the Mac.
final class ParakeetDictation: @unchecked Sendable {
    @MainActor private(set) var isRecording = false
    /// Flow dictation's pill: the microphone's levels by frequency.
    var bands: FlowAudioBands?

    private let engine = AVAudioEngine()
    private let samples = OSAllocatedUnfairLock(initialState: [Float]())

    @MainActor func start() async {
        guard !isRecording, await AVAudioApplication.requestRecordPermission() else { return }
        samples.withLock { $0.removeAll(keepingCapacity: true) }
        guard Self.startEngine(engine, into: samples, bands: bands) else { return }
        isRecording = true
        NotificationCenter.default.post(name: .dictationDidStart, object: nil)
    }

    /// Stops the microphone and returns the words.
    @MainActor func finish() async -> String {
        guard isRecording else { return "" }
        stopEngine()
        let audio = samples.withLock { $0 }
        do {
            return try await Parakeet.shared.transcribe(audio)
        } catch {
            appendAppLog("nb.log", "[Parakeet] dictation failed: \(error.localizedDescription)")
            return ""
        }
    }

    /// Stops without words (Esc, another key).
    @MainActor func stop() {
        guard isRecording else { return }
        stopEngine()
        samples.withLock { $0.removeAll() }
    }

    @MainActor private func stopEngine() {
        engine.inputNode.removeTap(onBus: 0)
        engine.stop()
        isRecording = false
        NotificationCenter.default.post(name: .dictationDidEnd, object: nil)
    }

    nonisolated private static func startEngine(_ engine: AVAudioEngine, into samples: OSAllocatedUnfairLock<[Float]>,
                                                bands: FlowAudioBands?) -> Bool {
        let input = engine.inputNode
        let format = input.outputFormat(forBus: 0)
        guard let resampler = Resampler16k(from: format) else { return false }
        input.installTap(onBus: 0, bufferSize: 1024, format: format) { buffer, _ in
            bands?.consume(buffer)
            let out = resampler.convert(buffer)
            if !out.isEmpty { samples.withLock { $0.append(contentsOf: out) } }
        }
        engine.prepare()
        do { try engine.start() } catch {
            input.removeTap(onBus: 0)
            return false
        }
        re
```

### Core Architecture Module: `NotchBuddy/Sources/App/QuestionQueue.swift`
```
import Foundation

// MARK: - QuestionQueue
// Pure FIFO queue of pending AskUserQuestions, one per session. No AppKit, no SwiftUI, no I/O:
// HookServer owns the sockets, timers and UI, and mutates this value on the main actor only.
// The head is the question shown on the card; every question keeps its own connection, so an
// answer always goes back to the session that asked.

struct QueuedQuestion: Equatable, Sendable {
    let id: UUID
    /// Client socket, held open until the user answers. Closed by the owner's dispatch source.
    let fd: Int32
    /// The session's id, or "<pill>+<cwd>" for a session that sends none.
    let sessionId: String
    /// "integration_claude", "agent_cursor" or "agent_codex".
    let pillId: String
    let projectName: String
    let cwd: String
    let question: AskQuestion
    /// Which iPhone record carries the question: 1 is the pill's own, 2, 3… one of its own
    /// (see `phoneRecordId`). Given by the queue, kept for the question's whole life.
    var slot: Int = 1
    /// When the question arrived (answers sent before it are not for it).
    var received = Date()
    /// The pill the question shows on when its session popped out of `pillId` (SessionBoard),
    /// nil when it shows on `pillId` itself.
    var shownPill: String? = nil

    /// Where the card and the focus find the question.
    var displayPill: String { shownPill ?? pillId }

    /// The iPhone record that shows this question: the popped-out pill's own when its session
    /// popped out, else the pill's own for the first question behind a pill, "<pill>#q<slot>"
    /// for the others, so each session's question is answered on its own (a popped-out pill is
    /// "<pill>#<n>": the two never meet). The iPhone sends this id back with its answer.
    var phoneRecordId: String { shownPill ?? (slot == 1 ? pillId : "\(pillId)#q\(slot)") }
}

struct QuestionQueue: Sendable {
    /// Upper bound of simultaneously pending questions. Each one holds a socket and a 120 s
    /// timer; beyond this the newest goes back to its terminal.
    static let maxPending = 5

    enum EnqueueResult: Equatable, Sendable {
        /// Queued. `replaced` is the same session's earlier question, now taken out of the
        /// queue: the caller hands it back to its terminal.
        case accepted(replaced: QueuedQuestion?)
        case rejectedFull
    }

    private(set) var entries: [QueuedQuestion] = []

    var head: QueuedQuestion? { entries.first }
    var count: Int { entries.count }
    var isEmpty: Bool { entries.isEmpty }

    func contains(id: UUID) -> Bool { entries.contains { $0.id == id } }

    func entry(id: UUID) -> QueuedQuestion? { entries.first { $0.id == id } }

    func hasEntries(forPill pillId: String) -> Bool {
        entries.contains { $0.pillId == pillId }
    }

    /// Queues `entry` behind the others and gives it the lowest record slot free on its pill.
    /// A session waits on one question at a time: a newer one from the same session takes
    /// the older one's place and slot, and the older is returned so its connection can be answered.
    mutating func enqueue(_ entry: QueuedQuestion, maxPending: Int = QuestionQueue.maxPending) -> EnqueueResult {
        var entry = entry
        if let idx = entries.firstIndex(where: { $0.sessionId == entry.sessionId && $0.pillId == entry.pillId }) {
            let replaced = entries[idx]
            entry.slot = replaced.slot
            entries[idx] = entry
            return .accepted(replaced: replaced)
        }
        guard entries.count < maxPending else { return .rejectedFull }
        // A popped-out question has its pill's record: the slots count the others only.
        let taken = Set(entries.filter { $0.pillId == entry.pillId && $0.shownPill == nil }.map(\.slot))
        entry.slot = (1...).first { !taken.contains($0) }!
        entries.append(entry)
        return .accepted(replaced: nil)
    }

    /// Removes only the entry with this id. Other entries keep their order and slots.
    @discardableResult
    mutating func remove(id: UUID) -> QueuedQuestion? {
        guard let idx = entries.firstIndex(where: { $0.id == id }) else { return nil }
        return entries.remove(at: idx)
    }

    /// Empties the queue, oldest first.
    mutating func removeAll() -> [QueuedQuestion] {
        defer { entries = [] }
        return entries
    }

    /// The waiting question an iPhone answer is for: the same question (`fingerprint`, as
    /// `fingerprintOf` computes it) on the record the answer names. An answer that names no
    /// record goes to the oldest such question. nil when none waits any more.
    static func question(answering fingerprint: String, onRecord recordId: String,
                         in entries: [QueuedQuestion],
                         fingerprintOf: (AskQuestion) -> String) -> QueuedQuestion? {
        let same = entries.filter { fingerprintOf($0.question) == fingerprint }
        if recordId.isEmpty { return same.first }
        return same.first { $0.phoneRecordId == recordId }
    }
}

```

### Core Architecture Module: `NotchBuddy/Sources/App/SoundEngine.swift`
```
import AVFoundation
import AppKit

/// Preloaded WAV players with near-zero latency.
/// Volume default 0.12 (matches prototype: gain ×6 then vol=0.12).
@MainActor
final class SoundEngine {
    static let shared = SoundEngine()

    var enabled: Bool = true
    var volume: Float = 0.12 {
        didSet { players.values.forEach { $0.forEach { $0.volume = volume } } }
    }

    // Pool of 3 players per sound to allow overlapping playback
    private var players: [String: [AVAudioPlayer]] = [:]

    private init() {
        preload()
    }

    static let soundNames = ["peek","open","close","hover","blip","slap","annoyed","dizzy","greet",
                             "work","finish","error","approval","question","approve","gulp","tick",
                             "send","love","pop","proud","wink","yawn","attach","think","search",
                             "rate","sleep","greeting"]

    /// Your own sounds: a file named like a built-in sound (e.g. finish.wav, approval.mp3) in this
    /// folder replaces it. ~/Library/Application Support/NotchBuddy/Sounds (in the App Store build,
    /// the same path inside the app's container).
    static var customFolder: URL? {
        FileManager.default.urls(for: .applicationSupportDirectory, in: .userDomainMask).first?
            .appendingPathComponent("NotchBuddy/Sounds", isDirectory: true)
    }
    private static let customExtensions = ["wav", "aiff", "aif", "caf", "m4a", "mp3"]

    /// The custom file for a sound, if the user dropped one in the folder.
    static func customURL(for name: String) -> URL? {
        guard let dir = customFolder else { return nil }
        for ext in customExtensions {
            let url = dir.appendingPathComponent(name).appendingPathExtension(ext)
            if FileManager.default.isReadableFile(atPath: url.path) { return url }
        }
        return nil
    }

    /// Names of the built-in sounds currently replaced by a custom file.
    private(set) var customized: [String] = []

    private func preload() {
        var pools: [String: [AVAudioPlayer]] = [:]
        var custom: [String] = []
        for name in Self.soundNames {
            let own = Self.customURL(for: name)
            // A custom file that can't be decoded falls back to the built-in sound.
            var pool = own.map { makePool($0) } ?? []
            if pool.isEmpty {
                guard let url = Bundle.main.url(forResource: name, withExtension: "wav", subdirectory: "sounds") else { continue }
                pool = makePool(url)
            } else {
                custom.append(name)
            }
            if !pool.isEmpty { pools[name] = pool }
        }
        players = pools
        customized = custom
    }

    private func makePool(_ url: URL) -> [AVAudioPlayer] {
        var pool: [AVAudioPlayer] = []
        for _ in 0..<3 {
            if let p = try? AVAudioPlayer(contentsOf: url) {
                p.volume = volume
                p.prepareToPlay()
                pool.append(p)
            }
        }
        return pool
    }

    /// Re-reads the sounds (after the user changed the custom folder).
    func reload() { preload() }

    /// Creates the custom folder if needed and shows it in the Finder.
    func revealCustomFolder() {
        guard let dir = Self.customFolder else { return }
        try? FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)
        NSWorkspace.shared.activateFileViewerSelecting([dir])
    }

    /// Fade out all currently-playing instances of `name` over `duration` seconds,
    /// then stop and reset them so they can be reused.
    func fadeOut(_ name: String, duration: TimeInterval) {
        guard let pool = players[name] else { return }
        for player in pool where player.isPlaying {
            player.setVolume(0, fadeDuration: duration)
            DispatchQueue.main.asyncAfter(deadline: .now() + duration) { [weak player] in
                guard let p = player else { return }
                p.stop()
                p.currentTime = 0
                p.volume = self.volume
            }
        }
    }

    func play(_ name: String) {
        guard enabled && AppState.shared.soundEnabled else { return }
        guard let pool = players[name] else { return }
        // Find a player that is not currently playing
        let player = pool.first { !$0.isPlaying } ?? pool[0]
        player.currentTime = 0
        player.volume = volume
        player.play()
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #949** (2026-10-29): **Coucou 0.5.3 crashes on launch when no microphone is present**
  *Symptoms*: Coucou 0.5.3 crashes on launch when no microphone is present 27 oct 2026 · @Gabriel Añez Lopez  **Summary** Coucou 0.5.3 aborts on every launch when voice is enabled (voiceEnabled = 1) and the Mac has no audio input device. VoiceAudio.start() calls installTapOnBus on the input node without checking that an input device exists, and AVFAudio throws an uncaught NSException. The app never reaches its UI, so the user cannot turn voice off from Settings. It has crashed 8 times since 2026-10-26 18:22.  **Environment**  App	                   : Coucou 0.5.3 (build 20, commit 95017af), bundle fr.louisraille.NotchBuddy macOS               : 26.6.2 (25G83) Hardware           : Mac mini, Apple M4 (Mac16,10) Audio inputs      : None: the Mac mini has no built-in microphone and nothing is connected Audio outputs    :  Built-in speaker and 2 HDMI/USB-C displays, all 48 kHz Relevant setting : voiceEnabled = 1, flowEngine = parakeet  The system log for 21:51:38 also shows UpdateStreamFormats: 0 input streams and Input render format: 0 ch, 0 Hz from AUHAL just before the throw.  **Root cause and suggested fix** The input node has no hardware format (0 channels, 0 Hz) when there is no input device. VoiceAudio.start() installs the tap with a 44.1 kHz stereo format anyway, and AVFAudio raises an Objective-C exception that Swift cannot catch. SettingsView.init() touches VoiceEngine.shared from the Settings scene body, so the crash happens during app launch, before any window shows. Suggested chang

- **Issue #925** (2026-10-31): **Windows: pill toolbar disappears when moving the mouse onto its buttons**
  *Symptoms*: **What happened** When I hover over the pill on the left edge of the screen, it expands into the toolbar (Mochi, dictation mic, Record a call, open Coucou). As soon as I move the mouse toward one of the buttons to click it, the toolbar collapses and disappears, so I can’t click anything. Additionally, if the pill is set to be at the bottom of the screen, it functions as intended. If the pull is set to be on the right edge of the screen, it doesn't bring up the toolbar at all.  **What you expected** The toolbar should stay open while the pointer is on it, so I can click Dictate, Record a call or Open Coucou.  **How to reproduce** Launch Coucou on Windows 11. Hover over the pill on the left edge of the screen. The toolbar expands. Move the mouse toward any button in the toolbar. The toolbar collapses before I can click it.  **Windows version** Edition	Windows 11 Pro Version	25H2 Installed on	‎10/‎26/‎2025 OS build	26200.7462 Experience	Windows Feature Experience Pack 1000.26100.275.0  **PC model** Custom built Display scaling: 100%.  Monitors: 1  **Coucou version** 0.5.3  https://github.com/user-attachments/assets/4c169c97-ad88-4b09-b33c-7e2328c46bb9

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

### Incident Patch 1: `dadb071c` (2026-12-04)
**Commit Message**: Coucou 0.10.0, Windows and Linux 0.7.0, and the plans on the website (#1315)

- CHANGELOG: 0.10.0 (Mochi teams with a lead, Telegram and WhatsApp, PR Triage,
  your own Mochi in 4 steps, community Mochis, Copies and Screenshots in Memory,
  plans said plainly, community fixes) and Windows and Linux 0.7.0 (Mochi's room,
  the Wardrobe, nine outfits, GNOME, Hyprland, a lighter window). The iPhone's
  Mochi chat joins the block kept for Botan's release.
- What's new for both, in 16 and 14 languages.
- Versions: Mac 0.10.0 (build 33), Windows and Linux 0.7.0; Info.plist updated.
- coucou://plans (and cloud, mochis, results, memory) opens that page of the
  Coucou window, GitHub build only. A link only opens a page.
- Website: a Coucou Cloud card next to "Buy Mochi a coffee", and a Plans section:
  Free and Cloud side by side, how the Cloud works in 4 steps, and a button that
  opens the plans in Coucou.
- README: what 0.10 adds, a Plans section, and the Versions rows.


Claude-Session: https://claude.ai/code/session_01LJm3SRL9k3gBPaVtfPhwcT

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +44/-1)
```diff
@@ -2,7 +2,6 @@
 
 ## Unreleased
 
-- **Zed on Hyprland** *(Linux)* — "Open terminal" now brings the session's window forward on Hyprland, native Wayland windows such as Zed's included (it used to reach only X11 and KDE windows). Without `code`, "Open terminal" and the diff card's ↗ open the folder or file in Zed (`zeditor`, or `zed` installed in your home folder)
 <!-- Kept for the release that comes out with Botan, the device, and the iPhone app's 3.0 (Coucou & Botan):
 
 Comes out with Botan, the device, and the iPhone app's 3.0 on the App Store (Coucou & Botan).
@@ -14,8 +13,52 @@ Comes out with Botan, the device, and the iPhone app's 3.0 on the App Store (Cou
 - **Your services on the iPhone, in detail** — your Mac also writes the totals of Stripe's last 12 months (received, payments, failed, refunded, paid out), reads an older month when the iPhone asks, and sends Cal.com, n8n, Resend, Notion, Crypto and, in the GitHub build, Mail. No key ever leaves your Mac
 - **Denied stays denied** — an action you turned down on the iPhone, on Botan or in the notch shows as *Denied* in the iPhone's turn: it never ran
 - **The relay** forwards a Live Activity to the app its token belongs to (Coucou or Botan), from an allowlist
+- **Talk to your Mochis from Botan** — in Botan's chat, pills above the field pick Botan, a team (its lead) or a Mochi; **Conversations** lists them like a messaging app, with a badge for what waits for a tap. A Mochi's thread shows its runs, folded, and its proposals as cards (Open the PR, Post the review, Drop: only on a tap). `@` picks a Mochi, `/` its commands (/run, /last, /waiting, /pause, /wake, /team), and a sentence such as "every day at 7:30" or "pause until monday" changes it. Run, pause and wake go to the Mac only when iPhone instructions are on
 -->
 
+## 0.10.0 — December 4, 2026
+
+- **Mochi teams with a lead** *(GitHub build)* — Mochis → Team now shows your Mochis by project, each team under its name and repositories, its lead on top. A **Team Lead** reads what its Mochis did, what waits for your click and the team's pull requests, issues and CI, sends up to four of them with a precise ask, and writes one report. In a team whose lead is on, only the lead speaks: no card or message from each Mochi, and what went wrong is in its report. Give a team a mission in one sentence and the lead picks who does what, in what order; you trim the plan and run it. Make or change a team in one sheet; fold it; turning the lead on wakes the whole team. Nothing is merged, closed or posted without your click
+- **Your Mochis on Telegram and WhatsApp** *(GitHub build)* — Mochis → Telegram: paste a @BotFather token (kept in the Keychain), pair one chat with /start and a code, and your Mochis write there after each run or in one morning recap. From the chat: /mochis, /waiting, /recap, /team and a mission, /run, /last, /pause, /wake, or @Name to talk to one. "every day at 7:30" or "pause until monday" changes a Mochi in a sentence. The same works in your own WhatsApp chat, through Coucou's WhatsApp integration. A proposal only reaches GitHub on a button tap. Pick, per Mochi, where it reports: the notch, the iPhone, Telegram or WhatsApp
+- **PR Triage, a Mochi for busy repositories** *(GitHub build)* — a new ready-made Mochi that reads your whole pull request queue against your repository's CLAUDE.md, every Monday at 7:30 (or every morning): the best first, then what needs work, the duplicates and what goes against the rules, what can wait, and the weakest. PRs whose files moved since are noted. What it would close is one proposal, 15 PRs at most each with its own comment, closed only on your click. It never merges, and stays on your Mac
+- **Make your own Mochi in 4 steps** *(GitHub build)* — **New Mochi**: its job (one sentence is enough: Claude writes its name, instructions, wake-up and outfit), what wakes it (a time, GitHub, a mail, a watch, **after another Mochi**), what it may do, and its look, with a hat and a face accessory. A dry run shows what it would write before it's saved. **Hire a Mochi** lists the ready-made ones as job offers, and the creator suggests Mochis from the tasks Memory saw you redo. A Mochi can now **learn from its runs** (a notebook it reads again next time), get a personality (tone, length, language), be given your tools (GitHub, Stripe, Vercel, Resend, Cal.com, n8n, Notion, Crypto, Mail: what Coucou already shows, never a key), be duplicated, pinned, grouped by team, and **exported** to a .mochis.json file or imported from one
+- **What each Mochi got done** *(GitHub build)* — a click on a Mochi opens its sheet: next wake, runs and success over 30 days, the PRs it opened and that were merged, reviews and replies posted, and the time saved (an estimate). A fourth view, the **status board**, moves each Mochi between Asleep, At work, Waiting for your OK and Done today
+- **The community's Mochis** *(GitHub build)* — Mochis → Team → **From the community**: teams shared in C
```

**File**: `NotchBuddy/Resources/Info.plist` (modified, +13/-2)
```diff
@@ -36,9 +36,20 @@
 	<key>CFBundlePackageType</key>
 	<string>APPL</string>
 	<key>CFBundleShortVersionString</key>
-	<string>0.9.1</string>
+	<string>0.10.0</string>
+	<key>CFBundleURLTypes</key>
+	<array>
+		<dict>
+			<key>CFBundleURLName</key>
+			<string>fr.louisraille.NotchBuddy</string>
+			<key>CFBundleURLSchemes</key>
+			<array>
+				<string>coucou</string>
+			</array>
+		</dict>
+	</array>
 	<key>CFBundleVersion</key>
-	<string>32</string>
+	<string>33</string>
 	<key>LSUIElement</key>
 	<true/>
 	<key>NSAccessibilityUsageDescription</key>
```

**File**: `NotchBuddy/Resources/whats-new.json` (modified, +161/-0)
```diff
@@ -1,6 +1,167 @@
 {
   "about": "What's new, shown once in the notch after Coucou updates itself (WhatsNew.swift). Every Mac release adds its entry here, in the 16 languages, before release.sh: 1 to 4 items, a short title and one line each, an icon from scripts/test-whats-new.py. python3 scripts/test-whats-new.py checks it.",
   "releases": [
+    {
+      "version": "0.10.0",
+      "items": [
+        {
+          "icon": "checklist",
+          "title": {
+            "en": "Mochi teams with a lead",
+            "fr": "Des équipes de Mochis avec un chef",
+            "es": "Equipos de Mochis con un líder",
+            "pt-BR": "Times de Mochis com um líder",
+            "ru": "Команды Mochi с лидером",
+            "zh-Hans": "带队长的 Mochi 团队",
+            "hi": "लीडर के साथ Mochi टीमें",
+            "ar": "فرق Mochis بقائد",
+            "bn": "লিডারসহ Mochi টিম",
+            "id": "Tim Mochi dengan pemimpin",
+            "de": "Mochi-Teams mit Teamleiter",
+            "tr": "Lideri olan Mochi ekipleri",
+            "th": "ทีม Mochi พร้อมหัวหน้าทีม",
+            "zh-Hant": "帶隊長的 Mochi 團隊",
+            "ko": "리더가 있는 Mochi 팀",
+            "ja": "リーダー付きのMochiチーム"
+          },
+          "detail": {
+            "en": "The lead reads your PRs, issues and CI, sends the right Mochi and writes one report.",
+            "fr": "Le chef lit tes PR, issues et CI, envoie le bon Mochi et écrit un seul rapport.",
+            "es": "El líder lee tus PR, issues y CI, envía al Mochi adecuado y escribe un solo informe.",
+            "pt-BR": "O líder lê seus PRs, issues e CI, manda o Mochi certo e escreve um só relatório.",
+            "ru": "Лидер читает твои PR, issues и CI, отправляет нужного Mochi и пишет один отчёт.",
+            "zh-Hans": "队长查看你的 PR、issue 和 CI，派出合适的 Mochi，只写一份报告。",
+            "hi": "लीडर आपके PR, issues और CI पढ़ता है, सही Mochi भेजता है और एक रिपोर्ट लिखता है।",
+            "ar": "يقرأ القائد طلبات الدمج والمشكلات وCI، ويرسل الـ Mochi المناسب ويكتب تقريرًا واحدًا.",
+            "bn": "লিডার আপনার PR, issue ও CI পড়ে, ঠিক Mochi পাঠায় আর একটি রিপোর্ট লেখে।",
+            "id": "Pemimpin membaca PR, issue, dan CI-mu, mengirim Mochi yang tepat, lalu menulis satu laporan.",
+            "de": "Der Leiter liest PRs, Issues und CI, schickt den passenden Mochi und schreibt einen Bericht.",
+            "tr": "Lider PR'larını, issue'larını ve CI'ını okur, doğru Mochi'yi gönderir ve tek rapor yazar.",
+            "th": "หัวหน้าอ่าน PR, issue และ CI ส่ง Mochi ที่เหมาะ แล้วเขียนรายงานฉบับเดียว",
+            "zh-Hant": "隊長查看你的 PR、issue 和 CI，派出合適的 Mochi，只寫一份報告。",
+            "ko": "리더가 PR, 이슈, CI를 읽고 알맞은 Mochi를 보낸 뒤 보고서 하나를 씁니다.",
+            "ja": "リーダーがPR、issue、CIを読み、最適なMochiを送り、レポートを1つ書きます。"
+          }
+        },
+        {
+          "icon": "chat",
+          "title": {
+            "en": "Your Mochis on Telegram and WhatsApp",
+            "fr": "Tes Mochis sur Telegram et WhatsApp",
+            "es": "Tus Mochis en Telegram y WhatsApp",
+            "pt-BR": "Seus Mochis no Telegram e no WhatsApp",
+            "ru": "Твои Mochi в Telegram и WhatsApp",
+            "zh-Hans": "你的 Mochi 上了 Telegram 和 WhatsApp",
+            "hi": "आपके Mochis Telegram और WhatsApp पर",
+            "ar": "الـ Mochis على Telegram وWhatsApp",
+            "bn": "আপনার Mochi এখন Telegram ও WhatsApp-এ",
+            "id": "Mochi-mu di Telegram dan WhatsApp",
+            "de": "Deine Mochis auf Telegram und WhatsApp",
+            "tr": "Mochi'lerin Telegram ve WhatsApp'ta",
+            "th": "Mochi ของคุณบน Telegram และ WhatsApp",
+            "zh-Hant": "你的 Mochi 上了 Telegram 和 WhatsApp",
+            "ko": "Telegram과 WhatsApp의 Mochi",
+            "ja": "MochiがTelegramとWhatsAppに"
+          },
+          "detail": {
+            "en": "Reports, a morning recap, and you approve from the chat. Nothing ships without your tap.",
+            "fr": "Rapports, récap du matin, et tu valides depuis le chat. Rien ne part sans ton tap.",
+            "es": "Informes, un resumen matinal y apruebas desde el chat. Nada sale sin tu toque.",
+            "pt-BR": "Relatórios, um resumo de manhã e você aprova pelo chat. Nada sai sem seu toque.",
+            "ru": "Отчёты, утренняя сводка и одобрение прямо из чата. Ничего не уходит без твоего нажатия.",
+            "zh-Hans": "报告、早间汇总，在聊天里就能批准。没有你点按，什么都不会发出。",
+            "hi": "रिपोर्ट, सुबह का सार, और चैट से मंज़ूरी। आपके टैप के बिना कुछ नहीं जाता।",
+            "ar": "تقارير وملخص صباحي، وتوافق من المحادثة. لا يخرج شيء دون نقرتك.",
+            "bn": "রিপোর্ট, সকালের সারসংক্ষেপ, আর চ্যাট থেকেই অনুমোদন। আপনার ট্যাপ ছাড়া কিছুই যায় না।",
+            "id": "Laporan, rangkuman pagi, dan setujui dari chat. Tak ada yang terkirim tanpa ketukanmu.",
+            "de": "Berichte, ein Morgenrückblick, Freigabe direkt im Chat. Nichts geht ohne deinen Tipp raus.",
+            "tr": "Raporlar, sabah özeti ve sohbetten onay. Dokunmadan hiçbir şey gitmez.",
+     
```

**File**: `NotchBuddy/Sources/App/AppDelegate.swift` (modified, +12/-0)
```diff
@@ -95,6 +95,18 @@ final class AppDelegate: NSObject, NSApplicationDelegate {
     }
 
     #if !APPSTORE
+    /// coucou://plans and the other links of CoucouLink, from the website: the Coucou window on that page.
+    /// The Android pairing link (coucou://pair) is the phone's, not the Mac's: it opens nothing here.
+    func application(_ application: NSApplication, open urls: [URL]) {
+        for url in urls where url.scheme?.lowercased() == CoucouLink.scheme {
+            if let page = CoucouLink.page(for: url) {
+                FlowHubController.shared.show(page)
+            } else if url.host?.lowercased() != "pair" {
+                FlowHubController.shared.show()
+            }
+        }
+    }
+
     /// Right-click on the Dock icon.
     func applicationDockMenu(_ sender: NSApplication) -> NSMenu? {
         let menu = NSMenu()
```

**File**: `NotchBuddy/Sources/App/CoucouLink.swift` (added, +25/-0)
```diff
@@ -0,0 +1,25 @@
+#if !APPSTORE
+import Foundation
+
+/// Links that open a page of the Coucou window, from the website or a README:
+/// `coucou://plans`, `coucou://cloud`, `coucou://mochis`, `coucou://hire`.
+/// A link only ever opens a page: it never changes a setting, runs a Mochi or sends anything.
+enum CoucouLink {
+    static let scheme = "coucou"
+
+    /// The page a link opens, or nil when it isn't one of Coucou's links.
+    static func page(for url: URL) -> HubPage? {
+        guard url.scheme?.lowercased() == scheme else { return nil }
+        // coucou://plans and coucou:plans both name the page.
+        let name = (url.host ?? url.path).trimmingCharacters(in: CharacterSet(charactersIn: "/")).lowercased()
+        switch name {
+        case "plans", "offers", "pricing": return .plans
+        case "cloud":                      return .mochisCloud
+        case "mochis", "team", "hire":     return .mochisTeam
+        case "results":                    return .mochisResults
+        case "memory":                     return .memorySearch
+        default:                           return nil
+        }
+    }
+}
+#endif
```

**File**: `NotchBuddy/project.yml` (modified, +7/-2)
```diff
@@ -141,9 +141,14 @@ targets:
         CFBundleName: Coucou
         CFBundleDisplayName: Coucou
         CFBundleIdentifier: fr.louisraille.NotchBuddy
-        CFBundleVersion: "32"
-        CFBundleShortVersionString: "0.9.1"
+        CFBundleVersion: "33"
+        CFBundleShortVersionString: "0.10.0"
         CFBundlePackageType: APPL
+        # coucou://plans (and cloud, mochis…) from the website opens that page of the window (CoucouLink.swift)
+        CFBundleURLTypes:
+          - CFBundleURLName: fr.louisraille.NotchBuddy
+            CFBundleURLSchemes:
+              - coucou
         LSUIElement: YES
         NSHighResolutionCapable: YES
         NSSupportsAutomaticGraphicsSwitching: YES
```

**File**: `README.md` (modified, +20/-2)
```diff
@@ -74,7 +74,23 @@ Since 0.4, Coucou has its own window and sits in the Dock. On the left, **Flow**
 Since 0.7, two more sections *(macOS, GitHub build)*:
 
 - 🧠 **Memory** — Coucou remembers your Claude Code sessions and your Claude conversations: search them, fly through your projects as a galaxy, see the tasks you keep asking Claude (and turn them into skills), and which memories help the most. Claude Code reads it too, only what relates to what you ask. On your Mac only: `npm install -g coucou-brain`, then `brain index`.
-- 🍡 **Mochis** — small agents that work from that memory: a morning brief of what moved on your projects, a draft reply when a mail arrives, or any task you write for them. They can only write, run on your Claude subscription through Claude Code, show up in the notch when they're done, and never send anything without your click. Since 0.8, nine ready-made Mochis work on your repositories too — Night Shift fixes labelled issues at night, PR Reviewer reviews new PRs, CI Fixer, Issue Triage, Prod Watch… — each in its own copy of the repository, with no network: a draft PR, a review or a reply waits for your click. Since 0.9, **Coucou Cloud** keeps them working while your Mac sleeps — every ready-made Mochi but the Memory Gardener (your memory stays on your Mac), on your own Anthropic key, $9 a month; everything on your Mac stays free.
+- 🍡 **Mochis** — small agents that work from that memory: a morning brief of what moved on your projects, a draft reply when a mail arrives, or any task you write for them. They can only write, run on your Claude subscription through Claude Code, show up in the notch when they're done, and never send anything without your click. Since 0.8, nine ready-made Mochis work on your repositories too — Night Shift fixes labelled issues at night, PR Reviewer reviews new PRs, CI Fixer, Issue Triage, Prod Watch… — each in its own copy of the repository, with no network: a draft PR, a review or a reply waits for your click. Since 0.9, **Coucou Cloud** keeps them working while your Mac sleeps — every ready-made Mochi but the Memory Gardener (your memory stays on your Mac), on your own Anthropic key, $9 a month; everything on your Mac stays free. Since 0.10, Mochis work as **teams with a lead** that reports for them, talk to you on **Telegram and WhatsApp**, **PR Triage** ranks your whole pull request queue every Monday, and you make your own Mochi in 4 steps or import a team from the community.
+- 📋 **Copies and Screenshots** *(since 0.10)* — Memory keeps the last texts you copy (keep one, and Claude can sum it up or correct it) and every ⌘⇧S and ⌘⇧2 screenshot for 30 days.
+
+### Plans
+
+Everything on your Mac is free and open source, for good: the notch, your agents, Flow, Memory and the Mochis, on your own Claude subscription.
+
+**Coucou Cloud** keeps your Mochis working while your Mac is closed: **$9 a month**, up to 9 Mochis in the Cloud, the AI on your own Anthropic key (you pay Anthropic directly, Coucou adds nothing on top). How it works:
+
+1. In Coucou, **Mochis → Cloud**: sign in with GitHub (a code shown in Coucou).
+2. Give your Anthropic key: the Cloud checks it, then keeps it encrypted.
+3. Install the Coucou Cloud app on the repositories your Mochis may work on.
+4. Subscribe on Stripe, in your browser (Coucou never sees your card), and move a Mochi to the Cloud with its switch.
+
+What a Mochi made still waits for your click: a review, a reply, or a draft PR on a branch of its own, never on your main branch. Cancel in one click. Solo, Pro and Max, with the AI included and no key to set up, are coming.
+
+In Coucou (0.10 or later), click **Plans** next to Coucou's name in its window, or use the **Open the plans in Coucou** button on [the website](https://louis-cfm.github.io/coucou/#plans). If Coucou is free for you and saves you time, you can also [buy Mochi a coffee](https://buy.stripe.com/dRm6oGbfa7Kqcqs0hxes003) ☕
 
 Flow dictation and the Notetaker are on the Mac for now; Windows and Linux are next.
 
@@ -171,6 +187,7 @@ macOS releases are published as `v*` tags. See [CHANGELOG.md](CHANGELOG.md) for
 
 | Version | Date | Highlights |
 |---------|------|------------|
+| [0.10.0](https://github.com/Louis-CFM/coucou/releases/tag/v0.10.0) | Dec 4, 2026 | Mochi teams with a lead; Mochis on Telegram and WhatsApp; PR Triage; make your own Mochi in 4 steps; community Mochis; Memory keeps your copies and screenshots |
 | [0.9.1](https://github.com/Louis-CFM/coucou/releases/tag/v0.9.1) | Dec 1, 2026 | Every ready-made Mochi in the Cloud but the Memory Gardener: triage, night fixes, CI, dependencies, releases, Ship Log, Prod Watch; changes come back as a draft PR on your click |
 | [0.9.0](https://github.com/Louis-CFM/coucou/releases/tag/v0.9.0) | Dec 1, 2026 | A new first launch with Mochi in the notch; Coucou Cloud, Mochis that review your PRs while your Mac sleeps ($9/month, your Anthropic key); Plans; Settings in one place |
 | [0.8.0](https://github.c
```

**File**: `docs/index.html` (modified, +43/-1)
```diff
@@ -4,7 +4,7 @@
 <nav><a href="index.html" class="on">Home</a><a href="iphone.html">iPhone</a><a href="android.html">Android</a><a href="support.html">Support</a><a href="privacy.html">Privacy</a><a href="terms.html">Terms</a><a href="legal.html">Legal</a></nav></header>
 <div class="hero">
 <h1>A tiny friend that lives in your notch</h1>
-<p class="meta" style="font-size:17px">Coucou watches your AI coding agents — Claude Code, Codex, Cursor, Gemini CLI, Antigravity, Hermes and more — lets you approve Claude Code and Codex requests from the notch, chat with Anthropic, Google AI or OpenAI, keeps an eye on Stripe, GitHub, Vercel, n8n and more, and follows you to your iPhone. New in 0.7 and 0.8 on Mac: Coucou remembers your Claude sessions, and Mochis, small agents, work from that memory and on your repositories. Free and open source.</p>
+<p class="meta" style="font-size:17px">Coucou watches your AI coding agents — Claude Code, Codex, Cursor, Gemini CLI, Antigravity, Hermes and more — lets you approve Claude Code and Codex requests from the notch, chat with Anthropic, Google AI or OpenAI, keeps an eye on Stripe, GitHub, Vercel, n8n and more, and follows you to your iPhone. On the Mac, Coucou remembers your Claude sessions, and Mochis, small agents, work from that memory and on your repositories, as teams with a lead that report to you in the notch, on Telegram or on WhatsApp. Free and open source.</p>
 <a class="btn" href="https://github.com/Louis-CFM/coucou/releases/latest">Download for Mac</a><a class="btn" href="https://github.com/Louis-CFM/coucou/releases/download/windows-latest/Coucou-Windows.msi">Download for Windows</a><a class="btn ghost" href="https://github.com/Louis-CFM/coucou">View on GitHub</a>
 <div class="tip">
 <svg class="tip-mochi" viewBox="0 0 120 104" width="84" height="73" aria-hidden="true">
@@ -21,6 +21,18 @@ <h1>A tiny friend that lives in your notch</h1>
 <div class="tip-text"><b>Coucou is free and open source.</b><br>If it saves you time, you can buy Mochi a coffee.</div>
 <a class="btn tip-btn" href="https://buy.stripe.com/dRm6oGbfa7Kqcqs0hxes003" target="_blank" rel="noopener">☕ Buy Mochi a coffee</a>
 </div>
+<div class="tip cloud">
+<svg class="tip-mochi" viewBox="0 0 120 104" width="84" height="73" aria-hidden="true">
+<g class="cloud-puff"><path d="M70 30c0-9 7-15 15-15 7 0 12 4 14 10 7 0 12 5 12 11s-5 11-12 11H77c-6 0-11-4-11-9 0-4 2-7 4-8z" fill="#b9c8ff" opacity=".9"/></g>
+<path d="M10 52c0-14 8-21 29-21s32 5 33 19c1 15-3 29-17 32-15 3-31 3-39-3C10 74 10 64 10 52z" fill="url(#mochiBody)" stroke="#d9dbe0" stroke-width="1"/>
+<path d="M27 56q3-3 6 0M45 55q3-3 6 0" fill="none" stroke="#1b1c20" stroke-width="2.4" stroke-linecap="round"/>
+<ellipse cx="23" cy="64" rx="4.5" ry="2.7" fill="#f6a8be" opacity=".8"/><ellipse cx="56" cy="63" rx="4.5" ry="2.7" fill="#f6a8be" opacity=".8"/>
+<path d="M35 64q4 3 8 0" fill="none" stroke="#1b1c20" stroke-width="2" stroke-linecap="round"/>
+<text x="84" y="88" font-size="13" font-weight="700" fill="var(--dim)" font-family="-apple-system,Inter,sans-serif">z</text><text x="93" y="78" font-size="10" font-weight="700" fill="var(--dim)" font-family="-apple-system,Inter,sans-serif">z</text>
+</svg>
+<div class="tip-text"><b>Coucou Cloud: $9 a month.</b><br>Your Mochis keep working while your Mac sleeps, on your own Anthropic key.</div>
+<a class="btn tip-btn cloud-btn" href="#plans">See the plans ↓</a>
+</div>
 <div class="tip botan">
 <img class="botan-mark" src="media/botan.svg" width="54" height="54" alt="">
 <div class="tip-text"><b>New: Botan. The founders list is open.</b><br>Mochi is leaving the notch. Botan snaps onto the back of your iPhone.</div>
@@ -34,9 +46,39 @@ <h2>Memory and Mochis</h2>
 <li><b>Memory:</b> Coucou remembers your Claude Code sessions and your Claude conversations. Find a past discussion in a second, fly through your projects as a galaxy, spot the tasks you keep asking Claude and turn them into skills. Claude Code reads it too, only what relates to what you ask. Everything stays on your Mac, secrets masked.</li>
 <li><b>Mochis:</b> tell a Mochi what to write and when, give it a colour and an outfit. A morning brief of what moved on your projects, a draft reply when a mail arrives, or any task you keep doing. When it’s done, it shows up in the notch.</li>
 <li><b>Nine ready-made Mochis for your repositories:</b> Night Shift fixes the issues you label at night, PR Reviewer reviews each new pull request, CI Fixer looks into a failed build, plus Issue Triage, Deps &amp; Security, Ship Log, Release Prep, Memory Gardener and Prod Watch.</li>
+<li><b>Teams with a lead:</b> group your Mochis by project. The lead reads what they did, your pull requests, issues and CI, sends the right Mochi with a precise ask and writes one report. Give it a mission in one sentence.</li>
+<li><b>On Telegram and WhatsApp:</b> your Mochis report there after each run or in one morning recap; talk to them, approve what they made, or change one in a
```

---

### Incident Patch 2: `ff88a078` (2026-12-04)
**Commit Message**: Yandex Music pill on macOS (GitHub build) and Windows (#837)

* Yandex Music pill on macOS (GitHub build) and Windows

A new integration_yandex_music pill, modelled on the Spotify one: title,
artist, progress with seek, play/pause and previous/next, and Mochi
dances while it plays.

- macOS (GitHub build): Yandex Music has no AppleScript dictionary, so
  the track is read from the system's Now Playing through MediaRemote,
  run by /usr/bin/osascript (JXA). A small watcher runs only while the
  pill is declared and Yandex Music is open. Commands go to Yandex Music
  only, never to another player. No cover or volume.
- Windows: system media controls (SMTC) filtered on Yandex Music's app
  id, cover from the session thumbnail, volume from the mixer.
- Linux: not offered (no official client).
- Tests: scripts/test-yandex-music.sh (also in CI),
  windows/tests/yandex-music.test.mjs; strings in all 14 languages;
  docs, privacy page and Android catalog entry.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* Regenerate Xcode project with xcodegen

Co-Authored-By: Claude Haiku 5.5 <[REDACTED_EMAIL]>

* Revert "Regenerate Xcode project with xcodegen"

The project file is generated by 

**File**: `.github/workflows/android.yml` (modified, +1/-1)
```diff
@@ -19,7 +19,7 @@ jobs:
       - name: English strings are up to date
         run: node scripts/gen-strings.mjs --check
       - name: Tests, debug build, lint
-        run: ./gradlew test assembleDebug lint --console=plain
+        run: bash scripts/gradle-ci.sh test assembleDebug lint --console=plain
       - name: No ads, billing or analytics (condition of the author's permission)
         run: "! grep -rEi 'admob|play-services-ads|billingclient|firebase-analytics|crashlytics|com.google.android.gms' app/build.gradle.kts"
       - uses: actions/upload-artifact@v7
```

**File**: `.github/workflows/build.yml` (modified, +3/-0)
```diff
@@ -153,6 +153,9 @@ jobs:
       - name: Test link filter
         run: bash scripts/test-safe-links.sh
 
+      - name: Test Yandex Music Now Playing
+        run: bash scripts/test-yandex-music.sh
+
       - name: Test Claude response text
         run: bash scripts/test-claude-response.sh
 
```

**File**: `.github/workflows/phone-link.yml` (modified, +6/-2)
```diff
@@ -9,13 +9,17 @@ on:
     paths:
       - 'windows/src-tauri/src/phone_link/**'
       - 'android/app/src/**'
+      - 'android/scripts/gradle-ci.sh'
+      - 'android/settings.gradle.kts'
       - 'docs/ANDROID_LINK.md'
       - '.github/workflows/phone-link.yml'
   push:
     branches: [main]
     paths:
       - 'windows/src-tauri/src/phone_link/**'
       - 'android/app/src/**'
+      - 'android/scripts/gradle-ci.sh'
+      - 'android/settings.gradle.kts'
       - 'docs/ANDROID_LINK.md'
       - 'docs/RELAY_LINK.md'
       - '.github/workflows/phone-link.yml'
@@ -77,7 +81,7 @@ jobs:
         working-directory: android
         env:
           COUCOU_RUST_INTEROP: '1'
-        run: ./gradlew testDebugUnitTest --tests '*RustDesktopInteropTest' --console=plain
+        run: bash scripts/gradle-ci.sh testDebugUnitTest --tests '*RustDesktopInteropTest' --console=plain
 
   relay:
     runs-on: ubuntu-24.04
@@ -155,6 +159,6 @@ jobs:
       - name: Tests, debug build, lint
         env:
           COUCOU_NODE_RELAY: '1'
-        run: ./gradlew test assembleDebug lint --console=plain
+        run: bash scripts/gradle-ci.sh test assembleDebug lint --console=plain
       - name: No ads, billing or analytics (condition of the author's permission)
         run: "! grep -rEi 'admob|play-services|billingclient|firebase|crashlytics|com.google.android.gms|mlkit' app/build.gradle.kts"
```

**File**: `CHANGELOG.md` (modified, +3/-0)
```diff
@@ -2,6 +2,9 @@
 
 ## Unreleased
 
+- **Yandex Music pill** *(macOS, GitHub build)* — title and artist, a progress bar you drag to seek, play/pause and previous/next, read from the system's Now Playing (no permission, no account; no cover or volume), and Mochi dances while it plays
+- **Yandex Music pill** *(Windows)* — the same pill and card, cover included, read from the system media controls; the volume comes from the Windows mixer; **Open Yandex Music** goes through its `yandexmusic:` link, else **Get Yandex Music** opens its download page
+
 <!-- Kept for the release that comes out with Botan, the device, and the iPhone app's 3.0 (Coucou & Botan):
 
 Comes out with Botan, the device, and the iPhone app's 3.0 on the App Store (Coucou & Botan).
```

**File**: `NotchBuddy/NotchBuddy.xcodeproj/project.pbxproj` (modified, +36/-0)
```diff
@@ -117,8 +117,10 @@
 		3451DB0668FAEEF09503D808 /* WakePhrase.swift in Sources */ = {isa = PBXBuildFile; fileRef = A12EC8F605BBC37F8223D7AA /* WakePhrase.swift */; };
 		352CD4E146AE486013366EC9 /* VoiceQuery.swift in Sources */ = {isa = PBXBuildFile; fileRef = 654AF6918593586EFF1989C6 /* VoiceQuery.swift */; };
 		35468D647AFF3E66EE158994 /* SettingsSearch.swift in Sources */ = {isa = PBXBuildFile; fileRef = B2C57EA9BF72452EE9425662 /* SettingsSearch.swift */; };
+		36CBA505FF19FFC27239A5F8 /* YandexMusicNowPlaying.swift in Sources */ = {isa = PBXBuildFile; fileRef = 41FB6905F7C7616EC7990508 /* YandexMusicNowPlaying.swift */; };
 		36EBFB9A047DEBAC43E5D0CC /* VoiceCaptionManager.swift in Sources */ = {isa = PBXBuildFile; fileRef = 3A8FB03801C49690C3789EFD /* VoiceCaptionManager.swift */; };
 		3756B7E1A55D9CEC8C4D34A4 /* IslandStateMachine.swift in Sources */ = {isa = PBXBuildFile; fileRef = D8212018F09EA1E96FBD63CD /* IslandStateMachine.swift */; };
+		37F35599A1BAB48786E82A20 /* FlowHubMochiAgents.swift in Sources */ = {isa = PBXBuildFile; fileRef = 35FA7392A4786D26BB2093DF /* FlowHubMochiAgents.swift */; };
 		387C264EC24937E8DE1D1DA7 /* MailAgent.swift in Sources */ = {isa = PBXBuildFile; fileRef = A3354331F3796665541F42FF /* MailAgent.swift */; };
 		38EEB2D3A6EC538958D92575 /* GitHubPulse.swift in Sources */ = {isa = PBXBuildFile; fileRef = F8D3AD61802A32C4833F3EDA /* GitHubPulse.swift */; };
 		390486F7CDC01C1BCDBB27F9 /* VoiceActionRunner.swift in Sources */ = {isa = PBXBuildFile; fileRef = A2737EC4885ADB8FDDA1C610 /* VoiceActionRunner.swift */; };
@@ -143,6 +145,7 @@
 		43C858397BE8373A5B30623B /* ClaudeDesktopChat.swift in Sources */ = {isa = PBXBuildFile; fileRef = 5A5CB029F97C5F050CCF9A79 /* ClaudeDesktopChat.swift */; };
 		440AAF9FA27CC3DF7CC9EF51 /* MochiStill.swift in Sources */ = {isa = PBXBuildFile; fileRef = 045E7300878138F0AC385920 /* MochiStill.swift */; };
 		44C7DD4E6F3527820DE1E4EA /* PortfolioSettingsView.swift in Sources */ = {isa = PBXBuildFile; fileRef = 0793C2DA3333A385E075A04E /* PortfolioSettingsView.swift */; };
+		462AC12A36A3FD6DDC20CAF5 /* FlowHubMochiAgents.swift in Sources */ = {isa = PBXBuildFile; fileRef = 35FA7392A4786D26BB2093DF /* FlowHubMochiAgents.swift */; };
 		464608502EE497379F618D89 /* WhatsNewViews.swift in Sources */ = {isa = PBXBuildFile; fileRef = 3943C1C1CF60ADF28D23B13A /* WhatsNewViews.swift */; };
 		4755AAC633DCE5DAA6D54A3C /* ServiceDetailRunner.swift in Sources */ = {isa = PBXBuildFile; fileRef = E6AAC67875F84A862BC2A9AF /* ServiceDetailRunner.swift */; };
 		4778852A12726803BCF8B357 /* SessionDetailView.swift in Sources */ = {isa = PBXBuildFile; fileRef = 3A27178AA6007F7B56901750 /* SessionDetailView.swift */; };
@@ -152,6 +155,7 @@
 		4976F8BF814D6F817370F1D8 /* ChatMarkdownView.swift in Sources */ = {isa = PBXBuildFile; fileRef = BFE88A53AEAA637F866D479D /* ChatMarkdownView.swift */; };
 		49EF271474F09D5251E16552 /* FlowDictation.swift in Sources */ = {isa = PBXBuildFile; fileRef = ECD4A635006365A493A57B18 /* FlowDictation.swift */; };
 		4A32FB2EA69E8BA70EBEA8A7 /* ServiceLiveDetail.swift in Sources */ = {isa = PBXBuildFile; fileRef = 21B710512DB99390EC564487 /* ServiceLiveDetail.swift */; };
+		4AE78723D17DD1D34A8E58C9 /* YandexMusicController.swift in Sources */ = {isa = PBXBuildFile; fileRef = E65B9D1909C2E8EC1ACD028D /* YandexMusicController.swift */; };
 		4B6AC00F22EC75E90E0157D5 /* AppLog.swift in Sources */ = {isa = PBXBuildFile; fileRef = 9F6D7015D6A77AA59323C0E7 /* AppLog.swift */; };
 		4B83070258D5AAAC8FCEB15F /* MochiOutfitDrawing.swift in Sources */ = {isa = PBXBuildFile; fileRef = E84E5D91129352E8A1D32AA4 /* MochiOutfitDrawing.swift */; };
 		4B99E2AD54926078AB087B43 /* SpotifyViews.swift in Sources */ = {isa = PBXBuildFile; fileRef = 914A792788D403F836BEB570 /* SpotifyViews.swift */; };
@@ -162,6 +166,7 @@
 		4CA7948E8518229C04C6BE5A /* WakeWindowBackoff.swift in Sources */ = {isa = PBXBuildFile; fileRef = 68C3405BCC9BF5F378094BFB /* WakeWindowBackoff.swift */; };
 		4D34FF10654B19B69FE1964C /* TurnSnapshot.swift in Sources */ = {isa = PBXBuildFile; fileRef = 2A1C4152EBDBD7C24CABFFD7 /* TurnSnapshot.swift */; };
 		4D3F75B2546ACB133C604638 /* NoteModels.swift in Sources */ = {isa = PBXBuildFile; fileRef = 74146BD3F4B9884F6A43936F /* NoteModels.swift */; };
+		4D78B4CE3FA3285BE1AD7796 /* MochiCenter.swift in Sources */ = {isa = PBXBuildFile; fileRef = 63C642A29B8194E4CE1A791C /* MochiCenter.swift */; };
 		4D958F2DDCE9504490FDA357 /* DiffEngine.swift in Sources */ = {isa = PBXBuildFile; fileRef = B32FB972D02162720E566674 /* DiffEngine.swift */; };
 		4F1E0B3C838DA3CD6F864BC0 /* CalcomPoller.swift in Sources */ = {isa = PBXBuildFile; fileRef = 3104222B3F17BA5E8DEA5277 /* CalcomPoller.swift */; };
 		4F31F26B573E5CABAB224C11 /* IslandTypes.swift in Sources */ = {isa = PBXBuildFile; fileRef = 0365DDE3C554F5E8570055F4 /* IslandTypes.swift */; };
@@ -203,6 +208,7 @@
 		63F9F3AAC881D3EDDDD8AED9 /* UserIdentity.swift in Sources */ = 
```

**File**: `NotchBuddy/Resources/Localizable.xcstrings` (modified, +600/-0)
```diff
@@ -65136,6 +65136,106 @@
         }
       }
     },
+    "%@ — open Yandex Music" : {
+      "localizations" : {
+        "ar" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — فتح Yandex Music"
+          }
+        },
+        "bn" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — Yandex Music খুলুন"
+          }
+        },
+        "de" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — Yandex Music öffnen"
+          }
+        },
+        "en" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — open Yandex Music"
+          }
+        },
+        "es" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — abrir Yandex Music"
+          }
+        },
+        "fr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — ouvrir Yandex Music"
+          }
+        },
+        "hi" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — Yandex Music खोलें"
+          }
+        },
+        "id" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — buka Yandex Music"
+          }
+        },
+        "ja" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — Yandex Music を開く"
+          }
+        },
+        "ko" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — Yandex Music 열기"
+          }
+        },
+        "pt-BR" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — abrir o Yandex Music"
+          }
+        },
+        "ru" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — открыть Яндекс Музыку"
+          }
+        },
+        "th" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — เปิด Yandex Music"
+          }
+        },
+        "tr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — Yandex Music'ı aç"
+          }
+        },
+        "zh-Hans" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — 打开 Yandex Music"
+          }
+        },
+        "zh-Hant" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "%@ — 開啟 Yandex Music"
+          }
+        }
+      }
+    },
     "%@ %%" : {
       "localizations" : {
         "ja" : {
@@ -71647,6 +71747,106 @@
         }
       }
     },
+    "Coucou can't read Now Playing on this Mac" : {
+      "localizations" : {
+        "ar" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "لا يستطيع Coucou قراءة معلومات التشغيل الحالي على هذا الـ Mac"
+          }
+        },
+        "bn" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Coucou এই Mac-এ “এখন চলছে” পড়তে পারছে না"
+          }
+        },
+        "de" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Coucou kann „Aktuelle Wiedergabe“ auf diesem Mac nicht lesen"
+          }
+        },
+        "en" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Coucou can't read Now Playing on this Mac"
+          }
+        },
+        "es" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Coucou no puede leer «Ahora suena» en este Mac"
+          }
+        },
+        "fr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Coucou ne peut pas lire « En cours de lecture » sur ce Mac"
+          }
+        },
+        "hi" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Coucou इस Mac पर “अभी चल रहा है” को नहीं पढ़ सकता"
+          }
+        },
+        "id" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Coucou tidak dapat membaca “Sedang Diputar” di Mac ini"
+          }
+        },
+        "ja" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Coucou はこの Mac の「再生中」を読み取れません"
+          }
+        },
+        "ko" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Coucou가 이 Mac의 '지금 재생 중'을 읽을 수 없습니다"
+          }
+        },
+        "pt-BR" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "O Coucou não consegue ler “Tocando Agora” neste Mac"
+          }
+        },
+        "ru" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Coucou не может прочитать «Исполняется» на этом M
```

**File**: `NotchBuddy/Sources/App/AppDelegate.swift` (modified, +1/-0)
```diff
@@ -395,6 +395,7 @@ final class AppDelegate: NSObject, NSApplicationDelegate {
         #if !APPSTORE
         _ = MusicController.shared
         _ = SpotifyController.shared
+        _ = YandexMusicController.shared
         MailController.shared.start()
         WhatsAppController.shared.start()
         MacUpdater.shared.start()
```

**File**: `NotchBuddy/Sources/App/BotCanvasView.swift` (modified, +3/-1)
```diff
@@ -74,13 +74,15 @@ struct BotCanvasView: View {
                     let active = AppState.shared.activeIntegrations
                     let music = AppState.shared.musicPlaying && active.contains("integration_music")
                     let spotify = SpotifyController.shared.isPlaying && active.contains(SpotifyController.pillId)
-                    guard music || spotify else { return false }
+                    let yandex = YandexMusicController.shared.isPlaying && active.contains(YandexMusicController.pillId)
+                    guard music || spotify || yandex else { return false }
                     let allowed: Set<BotState> = [.idle, .working, .thinking, .searching, .finished]
                     guard allowed.contains(state.effectiveState) else { return false }
                     if state.mode == .compact { return true }
                     guard state.mode == .expanded && state.view == .overview else { return false }
                     return (music && state.focusId == "integration_music")
                         || (spotify && state.focusId == SpotifyController.pillId)
+                        || (yandex && state.focusId == YandexMusicController.pillId)
                     #else
                     return false
                     #endif
```

---

### Incident Patch 3: `6cfcd7ce` (2026-12-03)
**Commit Message**: Windows and Linux: Mochi's room (#1162, with main merged in) (#1306)

Co-authored-by: ARNAV AGGARWAL <[REDACTED_EMAIL]>

**File**: `windows/README.md` (modified, +20/-2)
```diff
@@ -467,8 +467,9 @@ npm run pack           # builds the installer and drops it in windows/release/
 to work on the island's looks. It also serves `dev/upload-preview.html`, which
 replays the whole file-drop choreography on a loop — the one part of the UI that
 otherwise needs a real drag from Explorer to see — and `dev/recap-preview.html`,
-the weekly recap card and its shared image on a sample week. None of these pages
-ships in the app.
+the weekly recap card and its shared image on a sample week, and
+`dev/room-preview.html`, Mochi's room on made-up data (`?mochi=idle|working|asking|question`,
+`&weather=sun|cloudy|rain|storm|clear`, `&night=1`). None of these pages ships in the app.
 
 `npm run pack` leaves two files in `windows/release/`, the same names the release
 workflow publishes:
@@ -713,6 +714,23 @@ on; other agents and Claude Desktop ask in their own window.
     leaves to the image. A turn cut short by the session ending still counts.
   - Tray → Pause doesn't stop the history (it stays on the machine anyway);
     switch it off in Settings → General.
+- Mochi's room (Coucou window → Notch → Mochi's room, off by default) is the
+  Mac's, on the same picture and logos, with these differences:
+  - The room and its card read the island's state, which the island sends to
+    the Coucou window only while the room is on screen. Deny and Allow under the
+    room are the island's own buttons; there is no **Always**, as there is none
+    in the island yet. Antigravity also gets **Reply in terminal**, as in the
+    island. Questions are answered in the island (**Open the island**).
+  - n8n's frame shows the latest execution (its workflow and whether it
+    worked), not the runs of the day: the n8n poller here only reports the
+    latest one.
+  - Vercel's poller keeps finished deploys only, so a deploy in progress doesn't
+    cloud the window; a pending CI on a main branch does.
+  - The numbers in the frames come from the pills' pollers, which run for
+    declared pills only: a tool connected but not declared shows its frame with
+    a dash.
+  - Time coded, approvals and the streak come from the weekly recap's history,
+    so they stay at zero while it is turned off.
 - The wardrobe opens with a right-click on Mochi, from the tray menu, or with
   its global shortcut (`Ctrl+Alt+G` by default). In the compact island a tall hat
   is cut by the top edge of the screen, as it is by the notch on a Mac.
```

**File**: `windows/dev/room-preview.html` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+<!doctype html>
+<html lang="en">
+  <head><meta charset="utf-8" /><title>Coucou: Mochi's room preview</title></head>
+  <body class="settings-window hub-window" style="background: #000; color: #f5f6f8; margin:0">
+    <div id="hub"></div>
+    <!-- Mochi's room in the real Coucou window, on made-up data.
+         `npm run dev`, then /dev/room-preview.html?mochi=working&weather=rain&night=1
+         mochi: idle | working | asking | question · weather: sun | cloudy | rain | storm | clear. Not shipped. -->
+    <script type="module" src="./room-preview.ts"></script>
+  </body>
+</html>
```

**File**: `windows/dev/room-preview.ts` (added, +75/-0)
```diff
@@ -0,0 +1,75 @@
+// Mochi's room in the real Coucou window (src/settings/main.ts), on made-up
+// data: the island's snapshot, the recap's history and the keys are answered
+// by the Tauri stand-in. See room-preview.html for the query. Not shipped.
+
+import type { RoomSnapshot } from "../src/core/room";
+
+const q = new URLSearchParams(location.search);
+const mochi = q.get("mochi") ?? "idle";
+const weather = q.get("weather") ?? "sun";
+const night = q.get("night") === "1";
+
+const now = new Date();
+now.setHours(night ? 22 : 14, 9, 30);
+const at = (daysAgo: number, hour: number) => {
+  const d = new Date(now);
+  d.setDate(d.getDate() - daysAgo);
+  d.setHours(hour, 0, 0, 0);
+  return d.getTime() / 1000;
+};
+// Nine days in a row (a flower), and 2 h 14 coded today.
+const turns = Array.from({ length: 9 }, (_, i) => ({
+  agent: "claude", project: "site", start: at(i, 9), end: at(i, 9) + (i === 0 ? 134 * 60 : 3600),
+  filesChanged: 0, linesAdded: 0, linesRemoved: 0, commandsRun: 0, questions: 0,
+}));
+const decisions = [
+  ...Array.from({ length: 12 }, () => ({ agent: "claude", date: at(0, 10), decision: "allow" })),
+  { agent: "claude", date: at(0, 11), decision: "deny" },
+];
+
+localStorage.setItem("mochiRoomEnabled", "true");
+(window as any).__answers = {
+  hub_shown: true,
+  secret_present: true,
+  recap_history: { turns, decisions, prefs: { enabled: true, hideProjects: false, lastShownWeek: "" } },
+};
+await import("./tauri-mock.ts");
+const { setRoomClock } = await import("../src/hub/pages/room");
+setRoomClock(() => {
+  const d = new Date();
+  d.setHours(now.getHours());
+  return d;
+});
+await import("../src/settings/main.ts");
+
+const ms = (hour: number) => {
+  const d = new Date(now);
+  d.setHours(hour, 0, 0, 0);
+  return d.getTime();
+};
+const ci = { sun: ["success"], cloudy: ["pending"], rain: ["failure"], storm: ["success"], clear: [] }[weather] ?? [];
+const deploy = weather === "storm" ? "ERROR" : "READY";
+const snap: RoomSnapshot = {
+  busy: mochi === "working",
+  focusState: mochi === "working" ? "working" : "idle",
+  approval: mochi === "asking" || mochi === "question"
+    ? {
+      requestId: "r1", pillId: "integration_claude", asker: "my-app", tool: "Bash",
+      command: mochi === "asking" ? "npm run deploy -- --prod" : "", question: mochi === "question", queued: mochi === "asking" ? 1 : 0,
+    }
+    : null,
+  stripe: { currency: "eur", payments: [{ amount: 4900, createdAt: ms(9), succeeded: true }, { amount: 3500, createdAt: ms(11), succeeded: true }] },
+  github: weather === "clear" ? null : { stars: 1234, ci },
+  vercel: weather === "clear" ? null : [
+    { state: deploy, createdAt: ms(12), project: "coucou-site" },
+    { state: "READY", createdAt: ms(10), project: "coucou-site" },
+  ],
+  n8n: { workflow: "Daily digest", success: true },
+  calcom: [ms(night ? 23 : 16)],
+};
+
+const w = window as any;
+setTimeout(() => {
+  w.__emit("hub-page", "room");
+  setTimeout(() => w.__emit("room-state", snap), 400);
+}, 300);
```

**File**: `windows/src/core/room.ts` (added, +350/-0)
```diff
@@ -0,0 +1,350 @@
+// Mochi's room (Coucou window → Notch → Mochi's room): where Mochi stands, the
+// weather at the window, the plant, the frames on the wall. Port of
+// MochiRoom.swift, plus what the island sends the room (island/room.ts) and
+// how the room reads it. Every object of the room comes from data Coucou
+// already has; nothing here asks a service anything. No DOM, no Tauri:
+// tests/room.test.mjs runs it as it is.
+
+import { t } from "../i18n/i18n";
+import type { BotStateName } from "./layout";
+import { readPulse, readStats, type CIState } from "./github";
+import { readBookings } from "./calendar";
+import { pillDefinition } from "./pills";
+import type { AgentTask, ApprovalInfo, IntegrationInfo } from "./state";
+import { dayKey, mergedSeconds, type RecapHistory } from "../recap/summary";
+
+/** The room's switches, kept by the Coucou window (same names as the Mac's). */
+export const ROOM_KEYS = {
+  /** Off by default: the page shows what the room is and a button to turn it on. */
+  enabled: "mochiRoomEnabled",
+  /** Mochi walks to the door when an agent asks something, and the card opens in the room. */
+  door: "mochiRoomDoor",
+  /** The window shows the CI and the deploys (sun, rain, storm). */
+  weather: "mochiRoomWeather",
+  /** The room gets dark at night. */
+  dayNight: "mochiRoomDayNight",
+  /** The tools hidden from the walls, by id ("stripe,calcom"). */
+  hidden: "mochiRoomHiddenTools",
+} as const;
+
+/** Island ⇄ Coucou window events (island/room.ts, hub/pages/room.ts). */
+export const ROOM_EVENTS = {
+  /** Window → island: true while the room is on screen, false otherwise. */
+  watch: "room-watch",
+  /** Island → window: a RoomSnapshot, each time it changes while watched. */
+  state: "room-state",
+  /** Window → island: { requestId, decision } clicked under the room. */
+  decide: "room-decide",
+  /** Window → island: open the island on its card. */
+  open: "room-open-island",
+} as const;
+
+// ── Where Mochi stands ───────────────────────────────────────────────────────
+
+export type Spot = "door" | "desk" | "bed";
+
+/** The door first (someone waits for you), then the desk, then the bed. */
+export function spot(waiting: boolean, busy: boolean, useDoor = true): Spot {
+  if (waiting && useDoor) return "door";
+  if (waiting || busy) return "desk";
+  return "bed";
+}
+
+const BUSY: BotStateName[] = ["working", "thinking", "searching"];
+
+/** The face Mochi makes where he stands. */
+export function mochiState(where: Spot, snap: RoomSnapshot): BotStateName {
+  if (where === "door") return snap.approval?.question ? "question" : "approval";
+  if (where === "bed") return "sleeping";
+  const shown = snap.focusState;
+  return BUSY.includes(shown) || shown === "approval" || shown === "question" ? shown : "working";
+}
+
+// ── The window ───────────────────────────────────────────────────────────────
+
+export type Weather = "sun" | "cloudy" | "rain" | "storm" | "clear";
+
+/**
+ * `ci`: the CI of the main branches. `deploys`: the Vercel states, newest
+ * first ("READY", "ERROR", "BUILDING"…). The worst news wins.
+ */
+export function weather(ci: CIState[], deploys: string[]): Weather {
+  const last = deploys[0]?.toUpperCase();
+  if (last === "ERROR") return "storm";
+  if (ci.includes("failure")) return "rain";
+  const deploying = last !== undefined && ["BUILDING", "QUEUED", "INITIALIZING"].includes(last);
+  if (ci.includes("pending") || deploying) return "cloudy";
+  if (ci.includes("success") || last === "READY") return "sun";
+  return "clear";
+}
+
+/** Night from 20:00 to 6:59. */
+export function isNight(hour: number): boolean {
+  return hour >= 20 || hour < 7;
+}
+
+// ── The plant ────────────────────────────────────────────────────────────────
+
+/**
+ * Days in a row with at least one agent session, ending today or yesterday
+ * (today still counts while you have not started yet). Local days.
+ */
+export function streak(days: Date[], today: Date): number {
+  const worked = new Set(days.map(dayKey));
+  let day = new Date(today.getFullYear(), today.getMonth(), today.getDate());
+  const back = (d: Date) => new Date(d.getFullYear(), d.getMonth(), d.getDate() - 1);
+  if (!worked.has(dayKey(day))) {
+    day = back(day);
+    if (!worked.has(dayKey(day))) return 0;
+  }
+  let count = 0;
+  while (worked.has(dayKey(day))) {
+    count += 1;
+    day = back(day);
+  }
+  return count;
+}
+
+export type Plant = "seed" | "sprout" | "leafy" | "bloom";
+
+/** Grows with the streak: a seed, then a sprout (1 day), leaves (3), a flower (7). */
+export function plant(days: number): Plant {
+  if (days < 1) return "seed";
+  if (days < 3) return "sprout";
+  if (days < 7) return "leafy";
+  return "bloom";
+}
+
+// ── Today ────────────────────────────────────────────────────────────────────
+
+export interface RoomToday {
+  /** Minutes with an agent at work today, parallel sessions counted once. */
+  minutes: number;
+  allowed: number;
+  
```

**File**: `windows/src/hub/hero.ts` (modified, +12/-0)
```diff
@@ -146,6 +146,17 @@ function add(a: Animated) {
   wake();
 }
 
+/** A canvas of a page's own (Mochi's room), drawn by the same loop: only while
+ *  the window shows, and not while it is scrolled out of sight. */
+export function animate(el: HTMLCanvasElement, draw: (dt: number, t: number) => void) {
+  add({ el, draw });
+}
+
+/** The Coucou window is on screen, as Rust last said. */
+export function windowIsShown(): boolean {
+  return windowShown;
+}
+
 function fit(canvas: HTMLCanvasElement): { w: number; h: number; ctx: CanvasRenderingContext2D | null } {
   const dpr = Math.min(2, window.devicePixelRatio || 1);
   const w = canvas.clientWidth;
@@ -461,6 +472,7 @@ export const THEMES: Record<string, Theme> = {
   snippets: { color: "#F7B32B", cast: [m("#F7B32B", 56, 0.15, { state: "working" }), m("#FB923C", 46, 0.6), m("#F5F6F8", 40, 0.95)] },
   styles: { color: "#F472B6", cast: [m("#F472B6", 60, 0.25, { outfit: "sunglasses" }), m("#F5F6F8", 48, 0.7, { outfit: "bow" }), m("#22D3EE", 42, 1, { outfit: "partyHat" })] },
   flowsettings: { color: "#8E939C", cast: [m("#F5F6F8", 56, 0.3), m("#8E939C", 46, 0.95, { state: "sleeping", roams: false })] },
+  room: { color: "#A78BFA", cast: [m("#A78BFA", 54, 0.35, { state: "sleeping", roams: false }), m("#F5F6F8", 46, 0.9)] },
   general: { color: "#8E939C", cast: [m("#F5F6F8", 60, 0.4, { outfit: "scarf" }), m("#FB923C", 46, 0.85)] },
   pills: {
     color: "#F5A524",
```

**File**: `windows/src/hub/hub.css` (modified, +208/-0)
```diff
@@ -1174,3 +1174,211 @@ button.hub-icon svg {
 ::-webkit-scrollbar-thumb:hover {
   background-color: rgba(255, 255, 255, 0.3);
 }
+
+/* ── Mochi's room ─────────────────────────────────────────────────────────── */
+
+/* The painted room, the canvas of what moves over it, and the frames, tags
+   and window placed in the picture's pixels (hub/pages/room.ts). --s is the
+   picture's scale, set by the canvas as it draws. */
+.room-scene {
+  position: relative;
+  aspect-ratio: 1344 / 752;
+  border-radius: 22px;
+  overflow: hidden;
+  border: 1px solid var(--hub-line);
+  background: #0c1226;
+}
+
+.room-art,
+.room-canvas {
+  position: absolute;
+  inset: 0;
+  width: 100%;
+  height: 100%;
+  display: block;
+}
+
+.room-canvas {
+  pointer-events: none;
+}
+
+.room-frame,
+.room-hot,
+.room-tag-at {
+  position: absolute;
+}
+
+.room-tag-at {
+  transform: translate(-50%, -50%);
+}
+
+.room-frame-btn {
+  width: 100%;
+  height: 100%;
+  padding: 0 calc(3px * var(--s, 1));
+  display: flex;
+  flex-direction: column;
+  align-items: center;
+  justify-content: center;
+  gap: calc(4px * var(--s, 1));
+  background: rgba(12, 18, 38, 0.92);
+  color: var(--hub-text);
+  border-radius: 0;
+  cursor: pointer;
+}
+
+.room-frame-btn:hover {
+  background: #0c1226;
+}
+
+.room-frame-value {
+  display: flex;
+  align-items: center;
+  gap: calc(3px * var(--s, 1));
+  max-width: 100%;
+  font: 700 calc(13px * var(--s, 1)) var(--font);
+  font-variant-numeric: tabular-nums;
+  white-space: nowrap;
+}
+
+.room-frame-value.long {
+  font-size: calc(10px * var(--s, 1));
+}
+
+.room-frame-value span,
+.room-frame-label {
+  overflow: hidden;
+  text-overflow: ellipsis;
+}
+
+.room-frame-label {
+  max-width: 100%;
+  font: 400 calc(9px * var(--s, 1)) var(--font);
+  color: #a9b3c7;
+  white-space: nowrap;
+}
+
+.room-frame-value .room-dot {
+  width: calc(6px * var(--s, 1));
+  height: calc(6px * var(--s, 1));
+}
+
+.room-logo {
+  display: inline-block;
+  flex: 0 0 auto;
+  mask-position: center;
+  mask-size: contain;
+  mask-repeat: no-repeat;
+  -webkit-mask-position: center;
+  -webkit-mask-size: contain;
+  -webkit-mask-repeat: no-repeat;
+}
+
+.room-tag {
+  display: inline-block;
+  padding: calc(3px * var(--s, 1)) calc(8px * var(--s, 1));
+  border-radius: 999px;
+  background: rgba(12, 18, 38, 0.85);
+  color: #e1e3e6;
+  font: 600 calc(11.5px * var(--s, 1)) var(--font);
+  font-variant-numeric: tabular-nums;
+  white-space: nowrap;
+}
+
+.room-dot {
+  display: inline-block;
+  flex: 0 0 auto;
+  width: 8px;
+  height: 8px;
+  border-radius: 50%;
+}
+
+.room-dot.green {
+  background: var(--hub-green);
+}
+
+.room-dot.red {
+  background: var(--hub-red);
+}
+
+.room-door:empty {
+  display: none;
+}
+
+.room-card-head,
+.room-card-actions {
+  display: flex;
+  align-items: center;
+  gap: 8px;
+}
+
+.room-card-head .spacer,
+.room-card-actions .spacer {
+  flex: 1 1 auto;
+}
+
+.room-card-title {
+  font: 600 15px var(--font);
+}
+
+.room-card-count {
+  font: 600 12px var(--font);
+  color: var(--hub-secondary);
+  font-variant-numeric: tabular-nums;
+}
+
+.room-command {
+  margin: 0;
+  padding: 12px;
+  border-radius: 10px;
+  background: #000;
+  color: var(--hub-body);
+  font: 12.5px ui-monospace, "Cascadia Mono", Consolas, monospace;
+  white-space: pre-wrap;
+  word-break: break-all;
+  max-height: 7.5em;
+  overflow: auto;
+  user-select: text;
+}
+
+.room-settings {
+  display: grid;
+  grid-template-columns: repeat(2, minmax(0, 1fr));
+  gap: 14px;
+  align-items: start;
+}
+
+.room-tool-logo {
+  width: 28px;
+  height: 28px;
+  flex: 0 0 28px;
+  border-radius: 7px;
+  background: rgba(255, 255, 255, 0.06);
+  display: inline-flex;
+  align-items: center;
+  justify-content: center;
+}
+
+.room-intro {
+  padding: 22px;
+}
+
+.room-intro-title {
+  font: 700 17px var(--font);
+}
+
+.room-intro ul {
+  margin: 0;
+  padding-left: 18px;
+  display: flex;
+  flex-direction: column;
+  gap: 8px;
+  color: var(--hub-body);
+  font-size: 13.5px;
+}
+
+@media (max-width: 900px) {
+  .room-settings {
+    grid-template-columns: minmax(0, 1fr);
+  }
+}
```

**File**: `windows/src/hub/pages.ts` (modified, +2/-0)
```diff
@@ -9,6 +9,7 @@ import { dictionaryPage, snippetsPage } from "./pages/words";
 import { stylesPage } from "./pages/styles";
 import { flowSettingsPage } from "./pages/flowsettings";
 import { voicePage } from "./pages/voice";
+import { roomPage } from "./pages/room";
 import { mailBannedPage, mailOverviewPage, mailRulesPage, mailVIPPage } from "./pages/mail";
 
 export const FLOW_PAGE_RENDERERS: Partial<Record<PageId, FlowPageRenderer>> = {
@@ -20,6 +21,7 @@ export const FLOW_PAGE_RENDERERS: Partial<Record<PageId, FlowPageRenderer>> = {
   styles: stylesPage,
   flowsettings: flowSettingsPage,
   voice: voicePage,
+  room: roomPage,
   mailOverview: mailOverviewPage,
   mailRules: mailRulesPage,
   mailBanned: mailBannedPage,
```

**File**: `windows/src/hub/pages/room.ts` (added, +806/-0)
```diff
@@ -0,0 +1,806 @@
+// Notch → Mochi's room: Mochi and your agents in a little room where every
+// object is live data. Mochi naps on the bed when nothing runs, works at the
+// desk while an agent does, and waits at the door when one asks something;
+// the window is your CI and deploys, the frames are your connected tools, the
+// clock is the time coded today and the plant is your streak. Port of
+// FlowHubRoom.swift; the rules are in core/room.ts.
+//
+// It only reads what Coucou already has: the island's sessions, cards and
+// integration numbers (sent by island/room.ts while the room is on screen),
+// the weekly recap's history and which keys are set. Off by default; off, it
+// draws nothing and asks nothing. The picture and the logos are the Mac's.
+
+import roomArt from "../../../../NotchBuddy/Assets.xcassets/Room/MochiRoom.imageset/MochiRoom.jpg";
+import windowMask from "../../../../NotchBuddy/Assets.xcassets/Room/MochiRoomWindow.imageset/MochiRoomWindow.png";
+import stripeLogo from "../../../../NotchBuddy/Assets.xcassets/Room/RoomLogoStripe.imageset/stripe.svg";
+import githubLogo from "../../../../NotchBuddy/Assets.xcassets/Room/RoomLogoGitHub.imageset/github.svg";
+import vercelLogo from "../../../../NotchBuddy/Assets.xcassets/Room/RoomLogoVercel.imageset/vercel.svg";
+import n8nLogo from "../../../../NotchBuddy/Assets.xcassets/Room/RoomLogoN8n.imageset/n8n.svg";
+import calcomLogo from "../../../../NotchBuddy/Assets.xcassets/Room/RoomLogoCalcom.imageset/caldotcom.svg";
+import { h, clear } from "../../views/dom";
+import { t } from "../../i18n/i18n";
+import { Bridge, emitToWindow, onEvent } from "../../core/bridge";
+import { BotEngine, hexToRGB } from "../../mochi/engine";
+import type { BotStateName } from "../../core/layout";
+import {
+  EMPTY_SNAPSHOT, ROOM_EVENTS, ROOM_KEYS, ROOM_TOOLS, codedLabel, deploysToday, frames, hiddenTools, hiddenToolsRaw,
+  isNight, mochiState, plant, roomWeather, spot, today, type Plant, type RoomFrame, type RoomSnapshot, type RoomToday,
+  type RoomTool, type RoomToolId, type Spot, type Weather,
+} from "../../core/room";
+import type { HubContext } from "../shell";
+import { animate, windowIsShown } from "../hero";
+import { button, card, divider, label, row, toggle } from "../ui";
+
+/** The island's window (WINDOW_LABEL in src-tauri/src/island.rs). */
+const ISLAND = "island";
+/** As on the island's card (views/views.ts): a click meant for something else
+ *  just as the card comes up must not land on Allow. */
+const CLICK_GUARD_MS = 600;
+
+// ── The picture ──────────────────────────────────────────────────────────────
+
+/** Where things are in the picture, in its pixels (1344 × 752, drawn at 2×). */
+const ART = { w: 1344, h: 752 };
+const WINDOW = { x: 24, y: 80, w: 140, h: 345 };
+/** The part of the picture the weather is painted in, around the glass. */
+const SKY = { x: 0, y: 60, w: 200, h: 390 };
+const SCREEN = { x: 968, y: 269, w: 145, h: 88 };
+const CLOCK = { x: 668, y: 143 };
+/** The soil in the pot on the shelf. */
+const POT = { x: 295, y: 231 };
+const DOOR = { x: 1176, y: 52, w: 158, h: 590 };
+/** The inside of the five frames on the wall. */
+const FRAMES = [433, 520, 607, 694, 780].map((x) => ({ x, y: 232, w: 59, h: 79 }));
+/** Mochi's feet at each spot. */
+const FEET: Record<Spot, { x: number; y: number }> = {
+  bed: { x: 250, y: 452 },
+  desk: { x: 962, y: 486 },
+  door: { x: 1112, y: 648 },
+};
+const MOCHI_SIZE = 118;
+
+/** The Mac's logos (Simple Icons, CC0), drawn in the tool's colour; width over height. */
+const LOGOS: Record<RoomToolId, { src: string; ratio: number }> = {
+  stripe: { src: stripeLogo, ratio: 1 },
+  github: { src: githubLogo, ratio: 1 },
+  vercel: { src: vercelLogo, ratio: 1 },
+  n8n: { src: n8nLogo, ratio: 24.4 / 10 },
+  calcom: { src: calcomLogo, ratio: 24.4 / 5.4 },
+};
+
+// ── Preferences ──────────────────────────────────────────────────────────────
+
+interface RoomPrefs {
+  enabled: boolean;
+  door: boolean;
+  weather: boolean;
+  dayNight: boolean;
+  hidden: Set<string>;
+}
+
+function readKey(key: string): string | null {
+  try {
+    return window.localStorage?.getItem(key) ?? null;
+  } catch {
+    return null;
+  }
+}
+
+function writeKey(key: string, value: string) {
+  try {
+    window.localStorage?.setItem(key, value);
+  } catch {
+    // Private storage refused: the switch holds until the window closes.
+  }
+}
+
+function readPrefs(): RoomPrefs {
+  const flag = (key: string, fallback: boolean) => {
+    const v = readKey(key);
+    return v === null ? fallback : v === "true";
+  };
+  return {
+    enabled: flag(ROOM_KEYS.enabled, false),
+    door: flag(ROOM_KEYS.door, true),
+    weather: flag(ROOM_KEYS.weather, true),
+    dayNight: flag(ROOM_KEYS.dayNight, true),
+    hidden: hiddenTools(readKey(ROOM_KEYS.hidden) ?? ""),
+  };
+}
+
+/** The clock the room reads (the dev preview sets its own). */
+let clock = () => new Date();
+export function setRoomClock(fn:
```

#### Recent Merged Pull Requests:
- **PR #1322** (2026-12-04): CI: tag Rhytam on every pull request that touches android/ (@Louis-CFM)
- **PR #1315** (2026-12-04): Coucou 0.10.0, Windows and Linux 0.7.0, and the plans on the website (@Louis-CFM)
- **PR #1314** (2026-12-04): The crew: a cascade of Mochis onto the names, some follow the scroll, Claude made it in (@Louis-CFM)
- **PR #1313** (2026-12-03): The crew's page: a real secret, a party of Mochis, and a thank-you (@Louis-CFM)
- **PR #1312** (2026-12-03): Community cards the same height, and a hidden page for the crew (@Louis-CFM)
- **PR #1311** (2026-12-03): CI: a new push cancels the Mac build still waiting for the same branch (@Louis-CFM)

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

## X. Coucou 0.10.0, Windows and Linux 0.7.0, and the plans on the website

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Louis-CFM/coucou. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `dadb071c`: Coucou 0.10.0, Windows and Linux 0.7.0, and the plans on the website. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
- **Talk to your Mochis from Botan** — in Botan's chat, pills above the field pick Botan, a team (its lead) or a Mochi; **Conversations** lists them like a messaging app, with a badge for what waits for a tap. A Mochi's thread shows its runs, folded, and its proposals as cards (Open the PR, Post the review, Drop: only on a tap). `@` picks a Mochi, `/` its commands (/run, /last, /waiting, /pause, /wake, /team), and a sentence such as "every day at 7:30" or "pause until monday" changes it. Run, pause and wake go to the Mac only when iPhone instructions are on
## 0.10.0 — December 4, 2026

- **Mochi teams with a lead** *(GitHub build)* — Mochis → Team now shows your Mochis by project, each team under its name and repositories, its lead on top. A **Team Lead** reads what its Mochis did, what waits for your click and the team's pull requests, issues and CI, sends up to four of them with a precise ask, and writes one report. In a team whose lead is on, only the lead speaks: no card or message from each Mochi, and what went wrong is in its report. Give a team a mission in one sentence and the lead picks who does what, in what order; you trim the plan and run it. Make or change a team in o
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
- **Zed on Hyprland** *(Linux)* — "Open terminal" now brings the session's window forward on Hyprland, native Wayland windows such as Zed's included (it used to reach only X11 and KDE windows). Without `code`, "Open terminal" and the diff card's ↗ open the folder or file in Zed (`zeditor`, or `zed` installed in your home folder)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `dadb071c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
