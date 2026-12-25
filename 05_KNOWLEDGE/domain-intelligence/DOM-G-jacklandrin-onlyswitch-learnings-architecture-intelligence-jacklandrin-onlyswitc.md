# Domain G — Architecture Intelligence: Architecture Intelligence: jacklandrin-onlyswitch-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "jacklandrin-onlyswitch-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T08:00:04.501Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-jacklandrin-onlyswitch-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jacklandrin-onlyswitch-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T08:00:04.501Z`  
> **Learning ID**: `LEARN-EVO-jacklandrin-onlyswitch-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from jacklandrin-onlyswitch-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/jacklandrin-onlyswitch-learnings.md`  
> **Source**: github ([https://github.com/jacklandrin/OnlySwitch](https://github.com/jacklandrin/OnlySwitch))  
> **Source Version**: `d05a8adc`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T07:59:54.466Z  
> **Learning ID**: `learn-github-jacklandrin-onlyswitch`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): jacklandrin/OnlySwitch

> **Canonical Artifact**: `07_PROJECT_LEARNING/jacklandrin-onlyswitch-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/jacklandrin/OnlySwitch](https://github.com/jacklandrin/OnlySwitch))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-25T07:59:54.461Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `jacklandrin/OnlySwitch`
- **Description**: 👑 The all-in-one macOS menu bar companion: customizable controls, system monitor, AI Agent, Shortcuts, widgets, remote control, and more.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 6125 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Modules/Sources/AppFeature/CoreData/EvolutionCommandEntityLive.swift`
```
//
//  EvolutionCommandEntityLive.swift
//  OnlySwitch
//
//  Created by Jacklandrin on 2024/6/9.
//

import Extensions
import Foundation
import Switches
import OnlySwitchPersistence
import PrivilegedHelperCore

extension EvolutionCommandEntity {
    @MainActor static func backupCommands() throws -> [[String: String]] {
        try fetchResult().map { entity in
            var command: [String: String] = [:]
            for key in EvolutionBackup.commandKeys {
                switch entity.value(forKey: key) {
                case let uuid as UUID: command[key] = uuid.uuidString
                case let string as String: command[key] = string
                default: break
                }
            }
            return command
        }
    }

    /// Stores commands without running them. The privileged operation is re-derived from the
    /// compiled allowlist, so an imported file can't grant itself privileged-helper access.
    static func restore(_ commands: [[String: String]]) throws {
        try PersistenceController.shared.requireStore()
        for command in commands {
            guard
                let id = command["id"].flatMap(UUID.init(uuidString:)),
                let name = command["name"], !name.isEmpty,
                let controlType = command["itemType"].flatMap(ControlType.init(rawValue:))
            else {
                continue
            }
            let entity = try fetchRequest(by: id) ?? EvolutionCommandEntity(context: context)
            for key in EvolutionBackup.commandKeys where key != "id" && key != "privilegedOperationIdentifier" {
                entity.setValue(command[key], forKey: key)
            }
            entity.id = id
            entity.privilegedOperationIdentifier = EvolutionItem.trustedPrivilegedOperation(
                id: id,
                controlType: controlType,
                requestedOperation: command["privilegedOperationIdentifier"].flatMap(PrivilegedOperation.init(rawValue:))
            )?.rawValue
            entity.timestamp = Date()
        }
        if context.hasChanges {
            try context.save()
        }
    }

    static func addItem(item: EvolutionItem) throws {
        try PersistenceController.shared.requireStore()
        let entity = try EvolutionCommandEntity.fetchRequest(by: item.id) ?? EvolutionCommandEntity(context: context)

        if item.controlType == .Button {
            guard
                let singleCommand = item.singleCommand?.commandString,
                !singleCommand.isEmpty,
                let singleCommandTypeStr = item.singleCommand?.executeType.rawValue,
                item.singleCommand?.debugStatus == .success else {
                    context.reset()
                    throw EvolutionError.wrongCommand
                }
            entity.singleCommand = singleCommand
            entity.singleCommandType = singleCommandTypeStr

            entity.turnOnCommand = ""
            entity.turnOnCommandType = CommandExecuteType.shell.rawValue

            entity.turnOffCommand = ""
            entity.turnOffCommandType = CommandExecuteType.shell.rawValue

            entity.statusCommand = ""
            entity.statusCommandType = CommandExecuteType.shell.rawValue

            entity.trueCondition = ""

        } else {
            guard
                let onCommand = item.onCommand?.commandString,
                !onCommand.isEmpty,
                let onCommandTypeStr = item.onCommand?.executeType.rawValue,
                item.onCommand?.debugStatus == .success else {
                context.reset()
                throw EvolutionError.wrongCommand
            }
            entity.turnOnCommand = onCommand
            entity.turnOnCommandType = onCommandTypeStr

            guard
                let offCommand = item.offCommand?.commandString,
                !offCommand.isEmpty,
                let offCommandTypeStr = item.offCommand?.executeType.rawValue,
                item.offCommand?.debugStatus == .success else {
                context.reset()
                throw EvolutionError.wrongCommand
            }

            entity.turnOffCommand = offCommand
            entity.turnOffCommandType = offCommandTypeStr

            guard
                let statusCommand = item.statusCommand?.commandString,
                !statusCommand.isEmpty,
                let statusCommandTypeStr = item.statusCommand?.executeType.rawValue,
                let trueCondition = item.statusCommand?.trueCondition else {
                context.reset()
                throw EvolutionError.wrongCommand
            }
            entity.statusCommand = statusCommand
            entity.statusCommandType = statusCommandTypeStr
            entity.trueCondition = trueCondition

            entity.singleCommand = ""
            entity.singleCommandType = CommandExecuteType.shell.rawValue
        }

        if let iconName = item.iconName {
            entity.iconName = iconName
        }

        entity.name = item.name
        entity.itemType = item.controlType.rawValue
        entity.privilegedOperationIdentifier = EvolutionItem.trustedPrivilegedOperation(
            id: item.id,
            controlType: item.controlType,
            requestedOperation: item.privilegedOperation
        )?.rawValue
        entity.timestamp = Date()
        entity.id = item.id


        try context.save()
    }

    static func updateIcon(name: String, by id: UUID) throws {
        try PersistenceController.shared.requireStore()
        let entity = try EvolutionCommandEntity.fetchRequest(by: id)
        guard let entity else {
            throw EvolutionError.noneEntity
        }
        entity.iconName = name
        try context.save()
    }

    static func removeItem(by id: UUID) throws {
        try PersistenceController.shared.requireStore()
        guard let entity = try fetchRequest(by: id) else {
            throw EvolutionError.deleteFailed
        }

        context.delete(entity)
        try context.save()
    }
}

```

### Core Architecture Module: `Modules/Sources/AppFeature/Define/MusicPlaybackState.swift`
```
//
//  MusicPlaybackState.swift
//  OnlySwitch
//
//  Created by Jacklandrin on 2022/2/19.
//

import Foundation
enum MusicPlaybackState {
    case stopped
    case playing
    case paused
    case fastForwarding
    case rewinding
    case reposition
    
    var isActiveState: Bool {
        switch self {
        case .stopped, .paused:
            return false
        default:
            return true
        }
    }
}

```

### Core Architecture Module: `Modules/Sources/AppFeature/Features/RemoteAccess/Host/RemoteHostLifecycle.swift`
```
import Foundation

struct RemotePairingSnapshot: Codable, Equatable, Sendable {
    let deviceID: UUID
    let epoch: UInt64
    let generation: UInt64
    let wasRevoked: Bool
}

struct RemoteHostLifecycle: Sendable {
    private enum Phase: Sendable {
        case stopped
        case starting(UInt64)
        case listening(UInt64)
    }

    let maximumPendingHandshakes: Int
    let maximumAuthenticatedSessions: Int

    private(set) var generation: UInt64 = 0
    private var phase: Phase = .stopped
    private var pendingSessions: Set<UUID> = []
    private var authenticatedDevices: [UUID: UUID] = [:]
    private var revokedDevices: Set<UUID> = []
    private var deviceEpochs: [UUID: UInt64] = [:]

    var pendingCount: Int { pendingSessions.count }
    var authenticatedCount: Int { authenticatedDevices.count }

    func isActive(generation candidate: UInt64) -> Bool {
        guard candidate == generation else { return false }
        switch phase {
        case let .starting(active), let .listening(active): return active == candidate
        case .stopped: return false
        }
    }

    init(maximumPendingHandshakes: Int = 8, maximumAuthenticatedSessions: Int = 8) {
        self.maximumPendingHandshakes = max(1, maximumPendingHandshakes)
        self.maximumAuthenticatedSessions = max(1, maximumAuthenticatedSessions)
    }

    mutating func beginStart() -> UInt64 {
        generation &+= 1
        phase = .starting(generation)
        pendingSessions.removeAll()
        authenticatedDevices.removeAll()
        return generation
    }

    mutating func markListening(generation candidate: UInt64) -> Bool {
        guard case let .starting(active) = phase,
              active == candidate,
              candidate == generation else { return false }
        phase = .listening(candidate)
        return true
    }

    func isListening(generation candidate: UInt64) -> Bool {
        guard case let .listening(active) = phase else { return false }
        return active == candidate && candidate == generation
    }

    mutating func acceptPending(sessionID: UUID, generation candidate: UInt64) -> Bool {
        guard isListening(generation: candidate),
              pendingSessions.count < maximumPendingHandshakes,
              authenticatedDevices[sessionID] == nil else { return false }
        return pendingSessions.insert(sessionID).inserted
    }

    func mayAuthorize(sessionID: UUID, deviceID: UUID, generation candidate: UInt64) -> Bool {
        isListening(generation: candidate)
            && pendingSessions.contains(sessionID)
            && revokedDevices.contains(deviceID) == false
            && authenticatedDevices.count < maximumAuthenticatedSessions
    }

    func isAuthorized(sessionID: UUID, deviceID: UUID, generation candidate: UInt64) -> Bool {
        isListening(generation: candidate)
            && authenticatedDevices[sessionID] == deviceID
            && revokedDevices.contains(deviceID) == false
    }

    mutating func authorize(
        sessionID: UUID,
        deviceID: UUID,
        generation candidate: UInt64,
        credentialExists: Bool
    ) -> Bool {
        guard credentialExists,
              mayAuthorize(sessionID: sessionID, deviceID: deviceID, generation: candidate) else { return false }
        pendingSessions.remove(sessionID)
        authenticatedDevices[sessionID] = deviceID
        return true
    }

    func pairingEpoch(for deviceID: UUID) -> UInt64 { deviceEpochs[deviceID, default: 0] }

    func pairingSnapshot(for deviceID: UUID, generation candidate: UInt64) -> RemotePairingSnapshot? {
        guard isListening(generation: candidate) else { return nil }
        return RemotePairingSnapshot(
            deviceID: deviceID,
            epoch: pairingEpoch(for: deviceID),
            generation: candidate,
            wasRevoked: revokedDevices.contains(deviceID)
        )
    }

    func validateRepair(_ snapshot: RemotePairingSnapshot) -> Bool {
        isListening(generation: snapshot.generation)
            && pairingEpoch(for: snapshot.deviceID) == snapshot.epoch
    }

    mutating func commitRepair(_ snapshot: RemotePairingSnapshot) -> Bool {
        guard validateRepair(snapshot) else { return false }
        revokedDevices.remove(snapshot.deviceID)
        return true
    }

    mutating func rollbackRepair(_ snapshot: RemotePairingSnapshot) -> Bool {
        guard pairingEpoch(for: snapshot.deviceID) == snapshot.epoch else { return false }
        if snapshot.wasRevoked {
            revokedDevices.insert(snapshot.deviceID)
        } else {
            revokedDevices.remove(snapshot.deviceID)
        }
        return true
    }

    func isRevoked(_ deviceID: UUID) -> Bool { revokedDevices.contains(deviceID) }

    mutating func allowRepairedDevice(
        _ deviceID: UUID,
        pairingEpoch: UInt64,
        generation candidate: UInt64
    ) -> Bool {
        let snapshot = RemotePairingSnapshot(
            deviceID: deviceID,
            epoch: pairingEpoch,
            generation: candidate,
            wasRevoked: revokedDevices.contains(deviceID)
        )
        return commitRepair(snapshot)
    }

    mutating func revoke(deviceID: UUID) -> [UUID] {
        revokedDevices.insert(deviceID)
        deviceEpochs[deviceID, default: 0] &+= 1
        let affected = authenticatedDevices.compactMap { $0.value == deviceID ? $0.key : nil }
        affected.forEach { authenticatedDevices[$0] = nil }
        return affected.sorted { $0.uuidString < $1.uuidString }
    }

    mutating func end(sessionID: UUID) -> Bool {
        let wasAuthenticated = authenticatedDevices.removeValue(forKey: sessionID) != nil
        let wasPending = pendingSessions.remove(sessionID) != nil
        return wasAuthenticated || wasPending
    }

    mutating func stop() -> [UUID] {
        generation &+= 1
        phase = .stopped
        let sessions = Set(pendingSessions).union(authenticatedDevices.keys)
        pendingSessions.removeAll()
        authenticatedDevices.removeAll()
        return sessions.sorted { $0.uuidString < $1.uuidString }
    }

    mutating func fail(generation candidate: UInt64) -> [UUID] {
        guard candidate == generation else { return [] }
        switch phase {
        case let .starting(active) where active == candidate:
            return stop()
        case let .listening(active) where active == candidate:
            return stop()
        default:
            return []
        }
    }
}

```

### Core Architecture Module: `Modules/Sources/AppFeature/Features/ScreenGuide/ScreenGuideActEngine+Pointer.swift`
```
import ApplicationServices
import Extensions
import os
import ScreenGuide

/// What a pointer step needs beside Accessibility.
struct ScreenGuidePointerTools: Sendable {
    var pointing: any ScreenGuidePointing
    /// The process with the topmost window at each place, or nil where there is none.
    var owners: @Sendable ([CGPoint]) async -> [pid_t?]
    var displays: @Sendable () -> [CGRect]
}

/// Clicking and drawing. The pointer itself moves outside this actor, so the actor stays free for a new observation or
/// `stop` meanwhile; `gesture` keeps anything from acting beside it.
extension ScreenGuideActEngine {
    private enum Hit { case facts(ScreenGuideElementFacts?), silent }

    /// The app's panel needs a moment to let the mouse through.
    private static var panelChecks: Int { 10 }
    private static var panelInterval: Duration { .milliseconds(20) }

    // MARK: What is there

    /// Only reads, so it may be asked while an earlier drawing of the same reply is under way.
    func pointerFacts(run: UUID, step: ScreenGuideStep, pid: pid_t) async throws -> [ScreenGuideElementFacts?] {
        let surroundings = await environment(pid)
        if isOver(run) { throw ScreenGuideActEnd.stopped }
        if let block = ScreenGuideActPolicy.block(in: surroundings) { throw ScreenGuideActEnd.blocked(block) }
        let starts = step.operation.pointerStarts
        // Out of date. Performing the step will say so.
        guard let observed, observed.run == run, observed.generation == step.generation, observed.pid == pid,
              let bounds = bounds(for: step, in: observed) else { return starts.map { _ in nil } }
        let facts = starts.map { start -> ScreenGuideElementFacts? in
            // Silence is no answer. It does not match what is found before acting, or is silence again, and nothing is done.
            guard !isOver(run), case let .facts(facts) = hit(place(start, in: observed, within: bounds), in: observed, for: step.operation)
            else { return nil }
            return facts
        }
        if isOver(run) { throw ScreenGuideActEnd.stopped }
        return facts
    }

    private func hit(_ place: CGPoint, in observed: Observed, for operation: ScreenGuideOperation) -> Hit {
        let node: Backend.Node
        switch backend.element(at: place, of: backend.application(observed.pid)) {
        case let .found(found): node = found
        case .nothing: return .facts(nil)
        case .unanswered: return .silent
        }
        guard let control = control(around: node) else { return .silent }
        let walker = Walker(backend: backend, pid: observed.pid)
        let dialog = observed.known.values.first { !$0.dialog.isEmpty }?.dialog ?? []
        guard case var .found(facts, _) = walker.facts(
            of: observed.known[control] ?? Walker.Entry(node: control, dialog: dialog), in: observed.root
        ) else { return .silent }
        if control != node, facts.name.isEmpty {
            guard case let .found(inner, _) = walker.facts(of: Walker.Entry(node: node), in: observed.root) else { return .silent }
            facts.labels = inner.labels
        }
        if case .draw = operation {
            guard let isInCollection = isInCollection(node) else { return .silent }
            facts.isInCollection = isInCollection
        }
        return .facts(facts)
    }

    /// Whether a drag from there would move a file, a message or the like. Nil when the app does not answer.
    private func isInCollection(_ node: Backend.Node) -> Bool? {
        var current = node
        for _ in 0..<16 {
            guard case let .values(values) = backend.read([kAXRoleAttribute, kAXParentAttribute], of: current),
                  case let .text(role) = values[kAXRoleAttribute] else { return nil }
            if Self.collections.contains(role) { return true }
            guard ![kAXWindowRole, kAXSheetRole, kAXApplicationRole].contains(role),
                  case let .node(parent) = values[kAXParentAttribute] else { return false }
            current = parent
        }
        return false
    }

    private static var collections: Set<String> {
        [kAXRowRole, kAXCellRole, kAXColumnRole, kAXTableRole, kAXOutlineRole, kAXListRole, kAXBrowserRole, kAXGridRole, "AXCollection"]
    }

    /// The text or picture inside a button is not what a click there means. Nil when the app does not answer.
    private func control(around node: Backend.Node) -> Backend.Node? {
        var current = node
        for _ in 0..<6 {
            switch backend.read([kAXRoleAttribute, kAXParentAttribute], of: current) {
            case .gone where current == node, .unanswered: return nil
            case .gone, .refused: return node
            case let .values(values):
                guard case let .text(role) = values[kAXRoleAttribute] else { return node }
                if Self.controls.contains(role) { return current }
                guard !Self.surroundings.contains(role), case let .node(parent) = values[kAXParentAttribute] else { return node }
                current = parent
            }
        }
        return node
    }

    private static var controls: Set<String> {
        [
            kAXButtonRole, "AXLink", kAXMenuButtonRole, kAXPopUpButtonRole, kAXMenuItemRole, kAXMenuBarItemRole, kAXCheckBoxRole,
            kAXRadioButtonRole, kAXDisclosureTriangleRole, kAXTextFieldRole, kAXTextAreaRole, kAXComboBoxRole, kAXSliderRole,
            kAXIncrementorRole, kAXScrollBarRole,
        ]
    }
    private static var surroundings: Set<String> { [kAXWindowRole, kAXSheetRole, kAXApplicationRole, "AXWebArea", kAXScrollAreaRole] }

    // MARK: Places

    /// The part of the window the pointer may use, or nil when a point of the step is not on any display.
    private func bounds(for step: ScreenGuideStep, in observed: Observed) -> CGRect? {
        let frame = observed.root.screenWindow.frame.insetBy(dx: 1, dy: 1)
        let points: [ScreenGuidePoint] = switch step.operation {
        case let .click(point, _): [point]
        case let .draw(strokes): strokes.flatMap(\.self)
        default: []
        }
        guard let pointer, !frame.isNull, !frame.isEmpty, !points.isEmpty,
              points.allSatisfy({ (0...1000).contains($0.x) && (0...1000).contains($0.y) }) else { return nil }
        let places = points.map { place($0, in: observed, within: frame) }
        let displays = pointer.displays().map { $0.insetBy(dx: 1, dy: 1) }
        // A curve between its points must not run off the display either.
        for display in displays where places.allSatisfy(display.contains) { return frame.intersection(display) }
        return places.allSatisfy { place in displays.contains { $0.contains(place) } } ? frame : nil
    }

    private func place(_ point: ScreenGuidePoint, in observed: Observed, within bounds: CGRect) -> CGPoint {
        ScreenGuidePointerPath.clamp(point.location(in: observed.root.screenWindow.frame), to: bounds)
    }

    // MARK: Performing

    /// One gesture at most, for each step of one observation at most once.
    func performPointer(run: UUID, step: ScreenGuideStep, pid: pid_t) async -> ScreenGuideStepResult {
        let deed: Observed.Deed = if case .draw = step.operation { .drawing } else { .click }
        guard gesture == nil, let observed, observed.run == run, observed.generation == step.generation, observed.pid == pid,
              observed.deed == .none || observed.deed == .drawing && deed == .drawing, !observed.pointerSteps.contains(step.index)
        else { return isOver(run) ? .skipped : .stale }
        // Taken before anything is waited for.
        self.observed?.deed = deed
        self.observed?.pointerSteps.insert(step.index)
        gesture = run
        var timings = ScreenGuideTimings()
        let performTime = screenGuideStopwatch(clock)
        let result = await use(run: run, step: step, observed: observed)
        timings.add(.perform, performTime())
        endGesture()
        let goesOn = if case let .performed(outcome) = result {
            ScreenGuideActBatch.continues(after: step.operation, outcome: outcome, wasAnswered: true)
        } else { false }
        if !goesOn, self.observed?.run == run, self.observed?.generation == step.generation { self.observed = nil }
        Logger.screenGuide.notice("Act step timings: \(timings.summary, privacy: .public)")
        Logger.screenGuide.notice("Act step: \(step.operation.logName, privacy: .public), \(result.logName, privacy: .public)")
        return result
    }

    private func use(run: UUID, step: ScreenGuideStep, observed: Observed) async -> ScreenGuideStepResult {
        guard let pointer else { return .performed(.failed) }
        guard step.pointed.count == step.operation.pointerStarts.count else { return .stale }
        guard let bounds = bounds(for: step, in: observed) else { return .performed(.failed) }
        let starts = step.operation.pointerStarts.map { place($0, in: observed, within: bounds) }
        let ends = step.operation.pointerEnds.map { place($0, in: observed, within: bounds) }
        let mouse = ScreenGuidePointer(pointing: pointer.pointing, clock: clock)
        let mayGoOn: @Sendable () -> Bool = { [weak self] in self.map { !$0.isOver(run) } ?? false }
        guard await mouse.rests(mayGoOn: mayGoOn) else { return isOver(run) ? .skipped : .userTookOver }
        for _ in 0..<Self.panelChecks where !isOver(run) {
            guard await pointer.owners(starts).contains(getpid()) else { break }
            try? await clock.sleep(for: Self.panelInterval)
        }
        // Every place first, so that a drawing is not begun that cannot be finished.
        // An earlier drawing of this reply has changed the canvas, so then the places are judged but not compared.
        let isFirst = observed.deed == .none
        if let refusal = await refusal(run, step, at: starts, endingAt: ends, shown: isFirst ? step.pointed : nil, observed) {
            return re
```

### Core Architecture Module: `Modules/Sources/AppFeature/Features/ScreenGuide/ScreenGuideActEngine.swift`
```
import ApplicationServices
import Dispatch
import Extensions
import os
import ScreenGuide

/// Holds the references to another app's controls and is the only place that acts on them.
actor ScreenGuideActEngine<Backend: ScreenGuideAXBackend> {
    typealias Walker = ScreenGuideAXWalker<Backend>

    struct Observed {
        /// What was done since the window was read. Only the same kind may follow, and nothing follows a click.
        enum Deed { case none, control, drawing, click }

        var run: UUID
        var generation: Int
        var pid: pid_t
        var root: Walker.Root
        /// Those that were not used yet.
        var entries: [Int: Walker.Entry]
        /// All of them, to know what surrounds a control under the pointer.
        var known: [Backend.Node: Walker.Entry]
        var deed = Deed.none
        /// Pointer steps have no control that could be used up.
        var pointerSteps: Set<Int> = []
    }

    /// Accessibility calls block, which the shared threads of Swift concurrency must not.
    private let queue = DispatchSerialQueue(label: "jacklandrin.OnlySwitch.ScreenGuideActEngine")
    nonisolated var unownedExecutor: UnownedSerialExecutor { queue.asUnownedSerialExecutor() }

    let backend: Backend
    let windows: @Sendable (pid_t) async -> [ScreenGuideWindows.Window]
    let environment: @Sendable (pid_t) async -> ScreenGuideActEnvironment
    let clock: any Clock<Duration>
    /// Nil where there is no pointer to use.
    let pointer: ScreenGuidePointerTools?
    /// Outside the actor, so stopping does not wait for a call that is under way.
    private let stopped = OSAllocatedUnfairLock<Set<UUID>>(initialState: [])
    var observed: Observed?
    /// The run whose pointer step is under way. Awaiting lets other calls in, and none of them may act or start over then.
    var gesture: UUID?
    var gestureWaiters: [CheckedContinuation<Void, Never>] = []

    private static var windowBudget: Duration { .milliseconds(2500) }
    private static var menuBudget: Duration { .milliseconds(1000) }
    private static var checkInterval: Duration { .milliseconds(250) }
    private static var checks: [Duration] { Array(repeating: checkInterval, count: 7) }
    /// After a press that was answered. They add up to one interval, the least a sheet is given to appear.
    private static var quickChecks: [Duration] { [.milliseconds(50), .milliseconds(100), .milliseconds(100)] }

    /// What one reading after a step saw.
    private struct Reading: Equatable {
        var windowChanged: Bool
        var after: ScreenGuideElementFacts?
    }

    init(
        backend: Backend, windows: @escaping @Sendable (pid_t) async -> [ScreenGuideWindows.Window],
        environment: @escaping @Sendable (pid_t) async -> ScreenGuideActEnvironment, clock: any Clock<Duration> = ContinuousClock(),
        pointer: ScreenGuidePointerTools? = nil
    ) {
        self.backend = backend; self.windows = windows; self.environment = environment; self.clock = clock; self.pointer = pointer
    }

    nonisolated func stop(_ run: UUID) {
        stopped.withLock { _ = $0.insert(run) }
        Task { await forget(run) }
    }

    private func forget(_ run: UUID) { if observed?.run == run { observed = nil } }

    nonisolated func isStopped(_ run: UUID) -> Bool { stopped.withLock { $0.contains(run) } }
    nonisolated func isOver(_ run: UUID) -> Bool { Task.isCancelled || isStopped(run) }

    /// Without a picture. Replaces every reference of the previous observation.
    func observe(run: UUID, generation: Int, pid: pid_t) async throws -> ScreenGuideObservation {
        try await waitForGesture()
        observed = nil
        let surroundings = await environment(pid)
        if let block = ScreenGuideActPolicy.block(in: surroundings) { throw ScreenGuideActEnd.blocked(block) }
        // Decided before anything is read: a browser's menus are never asked for.
        let listsMenus = ScreenGuideActPolicy.listsMenus(bundleID: surroundings.bundleID)
        let walker = Walker(backend: backend, pid: pid)
        var timings = ScreenGuideTimings()
        let windowTime = screenGuideStopwatch(clock)
        let onScreen = await windows(pid)
        guard let root = try? walker.root(in: onScreen) else { throw ScreenGuideActEnd.windowUnavailable }
        let window = walker.windowEntries(root, includesMenus: listsMenus, until: .now + Self.windowBudget)
        timings.add(.window, windowTime())
        let menuTime = screenGuideStopwatch(clock)
        let menus = listsMenus ? walker.menuEntries(until: .now + Self.menuBudget) : []
        if listsMenus { timings.add(.menus, menuTime()) }
        Logger.screenGuide.notice("Act look timings: \(timings.summary, privacy: .public)")
        if isOver(run) { throw ScreenGuideActEnd.stopped }
        let all = (window.entries + menus).enumerated().map { (id: $0.offset + 1, entry: $0.element.0, facts: $0.element.1) }
        observed = Observed(
            run: run, generation: generation, pid: pid, root: root,
            entries: Dictionary(uniqueKeysWithValues: all.map { ($0.id, $0.entry) }),
            known: Dictionary(all.map { ($0.entry.node, $0.entry) }, uniquingKeysWith: { first, _ in first })
        )
        return ScreenGuideObservation(
            windowID: root.screenWindow.id, windowFrame: root.screenWindow.frame, windowTitle: walker.title(of: root.window),
            elements: all.map { ScreenGuideActElement(id: $0.id, facts: $0.facts) }, isPartial: window.isPartial,
            bundleID: surroundings.bundleID, hasWebArea: window.hasWebArea
        )
    }

    /// At most one change, attempted at most once.
    func perform(run: UUID, step: ScreenGuideStep, pid: pid_t) async -> ScreenGuideStepResult {
        if step.operation.isPointer { return await performPointer(run: run, step: step, pid: pid) }
        guard gesture == nil, let observed, observed.run == run, observed.generation == step.generation,
              [.none, .control].contains(observed.deed) else { return isOver(run) ? .skipped : .stale }
        self.observed?.deed = .control
        // The display of a calculator changes with each key. What a dialog says now is judged below, as before every step.
        let isLaterPress = observed.deed == .control && step.operation == .press
        // One attempt per control and observation, whatever comes of it. Taken before anything is waited for.
        let used = self.observed?.entries.removeValue(forKey: step.elementID)
        // The others stay only after a result that lets the next step follow.
        var goesOn = false
        defer {
            if !goesOn, self.observed?.run == run, self.observed?.generation == step.generation { self.observed = nil }
        }
        guard let entry = used else { return isOver(run) ? .skipped : .stale }
        let walker = Walker(backend: backend, pid: pid)
        let onScreen = await windows(pid)
        let surroundings = await environment(pid)
        // Nothing from here to the call can wait. If another app comes to the front meanwhile, the run is stopped.
        guard (try? walker.root(in: onScreen)) == observed.root,
              case let .found(facts, _) = walker.facts(of: entry, in: observed.root),
              ScreenGuideActStepCheck.isUnchanged(step.facts, facts, for: step.operation, ignoresDialog: isLaterPress) else { return isOver(run) ? .skipped : .stale }
        if let block = ScreenGuideActPolicy.block(in: surroundings) { return .refused(block) }
        switch ScreenGuideActPolicy.verdict(for: step.operation, on: facts, targetPID: pid) {
        case .allow: break
        case let .handOver(reason): return .handOver(reason)
        case let .block(block): return .refused(block)
        }
        guard !isOver(run) else { return .skipped }
        var timings = ScreenGuideTimings()
        defer { Logger.screenGuide.notice("Act step timings: \(timings.summary, privacy: .public)") }
        let performTime = screenGuideStopwatch(clock)
        let error = act(step.operation, on: entry.node, facts)
        timings.add(.perform, performTime())
        Logger.screenGuide.notice("Act step: \(step.operation.logName, privacy: .public), AX \(error.rawValue, privacy: .public)")
        guard Self.mayHaveHappened(error) else { return .performed(.failed) }
        let checkTime = screenGuideStopwatch(clock)
        let outcome = await check(
            step.operation, answered: error == .success, entry: entry, before: facts, root: observed.root, walker: walker, run: run
        )
        timings.add(.check, checkTime())
        goesOn = ScreenGuideActBatch.continues(after: step.operation, outcome: outcome, wasAnswered: error == .success)
        return error == .success ? .performed(outcome) : .unanswered(outcome)
    }

    private func act(_ operation: ScreenGuideOperation, on node: Backend.Node, _ facts: ScreenGuideElementFacts) -> AXError {
        switch operation {
        case .press: backend.perform(kAXPressAction, on: node)
        case .choose: backend.perform(facts.canPress ? kAXPressAction : kAXPickAction, on: node)
        case .focus: backend.focus(node)
        case let .replaceText(text): backend.set(kAXValueAttribute, to: text, of: node)
        case let .insertText(text): backend.set(kAXSelectedTextAttribute, to: text, of: node)
        // Named by the control itself; the SDK has no constants for these.
        case .reveal: backend.perform("AXScrollToVisible", on: node)
        case let .page(up): backend.perform(up ? "AXScrollUpByPage" : "AXScrollDownByPage", on: node)
        // The pointer has its own way, and apps never come here.
        case .openApp, .quitApp, .click, .draw: .actionUnsupported
        }
    }

    /// An app that is slow to answer may still have done it, so only clear refusals count as failures.
    private static func mayHaveHappened(_ error: AXError) -> Bool {
        switch error {
        case .actionUnsupported, .attributeUnsupported, .illegalArgument, 
```

### Core Architecture Module: `Modules/Sources/AppFeature/Features/Settings/Evolution/EvolutionEditor/EvolutionEditorReducer+State.swift`
```
//
//  EvolutionEditorReducer+State.swift
//  OnlySwitch
//

import Foundation
import Switches

extension EvolutionEditorReducer.State {
    var isDirty: Bool {
        Self.normalized(makeItem()) != Self.normalized(original)
    }

    var missingRequirements: [EvolutionEditorReducer.Requirement] {
        var missing: [EvolutionEditorReducer.Requirement] = []
        if evolution.name.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
            missing.append(.name)
        }
        for state in commandStates {
            let command = state.command
            if command.commandString.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
                missing.append(.script(command.commandType))
            } else if command.commandType != .status, !isVerified(command) {
                missing.append(.test(command.commandType))
            }
            if command.commandType == .status, needsOnOutput(command) {
                missing.append(.statusOnOutput)
            }
        }
        return missing
    }

    var canSave: Bool {
        !isSaving && (isNew || isDirty) && missingRequirements.isEmpty
    }

    var hasScripts: Bool {
        commandStates.contains { !$0.command.commandString.isEmpty }
    }

    /// The item to persist. Commands that are unchanged from the saved version
    /// count as verified: they passed a test when they were first saved, and
    /// re-testing would toggle the user's system just to rename an Evolution.
    func makeItem() -> EvolutionItem {
        var item = evolution
        for state in commandStates {
            var command = state.command
            let saved = savedCommand(command.commandType)
            if saved == nil, command.commandString.isEmpty, command.trueCondition?.isEmpty ?? true {
                assign(nil, to: command.commandType, in: &item)
                continue
            }
            if command.debugStatus != .failed, isUnchanged(command) {
                command.debugStatus = .success
            }
            assign(command, to: command.commandType, in: &item)
        }
        return item
    }

    func savedCommand(_ type: CommandType) -> EvolutionCommand? {
        guard original.controlType == evolution.controlType else { return nil }
        switch type {
        case .on: return original.onCommand
        case .off: return original.offCommand
        case .status: return original.statusCommand
        case .single: return original.singleCommand
        }
    }

    func isUnchanged(_ command: EvolutionCommand) -> Bool {
        guard !isNew, let saved = savedCommand(command.commandType) else { return false }
        return saved.commandString == command.commandString && saved.executeType == command.executeType
    }

    func isVerified(_ command: EvolutionCommand) -> Bool {
        command.debugStatus == .success || (command.debugStatus != .failed && isUnchanged(command))
    }

    private func needsOnOutput(_ command: EvolutionCommand) -> Bool {
        let condition = command.trueCondition ?? ""
        guard condition.isEmpty else { return false }
        // A legacy switch may deliberately treat empty output as "on".
        return !(savedCommand(.status)?.trueCondition == "" && isUnchanged(command))
    }

    private func assign(_ command: EvolutionCommand?, to type: CommandType, in item: inout EvolutionItem) {
        switch type {
        case .on: item.onCommand = command
        case .off: item.offCommand = command
        case .status: item.statusCommand = command
        case .single: item.singleCommand = command
        }
    }

    private static func normalized(_ item: EvolutionItem) -> EvolutionItem {
        var item = item
        for keyPath in [\EvolutionItem.onCommand, \.offCommand, \.statusCommand, \.singleCommand] {
            item[keyPath: keyPath]?.debugStatus = .unknow
        }
        return item
    }
}

```

### Core Architecture Module: `Modules/Sources/AppFeature/Features/Settings/Evolution/EvolutionEmptyStateView.swift`
```
//
//  EvolutionEmptyStateView.swift
//  OnlySwitch
//

import ComposableArchitecture
import SwiftUI

/// Shown when there are no Evolutions: three ways to get the first one.
struct EvolutionEmptyStateView: View {
    let store: StoreOf<EvolutionReducer>

    var body: some View {
        ContentUnavailableView {
            Label("No Evolutions yet".localized(), systemImage: "wand.and.rays")
        } description: {
            Text("Build your own switches and buttons with Shell or AppleScript.".localized())
        } actions: {
            // Side by side when the labels fit; otherwise stacked so no title gets truncated.
            ViewThatFits(in: .horizontal) {
                HStack { buttons }
                VStack { buttons }
            }
        }
    }

    @ViewBuilder
    private var buttons: some View {
        Button("New Evolution".localized(), systemImage: "plus") {
            store.send(.newTapped)
        }
        .evolutionProminentButtonStyle()
        .fixedSize()
        Button("Browse Gallery".localized(), systemImage: "square.grid.2x2") {
            store.send(.tabChanged(.gallery))
        }
        .fixedSize()
        if store.isOnlyAgentAvailable {
            Button("Create with Only Agent".localized(), systemImage: "sparkles") {
                store.send(.openOnlyAgent)
            }
            .fixedSize()
        }
    }
}

```

### Core Architecture Module: `Modules/Sources/AppFeature/Features/SoundMixer/SystemAudioMixer+CoreAudio.swift`
```
import AppKit
import CoreAudio
import Darwin

@available(macOS 14.4, *)
extension SystemAudioMixer {
    // MARK: - Process ownership

    /// The app a given audio process belongs to: the process itself when it is a normal app, or
    /// the app that spawned it when it is a helper process. `nil` for daemons with no user-facing app.
    static func owningApplication(of pid: pid_t) -> NSRunningApplication? {
        if let app = NSRunningApplication(processIdentifier: pid), app.activationPolicy == .regular {
            return app
        }
        // XPC services are children of launchd, so only the responsible process leads back to the app.
        if let responsible = responsiblePID(of: pid), responsible != pid,
           let app = NSRunningApplication(processIdentifier: responsible), app.activationPolicy == .regular {
            return app
        }
        // Helpers spawned by their app directly (Chrome's renderers) are found by walking up.
        var current = parentPID(of: pid)
        var hops = 0
        while let candidate = current, candidate > 1, hops < 4 {
            if let app = NSRunningApplication(processIdentifier: candidate), app.activationPolicy == .regular {
                return app
            }
            current = parentPID(of: candidate)
            hops += 1
        }
        return nil
    }

    static func parentPID(of pid: pid_t) -> pid_t? {
        var info = kinfo_proc()
        var size = MemoryLayout<kinfo_proc>.stride
        var mib: [Int32] = [CTL_KERN, KERN_PROC, KERN_PROC_PID, pid]
        guard sysctl(&mib, 4, &info, &size, nil, 0) == 0, size > 0 else { return nil }
        let ppid = info.kp_eproc.e_ppid
        return ppid > 0 ? ppid : nil
    }

    /// `responsibility_get_pid_responsible_for_pid` is SPI, so it is looked up at runtime; if it
    /// ever disappears the parent-chain walk above still covers the common cases.
    private static let responsibleForPID: (@convention(c) (pid_t) -> pid_t)? = {
        guard let symbol = dlsym(UnsafeMutableRawPointer(bitPattern: -2), // RTLD_DEFAULT
                                 "responsibility_get_pid_responsible_for_pid") else { return nil }
        return unsafeBitCast(symbol, to: (@convention(c) (pid_t) -> pid_t).self)
    }()

    private static func responsiblePID(of pid: pid_t) -> pid_t? {
        guard let resolve = responsibleForPID else { return nil }
        let responsible = resolve(pid)
        return responsible > 0 ? responsible : nil
    }

    // MARK: - Core Audio helpers

    static func processObjectIDs() -> [AudioObjectID] {
        var address = AudioObjectPropertyAddress(
            mSelector: kAudioHardwarePropertyProcessObjectList,
            mScope: kAudioObjectPropertyScopeGlobal,
            mElement: kAudioObjectPropertyElementMain)
        var dataSize: UInt32 = 0
        let system = AudioObjectID(kAudioObjectSystemObject)
        guard AudioObjectGetPropertyDataSize(system, &address, 0, nil, &dataSize) == noErr else { return [] }
        let count = Int(dataSize) / MemoryLayout<AudioObjectID>.size
        guard count > 0 else { return [] }
        var ids = [AudioObjectID](repeating: 0, count: count)
        guard AudioObjectGetPropertyData(system, &address, 0, nil, &dataSize, &ids) == noErr else { return [] }
        return ids
    }

    static func pidProperty(of object: AudioObjectID) -> pid_t? {
        var address = AudioObjectPropertyAddress(
            mSelector: kAudioProcessPropertyPID,
            mScope: kAudioObjectPropertyScopeGlobal,
            mElement: kAudioObjectPropertyElementMain)
        var dataSize = UInt32(MemoryLayout<pid_t>.size)
        var pid: pid_t = -1
        guard AudioObjectGetPropertyData(object, &address, 0, nil, &dataSize, &pid) == noErr, pid > 0 else { return nil }
        return pid
    }

    static func boolProperty(_ selector: AudioObjectPropertySelector, of object: AudioObjectID) -> Bool {
        var address = AudioObjectPropertyAddress(
            mSelector: selector,
            mScope: kAudioObjectPropertyScopeGlobal,
            mElement: kAudioObjectPropertyElementMain)
        var dataSize = UInt32(MemoryLayout<UInt32>.size)
        var value: UInt32 = 0
        guard AudioObjectGetPropertyData(object, &address, 0, nil, &dataSize, &value) == noErr else { return false }
        return value != 0
    }

    nonisolated static func stringProperty(_ selector: AudioObjectPropertySelector,
                                                   of object: AudioObjectID) -> String? {
        var address = AudioObjectPropertyAddress(
            mSelector: selector,
            mScope: kAudioObjectPropertyScopeGlobal,
            mElement: kAudioObjectPropertyElementMain)
        var dataSize = UInt32(MemoryLayout<CFString?>.size)
        var value: CFString?
        let status = withUnsafeMutablePointer(to: &value) {
            AudioObjectGetPropertyData(object, &address, 0, nil, &dataSize, $0)
        }
        guard status == noErr, let value else { return nil }
        let string = value as String
        return string.isEmpty ? nil : string
    }

    /// The tap's stream format. Used to confirm the samples really are Float32 before scaling them.
    nonisolated static func tapFormat(of tapID: AudioObjectID) -> AudioStreamBasicDescription? {
        var address = AudioObjectPropertyAddress(
            mSelector: kAudioTapPropertyFormat,
            mScope: kAudioObjectPropertyScopeGlobal,
            mElement: kAudioObjectPropertyElementMain)
        var format = AudioStreamBasicDescription()
        var dataSize = UInt32(MemoryLayout<AudioStreamBasicDescription>.size)
        guard AudioObjectGetPropertyData(tapID, &address, 0, nil, &dataSize, &format) == noErr else { return nil }
        return format
    }

    private nonisolated static func defaultOutputDevice() -> AudioObjectID? {
        var address = AudioObjectPropertyAddress(
            mSelector: kAudioHardwarePropertyDefaultOutputDevice,
            mScope: kAudioObjectPropertyScopeGlobal,
            mElement: kAudioObjectPropertyElementMain)
        var dataSize = UInt32(MemoryLayout<AudioObjectID>.size)
        var device = AudioObjectID(kAudioObjectUnknown)
        guard AudioObjectGetPropertyData(AudioObjectID(kAudioObjectSystemObject), &address, 0, nil,
                                         &dataSize, &device) == noErr,
              device != kAudioObjectUnknown else { return nil }
        return device
    }
}

```

### Core Architecture Module: `Modules/Sources/AppFeature/Player/OwnPlayback/OwnPlaybackState.swift`
```
import Foundation

enum OwnPlaybackOwner: Equatable, Sendable {
    case radio(stationID: UUID)
    case noise(trackID: String)
}

struct OwnPlaybackRequest: Equatable, Sendable {
    var owner: OwnPlaybackOwner
    var url: URL
    var title: String
}

enum OwnPlaybackPhase: Equatable, Sendable {
    case idle, connecting, buffering, playing, reconnecting(attempt: Int), failed
}

struct OwnPlaybackSnapshot: Equatable, Sendable {
    var owner: OwnPlaybackOwner?
    var title: String
    var phase: OwnPlaybackPhase
    var trackInfo: String
    var analysisAvailable: Bool
    /// Desired playing (includes buffering/reconnecting).
    var isActive: Bool { phase != .idle && phase != .failed }
    static let idle = Self(owner: nil, title: "", phase: .idle, trackInfo: "", analysisAvailable: false)
}

/// Equatable projection of `PlaybackHelperEvent` (the spectrum is excluded; it bypasses the state machine).
struct PlaybackHelperEventSummary: Equatable, Sendable {
    var playbackID: UUID?
    var isReady: Bool?
    var phase: PlaybackHelperEvent.Phase?
    var trackInfo: String?
    var analysisAvailable: Bool?
    var isBuffering: Bool?
    var hasFailed: Bool?

    init(playbackID: UUID? = nil, isReady: Bool? = nil, phase: PlaybackHelperEvent.Phase? = nil,
         trackInfo: String? = nil, analysisAvailable: Bool? = nil, isBuffering: Bool? = nil, hasFailed: Bool? = nil) {
        self.playbackID = playbackID
        self.isReady = isReady
        self.phase = phase
        self.trackInfo = trackInfo
        self.analysisAvailable = analysisAvailable
        self.isBuffering = isBuffering
        self.hasFailed = hasFailed
    }

    /// False for spectrum-only events, which never change the state machine.
    var carriesState: Bool {
        phase != nil || trackInfo != nil || analysisAvailable != nil || isBuffering != nil || hasFailed != nil
    }

    init(_ event: PlaybackHelperEvent) {
        self.init(playbackID: event.playbackID, isReady: event.isReady, phase: event.phase,
                  trackInfo: event.trackInfo, analysisAvailable: event.analysisAvailable,
                  isBuffering: event.isBuffering, hasFailed: event.hasFailed)
    }
}

enum OwnPlaybackInput: Equatable, Sendable {
    case play(OwnPlaybackRequest), pause, stop
    case helperEvent(PlaybackHelperEventSummary)
    case helperTerminated
    case reconnectTimerFired(playbackID: UUID)
    case systemDidWake
    case stableTick(now: ContinuousClock.Instant)
}

enum OwnPlaybackEffect: Equatable, Sendable {
    case startHelperIfNeeded
    case send(PlaybackHelperCommand.Action, url: URL?, isNoise: Bool, playbackID: UUID?)
    case scheduleReconnect(after: Duration, playbackID: UUID)
    case cancelReconnect
    /// Tells the previous owner's controller it stopped.
    case ownerReplaced(OwnPlaybackOwner)
    /// Posts `.ownPlaybackStateChanged`.
    case notifyMixer
    /// One delayed re-post, 1 s after audio starts.
    case notifyMixerAfterAudioStarts
}

/// Pure playback state machine: owner exclusivity, phases, stale-event filtering and the reconnect and
/// helper-restart decisions. It performs no I/O; the controller executes the returned effects.
struct OwnPlaybackState: Equatable, Sendable {
    /// A radio that is still "wanted" and was woken from sleep reconnects after this delay.
    static let wakeReconnectDelay: Duration = .seconds(2)

    private(set) var snapshot: OwnPlaybackSnapshot = .idle
    private(set) var request: OwnPlaybackRequest?
    private(set) var playbackID: UUID?
    private var playingSince: ContinuousClock.Instant?
    /// True while a scheduled reconnect timer is outstanding; duplicate failure events are ignored then.
    private var reconnectPending = false
    var policy = StreamReconnectPolicy()
    /// Injected for tests; excluded from `==`.
    var makeID: @Sendable () -> UUID

    init(makeID: @escaping @Sendable () -> UUID = UUID.init) {
        self.makeID = makeID
    }

    mutating func reduce(_ input: OwnPlaybackInput, now: ContinuousClock.Instant) -> [OwnPlaybackEffect] {
        switch input {
        case let .play(request): start(request)
        case .pause: end(action: .pause)
        case .stop: end(action: .stop)
        case let .helperEvent(summary): apply(summary, now: now)
        case .helperTerminated: restartHelper(now: now)
        case let .reconnectTimerFired(id): reconnect(timerID: id)
        case .systemDidWake: scheduleWakeReconnect()
        case let .stableTick(tickNow): markStable(now: tickNow)
        }
    }

    // MARK: - Commands

    private mutating func start(_ newRequest: OwnPlaybackRequest) -> [OwnPlaybackEffect] {
        var effects: [OwnPlaybackEffect] = []
        if let previous = snapshot.owner, previous != newRequest.owner {
            effects.append(.ownerReplaced(previous))
        }
        if case .reconnecting = snapshot.phase { effects.append(.cancelReconnect) }
        policy.reset()
        reconnectPending = false
        request = newRequest
        snapshot = OwnPlaybackSnapshot(owner: newRequest.owner, title: newRequest.title, phase: .connecting,
                                       trackInfo: "", analysisAvailable: false)
        playingSince = nil
        effects.append(.startHelperIfNeeded)
        effects.append(sendPlay(newRequest))
        effects.append(.notifyMixer)
        return effects
    }

    private mutating func end(action: PlaybackHelperCommand.Action) -> [OwnPlaybackEffect] {
        guard snapshot != .idle || request != nil else { return [] }
        policy.reset()
        reconnectPending = false
        request = nil
        playbackID = nil
        playingSince = nil
        snapshot = .idle
        return [.cancelReconnect, .send(action, url: nil, isNoise: false, playbackID: nil), .notifyMixer]
    }

    /// Starts a new helper playback for `request` with a fresh ID (new play, reconnect or helper restart).
    private mutating func sendPlay(_ request: OwnPlaybackRequest) -> OwnPlaybackEffect {
        let id = makeID()
        playbackID = id
        snapshot.analysisAvailable = false
        return .send(.play, url: request.url, isNoise: isNoise(request), playbackID: id)
    }

    private func isNoise(_ request: OwnPlaybackRequest) -> Bool {
        if case .noise = request.owner { true } else { false }
    }

    private var reconnectsOnFailure: Bool {
        guard let request else { return false }
        return !isNoise(request)
    }

    // MARK: - Helper events

    private mutating func apply(_ event: PlaybackHelperEventSummary, now: ContinuousClock.Instant) -> [OwnPlaybackEffect] {
        guard request != nil, snapshot.phase != .failed,
              event.playbackID == nil || event.playbackID == playbackID else { return [] }
        if let info = event.trackInfo { snapshot.trackInfo = info }
        if let available = event.analysisAvailable { snapshot.analysisAvailable = available }
        if let phase = event.phase { return apply(phase, now: now) }
        if event.hasFailed == true { return apply(.failed, now: now) }
        if let buffering = event.isBuffering { return apply(buffering ? .buffering : .playing, now: now) }
        return []
    }

    private mutating func apply(_ phase: PlaybackHelperEvent.Phase, now: ContinuousClock.Instant) -> [OwnPlaybackEffect] {
        switch phase {
        case .connecting:
            if case .reconnecting = snapshot.phase { return [] }
            snapshot.phase = .connecting
            return []
        case .buffering:
            if case .reconnecting = snapshot.phase { return [] }
            snapshot.phase = .buffering
            return []
        case .playing:
            return becamePlaying(now: now)
        case .stalled:
            return reconnectsOnFailure ? beginReconnect() : bufferNoise()
        case .ended:
            return reconnectsOnFailure ? beginReconnect() : []
        case .failed:
            return reconnectsOnFailure ? beginReconnect() : failNoise()
        }
    }

    private mutating func becamePlaying(now: ContinuousClock.Instant) -> [OwnPlaybackEffect] {
        guard snapshot.phase != .playing else { return [] }
        var effects: [OwnPlaybackEffect] = []
        if case .reconnecting = snapshot.phase { effects.append(.cancelReconnect) }
        snapshot.phase = .playing
        reconnectPending = false
        playingSince = now
        effects.append(.notifyMixer)
        effects.append(.notifyMixerAfterAudioStarts)
        return effects
    }

    private mutating func bufferNoise() -> [OwnPlaybackEffect] {
        snapshot.phase = .buffering
        return []
    }

    private mutating func failNoise() -> [OwnPlaybackEffect] {
        finishFailed()
        return [.cancelReconnect, .notifyMixer]
    }

    private mutating func finishFailed() {
        snapshot.phase = .failed
        reconnectPending = false
        request = nil
        playbackID = nil
        playingSince = nil
    }

    // MARK: - Reconnect

    private mutating func beginReconnect() -> [OwnPlaybackEffect] {
        guard let id = playbackID, !reconnectPending else { return [] }
        guard let delay = policy.nextDelay() else {
            finishFailed()
            return [.cancelReconnect, .send(.stop, url: nil, isNoise: false, playbackID: nil), .notifyMixer]
        }
        snapshot.phase = .reconnecting(attempt: policy.attempt)
        reconnectPending = true
        playingSince = nil
        return [.scheduleReconnect(after: delay, playbackID: id)]
    }

    private mutating func reconnect(timerID: UUID) -> [OwnPlaybackEffect] {
        guard let request, timerID == playbackID, case .reconnecting = snapshot.phase else { return [] }
        reconnectPending = false
        return [.startHelperIfNeeded, sendPlay(request)]
    }

    private mutating func scheduleWakeReconnect() -> [OwnPlaybackEffect] {
        guard reconnectsOnFailure, snapshot.isActive, let id = playbackID else { return [] }
        snapshot.phase = .r
```

### Core Architecture Module: `Modules/Sources/AppFeature/Player/OwnPlayback/PlaybackHelperEngine+Stream.swift`
```
import AudioVisualizer
import AVFoundation
import Extensions
import Foundation
import os

extension PlaybackHelperEngine {
    func startStream(url: URL) {
        let generation = streamGeneration
        emit(.init(phase: .connecting, isBuffering: true))
        streamTask = Task { [weak self] in
            await self?.runStream(url: url, generation: generation)
        }
    }

    private func runStream(url: URL, generation: Int) async {
        let asset = AVURLAsset(url: url)
        let item = AVPlayerItem(asset: asset)
        item.audioTimePitchAlgorithm = .spectral
        item.allowedAudioSpatializationFormats = .monoStereoAndMultichannel
        let metadata = AVPlayerItemMetadataOutput(identifiers: nil)
        metadata.setDelegate(self, queue: .main)
        item.add(metadata)

        var supportsMixedOutput = false
        if #available(macOS 27, *) { supportsMixedOutput = true }
        var audioTrack: AVAssetTrack?
        var trackLoadTimedOut = false
        if !supportsMixedOutput {
            let loaded = await Self.loadFirstAudioTrack(of: asset, timeout: .seconds(3))
            audioTrack = loaded.track?.value
            trackLoadTimedOut = loaded.timedOut
        }
        guard !Task.isCancelled, generation == streamGeneration, desiredPlaybackActive else { return }

        let plan = SpectrumTapPlan.decide(audioTrackCount: audioTrack == nil ? 0 : 1,
                                         timedOut: trackLoadTimedOut, supportsMixedOutput: supportsMixedOutput)
        var analysisAvailable = false
        if plan != .unavailable {
            let tap = PlaybackSpectrumTap { [weak self] frame in
                DispatchQueue.main.async {
                    MainActor.assumeIsolated { self?.emitSpectrum(frame, generation: generation) }
                }
            }
            let mix = plan == .mixedOutput ? tap.makeMixedAudioMix() : audioTrack.flatMap { tap.makeAudioMix(for: $0) }
            if let mix {
                item.audioMix = mix
                spectrumTap = tap
                tap.setEnabled(analysisDemand)
                analysisAvailable = true
            } else {
                tap.invalidate()
            }
        }
        emit(.init(analysisAvailable: analysisAvailable))

        observe(item, generation: generation)
        player.volume = volume
        player.replaceCurrentItem(with: item)
        player.play()
    }

    private func emitSpectrum(_ frame: SpectrumFrame, generation: Int) {
        guard generation == streamGeneration, desiredPlaybackActive else { return }
        emit(.init(spectrum: frame))
    }

    // MARK: - Observation

    private func observe(_ item: AVPlayerItem, generation: Int) {
        streamObservations.append(item.observe(\.status, options: [.new]) { [weak self] _, _ in
            DispatchQueue.main.async { [weak self] in
                MainActor.assumeIsolated { self?.itemStatusChanged(generation: generation) }
            }
        })
        streamObservations.append(player.observe(\.timeControlStatus, options: [.new]) { [weak self] _, _ in
            DispatchQueue.main.async { [weak self] in
                MainActor.assumeIsolated { self?.timeControlChanged(generation: generation) }
            }
        })
        let center = NotificationCenter.default
        let events: [(Notification.Name, PlaybackHelperEvent.Phase)] = [
            (AVPlayerItem.playbackStalledNotification, .stalled),
            (AVPlayerItem.didPlayToEndTimeNotification, .ended),
            (AVPlayerItem.failedToPlayToEndTimeNotification, .failed)
        ]
        for (name, phase) in events {
            streamNotifications.append(center.addObserver(forName: name, object: item, queue: .main) { [weak self] _ in
                MainActor.assumeIsolated { self?.report(phase, generation: generation) }
            })
        }
    }

    private func itemStatusChanged(generation: Int) {
        guard generation == streamGeneration, desiredPlaybackActive,
              let item = player.currentItem, item.status == .failed else { return }
        if let error = item.error {
            Logger.player.error("helper stream failed: \(error.localizedDescription)")
        }
        report(.failed, generation: generation)
    }

    private func timeControlChanged(generation: Int) {
        guard generation == streamGeneration, desiredPlaybackActive else { return }
        switch player.timeControlStatus {
        case .waitingToPlayAtSpecifiedRate: report(.buffering, generation: generation)
        case .playing: report(.playing, generation: generation)
        default: break
        }
    }

    /// Emits the v2 phase together with the v1 fields so an older host still follows along.
    private func report(_ phase: PlaybackHelperEvent.Phase, generation: Int) {
        guard generation == streamGeneration, desiredPlaybackActive else { return }
        var event = PlaybackHelperEvent(phase: phase)
        switch phase {
        case .connecting, .buffering, .stalled: event.isBuffering = true
        case .playing, .ended: event.isBuffering = false
        case .failed:
            event.isBuffering = false
            event.hasFailed = true
        }
        if phase == .failed, let error = player.currentItem?.error as NSError? {
            event.failureReason = "\(error.domain) \(error.code)"
        }
        emit(event)
    }

    func teardownStream() {
        streamObservations.removeAll()
        for token in streamNotifications { NotificationCenter.default.removeObserver(token) }
        streamNotifications.removeAll()
        spectrumTap?.invalidate()
        spectrumTap = nil
        lastTrackInfo = nil
        player.pause()
        player.replaceCurrentItem(with: nil)
    }

    // MARK: - Metadata

    func metadataOutput(_ output: AVPlayerItemMetadataOutput,
                        didOutputTimedMetadataGroups groups: [AVTimedMetadataGroup],
                        from track: AVPlayerItemTrack?) {
        guard player.currentItem?.outputs.contains(where: { $0 === output }) == true else { return }
        let entries = groups.map { group in
            group.items.map { item in
                StreamMetadataNormalizer.Entry(identifier: item.identifier?.rawValue ?? "", value: item.value(forKeyPath: "value") as? String)
            }
        }
        guard let title = StreamMetadataNormalizer.title(from: entries), title != lastTrackInfo else { return }
        lastTrackInfo = title
        emit(.init(trackInfo: title))
    }

    // MARK: - Track loading

    /// `AVAssetTrack` crosses isolation once, immediately consumed by the engine on the main actor.
    struct LoadedTrack: @unchecked Sendable { let value: AVAssetTrack }

    /// Races `loadTracks` against `timeout`. A task group is deliberately not used: `loadTracks` is not
    /// cancellation-aware, and a group would wait for it on scope exit, defeating the timeout.
    nonisolated static func loadFirstAudioTrack(of asset: AVURLAsset, timeout: Duration)
        async -> (track: LoadedTrack?, timedOut: Bool) {
        await withCheckedContinuation { continuation in
            let pending = OSAllocatedUnfairLock<CheckedContinuation<(track: LoadedTrack?, timedOut: Bool), Never>?>(
                initialState: continuation)
            let finish: @Sendable ((track: LoadedTrack?, timedOut: Bool)) -> Void = { result in
                pending.withLock { state -> CheckedContinuation<(track: LoadedTrack?, timedOut: Bool), Never>? in
                    defer { state = nil }
                    return state
                }?.resume(returning: result)
            }
            let loader = Task {
                let tracks = (try? await asset.loadTracks(withMediaType: .audio)) ?? []
                finish((tracks.first.map(LoadedTrack.init), false))
            }
            Task {
                try? await Task.sleep(for: timeout)
                if !Task.isCancelled { finish((nil, true)) }
                loader.cancel()
            }
        }
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #37** (2022-11-24): **Radio station not working**
  *Symptoms*: Now that I finally got my media keys to work with onlyswitch radio, it seems that my favorite radio is not compatible with onlyswitch (did not occur to me to test before) :))  This is the link: http://live.radiocafe.ro:8048/live.aac  The song title is recognized, but there is no sound. Can you please advise?  Thank you very much for your support!
  **Post-Mortem & Fix Analysis**:
  > I think it's my bug. acc stream should be played automatically switch to player without sound wave effect. There's a workaround, you can turn off the sound wave effect in onlyswitch's radio setting.
  > Perfect, you are corect! Thank you! Feel free to close the issue if you don't want to tackle it (now or anytime).

- **Issue #13** (2022-01-15): **Crashes when clicking 'check for updates' button**
  *Symptoms*: On 1.8.1 (and earlier editions as well), when clicking on 'Check for updates', the app crashes.  MacOS 12.1 / M1 Mac mini  ``` ------------------------------------- Translated Report (Full Report Below) -------------------------------------  Process:               OnlySwitch [9339] Path:                  /Applications/Only Switch.app/Contents/MacOS/OnlySwitch Identifier:            jacklandrin.OnlySwitch Version:               1.8.1 (30) Code Type:             ARM-64 (Native) Parent Process:        launchd [1] User ID:               501  Date/Time:             2022-01-09 14:54:13.6347 +0000 OS Version:            macOS 12.1 (21C52) Report Version:        12 Anonymous UUID:        6FD2585F-D562-E91A-3BB0-A9A5FE7B2407  Sleep/Wake UUID:       AADB071A-B6D0-49FB-BDC2-467129154A67  Time Awake Since Boot: 92000 seconds Time Since Wake:       6535 seconds  System Integrity Protection: enabled  Crashed Thread:        0  Dispatch queue: com.apple.main-thread  Exception Type:        EXC_BREAKPOINT (SIGTRAP) Exception Codes:       0x0000000000000001, 0x00000001e6d2b7ac Exception Note:        EXC_CORPSE_NOTIFY  Termination Reason:    Namespace SIGNAL, Code 5 Trace/BPT trap: 5 Terminating Process:   exc handler [9339]  Thread 0 Crashed::  Dispatch queue: com.apple.main-thread 0   SwiftUI                       	       0x1e6d2b7ac validateDimension #1 (min:ideal:max:) in NSView.intrinsicLayoutTraits() + 216 1   SwiftUI                       	       0x
  **Post-Mortem & Fix Analysis**:
  > Same here with M1 Mac mini but on MacOS 12.2 Beta.  ------------------------------------- Translated Report (Full Report Below) -------------------------------------  Process:               OnlySwitch [26205] Path:                  /Applications/Only Switch.app/Contents/MacOS/OnlySwitch Identifier:            jacklandrin.OnlySwitch Version:               2.0 (35) Code Type:             ARM-64 (Native) Parent Process:        launchd [1] User ID:               501  Date/Time:             2022-01-13 18:05:31.4275 -0500 OS Version:            macOS 12.2 (21D5039d) Report Version:        12 Anonymous UUID:        EC51302F-8BF8-5E71-231C-762A4AD64A1B   Time Awake Since Boot: 180000 seconds  System Integrity Protection: enabled  Crashed Thread:        0  Dispatch queue: com.apple.main-thread  Exception Type:        EXC_BREAKPOINT (SIGTRAP) Exception Codes:       0x0000000000000001, 0x00000001cc1d4798 Exception Note:        EXC_CORPSE_NOTIFY  Termination Reason:  
  > Same issue and solution. https://github.com/sindresorhus/Gifski/commit/ac180e4e76acaa9b230bbb401b8bb364c2f2f424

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

### Incident Patch 1: `92282dcc` (2026-12-24)
**Commit Message**: fix: keep the sound mixer from hanging the app when an audio device disappears

CoreAudio waits for the listeners of a disappearing device while holding a lock that AVFoundation, once a microphone was used, needs on the main thread. The mixer's listeners ran on the main queue. They now run on CoreAudio's own thread and are really removed when no longer needed.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `ARCHITECTURE.md` (modified, +1/-1)
```diff
@@ -341,7 +341,7 @@ OnlySwitch's radio and background-noise source uses the stable `onlyswitch.own-p
 
 `CSoundMixerEQ.OSEQCreateRouted` validates and copies immutable, nonoverlapping endpoint ranges (sixteen outputs, up to sixty-four channels each, total at most 1024). Rendering advances the stereo EQ/gain once per source frame, then fans the result to every selected range. Mono destinations receive the stereo average, wider destinations receive L/R on their first two channels, and unused channels/trailing data are zeroed. The callback performs no allocation or device queries.
 
-Device-list/default-device and physical format/rate/alive listeners continue while panels are closed. Snapshots include actual output stream formats and buffer channel layouts; identical HAL notifications, including private aggregate creation/removal, do not trigger reconstruction or retry loops. Configurations reconcile only against live endpoints, and source ownership is revalidated before reconnecting stale process handles. Source exit and Mixer disable release chains; persisted routing intent is restored by the feature when a source/device returns. Core Audio clock synchronization, transport latency, and perceived alignment across physical devices require live hardware verification beyond deterministic renderer tests.
+Device-list/default-device and physical format/rate/alive listeners continue while panels are closed. Snapshots include actual output stream formats and buffer channel layouts; identical HAL notifications, including private aggregate creation/removal, do not trigger reconstruction or retry loops. Configurations reconcile only against live endpoints, and source ownership is revalidated before reconnecting stale process handles. Source exit and Mixer disable release chains; persisted routing intent is restored by the feature when a source/device returns. Core Audio clock synchronization, transport latency, and perceived alignment across physical devices require live hardware verification beyond deterministic renderer tests. Every property listener goes through `AudioPropertyListener`, which never uses the main queue: CoreAudio waits for the listeners of a disappearing device while holding a lock that AVFoundation needs on the main thread, so a main-queue listener can hang the app.
 
 ## Display Volume over DDC
 
```

**File**: `Modules/Sources/AppFeature/Features/SoundMixer/AudioPropertyListener.swift` (added, +50/-0)
```diff
@@ -0,0 +1,50 @@
+import CoreAudio
+import os
+
+/// Observes properties of one audio object until it is released.
+///
+/// Never on the main queue: when a device disappears, CoreAudio waits for its listeners while it holds a lock.
+/// AVFoundation, once it has used a microphone, takes the same lock on the main thread at that moment, and the app would
+/// hang forever. So `onChange` runs on CoreAudio's own thread and must return at once.
+///
+/// Not `AudioObjectAddPropertyListenerBlock`: Swift makes a new block for each call, so removing one never finds it.
+final class AudioPropertyListener: Sendable {
+    private struct Registry {
+        var last = 0
+        var handlers: [Int: @Sendable () -> Void] = [:]
+    }
+
+    /// CoreAudio gets a number instead of a reference, so a call that is still under way after the removal finds nothing.
+    private static let registry = OSAllocatedUnfairLock(initialState: Registry())
+    private static let callback: AudioObjectPropertyListenerProc = { _, _, _, number in
+        let number = Int(bitPattern: number)
+        let onChange = registry.withLock { $0.handlers[number] }
+        onChange?()
+        return noErr
+    }
+
+    private let object: AudioObjectID
+    private let addresses: [AudioObjectPropertyAddress]
+    private let number: Int
+
+    init(_ object: AudioObjectID, _ addresses: [AudioObjectPropertyAddress], onChange: @escaping @Sendable () -> Void) {
+        self.object = object
+        self.addresses = addresses
+        number = Self.registry.withLock { registry in
+            registry.last += 1
+            registry.handlers[registry.last] = onChange
+            return registry.last
+        }
+        for var address in addresses {
+            AudioObjectAddPropertyListener(object, &address, Self.callback, UnsafeMutableRawPointer(bitPattern: number))
+        }
+    }
+
+    deinit {
+        let number = number
+        Self.registry.withLock { _ = $0.handlers.removeValue(forKey: number) }
+        for var address in addresses {
+            AudioObjectRemovePropertyListener(object, &address, Self.callback, UnsafeMutableRawPointer(bitPattern: number))
+        }
+    }
+}
```

**File**: `Modules/Sources/AppFeature/Features/SoundMixer/SystemAudioMixer.swift` (modified, +11/-36)
```diff
@@ -87,54 +87,36 @@ final class SystemAudioMixer {
     // AudioDeviceStop; its atomic retirement gate must remain readable even then.
     nonisolated(unsafe) static var retiredStates: [OpaquePointer] = []
     nonisolated static let retiredStatesLock = NSLock()
-    nonisolated(unsafe) private var outputListener: AudioObjectPropertyListenerBlock?
-    nonisolated(unsafe) private var deviceListeners: [AudioObjectID: AudioObjectPropertyListenerBlock] = [:]
+    private var outputListener: AudioPropertyListener?
+    private var deviceListeners: [AudioObjectID: AudioPropertyListener] = [:]
     private var endpointSnapshot: [SoundMixerService.OutputEndpoint] = []
     var onOutputDevicesChanged: (@MainActor () -> Void)?
 
     init() {
         endpointSnapshot = SoundMixerService().outputEndpoints()
-        let listener: AudioObjectPropertyListenerBlock = { [weak self] _, _ in
-            Task { @MainActor [weak self] in self?.handleDeviceChange() }
+        let addresses = [kAudioHardwarePropertyDefaultOutputDevice, kAudioHardwarePropertyDevices].map {
+            AudioObjectPropertyAddress(mSelector: $0, mScope: kAudioObjectPropertyScopeGlobal,
+                                       mElement: kAudioObjectPropertyElementMain)
         }
-        outputListener = listener
-        for selector in [kAudioHardwarePropertyDefaultOutputDevice, kAudioHardwarePropertyDevices] {
-            var address = AudioObjectPropertyAddress(mSelector: selector, mScope: kAudioObjectPropertyScopeGlobal,
-                                                     mElement: kAudioObjectPropertyElementMain)
-            AudioObjectAddPropertyListenerBlock(AudioObjectID(kAudioObjectSystemObject), &address, .main, listener)
+        outputListener = AudioPropertyListener(AudioObjectID(kAudioObjectSystemObject), addresses) { [weak self] in
+            Task { @MainActor [weak self] in self?.handleDeviceChange() }
         }
         updateDeviceListeners()
     }
 
     deinit {
-        if let outputListener {
-            for selector in [kAudioHardwarePropertyDefaultOutputDevice, kAudioHardwarePropertyDevices] {
-                var address = AudioObjectPropertyAddress(mSelector: selector, mScope: kAudioObjectPropertyScopeGlobal,
-                                                         mElement: kAudioObjectPropertyElementMain)
-                AudioObjectRemovePropertyListenerBlock(AudioObjectID(kAudioObjectSystemObject), &address, .main, outputListener)
-            }
-        }
-        for (device, listener) in deviceListeners {
-            Self.removeDeviceListener(listener, from: device)
-        }
         for tap in muteTaps.values { Self.teardown(tap) }
     }
 
     private func updateDeviceListeners() {
         let ids = SoundMixerService().outputObservationDeviceIDs()
-        for id in Array(deviceListeners.keys) where !ids.contains(id) {
-            if let listener = deviceListeners.removeValue(forKey: id) { Self.removeDeviceListener(listener, from: id) }
-        }
+        for id in Array(deviceListeners.keys) where !ids.contains(id) { deviceListeners[id] = nil }
         for id in ids where deviceListeners[id] == nil {
-            let listener: AudioObjectPropertyListenerBlock = { [weak self] _, _ in
+            let addresses = [kAudioDevicePropertyNominalSampleRate, kAudioDevicePropertyDeviceIsAlive,
+                             kAudioDevicePropertyStreamFormat, kAudioDevicePropertyStreamConfiguration].map(Self.deviceListenerAddress)
+            deviceListeners[id] = AudioPropertyListener(id, addresses) { [weak self] in
                 Task { @MainActor [weak self] in self?.handleDeviceChange() }
             }
-            deviceListeners[id] = listener
-            for selector in [kAudioDevicePropertyNominalSampleRate, kAudioDevicePropertyDeviceIsAlive,
-                             kAudioDevicePropertyStreamFormat, kAudioDevicePropertyStreamConfiguration] {
-                var address = Self.deviceListenerAddress(selector)
-                AudioObjectAddPropertyListenerBlock(id, &address, .main, listener)
-            }
         }
     }
     private nonisolated static func deviceListenerAddress(_ selector: AudioObjectPropertySelector) -> AudioObjectPropertyAddress {
@@ -143,13 +125,6 @@ final class SystemAudioMixer {
                 ? kAudioDevicePropertyScopeOutput : kAudioObjectPropertyScopeGlobal,
             mElement: kAudioObjectPropertyElementMain)
     }
-    private nonisolated static func removeDeviceListener(_ listener: @escaping AudioObjectPropertyListenerBlock, from device: AudioObjectID) {
-        for selector in [kAudioDevicePropertyNominalSampleRate, kAudioDevicePropertyDeviceIsAlive,
-                         kAudioDevicePropertyStreamFormat, kAudioDevicePropertyStreamConfiguration] {
-            var address = deviceListenerAddress(selector)
-            AudioObjectRemovePropertyListenerBlock(device, &address, .main, listener)
-        }
-    }
     private func handleDeviceCha
```

**File**: `Modules/Tests/AppFeatureTests/AudioPropertyListenerTests.swift` (added, +47/-0)
```diff
@@ -0,0 +1,47 @@
+import CoreAudio
+import Dispatch
+import Foundation
+import Testing
+@testable import AppFeature
+
+struct AudioPropertyListenerTests {
+    private static let isAlive = AudioObjectPropertyAddress(
+        mSelector: kAudioDevicePropertyDeviceIsAlive, mScope: kAudioObjectPropertyScopeGlobal, mElement: kAudioObjectPropertyElementMain
+    )
+
+    /// Private and empty; only this test sees it.
+    private static func makeDevice() throws -> AudioObjectID {
+        var device = AudioObjectID(kAudioObjectUnknown)
+        let description: [String: Any] = [
+            kAudioAggregateDeviceNameKey: "OnlySwitch Test", kAudioAggregateDeviceUIDKey: "onlyswitch.test.\(UUID().uuidString)",
+            kAudioAggregateDeviceIsPrivateKey: 1,
+        ]
+        try #require(AudioHardwareCreateAggregateDevice(description as CFDictionary, &device) == noErr)
+        return device
+    }
+
+    /// CoreAudio waits for the listeners of a device that disappears. Needing the main thread there hangs the app.
+    @MainActor @Test func aDisappearingDeviceIsReportedWhileTheMainThreadIsBusy() throws {
+        let device = try Self.makeDevice()
+        let reported = DispatchSemaphore(value: 0)
+        let listener = AudioPropertyListener(device, [Self.isAlive]) { reported.signal() }
+        DispatchQueue.global().async { AudioHardwareDestroyAggregateDevice(device) }
+        // Blocks the main thread on purpose.
+        #expect(reported.wait(timeout: .now() + 5) == .success)
+        withExtendedLifetime(listener) {}
+    }
+
+    @Test func aReleasedListenerHearsNothing() throws {
+        let device = try Self.makeDevice()
+        let released = DispatchSemaphore(value: 0)
+        let kept = DispatchSemaphore(value: 0)
+        var listener: AudioPropertyListener? = AudioPropertyListener(device, [Self.isAlive]) { released.signal() }
+        let other = AudioPropertyListener(device, [Self.isAlive]) { kept.signal() }
+        withExtendedLifetime(listener) {}
+        listener = nil
+        DispatchQueue.global().async { AudioHardwareDestroyAggregateDevice(device) }
+        #expect(kept.wait(timeout: .now() + 5) == .success)
+        #expect(released.wait(timeout: .now() + 0.5) == .timedOut)
+        withExtendedLifetime(other) {}
+    }
+}
```

---

### Incident Patch 2: `bf749d42` (2026-12-24)
**Commit Message**: feat: let ordinary Screen Guide steps run without a confirmation

An opt-in setting under Operate Apps by Asking. Such a step is shown for
1.5 seconds first. Browsers, links, steps with a warning and VoiceOver
still ask; hand-overs, blocks and limits are unchanged.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `ARCHITECTURE.md` (modified, +5/-3)
```diff
@@ -97,7 +97,7 @@ Descriptions and skin markup never leave the device except to the model provider
 
 `Modules/Sources/ScreenGuide` owns questions about the screen: the TCA `ScreenGuideFeature` with its children `ScreenGuideActFeature` and `ScreenGuideTeachFeature`, the settings feature, reply parsing, geometry, element matching, client interfaces and the bubble view. It does not depend on `OnlyAgent`; `AppFeature` supplies the live model, ScreenCaptureKit and Accessibility clients, the panels and the shortcut. The feature is hidden below macOS 26, where the model layer is unavailable.
 
-It never runs scripts or creates input events. Unless the user turns on Act and confirms each step, it does not click or type. Model output is used only as plain text, one location, proposed switch changes and, in a run or a lesson, one step from a closed list; it never becomes a link or a script. The front window is recorded before any panel appears and is captured alone by default. The whole display is an option and excludes OnlySwitch. A screenshot is sent only after the user consents to the provider and host by name, only for a question or a step of a lesson or run the user started, is never written to disk, and is never logged. Codex requests use a one-request runtime with an in-memory store, because CodexKit's database store writes images to disk. A failed request is never retried without its image.
+It never runs scripts or creates input events. Unless the user turns on Act and starts a run, it does not click or type. Model output is used only as plain text, one location, proposed switch changes and, in a run or a lesson, one step from a closed list; it never becomes a link or a script. The front window is recorded before any panel appears and is captured alone by default. The whole display is an option and excludes OnlySwitch. A screenshot is sent only after the user consents to the provider and host by name, only for a question or a step of a lesson or run the user started, is never written to disk, and is never logged. Codex requests use a one-request runtime with an in-memory store, because CodexKit's database store writes images to disk. A failed request is never retried without its image.
 
 A location comes from a unique Accessibility label match within a bounded walk of the captured window, otherwise from a box the model marks as high confidence. The window frame is read again before highlighting, and the highlight disappears when the window changes, another app or Space comes to the front, or after 20 seconds.
 
@@ -111,9 +111,11 @@ A question can be spoken while the talk shortcut is held. Speech is recognized o
 
 The model may propose changes to a closed allowlist, `ScreenGuideSwitchCatalog`. It receives identifiers and English names, never states. `ScreenGuideActionValidator` drops everything not offered, and the panel shows the app's own localized titles. Nothing changes until the user confirms, no setting skips that, and Return does not confirm. The adapter checks the allowlist again, calls the existing `SwitchProvider`, and reads the state back before reporting success. Adding a switch to the allowlist is a security decision: it must be reversible, lose no data and have a state that can be read. The stored consent carries a version, which must be raised whenever more data is sent.
 
-Act, off by default, lets a question lead to a run in the front app. `ScreenGuideActFeature` repeats: observe, one model request, validate, confirm, check again, act, read back. The goal is the user's question word for word; the model only says that a question asks for an action. A malformed step ends the run. Every step that changes something needs its own confirmation of that exact step, and no setting skips it; only scrolling runs without one, after the user has started the run. The confirmation shows live Accessibility data and the full text to be typed, and the model's reason is labelled as the model's.
+Act, off by default, lets a question lead to a run in the front app. `ScreenGuideActFeature` repeats: observe, one model request, validate, confirm or show, check again, act, read back. The goal is the user's question word for word; the model only says that a question asks for an action. A malformed step ends the run. Every step that changes something needs its own confirmation of that exact step, unless the user has turned on running ordinary steps without asking, described below; scrolling never needs one, after the user has started the run. The confirmation shows live Accessibility data and the full text to be typed, and the model's reason is labelled as the model's.
 
-`ScreenGuideActEngine` is the only code that operates another app. It uses Accessibility actions and attributes only: no synthesized events, clipboard, scripts or coordinates. References to controls stay inside this actor, belong to one observation and allow one attempt. Immediately before acting it reads the control again and compares it with what
```

**File**: `Localization/Localizable.xcstrings` (modified, +790/-40)
```diff
@@ -136972,6 +136972,756 @@
         }
       }
     },
+    "Screen Guide Act Preview" : {
+      "extractionState" : "manual",
+      "localizations" : {
+        "cs" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Za chvíli se provede samo."
+          }
+        },
+        "de" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Läuft gleich von selbst ab."
+          }
+        },
+        "en" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Runs by itself in a moment."
+          }
+        },
+        "es" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Se ejecutará solo en un momento."
+          }
+        },
+        "fil" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Kusang gagawin ito sa ilang sandali."
+          }
+        },
+        "fr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "S’exécute automatiquement dans un instant."
+          }
+        },
+        "hr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Izvršit će se samo za trenutak."
+          }
+        },
+        "it" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Verrà eseguito da solo tra un momento."
+          }
+        },
+        "ja" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "まもなく自動で実行されます。"
+          }
+        },
+        "ko" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "잠시 후 자동으로 실행됩니다."
+          }
+        },
+        "nl" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Wordt zo vanzelf uitgevoerd."
+          }
+        },
+        "pl" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Za chwilę wykona się samo."
+          }
+        },
+        "pt-BR" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Será executado sozinho em instantes."
+          }
+        },
+        "ru" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Сейчас выполнится само."
+          }
+        },
+        "sk" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "O chvíľu sa vykoná samo."
+          }
+        },
+        "so" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Iskeed ayay u dhici doontaa daqiiqad gudaheed."
+          }
+        },
+        "tr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Birazdan kendiliğinden çalışacak."
+          }
+        },
+        "uk" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "За мить виконається саме."
+          }
+        },
+        "zh-Hans" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "片刻后将自动执行。"
+          }
+        },
+        "zh-Hant" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "片刻後會自動執行。"
+          }
+        }
+      }
+    },
+    "Screen Guide Act Unattended" : {
+      "extractionState" : "manual",
+      "localizations" : {
+        "cs" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Provádět běžné kroky bez ptaní"
+          }
+        },
+        "de" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Gewöhnliche Schritte ohne Rückfrage ausführen"
+          }
+        },
+        "en" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Run Ordinary Steps Without Asking"
+          }
+        },
+        "es" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Ejecutar los pasos corrientes sin preguntar"
+          }
+        },
+        "fil" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Gawin ang mga Karaniwang Hakbang nang Walang Tanong"
+          }
+        },
+        "fr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Exécuter les étapes ordinaires sans demander"
+          }
+        },
+        "hr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Izvodi obične korake bez pitanja"
+          }
+        },
+        "it" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Esegui i passi ordinari senza chiedere"
+          }
+        },
+        "ja" : {
+          "stringUnit" : {
+            "state" : "translated",
+          
```

**File**: `Modules/Sources/AppFeature/Features/ScreenGuide/ScreenGuideActEngine.swift` (modified, +2/-1)
```diff
@@ -68,7 +68,8 @@ actor ScreenGuideActEngine<Backend: ScreenGuideAXBackend> {
         )
         return ScreenGuideObservation(
             windowID: root.screenWindow.id, windowFrame: root.screenWindow.frame, windowTitle: walker.title(of: root.window),
-            elements: all.map { ScreenGuideActElement(id: $0.id, facts: $0.facts) }, isPartial: window.isPartial
+            elements: all.map { ScreenGuideActElement(id: $0.id, facts: $0.facts) }, isPartial: window.isPartial,
+            bundleID: surroundings.bundleID
         )
     }
 
```

**File**: `Modules/Sources/AppFeature/Features/ScreenGuide/ScreenGuideCoordinator.swift` (modified, +3/-3)
```diff
@@ -197,9 +197,9 @@ final class ScreenGuideCoordinator {
             switch store.phase {
             case .thinking: post(ScreenGuideStrings.text("Screen Guide Thinking"))
             case let .answered(answer):
-                let suffix = store.act != nil ? "Screen Guide Act Offer Note"
-                    : store.teach != nil ? "Screen Guide Teach Offer" : store.plan != nil ? "Screen Guide Plan Title"
-                    : store.highlight != nil ? "Screen Guide Highlight Announcement" : nil
+                let suffix = store.act.map(ScreenGuideActReport.offerNoteKey)
+                    ?? (store.teach != nil ? "Screen Guide Teach Offer" : store.plan != nil ? "Screen Guide Plan Title"
+                    : store.highlight != nil ? "Screen Guide Highlight Announcement" : nil)
                 post([answer, suffix.map(ScreenGuideStrings.text)].compactMap(\.self).joined(separator: " "))
             case let .incomplete(answer, failure):
                 let reasons = [failure?.messageKey, "Screen Guide Answer Incomplete"].compactMap(\.self).map(ScreenGuideStrings.text)
```

**File**: `Modules/Sources/AppFeature/Features/ScreenGuide/ScreenGuidePreferencesClient+App.swift` (modified, +4/-1)
```diff
@@ -15,6 +15,7 @@ extension ScreenGuidePreferencesClient {
         let switches = UserDefaults.Key.screenGuideSwitchControl
         let locale = UserDefaults.Key.screenGuideSpeechLocale
         let act = UserDefaults.Key.screenGuideAct
+        let unattended = UserDefaults.Key.screenGuideActWithoutConfirming
         // Version 4 of the text also names the conversation and the pictures of a lesson. Agreements to earlier versions
         // do not count.
         let versioned = { @Sendable (id: String) in "v4|\(id)" }
@@ -35,7 +36,9 @@ extension ScreenGuidePreferencesClient {
             speechLocale: { defaults.value.string(forKey: locale) },
             setSpeechLocale: { defaults.value.set($0, forKey: locale) },
             allowsAct: { defaults.value.bool(forKey: act) },
-            setAllowsAct: { defaults.value.set($0, forKey: act) }
+            setAllowsAct: { defaults.value.set($0, forKey: act) },
+            actsWithoutConfirming: { defaults.value.bool(forKey: unattended) },
+            setActsWithoutConfirming: { defaults.value.set($0, forKey: unattended) }
         )
     }
 }
```

**File**: `Modules/Sources/AppFeature/Features/ScreenGuide/ScreenGuideWindows.swift` (modified, +1/-1)
```diff
@@ -21,7 +21,7 @@ enum ScreenGuideWindows {
         }
         return ScreenGuideContext(
             pid: isOwnApp ? 0 : pid, appName: isOwnApp ? "" : app?.localizedName ?? "",
-            windowID: window?.id, displayID: display
+            windowID: window?.id, displayID: display, bundleID: isOwnApp ? nil : app?.bundleIdentifier
         )
     }
 
```

**File**: `Modules/Sources/AppFeature/Features/Settings/ScreenGuide/ScreenGuideSettingsView.swift` (modified, +11/-0)
```diff
@@ -50,6 +50,17 @@ struct ScreenGuideSettingsView: View {
                 }
             } footer: { footer("Screen Guide Act Footer") }
 
