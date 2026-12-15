# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: louis-cfm-coucou-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "louis-cfm-coucou-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T13:28:28.183Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-louis-cfm-coucou-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [louis-cfm-coucou-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T13:28:28.183Z`  
> **Learning ID**: `LEARN-EVO-louis-cfm-coucou-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), E (Creative Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from louis-cfm-coucou-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/louis-cfm-coucou-learnings.md`  
> **Source**: github ([https://github.com/Louis-CFM/coucou](https://github.com/Louis-CFM/coucou))  
> **Source Version**: `da154ac9`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T13:27:33.652Z  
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
> **Harvest Timestamp**: 2026-12-15T13:27:33.646Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Louis-CFM/coucou`
- **Description**: A tiny friend in your Mac's notch and on your iPhone that keeps an eye on your AI coding agents: Claude Code, Codex, Cursor, Gemini CLI, Antigravity and more. Approve from the notch or your Lock Screen. Remembers your Claude sessions, and Mochis, small agents, work on your repos.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 7687 stars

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
- **Issue #1171** (2026-12-12): **BUG REPORT**
  *Symptoms*: **What happened**  **What you expected**  **How to reproduce**  **macOS version**  **Mac model**  **Coucou version**  [github_issue_report.md](https://github.com/user-attachments/files/35498490/github_issue_report.md)  [github_issue_report.md](https://github.com/user-attachments/files/35498499/github_issue_report.md)
  **Post-Mortem & Fix Analysis**:
  > Closing since there are no details. If you hit a bug, please open a new issue with your system, the Coucou version, what you did and what happened (a screenshot or log helps).  --- _Generated by [Claude Code](https://claude.ai/code)_

- **Issue #1068** (2026-12-12): **Antigravity: completion notifications work, but permission approvals don't show in the notch**
  *Symptoms*: **What happened** Antigravity is detected by Coucou: I get the "task finished" notification in the notch. However, when the Antigravity agent asks for a permission, nothing shows up in the notch, so I can't approve or deny from there. I still have to do it inside Antigravity.  **What you expected** Permission requests from Antigravity should appear in the notch with approve/deny actions, like they do for Claude Code. If approvals are not supported for Antigravity (only monitoring), it would be great to have that documented in the README.  **How to reproduce** 1. Install Coucou and open Settings from the menu bar icon. 2. Install hooks (Settings → Install hooks). 3. Start an agent session in Antigravity and give it a task that needs    a permission (e.g. running a terminal command). 4. Watch the notch: only the completion notification arrives, no    permission prompt appears.  **macOS version** Version 27.0.1 (26A434)  **Mac model** MacBook Air M5  **Coucou version** Latest 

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

### Incident Patch 1: `006e4842` (2026-12-10)
**Commit Message**: Windows and Linux 0.8.1: Memory › Graph and Memory › Copies (#1351)

- Graph: a port of design/prototype/memory-galaxy.html (the Mac's
  MemoryGalaxy.swift is its port too) fed by `brain graph --json`: the
  black hole (the same shader, WebGL, 640 px at most; a plain shadow and
  ring without WebGL), the field stars, the comets, the signals along the
  links, the suction near the hole, the camera turning around the flat
  disc with inertia, zoom to the cursor, flying into a project, a star's
  page from `brain page <id> --json` with its linked pages, the Memories
  list with its filters, and Home (the dashboard). It draws on the
  window's shared animation loop, so it stops when the window is hidden.
- Copies (clips.rs): the clipboard glanced at once a second while the
  watch is on (on Windows only its sequence number, through clipboard-win,
  the version arboard already builds); what password managers mark as not
  to be watched, and Coucou's own pastes, left out. The last 30 copies in
  memory only, the kept ones in clips/kept.json, Summarize and Correct
  with Claude as Flow's clean-up does, Replace, Copy, Delete.
- The sidebar's Memory section: Search, Graph, Patterns, Copies,

**File**: `CHANGELOG.md` (modified, +5/-0)
```diff
@@ -51,6 +51,11 @@ Fixes:
 - **An island opened by an alert folds again** after the auto-close delay (#1253 by @tatsuki26)
 - **Coucou finds brain when Node comes from nvm** with a short default alias such as `22` (#1254 by @nicolas-de-letter)
 
+## Windows and Linux 0.8.1 — December 10, 2026
+
+- **Memory › Graph** — your memory as a galaxy around a black hole (you), as on the Mac: your projects, your conversations and what was retained from them, linked. Drag to turn around it, scroll or pinch to zoom, click a project to fly into it, click a star to open its page; **Home** sums it all up, **Memories** lists and filters them
+- **Memory › Copies** — what you copy, kept at hand: the last 30 copies stay in memory only, **Keep** saves one on the PC, and Claude can sum a kept text up or correct it. What password managers mark as not to be watched (Windows) and Coucou's own pastes are left out; *Watch the clipboard* turns it off
+
 ## Windows and Linux 0.8.0 — December 10, 2026
 
 - **The Coucou window, laid out like the Mac's** — the sidebar has Flow, Mail *(Windows)*, the Mochis and Memory, one section open at a time; every setting sits behind **Settings** at its foot, which slides the sidebar to the Settings menu (General, Flow, Agents, Integrations, Mail, Memory) with its way back; **Plans** shines at the top. The search field still finds any setting
```

**File**: `README.md` (modified, +2/-1)
```diff
@@ -226,6 +226,7 @@ Windows and Linux are released together, under the `windows-v*` and `linux-v*` t
 
 | Windows & Linux | Date | Highlights |
 |---------|------|------------|
+| 0.8.1 · [Windows](https://github.com/Louis-CFM/coucou/releases/tag/windows-v0.8.1) · [Linux](https://github.com/Louis-CFM/coucou/releases/tag/linux-v0.8.1) | Dec 10, 2026 | Memory › Graph, your memory as a galaxy, and Memory › Copies, what you copy kept at hand |
 | 0.8.0 · [Windows](https://github.com/Louis-CFM/coucou/releases/tag/windows-v0.8.0) · [Linux](https://github.com/Louis-CFM/coucou/releases/tag/linux-v0.8.0) | Dec 10, 2026 | The Coucou window laid out like the Mac's, Memory (search everything you did with Claude, Codex, Gemini, ChatGPT…), your memory plugged into every AI, the Mochis and their Cloud, the plans, the Yandex Music pill on Windows |
 | 0.7.0 · [Windows](https://github.com/Louis-CFM/coucou/releases/tag/windows-v0.7.0) · [Linux](https://github.com/Louis-CFM/coucou/releases/tag/linux-v0.7.0) | Dec 4, 2026 | Mochi's room, the Wardrobe with 26 skins, nine new outfits, the island on GNOME, Zed on Hyprland, a pill click opens the agent's window, a window that no longer keeps a CPU core busy |
 | 0.6.0 · [Windows](https://github.com/Louis-CFM/coucou/releases/tag/windows-v0.6.0) · [Linux](https://github.com/Louis-CFM/coucou/releases/tag/linux-v0.6.0) | Nov 21, 2026 | Start a Claude Code session from the island or from your Android phone, drop a file on a session, approve Antigravity and OpenCode, Botan founders list |
@@ -314,7 +315,7 @@ Download **[Coucou-Windows.msi](https://github.com/Louis-CFM/coucou/releases/dow
 
 This is only because the app isn't signed with a paid certificate yet. Coucou is open source, and Microsoft Defender scans the installer as clean.
 
-**Windows and Linux 0.8.0** lay the Coucou window out like the Mac's and bring **Memory** (search everything you did with Claude Code, Codex, Gemini, ChatGPT and the others, plugged back into each of them from Memory › Sources), **the Mochis** with their Cloud, and **Plans**; Coucou installs coucou-brain for you. **Windows and Linux 0.7.0** bring Mochi's room, the Wardrobe (26 skins, and your own), nine new outfits, the island under GNOME's top panel, Zed on Hyprland, and a window that no longer keeps a CPU core busy. **0.6.0** start a Claude Code session from the island (pick a project, say what to do) or from [Coucou for Android](#coucou-for-android) 0.6.0, drop a file on a session to put its path in the prompt, and approve Antigravity and OpenCode from the island. **0.5.9** keep a small island at the top of the screen once it is closed (Mochi, the time or your Claude usage in it), fold it with ✕, keep your language when you dictate, take any dictation key you like and, on Windows, quiet the other apps while you speak. **0.5.8** bring 14 fixes and features by @Ohualtex: permission requests wait their turn, Claude Desktop cards on Windows and its pill on Linux, plan usage in the compact island. **0.5.7** bring **Mail** to Windows with classic Outlook (search, automatic sorting, mail plans from the chat) and a search field for the settings. **0.5.6** chat on your own AI subscription (Claude Code, Antigravity, Gemini CLI, Codex, Cursor, Copilot) and speak Korean and Japanese. **0.5.5** answer on your Claude plan through Claude Code when no API key is saved. **0.5.4** bring 25 reliability fixes from the community. **0.5.3** bring **WhatsApp** to the island (experimental), with the gateway installed in one click. **0.5.2** turn Mochi blue when a new version waits and show what it brings after the update; they add **GitLab and Gitea** pills. **0.5.1** tell you when a new version is out (once you agree) and, on Windows, install it in one click; they also speak German and Turkish. **0.5.0** caught up with the Mac: Coucou is now an app with its own window in the taskbar, **Flow dictation** anywhere (hold right Ctrl, speak, let go) with Parakeet running offline on your computer, the **Notetaker** for your calls, and **« OK Coucou »** to talk to Mochi, powered by Claude with your key. On Linux, dictation works on X11 and Wayland. 0.4.0 paired with [Coucou for Android](#coucou-for-android): approve, answer and chat from your Android phone (Settings → Android phone, off by default). 0.3.0 added open on hover, your own sounds, a colour of your own for each Mochi and the Mochi-to-desktop shortcut; on Linux, the Spotify pill with Mochi dancing to it, global shortcuts on Wayland and "Open terminal" that brings the terminal forward. 0.2.0 caught up with the Mac: Codex, Copilot CLI, Muse Code and six more agents with approvals from the island, answers to Claude's questions, live diffs, GitHub pull requests and CI, plan usage, local models, the wardrobe, Mochi on the desktop, keyboard shortcuts, the weekly recap and 10 languages. See the [changelog](CHANGELOG.md).
+**Windows and Linux 0.8.1** add the memory **Graph** (a galaxy around you) and **Copies**. **Windows and Li
```

**File**: `windows/Cargo.lock` (modified, +3/-2)
```diff
@@ -804,9 +804,10 @@ dependencies = [
 
 [[package]]
 name = "coucou"
-version = "0.8.0"
+version = "0.8.1"
 dependencies = [
  "arboard",
+ "clipboard-win",
  "cpal",
  "dbus",
  "futures-util",
@@ -841,7 +842,7 @@ dependencies = [
 
 [[package]]
 name = "coucou-hook"
-version = "0.8.0"
+version = "0.8.1"
 dependencies = [
  "libc",
  "serde_json",
```

**File**: `windows/Cargo.toml` (modified, +1/-1)
```diff
@@ -3,7 +3,7 @@ members = ["src-tauri", "hook"]
 resolver = "2"
 
 [workspace.package]
-version = "0.8.0"
+version = "0.8.1"
 edition = "2021"
 license = "MIT"
 
```

**File**: `windows/README.md` (modified, +2/-0)
```diff
@@ -361,6 +361,8 @@ in Windows).
 | Where | What |
 |---|---|
 | Memory → Search | Everything you did with Claude Code, claude.ai, Codex, Gemini CLI, Qwen Code, and ChatGPT or DeepSeek exports, with a filter per source and the conversation beside the results |
+| Memory → Graph | Your memory as a galaxy around a black hole: drag to turn around it, scroll to zoom, click a project to fly into it, click a star to open its page. Home sums it up |
+| Memory → Copies | What you copy, kept at hand: the last 30 copies in memory only, Keep saves one on the PC, Claude sums it up or corrects it. The clipboard is glanced at once a second (on Windows only its counter, nothing read until it changes); what password managers mark as not to be watched is left out on Windows. Turn it off with *Watch the clipboard* |
 | Memory → Patterns, Usage | The topics and errors that come back, what Claude created, and which memories your agents actually use |
 | Settings → Memory → Sources | Plug the memory into Claude Code, Claude Desktop, Codex, Cursor, Gemini CLI, Antigravity, Qwen Code, Windsurf, OpenCode and VS Code. Coucou shows the change to the AI's settings file and writes it only after your click, with a dated backup. Import a claude.ai, ChatGPT or DeepSeek export (the zip, or its unzipped folder) |
 | Mochis → Team, Results, Cloud | Hire ready-made Mochis, turn them on and run them; approve or discard what they propose (nothing is posted without your click); move them to Coucou Cloud so they work while the PC sleeps |
```

**File**: `windows/package-lock.json` (modified, +2/-2)
```diff
@@ -1,12 +1,12 @@
 {
   "name": "coucou-windows",
-  "version": "0.8.0",
+  "version": "0.8.1",
   "lockfileVersion": 3,
   "requires": true,
   "packages": {
     "": {
       "name": "coucou-windows",
-      "version": "0.8.0",
+      "version": "0.8.1",
       "dependencies": {
         "@tauri-apps/api": "^2"
       },
```

**File**: `windows/package.json` (modified, +1/-1)
```diff
@@ -1,7 +1,7 @@
 {
   "name": "coucou-windows",
   "private": true,
-  "version": "0.8.0",
+  "version": "0.8.1",
   "type": "module",
   "scripts": {
     "dev": "vite",
```

**File**: `windows/src-tauri/Cargo.toml` (modified, +3/-0)
```diff
@@ -95,6 +95,9 @@ windows = { version = "0.61", features = [
 ] }
 # The clipboard for Flow dictation, kept out of the clipboard history. MIT/Apache-2.0.
 arboard = { version = "3.6", default-features = false }
+# Memory → Copies: the clipboard's sequence number and the formats password managers set to stay
+# unwatched. The version arboard already uses, so nothing new is compiled.
+clipboard-win = { version = "5.3.1", features = ["std"] }
 
 [target.'cfg(target_os = "linux")'.dependencies]
 # Secret Service (GNOME Keyring, KWallet) over D-Bus, encrypted in transit.
```

---

### Incident Patch 2: `da154ac9` (2026-12-13)
**Commit Message**: Memory: the background digest no longer spends the user's Claude limit unasked (#1358)

Windows and Linux ran `brain ingest` on its own (90 s after start, then every hour) with no limit:
the first run read the whole history of Claude Code sessions, one `claude -p` call each, on the
user's own login. The depth, dailyLimit and concurrency settings were never read by ingest, nothing
asked first, and a run in progress outlived the app.

brain: `ingest --background` (what the app now passes)
- does nothing at the default depth ("search" reads no model);
- live depth reads only the last 7 days; live and full read at most dailyLimit sessions a day
  (20 unless set, 0 switches it off); sessions only, no repos;
- one run at a time (.state/ingest.lock with the pid), also for a run typed by hand;
- stops after 3 failures in a row, and recognises more of what Claude says when a limit is spent
  ("You've hit your limit", "5-hour limit reached", "out of extra usage"...);
- writes .state/ingest-progress.json, shown in `brain status --json` (digest, digestedToday).

Coucou (Windows, Linux):
- starts `brain ingest --background`;
- ends a running digest, with the `claude` calls it started, when the 

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -2,6 +2,7 @@
 
 ## Unreleased
 
+- **The memory no longer spends your Claude limit in the background** *(Memory, Windows and Linux)* — Coucou used to read your whole history of Claude Code sessions on its own, with no limit and no question, as soon as the memory was set up. Now the background run does nothing at the default depth (Search only); choosing Live digest or Full backfill asks first, saying that it uses your own Claude account. It then reads at most 20 sessions a day (`dailyLimit`), only one run at a time, and stops after three failures in a row or when Claude says a limit is reached, in more of the ways Claude says it. The Memory page shows *Summing up 3 of 20 conversations…* with a Stop button, and turning the switch off or closing Coucou ends a run in progress, with the `claude` calls it started.
 - **Chat from your Android phone through your Mac** *(macOS, GitHub build)* — with its own switch, off by default: the phone talks to the model your Mac's chat uses, with the Mac's key, which never leaves it. Text only
 - **Your Android phone sees more of your Mac** *(macOS, GitHub build)* — Mochi's outfit follows the Mac's, and new switches in Settings → Android phone (all off by default) show the files an agent changed, last week's recap and the service cards you tick
 - **Start a task and search your memory from your Android phone** *(macOS, GitHub build)* — Settings → Android phone has two new switches, both off by default: the phone can start Claude Code, Codex, Cursor Agent or Antigravity in a project you worked in lately, and search your memory (it gets titles and short excerpts, never a whole conversation)
```

**File**: `brain/README.md` (modified, +4/-0)
```diff
@@ -173,6 +173,10 @@ il n'y a que l'adresse du Cloud et le client id, dans `.state/cloud/config.json`
 
 `digestModel` est le modèle qui lit chaque session pour écrire sa fiche (`brain ingest`) : Sonnet par défaut, parce que c'est l'appel le plus fréquent. `mergeModel` sert aux brouillons de skills et de Mochis, plus rares. Quand Claude refuse pour une limite (quota atteint, rate limit, prompt trop long), `brain ingest` s'arrête là sans relancer et sans marquer les sessions en échec : elles repassent au prochain run.
 
+## Ingestion en arrière-plan
+
+Quand une app lance `brain ingest --background` à intervalle régulier (Coucou sur Windows et Linux, toutes les heures), chaque session lue dépense la limite Claude de l'utilisateur. Alors : rien ne tourne tant que `depth` est `search` (le défaut) ; en `live`, seules les sessions des 7 derniers jours sont lues ; en `live` comme en `full`, au plus `dailyLimit` sessions par jour (20 par défaut, `0` coupe tout) ; jamais deux ingests à la fois (`.state/ingest.lock`) ; arrêt après 3 échecs de suite ; les dépôts ne sont pas lus. L'avancement est dans `.state/ingest-progress.json` et `brain status --json` (`digest`, `digestedToday`) pour que l'app l'affiche et puisse l'arrêter. Un `brain ingest` tapé à la main reste le choix de l'utilisateur : sans limite, mais avec le verrou.
+
 ## Cache et re-ingestion
 
 Le manifeste SQLite (`~/CoucouBrain/.state/manifest.db`) suit chaque session avec son `prompt_hash` — le SHA-256 du template de prompt au moment de la digestion. Une relance ne retraite que :
```

**File**: `brain/src/background.ts` (added, +167/-0)
```diff
@@ -0,0 +1,167 @@
+/**
+ * What keeps brain's digestion polite when an app starts it in the background (`brain ingest
+ * --background`, what Coucou on Windows and Linux does every hour).
+ *
+ * Each digest is a `claude -p` call: it spends the user's own Claude limit. So a background run
+ *   - does nothing at the default depth ("search" reads no model at all),
+ *   - never digests more than `dailyLimit` sessions a day (20 unless set),
+ *   - never runs twice at once (a lock with the process id),
+ *   - tells the app how far it is (a progress file), so the app can show it and stop it.
+ * A run typed by hand (`brain ingest`) is the user's own choice and keeps its old behaviour,
+ * except for the lock and the progress file.
+ */
+import fs from "node:fs";
+import path from "node:path";
+import type { BrainConfig } from "./config.js";
+import { expandHome } from "./utils.js";
+
+/** Sessions a background run may digest per day when the config says nothing. */
+export const DEFAULT_DAILY_LIMIT = 20;
+/** Live depth only reads sessions that ended this recently; full depth reads the whole history. */
+export const LIVE_WINDOW_DAYS = 7;
+/** Failures in a row after which a run stops asking Claude (a refusal we do not know yet). */
+export const MAX_FAILURES_IN_A_ROW = 3;
+/** A lock older than this is a run that died without cleaning up. */
+const LOCK_MAX_AGE_MS = 6 * 60 * 60 * 1000;
+
+export function stateDir(config: BrainConfig): string {
+  return path.join(expandHome(config.brainPath), ".state");
+}
+
+// ── What a background run may do ──────────────────────────────────────────────
+
+export interface BackgroundPlan {
+  run: boolean;
+  /** Why it does nothing (`depth`), or how much it may do. */
+  reason?: "depth" | "budget";
+  /** Sessions it may digest now. */
+  max: number;
+  /** Only sessions newer than this date (YYYY-MM-DD), for the live depth. */
+  since?: string;
+}
+
+export function dailyLimitOf(config: BrainConfig): number {
+  const n = Number(config.dailyLimit);
+  return Number.isFinite(n) && n >= 0 ? Math.floor(n) : DEFAULT_DAILY_LIMIT;
+}
+
+export function backgroundPlan(config: BrainConfig, now = new Date()): BackgroundPlan {
+  const depth = config.depth ?? "search";
+  if (depth === "search") return { run: false, reason: "depth", max: 0 };
+  const left = Math.max(0, dailyLimitOf(config) - digestedToday(config, now));
+  if (left === 0) return { run: false, reason: "budget", max: 0 };
+  if (depth === "live") {
+    const since = new Date(now.getTime() - LIVE_WINDOW_DAYS * 86_400_000);
+    return { run: true, max: left, since: since.toISOString().slice(0, 10) };
+  }
+  return { run: true, max: left };
+}
+
+// ── The day's count ───────────────────────────────────────────────────────────
+
+const dayOf = (d: Date) => d.toISOString().slice(0, 10);
+
+function countFile(config: BrainConfig): string {
+  return path.join(stateDir(config), "digest-today.json");
+}
+
+export function digestedToday(config: BrainConfig, now = new Date()): number {
+  try {
+    const j = JSON.parse(fs.readFileSync(countFile(config), "utf8")) as { day?: string; count?: number };
+    return j.day === dayOf(now) && Number.isFinite(j.count) ? Number(j.count) : 0;
+  } catch {
+    return 0;
+  }
+}
+
+/** One more session digested today (every run counts, hand-started or not). */
+export function countDigest(config: BrainConfig, now = new Date()): void {
+  try {
+    fs.mkdirSync(stateDir(config), { recursive: true });
+    fs.writeFileSync(countFile(config), JSON.stringify({ day: dayOf(now), count: digestedToday(config, now) + 1 }));
+  } catch { /* the count is a safety net, never a reason to fail */ }
+}
+
+// ── One run at a time ─────────────────────────────────────────────────────────
+
+function lockFile(config: BrainConfig): string {
+  return path.join(stateDir(config), "ingest.lock");
+}
+
+function alive(pid: number): boolean {
+  try {
+    process.kill(pid, 0);
+    return true;
+  } catch (e) {
+    return (e as NodeJS.ErrnoException).code === "EPERM";
+  }
+}
+
+/** True when this process now holds the lock; false when another live run holds it. */
+export function takeLock(config: BrainConfig, now = Date.now()): boolean {
+  const file = lockFile(config);
+  try {
+    const held = JSON.parse(fs.readFileSync(file, "utf8")) as { pid?: number; at?: number };
+    if (held.pid && held.pid !== process.pid && alive(held.pid) && now - Number(held.at ?? 0) < LOCK_MAX_AGE_MS) {
+      return false;
+    }
+  } catch { /* no lock, or a broken one: ours */ }
+  try {
+    fs.mkdirSync(path.dirname(file), { recursive: true });
+    fs.writeFileSync(file, JSON.stringify({ pid: process.pid, at: now }));
+  } catch { /* cannot lock: run anyway rather than never */ }
+  return true;
+}
+
+export function dropLock(config: BrainConfig): void {
+  try {
+    const held = JSON.parse(fs.readFileSync(lockFile(config), "utf8")) as { pid?: number };
+    if (held.pid === process.pid) fs.unlinkSync(lockFi
```

**File**: `brain/src/cli.ts` (modified, +38/-5)
```diff
@@ -24,6 +24,10 @@ import {
   formatConversationAsSessionCondensed,
 } from "./collect.js";
 import { Manifest } from "./manifest.js";
+import {
+  backgroundPlan, dailyLimitOf, digestedToday, takeLock, dropLock, writeProgress, clearProgress, readProgress,
+  countDigest, FailureBreaker,
+} from "./background.js";
 import { digestSessionWithRetry, digestRepo, digestPromptHash, ClaudeLimitError } from "./digest.js";
 import {
   ensureBrainDir,
@@ -98,9 +102,26 @@ program
   .option("--sessions-only", "Only process sessions, skip repos")
   .option("--force", "Re-digest sessions even if already processed with the same prompt version")
   .option("--claude-export <path>", "Ingest a Claude.ai data export (zip or folder with conversations.json)")
+  .option("--background", "How an app starts it on a timer: nothing at the default depth, at most dailyLimit sessions a day, sessions only")
   .action(async (opts) => {
     const config = loadConfig();
     assertNoRemote(config.brainPath);
+
+    // A run an app starts on a timer spends the user's Claude limit: it keeps to the depth and the daily limit.
+    const background = opts.background ? backgroundPlan(config) : null;
+    if (background && !background.run) {
+      console.log(background.reason === "depth"
+        ? "Depth is \"search\": nothing is read by a model. Choose Live or Full in the memory settings to digest sessions."
+        : `Daily limit reached (${dailyLimitOf(config)} sessions today). It continues tomorrow.`);
+      return;
+    }
+    if (!opts.dryRun) {
+      if (!takeLock(config)) {
+        console.log("Another ingest is already running: nothing to do.");
+        return;
+      }
+      process.on("exit", () => { dropLock(config); clearProgress(config); });
+    }
     const manifest = new Manifest(config.brainPath);
     const currentPromptHash = digestPromptHash();
 
@@ -125,7 +146,7 @@ program
     if (!opts.reposOnly && !opts.claudeExport) {
       const allDiscovered = discoverSessions(config, {
         includeSubagents: opts.includeSubagents,
-        sinceDate: opts.since,
+        sinceDate: opts.since ?? background?.since,
         projectFilter: opts.project,
       });
 
@@ -184,12 +205,13 @@ program
         }
       }
 
-      const toProcess = opts.limit ? pending.slice(0, opts.limit) : pending;
+      const limit = background ? background.max : opts.limit;
+      const toProcess = limit ? pending.slice(0, limit) : pending;
 
       console.log("\n📚 Sessions");
       console.log(`  Découvertes : ${discovered.length}`);
       console.log(`  À traiter   : ${pending.length}`);
-      if (opts.limit) console.log(`  Limitées à  : ${toProcess.length}`);
+      if (limit) console.log(`  Limitées à  : ${toProcess.length}`);
 
       if (opts.dryRun) {
         console.log("\n--- DRY RUN : sessions ---");
@@ -218,9 +240,11 @@ program
         const maskedByType: Record<string, number> = {};
         let doneCount = 0;
         let failCount = 0;
+        const breaker = new FailureBreaker();
 
         for (const s of toProcess) {
           const idx = doneCount + failCount + 1;
+          writeProgress(config, idx - 1, toProcess.length);
           console.log(
             `\n  [${idx}/${toProcess.length}] ${s.project_path.slice(-50)} / ${s.id.slice(0, 8)}…`
           );
@@ -290,6 +314,8 @@ program
             updatePeople(digest, condensed.date, recordId, config, allIds);
 
             manifest.markSessionDone(s.id, recordId, digest.projects, currentPromptHash);
+            countDigest(config);
+            breaker.ok();
             doneCount++;
             console.log(`    ✓ ${recordId}`);
           } catch (e) {
@@ -301,12 +327,17 @@ program
             console.error(`    ✗ Échec: ${(e as Error).message.slice(0, 200)}`);
             manifest.markSessionFailed(s.id);
             failCount++;
+            const stop = breaker.failed();
 
             // Clean up: delete record file if it was created before the failure
             if (recordFileCreated && fs.existsSync(recordFileCreated)) {
               fs.unlinkSync(recordFileCreated);
               console.log(`    🗑  fiche supprimée (échec propre)`);
             }
+            if (stop) {
+              console.error("    ⏸  Trois échecs de suite : arrêt, pour ne pas dépenser la limite de Claude pour rien.");
+              break;
+            }
           }
         }
 
@@ -318,7 +349,7 @@ program
     }
 
     // ── Repos ─────────────────────────────────────────────────────────────────
-    if (!opts.sessionsOnly && !opts.claudeExport) {
+    if (!opts.sessionsOnly && !opts.claudeExport && !background) {
       const repos = discoverRepos(config);
       console.log(`\n🗂  Repos : ${repos.length} découverts`);
 
@@ -2172,8 +2203,10 @@ program
       rawIndex,
       manifest: manifestStats,
       pause,
-      dailyLimit: config.dailyLimit ?? 50,
+      dailyLimit: dailyLimitOf(config),
       concurrency: config.concurrency ?? 3,
+      digest: re
```

**File**: `brain/src/digest.ts` (modified, +1/-1)
```diff
@@ -97,7 +97,7 @@ const DIGEST_SYSTEM_PROMPT =
  */
 export class ClaudeLimitError extends Error {}
 
-const LIMIT_RE = /usage limit|rate.?limit|limit reached|overloaded|prompt is too long|too long for|credit balance|not logged in|invalid api key|please run \/login/i;
+export const LIMIT_RE = /usage limit|rate.?limit|limit reached|hit your (?:\w+ )?limit|(?:5.hour|weekly|session|monthly) limit|out of (?:extra )?usage|resets? (?:at )?\d|overloaded|prompt is too long|too long for|credit balance|not logged in|invalid api key|please run \/login/i;
 
 /** The model reading a session: `digestModel`, Sonnet when unset. */
 export function digestModelOf(config: BrainConfig): string {
```

**File**: `brain/tests/background.test.ts` (added, +138/-0)
```diff
@@ -0,0 +1,138 @@
+import { describe, it, expect, beforeEach, afterEach } from "vitest";
+import fs from "node:fs";
+import os from "node:os";
+import path from "node:path";
+import type { BrainConfig } from "../src/config.js";
+import {
+  backgroundPlan, countDigest, dailyLimitOf, digestedToday, takeLock, dropLock, writeProgress, readProgress,
+  clearProgress, FailureBreaker, DEFAULT_DAILY_LIMIT, LIVE_WINDOW_DAYS,
+} from "../src/background.js";
+import { LIMIT_RE } from "../src/digest.js";
+
+let dir: string;
+const config = (extra: Partial<BrainConfig> = {}): BrainConfig => ({
+  brainPath: dir, claudeProjectsPath: path.join(dir, "none"), repoPaths: [],
+  chunkModel: "sonnet", mergeModel: "opus", maxChunkTokens: 100000, language: "en", repoAliases: {}, ...extra,
+});
+
+beforeEach(() => { dir = fs.mkdtempSync(path.join(os.tmpdir(), "brain-background")); });
+afterEach(() => { fs.rmSync(dir, { recursive: true, force: true }); });
+
+describe("what a background run may do", () => {
+  it("does nothing at the default depth, so no model is read until the user chooses", () => {
+    expect(backgroundPlan(config())).toMatchObject({ run: false, reason: "depth" });
+    expect(backgroundPlan(config({ depth: "search" }))).toMatchObject({ run: false, reason: "depth" });
+  });
+
+  it("starts small: 20 sessions a day unless the config says otherwise", () => {
+    expect(DEFAULT_DAILY_LIMIT).toBe(20);
+    expect(dailyLimitOf(config())).toBe(20);
+    expect(backgroundPlan(config({ depth: "full" }))).toEqual({ run: true, max: 20 });
+    expect(dailyLimitOf(config({ dailyLimit: 5 }))).toBe(5);
+    expect(dailyLimitOf(config({ dailyLimit: -3 }))).toBe(20);
+    expect(dailyLimitOf(config({ dailyLimit: 0 }))).toBe(0);
+  });
+
+  it("live depth only reads the last days; full depth reads everything", () => {
+    const now = new Date("2026-12-10T12:00:00Z");
+    const live = backgroundPlan(config({ depth: "live" }), now);
+    expect(live.run).toBe(true);
+    expect(live.since).toBe("2026-12-03");
+    expect(LIVE_WINDOW_DAYS).toBe(7);
+    expect(backgroundPlan(config({ depth: "full" }), now).since).toBeUndefined();
+  });
+
+  it("stops for the day once the limit is spent, and starts again tomorrow", () => {
+    const c = config({ depth: "full", dailyLimit: 3 });
+    const day = new Date("2026-12-10T08:00:00Z");
+    for (let i = 0; i < 2; i++) countDigest(c, day);
+    expect(digestedToday(c, day)).toBe(2);
+    expect(backgroundPlan(c, day)).toEqual({ run: true, max: 1 });
+    countDigest(c, day);
+    expect(backgroundPlan(c, day)).toMatchObject({ run: false, reason: "budget" });
+    expect(backgroundPlan(c, new Date("2026-12-11T08:00:00Z"))).toEqual({ run: true, max: 3 });
+  });
+
+  it("a daily limit of 0 switches digestion off", () => {
+    expect(backgroundPlan(config({ depth: "full", dailyLimit: 0 }))).toMatchObject({ run: false, reason: "budget" });
+  });
+});
+
+describe("one run at a time", () => {
+  it("refuses a second run while the first is alive, and takes over a dead one", () => {
+    const c = config();
+    fs.mkdirSync(path.join(dir, ".state"), { recursive: true });
+    const lock = path.join(dir, ".state", "ingest.lock");
+    // Another live process (the parent of this test) holds it.
+    fs.writeFileSync(lock, JSON.stringify({ pid: process.ppid, at: Date.now() }));
+    expect(takeLock(c)).toBe(false);
+    // A process that is gone does not hold anything.
+    fs.writeFileSync(lock, JSON.stringify({ pid: 2 ** 22 + 12345, at: Date.now() }));
+    expect(takeLock(c)).toBe(true);
+    expect(JSON.parse(fs.readFileSync(lock, "utf8")).pid).toBe(process.pid);
+    dropLock(c);
+    expect(fs.existsSync(lock)).toBe(false);
+  });
+
+  it("a lock older than six hours is stale even if its pid is alive", () => {
+    const c = config();
+    fs.mkdirSync(path.join(dir, ".state"), { recursive: true });
+    fs.writeFileSync(path.join(dir, ".state", "ingest.lock"), JSON.stringify({ pid: process.ppid, at: Date.now() - 7 * 3600_000 }));
+    expect(takeLock(c)).toBe(true);
+  });
+
+  it("a broken lock file does not block", () => {
+    const c = config();
+    fs.mkdirSync(path.join(dir, ".state"), { recursive: true });
+    fs.writeFileSync(path.join(dir, ".state", "ingest.lock"), "not json");
+    expect(takeLock(c)).toBe(true);
+  });
+});
+
+describe("progress, for the app", () => {
+  it("shows how far the run is, with the process id to stop it", () => {
+    const c = config();
+    expect(readProgress(c)).toBeNull();
+    writeProgress(c, 3, 20);
+    expect(readProgress(c)).toEqual({ running: true, done: 3, total: 20, pid: process.pid });
+    clearProgress(c);
+    expect(readProgress(c)).toBeNull();
+  });
+
+  it("ignores a progress file left by a run that died", () => {
+    const c = config();
+    fs.mkdirSync(path.join(dir, ".state"), { recursive: true });
+    fs.writeFileSync(path.join(dir, ".state", "ingest-progress.json"), JSON.stringify({ running: true, done: 1, total:
```

**File**: `windows/src-tauri/src/brain.rs` (modified, +83/-5)
```diff
@@ -5,12 +5,13 @@
 // the system keystore, never written anywhere.
 //
 // On the Mac, launchd wakes brain. Here Coucou does, while it runs: the Mochis every 15 minutes
-// (`brain mochi due`), the memory every hour (`brain ingest`).
+// (`brain mochi due`), the memory every hour (`brain ingest --background`: nothing until the user
+// chose a depth, then at most the daily limit; Stop and closing Coucou end it).
 
 use std::path::{Path, PathBuf};
 use std::process::Stdio;
 use std::sync::atomic::{AtomicBool, Ordering};
-use std::sync::OnceLock;
+use std::sync::{Mutex, OnceLock};
 use std::time::Duration;
 
 use serde::Serialize;
@@ -213,14 +214,25 @@ pub async fn run(args: Vec<String>, stdin: Option<String>) -> Result<String, Str
         cmd.env("COUCOU_CLOUD_TOKEN", token);
     }
     let mut child = cmd.spawn().map_err(|e| e.to_string())?;
+    let pid = child.id();
+    if let Some(pid) = pid {
+        RUNNING.lock().unwrap().push(pid);
+    }
     if let Some(mut pipe) = child.stdin.take() {
         if let Some(input) = stdin {
             let _ = pipe.write_all(input.as_bytes()).await;
         }
         drop(pipe);
     }
-    let out = tokio::time::timeout(RUN_TIMEOUT, child.wait_with_output())
-        .await
+    let waited = tokio::time::timeout(RUN_TIMEOUT, child.wait_with_output()).await;
+    if let Some(pid) = pid {
+        RUNNING.lock().unwrap().retain(|p| *p != pid);
+        // Out of time: stop brain and the `claude` calls it started, not only brain itself.
+        if waited.is_err() {
+            kill_tree(pid);
+        }
+    }
+    let out = waited
         .map_err(|_| "brain took too long".to_string())?
         .map_err(|e| e.to_string())?;
     let stderr = String::from_utf8_lossy(&out.stderr);
@@ -238,6 +250,41 @@ pub async fn run(args: Vec<String>, stdin: Option<String>) -> Result<String, Str
     Ok(stdout)
 }
 
+/// The brain processes Coucou started and that are still running.
+static RUNNING: Mutex<Vec<u32>> = Mutex::new(Vec::new());
+
+/// Stops a process and everything it started: brain, and the `claude` calls it makes. On Windows a
+/// child outlives its parent, so killing brain alone would leave a digest running.
+fn kill_tree(pid: u32) {
+    let mut cmd = std::process::Command::new(if cfg!(windows) { "taskkill" } else { "pkill" });
+    if cfg!(windows) {
+        cmd.args(["/PID", &pid.to_string(), "/T", "/F"]);
+    } else {
+        // Its children first, then itself.
+        cmd.args(["-TERM", "-P", &pid.to_string()]);
+    }
+    cmd.stdin(Stdio::null()).stdout(Stdio::null()).stderr(Stdio::null());
+    platform::no_console(&mut cmd);
+    let _ = cmd.status();
+    #[cfg(unix)]
+    {
+        let mut me = std::process::Command::new("kill");
+        me.args(["-TERM", &pid.to_string()]).stdin(Stdio::null()).stdout(Stdio::null()).stderr(Stdio::null());
+        let _ = me.status();
+    }
+}
+
+/// Stops what brain is digesting now: the Stop button, the switch turned off, Coucou closing.
+/// Returns how many runs it stopped.
+pub fn stop_all() -> usize {
+    let pids: Vec<u32> = std::mem::take(&mut *RUNNING.lock().unwrap());
+    for pid in &pids {
+        kill_tree(*pid);
+    }
+    // A run started by hand in a terminal is the user's own; only ours are stopped.
+    pids.len()
+}
+
 /// A file brain wrote (a Mochi's result), read for the Coucou window: only inside the memory
 /// folder, and at most 512 KB.
 pub fn read(path: &str) -> Result<String, String> {
@@ -288,7 +335,8 @@ pub fn start(app: AppHandle) {
                     log::line(format!("brain: mochi due: {err}"));
                 }
                 if tick % 4 == 0 {
-                    match run(vec!["ingest".into()], None).await {
+                    // `--background`: at the default depth it reads nothing, and it keeps to the daily limit.
+                    match run(vec!["ingest".into(), "--background".into()], None).await {
                         Ok(_) => {
                             let _ = app.emit("brain-changed", "ingest");
                         }
@@ -325,6 +373,36 @@ mod tests {
         assert!(!node_ok(""));
     }
 
+    /// Stop and closing Coucou must end what brain is doing, not only forget about it.
+    #[test]
+    fn stopping_ends_the_running_process() {
+        let mut cmd = std::process::Command::new(if cfg!(windows) { "ping" } else { "sleep" });
+        if cfg!(windows) {
+            cmd.args(["-n", "60", "127.0.0.1"]);
+        } else {
+            cmd.arg("60");
+        }
+        cmd.stdin(Stdio::null()).stdout(Stdio::null()).stderr(Stdio::null());
+        platform::no_console(&mut cmd);
+        let mut child = cmd.spawn().expect("a long-running process");
+        RUNNING.lock().unwrap().push(child.id());
+        assert!(child.try_wait().unwrap().is_none(), "still running");
+        assert!(stop_all() >= 1);
+        let mut ended = false;
+        for _ in 0..50 {
+            if child.try_wait().unwrap().is_some() {
+                end
```

**File**: `windows/src-tauri/src/lib.rs` (modified, +12/-0)
```diff
@@ -760,6 +760,12 @@ fn brain_set_secret(which: String, value: String) -> Result<(), String> {
     brain::set_secret(&which, &value)
 }
 
+/// The Stop button: ends the digest running now (the switch stays as it is).
+#[tauri::command]
+fn brain_stop_digest() -> usize {
+    brain::stop_all()
+}
+
 /// Coucou wakes brain or not (Memory's settings).
 #[tauri::command]
 fn brain_set_wake(app: AppHandle, shared: State<Shared>, on: bool) -> Result<(), String> {
@@ -771,6 +777,9 @@ fn brain_set_wake(app: AppHandle, shared: State<Shared>, on: bool) -> Result<(),
     settings::save(&settings).map_err(|e| e.to_string())?;
     if on {
         brain::start(app);
+    } else {
+        // The switch also ends a digest already running.
+        brain::stop_all();
     }
     Ok(())
 }
@@ -1158,6 +1167,7 @@ pub fn run() {
             local_set_key,
             chat_reset,
             ingest_file,
+            brain_stop_digest,
             secret_present,
             claude_ready,
             subscription_status,
@@ -1359,6 +1369,8 @@ pub fn run() {
             // Withdraw the phone link's announcement on the local network before the process ends.
             if let tauri::RunEvent::Exit = event {
                 phone_link::stop_on_exit(app);
+                // A digest started by Coucou ends with it: it spends the user's Claude limit.
+                brain::stop_all();
                 notes::shutdown(app);
                 // GOWA started by Coucou stops with it; the conversations were only in memory.
                 whatsapp::shutdown();
```

---

### Incident Patch 3: `01d3c216` (2026-12-10)
**Commit Message**: Windows and Linux 0.8.3: the Graph shows on every GPU, reading depth, Claude Code's Connect (#1355)

- Graph: the black-hole shader is traced at 320 px at most, every 3rd
  frame (every frame while dragging), halved while a trace takes over 20 ms,
  replaced by the plain shadow under 96 px, on a software renderer
  (failIfMajorPerformanceCaveat) or when the GPU context is lost; an error
  in the drawing is shown over the galaxy instead of a black screen.
- Memory › Sources: Reading depth (search, live, full) through
  `brain config set depth`, as on the Mac.
- Connect Claude Code: when settings.json already has the hooks but
  coucou-brain isn't in `claude mcp`'s list, the plan says so and Confirm
  runs the apply (which adds it) instead of a dead end.
- Version 0.8.3, CHANGELOG, README row, What's new.


Claude-Session: https://claude.ai/code/session_01LJm3SRL9k3gBPaVtfPhwcT

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +6/-0)
```diff
@@ -51,6 +51,12 @@ Fixes:
 - **An island opened by an alert folds again** after the auto-close delay (#1253 by @tatsuki26)
 - **Coucou finds brain when Node comes from nvm** with a short default alias such as `22` (#1254 by @nicolas-de-letter)
 
+## Windows and Linux 0.8.3 — December 10, 2026
+
+- **Memory › Graph no longer stays black** — the black hole is traced at 320 pixels at most and every third frame, a slow graphics card halves it, a software renderer or a lost GPU context gets the plain shadow, and anything that breaks the drawing is said over the galaxy instead of leaving it black
+- **Memory › Sources › Reading depth** — search only, live digest (Claude sums up each new conversation into memories), or full backfill (your past conversations too, a few a day): the memories and the Graph fill up from there, as on the Mac
+- **Connecting Claude Code when its settings are already right** — when the hooks are already in settings.json but the coucou-brain server isn't in Claude Code's own list, Connect says so and adds it with `claude mcp add`, instead of showing nothing to change and staying unconnected
+
 ## Windows and Linux 0.8.2 — December 10, 2026
 
 - **Settings › Phone, laid out like the Mac's** — cards of settings, each with its title and what it does on the left and its switch on the right; the pairing code and its notes in their own card; the services and the chat models as orange ticks instead of the system's blue boxes. Nothing changes in what the page does
```

**File**: `README.md` (modified, +1/-0)
```diff
@@ -226,6 +226,7 @@ Windows and Linux are released together, under the `windows-v*` and `linux-v*` t
 
 | Windows & Linux | Date | Highlights |
 |---------|------|------------|
+| 0.8.3 · [Windows](https://github.com/Louis-CFM/coucou/releases/tag/windows-v0.8.3) · [Linux](https://github.com/Louis-CFM/coucou/releases/tag/linux-v0.8.3) | Dec 10, 2026 | The Graph shows on every graphics card, Memory's reading depth, Connect for Claude Code fixed |
 | 0.8.2 · [Windows](https://github.com/Louis-CFM/coucou/releases/tag/windows-v0.8.2) · [Linux](https://github.com/Louis-CFM/coucou/releases/tag/linux-v0.8.2) | Dec 10, 2026 | Settings › Phone laid out like the Mac's |
 | 0.8.1 · [Windows](https://github.com/Louis-CFM/coucou/releases/tag/windows-v0.8.1) · [Linux](https://github.com/Louis-CFM/coucou/releases/tag/linux-v0.8.1) | Dec 10, 2026 | Memory › Graph, your memory as a galaxy, and Memory › Copies, what you copy kept at hand |
 | 0.8.0 · [Windows](https://github.com/Louis-CFM/coucou/releases/tag/windows-v0.8.0) · [Linux](https://github.com/Louis-CFM/coucou/releases/tag/linux-v0.8.0) | Dec 10, 2026 | The Coucou window laid out like the Mac's, Memory (search everything you did with Claude, Codex, Gemini, ChatGPT…), your memory plugged into every AI, the Mochis and their Cloud, the plans, the Yandex Music pill on Windows |
```

**File**: `windows/Cargo.lock` (modified, +2/-2)
```diff
@@ -804,7 +804,7 @@ dependencies = [
 
 [[package]]
 name = "coucou"
-version = "0.8.2"
+version = "0.8.3"
 dependencies = [
  "arboard",
  "clipboard-win",
@@ -842,7 +842,7 @@ dependencies = [
 
 [[package]]
 name = "coucou-hook"
-version = "0.8.2"
+version = "0.8.3"
 dependencies = [
  "libc",
  "serde_json",
```

**File**: `windows/Cargo.toml` (modified, +1/-1)
```diff
@@ -3,7 +3,7 @@ members = ["src-tauri", "hook"]
 resolver = "2"
 
 [workspace.package]
-version = "0.8.2"
+version = "0.8.3"
 edition = "2021"
 license = "MIT"
 
```

**File**: `windows/package-lock.json` (modified, +2/-2)
```diff
@@ -1,12 +1,12 @@
 {
   "name": "coucou-windows",
-  "version": "0.8.2",
+  "version": "0.8.3",
   "lockfileVersion": 3,
   "requires": true,
   "packages": {
     "": {
       "name": "coucou-windows",
-      "version": "0.8.2",
+      "version": "0.8.3",
       "dependencies": {
         "@tauri-apps/api": "^2"
       },
```

**File**: `windows/package.json` (modified, +1/-1)
```diff
@@ -1,7 +1,7 @@
 {
   "name": "coucou-windows",
   "private": true,
-  "version": "0.8.2",
+  "version": "0.8.3",
   "type": "module",
   "scripts": {
     "dev": "vite",
```

**File**: `windows/src-tauri/tauri.conf.json` (modified, +1/-1)
```diff
@@ -1,7 +1,7 @@
 {
   "$schema": "https://schema.tauri.app/config/2",
   "productName": "Coucou",
-  "version": "0.8.2",
+  "version": "0.8.3",
   "identifier": "fr.louisraille.coucou",
   "build": {
     "beforeDevCommand": "npm run dev",
```

**File**: `windows/src/hub/hub.css` (modified, +64/-0)
```diff
@@ -3200,3 +3200,67 @@ button.galaxy-hbar:hover:not(:disabled) {
 .phone-page > div > div:empty {
   display: none;
 }
+
+.galaxy-broken {
+  position: absolute;
+  z-index: 8;
+  left: 18px;
+  bottom: 70px;
+  max-width: 60%;
+  padding: 8px 12px;
+  border-radius: 10px;
+  background: rgba(60, 14, 14, 0.85);
+  color: #ffb4ab;
+  font: 500 12px var(--font);
+  user-select: text;
+}
+
+button.brain-depth {
+  display: flex;
+  align-items: flex-start;
+  gap: 12px;
+  width: 100%;
+  padding: 4px 0;
+  background: transparent;
+  text-align: start;
+  color: var(--hub-text);
+  font: inherit;
+}
+
+button.brain-depth:hover:not(:disabled) {
+  background: transparent;
+  transform: none;
+}
+
+button.brain-depth .title {
+  font: 600 13px var(--font);
+}
+
+button.brain-depth .detail {
+  font-size: 12px;
+  color: var(--hub-secondary);
+  margin-top: 2px;
+}
+
+.brain-radio {
+  flex: 0 0 16px;
+  width: 16px;
+  height: 16px;
+  margin-top: 1px;
+  border-radius: 50%;
+  border: 1.5px solid rgba(255, 255, 255, 0.3);
+  display: grid;
+  place-items: center;
+}
+
+.brain-depth.on .brain-radio {
+  border-color: var(--hub-accent);
+}
+
+.brain-depth.on .brain-radio::after {
+  content: "";
+  width: 8px;
+  height: 8px;
+  border-radius: 50%;
+  background: var(--hub-accent);
+}
```

#### Recent Merged Pull Requests:
- **PR #1358** (2026-12-13): Memory: the background digest no longer spends the user's Claude limit unasked (@Rhytam23)
- **PR #1355** (2026-12-10): Windows and Linux 0.8.3: the Graph shows on every GPU, reading depth, Claude Code Connect (@Louis-CFM)
- **PR #1353** (2026-12-11): macOS: more of the Android phone link (chat, tasks, memory, files, recap, services) (@Rhytam23)
- **PR #1352** (2026-12-10): Windows and Linux 0.8.2: Settings › Phone laid out like the Mac's (@Louis-CFM)
- **PR #1351** (2026-12-10): Windows and Linux 0.8.1: Memory › Graph and Memory › Copies (@Louis-CFM)
- **PR #1349** (2026-12-10): Windows and Linux 0.8.0: the Mac's window, Memory, the Mochis and the plans (@Louis-CFM)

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

## X. Windows and Linux 0.8.1: Memory › Graph and Memory › Copies

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Louis-CFM/coucou. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `006e4842`: Windows and Linux 0.8.1: Memory › Graph and Memory › Copies. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
## Windows and Linux 0.8.1 — December 10, 2026

- **Memory › Graph** — your memory as a galaxy around a black hole (you), as on the Mac: your projects, your conversations and what was retained from them, linked. Drag to turn around it, scroll or pinch to zoom, click a project to fly into it, click a star to open its page; **Home** sums it all up, **Memories** lists and filters them
- **Memory › Copies** — what you copy, kept at hand: the last 30 copies stay in memory only, **Keep** saves one on the PC, and Claude can sum a kept text up or correct it. What password managers mark as not to be watched (Windows) and Coucou's own pastes are left out; *Watch the clipboard* turns it off

```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `006e4842` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
