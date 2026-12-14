# Domain G — Architecture Intelligence: Architecture Intelligence: jacklandrin-onlyswitch-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "jacklandrin-onlyswitch-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T18:34:17.126Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-jacklandrin-onlyswitch-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jacklandrin-onlyswitch-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T18:34:17.126Z`  
> **Learning ID**: `LEARN-EVO-jacklandrin-onlyswitch-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 85%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from jacklandrin-onlyswitch-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/jacklandrin-onlyswitch-learnings.md`  
> **Source**: github ([https://github.com/jacklandrin/OnlySwitch](https://github.com/jacklandrin/OnlySwitch))  
> **Source Version**: `35ca0f0f`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T18:34:03.878Z  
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
> **Harvest Timestamp**: 2026-12-14T18:34:03.694Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `jacklandrin/OnlySwitch`
- **Description**: 👑 The all-in-one macOS menu bar companion: customizable controls, system monitor, AI Agent, Shortcuts, widgets, remote control, and more.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 6113 stars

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

### Core Architecture Module: `Modules/Sources/AppFeature/Player/OwnPlayback/PlaybackHelperEngine.swift`
```
import AVFoundation
import Extensions
import Foundation
import os

/// Only the helper constructs audible AVFoundation players. The host retains UI, Now Playing,
/// track navigation and user preferences, while metadata and spectrum frames return over stdout.
/// stdout is the protocol pipe: log only through `Logger`, never `print`.
@MainActor
final class PlaybackHelperEngine: NSObject, @preconcurrency AVPlayerItemMetadataOutputPushDelegate {
    /// One `AVPlayer` serves every stream; each stream gets a fresh `AVPlayerItem`.
    let player = AVPlayer()
    var noise: AVAudioPlayer?
    var spectrumTap: PlaybackSpectrumTap?
    var streamTask: Task<Void, Never>?
    var streamObservations: [NSKeyValueObservation] = []
    var streamNotifications: [NSObjectProtocol] = []
    /// Incremented by every play/stop so work that resumes after an `await` can detect supersession.
    var streamGeneration = 0
    var lastTrackInfo: String?
    var desiredPlaybackActive = false
    var analysisDemand = false
    var playbackID: UUID?
    var volume: Float = 1
    private let output: FileHandle
    private let encoder = PlaybackHelperJSON.makeEncoder()

    init(output: FileHandle) { self.output = output; super.init() }

    func announceReady() {
        emit(.init(protocolVersion: PlaybackHelperEvent.currentProtocolVersion, isReady: true))
    }

    func perform(_ command: PlaybackHelperCommand) {
        switch command.action {
        case .play:
            guard let raw = command.url, raw.utf8.count <= 8_192,
                  let url = URL(string: raw), ["http", "https", "file"].contains(url.scheme?.lowercased() ?? "") else { return }
            stop(emitStatus: false)
            playbackID = command.playbackID
            desiredPlaybackActive = true
            setVolume(command.volume ?? volume)
            if command.isNoise == true { startNoise(url: url) } else { startStream(url: url) }
        case .pause:
            desiredPlaybackActive = false
            player.pause(); noise?.pause()
            emit(.init(isBuffering: false))
        case .stop:
            stop()
        case .volume:
            setVolume(command.volume ?? volume)
        case .visible:
            analysisDemand = command.isVisible == true
            spectrumTap?.setEnabled(analysisDemand)
        case .shutdown:
            shutdown()
        }
    }

    func shutdown() -> Never { stop(emitStatus: false); exit(EXIT_SUCCESS) }

    func emit(_ event: PlaybackHelperEvent) {
        var event = event
        event.playbackID = playbackID
        guard var data = try? encoder.encode(event), data.count <= PlaybackHelperLineFramer.maximumFrameSize else { return }
        data.append(10)
        do { try output.write(contentsOf: data) } catch { shutdown() }
    }

    private func setVolume(_ value: Float) {
        volume = value.isFinite ? min(1, max(0, value)) : 0
        player.volume = volume
        noise?.volume = volume
    }

    private func startNoise(url: URL) {
        guard let sound = try? AVAudioPlayer(contentsOf: url) else {
            Logger.audio.error("helper could not open noise file")
            emit(.init(phase: .failed, isBuffering: false, hasFailed: true)); return
        }
        noise = sound
        sound.numberOfLoops = -1
        sound.volume = volume
        let started = sound.play()
        emit(.init(phase: started ? .playing : .failed, isBuffering: false, hasFailed: !started))
    }

    func stop(emitStatus: Bool = true) {
        desiredPlaybackActive = false
        streamGeneration += 1
        streamTask?.cancel()
        streamTask = nil
        teardownStream()
        noise?.stop()
        noise = nil
        if emitStatus { emit(.init(isBuffering: false)) }
    }
}

```

### Core Architecture Module: `Modules/Sources/AppFeature/Utilities/BluetoothDevicesManager.swift`
```
//
//  BluetoothDevicesManager.swift
//  OnlySwitch
//
//  Created by Jacklandrin on 2021/12/6.
//

import Foundation
import IOBluetooth
import CoreBluetooth
import Switches
import OnlySwitchObjC
import OSLog
import Extensions

enum AirPodsBattery:String {
    case left = "BatteryPercentLeft"
    case right = "BatteryPercentRight"
    case `case` = "BatteryPercentCase"
}

class BluetoothDevicesManager:NSObject, @unchecked Sendable {
    static let shared = BluetoothDevicesManager()
    private let classOfAirpods:UInt32 = 2360344
    private var disconnectComplete:(_ success:Bool, _ errorInfo:String) -> Void = {_,_ in}
    private var connectComplete:(_ success:Bool, _ errorInfo:String) -> Void = {_,_ in}
    private let concurrentQueue = DispatchQueue(label: "concurrentQueue", attributes: .concurrent)
    var centralManager:CBCentralManager!
    override init() {
        super.init()
        self.centralManager = CBCentralManager(delegate: self, queue: nil)
    }
    
    var allPairedDevices:[IOBluetoothDevice] {
        IOBluetoothDevice.pairedDevices().filter{ $0 is IOBluetoothDevice }.map{ $0 as! IOBluetoothDevice }
    }
    
    var allPairedAirpods:[IOBluetoothDevice] {
        allPairedDevices.filter{ $0.classOfDevice == classOfAirpods }
    }
    
    func setBluetooth(isOn:Bool) {
        IOBluetoothPreferenceSetControllerPowerState(isOn ? 1 : 0)
    }
    
    func getAirPodsBattery(deviceAddress: String) async -> String {
        let command = "sh \(scriptDiskFilePath(scriptName: getAirpodsBatteryShell))"
        do {
            let value = try await command.runAppleScript(isShellCMD: true)
            let valueGroupedBySpaces = value.split(separator: "\n")
            guard valueGroupedBySpaces.count > 0 else {
                return ""
            }
            var currentAirPodsBattery = ""
            for item in valueGroupedBySpaces {
                let datas = String(item).components(separatedBy: "@@")
                guard datas.count > 1,
                      let address = datas.first,
                      let batteryInfo = datas.last else {
                          continue
                      }
                if address.trimmingCharacters(in: .whitespaces) == deviceAddress.convertMacAdrress() {
                    currentAirPodsBattery = batteryInfo
                    break
                }
            }
            return currentAirPodsBattery
        } catch {
            return ""
        }

    }
    
    
    func connect(addressStr:String) -> (Bool, String) {
        if let device = IOBluetoothDevice(addressString: addressStr) {
            return connect(device: device)
        } else {
            return (false, "wrong address")
        }
    }
    
    func connect(device:IOBluetoothDevice) -> (Bool, String) {
        guard device.isPaired() else {
            return (false, "unpaired device")
        }
        
        guard !device.isConnected() else {
            return (false, "device is connected")
            
        }
        
        let result = device.openConnection(nil, withPageTimeout: 20, authenticationRequired: false)
        if result == kIOReturnSuccess {
            return (true, "")
        } else {
            return (false, "connect failed:\(result)")
        }
    }
    
    func disconnect(addressStr:String) -> (Bool, String){
        if let device = IOBluetoothDevice(addressString: addressStr) {
            return disconnect(device: device)
        } else {
            return (false, "wrong address")
        }
    }
    
    func disconnect(device:IOBluetoothDevice) -> (Bool, String) {
        guard device.isPaired() else {
            return (false, "unpaired device")
        }
        
        guard device.isConnected() else {
            return (false, "device is disconnected")
        }
        
        let result = device.closeConnection()
        if result == kIOReturnSuccess {
            return (true, "")
        } else {
            return (false, "disconnect failed:\(result)")
        }
    }
    
}

extension BluetoothDevicesManager:CBCentralManagerDelegate {
    func centralManagerDidUpdateState(_ central: CBCentralManager) {
        switch central.state {
        case .poweredOn:
            Logger.bluetooth.debug("Power on")
        case .poweredOff:
            Logger.bluetooth.debug("Power off")
        case .unsupported:
            Logger.bluetooth.debug("Unsupported")
        default:
            break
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

### Incident Patch 1: `c09dd74f` (2026-12-12)
**Commit Message**: fix: keep dragged Customize control visible after drop

A release over the hidden dragged cell or a grid gap hit no drop target, so
the drag was cancelled and the cell stayed hidden until edit mode ended. The
container drop target now covers its whole frame, a page-wide catcher ends
drags released in padding or over the Add Controls bar, and a new drag resets
the moved flag.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `Modules/Sources/OnlyRemoteFeature/Features/Customize/Views/RemoteCustomizeModuleGrid.swift` (modified, +6/-4)
```diff
@@ -5,11 +5,13 @@ import SwiftUI
 struct RemoteCustomizeModuleGrid<Content: View>: View {
     let modules: [RemoteCustomizeModule]
     let isEditing: Bool
+    /// Owned by the page so a drop released outside the grid can still clear it.
+    @Binding var active: RemoteCustomizeModule?
+    let onBlankTap: () -> Void
     let minimumCellSide: CGFloat
     let send: (RemoteCustomizeFeature.Action) -> Void
     @ViewBuilder let content: (RemoteCustomizeModule) -> Content
 
-    @State private var active: RemoteCustomizeModule?
     @Environment(\.accessibilityReduceMotion) private var reduceMotion
 
     var body: some View {
@@ -29,9 +31,9 @@ struct RemoteCustomizeModuleGrid<Content: View>: View {
             }
         }
         .reorderableForEachContainer(active: $active) { send(.moveEnded) }
-        .onChange(of: isEditing) { _, editing in
-            if !editing { active = nil }
-        }
+        // The drop catcher makes gaps hit-testable, so they would swallow taps meant for the blank space.
+        // Cells absorb their own taps in edit mode. Outside edit mode the gesture is off entirely.
+        .gesture(TapGesture().onEnded { onBlankTap() }, including: isEditing ? .all : .subviews)
         .animation(reduceMotion ? .easeInOut(duration: 0.2) : .snappy, value: modules)
     }
 
```

**File**: `Modules/Sources/OnlyRemoteFeature/Features/Customize/Views/RemoteCustomizeView.swift` (modified, +9/-0)
```diff
@@ -1,4 +1,5 @@
 import ComposableArchitecture
+import Reorderable
 import SwiftUI
 
 /// The Customize page. Edits go to `RemoteCustomizeFeature`; operations are forwarded by the root.
@@ -17,6 +18,7 @@ struct RemoteCustomizeView: View {
     @Environment(\.dynamicTypeSize) private var dynamicTypeSize
     @Environment(\.accessibilityReduceMotion) private var reduceMotion
     @State private var viewportHeight: CGFloat = 0
+    @State private var activeModule: RemoteCustomizeModule?
 
     var body: some View {
         ScrollView {
@@ -44,6 +46,11 @@ struct RemoteCustomizeView: View {
                 RemoteCustomizeAddControlsButton(store: store)
             }
         }
+        // A drag released in the page padding, over a hidden cell or over the Add Controls bar would otherwise never end.
+        .reorderableForEachContainer(active: $activeModule) { store.send(.moveEnded) }
+        .onChange(of: store.isEditing) { _, editing in
+            if !editing { activeModule = nil }
+        }
         .accessibilityActions {
             if store.canEdit {
                 if store.isEditing {
@@ -98,6 +105,8 @@ struct RemoteCustomizeView: View {
                 RemoteCustomizeModuleGrid(
                         modules: store.modules,
                         isEditing: store.isEditing,
+                        active: $activeModule,
+                        onBlankTap: { store.send(.backgroundTapped, animation: animation) },
                         minimumCellSide: dynamicTypeSize.isAccessibilitySize ? 150 : 76,
                         send: { store.send($0) }
                     ) { module in
```

**File**: `Modules/Sources/Reorderable/Reorderable.swift` (modified, +1/-0)
```diff
@@ -93,6 +93,7 @@ public struct ReorderableForeach<Item, Content, Preview>: View where Item: Reord
 
     private func dragData(for item: Item) -> NSItemProvider {
         active = item
+        hasChangedLocation = false
         return NSItemProvider(object: "\(item.id)" as NSItemProviderWriting)
     }
 }
```

**File**: `Modules/Sources/Reorderable/ReorderableDropOutsideDelegate.swift` (modified, +3/-1)
```diff
@@ -28,6 +28,8 @@ public extension View {
         active: Binding<Item?>,
         onEnded: @escaping () -> Void
     ) -> some View {
-        onDrop(of: [.item], delegate: ReorderableDropOutsideDelegate(active: active, onEnded: onEnded))
+        // The container's whole frame must catch drops, including gaps and cells hidden mid-drag.
+        contentShape(.rect)
+            .onDrop(of: [.item], delegate: ReorderableDropOutsideDelegate(active: active, onEnded: onEnded))
     }
 }
```

---

### Incident Patch 2: `41d32ffc` (2026-12-12)
**Commit Message**: test: silence never-mutated warning in debug bypass forwarding test

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `Modules/Tests/OnlyRemoteFeatureTests/RemotePaywallFeatureTests.swift` (modified, +1/-1)
```diff
@@ -511,7 +511,7 @@ struct RemotePlusAccessFeatureTests {
         let (store, debug) = withDependencies {
             $0.defaultAppStorage = defaults
         } operation: {
-            var state = RemotePlusAccessFeature.State()
+            let state = RemotePlusAccessFeature.State()
             state.$bypassPlusPaywall.withLock { $0 = initiallyBypassed }
             let store = TestStore(initialState: state) { RemotePlusAccessFeature() } withDependencies: {
                 $0.defaultAppStorage = defaults
```

---

### Incident Patch 3: `7235ff49` (2026-12-12)
**Commit Message**: feat: react live to debug Plus paywall bypass toggle

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `Modules/Sources/OnlyRemoteFeature/App/RemoteAppFeature.swift` (modified, +1/-1)
```diff
@@ -328,7 +328,7 @@ struct RemoteAppFeature {
                 return .send(.plusAccess(.entitlementUpdated(entitlement)))
 
             case .plusAccess(.entitlementResponse), .plusAccess(.entitlementUpdated),
-                 .plusAccess(.entitlementExpired):
+                 .plusAccess(.entitlementExpired), .plusAccess(.debugBypassChanged):
                 return reducePlusAccessEntitlementChanged(&state)
 
             case .membershipTapped:
```

**File**: `Modules/Sources/OnlyRemoteFeature/Features/Subscription/RemotePlusAccessFeature.swift` (modified, +22/-10)
```diff
@@ -29,28 +29,40 @@ struct RemotePlusAccessFeature {
         case entitlementResponse(UInt64, RemoteSubscriptionEntitlement)
         case entitlementUpdated(RemoteSubscriptionEntitlement)
         case entitlementExpired(Date)
+        case debugBypassChanged(Bool)
         case paywall(RemotePaywallFeature.Action)
     }
 
     @Dependency(\.remoteSubscription) var subscription
     @Dependency(\.date.now) var now
     @Dependency(\.continuousClock) var clock
-    private enum CancelID { case refresh, updates, expiration }
+    private enum CancelID { case refresh, updates, expiration, debugBypass }
 
     var body: some ReducerOf<Self> {
         Scope(state: \.paywall, action: \.paywall) { RemotePaywallFeature() }
         Reduce { state, action in
             switch action {
             case .task:
-                return .merge(
-                    .send(.refresh),
-                    .run { [subscription] send in
-                        for await entitlement in subscription.entitlementUpdates() {
-                            guard Task.isCancelled == false else { return }
-                            await send(.entitlementUpdated(entitlement))
-                        }
-                    }.cancellable(id: CancelID.updates, cancelInFlight: true)
-                )
+                let updates: Effect<Action> = .run { [subscription] send in
+                    for await entitlement in subscription.entitlementUpdates() {
+                        guard Task.isCancelled == false else { return }
+                        await send(.entitlementUpdated(entitlement))
+                    }
+                }.cancellable(id: CancelID.updates, cancelInFlight: true)
+                #if DEBUG
+                let bypass = state.$bypassPlusPaywall
+                let bypassEffect: Effect<Action> = .run { send in
+                    for await enabled in bypass.publisher.dropFirst().values {
+                        await send(.debugBypassChanged(enabled))
+                    }
+                }.cancellable(id: CancelID.debugBypass, cancelInFlight: true)
+                return .merge(.send(.refresh), updates, bypassEffect)
+                #else
+                return .merge(.send(.refresh), updates)
+                #endif
+
+            case .debugBypassChanged:
+                return .none
 
             case .refresh:
                 state.refreshGeneration &+= 1
```

**File**: `Modules/Tests/OnlyRemoteFeatureTests/RemoteAppFeatureDebugBypassTests.swift` (added, +186/-0)
```diff
@@ -0,0 +1,186 @@
+#if DEBUG
+import ComposableArchitecture
+import Foundation
+import RemoteCore
+import Testing
+@testable import OnlyRemoteFeature
+
+/// The DEBUG "bypass Plus paywall" toggle must re-run the root's entitlement fan-out immediately,
+/// so Customize sliders and the Plus tabs never keep operating the Mac on a stale unlock.
+@MainActor
+struct RemoteAppFeatureDebugBypassTests {
+    private let studio = PairedMac(id: UUID(uuidString: "00000000-0000-0000-0000-000000000E01")!, displayName: "Studio", lastEndpointDescription: nil, lastConnectedAt: nil, requiresPairing: false)
+
+    private let mixerSnapshot = RemoteSoundMixerSnapshot(revision: 1, isEnabled: true, systemVolume: 30, output: nil, apps: [
+        .init(id: "com.apple.Music", name: "Music", volume: 50, isMuted: false),
+    ])
+    private let brightnessSnapshot = RemoteBrightnessSnapshot(revision: 1, displays: [
+        .init(id: 1, name: "Built-in Retina Display", control: .native, level: 0.7, hasError: false),
+    ])
+
+    /// Customize is shown with live volume and brightness sliders; membership is inactive and every
+    /// Plus child mirrors `bypassed` exactly as the last entitlement fan-out left it.
+    private func sliderState(bypassed: Bool, defaults: UserDefaults) -> RemoteAppFeature.State {
+        withDependencies {
+            $0.defaultAppStorage = defaults
+        } operation: {
+            var state = RemoteAppFeature.State(hasCompletedInitialSetup: true, tabConfiguration: .init())
+            state.pairedMacs = [studio]
+            state.selectedMacID = studio.id
+            state.connectedMacIDs = [studio.id]
+            state.selectedPage = .customize
+            state.customize.isActive = true
+            state.customize.macID = studio.id
+            state.customize.loadGeneration = 1
+            state.customize.layout = MacCustomizeLayout(macID: studio.id, entries: [
+                .init(id: "mixer.system", size: .wide),
+                .init(id: "brightness.1", size: .wide),
+            ])
+            state.customize.storage = .loaded
+            state.plusAccess.hasResolvedEntitlement = true
+            state.plusAccess.entitlement = .inactive
+            state.plusAccess.$bypassPlusPaywall.withLock { $0 = bypassed }
+            state.customize.isEntitled = bypassed
+            state.trackpad.isEntitled = bypassed
+            state.aphrodite.isEntitled = bypassed
+            state.screenshots.isEntitled = bypassed
+            state.soundMixer.isEntitled = bypassed
+            state.soundMixer.selectedMacID = studio.id
+            state.soundMixer.connectionState = .authenticated
+            state.soundMixer.isVisible = true
+            state.soundMixer.isStreamRequested = true
+            state.soundMixer.isStreaming = true
+            state.soundMixer.snapshot = mixerSnapshot
+            state.brightness.isEntitled = bypassed
+            state.brightness.selectedMacID = studio.id
+            state.brightness.connectionState = .authenticated
+            state.brightness.isVisible = true
+            state.brightness.isStreamRequested = true
+            state.brightness.isStreaming = true
+            state.brightness.snapshot = brightnessSnapshot
+            return state
+        }
+    }
+
+    private func isolatedDefaults() -> UserDefaults {
+        UserDefaults(suiteName: "debug-bypass-\(UUID().uuidString)")!
+    }
+
+    @Test func turningTheBypassOffLocksEveryPlusFeatureAndCustomizeSlidersStopReachingTheMac() async {
+        let defaults = isolatedDefaults()
+        let mixerCommands = LockIsolated<[RemoteSoundMixerCommand]>([])
+        let brightnessCommands = LockIsolated<[RemoteBrightnessCommand]>([])
+        let store = TestStore(initialState: sliderState(bypassed: true, defaults: defaults)) { RemoteAppFeature() } withDependencies: {
+            $0.defaultAppStorage = defaults
+            $0.continuousClock = TestClock()
+            $0.remoteConnection.sendSoundMixer = { command in mixerCommands.withValue { $0.append(command) } }
+            $0.remoteConnection.sendBrightness = { command in brightnessCommands.withValue { $0.append(command) } }
+        }
+        store.exhaustivity = .off
+        #expect(store.state.plusAccess.canAccess)
+
+        // What the debug menu does: flip the shared flag, then the access feature reports the change.
+        store.state.plusAccess.$bypassPlusPaywall.withLock { $0 = false }
+        await store.send(.plusAccess(.debugBypassChanged(false)))
+        await store.settleBypass()
+
+        #expect(store.state.plusAccess.canAccess == false)
+        #expect(store.state.soundMixer.isEntitled == false)
+        #expect(store.state.brightness.isEntitled == false)
+        #expect(store.state.screenshots.isEntitled == false)
+        #expect(store.state.trackpad.isEntitled == false)
+        #expect(store.state.aphrodite.isEntitled == false)
+        #expect(store.state.customize.isEntitled == false)
+
+        a
```

**File**: `Modules/Tests/OnlyRemoteFeatureTests/RemotePaywallFeatureTests.swift` (modified, +43/-1)
```diff
@@ -381,7 +381,8 @@ struct RemotePlusAccessFeatureTests {
             $0.remoteSubscription.currentEntitlement = { .inactive }
             $0.remoteSubscription.entitlementUpdates = { stream }
         }
-        await store.send(.task)
+        // DEBUG builds also keep observing the paywall-bypass flag, so the task is cancelled explicitly.
+        let task = await store.send(.task)
         await store.receive(.refresh) { $0.refreshGeneration = 1 }
         await store.receive(.entitlementResponse(1, .inactive)) { $0.hasResolvedEntitlement = true }
         continuation.yield(.active(expirationDate: nil))
@@ -400,6 +401,7 @@ struct RemotePlusAccessFeatureTests {
         await store.send(.entitlementResponse(1, .active(expirationDate: nil)))
         #expect(store.state.canAccess == false)
         continuation.finish()
+        await task.cancel()
         await store.finish()
     }
 
@@ -501,5 +503,45 @@ struct RemotePlusAccessFeatureTests {
         #expect(store.state.canAccess == false)
         #expect(store.state.entitlement == .inactive)
     }
+
+    @Test(arguments: [false, true])
+    func debugBypassTogglesAreForwardedOnceTaskRunsWithoutReplayingTheStoredValue(initiallyBypassed: Bool) async {
+        let defaults = UserDefaults(suiteName: "plus-bypass-\(UUID().uuidString)")!
+        let (updates, continuation) = AsyncStream<RemoteSubscriptionEntitlement>.makeStream()
+        let (store, debug) = withDependencies {
+            $0.defaultAppStorage = defaults
+        } operation: {
+            var state = RemotePlusAccessFeature.State()
+            state.$bypassPlusPaywall.withLock { $0 = initiallyBypassed }
+            let store = TestStore(initialState: state) { RemotePlusAccessFeature() } withDependencies: {
+                $0.defaultAppStorage = defaults
+                $0.remoteSubscription.currentEntitlement = { .inactive }
+                $0.remoteSubscription.entitlementUpdates = { updates }
+            }
+            let debug = TestStore(initialState: RemoteDebugMenuFeature.State()) { RemoteDebugMenuFeature() } withDependencies: {
+                $0.defaultAppStorage = defaults
+            }
+            return (store, debug)
+        }
+
+        // The stored value is already reflected by `canAccess`; only later changes are forwarded.
+        let task = await store.send(.task)
+        await store.receive(.refresh) { $0.refreshGeneration = 1 }
+        await store.receive(.entitlementResponse(1, .inactive)) { $0.hasResolvedEntitlement = true }
+
+        let toggled = initiallyBypassed == false
+        await debug.send(.bypassPaywallChanged(toggled)) { $0.$bypassPlusPaywall.withLock { $0 = toggled } }
+        await store.receive(.debugBypassChanged(toggled))
+        #expect(store.state.canAccess == toggled)
+
+        await debug.send(.bypassPaywallChanged(initiallyBypassed)) { $0.$bypassPlusPaywall.withLock { $0 = initiallyBypassed } }
+        await store.receive(.debugBypassChanged(initiallyBypassed))
+        #expect(store.state.canAccess == initiallyBypassed)
+        #expect(store.state.entitlement == .inactive)
+
+        continuation.finish()
+        await task.cancel()
+        await store.finish()
+    }
     #endif
 }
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

## X. keep dragged Customize control visible after drop

**RULE**:
When implementing operations in `Modules/Sources/OnlyRemoteFeature/Features/Customize/Views/RemoteCustomizeModuleGrid.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in jacklandrin/OnlySwitch. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c09dd74f`: keep dragged Customize control visible after drop. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Modules/Sources/OnlyRemoteFeature/Features/Customize/Views/RemoteCustomizeModuleGrid.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    /// Owned by the page so a drop released outside the grid can still clear it.
    @Binding var active: RemoteCustomizeModule?
    let onBlankTap: () -> Void
        // The drop catcher makes gaps hit-testable, so they would swallow taps meant for the blank space.
        // Cells absorb their own taps in edit mode. Outside edit mode the gesture is off entirely.
        .gesture(TapGesture().onEnded { onBlankTap() }, including: isEditing ? .all : .subviews)
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    @State private var active: RemoteCustomizeModule?
        .onChange(of: isEditing) { _, editing in
            if !editing { active = nil }
        }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c09dd74f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