+            Section {
+                Toggle(text("Screen Guide Act Unattended"), isOn: Binding(
+                    get: { store.actsWithoutConfirming }, set: { store.send(.unattendedToggled($0)) }
+                ))
+                .disabled(!store.allowsAct)
+                .alert(text("Screen Guide Act Unattended Explain Title"), isPresented: $store.isExplainingUnattended) {
+                    Button(text("Cancel"), role: .cancel) {}
+                    Button(text("Screen Guide Act Turn On")) { store.send(.unattendedConfirmed) }
+                } message: { Text(text("Screen Guide Act Unattended Explain Message")) }
+            } footer: { footer("Screen Guide Act Unattended Footer") }
+
             Section {
                 LabeledContent {
                     modelMenu
```

**File**: `Modules/Sources/Extensions/UserDefaultsKeys.swift` (modified, +2/-0)
```diff
@@ -29,6 +29,8 @@ public extension UserDefaults {
         public static let screenGuideSpeechLocale = "screenGuideSpeechLocaleKey"
         /// Operating apps; deliberately not exported, because turning it on shows an explanation first.
         public static let screenGuideAct = "screenGuideActKey"
+        /// Ordinary steps without a confirmation; not exported for the same reason.
+        public static let screenGuideActWithoutConfirming = "screenGuideActWithoutConfirmingKey"
         /// Destinations the user agreed to send screenshots to; deliberately not exported.
         public static let screenGuideConsent = "screenGuideConsentKey"
         //Evolution
```

---

### Incident Patch 3: `07d07989` (2026-12-23)
**Commit Message**: fix: end Screen Guide speech, history and lessons when they must

The talk key and the lock screen silence the report of a run or lesson, an offer comes back unarmed, an answer that arrives after locking is not remembered, and a lesson ends when the provider changes.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `Modules/Sources/ScreenGuide/ScreenGuideActFeature.swift` (modified, +2/-0)
```diff
@@ -108,6 +108,8 @@ public struct ScreenGuideActFeature {
             switch action {
             case .appeared:
                 guard state.stage == .offered else { return .none }
+                // Also when the offer comes back after a slip of the talk key, during which the time may have passed.
+                state.isArmed = false
                 return arm(state.generation)
 
             case let .armed(generation):
```

**File**: `Modules/Sources/ScreenGuide/ScreenGuideFeature+Voice.swift` (modified, +2/-1)
```diff
@@ -95,9 +95,10 @@ extension ScreenGuideFeature {
                 state.isTalkKeyDown = false
                 // Someone else may be there when the Mac is unlocked. What is on screen stays until the panel is closed.
                 state.turns = []
+                state.forgetsReply = state.phase.isWaitingForReply
                 // An answer that is still arriving is shown, but its speech has ended for good.
                 return .merge(
-                    .cancel(id: CancelID.speech), .cancel(id: CancelID.voiceTimer),
+                    stopSpeech(), .cancel(id: CancelID.voiceTimer),
                     state.act?.isRunning == true ? .send(.act(.stopTapped)) : .none,
                     state.teach?.isRunning == true ? .send(.teach(.stopTapped)) : .none
                 )
```

**File**: `Modules/Sources/ScreenGuide/ScreenGuideFeature.swift` (modified, +17/-4)
```diff
@@ -81,6 +81,8 @@ public struct ScreenGuideFeature {
         var isHeldLongEnough = false
         /// Counts questions, also after the panel was closed, so that a late reply to an earlier one is ignored.
         var request = 0
+        /// The Mac was locked while an answer was arriving. It is shown, but the next question does not carry it.
+        var forgetsReply = false
 
         public init() {}
 
@@ -187,9 +189,11 @@ public struct ScreenGuideFeature {
                 guard request == state.request, state.phase.isWaitingForReply else { return .none }
                 state.phase = .answered(resolution.answer)
                 state.context = asked.context
-                state.turns = ScreenGuideConversation.adding(
-                    ScreenGuideTurn(question: asked.question, answer: resolution.answer, destinationID: asked.destinationID), to: state.turns
-                )
+                if !state.forgetsReply {
+                    state.turns = ScreenGuideConversation.adding(
+                        ScreenGuideTurn(question: asked.question, answer: resolution.answer, destinationID: asked.destinationID), to: state.turns
+                    )
+                }
                 state.highlight = resolution.highlight
                 state.plan = resolution.actions.isEmpty ? nil : ScreenGuideActionPlan(resolution.actions)
                 if resolution.offersAct {
@@ -308,6 +312,7 @@ public struct ScreenGuideFeature {
         removeOffers(&state)
         state.phase = .thinking
         state.request += 1
+        state.forgetsReply = false
         return ask(
             question, request: state.request, context: context, scope: context.windowID == nil ? .display : state.captureScope,
             turns: state.turns
@@ -321,6 +326,14 @@ public struct ScreenGuideFeature {
     }
 
     func stopEverything() -> Effect<Action> {
-        .merge([CancelID.ask, .highlight, .voice, .voiceTimer, .speech, .plan].map { .cancel(id: $0) })
+        .merge([CancelID.ask, .highlight, .voice, .voiceTimer, .plan].map { .cancel(id: $0) } + [stopSpeech()])
+    }
+
+    /// Also the report of a run or a lesson that has ended, which stays on screen and may still be read aloud.
+    func stopSpeech() -> Effect<Action> {
+        .merge(
+            .cancel(id: CancelID.speech), .cancel(id: ScreenGuideActFeature.CancelID.speech),
+            .cancel(id: ScreenGuideTeachFeature.CancelID.speech)
+        )
     }
 }
```

**File**: `Modules/Sources/ScreenGuide/ScreenGuideTeachFeature+Run.swift` (modified, +2/-2)
```diff
@@ -10,8 +10,8 @@ extension ScreenGuideTeachFeature {
         return .merge(
             cancel([.watch, .wait, .speech]),
             .merge(
-                .run { [generation = state.generation, goal = state.goal, steps = state.steps] send in
-                    await send(.looked(generation, await looker.look(goal: goal, steps: steps)))
+                .run { [generation = state.generation, goal = state.goal, steps = state.steps, id = state.destinationID] send in
+                    await send(.looked(generation, await looker.look(goal: goal, steps: steps, destinationID: id)))
                 },
                 // Its own effect, so work that ignores cancellation cannot delay it.
                 .run { [clock, generation = state.generation] send in
```

**File**: `Modules/Sources/ScreenGuide/ScreenGuideTeachFeature.swift` (modified, +5/-0)
```diff
@@ -41,6 +41,8 @@ public struct ScreenGuideTeachFeature {
         public var highlight: CGRect?
         /// Counts looks and identifies the current one and its step.
         public var generation = 0
+        /// The provider and host that the lesson began with.
+        var destinationID: String?
 
         public init(goal: String) { self.goal = goal }
 
@@ -92,6 +94,8 @@ public struct ScreenGuideTeachFeature {
             switch action {
             case .appeared:
                 guard state.stage == .offered else { return .none }
+                // Also when the offer comes back after a slip of the talk key, during which the time may have passed.
+                state.isArmed = false
                 return after(ScreenGuideFeature.armDelay, .armed, id: .arm)
 
             case .armed:
@@ -104,6 +108,7 @@ public struct ScreenGuideTeachFeature {
 
             case .startTapped:
                 guard state.stage == .offered, state.isArmed else { return .none }
+                state.destinationID = model.destination()?.id
                 return .merge(look(&state), after(Self.totalLimit, .timeIsUp, id: .total))
 
             case let .looked(generation, look):
```

**File**: `Modules/Sources/ScreenGuide/ScreenGuideTeachLooker.swift` (modified, +4/-2)
```diff
@@ -13,7 +13,8 @@ struct ScreenGuideTeachLooker: Sendable {
     let model: ScreenGuideModelClient
     let preferences: ScreenGuidePreferencesClient
 
-    func look(goal: String, steps: [String]) async -> ScreenGuideTeachLook {
+    /// `destinationID` is where the lesson began. The steps are that provider's words, so no other one gets them.
+    func look(goal: String, steps: [String], destinationID: String?) async -> ScreenGuideTeachLook {
         do {
             let before = await teach.surroundings()
             if let pause = ScreenGuideTeachPolicy.pause(in: before) { return .pause(pause) }
@@ -23,7 +24,8 @@ struct ScreenGuideTeachLooker: Sendable {
             let capture = try await screen.capture(context, .window)
             // A password field may have got the keyboard meanwhile. Then the picture is thrown away.
             if let pause = ScreenGuideTeachPolicy.pause(in: await teach.surroundings()) { return .pause(pause) }
-            guard let destination = model.destination(), preferences.hasConsent(destination.id) else { return .end(.notAllowed) }
+            guard let destination = model.destination(), destination.id == destinationID, preferences.hasConsent(destination.id)
+            else { return .end(.notAllowed) }
             let reply = try await model.ask(ScreenGuideModelRequest(
                 systemInstructions: ScreenGuideTeachPrompt.systemInstructions,
                 prompt: ScreenGuideTeachPrompt.prompt(goal: goal, appName: context.appName, steps: steps, scene: scene),
```

**File**: `Modules/Tests/ScreenGuideTests/ScreenGuideConversationTests.swift` (modified, +15/-0)
```diff
@@ -144,6 +144,21 @@ struct ScreenGuideConversationTests {
         #expect(store.state.phase == .answered("A note"))
     }
 
+    @Test func anAnswerThatArrivesAfterLockingIsShownButNotRemembered() async {
+        let events = AsyncThrowingStream.makeStream(of: ScreenGuideModelEvent.self)
+        let store = makeStore { $0.screenGuideModel.stream = { _ in events.stream } }
+        await ask("And here?", store)
+        await store.send(.voice(.interrupted))
+        events.continuation.yield(.completed(#"{"answer":"Yes"}"#))
+        events.continuation.finish()
+        await store.receive(\.resolved)
+        #expect(store.state.phase == .answered("Yes") && store.state.turns.isEmpty)
+        store.dependencies.screenGuideModel.stream = answering { _ in #"{"answer":"No"}"# }
+        await ask("And now?", store)
+        await store.receive(\.resolved)
+        #expect(store.state.turns.map(\.question) == ["And now?"])
+    }
+
     @Test func aSlipOfTheTalkKeyKeepsTheAnswerAndTheOffer() async {
         let clock = TestClock()
         let store = makeStore(clock: clock) { $0.screenGuideSwitches.perform = { _ in .changed } }
```

**File**: `Modules/Tests/ScreenGuideTests/ScreenGuideTeachFeatureTests.swift` (modified, +14/-0)
```diff
@@ -242,6 +242,20 @@ struct ScreenGuideTeachFeatureTests {
         #expect(store.state.stage == .finished(.notAllowed) && world.prompts.value.isEmpty)
     }
 
+    @Test func theStepsAreNeverSentToAnotherProvider() async {
+        let world = World([Self.step("Click New"), Self.step("Click Save")])
+        let provider = LockIsolated("claude")
+        let store = makeStore(world) {
+            $0.screenGuideModel.destination = { ScreenGuideDestination(id: provider.value, displayName: "") }
+        }
+        await start(store)
+        provider.setValue("gemini")
+        await store.send(.nextTapped(1))
+        await store.receive(\.looked)
+        #expect(store.state.stage == .finished(.notAllowed) && world.prompts.value.count == 1)
+        await store.finish()
+    }
+
     @Test func instructionsAreReadAloudAndAStopIsSilent() async {
         let world = World([Self.step("Click New")])
         let store = makeStore(world) {
```

#### Recent Merged Pull Requests:
- **PR #236** (2026-11-18): Fix high CPU usage from system monitor menu bar indicators (@laakal)
- **PR #233** (2026-11-14): Fix and improve Hide Menu Bar Icons feature (@seanjseymour)
- **PR #229** (2026-10-28): Add option to turn off Keep Awake after manual sleep (@oecer)
- **PR #221** (2026-09-24): Add settings export/import (Backup section) (@oecer)
- **PR #219** (2026-09-19): Revise OnlyRemote section in README.md (@jacklandrin)
- **PR #217** (2026-09-15): docs: explain how to restore the OnlySwitch menu bar icon (@mvanhorn)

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

## X. keep the sound mixer from hanging the app when an audio device disappears

**RULE**:
When implementing operations in `ARCHITECTURE.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in jacklandrin/OnlySwitch. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `92282dcc`: keep the sound mixer from hanging the app when an audio device disappears. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `ARCHITECTURE.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
Device-list/default-device and physical format/rate/alive listeners continue while panels are closed. Snapshots include actual output stream formats and buffer channel layouts; identical HAL notifications, including private aggregate creation/removal, do not trigger reconstruction or retry loops. Configurations reconcile only against live endpoints, and source ownership is revalidated before reconnecting stale process handles. Source exit and Mixer disable release chains; persisted routing intent is restored by the feature when a source/device returns. Core Audio clock synchronization, transport latency, and perceived alignment across physical devices require live hardware verification beyond deterministic renderer tests. Every property listener goes through `AudioPropertyListener`, which never uses the main queue: CoreAudio waits for the listeners of a disappearing device while holding a lock that AVFoundation needs on the main thread, so a main-queue listener can hang the app.
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
Device-list/default-device and physical format/rate/alive listeners continue while panels are closed. Snapshots include actual output stream formats and buffer channel layouts; identical HAL notifications, including private aggregate creation/removal, do not trigger reconstruction or retry loops. Configurations reconcile only against live endpoints, and source ownership is revalidated before reconnecting stale process handles. Source exit and Mixer disable release chains; persisted routing intent is restored by the feature when a source/device returns. Core Audio clock synchronization, transport latency, and perceived alignment across physical devices require live hardware verification beyond deterministic renderer tests.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `92282dcc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
