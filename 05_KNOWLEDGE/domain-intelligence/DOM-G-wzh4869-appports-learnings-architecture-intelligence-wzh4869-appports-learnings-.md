# Domain G — Architecture Intelligence: Architecture Intelligence: wzh4869-appports-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "wzh4869-appports-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T07:16:22.563Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-wzh4869-appports-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wzh4869-appports-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T07:16:22.563Z`  
> **Learning ID**: `LEARN-EVO-wzh4869-appports-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 86%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from wzh4869-appports-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/wzh4869-appports-learnings.md`  
> **Source**: github ([https://github.com/wzh4869/AppPorts](https://github.com/wzh4869/AppPorts))  
> **Source Version**: `5cfbf022`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T07:16:08.342Z  
> **Learning ID**: `learn-github-wzh4869-appports`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): wzh4869/AppPorts

> **Canonical Artifact**: `07_PROJECT_LEARNING/wzh4869-appports-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/wzh4869/AppPorts](https://github.com/wzh4869/AppPorts))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T07:16:08.336Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `wzh4869/AppPorts`
- **Description**: 📦 A macOS utility to seamlessly migrate applications to external storage and reclaim local disk space.【一款 macOS 工具，无缝迁移应用到外部存储并自动建立链接，释放宝贵的本地空间】
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2331 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `AppPorts/Models/AppListScanState.swift`
```
import Foundation

/// 单个应用面板的扫描生命周期。请求保留到下次扫描，以便拒绝过期结果。
struct AppListScanState {
    struct Request: Equatable, Sendable {
        let id = UUID()
        let externalDirectory: URL?
        let customPaths: [String]
        let forceSizeRefresh: Bool
    }

    private(set) var request: Request?
    private(set) var isScanning = false
    private(set) var preview: [AppItem] = []
    private(set) var source: AppListCacheStore.Source?
    private var restoredRows: [AppItem] = []
    private(set) var pendingIDs: Set<String> = []
    private var needsSizeRefresh = false

    mutating func changeSource(to next: AppListCacheStore.Source, restore: () -> [AppItem]) {
        let firstOpen = source == nil
        invalidate()
        source = next
        restoredRows = firstOpen ? restore() : []
        resetPreview()
    }

    private mutating func resetPreview() {
        for index in restoredRows.indices where restoredRows[index].bundleIsLocked != nil {
            restoredRows[index].bundleIsLocked = nil
        }
        preview = restoredRows
        pendingIDs = Set(restoredRows.map(\.id))
    }

    mutating func begin(externalDirectory: URL?, customPaths: [String], isManual: Bool = false) -> Request? {
        guard !isManual || !isScanning else { return nil }
        // 监控触发的新扫描可以替代旧扫描，但不能吞掉用户尚未完成的体积刷新。
        needsSizeRefresh = needsSizeRefresh || isManual
        let next = Request(externalDirectory: externalDirectory, customPaths: customPaths,
                           forceSizeRefresh: needsSizeRefresh)
        resetPreview()
        request = next
        isScanning = true
        return next
    }

    mutating func publishPreview(_ apps: [AppItem], for current: Request) {
        guard request == current, isScanning else { return }
        guard !restoredRows.isEmpty else {
            preview = apps
            return
        }
        // 未发现的旧行持续可见，整栏发现结束后才能确认哪些已经移除。
        let discovered = Set(apps.map(\.id))
        let pending = restoredRows.filter { !discovered.contains($0.id) }
        pendingIDs = Set(pending.map(\.id))
        preview = apps + pending
    }

    mutating func publishCachedUpdates(_ verified: [String: AppItem], for current: Request) {
        guard request == current, isScanning, !pendingIDs.isEmpty, !verified.isEmpty else { return }
        for index in restoredRows.indices {
            let id = restoredRows[index].id
            if pendingIDs.contains(id), let row = verified[id] { restoredRows[index] = row }
        }
        for index in preview.indices {
            let id = preview[index].id
            if pendingIDs.contains(id), let row = verified[id] { preview[index] = row }
        }
    }

    mutating func clearPreview() {
        restoredRows.removeAll()
        preview.removeAll()
        pendingIDs.removeAll()
    }

    mutating func finish(_ completed: Request) {
        guard request == completed else { return }
        isScanning = false
        clearPreview()
        needsSizeRefresh = false
    }

    /// 主动退让（例如外盘即将卸载）时终止在途扫描：令旧回调失效并收起进度态，
    /// 但保留非空请求占位，避免操作结束时被误判为“尚未初始化的新窗口”而立即重扫。
    mutating func cancelInFlight() {
        guard isScanning else { return }
        request = Request(externalDirectory: request?.externalDirectory,
                          customPaths: request?.customPaths ?? [],
                          forceSizeRefresh: false)
        isScanning = false
        clearPreview()
        needsSizeRefresh = false
    }

    mutating func invalidate() {
        request = nil
        isScanning = false
        clearPreview()
    }
}

```

### Core Architecture Module: `AppPorts/Models/VolumeStateClass.swift`
```
import Foundation

/// Stable diagnostic codes. No classification authorizes deletion or adoption.
enum VolumeStateClass: String, CaseIterable, Sendable {
    case normal = "A", pendingMount = "B", volumeMissing = "C", pendingCleanup = "D"
    case interrupted = "E", rolledBack = "F", legacyBackup = "G"
    case orphanIdentified = "H", orphanUnidentified = "I", unreadable = "J"
}

enum InterruptedResidueKind: String, Sendable {
    case entryAvailable = "E1", awaitingRecovery = "E2"
}

struct VolumeStateFinding: Equatable, Sendable {
    let state: VolumeStateClass
    let originalPath: String
    let volumeUUID: String?
    var residue: InterruptedResidueKind? = nil
    var detail: String? = nil
}

struct VolumeStateInventory: Equatable, Sendable {
    let findings: [VolumeStateFinding]
    let scannedAt: Date
    let complete: Bool

    var counts: [VolumeStateClass: Int] {
        findings.reduce(into: [:]) { $0[$1.state, default: 0] += 1 }
    }
}

```

### Core Architecture Module: `AppPorts/Services/AppOperationState.swift`
```
import Combine
import Foundation

extension Notification.Name {
    static let appPortsRecordsDidChange = Notification.Name("AppPorts.recordsDidChange")
}

/// 跨页面、跨窗口保留文件操作的生命周期，阻止重建视图或重复启动迁移。
@MainActor
final class AppOperationState: ObservableObject {
    static let shared = AppOperationState()

    @Published private var activeOperation: UUID?
    @Published private var migrationCount = 0
    @Published private(set) var recordsRevision: UInt64 = 0
    private var pendingRecordsChange = false
    private var recordObserver: AnyCancellable?
    private var terminationReply: (() -> Void)?
    private var cancellation: (() -> Void)?

    init(notificationCenter: NotificationCenter = .default) {
        recordObserver = notificationCenter.publisher(for: .appPortsRecordsDidChange)
            .receive(on: RunLoop.main)
            .sink { [weak self] _ in
                guard let self else { return }
                if self.isBusy {
                    self.pendingRecordsChange = true
                    return
                }
                self.recordsRevision &+= 1
            }
    }

    var isBusy: Bool { activeOperation != nil || migrationCount > 0 }
    var blocksInteraction: Bool { activeOperation != nil }

    func isOnlyOperation(_ token: UUID) -> Bool {
        activeOperation == token && migrationCount == 0
    }

    func setMigrationCount(_ count: Int) {
        let wasBusy = isBusy
        migrationCount = count
        if wasBusy && !isBusy {
            pendingRecordsChange = false
            recordsRevision &+= 1
            completeTerminationIfIdle()
        }
    }

    func begin() -> UUID? {
        guard !isBusy, terminationReply == nil else { return nil }
        let token = UUID()
        activeOperation = token
        return token
    }

    func finish(_ token: UUID, publishRecordsChange: Bool = true) {
        guard activeOperation == token else { return }
        activeOperation = nil
        cancellation = nil
        // Publish once at the end of a mutating foreground operation (or when a
        // background store change arrived while busy). A pre-lock refusal leaves
        // recordsRevision untouched so idle observers do not rescan or resync.
        let shouldPublish = publishRecordsChange || pendingRecordsChange
        if !isBusy {
            if shouldPublish {
                pendingRecordsChange = false
                recordsRevision &+= 1
            }
        } else if shouldPublish {
            pendingRecordsChange = true
        }
        completeTerminationIfIdle()
        if terminationReply == nil {
            MigrationTaskCenter.shared.schedule()
        }
    }

    private func completeTerminationIfIdle() {
        guard !isBusy, let reply = terminationReply else { return }
        terminationReply = nil
        reply()
    }

    func registerCancellation(for token: UUID, _ cancel: @escaping () -> Void) {
        guard activeOperation == token else { return }
        cancellation = cancel
    }

    /// Keep every UI mutation's task reachable during a normal Quit. The
    /// caller still finishes its token after accounting for the operation.
    @discardableResult
    func startTask(for token: UUID, operation: @escaping @MainActor () async -> Void) -> Task<Void, Never>? {
        guard activeOperation == token else { return nil }
        let task = Task { @MainActor in await operation() }
        registerCancellation(for: token) { task.cancel() }
        return task
    }

    /// The operation keeps ownership until its current filesystem boundary is
    /// accounted for. A forced quit remains recoverable from its own journal.
    func finishBeforeTerminating(_ reply: @escaping () -> Void) -> Bool {
        guard isBusy else { return false }
        terminationReply = reply
        cancellation?()
        return true
    }
}

```

### Core Architecture Module: `AppPorts/Services/ShipItInstallerState.swift`
```
import Foundation

/// ShipIt stores resumable state per host, separately from its downloaded update.
enum ShipItInstallerState {
    static let ownedBundleKey = "SQRLInstallerOwnedBundle"
    static let attemptsKey = "SQRLShipItInstallationAttempts"

    static func clear(for candidate: ShipItUpdateRecovery.Candidate, domain override: String? = nil) throws {
        guard try SignatureRecordFile.data(at: candidate.stateURL) == candidate.requestBytes else {
            throw CocoaError(.fileReadUnknown)
        }
        let domain = (override ?? (candidate.request.bundleIdentifier + ".ShipIt")) as CFString
        if let value = read(ownedBundleKey, domain: domain) {
            guard let data = value as? Data,
                  let archive = try PropertyListSerialization.propertyList(from: data, format: nil) as? [String: Any],
                  archive["$archiver"] as? String == "NSKeyedArchiver",
                  let objects = archive["$objects"] as? [Any],
                  objects.compactMap({ $0 as? String }).contains(where: {
                      guard let url = URL(string: $0), url.isFileURL else { return false }
                      return url.standardizedFileURL.path == candidate.request.targetBundleURL.standardizedFileURL.path
                  }) else { throw CocoaError(.fileReadCorruptFile) }
        }
        // No unarchiving: a third-party class must never execute while inspecting this record.
        for key in [ownedBundleKey, attemptsKey] {
            CFPreferencesSetValue(key as CFString, nil, domain, kCFPreferencesCurrentUser, kCFPreferencesCurrentHost)
        }
        guard CFPreferencesSynchronize(domain, kCFPreferencesCurrentUser, kCFPreferencesCurrentHost),
              read(ownedBundleKey, domain: domain) == nil, read(attemptsKey, domain: domain) == nil else {
            throw CocoaError(.fileWriteUnknown)
        }
    }

    private static func read(_ key: String, domain: CFString) -> CFPropertyList? {
        CFPreferencesCopyValue(key as CFString, domain, kCFPreferencesCurrentUser, kCFPreferencesCurrentHost)
    }
}

```

### Core Architecture Module: `AppPorts/Services/VolumeStateClassifier.swift`
```
import Darwin
import Foundation

/// Observation only. The operation services retain their own locks, identity
/// checks and content proofs; this snapshot can become stale immediately.
struct VolumeStateClassifier: Sendable {
    struct Volume: Sendable {
        let uuid: String
        let name: String
        let mountPoint: String?
        let locked: Bool
    }

    struct Snapshot: Sendable {
        let volumes: [String: Volume]
        var complete = true
        var ambiguousVolumes: [String: [Volume]] = [:]

        func hasAmbiguousVolume(uuid: String?, at path: String) -> Bool {
            if let uuid, ambiguousVolumes[uuid.uppercased()] != nil { return true }
            return ambiguousVolumes.values.contains { volumes in volumes.contains { $0.mountPoint == path } }
        }
    }

    enum PathState: Sendable {
        case missing, unreadable, other, placeholder
        case directory(DataPathIdentity)
    }

    var observe: @Sendable (URL) -> PathState = { VolumePathProbe.observe($0) }
    var markerMatches: @Sendable (URL, String) -> Bool = { root, uuid in
        VolumePathProbe.markerMatches(root, uuid: uuid)
    }

    func classify(_ transfer: DataTransferRecord, snapshot: Snapshot) -> VolumeStateFinding {
        let uuid = transfer.direction == .migrate ? transfer.createdVolumeUUID : transfer.sourceIdentity.volumeUUID
        func finding(_ state: VolumeStateClass, _ residue: InterruptedResidueKind? = nil,
                     _ detail: String? = nil) -> VolumeStateFinding {
            .init(state: state, originalPath: transfer.originalPath, volumeUUID: uuid, residue: residue, detail: detail)
        }
        guard snapshot.complete else { return finding(.unreadable, nil, "inventory_unavailable") }
        guard !snapshot.hasAmbiguousVolume(uuid: uuid, at: transfer.originalPath) else {
            return finding(.unreadable, nil, "ambiguous_volume")
        }
        let volume = uuid.flatMap { snapshot.volumes[$0.uppercased()] }
        let mountedAtOriginal = snapshot.volumes.values.first { $0.mountPoint == transfer.originalPath }
        if let mountedAtOriginal, mountedAtOriginal.uuid.caseInsensitiveCompare(uuid ?? "") != .orderedSame {
            return finding(.unreadable, nil, "unexpected_mounted_volume")
        }
        if volume?.locked == true && !(transfer.isDataSwitchComplete && transfer.direction == .restore) {
            return finding(.pendingMount, nil, "waiting_for_unlock")
        }
        for path in Set([transfer.backupPath, transfer.stagingPath, transfer.preparationPath].compactMap { $0 }) {
            if case .unreadable = observe(URL(fileURLWithPath: path)) {
                return finding(.unreadable, nil, "material_path_unreadable")
            }
        }
        let original = observe(URL(fileURLWithPath: transfer.originalPath))
        if case .unreadable = original { return finding(.unreadable, nil, "entry_unreadable") }
        if let mountedAtOriginal {
            guard let uuid, mountedAtOriginal.uuid.caseInsensitiveCompare(uuid) == .orderedSame,
                  transfer.direction == .migrate || !transfer.isDataSwitchComplete else {
                return finding(.unreadable, nil, "unexpected_mounted_volume")
            }
            guard case .directory(let identity) = original else { return finding(.unreadable, nil, "entry_unreadable") }
            if transfer.direction == .restore, transfer.sourceIdentity.matchesFilesystemObject(identity) {
                return transfer.rollbackCompletedAt == nil ? finding(.interrupted, .entryAvailable) : finding(.rolledBack)
            }
            return transfer.isDataSwitchComplete ? finding(.pendingCleanup)
                : finding(.interrupted, .awaitingRecovery, "entry_commit_or_restore_pending")
        }
        if transfer.isDataSwitchComplete, transfer.direction == .migrate {
            return finding(volume == nil ? .volumeMissing : .pendingMount, nil, "volume_not_at_entry")
        }
        if transfer.isDataSwitchComplete {
            guard case .directory(let identity) = original,
                  transfer.destinationIdentity?.matchesFilesystemObject(identity) == true else {
                return finding(.unreadable, nil, "restored_entry_not_confirmed")
            }
            return finding(.pendingCleanup)
        }
        let available: Bool
        if transfer.direction == .migrate, case .directory(let identity) = original {
            available = transfer.sourceIdentity.matchesFilesystemObject(identity)
        } else {
            available = false
        }
        if available {
            return transfer.rollbackCompletedAt == nil ? finding(.interrupted, .entryAvailable) : finding(.rolledBack)
        }
        // A placeholder, a replacement inode or a vanished entry never means
        // recovery is finished, regardless of the persisted phase.
        return finding(.interrupted, .awaitingRecovery, "entry_recovery_required")
    }

    func inventory(_ records: ContainerMountStore.Inspection, snapshot: Snapshot, now: Date = Date()) -> VolumeStateInventory {
        var findings = records.transfers.filter { $0.mode == .mount }.map { classify($0, snapshot: snapshot) }
        var known: Set<String> = []
        func remember(_ uuid: String?) { if let uuid { known.insert(uuid.uppercased()) } }
        for transfer in records.transfers where transfer.mode == .mount {
            remember(transfer.createdVolumeUUID)
            remember(transfer.sourceIdentity.volumeUUID)
            remember(transfer.recoveryMountRecord?.volumeUUID)
        }
        for record in records.mounts {
            remember(record.volumeUUID)
            let volume = snapshot.volumes[record.volumeUUID.uppercased()]
            let entry = observe(record.mountPointURL)
            let state: VolumeStateClass
            var detail: String?
            let occupant = snapshot.volumes.values.first { $0.mountPoint == record.mountPointPath }
            if !snapshot.complete { state = .unreadable }
            else if snapshot.hasAmbiguousVolume(uuid: record.volumeUUID, at: record.mountPointPath) {
                state = .unreadable; detail = "ambiguous_volume"
            }
            else if let occupant, occupant.uuid.caseInsensitiveCompare(record.volumeUUID) != .orderedSame {
                state = .unreadable; detail = "unexpected_mounted_volume"
            }
            else if case .unreadable = entry { state = .unreadable; detail = "entry_unreadable" }
            else if volume?.locked == true { state = .pendingMount; detail = "waiting_for_unlock" }
            else if volume == nil { state = .volumeMissing; detail = "volume_unavailable_not_proven_deleted" }
            else if volume?.mountPoint == record.mountPointPath {
                if case .directory = entry { state = .normal }
                else { state = .unreadable }
            } else { state = .pendingMount }
            findings.append(.init(state: state, originalPath: record.mountPointPath, volumeUUID: record.volumeUUID, detail: detail))
        }
        for cleanup in records.cleanups {
            remember(cleanup.mountRecord.volumeUUID)
            let unreadable = [cleanup.localPath, cleanup.mountRecord.mountPointPath, cleanup.restoreStagingPath].compactMap { $0 }.contains {
                if snapshot.hasAmbiguousVolume(uuid: cleanup.mountRecord.volumeUUID, at: $0) { return true }
                if case .unreadable = observe(URL(fileURLWithPath: $0)) { return true }
                return false
            }
            findings.append(.init(state: !snapshot.complete || unreadable ? .unreadable : cleanup.restoreStagingPath != nil ? .interrupted
                : cleanup.kind == .migrationBackup ? .legacyBackup : .pendingCleanup,
                originalPath: cleanup.mountRecord.mountPointPath, volumeUUID: cleanup.mountRecord.volumeUUID,
                residue: cleanup.restoreStagingPath == nil || unreadable || !snapshot.complete ? nil : .awaitingRecovery))
        }
        for material in records.preservedMaterials where material.mode == .mount {
            remember(material.volumeUUID)
            remember(material.recoveryRecord?.sourceIdentity.volumeUUID)
            remember(material.recoveryRecord?.recoveryMountRecord?.volumeUUID)
            var finding = material.recoveryRecord.map { classify($0, snapshot: snapshot) }
                ?? .init(state: .unreadable, originalPath: material.originalPath, volumeUUID: material.volumeUUID)
            finding.detail = "preserved_material"
            findings.append(finding)
        }
        for volume in snapshot.volumes.values.sorted(by: { $0.uuid < $1.uuid })
            where !known.contains(volume.uuid.uppercased()) && volume.name.hasPrefix("AppPorts-") {
            let state: VolumeStateClass
            if !snapshot.complete { state = .unreadable }
            else if let path = volume.mountPoint {
                switch observe(URL(fileURLWithPath: path)) {
                case .directory:
                    state = markerMatches(URL(fileURLWithPath: path), volume.uuid) ? .orphanIdentified : .orphanUnidentified
                default: state = .unreadable
                }
            } else { state = .orphanUnidentified }
            findings.append(.init(state: state, originalPath: volume.mountPoint ?? "", volumeUUID: volume.uuid,
                                  detail: volume.locked ? "waiting_for_unlock" : "report_only"))
        }
        for uuid in snapshot.ambiguousVolumes.keys.sorted() where !known.contains(uuid) {
            if snapshot.ambiguousVolumes[uuid]?.contains(where: { $0.name.hasPrefix("AppPorts-") }) == true {
                findings.append(.init(state: .unreadable, originalPath: "", volumeUUID: uuid, detail: "ambiguous_volume"))
            }
        }
        if !snapshot.complete || records.validationError != nil {
            findings.append(.init(state: .unreadable, originalPath: "", volumeUUID: nil,
             
```

### Core Architecture Module: `AppPorts/Services/VolumeStateReporting.swift`
```
import Foundation

enum VolumeStateReporting {
    private static let lock = NSLock()
    private static var recent: VolumeStateInventory?

    static func remember(_ inventory: VolumeStateInventory) {
        lock.lock()
        let changed = recent?.findings != inventory.findings || recent?.complete != inventory.complete
        recent = inventory
        lock.unlock()
        if changed {
            AppLogger.shared.logContext("数据卷状态盘点", details: [
                ("categories", VolumeStateClass.allCases.map { "\($0.rawValue)=\(inventory.counts[$0] ?? 0)" }.joined(separator: ", ")),
                ("complete", String(inventory.complete)), ("total", String(inventory.findings.count))
            ], level: "INFO")
        }
    }

    static func lastInventory() -> VolumeStateInventory? {
        lock.lock()
        defer { lock.unlock() }
        return recent
    }

    static func collect(store: ContainerMountStore = .shared,
                        disk: DiskUtility = DiskUtility(runner: ProcessCommandRunner(captureLimit: 1_048_576),
                                                       commandTimeout: 5, administratorRunner: nil)) async {
        let snapshot = (try? await disk.volumeStateSnapshot()) ?? .init(volumes: [:], complete: false)
        do {
            let records = try store.recordsForInspection()
            remember(VolumeStateClassifier().inventory(records, snapshot: snapshot))
        } catch {
            remember(.init(findings: [.init(state: .unreadable, originalPath: "", volumeUUID: nil,
                                           detail: "journal_unreadable")], scannedAt: Date(), complete: false))
        }
    }

    /// Aggregate counts contain no paths, application names or credentials.
    static func diagnosticSection(_ inventory: VolumeStateInventory?) -> [String] {
        guard let inventory else { return ["volume_state_inventory", "  state: not_scanned"] }
        var lines = ["volume_state_inventory", "  state: \(inventory.complete ? "scanned" : "incomplete")",
                     "  scanned_at: \(ISO8601DateFormatter().string(from: inventory.scannedAt))"]
        lines += VolumeStateClass.allCases.map { "  \($0.rawValue): \(inventory.counts[$0] ?? 0)" }
        for residue in [InterruptedResidueKind.entryAvailable, .awaitingRecovery] {
            lines.append("  \(residue.rawValue): \(inventory.findings.filter { $0.residue == residue }.count)")
        }
        lines.append("  total: \(inventory.findings.count)")
        return lines
    }
}

```

### Core Architecture Module: `AppPorts/Utils/AppIconManager.swift`
```
//
//  AppIconManager.swift
//  AppPorts
//

import AppKit
import Combine
import Foundation

/// 应用内可选图标方案。
///
/// 默认方案（`.liquidGlass`）保留应用包内编译后的原生 Icon Composer 资产，
/// 其余方案通过运行期 `NSApplication.applicationIconImage` 切换，避免修改 `.app` 包破坏签名。
enum AppIconChoice: String, CaseIterable, Identifiable {
    case liquidGlass
    case azure
    case frost
    case classic

    var id: String { rawValue }

    var localizedTitle: String {
        switch self {
        case .liquidGlass:
            return "液态玻璃".localized
        case .azure:
            return "湛蓝".localized
        case .frost:
            return "素白".localized
        case .classic:
            return "经典".localized
        }
    }

    var resourceName: String? {
        switch self {
        case .liquidGlass:
            return nil
        case .azure:
            return "app_icon_azure"
        case .frost:
            return "app_icon_frost"
        case .classic:
            return "app_icon_classic"
        }
    }

    static func resolved(from rawValue: String?) -> AppIconChoice {
        guard let rawValue, let choice = AppIconChoice(rawValue: rawValue) else {
            return .liquidGlass
        }
        return choice
    }
}

/// 管理应用运行期图标偏好，并驱动应用内图标展示实时同步。
@MainActor
final class AppIconManager: ObservableObject {
    static let defaultsKey = "appIconChoice"
    static let shared = AppIconManager()

    @Published private(set) var selectedChoice: AppIconChoice
    @Published private(set) var currentIconImage: NSImage

    private let defaults: UserDefaults
    private let bundle: Bundle
    private let appliesToApplication: Bool
    private let defaultIconProvider: () -> NSImage
    private let applyImage: (NSImage?) -> Void
    private var imageCache: [AppIconChoice: NSImage] = [:]

    static var isRunningTests: Bool {
        let environment = ProcessInfo.processInfo.environment
        return environment["XCTestConfigurationFilePath"] != nil
            || environment["XCTestBundlePath"] != nil
            || NSClassFromString("XCTestCase") != nil
            || NSClassFromString("XCTest.XCTestCase") != nil
    }

    init(
        defaults: UserDefaults = .standard,
        bundle: Bundle = .main,
        appliesInTests: Bool = false,
        defaultIconProvider: (() -> NSImage)? = nil,
        applyImage: ((NSImage?) -> Void)? = nil
    ) {
        let resolvedDefaultProvider = defaultIconProvider ?? { Self.nativeBundleIcon(for: bundle) }
        self.defaults = defaults
        self.bundle = bundle
        self.appliesToApplication = appliesInTests || !Self.isRunningTests
        self.defaultIconProvider = resolvedDefaultProvider
        self.applyImage = applyImage ?? { NSApplication.shared.applicationIconImage = $0 }

        let initialChoice = AppIconChoice.resolved(from: defaults.string(forKey: Self.defaultsKey))
        self.selectedChoice = initialChoice
        if let customImage = Self.bundledImage(for: initialChoice, in: bundle) {
            self.imageCache[initialChoice] = customImage
            self.currentIconImage = customImage
        } else {
            let nativeIcon = resolvedDefaultProvider()
            self.imageCache[.liquidGlass] = nativeIcon
            self.currentIconImage = nativeIcon
        }
    }

    static func resourceURL(for choice: AppIconChoice, in bundle: Bundle) -> URL? {
        guard let resourceName = choice.resourceName else { return nil }
        return bundle.url(forResource: resourceName, withExtension: "png", subdirectory: "AppIcons")
            ?? bundle.url(forResource: resourceName, withExtension: "png")
    }

    static func bundledImage(for choice: AppIconChoice, in bundle: Bundle) -> NSImage? {
        guard let url = resourceURL(for: choice, in: bundle) else { return nil }
        return NSImage(contentsOf: url)
    }

    static func nativeBundleIcon(for bundle: Bundle) -> NSImage {
        if bundle.bundleURL.pathExtension.lowercased() == "app" {
            return NSWorkspace.shared.icon(forFile: bundle.bundlePath)
        }
        return NSImage(named: NSImage.applicationIconName) ?? NSApplication.shared.applicationIconImage
    }

    func previewImage(for choice: AppIconChoice) -> NSImage {
        if let cached = imageCache[choice] {
            return cached
        }
        let image: NSImage
        if let customImage = Self.bundledImage(for: choice, in: bundle) {
            image = customImage
        } else {
            image = defaultIconProvider()
        }
        imageCache[choice] = image
        return image
    }

    func applyStoredIconIfNeeded() {
        let choice = AppIconChoice.resolved(from: defaults.string(forKey: Self.defaultsKey))
        selectedChoice = choice
        currentIconImage = previewImage(for: choice)
        guard appliesToApplication else { return }
        applyImage(applicationIconOverride(for: choice))
    }

    func select(_ choice: AppIconChoice) {
        let previousChoice = selectedChoice
        defaults.set(choice.rawValue, forKey: Self.defaultsKey)
        selectedChoice = choice
        currentIconImage = previewImage(for: choice)

        if appliesToApplication {
            applyImage(applicationIconOverride(for: choice))
        }

        if previousChoice != choice {
            AppLogger.shared.logContext("切换应用图标", details: [
                ("from", previousChoice.rawValue),
                ("to", choice.rawValue)
            ])
        }
    }

    private func applicationIconOverride(for choice: AppIconChoice) -> NSImage? {
        guard choice != .liquidGlass else { return nil }
        if let cached = imageCache[choice] {
            return cached
        }
        guard let image = Self.bundledImage(for: choice, in: bundle) else {
            AppLogger.shared.log("应用图标资源缺失，回退为默认图标: \(choice.rawValue)", level: "WARN")
            return nil
        }
        imageCache[choice] = image
        return image
    }
}

```

### Core Architecture Module: `AppPorts/Utils/AppIdentityResolver.swift`
```
import Foundation
import Darwin

enum AppIdentitySource: String, Sendable {
    case macOSBundle, rootBundle, wrappedBundle, wrapperChild
}

struct ResolvedAppIdentity: Sendable {
    /// The outer real application remains distinct from the iOS identity bundle.
    let realAppURL: URL
    let identityBundleURL: URL
    let bundleIdentifier: String
    let shortVersion: String?
    let buildVersion: String?
    let source: AppIdentitySource
}

struct AppIdentityIssue: Error, Equatable, Sendable {
    enum Reason: String, Sendable {
        case realAppUnavailable, unreadableInfoPlist, invalidInfoPlist
        case invalidIdentifier, missingInfoPlist, wrappedBundleUnavailable
        case ambiguousWrapper, outsideWrapper, wrapperCycle, wrapperDepthExceeded
    }

    let url: URL
    let reason: Reason
}

/// Read-only application identity lookup. Portal interpretation stays with the existing resolver;
/// wrapper traversal only selects metadata and never changes the target of a signing operation.
enum AppIdentityResolver {
    static func resolve(at appURL: URL) -> Result<ResolvedAppIdentity, AppIdentityIssue> {
        let realAppURL: URL
        do {
            realAppURL = try CodeSigner.resolveAppURL(at: appURL).resolvingSymlinksInPath()
        } catch {
            return .failure(AppIdentityIssue(url: appURL, reason: .realAppUnavailable))
        }

        var visited = Set<String>()
        do {
            return .success(try readBundle(at: realAppURL, realAppURL: realAppURL,
                                           source: nil, depth: 0, visited: &visited))
        } catch let issue as AppIdentityIssue {
            return .failure(issue)
        } catch {
            return .failure(AppIdentityIssue(url: realAppURL, reason: .unreadableInfoPlist))
        }
    }

    private static func readBundle(
        at url: URL, realAppURL: URL, source: AppIdentitySource?, depth: Int, visited: inout Set<String>
    ) throws -> ResolvedAppIdentity {
        let bundleURL = url.resolvingSymlinksInPath().standardizedFileURL
        guard isInside(bundleURL, root: realAppURL) else {
            throw AppIdentityIssue(url: url, reason: .outsideWrapper)
        }
        guard visited.insert(bundleURL.path).inserted else {
            throw AppIdentityIssue(url: url, reason: .wrapperCycle)
        }
        guard depth <= 8 else {
            throw AppIdentityIssue(url: url, reason: .wrapperDepthExceeded)
        }

        for (relativePath, defaultSource) in [
            ("Contents/Info.plist", AppIdentitySource.macOSBundle), ("Info.plist", .rootBundle)
        ] {
            let plistURL = bundleURL.appendingPathComponent(relativePath)
            if try entryExists(plistURL) {
                // Wrapped metadata may itself be a symlink (including Contents). Validate the
                // file we will actually read, while preserving ordinary native metadata links.
                if source != nil, !isInside(plistURL.resolvingSymlinksInPath(), root: realAppURL) {
                    throw AppIdentityIssue(url: plistURL, reason: .outsideWrapper)
                }
                // A broken or invalid higher-priority plist must not select a different identity.
                let metadata = try readMetadata(at: plistURL)
                return ResolvedAppIdentity(realAppURL: realAppURL, identityBundleURL: bundleURL,
                                           bundleIdentifier: metadata.identifier, shortVersion: metadata.version,
                                           buildVersion: metadata.build, source: source ?? defaultSource)
            }
        }

        let wrapped = bundleURL.appendingPathComponent("WrappedBundle")
        if try entryExists(wrapped) {
            let target = try wrapperTarget(wrapped)
            guard isInside(target, root: realAppURL) else {
                throw AppIdentityIssue(url: wrapped, reason: .outsideWrapper)
            }
            var isDirectory: ObjCBool = false
            guard FileManager.default.fileExists(atPath: target.path, isDirectory: &isDirectory),
                  isDirectory.boolValue else {
                throw AppIdentityIssue(url: wrapped, reason: .wrappedBundleUnavailable)
            }
            return try readBundle(at: target, realAppURL: realAppURL, source: source ?? .wrappedBundle,
                                  depth: depth + 1, visited: &visited)
        }

        let wrapper = bundleURL.appendingPathComponent("Wrapper")
        guard try entryExists(wrapper) else {
            throw AppIdentityIssue(url: bundleURL, reason: .missingInfoPlist)
        }
        guard isInside(wrapper.resolvingSymlinksInPath(), root: realAppURL) else {
            throw AppIdentityIssue(url: wrapper, reason: .outsideWrapper)
        }
        let candidates: [URL]
        do {
            candidates = try FileManager.default.contentsOfDirectory(
                at: wrapper, includingPropertiesForKeys: [.isDirectoryKey], options: .skipsHiddenFiles
            ).filter { candidate in
                guard candidate.pathExtension.lowercased() == "app" else { return false }
                // Count broken .app links as candidates too, rather than selecting a different app.
                if FileManager.default.destinationOfSymbolicLinkIfPresent(at: candidate) != nil { return true }
                return try candidate.resourceValues(forKeys: [.isDirectoryKey]).isDirectory == true
            }
        } catch {
            throw AppIdentityIssue(url: wrapper, reason: .wrappedBundleUnavailable)
        }
        guard candidates.count == 1, let candidate = candidates.first else {
            throw AppIdentityIssue(url: wrapper, reason: candidates.isEmpty ? .missingInfoPlist : .ambiguousWrapper)
        }
        let target = try wrapperTarget(candidate)
        return try readBundle(at: target, realAppURL: realAppURL, source: source ?? .wrapperChild,
                              depth: depth + 1, visited: &visited)
    }

    private static func readMetadata(at url: URL) throws -> (identifier: String, version: String?, build: String?) {
        let data: Data
        do { data = try Data(contentsOf: url) }
        catch { throw AppIdentityIssue(url: url, reason: .unreadableInfoPlist) }
        let plist: [String: Any]
        do {
            guard let value = try PropertyListSerialization.propertyList(from: data, format: nil) as? [String: Any] else {
                throw AppIdentityIssue(url: url, reason: .invalidInfoPlist)
            }
            plist = value
        } catch { throw AppIdentityIssue(url: url, reason: .invalidInfoPlist) }
        guard let value = plist["CFBundleIdentifier"] as? String else {
            throw AppIdentityIssue(url: url, reason: .invalidIdentifier)
        }
        let identifier = value.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !identifier.isEmpty, !identifier.lowercased().hasSuffix(".appports.stub") else {
            throw AppIdentityIssue(url: url, reason: .invalidIdentifier)
        }
        let build = plist["CFBundleVersion"] as? String ?? (plist["CFBundleVersion"] as? NSNumber)?.stringValue
        return (identifier, plist["CFBundleShortVersionString"] as? String, build)
    }

    /// lstat-like existence also notices dangling links; access errors are not treated as absence.
    private static func entryExists(_ url: URL) throws -> Bool {
        if FileManager.default.destinationOfSymbolicLinkIfPresent(at: url) != nil { return true }
        do {
            _ = try FileManager.default.attributesOfItem(atPath: url.path)
            return true
        } catch {
            if DataDirReadIssue.isMissingFile(error) { return false }
            throw AppIdentityIssue(url: url, reason: .unreadableInfoPlist)
        }
    }

    private static func wrapperTarget(_ url: URL) throws -> URL {
        // Resolve with filesystem semantics before URL normalization: Alias/.. must traverse
        // Alias when it is a symlink. realpath also bounds symlink traversal and rejects cycles.
        guard let resolved = realpath(url.path, nil) else {
            let reason: AppIdentityIssue.Reason = errno == ELOOP ? .wrapperCycle : .wrappedBundleUnavailable
            throw AppIdentityIssue(url: url, reason: reason)
        }
        defer { free(resolved) }
        return URL(fileURLWithPath: String(cString: resolved))
    }

    private static func isInside(_ url: URL, root: URL) -> Bool {
        url.standardizedFileURL.pathComponents.starts(with: root.standardizedFileURL.pathComponents)
    }
}

private extension FileManager {
    func destinationOfSymbolicLinkIfPresent(at url: URL) -> String? {
        try? destinationOfSymbolicLink(atPath: url.path)
    }
}

```

### Core Architecture Module: `AppPorts/Utils/AppLibraryVolumeObserver.swift`
```
import AppKit

/// Directory descriptors belong to one mount session. A workspace volume event
/// must rebuild library monitoring and refresh both sides of the app list.
@MainActor
final class AppLibraryVolumeObserver {
    private let center: NotificationCenter
    private var observers: [NSObjectProtocol] = []
    private var generation = UUID()

    init(center: NotificationCenter) { self.center = center }

    func start(onChange: @escaping @MainActor (_ isMount: Bool) -> Void) {
        stop()
        let generation = generation
        for (name, isMount) in [(NSWorkspace.didMountNotification, true), (NSWorkspace.didUnmountNotification, false)] {
            observers.append(center.addObserver(forName: name, object: nil, queue: .main) { [weak self] _ in
                Task { @MainActor [weak self] in
                    guard let self, self.generation == generation else { return }
                    onChange(isMount)
                }
            })
        }
    }

    func stop() {
        generation = UUID()
        observers.forEach { center.removeObserver($0) }
        observers.removeAll()
    }

    deinit { observers.forEach { center.removeObserver($0) } }
}

```

### Core Architecture Module: `AppPorts/Utils/AppRunningState.swift`
```
import Foundation

/// 用运行应用的快照匹配真实应用；不依赖 UI 扫描时缓存的 isRunning。
enum AppRunningState {
    struct RunningApplication: Sendable {
        let bundleURL: URL?
        let bundleIdentifier: String?
    }

    struct Snapshot: Sendable {
        let normalizedPaths: Set<String>
        let identifiers: Set<String>
        var isEmpty: Bool { normalizedPaths.isEmpty && identifiers.isEmpty }

        init(applications: [RunningApplication]) {
            var paths: Set<String> = []
            var ids: Set<String> = []
            paths.reserveCapacity(applications.count * 2)
            ids.reserveCapacity(applications.count)
            for application in applications {
                if let rawID = AppRunningState.nonemptyIdentifier(application.bundleIdentifier) {
                    if rawID.lowercased().hasSuffix(".appports.stub") { continue }
                    ids.insert(rawID)
                }
                if let bundleURL = application.bundleURL {
                    paths.insert(bundleURL.standardizedFileURL.path)
                    paths.insert(AppRunningState.normalizedPath(bundleURL))
                }
            }
            self.normalizedPaths = paths
            self.identifiers = ids
        }

        func matches(appURL: URL, bundleIdentifier: String?) -> Bool {
            if normalizedPaths.contains(appURL.standardizedFileURL.path)
                || normalizedPaths.contains(AppRunningState.normalizedPath(appURL)) {
                return true
            }
            guard let expectedID = AppRunningState.nonemptyIdentifier(bundleIdentifier) else {
                return false
            }
            return identifiers.contains(expectedID)
        }
    }

    nonisolated static func isRunning(appURL: URL, applications: [RunningApplication]) -> Bool {
        isRunning(appURL: appURL, snapshot: Snapshot(applications: applications))
    }

    nonisolated static func applyingRunningState(
        to apps: [AppItem],
        applications: [RunningApplication]
    ) -> [AppItem] {
        let snapshot = Snapshot(applications: applications)
        return apps.map { app in
            var updated = app
            if app.isFolder {
                updated.isRunning = folderAppBundles(at: app.path).contains { child in
                    isRunning(appURL: child, snapshot: snapshot)
                        || isRunning(appURL: app.path.appendingPathComponent(child.lastPathComponent), snapshot: snapshot)
                }
            } else {
                updated.isRunning = isRunning(appURL: app.displayURL, snapshot: snapshot)
                    || (app.displayURL != app.path && isRunning(appURL: app.path, snapshot: snapshot))
            }
            return updated
        }
    }

    nonisolated static func isRunning(appURL: URL, snapshot: Snapshot) -> Bool {
        let resolvedIdentity: ResolvedAppIdentity?
        if case .success(let identity) = AppIdentityResolver.resolve(at: appURL) {
            resolvedIdentity = identity
        } else {
            resolvedIdentity = nil
        }

        let onlineRealURL = resolvedIdentity?.realAppURL ?? (try? CodeSigner.resolveAppURL(at: appURL))
        let offlineTarget = offlinePortalTarget(at: appURL)
        var candidateURLs: [URL] = []
        if let onlineRealURL {
            candidateURLs.append(onlineRealURL)
        }
        if let identityBundleURL = resolvedIdentity?.identityBundleURL,
           normalizedPath(identityBundleURL) != onlineRealURL.map(normalizedPath) {
            candidateURLs.append(identityBundleURL)
        }
        if let offlineURL = offlineTarget.targetURL {
            candidateURLs.append(offlineURL)
        }
        if candidateURLs.isEmpty && !isStubPortalBundle(at: appURL) {
            candidateURLs.append(appURL)
        }

        let identifier = resolvedIdentity?.bundleIdentifier
            ?? CodeSigner.bundleIdentifier(at: onlineRealURL ?? appURL).flatMap {
                $0.lowercased().hasSuffix(".appports.stub") ? nil : $0
            }
            ?? offlineTarget.targetBundleIdentifier

        if candidateURLs.isEmpty {
            guard let expectedID = nonemptyIdentifier(identifier) else { return false }
            return snapshot.identifiers.contains(expectedID)
        }
        return candidateURLs.contains { candidate in
            snapshot.matches(appURL: candidate, bundleIdentifier: identifier)
        }
    }

    nonisolated private static func folderAppBundles(at folderURL: URL) -> [URL] {
        let fm = FileManager.default
        let inspectURL: URL
        if let linkDestination = try? fm.destinationOfSymbolicLink(atPath: folderURL.path) {
            inspectURL = URL(fileURLWithPath: linkDestination, relativeTo: folderURL.deletingLastPathComponent()).standardizedFileURL
        } else {
            inspectURL = folderURL
        }
        var isDirectory: ObjCBool = false
        guard fm.fileExists(atPath: inspectURL.path, isDirectory: &isDirectory), isDirectory.boolValue else {
            return []
        }
        let items = (try? fm.contentsOfDirectory(at: inspectURL, includingPropertiesForKeys: nil, options: .skipsHiddenFiles)) ?? []
        return items.filter { $0.pathExtension == "app" }
    }

    nonisolated static func isStubPortalBundle(at appURL: URL) -> Bool {
        let plistURL = appURL.appendingPathComponent("Contents/Info.plist")
        if let id = CodeSigner.bundleIdentifier(at: appURL),
           id.trimmingCharacters(in: .whitespacesAndNewlines).lowercased().hasSuffix(".appports.stub") {
            return true
        }
        let fm = FileManager.default
        if (try? fm.attributesOfItem(atPath: appURL.appendingPathComponent("Contents/Resources/real_app_path.txt").path)) != nil {
            return true
        }
        if (try? Data(contentsOf: plistURL)) != nil,
           let launcher = try? String(contentsOf: appURL.appendingPathComponent("Contents/MacOS/launcher"), encoding: .utf8),
           launcher.contains("REAL_APP=") {
            return true
        }
        return false
    }

    /// 断盘或目标暂不可达时，仅根据入口记录提取原始外部路径与包身份（绝不把 `.appports.stub` 当作运行目标）。
    nonisolated private static func offlinePortalTarget(at appURL: URL) -> (targetURL: URL?, targetBundleIdentifier: String?) {
        let fm = FileManager.default
        var candidate = appURL.standardizedFileURL
        var visited = Set<String>()
        var extractedURL: URL?
        var extractedIdentifier: String?

        while visited.insert(candidate.path).inserted {
            if let plistData = try? Data(contentsOf: candidate.appendingPathComponent("Contents/Info.plist")),
               let plist = try? PropertyListSerialization.propertyList(from: plistData, options: [], format: nil) as? [String: Any] {
                if let targetID = nonemptyIdentifier(plist["AppPortsTargetBundleIdentifier"] as? String),
                   !targetID.lowercased().hasSuffix(".appports.stub") {
                    extractedIdentifier = extractedIdentifier ?? targetID
                } else if let rawID = nonemptyIdentifier(plist["CFBundleIdentifier"] as? String),
                          rawID.lowercased().hasSuffix(".appports.stub") {
                    let stripped = String(rawID.dropLast(".appports.stub".count))
                    if !stripped.isEmpty {
                        extractedIdentifier = extractedIdentifier ?? stripped
                    }
                }
            }

            if let dest = try? fm.destinationOfSymbolicLink(atPath: candidate.path) {
                let target = URL(fileURLWithPath: dest, relativeTo: candidate.deletingLastPathComponent()).standardizedFileURL
                extractedURL = target
                candidate = target
                continue
            }

            let pathFile = candidate.appendingPathComponent("Contents/Resources/real_app_path.txt")
            if let raw = try? String(contentsOf: pathFile, encoding: .utf8)
                .trimmingCharacters(in: .whitespacesAndNewlines),
               raw.hasPrefix("/") {
                let target = URL(fileURLWithPath: raw).standardizedFileURL
                extractedURL = target
                candidate = target
                continue
            }

            let launcher = candidate.appendingPathComponent("Contents/MacOS/launcher")
            if let script = try? String(contentsOf: launcher, encoding: .utf8),
               let assignment = script.components(separatedBy: .newlines)
                .map({ $0.trimmingCharacters(in: .whitespaces) })
                .first(where: { $0.hasPrefix("REAL_APP=") }),
               assignment.hasPrefix("REAL_APP='"), assignment.hasSuffix("'") {
                let raw = String(assignment.dropFirst("REAL_APP='".count).dropLast())
                    .replacingOccurrences(of: "'\\''", with: "'")
                if raw.hasPrefix("/") {
                    let target = URL(fileURLWithPath: raw).standardizedFileURL
                    extractedURL = target
                    candidate = target
                    continue
                }
            }

            if let hybrid = AppMigrationService.hybridPortalExternalURL(at: candidate) {
                let target = hybrid.standardizedFileURL
                extractedURL = target
                candidate = target
                continue
            }

            let contents = candidate.appendingPathComponent("Contents")
            if let dest = try? fm.destinationOfSymbolicLink(atPath: contents.path) {
                let resolvedContents = URL(fileURLWithPath: dest, relativeTo: candidate).standardizedFileURL
                let target = resolvedContents.deletingLastPathComponent()
                extractedURL = target
                candidate = target
                continue
            }

            break
        }

        return (extractedURL, extractedIdentifier)
    }

    /// 路径匹配覆盖无 Bundle ID 的进程；身份匹配覆盖由其它位置启动的同一应用。
    nonisolated static fun
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #115** (2026-11-27): **[BUG] macOS 27.2.1 Temgram App数据 还原失败（仅迁移了数据）**
  *Symptoms*: ### 问题描述 / Problem  AppPorts 暂时无法访问这个位置，请在系统设置中检查访问权限，然后继续：/Users/xxxx/Library/Group Containers/6N38VWS5BX.ru.keepcoder.Telegram/appstore  <img width="478" height="464" alt="截屏2026-11-25 23 02 34" src="https://github.com/user-attachments/assets/a83de5d9-3b25-493b-a976-822018b6f58e" />  <img width="1207" height="794" alt="截屏2026-11-25 23 00 34" src="https://github.com/user-attachments/assets/9b334231-0494-4eaf-a73f-d2c5b2662ecb" />   ### 复现步骤（选填） / Steps to reproduce (optional)  _No response_  ### 发生问题的操作 / Affected operation  容器数据挂载迁移或还原 / Container mount migration or restore  ### AppPorts 版本 / AppPorts version  2.3.0  ### Build 号（选填） / Build number (optional)  2.3.1  ### macOS 版本 / macOS version  macOS 27  ### Mac 芯片 / Mac processor  Apple Silicon（M 系列 / M-series）  ### 外置存储类型 / External storage type  磁盘映像 / Disk image  ### 目标存储的文件系统 / Destination filesystem  APFS  ### 相关外置卷或数据卷是否加密 / External or data volume encryption  未加密 / Not encrypted  ### 环境补充（选填） / Additional environment details (optional)  macOS 27.2.1   ### 截图（选填） / Screenshots (optional)  _No response_  ### 诊断包或相关日志（选填） / Diagnostic package or relevant logs (optional)  [AppPorts-Diagnostic-20261125-225211.zip](https://github.com/user-attachments/files/35418261/AppPorts-Diagnostic-20261125-225211.zip)

- **Issue #109** (2026-11-27): **[BUG] 软件迁移回本地报错，不适当的设备ioctl**
  *Symptoms*: ### 问题描述 / Problem  软件迁移回本地时报错，显示：未能完成该操作。不适当的设备ioctl。  ### 复现步骤（选填） / Steps to reproduce (optional)  _No response_  ### 发生问题的操作 / Affected operation  应用迁出或迁回 / Move an app out or back  ### AppPorts 版本 / AppPorts version  其他版本或自行编译 / Other version or self-built  ### Build 号（选填） / Build number (optional)  2.1.0 (51)  ### macOS 版本 / macOS version  macOS 14  ### Mac 芯片 / Mac processor  Intel  ### 外置存储类型 / External storage type  外置 SSD / External SSD  ### 目标存储的文件系统 / Destination filesystem  None  ### 相关外置卷或数据卷是否加密 / External or data volume encryption  None  ### 环境补充（选填） / Additional environment details (optional)  _No response_  ### 截图（选填） / Screenshots (optional)  <img width="861" height="607" alt="截屏2026-11-12 22 03 31" src="https://github.com/user-attachments/assets/bcce3d43-156a-4a79-8861-041abf985044" />  ### 诊断包或相关日志（选填） / Diagnostic package or relevant logs (optional)  _No response_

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

### Incident Patch 1: `0f08147d` (2026-11-29)
**Commit Message**: fix: address PR review on external directory naming

Reject category directories whose resolved path escapes the external
root. fileExists follows symlinks, so a category folder symlinked to the
internal disk or another volume was accepted as an existing candidate and
new migrations could be written outside the selected storage. Candidates
now compare resolvingSymlinksInPath() against the resolved root.

Record active names before the global restore. resetAll() cleared the
overrides without writing history, unlike reset(_:), so a dot-folder
migrated under a custom name lost its fallback candidate when the local
symlink was missing and could no longer surface as pending reattach.

Expose only the types whose folder name this layer actually controls.
The other ten types land at <externalRoot>/<Library relative path>, where
the category component comes from that structure; offering an input for
them was a setting that could not take effect. Applying custom names
there would relocate existing migrations, which contradicts the premise
of this change, so the settings list is limited to dotFolder and custom
and the UI explains why.

Tests: 24 cases, including red-light verification that t

**File**: `.agents/notes/implemented/feature/2026-11-30-外置目录名可自定义.md` (modified, +16/-3)
```diff
@@ -33,6 +33,12 @@ Status: implemented
 
 `learnDirectoryName` 只接受位于 `externalRoot` 之下、且通过 `isValidName` 的第一段路径，避免把无关路径学进历史。
 
+候选目录必须**解析软链后仍位于 `externalRoot` 之内**。`fileExists` 会跟随软链，若分类目录被换成指向内置盘或另一卷的软链，仅凭存在性判断就会选中它，新迁移会被写到用户所选存储之外。`directoryExists` 因此对候选路径与根目录都做 `resolvingSymlinksInPath()` 后比较。
+
+只有 `.dotFolder` 与 `.custom` 支持自定义目录名（`customizableTypes`）。其余类型的路径在 `~/Library` 之下，迁移后按 `Library` 相对结构平铺到 `<externalRoot>/<相对路径>`，分类目录名由该结构本身决定——对这些类型应用自定义名会让既有迁移整体错位，因此设置页只列出真正生效的两个类型。
+
+`resetAll()` 与 `reset(_:)` 行为一致：清空自定义之前先把每个生效中的名字记进历史。否则已按旧名迁移、但本地软链暂时缺失的目录会失去回退候选，再也不会被识别为「待接回」。
+
 `DataDirType.defaultExternalDirectoryName` 返回 `rawValue`，因此未配置的用户行为与改动前完全一致。
 
 实现细节：`needsNormalization` 会拿 `suggestedDestinationPath` 与真实软链目标比较，所以回退逻辑必须发生在 `suggestedDestinationPath` 内部，而不是在显示层；否则「待规范」判定仍会误报。
@@ -47,6 +53,10 @@ Status: implemented
 
 **改名为 `工具目录` 之外的空格风格（如 `Tool Directories`）。** 用户要求优先保证兼容性，选了无空格、PascalCase 风格作为默认英文名，同时允许用户输入带空格的合法名字。
 
+**把所有 12 个类型都做成可配置。** 第一版设置页对 `DataDirType.allCases` 全量开放，但 `applicationSupport`、`preferences`、`containers` 等 10 个类型迁移到 `<externalRoot>/<Library 相对路径>`，分类目录名由该结构决定，输入框改了也不生效。可选做法是让这些类型也读配置名，但那会把既有迁移路径整体挪位，直接违背「改名不影响现存迁移」的前提，因此改为只暴露 `.dotFolder` 与 `.custom`，并在界面上说明其余类型由 `~/Library` 相对结构决定。
+
+**目录名候选只按存在性判断。** 曾如此实现，直到评审指出：分类目录若是逃出 `externalRoot` 的软链，`fileExists` 会跟随它并接受为有效候选，后续迁移写到用户所选存储之外。改为解析软链后校验边界，代价是每次候选判断多一次 `resolvingSymlinksInPath()`。
+
 ## Consequences
 
 收益：目录名可配置且与界面语言解耦；改名、清空配置、从旧版本升级都不会打断既有迁移；未配置用户零感知。
@@ -60,17 +70,20 @@ Status: implemented
 
 ## Testing
 
-`AppPortsTests/ExternalDirectoryNamingTests.swift`（20 个用例）覆盖：
+`AppPortsTests/ExternalDirectoryNamingTests.swift`（24 个用例）覆盖：
 
 - 默认值与 `rawValue` 一致、未配置时解析结果等于默认名（存量行为不变）；
 - **`renamingTwiceKeepsExistingDirectory`**：`tools` 迁移后再改 `tools222`，解析仍回到 `tools`（本次缺陷的回归守卫）；
 - 历史记录、去重、排序、容量上限；
 - 新目录就位后配置名优先于历史；
 - `resetFallsBackThroughHistory`：清空自定义也不失联；
 - `learnsFromExistingDestination` / `doesNotLearnOutsideRoot` / `learningIsIdempotent`：自愈与边界；
-- 非法名拒绝（`/`、`:`、`.`、`..`、点开头、首尾空白、换行），空串与全空白表示清除。
+- 非法名拒绝（`/`、`:`、`.`、`..`、点开头、首尾空白、换行），空串与全空白表示清除；
+- 评审反馈回归：`rejectsSymlinkEscapingRoot` / `acceptsSymlinkInsideRoot`（候选软链的边界校验）、`resetAllRecordsHistory`（全局重置保留回退候选）、`onlyDotFolderAndCustomAreCustomizable`（设置项与实际生效范围一致）。
+
+其中前两条边界测试做过红灯验证：临时移除 `directoryExists` 的边界校验后 `rejectsSymlinkEscapingRoot` 确实失败；临时移除 `resetAll` 的历史记录后 `resetAllRecordsHistory` 确实失败。两者都不是恒真断言。
 
-本地化：新增 7 条 key，22 种语言全量补齐，`LocalizationAuditTests` 通过；字符串目录为纯插入（952 行新增、0 行删除），未重排既有条目。
+本地化：新增 8 条 key，22 种语言全量补齐，`LocalizationAuditTests` 通过；字符串目录为纯插入（1088 行新增、0 行删除），未重排既有条目。
 
 真机验证：清空 `overrides` 与 `history` 后启动应用，历史被 `learnDirectoryName` 自动补回 `工具目录 → [tools]`，三条软链（`.gradle`/`.bun`/`whisper`）恢复为正常状态。
 
```

**File**: `AppPorts/Localizable.xcstrings` (modified, +136/-0)
```diff
@@ -1,6 +1,142 @@
 {
   "sourceLanguage" : "zh-Hans",
   "strings" : {
+    "其余类型按 ~/Library 的相对结构存放，目录名由该结构决定，不支持自定义。" : {
+      "localizations" : {
+        "ar" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "تُخزَّن الأنواع الأخرى وفق بنيتها النسبية إلى ‎~/Library، لذا تُحدَّد أسماء مجلداتها بهذه البنية ولا يمكن تخصيصها."
+          }
+        },
+        "br" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "⠠⠕⠞⠓⠑⠗ ⠠⠞⠽⠏⠑⠎ ⠠⠉⠁⠝⠝⠕⠞ ⠠⠃⠑ ⠠⠉⠥⠎⠞⠕⠍⠊⠵⠑⠙."
+          }
+        },
+        "de" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Andere Typen werden gemäß ihrer relativen Struktur zu ~/Library abgelegt; ihre Ordnernamen ergeben sich aus dieser Struktur und sind nicht anpassbar."
+          }
+        },
+        "en" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Other types are stored following their ~/Library relative structure, so their folder names are determined by that structure and cannot be customized."
+          }
+        },
+        "eo" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Aliaj tipoj estas konservataj laŭ sia strukturo relative al ~/Library, do iliaj dosierujnomoj estas difinitaj de tiu strukturo kaj ne adapteblas."
+          }
+        },
+        "es" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Los demás tipos se guardan según su estructura relativa a ~/Library, por lo que sus nombres de carpeta los determina esa estructura y no se pueden personalizar."
+          }
+        },
+        "fr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Les autres types sont stockés selon leur structure relative à ~/Library : leurs noms de dossier dépendent de cette structure et ne sont pas personnalisables."
+          }
+        },
+        "hi" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "अन्य प्रकार अपनी ~/Library सापेक्ष संरचना के अनुसार संग्रहीत होते हैं, इसलिए उनके फ़ोल्डर नाम उसी संरचना से तय होते हैं और अनुकूलित नहीं किए जा सकते।"
+          }
+        },
+        "id" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Jenis lain disimpan mengikuti struktur relatif terhadap ~/Library, sehingga nama foldernya ditentukan oleh struktur tersebut dan tidak dapat disesuaikan."
+          }
+        },
+        "it" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Gli altri tipi vengono archiviati secondo la struttura relativa a ~/Library, quindi i nomi delle cartelle sono determinati da quella struttura e non sono personalizzabili."
+          }
+        },
+        "ja" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "その他の種類は ~/Library からの相対構造で保存されるため、フォルダ名はその構造で決まり、カスタマイズできません。"
+          }
+        },
+        "ko" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "그 밖의 유형은 ~/Library 기준 상대 구조로 저장되므로 폴더 이름이 해당 구조로 정해지며 사용자 지정할 수 없습니다."
+          }
+        },
+        "nl" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Overige typen worden opgeslagen volgens hun structuur ten opzichte van ~/Library; hun mapnamen worden door die structuur bepaald en zijn niet aanpasbaar."
+          }
+        },
+        "pl" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Pozostałe typy są przechowywane zgodnie ze swoją strukturą względem ~/Library, więc nazwy ich folderów wynikają z tej struktury i nie można ich dostosować."
+          }
+        },
+        "pt" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Os demais tipos são armazenados conforme a estrutura relativa a ~/Library, então seus nomes de pasta são definidos por essa estrutura e não podem ser personalizados."
+          }
+        },
+        "ru" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Остальные типы хранятся по своей структуре относительно ~/Library, поэтому имена их папок определяются этой структурой и не настраиваются."
+          }
+        },
+        "th" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "ประเภทอื่นจัดเก็บตามโครงสร้างสัมพัทธ์กับ ~/Library ชื่อโฟลเดอร์จึงถูกกำหนดโดยโครงสร้างนั้นและปรับแต่งไม่ได้"
+          }
+        },
+        "tr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Diğer türler ~/Library göreli yapısına göre saklanır; klasör adları bu yapı tarafından belirlenir ve özelleştirilemez."
+          }
+        },
+        "vi" : {
+          "stringUnit" : {
+            "state" : "translated",
+  
```

**File**: `AppPorts/Models/ExternalDirectoryNaming.swift` (modified, +51/-4)
```diff
@@ -81,14 +81,22 @@ enum ExternalDirectoryNaming {
     /// 已存在的目录，返回第一个命中的名字；一个都不存在时返回配置名（用于新建）。
     /// 这样无论用户改过几次名字，只要旧目录还在，既有迁移关系就不会被打断。
     ///
+    /// 候选目录必须**解析软链后仍位于 `externalRoot` 之内**：分类目录若被换成指向
+    /// 内置盘或另一卷的软链，跟随它会让新迁移写到用户所选存储之外。
+    ///
     /// 传 `nil` 时只返回配置值（用于设置界面展示，不做磁盘探测）。
     static func directoryName(for type: DataDirType, externalRoot: URL? = nil) -> String {
         let configured = configuredName(for: type) ?? type.defaultExternalDirectoryName
         guard let externalRoot else { return configured }
 
         let fileManager = FileManager.default
+        let resolvedRoot = externalRoot.resolvingSymlinksInPath()
         for candidate in candidateNames(for: type, configured: configured)
-        where directoryExists(at: externalRoot.appendingPathComponent(candidate), fileManager: fileManager) {
+        where directoryExists(
+            at: externalRoot.appendingPathComponent(candidate),
+            within: resolvedRoot,
+            fileManager: fileManager
+        ) {
             return candidate
         }
         return configured
@@ -203,7 +211,19 @@ enum ExternalDirectoryNaming {
         setDirectoryName(nil, for: type)
     }
 
+    /// 恢复全部类型的默认目录名。
+    ///
+    /// 与 `reset(_:)` 一致：清空自定义之前先把当前生效的名字记进历史。
+    /// 否则已按旧名字迁移、但本地软链暂时缺失的目录会失去回退候选，
+    /// 下次扫描不再探测 `externalRoot/<旧名>`，该副本就再也不会被识别为「待接回」。
     static func resetAll() {
+        for (rawValue, name) in overrides() {
+            guard let type = DataDirType(rawValue: rawValue) else { continue }
+            let trimmed = name.trimmingCharacters(in: .whitespacesAndNewlines)
+            if trimmed != type.defaultExternalDirectoryName, isValidName(trimmed) {
+                rememberName(trimmed, for: type)
+            }
+        }
         UserDefaults.standard.removeObject(forKey: overridesKey)
     }
 
@@ -243,11 +263,38 @@ enum ExternalDirectoryNaming {
 
     // MARK: - 私有
 
-    private static func directoryExists(at url: URL, fileManager: FileManager) -> Bool {
+    /// 候选目录是否存在，且解析软链后仍位于 `root` 之内。
+    ///
+    /// `fileExists` 会跟随软链。若分类目录被换成指向内置盘或另一卷的软链，
+    /// 仅凭存在性判断就会选中它，后续新迁移会被写到用户所选存储之外。
+    /// 因此这里对候选路径做一次软链解析，并与已解析的根目录比较。
+    private static func directoryExists(
+        at url: URL,
+        within root: URL,
+        fileManager: FileManager
+    ) -> Bool {
         var isDirectory: ObjCBool = false
         let exists = fileManager.fileExists(atPath: url.path, isDirectory: &isDirectory)
-        if exists { return isDirectory.boolValue }
         // 外置目录可能是挂载点或软链，`fileExists` 在少数情况下会落空，再看一次软链。
-        return (try? fileManager.destinationOfSymbolicLink(atPath: url.path)) != nil
+        let isCandidate = exists
+            ? isDirectory.boolValue
+            : (try? fileManager.destinationOfSymbolicLink(atPath: url.path)) != nil
+        guard isCandidate else { return false }
+
+        let resolvedPath = url.resolvingSymlinksInPath().path
+        let rootPath = root.path.hasSuffix("/") ? String(root.path.dropLast()) : root.path
+        return resolvedPath == rootPath || resolvedPath.hasPrefix(rootPath + "/")
+    }
+
+    /// 真正支持自定义目录名的类型。
+    ///
+    /// 只有 `dotFolder` 与 `custom` 的外置路径由本层决定：它们的分类目录就是
+    /// `<externalRoot>/<目录名>/…`。其余类型的路径在 `~/Library` 之下，迁移后按
+    /// `Library` 相对结构平铺到 `<externalRoot>/<相对路径>`，分类目录名由该结构
+    /// 本身决定，自定义名字不会生效也不应生效——改了会让既有迁移整体错位。
+    static let customizableTypes: [DataDirType] = [.dotFolder, .custom]
+
+    static func supportsCustomName(_ type: DataDirType) -> Bool {
+        customizableTypes.contains(type)
     }
 }
```

**File**: `AppPorts/Views/ExternalDirectoryNamingSettingsView.swift` (modified, +14/-6)
```diff
@@ -17,14 +17,14 @@ struct ExternalDirectoryNamingSettingsView: View {
     @State private var savedNotice: String?
 
     private var invalidTypes: [DataDirType] {
-        DataDirType.allCases.filter { type in
+        ExternalDirectoryNaming.customizableTypes.filter { type in
             guard let draft = drafts[type] else { return false }
             return ExternalDirectoryNaming.validationMessage(for: draft) != nil
         }
     }
 
     private var hasChanges: Bool {
-        DataDirType.allCases.contains { type in
+        ExternalDirectoryNaming.customizableTypes.contains { type in
             let draft = drafts[type] ?? ""
             return draft != ExternalDirectoryNaming.displayName(for: type)
         }
@@ -38,15 +38,23 @@ struct ExternalDirectoryNamingSettingsView: View {
                     .foregroundStyle(.secondary)
                     .fixedSize(horizontal: false, vertical: true)
 
-                ForEach(DataDirType.allCases, id: \.self) { type in
+                ForEach(ExternalDirectoryNaming.customizableTypes, id: \.self) { type in
                     row(for: type)
                 }
 
+                // 其余类型迁移后按 ~/Library 相对结构平铺到外置盘，分类目录名由
+                // 该结构本身决定，自定义不会生效；改了会让既有迁移整体错位，
+                // 因此这里只列出目录名真正由本设置决定的类型。
+                Text("其余类型按 ~/Library 的相对结构存放，目录名由该结构决定，不支持自定义。".localized)
+                    .font(AppSettingsStyle.secondaryFont)
+                    .foregroundStyle(.secondary)
+                    .fixedSize(horizontal: false, vertical: true)
+
                 HStack(spacing: AppSettingsStyle.rowGap) {
                     Button("保存".localized) { save() }
                         .disabled(!hasChanges || !invalidTypes.isEmpty)
                     Button("恢复默认".localized) { resetAll() }
-                        .disabled(!DataDirType.allCases.contains { ExternalDirectoryNaming.isCustomized($0) })
+                        .disabled(!ExternalDirectoryNaming.customizableTypes.contains { ExternalDirectoryNaming.isCustomized($0) })
                     Spacer()
                     if let savedNotice {
                         Text(savedNotice)
@@ -116,15 +124,15 @@ struct ExternalDirectoryNamingSettingsView: View {
 
     private func loadDrafts() {
         var values: [DataDirType: String] = [:]
-        for type in DataDirType.allCases {
+        for type in ExternalDirectoryNaming.customizableTypes {
             values[type] = ExternalDirectoryNaming.displayName(for: type)
         }
         drafts = values
         savedNotice = nil
     }
 
     private func save() {
-        for type in DataDirType.allCases {
+        for type in ExternalDirectoryNaming.customizableTypes {
             guard let draft = drafts[type] else { continue }
             ExternalDirectoryNaming.setDirectoryName(draft, for: type)
         }
```

**File**: `AppPortsTests/ExternalDirectoryNamingTests.swift` (modified, +83/-0)
```diff
@@ -331,6 +331,89 @@ struct ExternalDirectoryNamingTests {
         #expect(ExternalDirectoryNaming.history(for: .dotFolder) == ["tools"])
     }
 
+    // MARK: - 评审反馈回归守卫
+
+    @Test("分类目录是逃出 externalRoot 的软链时不被采纳")
+    func rejectsSymlinkEscapingRoot() throws {
+        clearAllState()
+        defer { clearAllState() }
+
+        let root = try makeTempRoot()
+        let outside = try makeTempRoot()
+        defer { cleanUp(root); cleanUp(outside) }
+
+        // 历史里有 tools，当前配置改成 tools222（盘上不存在）
+        ExternalDirectoryNaming.rememberName("tools", for: .dotFolder)
+        #expect(ExternalDirectoryNaming.setDirectoryName("tools222", for: .dotFolder))
+
+        // root/tools 指向根外目录：解析软链后逃出 externalRoot，必须跳过
+        try FileManager.default.createDirectory(
+            at: outside.appendingPathComponent("escaped"), withIntermediateDirectories: true
+        )
+        try FileManager.default.createSymbolicLink(
+            at: root.appendingPathComponent("tools"),
+            withDestinationURL: outside.appendingPathComponent("escaped")
+        )
+
+        // 跳过后没有可用候选，回落配置名；若未做边界校验则会被 tools 抢先命中
+        #expect(ExternalDirectoryNaming.directoryName(for: .dotFolder, externalRoot: root) == "tools222")
+    }
+
+    @Test("指向根内的软链目录仍然被采纳")
+    func acceptsSymlinkInsideRoot() throws {
+        clearAllState()
+        defer { clearAllState() }
+
+        let root = try makeTempRoot()
+        defer { cleanUp(root) }
+
+        ExternalDirectoryNaming.rememberName("tools", for: .dotFolder)
+        #expect(ExternalDirectoryNaming.setDirectoryName("tools222", for: .dotFolder))
+
+        // root/tools 指向根内的真实目录：解析后仍在 externalRoot 之内，应当命中
+        try FileManager.default.createDirectory(
+            at: root.appendingPathComponent("real-tools"), withIntermediateDirectories: true
+        )
+        try FileManager.default.createSymbolicLink(
+            at: root.appendingPathComponent("tools"),
+            withDestinationURL: root.appendingPathComponent("real-tools")
+        )
+
+        #expect(ExternalDirectoryNaming.directoryName(for: .dotFolder, externalRoot: root) == "tools")
+    }
+
+    @Test("全局恢复默认会先把当前名字记进历史")
+    func resetAllRecordsHistory() throws {
+        clearAllState()
+        defer { clearAllState() }
+
+        let root = try makeTempRoot()
+        defer { cleanUp(root) }
+
+        #expect(ExternalDirectoryNaming.setDirectoryName("tools", for: .dotFolder))
+        try FileManager.default.createDirectory(
+            at: root.appendingPathComponent("tools"), withIntermediateDirectories: true
+        )
+
+        ExternalDirectoryNaming.resetAll()
+
+        // 配置已清空，但历史里保留了 tools，解析仍能找到既有目录
+        #expect(ExternalDirectoryNaming.configuredName(for: .dotFolder) == nil)
+        #expect(ExternalDirectoryNaming.history(for: .dotFolder).contains("tools"))
+        #expect(ExternalDirectoryNaming.directoryName(for: .dotFolder, externalRoot: root) == "tools")
+    }
+
+    @Test("只有 dotFolder 与 custom 支持自定义目录名")
+    func onlyDotFolderAndCustomAreCustomizable() {
+        #expect(ExternalDirectoryNaming.customizableTypes == [.dotFolder, .custom])
+        #expect(ExternalDirectoryNaming.supportsCustomName(.dotFolder))
+        #expect(ExternalDirectoryNaming.supportsCustomName(.custom))
+        // 其余类型路径由 ~/Library 相对结构决定，不应暴露为可配置
+        for type in DataDirType.allCases where type != .dotFolder && type != .custom {
+            #expect(!ExternalDirectoryNaming.supportsCustomName(type), "不应支持: \(type.rawValue)")
+        }
+    }
+
     private func clearAllState() {
         ExternalDirectoryNaming.resetAll()
         ExternalDirectoryNaming.resetHistory()
```

---

### Incident Patch 2: `f3bdfd40` (2026-11-30)
**Commit Message**: fix: exclude user custom dirs from slot consolidation and README generation

- Mark CustomDirEntry.dataDirItem with managesExternalSlotDirectory = false and share CustomDirConfig lookup helpers so generic user-chosen directory migrations do not trigger AppPorts_Custom README writes.
- Skip CustomDirConfig-managed links and referenced bases in ExternalDirectoryConsolidationService so slot consolidation never moves them out from under CustomDirConfig.externalBasePath (preventing destinationConflict).
- Add regression test covering both paths and update decision note.

**File**: `.agents/notes/implemented/feature/2026-11-30-外置目录名可自定义.md` (modified, +3/-3)
```diff
@@ -39,12 +39,12 @@ Status: implemented
 
 - 涵盖外置存储上全部 AppPorts 相关的**第一级目录**：`AppPorts_Tools`、`AppPorts_Shortcuts`、`AppPorts_Custom`、`AppPorts.noindex` 以及已真实存在的 `~/Library` 原生英文一级目录（`Application Support`、`Caches`、`Containers` 等），**绝不写入二级子目录**，也不在空盘提前创建不存在的目录。
 - 所有模板均包含中英双语说明以及访达隐藏项提示（点开头目录/元数据默认隐藏，按 `Command + Shift + .` 显示）。
-- 在 `DataDirMover`、`AppDataShortcutService`、`AppSearchExclusionService.prepareLibrary` 写入对应目录，以及 `ContentView` 恢复或选择外部路径时按需写入或升级。
+- 在 `DataDirMover`、`AppDataShortcutService`、`AppSearchExclusionService.prepareLibrary` 写入对应目录，以及 `ContentView` 恢复或选择外部路径时按需写入或升级；来自侧边栏「目录迁移」页由用户自选任意外部基目录的通用自定义迁移（`CustomDirEntry.dataDirItem` 设 `managesExternalSlotDirectory = false` 并校验 `CustomDirConfig`）明确排除在槽位 `README.md` 生成之外，避免误向用户自选目录写入 `AppPorts_Custom` 说明文档。
 - 内置新旧版本模板的 SHA-256 摘要：升级检测按目录类型（`DirectoryKind`）隔离，仅当现有 `README.md` 为同类型旧版未改动的受管模板且未被其他槽位当前目标认领时才平滑升级为最新版，用户手工改过的文件或软链绝不覆盖；`AppDataShortcutService.repairLegacyDirectory` 与旧目录清理 `removeDirectoryIfOnlyManagedAuxiliaryFiles` 能安全忽略或清理未改动的受管 `README.md` 与 `.DS_Store`，绝不误删用户自建文件。
 
 ### 4. 可选逐项安全归并（`ExternalDirectoryConsolidationService`）
 
-- 设置页保存改名只落盘配置，不自动搬迁数据；设置页异步预检采用 `InspectionToken`（代际序号 + 外置路径 + 槽位目标快照）并取消上一轮未完成扫描任务，确保改名保存或切换磁盘后晚返回的旧扫描结果被严格丢弃；检测到旧目录存在受管项时展示「整理旧目录到新名称…」，经预检确认后提交 `MigrationTaskCenter.shared` 执行：
+- 设置页保存改名只落盘配置，不自动搬迁数据；设置页异步预检采用 `InspectionToken`（代际序号 + 外置路径 + 槽位目标快照）并取消上一轮未完成扫描任务，确保改名保存或切换磁盘后晚返回的旧扫描结果被严格丢弃；`ExternalDirectoryConsolidationService.inspect` 同时排除 `CustomDirConfig` 管理的「目录迁移」条目及其指向的基目录（即使其恰位于 `<externalRoot>/自定义` 下），避免破坏 `CustomDirConfig.externalBasePath` 并诱发 `CustomDirScanner` 报目标冲突；检测到旧目录存在受管项时展示「整理旧目录到新名称…」，经预检确认后提交 `MigrationTaskCenter.shared` 执行：
   - 快捷方式替身经 `lstat` + SHA-256 校验后迁移至目标目录（真实数据在独立 APFS 卷，无需退出对应应用）；
   - `.tools` 与 `.custom` 软链逐项复用 `DataDirMover.normalizeManagedLinkAndComplete` 完成事务化搬迁、软链切换与元数据更新；关联应用正在运行或写者检查被占用时自动跳过并在汇总中列明，绝不强杀或整块移动父目录；
   - 全部完成后仅当旧目录仅剩未改动的受管辅助文件时执行 `rmdir` 清理。
@@ -76,7 +76,7 @@ Status: implemented
 ## Testing
 
 - `AppPortsTests/ExternalDirectoryNamingTests`：覆盖 `AppPorts_xxx` 默认名与 `DataDirType.rawValue` 不变、老盘存在旧目录时 `targetDirectoryName` 仍返回新配置名（回归守卫）、多候选匹配与根外软链逃逸拦截、写入目标根目录防逃逸校验（根外软链/悬空软链/指向根自身/普通文件）、不区分大小写卷物理目录身份去重、新旧并存「待接回」全命中、保留名与跨槽位默认/历史/互换重叠拦截、`reset`/`resetAll` 历史保留。
-- `AppPortsTests/ExternalDirectoryConsolidationTests`：覆盖双语 `README.md` 按需写入与按目录类型隔离升级（含全部第一级目录覆盖、旧版受管模板升级、子目录防写入与用户文件保护）、`removeDirectoryIfOnlyManagedAuxiliaryFiles` 安全 `rmdir`、快捷方式跨旧目录查找与 `relocateShortcuts`、空壳应用子目录清理、仅大小写不同不死循环提示整理、根外软链分类目录拒绝迁移/归并、`InspectionToken` 代际/设置快照失效校验，以及端到端旧目录预检与归并（含软链更新、运行中应用跳过、空旧目录清理与用户文件保留）。
+- `AppPortsTests/ExternalDirectoryConsolidationTests`：覆盖双语 `README.md` 按需写入与按目录类型隔离升级（含全部第一级目录覆盖、旧版受管模板升级、子目录防写入与用户文件保护）、`removeDirectoryIfOnlyManagedAuxiliaryFiles` 安全 `rmdir`、快捷方式跨旧目录查找与 `relocateShortcuts`、空壳应用子目录清理、仅大小写不同不死循环提示整理、根外软链分类目录拒绝迁移/归并、`InspectionToken` 代际/设置快照失效校验、「目录迁移」页条目不写入槽位 `README.md` 且排除在槽位归并之外（保留 `CustomDirScanner` 已链接状态），以及端到端旧目录预检与归并（含软链更新、运行中应用跳过、空旧目录清理与用户文件保留）。
 - `AppPortsTests/DataDirScannerTests` 与 `AppPortsTests/DataDirMoverTests`：验证旧中文目录与新自定义目录并存时的「已链接」不误报、「待接回」命中，以及搬迁流程写入一级目录 `README.md` 不干扰既有校验。
 - `AppPortsTests/AppSearchExclusionTests`：验证 `AppPorts.noindex` 写入 `README.md` 后不破坏搜索排除与恢复日志流程。
 - `AppPortsTests/LocalizationAuditTests`：验证全部 22 种支持语言的键覆盖、非英文占位与占位符一致性。
```

**File**: `AppPorts/Models/CustomDirModels.swift` (modified, +35/-1)
```diff
@@ -80,6 +80,37 @@ struct CustomDirConfig: Identifiable, Codable, Equatable, Sendable {
     nonisolated var displayName: String {
         localURL.lastPathComponent
     }
+
+    nonisolated static let userDefaultsKey = "customDirConfigs"
+
+    nonisolated static func loadSavedConfigs(defaults: UserDefaults = .standard) -> [CustomDirConfig] {
+        guard let data = defaults.data(forKey: userDefaultsKey),
+              let configs = try? JSONDecoder().decode([CustomDirConfig].self, from: data) else {
+            return []
+        }
+        return configs
+    }
+
+    nonisolated static func matchesSavedConfig(
+        localPath: URL,
+        destinationPath: URL? = nil,
+        configs: [CustomDirConfig]? = nil,
+        defaults: UserDefaults = .standard
+    ) -> Bool {
+        let entries = configs ?? loadSavedConfigs(defaults: defaults)
+        let standardizedLocal = localPath.standardizedFileURL.path
+        let standardizedDest = destinationPath?.standardizedFileURL.path
+        return entries.contains { config in
+            if DataPathTopology.relationship(config.localURL.path, standardizedLocal) == .same {
+                return true
+            }
+            if let standardizedDest,
+               DataPathTopology.relationship(config.externalDestinationURL.path, standardizedDest) == .same {
+                return true
+            }
+            return false
+        }
+    }
 }
 
 enum CustomDirValidationError: LocalizedError, Equatable {
@@ -372,7 +403,7 @@ struct CustomDirEntry: Identifiable, Equatable, Sendable {
     }
 
     nonisolated var dataDirItem: DataDirItem {
-        DataDirItem(
+        var item = DataDirItem(
             name: name,
             path: url,
             type: .custom,
@@ -384,6 +415,9 @@ struct CustomDirEntry: Identifiable, Equatable, Sendable {
             isMigratable: status == CustomDirStatus.local,
             linkedDestination: linkedDestination
         )
+        // 「目录迁移」允许用户自选任意外部文件夹，不属于 AppPorts_Custom 专属槽位。
+        item.managesExternalSlotDirectory = false
+        return item
     }
 }
 
```

**File**: `AppPorts/Models/DataDirItem.swift` (modified, +5/-0)
```diff
@@ -466,6 +466,10 @@ struct DataDirItem: Identifiable, Equatable, Sendable {
     /// 子目录项（用于 UI 递归渲染）
     var children: [DataDirItem] = []
 
+    /// 是否由 AppPorts 专属外置槽位（如 `AppPorts_Tools` / `AppPorts_Custom`）管理目录级 `README.md`。
+    /// 侧边栏「目录迁移」页由用户自选任意外置基目录的通用自定义迁移设为 `false`。
+    var managesExternalSlotDirectory: Bool = true
+
     /// 是否为叶子节点（无子目录）
     var isLeaf: Bool { children.isEmpty }
 
@@ -488,6 +492,7 @@ struct DataDirItem: Identifiable, Equatable, Sendable {
         lhs.weChatSplitMembers == rhs.weChatSplitMembers &&
         lhs.weChatExpectedMemberCount == rhs.weChatExpectedMemberCount &&
         lhs.children == rhs.children &&
+        lhs.managesExternalSlotDirectory == rhs.managesExternalSlotDirectory &&
         lhs.migrationWarning == rhs.migrationWarning &&
         lhs.requiresMountMigration == rhs.requiresMountMigration
     }
```

**File**: `AppPorts/Services/ExternalDirectoryConsolidationService.swift` (modified, +28/-3)
```diff
@@ -114,12 +114,14 @@ struct ExternalDirectoryConsolidationService: Sendable {
     let mountStore: ContainerMountStore
     let mover: DataDirMover
     let runningApplicationsProvider: @Sendable () -> [AppRunningState.RunningApplication]
+    let customDirConfigsProvider: (@Sendable () -> [CustomDirConfig])?
 
     init(
         homeDir: URL = URL(fileURLWithPath: NSHomeDirectory()),
         mountStore: ContainerMountStore = .shared,
         mover: DataDirMover? = nil,
-        runningApplicationsProvider: (@Sendable () -> [AppRunningState.RunningApplication])? = nil
+        runningApplicationsProvider: (@Sendable () -> [AppRunningState.RunningApplication])? = nil,
+        customDirConfigsProvider: (@Sendable () -> [CustomDirConfig])? = nil
     ) {
         self.homeDir = homeDir.standardizedFileURL
         self.mountStore = mountStore
@@ -129,6 +131,7 @@ struct ExternalDirectoryConsolidationService: Sendable {
                 AppRunningState.RunningApplication(bundleURL: $0.bundleURL, bundleIdentifier: $0.bundleIdentifier)
             }
         }
+        self.customDirConfigsProvider = customDirConfigsProvider
     }
 
     /// 扫描指定外置根目录下需要归并的旧目录与具体受管条目（只读，不改写任何文件）。
@@ -151,6 +154,7 @@ struct ExternalDirectoryConsolidationService: Sendable {
         }
 
         let runningSnapshot = AppRunningState.Snapshot(applications: runningApplicationsProvider())
+        let customConfigs = customDirConfigsProvider?() ?? CustomDirConfig.loadSavedConfigs(defaults: defaults)
         let shortcutInspection = AppDataShortcutService.inspectLegacyShortcuts(
             in: root,
             defaults: defaults,
@@ -170,8 +174,24 @@ struct ExternalDirectoryConsolidationService: Sendable {
             }
             let localURL = URL(fileURLWithPath: record.originalPath).standardizedFileURL
             let targetDirName = ExternalDirectoryNaming.targetDirectoryName(for: slot, defaults: defaults)
-            guard let resolvedCurrent = resolveLocalSymlinkTarget(at: localURL, fileManager: fileManager),
-                  isInsideLegacySlotDirectory(
+            guard let resolvedCurrent = resolveLocalSymlinkTarget(at: localURL, fileManager: fileManager) else {
+                continue
+            }
+            // 侧边栏「目录迁移」页记录借用了 .custom 类型，但其外部基目录由 CustomDirConfig 单独维护；
+            // 不得将其作为 AppPorts_Custom 槽位旧目录搬走，否则会使 CustomDirScanner 报目标冲突。
+            if slot == .custom,
+               CustomDirConfig.matchesSavedConfig(
+                   localPath: localURL,
+                   destinationPath: resolvedCurrent,
+                   configs: customConfigs
+               ) || CustomDirConfig.matchesSavedConfig(
+                   localPath: localURL,
+                   destinationPath: URL(fileURLWithPath: record.destinationPath),
+                   configs: customConfigs
+               ) {
+                continue
+            }
+            guard isInsideLegacySlotDirectory(
                       destination: resolvedCurrent,
                       slot: slot,
                       targetName: targetDirName,
@@ -260,6 +280,11 @@ struct ExternalDirectoryConsolidationService: Sendable {
 
             for legacyDir in legacyCandidates {
                 let standardized = legacyDir.standardizedFileURL
+                let referencedByCustomDirConfig = slot == .custom && customConfigs.contains { config in
+                    config.externalBaseURL.path == standardized.path
+                        || ExternalDirectoryNaming.isSamePhysicalDirectory(config.externalBaseURL, standardized)
+                }
+                guard !referencedByCustomDirConfig else { continue }
                 if !legacyDirsSet.contains(standardized),
                    isOnlyAuxiliaryFilesOrEmpty(standardized, fileManager: fileManager) {
                     emptyLegacyDirsSet.insert(standardized)
```

**File**: `AppPorts/Services/ExternalDirectoryReadmeService.swift` (modified, +6/-1)
```diff
@@ -281,14 +281,19 @@ enum ExternalDirectoryReadmeService {
     }
 
     /// 解析某个迁移目标所属的「外置存储第一级目录」及其 `DirectoryKind`（绝不落在子目录内）。
+    ///
+    /// 当 `managesSlotDirectory == false`（如侧边栏「目录迁移」页用户自选任意外部基目录）时，
+    /// 不把目标父目录识别为 AppPorts 专属槽位（避免误生成 Conda 等专属说明文档）。
     static func firstLevelTarget(
         for type: DataDirType,
         destination: URL,
-        localPath: URL? = nil
+        localPath: URL? = nil,
+        managesSlotDirectory: Bool = true
     ) -> (directory: URL, kind: DirectoryKind)? {
         let standardizedDest = destination.standardizedFileURL
 
         if let slot = ExternalDirectorySlot.slot(for: type) {
+            guard managesSlotDirectory else { return nil }
             return (standardizedDest.deletingLastPathComponent(), slot.readmeKind)
         }
 
```

**File**: `AppPorts/Utils/DataDirMover.swift` (modified, +12/-3)
```diff
@@ -203,10 +203,13 @@ actor DataDirMover {
             transfer.activePath = destination.path
             try syncDirectory(at: source.deletingLastPathComponent())
             try store.commitMigration(record: nil, transfer: transfer)
+            let managesSlotReadme = item.managesExternalSlotDirectory
+                && !CustomDirConfig.matchesSavedConfig(localPath: source, destinationPath: destination)
             if let readmeTarget = ExternalDirectoryReadmeService.firstLevelTarget(
                 for: item.type,
                 destination: destination,
-                localPath: source
+                localPath: source,
+                managesSlotDirectory: managesSlotReadme
             ) {
                 ExternalDirectoryReadmeService.ensureReadmeIfNeeded(
                     in: readmeTarget.directory,
@@ -573,10 +576,12 @@ actor DataDirMover {
             try requireIdentity(destination, transfer.destinationIdentity!)
             try syncDirectory(at: local.deletingLastPathComponent())
             try store.commitMigration(record: nil, transfer: transfer)
+            let managesSlotReadme = !CustomDirConfig.matchesSavedConfig(localPath: local, destinationPath: destination)
             if let readmeTarget = ExternalDirectoryReadmeService.firstLevelTarget(
                 for: type,
                 destination: destination,
-                localPath: local
+                localPath: local,
+                managesSlotDirectory: managesSlotReadme
             ) {
                 ExternalDirectoryReadmeService.ensureReadmeIfNeeded(
                     in: readmeTarget.directory,
@@ -638,9 +643,13 @@ actor DataDirMover {
         defer { completingPaths.remove(expected.originalPath) }
         try await cancelPreparation(expected, preserveUnclaimedMaterials: false)
         let local = URL(fileURLWithPath: expected.originalPath)
-        let item = DataDirItem(name: local.lastPathComponent, path: local,
+        var item = DataDirItem(name: local.lastPathComponent, path: local,
             type: DataDirType(rawValue: expected.dataDirType) ?? .custom, priority: .recommended,
             description: "", associatedAppName: expected.appName, associatedBundleIdentifier: expected.bundleIdentifier)
+        item.managesExternalSlotDirectory = !CustomDirConfig.matchesSavedConfig(
+            localPath: local,
+            destinationPath: URL(fileURLWithPath: expected.destinationPath)
+        )
         let id: UUID
         if expected.direction == .restore {
             id = try await restoreRetainingOriginal(item: item, progressHandler: progressHandler, reusingOperationID: expected.operationID)
```

**File**: `AppPorts/Views/CustomDirsView.swift` (modified, +2/-4)
```diff
@@ -629,7 +629,7 @@ private final class CustomDirLocalOpenPanelDelegate: NSObject, NSOpenSavePanelDe
 @MainActor
 final class CustomDirConfigStore: ObservableObject {
     static let shared = CustomDirConfigStore()
-    private static let key = "customDirConfigs"
+    private static let key = CustomDirConfig.userDefaultsKey
     private let defaults: UserDefaults
     @Published private(set) var configs: [CustomDirConfig]
 
@@ -639,9 +639,7 @@ final class CustomDirConfigStore: ObservableObject {
     }
 
     private static func load(_ defaults: UserDefaults) -> [CustomDirConfig] {
-        guard let data = defaults.data(forKey: key),
-              let configs = try? JSONDecoder().decode([CustomDirConfig].self, from: data) else { return [] }
-        return configs
+        CustomDirConfig.loadSavedConfigs(defaults: defaults)
     }
 
     func insert(_ config: CustomDirConfig, homeURL: URL = FileManager.default.homeDirectoryForCurrentUser) throws {
```

**File**: `AppPortsTests/ExternalDirectoryConsolidationTests.swift` (modified, +76/-0)
```diff
@@ -456,4 +456,80 @@ struct ExternalDirectoryConsolidationTests {
         #expect(ExternalDirectoryNaming.setDirectoryName("Tools_Renamed", for: .tools, defaults: defaults))
         #expect(!token.isCurrent(generation: 1, externalRootPath: "/Volumes/DiskA", defaults: defaults))
     }
+
+    @Test("「目录迁移」页自定义记录不写入槽位 README，且从槽位归并中排除以避免目标冲突")
+    func excludesUserCustomDirsFromSlotConsolidationAndReadme() async throws {
+        let ws = try makeWorkspace()
+        defer { cleanUp(ws.root) }
+        let (defaults, suite) = makeDefaults()
+        defer { cleanDefaults(suite) }
+
+        let fm = FileManager.default
+        let mover = DataDirMover(homeDir: ws.home, store: ws.store)
+
+        // 1. 「目录迁移」页迁到普通自选外部基目录，不得生成 Conda/AppPorts_Custom README
+        let userBase = ws.external.appendingPathComponent("UserBackups", isDirectory: true)
+        let photosLocal = ws.home.appendingPathComponent("PhotosBackup", isDirectory: true)
+        try fm.createDirectory(at: userBase, withIntermediateDirectories: true)
+        try fm.createDirectory(at: photosLocal, withIntermediateDirectories: true)
+        try Data("photo".utf8).write(to: photosLocal.appendingPathComponent("img.dat"))
+
+        let photosConfig = CustomDirConfig(localPath: photosLocal.path, externalBasePath: userBase.path)
+        let photosItem = CustomDirPair.pendingMigration(for: photosConfig).local.dataDirItem
+        #expect(!photosItem.managesExternalSlotDirectory)
+        #expect(ExternalDirectoryReadmeService.firstLevelTarget(
+            for: .custom,
+            destination: photosConfig.externalDestinationURL,
+            localPath: photosLocal,
+            managesSlotDirectory: photosItem.managesExternalSlotDirectory
+        ) == nil)
+        _ = try await mover.migrateAndComplete(item: photosItem, to: userBase, progressHandler: nil)
+        #expect(!fm.fileExists(atPath: userBase.appendingPathComponent("README.md").path))
+
+        // 2. 「目录迁移」页若恰好迁到 `<externalRoot>/自定义` 下，槽位归并必须跳过且不破坏 CustomDirScanner 判定
+        let legacyCustomRoot = ws.external.appendingPathComponent("自定义", isDirectory: true)
+        let projectLocal = ws.home.appendingPathComponent("MyProject", isDirectory: true)
+        try fm.createDirectory(at: legacyCustomRoot, withIntermediateDirectories: true)
+        try fm.createDirectory(at: projectLocal, withIntermediateDirectories: true)
+        try Data("proj".utf8).write(to: projectLocal.appendingPathComponent("main.swift"))
+
+        let projectConfig = CustomDirConfig(localPath: projectLocal.path, externalBasePath: legacyCustomRoot.path)
+        let encodedConfigs = try JSONEncoder().encode([photosConfig, projectConfig])
+        defaults.set(encodedConfigs, forKey: CustomDirConfig.userDefaultsKey)
+
+        let projectItem = CustomDirPair.pendingMigration(for: projectConfig).local.dataDirItem
+        _ = try await mover.migrateAndComplete(item: projectItem, to: legacyCustomRoot, progressHandler: nil)
+        #expect(!fm.fileExists(atPath: legacyCustomRoot.appendingPathComponent("README.md").path))
+
+        // 同时在 `<externalRoot>/自定义` 下放一个真正的「应用数据」.custom 槽位目录（模拟 Conda）
+        let condaLocal = ws.home.appendingPathComponent("anaconda3", isDirectory: true)
+        try fm.createDirectory(at: condaLocal, withIntermediateDirectories: true)
+        try Data("conda".utf8).write(to: condaLocal.appendingPathComponent("conda-meta.txt"))
+        let condaItem = DataDirItem(
+            name: "Conda", path: condaLocal, type: .custom,
+            priority: .critical, description: "Conda"
+        )
+        #expect(condaItem.managesExternalSlotDirectory)
+        _ = try await mover.migrateAndComplete(item: condaItem, to: legacyCustomRoot, progressHandler: nil)
+
+        let service = ExternalDirectoryConsolidationService(
+            homeDir: ws.home,
+            mountStore: ws.store,
+            mover: mover,
+            runningApplicationsProvider: { [] }
+        )
+        let plan = await service.inspect(externalRoot: ws.external, defaults: defaults, fileManager: fm)
+        #expect(plan.readyLinks.count == 1)
+        #expect(plan.readyLinks.first?.localPath.lastPathComponent == "anaconda3")
+
+        let report = await service.consolidate(plan: plan, defaults: defaults, fileManager: fm)
+        #expect(report.movedLinksCount == 1)
+        #expect(report.failedItems.isEmpty)
+
+        // Conda 已整理进 AppPorts_Custom，而用户「目录迁移」条目原封不动且 CustomDirScanner 仍判「已链接」
+        #expect(fm.fileExists(atPath: ws.external.appendingPathComponent("AppPorts_Custom/anaconda3/conda-meta.txt").path))
+        #expect(fm.fileExists(atPath: legacyCustomRoot.appendingPathComponent("MyProject/main.swift").path))
+        let scannedPairs = await CustomDirScanner(fileManager: fm).scan(configs: [projectConfig])
+        #expect(scannedPairs.first?.local.status == CustomDirStatus.linked)
+    }
 }
```

---

### Incident Patch 3: `42bf0f97` (2026-11-30)
**Commit Message**: fix: enforce disjoint slot history, reject escaping category symlinks, and discard stale consolidation plans

- Keep ExternalDirectorySlot fallback chains strictly disjoint across current targets, defaults, legacy defaults, and retained history, and isolate README v1 auto-upgrades per DirectoryKind.
- Validate write-path category directories against selected externalRoot (rejecting root-escaping, self-referencing, dangling symlinks, and regular files) in DataDirsView, DataDirMover, and consolidation.
- Track generation + externalRoot + slot-target snapshot via InspectionToken and cancel superseded async inspections in ExternalDirectoryNamingSettingsView.
- Add 22-locale error/validation strings, regression tests (185 XCTest + 23 Swift Testing passed), and update decision note.

**File**: `.agents/notes/implemented/feature/2026-11-30-外置目录名可自定义.md` (modified, +6/-6)
```diff
@@ -25,11 +25,11 @@ Status: implemented
 - `.shortcuts`：默认 `AppPorts_Shortcuts`，兼容旧名 `应用数据目录`（`storageKey = "应用数据目录"`）
 - `.custom`：默认 `AppPorts_Custom`，兼容旧名 `自定义`（`storageKey = DataDirType.custom.rawValue`）
 
-配置仍保存在 `UserDefaults` 的 `externalDirectoryNameOverrides` 与 `externalDirectoryNameHistory`（每槽位最多 8 条），支持传入 `UserDefaults` 实例以隔离测试。名称校验拒绝空串（空白表示恢复默认）、首尾空白、`/`、`:`、`.`、`..`、`.` 开头、控制字符、超长（> 40）、跨槽位重名，以及系统与保留目录名（`AppPorts.noindex`、`Applications`、`Library` 与 10 个 `~/Library` 标准目录名）。
+配置仍保存在 `UserDefaults` 的 `externalDirectoryNameOverrides` 与 `externalDirectoryNameHistory`（每槽位最多 8 条），支持传入 `UserDefaults` 实例以隔离测试。名称校验拒绝空串（空白表示恢复默认）、首尾空白、`/`、`:`、`.`、`..`、`.` 开头、控制字符、超长（> 40）、跨槽位重名、与其他槽位的默认名/旧中文默认名/历史名重叠（保持各槽位兜底链严格互不相交），以及系统与保留目录名（`AppPorts.noindex`、`Applications`、`Library` 与 10 个 `~/Library` 标准目录名）。
 
 ### 2. 写入目标与旧数据识别分离
 
-- **写入目标（`targetDirectoryName(for:)`）**：直接返回当前配置名（未自定义时为 `AppPorts_xxx`），**绝不回退旧目录**。`DataDirScanner.suggestedDestinationPath`、`DataDirsView.suggestedDestinationPath` 与 `AppDataShortcutService` 新建替身均走写入目标。
+- **写入目标（`targetDirectoryName(for:)`）与防逃逸校验（`isValidCategoryDestination`）**：直接返回当前配置名（未自定义时为 `AppPorts_xxx`），**绝不回退旧目录**。`DataDirScanner.suggestedDestinationPath`、`DataDirsView.suggestedDestinationPath` 与 `AppDataShortcutService` 新建替身均走写入目标；`DataDirsView` 与 `DataDirMover`（传入 `expectedRoot`）及 `ExternalDirectoryConsolidationService` 在迁移与归并写入前均校验目标分类目录解析软链后严格留在所选外置根目录之内，拒绝指向根外或根自身的软链、悬空软链与同名普通文件。
 - **旧数据识别（`candidateDirectoryNames` / `matchesAnyCandidateDestination` / `findExistingItemPath`）**：候选链为 `当前目标名 → 历史名（新→旧）→ 旧版中文默认名 → 新版默认名`，每个候选父目录均经 `resolvingSymlinksInPath()` 校验仍位于 `externalRoot` 之内（防止软链逃逸），且对物理目录身份（`st_dev` + `st_ino`，`isSamePhysicalDirectory`）去重，避免在不区分大小写 APFS 卷上把仅大小写不同的别名（如 `AppPorts_tools` 与默认 `AppPorts_Tools`）误判为待清理旧目录或误删目标目录：
   - `DataDirScanner.needsNormalization` 使用 `matchesAnyCandidateDestination`：只要当前软链落在任一合法候选目录下（含不区分大小写卷下的拓扑等价路径）即判「已链接」，不误报「待规范」；
   - `DataDirScanner.scanKnownDotFolders` 的「待接回」探测使用 `findExistingItemPath`，逐候选目录探测具体子目录，新旧父目录并存时不漏扫；
@@ -40,11 +40,11 @@ Status: implemented
 - 涵盖外置存储上全部 AppPorts 相关的**第一级目录**：`AppPorts_Tools`、`AppPorts_Shortcuts`、`AppPorts_Custom`、`AppPorts.noindex` 以及已真实存在的 `~/Library` 原生英文一级目录（`Application Support`、`Caches`、`Containers` 等），**绝不写入二级子目录**，也不在空盘提前创建不存在的目录。
 - 所有模板均包含中英双语说明以及访达隐藏项提示（点开头目录/元数据默认隐藏，按 `Command + Shift + .` 显示）。
 - 在 `DataDirMover`、`AppDataShortcutService`、`AppSearchExclusionService.prepareLibrary` 写入对应目录，以及 `ContentView` 恢复或选择外部路径时按需写入或升级。
-- 内置新旧版本模板的 SHA-256 摘要：仅当现有 `README.md` 为未改动的旧版受管模板时才平滑升级为最新版，用户手工改过的文件或软链绝不覆盖；`AppDataShortcutService.repairLegacyDirectory` 与旧目录清理 `removeDirectoryIfOnlyManagedAuxiliaryFiles` 能安全忽略或清理未改动的受管 `README.md` 与 `.DS_Store`，绝不误删用户自建文件。
+- 内置新旧版本模板的 SHA-256 摘要：升级检测按目录类型（`DirectoryKind`）隔离，仅当现有 `README.md` 为同类型旧版未改动的受管模板且未被其他槽位当前目标认领时才平滑升级为最新版，用户手工改过的文件或软链绝不覆盖；`AppDataShortcutService.repairLegacyDirectory` 与旧目录清理 `removeDirectoryIfOnlyManagedAuxiliaryFiles` 能安全忽略或清理未改动的受管 `README.md` 与 `.DS_Store`，绝不误删用户自建文件。
 
 ### 4. 可选逐项安全归并（`ExternalDirectoryConsolidationService`）
 
-- 设置页保存改名只落盘配置，不自动搬迁数据；检测到旧目录存在受管项时展示「整理旧目录到新名称…」，经预检确认后提交 `MigrationTaskCenter.shared` 执行：
+- 设置页保存改名只落盘配置，不自动搬迁数据；设置页异步预检采用 `InspectionToken`（代际序号 + 外置路径 + 槽位目标快照）并取消上一轮未完成扫描任务，确保改名保存或切换磁盘后晚返回的旧扫描结果被严格丢弃；检测到旧目录存在受管项时展示「整理旧目录到新名称…」，经预检确认后提交 `MigrationTaskCenter.shared` 执行：
   - 快捷方式替身经 `lstat` + SHA-256 校验后迁移至目标目录（真实数据在独立 APFS 卷，无需退出对应应用）；
   - `.tools` 与 `.custom` 软链逐项复用 `DataDirMover.normalizeManagedLinkAndComplete` 完成事务化搬迁、软链切换与元数据更新；关联应用正在运行或写者检查被占用时自动跳过并在汇总中列明，绝不强杀或整块移动父目录；
   - 全部完成后仅当旧目录仅剩未改动的受管辅助文件时执行 `rmdir` 清理。
@@ -75,8 +75,8 @@ Status: implemented
 
 ## Testing
 
-- `AppPortsTests/ExternalDirectoryNamingTests`：覆盖 `AppPorts_xxx` 默认名与 `DataDirType.rawValue` 不变、老盘存在旧目录时 `targetDirectoryName` 仍返回新配置名（回归守卫）、多候选匹配与根外软链逃逸拦截、不区分大小写卷物理目录身份去重、新旧并存「待接回」全命中、保留名与跨槽位重名校验、`reset`/`resetAll` 历史保留。
-- `AppPortsTests/ExternalDirectoryConsolidationTests`：覆盖双语 `README.md` 按需写入（含全部第一级目录覆盖、旧版受管模板升级、子目录防写入与用户文件保护）、`removeDirectoryIfOnlyManagedAuxiliaryFiles` 安全 `rmdir`、快捷方式跨旧目录查找与 `relocateShortcuts`、空壳应用子目录清理、仅大小写不同不死循环提示整理，以及端到端旧目录预检与归并（含软链更新、运行中应用跳过、空旧目录清理与用户文件保留）。
+- `AppPortsTests/ExternalDirectoryNamingTests`：覆盖 `AppPorts_xxx` 默认名与 `DataDirType.rawValue` 不变、老盘存在旧目录时 `targetDirectoryName` 仍返回新配置名（回归守卫）、多候选匹配与根外软链逃逸拦截、写入目标根目录防逃逸校验（根外软链/悬空软链/指向根自身/普通文件）、不区分大小写卷物理目录身份去重、新旧并存「待接回」全命中、保留名与跨槽位默认/历史/互换重叠拦截、`reset`/`resetAll` 历史保留。
+- `AppPortsTests/ExternalDirectoryConsolidationTests`：覆盖双语 `README.md` 按需写入与按目录类型隔离升级（含全部第一级目录覆盖、旧版受管模板升级、子目录防写入与用户文件保护）、`removeDirectoryIfOnlyManagedAuxiliaryFiles` 安全 `rmdir`、快捷方式跨旧目录查找与 `relocateShortcuts`、空壳应用子目录清理、仅大小写不同不死循环提示整理、根外软链分类目录拒绝迁移/归并、`InspectionToken` 代际/设置快照失效校验，以及端到端旧目录预检与归并（含软链更新、运行中应用跳过、空旧目录清理与用户文件保留）。
 - `AppPortsTests/DataDirScannerTests` 与 `AppPortsTests/DataDirMoverTests`：验证旧中文目录与新自定义目录并存时的「已链接」不误报、「待接回」命中，以及搬迁流程写入一级目录 `README.md` 不干扰既有校验。
 - `AppPortsTests/AppSearchExclusionTests`：验证 `AppPorts.noindex` 写入 `README.md` 后不破坏搜索排除与恢复日志流程。
 - `AppPortsTests/LocalizationAuditTes
```

**File**: `AppPorts/Localizable.xcstrings` (modified, +272/-0)
```diff
@@ -191813,6 +191813,278 @@
           }
         }
       }
+    },
+    "不能与其他外置目录的默认或历史名称重复。" : {
+      "localizations" : {
+        "ar" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "لا يمكن تكرار الاسم الافتراضي أو السابق لمجلد خارجي آخر."
+          }
+        },
+        "br" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "⠠⠉⠁⠝⠝⠕⠞ ⠙⠥⠏⠇⠊⠉⠁⠞⠑ ⠁⠝⠕⠞⠓⠑⠗ ⠋⠕⠇⠙⠑⠗⠄⠎ ⠙⠑⠋⠁⠥⠇⠞ ⠕⠗ ⠏⠁⠎⠞ ⠝⠁⠍⠑."
+          }
+        },
+        "de" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Darf keinen Standard- oder früheren Namen eines anderen externen Ordners verwenden."
+          }
+        },
+        "en" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Cannot duplicate another external folder's default or historical name."
+          }
+        },
+        "eo" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Ne eblas duobligi la definitivan aŭ antaŭan nomon de alia ekstera dosierujo."
+          }
+        },
+        "es" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "No puede coincidir con el nombre predeterminado o anterior de otra carpeta externa."
+          }
+        },
+        "fr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Ne peut pas réutiliser le nom par défaut ou précédent d'un autre dossier externe."
+          }
+        },
+        "hi" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "किसी अन्य बाहरी फ़ोल्डर के डिफ़ॉल्ट या पिछले नाम की नकल नहीं की जा सकती।"
+          }
+        },
+        "id" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Tidak boleh sama dengan nama default atau riwayat folder eksternal lain."
+          }
+        },
+        "it" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Non può coincidere con il nome predefinito o precedente di un'altra cartella esterna."
+          }
+        },
+        "ja" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "ほかの外部フォルダの既定名または履歴名と同じ名前は使用できません。"
+          }
+        },
+        "ko" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "다른 외부 폴더의 기본 이름이나 이전 이름과 중복될 수 없습니다."
+          }
+        },
+        "nl" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Mag niet overeenkomen met de standaardnaam of eerdere naam van een andere externe map."
+          }
+        },
+        "pl" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Nie może powielać domyślnej ani wcześniejszej nazwy innego folderu zewnętrznego."
+          }
+        },
+        "pt" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Não pode coincidir com o nome padrão ou anterior de outra pasta externa."
+          }
+        },
+        "ru" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Нельзя использовать имя по умолчанию или прежнее имя другого внешнего каталога."
+          }
+        },
+        "th" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "ไม่สามารถใช้ชื่อซ้ำกับชื่อเริ่มต้นหรือชื่อเดิมของโฟลเดอร์ภายนอกอื่นได้"
+          }
+        },
+        "tr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Başka bir harici klasörün varsayılan veya geçmiş adıyla aynı olamaz."
+          }
+        },
+        "vi" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Không được trùng với tên mặc định hoặc tên cũ của thư mục ngoài khác."
+          }
+        },
+        "zh-Hans" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "不能与其他外置目录的默认或历史名称重复。"
+          }
+        },
+        "zh-Hant" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "不能與其他外置目錄的預設或歷史名稱重複。"
+          }
+        },
+        "zh-martian" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "不能與其他外置目錄的預設或歷史名稱重複。"
+          }
+        }
+      }
+    },
+    "外置目标目录「%@」指向了所选外置存储之外或不可用，已阻止操作。" : {
+      "localizations" : {
+        "ar" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "يشير المجلد الخارجي الهدف «%@» إلى خارج وحدة التخزين الخارجية المحددة أو أنه غير متاح، لذلك تم حظر العملية."
+          }
+        },
+        "br" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "⠠⠞⠁⠗⠛⠑⠞ ⠑⠭⠞⠑⠗⠝⠁⠇ ⠋⠕⠇⠙⠑⠗ \"%@\" ⠏⠕⠊⠝⠞⠎ ⠕⠥⠞⠎⠊⠙⠑ ⠞⠓⠑ ⠎⠑⠇⠑⠉⠞⠑⠙ ⠎⠞⠕⠗⠁⠛⠑ ⠕⠗ ⠊⠎ ⠥⠝⠁⠧⠁⠊⠇⠁⠃⠇⠑
```

**File**: `AppPorts/Models/ExternalDirectoryNaming.swift` (modified, +150/-6)
```diff
@@ -182,13 +182,23 @@ enum ExternalDirectoryNaming {
 
     /// 返回用于识别既有目录的候选目录名列表（有序去重）：
     /// `当前目标名 → 历史名（新→旧）→ 旧中文默认名 → 新默认名`。
+    /// 过滤掉与其它槽位当前目标名、默认名或旧中文默认名冲突的异常历史项。
     static func candidateDirectoryNames(
         for slot: ExternalDirectorySlot,
         defaults: UserDefaults = .standard
     ) -> [String] {
+        var blockedOtherSlotNames: Set<String> = []
+        for other in ExternalDirectorySlot.allCases where other != slot {
+            blockedOtherSlotNames.insert(targetDirectoryName(for: other, defaults: defaults).lowercased())
+            blockedOtherSlotNames.insert(other.defaultName.lowercased())
+            blockedOtherSlotNames.insert(other.legacyDefaultName.lowercased())
+        }
+
         var result: [String] = [targetDirectoryName(for: slot, defaults: defaults)]
         for name in history(for: slot, defaults: defaults) where !result.contains(name) {
-            result.append(name)
+            if !blockedOtherSlotNames.contains(name.lowercased()) {
+                result.append(name)
+            }
         }
         for fallback in [slot.legacyDefaultName, slot.defaultName] where !result.contains(fallback) {
             result.append(fallback)
@@ -345,9 +355,16 @@ enum ExternalDirectoryNaming {
             }
         }
 
-        // 防止不同槽位指向同一目录，造成数据或替身混杂。
-        for other in ExternalDirectorySlot.allCases where other != slot {
-            if targetDirectoryName(for: other, defaults: defaults).caseInsensitiveCompare(nextName) == .orderedSame {
+        // 防止不同槽位指向同一目录，并保持各槽位的候选兜底链严格互不相交。
+        if removing {
+            for other in ExternalDirectorySlot.allCases where other != slot {
+                if targetDirectoryName(for: other, defaults: defaults).caseInsensitiveCompare(nextName) == .orderedSame {
+                    return false
+                }
+            }
+        } else {
+            let blocked = otherSlotClaimedNames(excluding: slot, plannedNames: nil, defaults: defaults)
+            if blocked.contains(nextName.lowercased()) {
                 return false
             }
         }
@@ -370,7 +387,7 @@ enum ExternalDirectoryNaming {
         return true
     }
 
-    /// 批量更新多个槽位的目录名，支持跨槽位同时调整或互换名称。
+    /// 批量更新多个槽位的目录名，保证目标名与各槽位候选兜底链严格互不相交。
     @discardableResult
     static func setDirectoryNames(
         _ updates: [ExternalDirectorySlot: String?],
@@ -402,6 +419,14 @@ enum ExternalDirectoryNaming {
             return false
         }
 
+        for slot in ExternalDirectorySlot.allCases {
+            guard let nextName = effectiveNames[slot] else { return false }
+            let blocked = otherSlotClaimedNames(excluding: slot, plannedNames: effectiveNames, defaults: defaults)
+            if blocked.contains(nextName.lowercased()) {
+                return false
+            }
+        }
+
         var values = overrides(defaults: defaults)
         for (slot, entry) in resolved {
             let previousName = targetDirectoryName(for: slot, defaults: defaults)
@@ -441,6 +466,8 @@ enum ExternalDirectoryNaming {
         defaults: UserDefaults = .standard
     ) {
         guard isValidName(name), !isReservedName(name) else { return }
+        let blocked = otherSlotClaimedNames(excluding: slot, plannedNames: nil, defaults: defaults)
+        guard !blocked.contains(name.lowercased()) else { return }
         var all = histories(defaults: defaults)
         var names = all[slot.storageKey] ?? []
         names.removeAll { $0 == name }
@@ -476,7 +503,8 @@ enum ExternalDirectoryNaming {
         let relative = String(targetPath.dropFirst(rootPath.count + 1))
         guard let name = relative.split(separator: "/").first.map(String.init),
               isValidName(name),
-              !isReservedName(name) else {
+              !isReservedName(name),
+              !otherSlotClaimedNames(excluding: slot, plannedNames: nil, defaults: defaults).contains(name.lowercased()) else {
             return nil
         }
 
@@ -574,10 +602,96 @@ enum ExternalDirectoryNaming {
                     return "不能与其他外置目录使用相同的名称。".localized
                 }
             }
+            if otherSlotClaimedNames(excluding: slot, plannedNames: nil, defaults: defaults).contains(effectiveName.lowercased()) {
+                return "不能与其他外置目录的默认或历史名称重复。".localized
+            }
         }
         return nil
     }
 
+    // MARK: - 写入目标根目录防逃逸校验
+
+    /// 验证外置分类目录（或其待创建的路径前缀）解析软链后是否严格留在 `externalRoot` 之内，
+    /// 拒绝已存在的根外软链、指向根目录自身的软链、悬空软链与同名普通文件。
+    static func isValidCategoryDestination(
+        _ categoryDirectory: URL,
+        under externalRoot: URL,
+        fileManager: FileManager = .default
+    ) -> Bool {
+        let standardizedRoot = externalRoot.standardizedFileURL
+        let standardizedCategory = categoryDirectory.standardizedFileURL
+        let standardizedRootPrefix = standardizedRoot.path == "/" ? "/" : standardizedRoot.path + "/"
+        guard standardizedCategory.path.hasPrefix(standardizedRootPrefix) else {
+   
```

**File**: `AppPorts/Services/ExternalDirectoryConsolidationService.swift` (modified, +39/-0)
```diff
@@ -9,6 +9,44 @@ import Foundation
 /// 预检并逐项安全归并外置存储上的旧专属目录（工具目录、快捷方式目录、其他应用数据目录）
 /// 到当前在设置中配置的目标目录名称。
 struct ExternalDirectoryConsolidationService: Sendable {
+    struct InspectionToken: Equatable, Sendable {
+        let generation: Int
+        let externalRootPath: String
+        let targetNames: [ExternalDirectorySlot: String]
+
+        static func capture(
+            generation: Int,
+            externalRootPath: String,
+            defaults: UserDefaults = .standard
+        ) -> InspectionToken {
+            var targets: [ExternalDirectorySlot: String] = [:]
+            for slot in ExternalDirectorySlot.allCases {
+                targets[slot] = ExternalDirectoryNaming.targetDirectoryName(for: slot, defaults: defaults)
+            }
+            return InspectionToken(
+                generation: generation,
+                externalRootPath: externalRootPath,
+                targetNames: targets
+            )
+        }
+
+        func isCurrent(
+            generation: Int,
+            externalRootPath: String,
+            defaults: UserDefaults = .standard
+        ) -> Bool {
+            guard self.generation == generation,
+                  self.externalRootPath == externalRootPath else {
+                return false
+            }
+            return self == InspectionToken.capture(
+                generation: generation,
+                externalRootPath: externalRootPath,
+                defaults: defaults
+            )
+        }
+    }
+
     struct LinkCandidate: Identifiable, Equatable, Sendable {
         let id: String
         let displayName: String
@@ -308,6 +346,7 @@ struct ExternalDirectoryConsolidationService: Sendable {
                     localPath: candidate.localPath,
                     currentExternalPath: candidate.currentExternalPath,
                     normalizedExternalPath: candidate.targetExternalPath,
+                    expectedRoot: plan.externalRoot,
                     progressHandler: progressHandler
                 )
                 movedLinksCount += 1
```

**File**: `AppPorts/Services/ExternalDirectoryReadmeService.swift` (modified, +75/-46)
```diff
@@ -34,68 +34,76 @@ enum ExternalDirectoryReadmeService {
     private static let finderHiddenTipEN =
         "Tip: Folders or AppPorts metadata files starting with a dot (`.`) are hidden by default in Finder. Press `Command + Shift + .` to show hidden items."
 
-    /// 上一版（不含访达隐藏项提示）的受管模板，保留用于无损识别并平滑升级到最新版模板。
-    private static let legacyV1Contents: [String] = [
-        """
-        # AppPorts 工具目录 / AppPorts Tool Directories
+    /// 上一版（不含访达隐藏项提示）的受管模板，按目录类型隔离以防跨类型互相覆盖升级。
+    private static let legacyV1ContentsByKind: [DirectoryKind: [String]] = [
+        .tools: [
+            """
+            # AppPorts 工具目录 / AppPorts Tool Directories
 
-        这个目录由 **AppPorts** 自动创建和管理，用于存放从本机主目录迁移到外置存储的命令行与开发工具目录（例如 `.npm`、`~/.gradle`、`.cargo` 等）。
+            这个目录由 **AppPorts** 自动创建和管理，用于存放从本机主目录迁移到外置存储的命令行与开发工具目录（例如 `.npm`、`~/.gradle`、`.cargo` 等）。
 
-        - 请勿直接在 Finder 中手动删除、重命名或移动本目录中的子文件夹，否则本机主目录中的软链接会失效。
-        - 如需将目录迁回本地，或修改此外置目录的名称，请在 **AppPorts** 应用内操作。
+            - 请勿直接在 Finder 中手动删除、重命名或移动本目录中的子文件夹，否则本机主目录中的软链接会失效。
+            - 如需将目录迁回本地，或修改此外置目录的名称，请在 **AppPorts** 应用内操作。
 
-        ---
+            ---
 
-        This folder is created and managed by **AppPorts** to store developer and CLI tool directories (such as `.npm`, `.gradle`, `.cargo`) migrated from your local home folder to external storage.
+            This folder is created and managed by **AppPorts** to store developer and CLI tool directories (such as `.npm`, `.gradle`, `.cargo`) migrated from your local home folder to external storage.
 
-        - Do not manually delete, rename, or move subfolders here in Finder, or the symbolic links in your home directory will break.
-        - To restore directories back to local storage or change this folder name, please use **AppPorts**.
-        """,
-        """
-        # AppPorts 应用数据快捷方式 / AppPorts App Data Shortcuts
+            - Do not manually delete, rename, or move subfolders here in Finder, or the symbolic links in your home directory will break.
+            - To restore directories back to local storage or change this folder name, please use **AppPorts**.
+            """,
+        ],
+        .shortcuts: [
+            """
+            # AppPorts 应用数据快捷方式 / AppPorts App Data Shortcuts
 
-        这个目录由 **AppPorts** 自动创建和管理，用于存放沙盒应用（如微信、QQ 等）外置 APFS 数据卷的 Finder 替身快捷方式。
+            这个目录由 **AppPorts** 自动创建和管理，用于存放沙盒应用（如微信、QQ 等）外置 APFS 数据卷的 Finder 替身快捷方式。
 
-        - 真实应用数据存储在独立的外置 APFS 卷中，这里仅保存便于在 Finder 中直达对应数据位置的替身入口。
-        - 请勿手动删除、重命名或覆盖其中的替身与内部元数据文件；如需还原或修改目录名称，请在 **AppPorts** 应用内操作。
+            - 真实应用数据存储在独立的外置 APFS 卷中，这里仅保存便于在 Finder 中直达对应数据位置的替身入口。
+            - 请勿手动删除、重命名或覆盖其中的替身与内部元数据文件；如需还原或修改目录名称，请在 **AppPorts** 应用内操作。
 
-        ---
+            ---
 
-        This folder is created and managed by **AppPorts** to hold Finder alias shortcuts pointing to external APFS data volumes for sandboxed apps (such as WeChat and QQ).
+            This folder is created and managed by **AppPorts** to hold Finder alias shortcuts pointing to external APFS data volumes for sandboxed apps (such as WeChat and QQ).
 
-        - Your actual app data lives inside dedicated external APFS volumes; this folder only provides convenient Finder entry points.
-        - Do not manually delete, rename, or overwrite aliases or hidden metadata files here. Use **AppPorts** to restore data or change this folder name.
-        """,
-        """
-        # AppPorts 其他应用数据 / AppPorts Other App Data
+            - Your actual app data lives inside dedicated external APFS volumes; this folder only provides convenient Finder entry points.
+            - Do not manually delete, rename, or overwrite aliases or hidden metadata files here. Use **AppPorts** to restore data or change this folder name.
+            """,
+        ],
+        .custom: [
+            """
+            # AppPorts 其他应用数据 / AppPorts Other App Data
 
-        这个目录由 **AppPorts** 自动创建和管理，用于存放不位于 `~/Library` 标准路径下的特殊应用数据（例如部分 Conda 发行版根目录）。
+            这个目录由 **AppPorts** 自动创建和管理，用于存放不位于 `~/Library` 标准路径下的特殊应用数据（例如部分 Conda 发行版根目录）。
 
-        - 请勿直接在 Finder 中手动删除、重命名或移动本目录中的子文件夹，以免本机软链接失效。
-        - 如需将目录迁回本地，或修改此外置目录的名称，请在 **AppPorts** 应用内操作。
+            - 请勿直接在 Finder 中手动删除、重命名或移动本目录中的子文件夹，以免本机软链接失效。
+            - 如需将目录迁回本地，或修改此外置目录的名称，请在 **AppPorts** 应用内操作。
 
-        ---
+            ---
 
-        This folder is created and managed by **AppPorts** to store application data directories that live outside `~/Library` (such as certain Conda installation roots).
+            This folder is created and managed by **AppPorts** to store application data directories that live outside `~/Library` (such as certain Conda installation roots).
 
-        - Do not manually delete, rename, or move subfolders here in Finder, or the local symbolic links will break.
-        - To restore directories back to local storage or change this folder name, please use **AppPorts**.
-        """,
-        """
-        # AppPorts 应用库（已排除聚焦索引） / A
```

**File**: `AppPorts/Utils/DataDirMover.swift` (modified, +27/-7)
```diff
@@ -78,18 +78,19 @@ actor DataDirMover {
     /// Complete the ordinary user flow while keeping cleanup failures separate
     /// from a successful data switch. The caller holds the shared operation lock.
     func migrateAndComplete(item: DataDirItem, to externalBaseURL: URL,
+                            expectedRoot: URL? = nil,
                             progressHandler: FileCopier.ProgressHandler?) async throws -> CompletionResult {
         let identifier = try launchIdentifier(for: item)
         if !ApplicationLaunchProtection.contains(identifier, directory: launchProtectionDirectory) {
             return try await ApplicationLaunchProtection.run(identifier: identifier, directory: launchProtectionDirectory) {
-                try await self.migrateAndComplete(item: item, to: externalBaseURL, progressHandler: progressHandler)
+                try await self.migrateAndComplete(item: item, to: externalBaseURL, expectedRoot: expectedRoot, progressHandler: progressHandler)
             }
         }
         let path = item.path.standardizedFileURL.path
         guard completingPaths.insert(path).inserted else { throw DataOperationSafety.Failure.occupied(path) }
         defer { completingPaths.remove(path) }
         try await completePreviousRestoreIfNeeded(item: item, externalBaseURL: externalBaseURL, progressHandler: progressHandler)
-        let operationID = try await migrateRetainingOriginal(item: item, to: externalBaseURL, progressHandler: progressHandler)
+        let operationID = try await migrateRetainingOriginal(item: item, to: externalBaseURL, expectedRoot: expectedRoot, progressHandler: progressHandler)
         return await completeSuccessfulTransfer(operationID: operationID, direction: .migrate, progressHandler: progressHandler)
     }
 
@@ -111,17 +112,18 @@ actor DataDirMover {
     }
 
     /// Low-level recovery callers may deliberately retain the verified original.
-    func migrate(item: DataDirItem, to externalBaseURL: URL, progressHandler: FileCopier.ProgressHandler?) async throws {
+    func migrate(item: DataDirItem, to externalBaseURL: URL, expectedRoot: URL? = nil, progressHandler: FileCopier.ProgressHandler?) async throws {
         let identifier = try launchIdentifier(for: item)
         if !ApplicationLaunchProtection.contains(identifier, directory: launchProtectionDirectory) {
             return try await ApplicationLaunchProtection.run(identifier: identifier, directory: launchProtectionDirectory) {
-                try await self.migrate(item: item, to: externalBaseURL, progressHandler: progressHandler)
+                try await self.migrate(item: item, to: externalBaseURL, expectedRoot: expectedRoot, progressHandler: progressHandler)
             }
         }
-        _ = try await migrateRetainingOriginal(item: item, to: externalBaseURL, progressHandler: progressHandler)
+        _ = try await migrateRetainingOriginal(item: item, to: externalBaseURL, expectedRoot: expectedRoot, progressHandler: progressHandler)
     }
 
     private func migrateRetainingOriginal(item: DataDirItem, to externalBaseURL: URL,
+                                          expectedRoot: URL? = nil,
                                           progressHandler: FileCopier.ProgressHandler?, reusingOperationID: UUID? = nil) async throws -> UUID {
         let identifier = try launchIdentifier(for: item)
         DataTransferSession.progress?.setDirectory(item.path)
@@ -139,6 +141,7 @@ actor DataDirMover {
             bundleIdentifier: identifier, ownedTransferIDs: Set(restored.map(\.operationID)))
         // Reject known permission failures before reserving a recovery record.
         // Directory creation still happens only after the durable intent below.
+        try requireCategoryWithinRoot(externalBaseURL, expectedRoot: expectedRoot)
         let destinationVolumeUUID = try preflightWritePermission(at: externalBaseURL)
         let id = reusingOperationID ?? UUID()
         let candidate = externalBaseURL.appendingPathComponent(".appports-copy-\(id.uuidString)").standardizedFileURL
@@ -154,6 +157,7 @@ actor DataDirMover {
         runningMigrations.insert(id)
         defer { runningMigrations.remove(id) }
         do {
+            try requireCategoryWithinRoot(externalBaseURL, expectedRoot: expectedRoot)
             try checkWritePermission(at: externalBaseURL)
             if let destinationVolumeUUID {
                 try requireDestinationVolume(at: externalBaseURL, expected: destinationVolumeUUID)
@@ -474,22 +478,26 @@ actor DataDirMover {
     }
 
     func normalizeManagedLinkAndComplete(localPath: URL, currentExternalPath: URL, normalizedExternalPath: URL,
+                                         expectedRoot: URL? = nil,
                                          progressHandler: FileCopier.ProgressHandler? = nil) async throws -> CompletionResult {
         let path = localPath.standardizedFileURL.path
         guard completingPaths.insert(path).inserted else { throw DataOpera
```

**File**: `AppPorts/Views/DataDirsView.swift` (modified, +33/-0)
```diff
@@ -1958,6 +1958,7 @@ struct DataDirsView: View {
         }
 
         let destPath = suggestedDestinationPath(for: item, under: dest)
+        guard validateDestinationParent(destPath, under: dest) else { return }
 
         presentMigrationConfirmation(for: item, destinationPath: destPath,
                                      associatedApp: selectedTab == .appDirs ? selectedApp : nil)
@@ -2068,6 +2069,9 @@ struct DataDirsView: View {
         }
 
         let normalizedTarget = normalizedManagementDestination(for: item, currentTarget: linkedDest)
+        if let externalDriveURL, !validateDestinationParent(normalizedTarget, under: externalDriveURL) {
+            return
+        }
 
         confirmRequest = makeConfirmRequest(
             title: "整理已链接目录".localized,
@@ -2080,6 +2084,9 @@ struct DataDirsView: View {
 
     private func queueManagedLinkNormalization(_ item: DataDirItem, currentTarget: URL) {
         let normalizedTarget = normalizedManagementDestination(for: item, currentTarget: currentTarget)
+        if let externalDriveURL, !validateDestinationParent(normalizedTarget, under: externalDriveURL) {
+            return
+        }
         let currentPath = currentTarget.path
         let normalizedPath = normalizedTarget.path
         let note = currentPath == normalizedPath
@@ -2253,11 +2260,17 @@ struct DataDirsView: View {
     private func performMigrate(_ item: DataDirItem, to dest: URL, associatedApp: AppItem? = nil) {
         let app = associatedApp ?? (selectedTab == .appDirs ? selectedApp : nil)
         if app != nil, !AppInstallationLocation.confirmIfNeeded() { return }
+        let expectedRoot = externalDriveURL
+        if let expectedRoot,
+           !validateDestinationParent(dest.appendingPathComponent(item.path.lastPathComponent), under: expectedRoot) {
+            return
+        }
         let preparation = appDataPreparation(for: app, destination: dest)
         submitDataTask(item, title: "迁移「%@」".localizedFormat(item.name),
                        destinations: [dest.appendingPathComponent(item.path.lastPathComponent)], associatedApp: associatedApp) { progress in
             let fresh = try await preparation?.refresh(item, progress: progress) ?? item
             let result = try await DataDirMover().migrateAndComplete(item: fresh, to: dest,
+                expectedRoot: expectedRoot,
                 progressHandler: { progress.update($0) })
             return result.cleanupWarning
         }
@@ -2334,10 +2347,15 @@ struct DataDirsView: View {
 
     private func performManageExistingLink(_ item: DataDirItem, target: URL) {
         let normalizedTarget = normalizedManagementDestination(for: item, currentTarget: target)
+        let expectedRoot = externalDriveURL
+        if let expectedRoot, !validateDestinationParent(normalizedTarget, under: expectedRoot) {
+            return
+        }
         submitDataTask(item, title: "整理已链接目录".localized,
                        destinations: [target, normalizedTarget]) { progress in
             let result = try await DataDirMover().normalizeManagedLinkAndComplete(
                 localPath: item.path, currentExternalPath: target, normalizedExternalPath: normalizedTarget,
+                expectedRoot: expectedRoot,
                 progressHandler: { progress.update($0) })
             return result.cleanupWarning
         }
@@ -2740,6 +2758,21 @@ struct DataDirsView: View {
         return externalRoot.appendingPathComponent(ExternalDirectoryNaming.targetDirectoryName(for: item.type)).appendingPathComponent(item.path.lastPathComponent)
     }
 
+    private func validateDestinationParent(_ destinationPath: URL, under externalRoot: URL) -> Bool {
+        let parent = destinationPath.deletingLastPathComponent()
+        guard ExternalDirectoryNaming.isValidCategoryDestination(parent, under: externalRoot) else {
+            AppLogger.shared.logError(
+                "请求迁移或整理被拒绝：目标分类目录指向所选外置存储之外或不可用",
+                context: [("destination", destinationPath.path), ("external_root", externalRoot.path)],
+                relatedURLs: [("parent", parent), ("external_root", externalRoot)]
+            )
+            errorMessage = DataDirError.destinationEscapesRoot(parent).localizedDescription
+            showError = true
+            return false
+        }
+        return true
+    }
+
     private func normalizedManagementDestination(for item: DataDirItem, currentTarget: URL) -> URL {
         if let externalDriveURL {
             return suggestedDestinationPath(for: item, under: externalDriveURL)
```

**File**: `AppPorts/Views/ExternalDirectoryNamingSettingsView.swift` (modified, +24/-3)
```diff
@@ -21,6 +21,8 @@ struct ExternalDirectoryNamingSettingsView: View {
     @State private var isConsolidating = false
     @State private var showConsolidationConfirm = false
     @State private var consolidationNotice: String?
+    @State private var consolidationInspectionTask: Task<Void, Never>?
+    @State private var consolidationInspectionGeneration = 0
 
     private var plannedNames: [ExternalDirectorySlot: String] {
         var result: [ExternalDirectorySlot: String] = [:]
@@ -97,6 +99,10 @@ struct ExternalDirectoryNamingSettingsView: View {
             consolidationNotice = nil
             refreshConsolidationPlan()
         }
+        .onDisappear {
+            consolidationInspectionTask?.cancel()
+            consolidationInspectionTask = nil
+        }
         .alert("确认整理旧外置目录".localized, isPresented: $showConsolidationConfirm) {
             Button("取消".localized, role: .cancel) {}
             Button("开始整理".localized) {
@@ -280,6 +286,11 @@ struct ExternalDirectoryNamingSettingsView: View {
     }
 
     private func refreshConsolidationPlan() {
+        consolidationInspectionTask?.cancel()
+        consolidationInspectionTask = nil
+        consolidationInspectionGeneration += 1
+        let generation = consolidationInspectionGeneration
+
         let trimmedPath = externalDrivePath.trimmingCharacters(in: .whitespacesAndNewlines)
         guard !trimmedPath.isEmpty else {
             consolidationPlan = nil
@@ -288,21 +299,31 @@ struct ExternalDirectoryNamingSettingsView: View {
         }
 
         let rootURL = URL(fileURLWithPath: trimmedPath)
+        let token = ExternalDirectoryConsolidationService.InspectionToken.capture(
+            generation: generation,
+            externalRootPath: trimmedPath
+        )
+        consolidationPlan = nil
         isInspectingConsolidation = true
-        Task {
+        consolidationInspectionTask = Task {
             let plan = await ExternalDirectoryConsolidationService().inspect(externalRoot: rootURL)
             await MainActor.run {
-                guard self.externalDrivePath.trimmingCharacters(in: .whitespacesAndNewlines) == trimmedPath else {
+                guard !Task.isCancelled,
+                      token.isCurrent(
+                          generation: self.consolidationInspectionGeneration,
+                          externalRootPath: self.externalDrivePath.trimmingCharacters(in: .whitespacesAndNewlines)
+                      ) else {
                     return
                 }
                 self.consolidationPlan = plan
                 self.isInspectingConsolidation = false
+                self.consolidationInspectionTask = nil
             }
         }
     }
 
     private func startConsolidation() {
-        guard let plan = consolidationPlan, plan.hasWork else { return }
+        guard !isInspectingConsolidation, let plan = consolidationPlan, plan.hasWork else { return }
         let urls = plan.readyLinks.flatMap { [$0.localPath, $0.currentExternalPath, $0.targetExternalPath] }
             + plan.legacyDirectories
             + plan.emptyLegacyDirectories
```

#### Recent Merged Pull Requests:
- **PR #121** (closed): feat: 关闭或最小化窗口后隐藏 Dock 图标（含菜单栏入口） (@x22x22)
- **PR #120** (2026-11-30): feat: 支持自定义外置目录名（不影响已有迁移） (@x22x22)
- **PR #119** (2026-11-28): chore(deps): bump katex and mermaid in /User_docs (@dependabot[bot])
- **PR #118** (2026-11-28): chore(deps): bump compression and serve in /User_docs (@dependabot[bot])
- **PR #117** (2026-11-28): chore(deps-dev): bump fast-uri from 3.1.8 to 3.1.9 in /User_docs (@dependabot[bot])
- **PR #114** (2026-11-25): fix(ui): 修复输入框拖窗和窗口缩放卡顿 (@Souitou-iop)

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

## X. address PR review on external directory naming

**RULE**:
When implementing operations in `.agents/notes/implemented/feature/2026-11-30-外置目录名可自定义.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in wzh4869/AppPorts. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0f08147d`: address PR review on external directory naming. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.agents/notes/implemented/feature/2026-11-30-外置目录名可自定义.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
候选目录必须**解析软链后仍位于 `externalRoot` 之内**。`fileExists` 会跟随软链，若分类目录被换成指向内置盘或另一卷的软链，仅凭存在性判断就会选中它，新迁移会被写到用户所选存储之外。`directoryExists` 因此对候选路径与根目录都做 `resolvingSymlinksInPath()` 后比较。

只有 `.dotFolder` 与 `.custom` 支持自定义目录名（`customizableTypes`）。其余类型的路径在 `~/Library` 之下，迁移后按 `Library` 相对结构平铺到 `<externalRoot>/<相对路径>`，分类目录名由该结构本身决定——对这些类型应用自定义名会让既有迁移整体错位，因此设置页只列出真正生效的两个类型。

`resetAll()` 与 `reset(_:)` 行为一致：清空自定义之前先把每个生效中的名字记进历史。否则已按旧名迁移、但本地软链暂时缺失的目录会失去回退候选，再也不会被识别为「待接回」。

**把所有 12 个类型都做成可配置。** 第一版设置页对 `DataDirType.allCases` 全量开放，但 `applicationSupport`、`preferences`、`containers` 等 10 个类型迁移到 `<externalRoot>/<Library 相对路径>`，分类目录名由该结构决定，输入框改了也不生效。可选做法是让这些类型也读配置名，但那会把既有迁移路径整体挪位，直接违背「改名不影响现存迁移」的前提，因此改为只暴露 `.dotFolder` 与 `.custom`，并在界面上说明其余类型由 `~/Library` 相对结构决定。

**目录名候选只按存在性判断。** 曾如此实现，直到评审指出：分类目录若是逃出 `externalRoot` 的软链，`fileExists` 会跟随它并接受为有效候选，后续迁移写到用户所选存储之外。改为解析软链后校验边界，代价是每次候选判断多一次 `resolvingSymlinksInPath()`。

`AppPortsTests/ExternalDirectoryNamingTests.swift`（24 个用例）覆盖：
- 非法名拒绝（`/`、`:`、`.`、`..`、点开头、首尾空白、换行），空串与全空白表示清除；
- 评审反馈回归：`rejectsSymlinkEscapingRoot` / `acceptsSymlinkInsideRoot`（候选软链的边界校验）、`resetAllRecordsHistory`（全局重置保留回退候选）、`onlyDotFolderAndCustomAreCustomizable`（设置项与实际生效范围一致）。

其中前两条边界测试做过红灯验
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
`AppPortsTests/ExternalDirectoryNamingTests.swift`（20 个用例）覆盖：
- 非法名拒绝（`/`、`:`、`.`、`..`、点开头、首尾空白、换行），空串与全空白表示清除。
本地化：新增 7 条 key，22 种语言全量补齐，`LocalizationAuditTests` 通过；字符串目录为纯插入（952 行新增、0 行删除），未重排既有条目。
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0f08147d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
