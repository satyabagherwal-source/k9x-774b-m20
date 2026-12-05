# Domain G — Architecture Intelligence: Architecture Intelligence: wzh4869-appports-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "wzh4869-appports-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T21:50:42.453Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-wzh4869-appports-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wzh4869-appports-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T21:50:42.453Z`  
> **Learning ID**: `LEARN-EVO-wzh4869-appports-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from wzh4869-appports-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/wzh4869-appports-learnings.md`  
> **Source**: github ([https://github.com/wzh4869/AppPorts](https://github.com/wzh4869/AppPorts))  
> **Source Version**: `77590941`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T21:50:27.689Z  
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
> **Harvest Timestamp**: 2026-12-05T21:50:27.682Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `wzh4869/AppPorts`
- **Description**: 📦 A macOS utility to seamlessly migrate applications to external storage and reclaim local disk space.【一款 macOS 工具，无缝迁移应用到外部存储并自动建立链接，释放宝贵的本地空间】
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2334 stars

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

### Incident Patch 1: `e6f80bab` (2026-12-04)
**Commit Message**: fix(transfer): 修复受保护应用管理员授权卡死、阶段误报与前台重试问题（Build 122）

- AppTransferTransaction：在入口交换和还原切换前恢复 .switching 阶段避免误报 failure_stage=verifying；补录入口基线时不倒退回 .scanning；分阶段展示等待授权与执行状态，并扩展受保护应用（App Store 与非当前用户属主）提权判定
- AdministratorAuthorization & PrivilegedAppTransfer/PrivilegedDataCleanup：改用独立 /usr/bin/osascript 子进程替代后台 NSAppleScript，通过 authorized/cancelled 标记支持 180 秒密码等待超时、大应用放行与随时取消，并补齐脱敏诊断日志与 Dock 轻提醒
- AppMigrationService & AppMigrationTaskRecoveryView & ContentView：前台「重试处理」允许弹窗授权（后台维护保持静默）；迁移前预检「App 管理」权限并合并提示，异常弹窗与权限失败文案提供直达设置引导，修正受保护应用过时提示
- Localization & Tests & Notes：补齐 22 语言翻译、新增 AdministratorAuthorizationTests 与 AppTransferTransactionTests 回归用例、同步决策笔记并将 Build 号更新至 122

**File**: `.agents/notes/implemented/bug-fix/2026-10-20-root应用迁移授权.md` (modified, +3/-1)
```diff
@@ -14,7 +14,9 @@ Xcode 的根目录属于 root、模式为 0755。用户能在 `/Applications` 
 
 密码输入可能很久。交换前辅助进程重新验证源应用、外置候选和入口的原基线、原有有效签名、卷及父目录身份，以及运行状态；对象改变就退出。应用复制 profile 不逐文件哈希，因此授权请求另外使用 SignatureSnapshot 的完整内容指纹绑定密码输入前后的源、候选和入口，避免同长度修改穿过授权边界。清理同样绑定授权前后的保留副本指纹，只接受已提交、签名关联已完成且 deletionStarted 已保存的原件，核对活动外置副本、本地入口、暂存目录、清理身份及原基线，复用 TreeCopySession 的无跟随、可续删清理。权限失败不会降级为无校验 rm；取消授权保留两边副本。
 
-`retryTransfer` 是后台维护路径，不弹授权框。用户主动重试迁移会通过 start/resume 再次获得授权机会；交换完成但清理待授权的事务仍保留原记录和基线。恢复格式与原件位置不变。
+`retryTransfer` 默认作为后台维护路径，不弹授权框；前台异常恢复弹窗（`AppMigrationTaskRecoveryView`）显式传入 `allowsAdministratorPrompt: true` 以允许用户主动重试时重新获得授权机会，同时用户直接再次发起迁移也会通过 start/resume 获得授权机会；交换完成但清理待授权的事务仍保留原记录和基线。恢复格式与原件位置不变。
+
+> 后续演进：关于管理员授权执行器改为独立可取消 `/usr/bin/osascript` 子进程（两阶段超时与标记文件协作）、提权判定扩展至 App Store 与非当前用户属主应用、以及「App 管理」权限前置引导，见[管理员授权可取消、分阶段超时与受保护应用重试](../../implemented/bug-fix/2026-12-04-管理员授权可取消与受保护应用重试.md)。
 
 ## Related decisions
 
```

**File**: `.agents/notes/implemented/bug-fix/2026-12-04-管理员授权可取消与受保护应用重试.md` (added, +58/-0)
```diff
@@ -0,0 +1,58 @@
+# Agent Note: 管理员授权可取消、分阶段超时与受保护应用重试
+
+Status: implemented
+
+## Problem
+
+排查 GitHub Issue #123（v2.5.0 build 115 在 macOS 27.2 上迁移 Mac App Store 版 `NeteaseMusic.app`）暴露出四处叠加缺陷：
+
+1. `AppTransferTransaction.continueTransfer` 在 88% `.switching` 阶段内先执行 `verifySource`（把进度改写为 `.verifying`），随后调用 `hooks.exchange(source, portal)` 前未切回 `.switching`，导致 `renameatx_np` 返回 `EACCES (13)` 时日志误记为 `failure_stage: verifying`。
+2. 触发管理员授权前，`captureBaseline(portal)` 对目录型 `.stubPortal` 调用 `TreeCopySession.snapshot`，把界面倒退回「扫描 · 正在记录文件结构和属性」（进度停在 88%），后续 `authorize(...)` 全程未更新进度，造成“卡在扫描”的假象。
+3. `AdministratorAuthorization` 在 Swift Concurrency 后台线程持全局 `NSLock` 同步执行 `NSAppleScript.executeAppleEvent`，既不线程安全，也没有超时与取消机制；一旦授权弹窗被遮挡或挂起，用户点取消后永久滞留在「正在取消，等待安全收尾」，并阻塞后续提权操作。
+4. 两处提权死角：`AppMigrationTaskRecoveryView` 前台「重试处理」按钮直接调用按后台路径设计的 `retryTransfer`（固定 `allowsAdministratorPrompt: false`），导致前台重试必然跳过提权直接报 `EACCES`；且 `mayAuthorize` 仅接受根目录 `st_uid == 0`，遗漏非 `root` 属主的 App Store 应用或内部子项属主非当前用户的场景。此外，迁移前未预检已明确拒绝的「App 管理」权限，受保护应用弹窗仍残留过时的“垃圾桶声音”文案。
+
+## Decision
+
+1. **阶段与进度语义单调准确**：
+   - `AppTransferTransaction` 在 `verifySource` / `verifyExistingDestination` 之后、真正执行 `exchange` / `moveExclusively` 之前统一恢复 `.switching` 阶段。
+   - `captureBaseline(portal, reportsProgress: false)` 在 `DataTransferSession.$progress.withValue(nil)` 下采集入口基线，不再把进度回退到 `.scanning`。
+   - `authorize` 进入前将进度切换为明确标题与说明（`.exchange` 保持 `.switching`，`.remove` 保持 `.cleaning`），区分「正在等待管理员授权」与「正在执行管理员操作」两段提示。
+
+2. **独立 `/usr/bin/osascript` 子进程 + 两阶段超时 + 标记文件取消协作**：
+   - `AdministratorAuthorization` 改用非阻塞管道轮询的独立 `/usr/bin/osascript` 子进程（参数继续通过 `argv` 传递，不做脚本字符串拼接），移除跨等待区间的全局 `NSLock`，并在应用非活跃时通过 `NSApp.requestUserAttention(.informationalRequest)` 轻提醒而不抢占焦点。
+   - 沿用 `PrivilegedAppTransfer.authorize` 既有的 `0700` 单次临时目录：特权子进程（含 `PrivilegedAppTransfer` 与 `PrivilegedDataCleanup`）通过请求校验后以 `O_CREAT | O_EXCL | O_NOFOLLOW` 写入同目录 `authorized` 标记；收到该标记前应用 180 秒密码等待超时，收到后触发 `onAuthorized` 回调并解除短超时限制，避免 Xcode 等大型应用在完整指纹/签名核验期间被误杀。
+   - 输密码前取消立即终止 `osascript`；输密码后取消写入同目录 `cancelled` 标记，特权子进程通过 `MigrationExecution.externalCancellationCheck` 在 `SignatureSnapshot.fingerprint`、`TreeCopySession` 与交换前检查点安全中止，并保留 3 秒宽限期；若子进程在取消前已完成原子交换并返回 `status == 0`，仍按成功提交处理，不丢弃已切换状态。
+   - 保留 `osascript` 的 `(-128)` / `user canceled` 映射到 `administratorPromptCancelled` → `CancellationError`，并在关键节点记录脱敏诊断日志（触发原因、`AppManagementPermission.state()`、是否已获授权启动、超时/退出码）。
+
+3. **前台重试许可、受保护对象判定与「App 管理」权限引导**：
+   - `AppMigrationService.retryTransfer` 增加默认参数 `allowsAdministratorPrompt: Bool = false`，保持 `OperationMaintenance` 后台维护静默；`AppMigrationTaskRecoveryView` 前台「重试处理」显式传 `allowsAdministratorPrompt: true`。
+   - `AppTransferTransaction.authorizationReason` 在保持前台许可与实际 `EACCES`/`EPERM` 前提下，除 `st_uid == 0` 外补充识别非当前用户属主（含报错子路径）与 App Store 应用包（`Contents/_MASReceipt`、`WrappedBundle`、`Wrapper/*.app` 及其套件目录）。
+   - 迁移前若 `AppManagementPermission.state() == .denied`，合并展示「App 管理」权限引导（提供「前往『App 管理』设置」与「仍然继续」，不连弹双窗）；同时更新受保护应用提示文案并同步测试。在异常恢复弹窗和特权失败文案中，若判定为权限拒绝且未获「App 管理」授权，提供直达设置入口。
+
+## Existing-note audit
+
+- [root 所有的应用只授权位置交换和已验证旧副本清理](../../implemented/bug-fix/2026-10-20-root应用迁移授权.md)：部分重叠并演进；已原地同步 `retryTransfer` 前台许可说明并互链，保留其原有一次性特权边界、无跟随句柄交换与指纹绑定决策。
+- [旧数据副本按需授权清理并显示当前数据位置](../../implemented/bug-fix/2026-10-28-data-cleanup-administrator-authorization.md)：部分重叠；`PrivilegedDataCleanup` 复用 `PrivilegedAppTransfer.runValidated` 与 `AdministratorAuthorization`，自动获得可取消与分阶段超时能力，不改变其清理校验与账本契约。
+- 未发现同范围的 `proposed` 或 `rejected` 笔记。
+
+## Alternatives considered
+
+- **将 `NSAppleScript` 切回主线程同步执行**：可避开非主线程 `NSAppleScript` 线程安全隐患，但同步调用 `executeAppleEvent` 会直接冻结整个 AppPorts 窗口（进度与取消按钮全部失效），且仍无超时与取消能力，不采用。
+- **把 `exchange` 与 `remove` 合并进同一次管理员进程或常驻特权服务以减少密码次数**：虽然可避免受保护应用在交换和清理两步分别输入密码，但两步之间必须先由普通进程持久化提交记录、迁移签名事实并更新 Dock，合并或常驻特权服务会扩大权限面并打破既有安全隔离，不采用。
+- **对 `osascript` 全程使用固定 180 秒总超时**：实现更简单，但密码输入后特权子进程需对源/目标完整重算指纹与签名，Xcode 等大型应用可能合法运行超过 3 分钟，固定总超时会误杀正常切换，因此改用 `authorized` 标记解绑密码等待超时。
+
+## Consequences
+
+- **收益**：彻底消除后台 `NSAppleScript` 挂起与「正在取消，等待安全收尾」无限卡死；大应用授权核验不被误杀；进度阶段与失败日志准确反映真实环节；前台「重试处理」与非 `root` 的 App Store 应用可正常走提权流程；缺少「App 管理」权限时事前与事后均有直达设置引导。
+- **代价与边界**：放弃 `NSAppleScript` 实例级 120 秒会话复用后，受保护应用在“切换入口”和“清理旧副本”两步均需提权时，系统可能分别弹出一次密码框；若父进程本身无「App 管理」权限且系统连同特权子进程一并拦截，仍需用户在系统设置开启权限后点重试继续，AppPorts 不绕过 TCC。
+
+## Testing
+
+- 专项自动化测试（`xcodebuild test -configuration Debug`，`/tmp/AppPortsFix123-tests.log`）：
+  - `AdministratorAuthorizationTests`：8/8 通过（密码等待超时终止、收到 `authorized` 标记解除短超时、授权前取消即时中断、授权后写 `cancelled` 标记中止子进程、`(-128)` 映射、并发不死锁、权限失败附加「App 管理」提示、`externalCancellationCheck` 检查点）。
+  - `AppTransferTransactionTests`：95/95 通过（含新增 4 项：交换失败报 `.switching` 非 `.verifying`、目录 portal 提权期间不倒退回 `.scanning`、前台 `retryTransfer(allowsAdministratorPrompt: true)` 允许提权而后台默认静默、非 `root` 的 App Store/iOS 应用允许提权）。
+  - `AppMigrationServiceTests`：62/62 通过。
+  - `LocalizationAuditTests`：29/29 通过（全部 22 语言、盲文、繁中简体漏字、占位符、无过期键审计均通过）。
+  - `PrivilegedDataCleanupTests` 与 `MigrationTaskCenterTests`：2 个套件共 21/21 通过。
+- Release 清洁构建（`xcodebuil
```

**File**: `AppPorts.xcodeproj/project.pbxproj` (modified, +2/-2)
```diff
@@ -392,7 +392,7 @@
 				"CODE_SIGN_IDENTITY[sdk=macosx*]" = "Apple Development";
 				CODE_SIGN_STYLE = Automatic;
 				COMBINE_HIDPI_IMAGES = YES;
-				CURRENT_PROJECT_VERSION = 121;
+				CURRENT_PROJECT_VERSION = 122;
 				DEAD_CODE_STRIPPING = YES;
 				DEVELOPMENT_TEAM = MQ7XG7WM3F;
 				ENABLE_APP_INTENTS_METADATA_PROVIDER = NO;
@@ -429,7 +429,7 @@
 				"CODE_SIGN_IDENTITY[sdk=macosx*]" = "Apple Development";
 				CODE_SIGN_STYLE = Automatic;
 				COMBINE_HIDPI_IMAGES = YES;
-				CURRENT_PROJECT_VERSION = 121;
+				CURRENT_PROJECT_VERSION = 122;
 				DEAD_CODE_STRIPPING = YES;
 				DEVELOPMENT_TEAM = MQ7XG7WM3F;
 				ENABLE_APP_INTENTS_METADATA_PROVIDER = NO;
```

**File**: `AppPorts/ContentView.swift` (modified, +52/-20)
```diff
@@ -2508,12 +2508,13 @@ struct ContentView: View {
         
         guard !validApps.isEmpty else { return }
 
-        // 受保护应用（App Store / root 拥有）预警：自动迁移可能因权限被拒，先提示用户
+        // 迁移前统一检查「App 管理」权限与受保护应用（App Store / root 拥有），合并为单个提示避免连弹。
+        let needsAppManagement = AppManagementPermission.state() == .denied
         let protectedApps = validApps.filter { protectedMigrationReason(for: $0) != nil }
-        if !protectedApps.isEmpty {
+        if needsAppManagement || !protectedApps.isEmpty {
             pendingProtectedApps = protectedApps
             pendingMigrationAfterWarning = validApps
-            protectedAppsRequest = makeProtectedAppsRequest()
+            protectedAppsRequest = makeProtectedAppsRequest(needsAppManagement: needsAppManagement)
             return
         }
 
@@ -2619,28 +2620,59 @@ struct ContentView: View {
         )
     }
 
-    /// 组装「受保护应用」迁移预警的内容快照。
-    private func makeProtectedAppsRequest() -> WarningSheetRequest {
+    /// 组装迁移前「App 管理」权限或「受保护应用」预警的内容快照。
+    private func makeProtectedAppsRequest(needsAppManagement: Bool) -> WarningSheetRequest {
         let names = pendingProtectedApps.map { $0.displayName }.localizedListJoined
+        let clearPending: () -> Void = {
+            pendingProtectedApps = []
+            pendingMigrationAfterWarning = []
+        }
+        let continueMigration: () -> Void = {
+            let apps = pendingMigrationAfterWarning
+            clearPending()
+            if let dest = externalDriveURL {
+                DispatchQueue.main.async {
+                    proceedWithMigration(validApps: apps, dest: dest)
+                }
+            }
+        }
+        let openAppManagementSettings: () -> Void = {
+            clearPending()
+            FullDiskAccessGuide.shared.openSettings(for: .appManagement, dismiss: {
+                protectedAppsRequest = nil
+            })
+        }
+
+        if needsAppManagement {
+            let intro: String
+            if pendingProtectedApps.isEmpty {
+                intro = "AppPorts 尚未获得系统的「App 管理」权限。继续迁移可能在切换本地入口或清理旧副本时被系统拒绝。\n\n建议先前往系统设置开启权限，再开始迁移。".localized
+            } else {
+                intro = String(
+                    format: "以下应用来自 App Store 或归属系统（root），受 macOS 保护：\n\n%@\n\n当前 AppPorts 尚未获得「App 管理」权限。建议先开启该权限，否则可能在切换本地入口时被系统拒绝；切换入口和清理旧副本时，系统也可能请求输入管理员密码。".localized,
+                    names
+                )
+            }
+            return WarningSheetRequest(
+                title: pendingProtectedApps.isEmpty ? "需要「App 管理」权限".localized : "受保护的应用".localized,
+                icon: "app.badge.checkmark",
+                tint: .orange,
+                intro: intro,
+                onCancel: clearPending,
+                actions: [
+                    WarningAction("仍然继续".localized, style: .normal, handler: continueMigration),
+                    WarningAction("前往「App 管理」设置".localized, style: .preferred, isDefault: true, handler: openAppManagementSettings)
+                ]
+            )
+        }
+
         return WarningSheetRequest(
             title: "受保护的应用".localized,
             tint: .orange,
-            intro: String(format: "以下应用来自 App Store 或归属系统（root），受 macOS 保护：\n\n%@\n\n迁移时 AppPorts 会先把应用完整复制到外部存储，再删除本地副本。\n\n删除本地副本时系统会要求输入管理员密码，你也会听到垃圾桶的声音 —— 这都是正常的，点允许即可，AppPorts 会自动完成后续步骤。".localized, names),
-            onCancel: {
-                pendingProtectedApps = []
-                pendingMigrationAfterWarning = []
-            },
+            intro: String(format: "以下应用来自 App Store 或归属系统（root），受 macOS 保护：\n\n%@\n\n迁移时 AppPorts 会先将应用完整复制到外部存储并核验签名，再切换本地入口并清理旧副本。\n\n切换本地入口和清理旧副本时，系统可能会请求输入管理员密码，确认后 AppPorts 会自动完成后续步骤。".localized, names),
+            onCancel: clearPending,
             actions: [
-                WarningAction("继续迁移".localized, style: .preferred) {
-                    let apps = pendingMigrationAfterWarning
-                    pendingProtectedApps = []
-                    pendingMigrationAfterWarning = []
-                    if let dest = externalDriveURL {
-                        DispatchQueue.main.async {
-                            proceedWithMigration(validApps: apps, dest: dest)
-                        }
-                    }
-                }
+                WarningAction("继续迁移".localized, style: .preferred, handler: continueMigration)
             ]
         )
     }
```

**File**: `AppPorts/Models/MigrationTaskControl.swift` (modified, +4/-0)
```diff
@@ -113,9 +113,13 @@ enum MigrationExecution {
     /// Managed jobs have already claimed all overlapping paths. Their leases
     /// share one process lock, still excluding agents and older app instances.
     @TaskLocal static var managed = false
+    /// Allows a one-shot privileged child process to observe parent cancellation
+    /// through an owner-verified marker file inside its request directory.
+    @TaskLocal static var externalCancellationCheck: (@Sendable () -> Bool)?
 
     static func checkpoint() throws {
         try Task.checkCancellation()
+        if externalCancellationCheck?() == true { throw CancellationError() }
         try control?.checkpoint()
     }
 }
```

**File**: `AppPorts/Services/AdministratorAuthorization.swift` (modified, +215/-56)
```diff
@@ -1,74 +1,233 @@
-import Carbon
+import AppKit
+import Darwin
 import Foundation
 
-/// Retain the same script identity across an application's exchange and cleanup
-/// commands so macOS can reuse its administrator authorization. No credentials
-/// are stored by AppPorts; the system still decides whether to prompt again.
+/// Runs a one-shot administrator command via an independent `/usr/bin/osascript`
+/// subprocess so authorization prompts stay off non-thread-safe `NSAppleScript`,
+/// honor task cancellation, and enforce a password-wait timeout that lifts once
+/// a privileged child reports it has started work.
 final class AdministratorAuthorization: @unchecked Sendable {
     static let shared = AdministratorAuthorization()
 
-    private let lock = NSLock()
-    private var script: NSAppleScript?
-    private var expiresAt: TimeInterval = 0
-    private let reuseInterval: TimeInterval = 120
+    static let defaultPasswordWaitTimeout: TimeInterval = 180
+    static let defaultPostAuthorizationCancelGrace: TimeInterval = 3
 
-    func run(command: String) throws -> ShellCommandResult {
-        lock.lock()
-        defer { lock.unlock() }
-        try Task.checkCancellation()
+    struct Options: Sendable {
+        /// Maximum time to wait before authorization succeeds (or for the full
+        /// command when `readyMarkerURL` is nil).
+        var passwordWaitTimeout: TimeInterval = AdministratorAuthorization.defaultPasswordWaitTimeout
+        /// Grace window for an already-authorized child to observe `cancelMarkerURL`
+        /// and exit cleanly before terminating `osascript`.
+        var postAuthorizationCancelGrace: TimeInterval = AdministratorAuthorization.defaultPostAuthorizationCancelGrace
+        /// When created by the privileged child, lifts `passwordWaitTimeout` so
+        /// large-application verification is never killed mid-flight.
+        var readyMarkerURL: URL? = nil
+        /// Created by the parent if cancellation occurs after authorization starts.
+        var cancelMarkerURL: URL? = nil
+        /// Called at most once when `readyMarkerURL` appears.
+        var onAuthorized: (@Sendable () -> Void)? = nil
+        /// Requests a non-intrusive Dock bounce when the app is inactive.
+        var requestsUserAttention: Bool = true
+    }
+
+    typealias Launcher = @Sendable (_ command: String) -> (executable: String, arguments: [String])
+    typealias AttentionRequester = @Sendable () -> Void
 
-        let now = ProcessInfo.processInfo.systemUptime
-        if now >= expiresAt {
-            script = nil
+    private let launcher: Launcher
+    private let requestAttention: AttentionRequester
+
+    init(
+        launcher: @escaping Launcher = { AdministratorAuthorization.defaultLauncher(command: $0) },
+        requestAttention: @escaping AttentionRequester = { AdministratorAuthorization.defaultRequestAttention() }
+    ) {
+        self.launcher = launcher
+        self.requestAttention = requestAttention
+    }
+
+    static func defaultLauncher(command: String) -> (executable: String, arguments: [String]) {
+        (
+            executable: "/usr/bin/osascript",
+            arguments: [
+                "-e", "on run argv",
+                "-e", "do shell script (item 1 of argv) with administrator privileges",
+                "-e", "end run",
+                "--", command
+            ]
+        )
+    }
+
+    static func defaultRequestAttention() {
+        DispatchQueue.main.async {
+            guard let app = NSApp, !app.isActive else { return }
+            _ = app.requestUserAttention(.informationalRequest)
+        }
+    }
+
+    func run(command: String, options: Options = Options()) throws -> ShellCommandResult {
+        try checkCancellation()
+        if options.requestsUserAttention {
+            requestAttention()
         }
-        var errorInfo: NSDictionary?
-        if script == nil {
-            let candidate = NSAppleScript(source: """
-                on runAuthorizedCommand(commandText)
-                    do shell script commandText with administrator privileges
-                end runAuthorizedCommand
-                """)
-            guard let candidate, candidate.compileAndReturnError(&errorInfo) else {
-                return try failure(errorInfo, command: command)
+
+        let launch = launcher(command)
+        let process = Process()
+        process.executableURL = URL(fileURLWithPath: launch.executable)
+        process.arguments = launch.arguments
+        process.standardInput = FileHandle.nullDevice
+
+        let output = Pipe(), error = Pipe()
+        process.standardOutput = output
+        process.standardError = error
+        let handles = [output.fileHandleForReading, error.fileHandleForReading]
+        defer { handles.forEach { try? $0.close() } }
+        let fds = handles.map(\.fileDescriptor)
+        for fd in fds {
+            let flags = fcntl(fd, F_GETFL)
+            guard flags >= 0, fcntl(f
```

**File**: `AppPorts/Services/AppMigrationService.swift` (modified, +9/-4)
```diff
@@ -598,7 +598,9 @@ struct AppMigrationService {
     }
 
     @discardableResult
-    func retryTransfer(operationID: UUID, progressHandler: FileCopier.ProgressHandler? = nil) async throws -> AppTransferResult {
+    func retryTransfer(operationID: UUID,
+                       allowsAdministratorPrompt: Bool = false,
+                       progressHandler: FileCopier.ProgressHandler? = nil) async throws -> AppTransferResult {
         try await Self.mutationCoordinator.begin()
         defer { Self.mutationCoordinator.end() }
         let operationLock = makeOperationLock()
@@ -617,7 +619,9 @@ struct AppMigrationService {
         guard !ejection.blocks(volumeUUIDs: [record.sourceIdentity.volumeUUID,
             record.sourceParentIdentity.volumeUUID, record.destinationParentIdentity.volumeUUID],
             paths: [record.sourcePath, record.destinationPath, record.stagePath]) else { throw DiskEjectionError.paused }
-        return try await transferTransaction(retrying: true).resume(operationID, progress: progressHandler)
+        return try await transferTransaction(retrying: true,
+                                             allowsAdministratorPrompt: allowsAdministratorPrompt)
+            .resume(operationID, progress: progressHandler)
     }
 
     /// User-requested recovery bypasses content verification, never the operation locks.
@@ -776,7 +780,7 @@ struct AppMigrationService {
         return notes
     }
 
-    private func transferTransaction(retrying: Bool = false) -> AppTransferTransaction {
+    private func transferTransaction(retrying: Bool = false, allowsAdministratorPrompt: Bool? = nil) -> AppTransferTransaction {
         AppTransferTransaction(store: transferStore, fileManager: fileManager, facts: signatureFactStore,
             buildPortal: { record, localURL in
                 let external = URL(fileURLWithPath: record.destinationPath)
@@ -795,7 +799,8 @@ struct AppMigrationService {
             prepareUpdaterCaches: { source, isFolder in
                 try self.unlockUpdaterCaches(at: source, isFolder: isFolder)
             },
-            homebrew: homebrewRouting, runningApplications: runningApplications, hooks: transferHooks, allowsAdministratorPrompt: !retrying)
+            homebrew: homebrewRouting, runningApplications: runningApplications, hooks: transferHooks,
+            allowsAdministratorPrompt: allowsAdministratorPrompt ?? !retrying)
     }
 
     private func sameApplicationContainer(_ source: URL, _ destination: URL, folder: Bool) -> Bool {
```

**File**: `AppPorts/Services/AppTransferTransaction.swift` (modified, +88/-21)
```diff
@@ -452,11 +452,10 @@ final class AppTransferTransaction {
         // performs the same final source/process checks immediately afterwards.
         try verifySource(journal.record)
         try requireNotRunning(source: source, applicationPaths: journal.record.applicationPaths)
-        DataTransferSession.progress?.begin(.switching,
-            detail: journal.record.direction == .migrate
-                ? "应用文件已检查，正在将本地入口连接到外置盘上的应用，并保存记录。".localized
-                : "应用文件已检查，正在将应用放回本地并更新入口及记录。".localized,
-            title: "正在切换应用位置".localized)
+        let switchDetail = journal.record.direction == .migrate
+            ? "应用文件已检查，正在将本地入口连接到外置盘上的应用，并保存记录。".localized
+            : "应用文件已检查，正在将应用放回本地并更新入口及记录。".localized
+        DataTransferSession.progress?.begin(.switching, detail: switchDetail, title: "正在切换应用位置".localized)
         journal.record.phase = .switching
         journal.record.switchIntentRecorded = true
         try journal.save()
@@ -474,18 +473,20 @@ final class AppTransferTransaction {
                 throw Self.failure("暂存入口已改变，未切换应用。".localized, at: portal)
             }
             try store.recheckWriterAdmission()
+            DataTransferSession.progress?.begin(.switching, detail: switchDetail, title: "正在切换应用位置".localized)
             do { try hooks.exchange(source, portal) }
             catch {
-                guard mayAuthorize(error, at: source) else { throw error }
+                guard let reason = authorizationReason(for: error, at: source) else { throw error }
                 try authorize(.init(action: .exchange, record: journal.record,
                     sourceBaseline: store.baseline("source", operationID: journal.record.operationID),
                     candidateBaseline: store.baseline("candidate", operationID: journal.record.operationID),
-                    portalBaseline: captureBaseline(portal)))
+                    portalBaseline: captureBaseline(portal, reportsProgress: false)), reason: reason)
             }
         } else {
             let destination = URL(fileURLWithPath: journal.record.destinationPath)
             try verifyExistingDestination(journal.record)
             try store.recheckWriterAdmission()
+            DataTransferSession.progress?.begin(.switching, detail: switchDetail, title: "正在切换应用位置".localized)
             if journal.record.existingDestinationIdentity != nil { try Self.exchange(destination, journal.record.candidateURL) }
             else { try Self.moveExclusively(journal.record.candidateURL, destination) }
         }
@@ -876,9 +877,9 @@ final class AppTransferTransaction {
             catch {
                 let retained = try TreeCopySession.retainedRemovalURL(at: url, removalID: item.id) ?? url
                 guard item.role == .source, journal.record.direction == .migrate,
-                      mayAuthorize(error, at: retained) else { throw error }
+                      let reason = authorizationReason(for: error, at: retained) else { throw error }
                 try authorize(.init(action: .remove, record: journal.record, sourceBaseline: baseline,
-                                    cleanupItem: item))
+                                    cleanupItem: item), reason: reason)
             }
         } else if !item.deletionStarted {
             throw Self.failure("旧副本已不在记录位置，未将其视为已清理。".localized, at: url)
@@ -1099,14 +1100,21 @@ final class AppTransferTransaction {
         return value
     }
 
-    private func captureBaseline(_ url: URL) throws -> AppTransferBaseline {
+    private func captureBaseline(_ url: URL, reportsProgress: Bool = true) throws -> AppTransferBaseline {
         if try SignatureSnapshot.info(at: url).st_mode & S_IFMT == S_IFLNK {
             return .init(tree: nil, linkTarget: try fileManager.destinationOfSymbolicLink(atPath: url.path), linkIdentity: try DataPathIdentity.capture(url))
         }
-        return .init(tree: try TreeCopySession.snapshot(at: url, profile: Self.copyProfile,
-            scanTitle: "正在记录应用文件状态".localized,
-            scanDetail: "正在记录文件结构和属性，作为后续复核及安全清理的依据。".localized),
-                     linkTarget: nil, linkIdentity: nil,
+        let snapshot: TreeCopySnapshot
+        if reportsProgress {
+            snapshot = try TreeCopySession.snapshot(at: url, profile: Self.copyProfile,
+                scanTitle: "正在记录应用文件状态".localized,
+                scanDetail: "正在记录文件结构和属性，作为后续复核及安全清理的依据。".localized)
+        } else {
+            snapshot = try DataTransferSession.$progress.withValue(nil) {
+                try TreeCopySession.snapshot(at: url, profile: Self.copyProfile)
+            }
+        }
+        return .init(tree: snapshot, linkTarget: nil, linkIdentity: nil,
                      volumeUUID: try DataPathIdentity.capture(url).volumeUUID)
     }
 
@@ -1278,20 +1286,79 @@ final class AppTransferTransaction {
         }
     }
 
-    private func mayAuthorize(_ error: Error, at url: URL) -> Bool {
+    static func isProtectedBundleFo
```

---

### Incident Patch 2: `851e4057` (2026-12-03)
**Commit Message**: fix: 处理 PR review 反馈

占用检查的失败路径一律改为阻断而不是放行：
- detectWriterProcesses 复用 requireNoKnownWriters 的诊断校验，lsof 遍历
  受阻时不再被当成「没有占用」。
- 探测前先解析符号链接的真实目录，还原场景传入的本地链接路径不会再
  漏掉外部数据目录里的写入者。
- 结束进程与退出父应用后的复检都改用 do/catch，探测失败即停止。

父进程处理：
- addingParentInfo 改为一次 `ps -axo` 全表查询，父进程名取父进程自己的
  命令而不是写入者的；launchd 不算父应用。
- 退出父应用先按 PID 请求 NSRunningApplication 正常退出，只有非 GUI
  进程才发信号，避免跳过未保存文档确认。
- 复检只用 PID 差集判断「被重新启动」，有父进程不再是重启证据。

占用窗口：
- 请求串行排队，多选还原不会再互相覆盖 continuation 并让前一个目录挂起。
- 标题栏关闭按钮接管为取消，等待中的目录操作不会永久悬停。
- 界面日志改用 AppLogger，进入诊断包。

其他：
- 自定义目录刷新时保留卷行选中（外部列存的是 local.id）。
- 等待解锁纳入 CustomDirStatus.mountStatuses，并提供解锁入口。
- 卷仍挂载时禁用「移除记录」，避免留下无法收拾的挂载账本。
- 工具目录不再沿用应用数据页选中的应用，避免抛 Failure.changed。
- 应用数据的非容器挂载（Application Support 等）也进入路径索引，
  获得挂载状态与离线保护。
- 决策记录补 Status 头与 Agent Note 标题，过格式校验。

**File**: `.agents/notes/implemented/feature/2026-12-03-卷挂载目录还原.md` (modified, +3/-1)
```diff
@@ -1,4 +1,6 @@
-# 卷挂载的自定义目录支持还原
+# Agent Note: 卷挂载的自定义目录支持还原
+
+Status: implemented
 
 ## Problem
 
```

**File**: `.agents/notes/implemented/feature/2026-12-03-迁移前进程占用拦截.md` (modified, +2/-0)
```diff
@@ -1,5 +1,7 @@
 # Agent Note: 迁移前的进程占用拦截
 
+Status: implemented
+
 ## Problem
 
 迁移要求源目录在复制期间不被写入，否则搬过去的数据可能不完整、切换后应用读到的是残缺副本。项目里本来就有检测能力（`DataOperationSafety.requireNoKnownWriters`，走 `lsof`），但它只做了一件事：发现占用者就 `throw Failure.writers`，界面上显示一行文字让用户「退出后重试」。
```

**File**: `AppPorts/Localizable.xcstrings` (modified, +137/-0)
```diff
@@ -197696,6 +197696,143 @@
           }
         }
       }
+    },
+    "解锁卷" : {
+      "extractionState" : "manual",
+      "localizations" : {
+        "ar" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "فتح الحجم"
+          }
+        },
+        "br" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "⠥⠝⠇⠕⠉⠅ ⠧⠕⠇⠥⠍⠑"
+          }
+        },
+        "de" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Volume entsperren"
+          }
+        },
+        "en" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Unlock volume"
+          }
+        },
+        "eo" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Malŝlosi volumon"
+          }
+        },
+        "es" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Desbloquear volumen"
+          }
+        },
+        "fr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Déverrouiller le volume"
+          }
+        },
+        "hi" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "वॉल्यूम अनलॉक करें"
+          }
+        },
+        "id" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Buka kunci volume"
+          }
+        },
+        "it" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Sblocca volume"
+          }
+        },
+        "ja" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "ボリュームのロックを解除"
+          }
+        },
+        "ko" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "볼륨 잠금 해제"
+          }
+        },
+        "nl" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Volume ontgrendelen"
+          }
+        },
+        "pl" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Odblokuj wolumin"
+          }
+        },
+        "pt" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Desbloquear volume"
+          }
+        },
+        "ru" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Разблокировать том"
+          }
+        },
+        "th" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "ปลดล็อกโวลุ่ม"
+          }
+        },
+        "tr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Birimi kilitten çıkar"
+          }
+        },
+        "vi" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Mở khóa ổ"
+          }
+        },
+        "zh-Hans" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "解锁卷"
+          }
+        },
+        "zh-Hant" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "解鎖卷"
+          }
+        },
+        "zh-martian" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "解锁卷"
+          }
+        }
+      }
     }
   },
   "version" : "1.1"
```

**File**: `AppPorts/Models/CustomDirModels.swift` (modified, +4/-1)
```diff
@@ -27,9 +27,12 @@ enum CustomDirStatus {
     static let mounted = DataDirStatus.mounted
     static let pendingMount = DataDirStatus.pendingMount
     static let volumeMissing = DataDirStatus.volumeMissing
+    /// 加密卷在线但未解锁。与 `isVolumeBacked` 使用的 `DataDirStatus.mountStatuses`
+    /// 保持一致，否则这类条目会掉进本地列且没有任何解锁入口。
+    static let waitingForUnlock = DataDirStatus.waitingForUnlock
 
     /// 由挂载账本管理的状态：本地项显示挂载/卸载，不再提供符号链接迁移。
-    static let mountStatuses: Set<String> = [mounted, pendingMount, volumeMissing]
+    static let mountStatuses: Set<String> = [mounted, pendingMount, volumeMissing, waitingForUnlock]
 
     static func localized(_ status: String) -> String {
         switch status {
```

**File**: `AppPorts/Services/DataOperationSafety.swift` (modified, +48/-17)
```diff
@@ -171,25 +171,50 @@ struct DataOperationSafety: Sendable {
             if errno == EACCES || errno == EPERM { throw Failure.accessDenied(url.path) }
             throw Failure.inspection(url.path)
         }
-        let directory = info.st_mode & S_IFMT == S_IFDIR
+        // 软链本身不是目录，`+D` 不会跟进，外部真实数据目录里的写入者会被漏掉。
+        // 还原场景传入的正是本地链接路径，所以这里解析一次真实目标再判断。
+        // 链接目标不存在时保留原行为：只检查链接本身。
+        var inspected = url
+        var directory = info.st_mode & S_IFMT == S_IFDIR
+        if info.st_mode & S_IFMT == S_IFLNK {
+            var target = stat()
+            if stat(url.path, &target) == 0 {
+                inspected = URL(fileURLWithPath: url.path).resolvingSymlinksInPath()
+                directory = target.st_mode & S_IFMT == S_IFDIR
+            }
+        }
         let selection: [String]
         let timeout: TimeInterval
         if preferWholeVolumeInspection, directory,
-           let mountPoint = DiskUtility.mountedVolumePath(containing: url),
-           DiskUtility.pathsMatch(mountPoint, url.path) {
+           let mountPoint = DiskUtility.mountedVolumePath(containing: inspected),
+           DiskUtility.pathsMatch(mountPoint, inspected.path) {
             selection = ["+f", "--", mountPoint]
             timeout = 30
         } else {
-            selection = directory ? ["+D", url.path] : ["--", url.path]
+            selection = directory ? ["+D", inspected.path] : ["--", inspected.path]
             timeout = directory ? 1800 : 30
         }
         let result = try await runner.run(executable: "/usr/sbin/lsof",
             arguments: ["-nP", "-F", "pcfan"] + selection, timeout: timeout)
-        guard !result.timedOut else { throw Failure.inspectionTimedOut(url.path) }
-        guard [0, 1].contains(result.status) else { throw Failure.inspection(url.path) }
+        // 与 `requireNoKnownWriters` 同一套判定：lsof 遍历受阻时也可能返回 0/1
+        // 并把错误写进 stderr，只看退出码会把不完整的探测当成「没有占用」。
+        let unexplained = Self.unexplainedLsofDiagnostics(in: result.stderrText, root: inspected,
+                                                          excludingRootEntries: excludingRootEntries)
+        let permissionLines = unexplained.filter {
+            let lower = $0.lowercased()
+            return lower.contains("permission denied") || lower.contains("operation not permitted")
+        }
+        if !permissionLines.isEmpty {
+            let failingPath = permissionLines.compactMap(Self.lsofWarningTargetPath(in:)).first ?? inspected.path
+            throw Failure.accessDenied(failingPath)
+        }
+        guard !result.timedOut else { throw Failure.inspectionTimedOut(inspected.path) }
+        guard [0, 1].contains(result.status), unexplained.isEmpty else {
+            throw Failure.inspection(inspected.path)
+        }
         let writers = Self.writerProcesses(in: result.stdoutText,
                                           ownPID: ProcessInfo.processInfo.processIdentifier,
-                                          under: url.path)
+                                          under: inspected.path)
         return await Self.addingParentInfo(to: writers, runner: runner)
     }
 
@@ -201,22 +226,28 @@ struct DataOperationSafety: Sendable {
     static func addingParentInfo(to processes: [WriterProcess],
                                  runner: any ShellCommandRunning = ProcessCommandRunner()) async -> [WriterProcess] {
         guard !processes.isEmpty else { return processes }
-        let list = processes.map { String($0.pid) }.joined(separator: ",")
+        // 一次取全表：既得到写入者的 ppid，也得到父进程自己的命令。
+        // 分两次 `ps -p <pid>` 在高负载或并行测试下更容易失手，而且父进程的
+        // 名字必须单独查——`ps -p <写入者>` 给出的是写入者自己的命令。
         guard let result = try? await runner.run(executable: "/bin/ps",
-                                                 arguments: ["-o", "pid=,ppid=,comm=", "-p", list],
-                                                 timeout: 15) else { return processes }
-        var parents: [Int32: (Int32, String)] = [:]
+                                                 arguments: ["-axo", "pid=,ppid=,comm="],
+                                                 timeout: 20) else { return processes }
+        var table: [Int32: (ppid: Int32, comm: String)] = [:]
         for line in result.stdoutText.split(whereSeparator: \.isNewline) {
             let parts = line.split(separator: " ", maxSplits: 2, omittingEmptySubsequences: true)
-            guard parts.count == 3, let pid = Int32(parts[0]),
-                  let ppid = Int32(parts[1]) else { continue }
-            parents[pid] = (ppid, String(parts[2]))
+            guard parts.count == 3, let pid = Int32(parts[0]), let ppid = Int32(parts[1]) else { continue }
+            table[pid] = (ppid, String(parts[2]))
         }
+        guard !table.isEmpty else { return processes }
         return processes.map { process in
-            guard let (ppid, command) = parents[process.pid] else { return process }
+            guard let row = table[proce
```

**File**: `AppPorts/Utils/DataDirScanner.swift` (modified, +19/-10)
```diff
@@ -877,7 +877,9 @@ actor DataDirScanner {
                     let baseCanonical = base.resolvingSymlinksInPath().path
                     return url.path.hasPrefix(base.path + "/") || canonical.hasPrefix(baseCanonical + "/")
                 }
-                guard insideContainerBase else { continue }
+                // 路径索引与离线保护不区分目录类型：挂载账本按路径生效，
+                // 应用数据页现在也能卷挂载 Application Support 这类非容器目录，
+                // 跳过它们会让这些目录失去挂载状态与离线保护。
                 mountRecordsByPath[url.path] = record
                 mountRecordsByPath[canonical] = record
                 if inspection.validationError == nil,
@@ -890,7 +892,8 @@ actor DataDirScanner {
                 }
                 if let bundleID = record.bundleIdentifier, !bundleID.isEmpty {
                     mountsByBundleID[bundleID, default: []].append(record)
-                } else {
+                } else if insideContainerBase {
+                    // 无归属信息的旧记录仍按容器路径匹配，非容器路径无从归属，跳过。
                     legacyMounts.append(record)
                 }
             }
@@ -1824,17 +1827,23 @@ actor DataDirScanner {
             let containerBases = ["Library/Containers", "Library/Group Containers"].map {
                 homeDir.appendingPathComponent($0).standardizedFileURL
             }
-            guard containerBases.contains(where: { base in
+            let insideContainerBase = containerBases.contains { base in
                 let canonical = base.resolvingSymlinksInPath().path
                 let source = url.resolvingSymlinksInPath().path
                 return url.path.hasPrefix(base.path + "/") || source.hasPrefix(canonical + "/")
-            }) else { continue }
-            let root = homeDir.appendingPathComponent("Library/Containers/" + bundleID).standardizedFileURL.path
-            let canonicalRoot = URL(fileURLWithPath: root).resolvingSymlinksInPath().path
-            let legacyIdentityMatches = record.bundleIdentifier == nil
-                && (url.path == root || url.path.hasPrefix(root + "/")
-                    || path == canonicalRoot || path.hasPrefix(canonicalRoot + "/"))
-            guard record.bundleIdentifier == bundleID || legacyIdentityMatches else { continue }
+            }
+            if insideContainerBase {
+                let root = homeDir.appendingPathComponent("Library/Containers/" + bundleID).standardizedFileURL.path
+                let canonicalRoot = URL(fileURLWithPath: root).resolvingSymlinksInPath().path
+                let legacyIdentityMatches = record.bundleIdentifier == nil
+                    && (url.path == root || url.path.hasPrefix(root + "/")
+                        || path == canonicalRoot || path.hasPrefix(canonicalRoot + "/"))
+                guard record.bundleIdentifier == bundleID || legacyIdentityMatches else { continue }
+            } else {
+                // 非容器挂载（Application Support、Caches 等）按归属信息校验：
+                // 没有归属信息的旧记录一律不归到具体应用，避免串目录。
+                guard record.bundleIdentifier == bundleID else { continue }
+            }
             mountRecordsByPath[url.path] = record
             mountRecordsByPath[path] = record
             // Offline guards hide external data even when automatic mounting is not paused.
```

**File**: `AppPorts/Views/Components/CustomDirRowView.swift` (modified, +8/-2)
```diff
@@ -113,17 +113,23 @@ struct CustomDirRowView: View {
                     Button("还原到本地".localized) { onRestore(entry) }
                 }
             } else if entry.kind == .local,
-                      [CustomDirStatus.pendingMount, CustomDirStatus.volumeMissing].contains(entry.status),
+                      [CustomDirStatus.pendingMount, CustomDirStatus.volumeMissing,
+                       CustomDirStatus.waitingForUnlock].contains(entry.status),
                       let onMount {
                 Divider()
-                Button("挂载卷".localized) { onMount(entry) }
+                Button(entry.status == CustomDirStatus.waitingForUnlock ? "解锁卷".localized : "挂载卷".localized) {
+                    onMount(entry)
+                }
             }
             if showsDeleteLinkButton {
                 Divider()
                 Button("断开链接".localized) { onDeleteLink(entry) }
             }
             Divider()
+            // 卷还挂着时移除记录会删掉配置却留下 ContainerMountRecord：
+            // 行消失了，卸载/还原入口也跟着消失，只能从账本里手动收拾。
             Button("移除记录".localized) { onRemove(entry.config) }
+                .disabled(entry.status == CustomDirStatus.mounted)
         }
     }
 }
```

**File**: `AppPorts/Views/CustomDirsView.swift` (modified, +9/-2)
```diff
@@ -488,7 +488,12 @@ struct CustomDirsView: View {
                 guard isVisible, refreshRequestID == requestID, configs == requestedConfigs else { return }
                 pairs = result
                 selectedLocalIDs.formIntersection(Set(result.map(\.local.id)))
-                selectedExternalIDs.formIntersection(Set(result.map(\.external.id)))
+                // 外部列对卷挂载展示的是本地条目（存 local.id），链接行存 external.id，
+                // 两个都要保留，否则每次刷新都会把卷行的选中清掉。
+                selectedExternalIDs.formIntersection(
+                    Set(result.map(\.external.id))
+                        .union(result.filter { $0.config.isVolumeCarrier }.map(\.local.id))
+                )
                 isScanning = false
             }
         }
@@ -784,7 +789,9 @@ struct CustomDirsView: View {
                     showError = true
                     return
                 }
-                NSLog("[AppPorts][writers] submit path=%@ detected=%d", source.path, writers.count)
+                AppLogger.shared.logContext("提交目录任务前的写入者检查", details: [
+                    ("path", source.path), ("detected", String(writers.count))
+                ])
                 guard !writers.isEmpty else { continue }
                 let allowed = await WriterInterventionPanel.shared.present(targetPath: source.path, processes: writers)
                 guard allowed else {
```

---

### Incident Patch 3: `98881c74` (2026-12-04)
**Commit Message**: fix(diagnostics): 补齐 plist 卷名、转义 JSON 路径、扩展路径字段与占位符续扫脱敏（Build 124）

- 扩展 XML plist 脱敏规则：除 VolumeName 外，同步覆盖 diskutil info/apfs list 输出中的
  IORegistryEntryName 与 Name 字段（保留系统固定卷名，AppPorts-* 走卷名脱敏，其余用户
  外置盘卷名统一替换为 <redacted-volume>）。
- 升级结构化字段识别：补齐 external_path、local_path、old_path、real_path、original_path、
  retained_path、library_path、failing_path、recorded_application_path、current_directory、
  volume_root、existing_destination、backup、mount、unclaimed_paths、item_name，并增加
  *_path / *_paths / *_directory / *_dir / *_root 后缀自动识别，防止后续新增日志字段漏网。
- 新增对日志内嵌 JSON 转义路径（\/Users\/... 与 \/Volumes\/...）的识别与保留转义脱敏。
- 允许路径正则识别已知占位符（<redacted-user> / <redacted-volume> / <item_...> / <account_...>），
  修复含占位符路径在 < 处截断导致后续子目录跳过脱敏的问题（继续避开 XML 结束标签）。
- 优化 task_title 中 Group Containers: / Containers: 等分类前缀的拆段脱敏，消除误标
  [special_chars] 并复用同路径段代号；移除 DiagnosticRedaction 中的无用可变变量警告。
- 递增 Build 号至 124，补充回归单测并更新决策记录。

**File**: `.agents/notes/implemented/architecture/2026-12-04-诊断包路径脱敏与本机代号反查.md` (modified, +4/-4)
```diff
@@ -20,7 +20,7 @@ Status: implemented
   - 可选 `share_safe_full_paths`（由用户在 `DiagnosticExportDialog` 勾选“允许包含完整文件名与子目录路径”开启，仍隐藏用户名、外置盘名、`drive_name`、网络共享与主机名）。
 - **白名单保留范围**：保留系统与标准目录骨架（`/Applications`、`~/Documents`、`~/Library/Containers/.../Data/...`、`AppPorts` 固定目录、常见工具根目录）、`.app` 应用包名及其标准内部结构、容器 Bundle ID（如 `com.tencent.xinWeChat`、`com.tencent.qq`）、文件扩展名与系统特殊文件名（`.DS_Store`、`._*`、`.icloud` 等）。
 - **匿名化与一致性**：单次导出生成独立临时随机盐值（不落盘），社交账号目录映射为 `<account_xxxx>`，其余敏感路径段映射为 `<item_xxxx>`（保留安全扩展名，并在名称超 180 字节、NFD、控制字符、特殊符号或首尾空白时附加技术特征标签）；同一路径段在主日志、追踪日志、`recent-operations.json`、`recent-failures.json` 以及绝对路径、相对路径和裸文件名中保持 100% 一致，跨次导出不可关联。
-- **双层管线补齐漏网**：结合字段感知脱敏（路径类字段、`drive_name`、`task_title`、`issues`、自定义日志名）与全文扫描兜底（绝对路径、`file://` 百分号解码、`AppPorts-*` 自定义 APFS 卷名、`wxid_`、已知错误文案后相对路径、`*.local` 与本机主机名）。
+- **双层管线补齐漏网**：结合字段感知脱敏（显式路径键 + `*_path`/`*_paths`/`*_directory`/`*_dir`/`*_root` 后缀自动识别、`drive_name`、`item_name`、`task_title`（保留 `Group Containers: ` 等分类前缀并复用同段代号）、`issues`、自定义日志名）与全文扫描兜底（绝对路径含已有占位符续扫、`file://` 百分号解码、内嵌 JSON 转义路径 `\/Users\/...`/`\/Volumes\/...`、`diskutil` XML 的 `VolumeName`/`IORegistryEntryName`/`Name`、`AppPorts-*` 自定义 APFS 卷名、`wxid_`、已知错误文案后相对路径、`*.local` 与本机主机名）。
 - `diagnostic-summary.json` / `diagnostic-summary.txt` 显式输出 `redaction_mode`、`full_file_names_included` 与 `export_id`。本地原始日志文件与界面报错提示保持明文不变。
 
 ### 2. 单文件报错非隐私体检单（仅出错路径采集）
@@ -54,9 +54,9 @@ Status: implemented
 
 ## Verification
 
-- 专项单元测试与本地化审计全部通过（共 118 项，1 项性能基准默认跳过，0 失败）：
-  - `AppLoggerTests`：29/29 通过（覆盖绝对路径/相对路径/裸文件名脱敏、微信 `wxid_` 与 QQ 数字账号 `<account_...>`、外盘子目录、`drive_name`、`AppPorts-*` APFS 卷名、`task_title`、`file://` 百分号编码、`*.local` 主机名、自定义日志名、同包跨文件代号一致性与跨导出隔离、完整路径放开模式、真实 ZIP 打包零对照表泄露、`0700`/`0600` 权限、10 份上限淘汰、整行与单代号反查、单查目录代号前缀截断、多路径主显示与 Finder 定位对齐、`lstat` 隐藏目录/悬空软链与无权限父目录回退、`clearLog` 联动清除、非隐私体检单不含用户名）。
+- 专项单元测试与本地化审计全部通过（共 119 项，1 项性能基准默认跳过，0 失败）：
+  - `AppLoggerTests`：30/30 通过（覆盖绝对路径/相对路径/裸文件名脱敏、微信 `wxid_` 与 QQ 数字账号 `<account_...>`、外盘子目录、`drive_name`、`item_name`、`*_path` 后缀扩展键、`diskutil` XML `VolumeName`/`IORegistryEntryName`/`Name`、内嵌 JSON 转义路径 `\/Users\/...`、含占位符路径续扫、`AppPorts-*` APFS 卷名、`task_title` 分类前缀对齐、`file://` 百分号编码、`*.local` 主机名、自定义日志名、同包跨文件代号一致性与跨导出隔离、完整路径放开模式、真实 ZIP 打包零对照表泄露、`0700`/`0600` 权限、10 份上限淘汰、整行与单代号反查、单查目录代号前缀截断、多路径主显示与 Finder 定位对齐、`lstat` 隐藏目录/悬空软链与无权限父目录回退、`clearLog` 联动清除、非隐私体检单不含用户名）。
   - `LocalizationAuditTests`：29/29 通过（验证 19 条新增词条全覆盖 22 种语言、无过期键、无未本地化 AppKit 字符串、盲文/繁中/占位符全部合规）。
   - `AppDataMigrationPreparationTests`：4/4 通过；`TreeCopySessionTests`：55/55 通过（1 项 benchmark 跳过）。
-- Release 双架构（`arm64` + `x86_64`）`xcodebuild clean build` 成功（`2.6.0 (123)`，Hardened Runtime 签名校验通过），且 `verify-agent-note-tree.ts` / `verify-agent-note-format.ts` / `verify-archived-agent-notes.ts` 全部通过。
+- Release 双架构（`arm64` + `x86_64`）`xcodebuild clean build` 成功（`2.6.0 (124)`，Hardened Runtime 签名校验通过），22 份真实样本复测 0 泄露且 `-warnings-as-errors` 零编译警告，`verify-agent-note-tree.ts` / `verify-agent-note-format.ts` / `verify-archived-agent-notes.ts` 全部通过。
 - 范围边界：未在本机运行全量 CI 套件（遵循仓库对一次性 runner 的要求），未进行图形界面手工点击录制，已替换安装本机 `/Applications/AppPorts.app` 供直接体验核对。
```

**File**: `AppPorts.xcodeproj/project.pbxproj` (modified, +2/-2)
```diff
@@ -392,7 +392,7 @@
 				"CODE_SIGN_IDENTITY[sdk=macosx*]" = "Apple Development";
 				CODE_SIGN_STYLE = Automatic;
 				COMBINE_HIDPI_IMAGES = YES;
-				CURRENT_PROJECT_VERSION = 123;
+				CURRENT_PROJECT_VERSION = 124;
 				DEAD_CODE_STRIPPING = YES;
 				DEVELOPMENT_TEAM = MQ7XG7WM3F;
 				ENABLE_APP_INTENTS_METADATA_PROVIDER = NO;
@@ -429,7 +429,7 @@
 				"CODE_SIGN_IDENTITY[sdk=macosx*]" = "Apple Development";
 				CODE_SIGN_STYLE = Automatic;
 				COMBINE_HIDPI_IMAGES = YES;
-				CURRENT_PROJECT_VERSION = 123;
+				CURRENT_PROJECT_VERSION = 124;
 				DEAD_CODE_STRIPPING = YES;
 				DEVELOPMENT_TEAM = MQ7XG7WM3F;
 				ENABLE_APP_INTENTS_METADATA_PROVIDER = NO;
```

**File**: `AppPorts/Services/DiagnosticRedaction.swift` (modified, +129/-25)
```diff
@@ -56,8 +56,11 @@ final class DiagnosticRedactionSession: @unchecked Sendable {
         "path", "standardized_path", "parent_path",
         "symlink_target", "contents_symlink_target", "macos_symlink_target",
         "relative_path", "source", "destination", "source_path", "destination_path",
+        "external_path", "local_path", "old_path", "real_path", "original_path",
+        "retained_path", "library_path", "failing_path", "recorded_application_path",
         "mount_point", "target_mount_point", "current_mount_point",
         "external_root", "external_directory", "local_apps_directory",
+        "current_directory", "volume_root", "existing_destination", "backup", "mount",
         "bundle_path", "target", "log_file", "new_path", "directory",
         "app_path", "identity_bundle_path", "real_app_path",
         "executable", "previous_executable", "plist",
@@ -73,11 +76,15 @@ final class DiagnosticRedactionSession: @unchecked Sendable {
         "application_path", "related_record_path", "lock_path"
     ]
 
-    private static let multiLinePathKeys: Set<String> = ["resource_paths"]
+    private static let nonPathSuffixKeys: Set<String> = [
+        "is_directory", "directory_count", "path_utf8_bytes"
+    ]
+    private static let multiLinePathKeys: Set<String> = ["resource_paths", "unclaimed_paths"]
     private static let commaSeparatedPathKeys: Set<String> = ["roots"]
     private static let issueListKeys: Set<String> = ["issues"]
     private static let logFileNameKeys: Set<String> = ["log_file_name", "trace_log_file_name"]
-    private static let taskTitleKeys: Set<String> = ["task_title"]
+    private static let taskTitleKeys: Set<String> = ["task_title", "title"]
+    private static let itemNameKeys: Set<String> = ["item_name"]
     private static let errorDescriptionKeys: Set<String> = [
         "error_description", "error_underlying_description", "error_NSDebugDescription",
         "cause_description", "cause_underlying_description", "cause_NSDebugDescription",
@@ -166,11 +173,21 @@ final class DiagnosticRedactionSession: @unchecked Sendable {
         "Application", "Support", "Library", "Containers"
     ]
 
+    private static let taskCategoryPrefixes: [String] = [
+        "Group Containers: ", "Containers: ", "Application Support: ",
+        "Caches: ", "Preferences: ", "Saved Application State: ", "Logs: "
+    ]
+
+    private static let systemAPFSVolumeNames: Set<String> = [
+        "Macintosh HD", "Macintosh HD - Data", "Preboot", "Recovery", "VM",
+        "Update", "Data", "Hardware", "xART", "iSCPreboot", "AppleAPFSMedia"
+    ]
+
     private static let networkShareRegex = try! NSRegularExpression(
         pattern: #"(?i)\b(smb|afp|cifs|nfs)://[^\s"'<>]+"#
     )
-    private static let plistVolumeNameRegex = try! NSRegularExpression(
-        pattern: #"(<key>VolumeName</key>\s*<string>)[^<]*(</string>)"#
+    private static let plistVolumeEntryRegex = try! NSRegularExpression(
+        pattern: #"(<key>(VolumeName|IORegistryEntryName|Name)</key>\s*<string>)([^<]*)(</string>)"#
     )
     private static let usersPathRegex = try! NSRegularExpression(
         pattern: #"/Users/[^/\r\n"',;<>]+"#
@@ -184,8 +201,11 @@ final class DiagnosticRedactionSession: @unchecked Sendable {
     private static let fileURLRegex = try! NSRegularExpression(
         pattern: #"file:///[^\s"'<>|,;）\)\]]+"#
     )
+    private static let escapedJSONPathRegex = try! NSRegularExpression(
+        pattern: #"\\/(?:Users|Volumes|Applications|Library|System|private|var|tmp)\\/(?:<(?:redacted-user|redacted-volume|(?:item|account)_[0-9a-f]{4,16})>|[^\r\n"'<>|,;）\)\]])+"#
+    )
     private static let absolutePathInTextRegex = try! NSRegularExpression(
-        pattern: #"(?:~/|/(?:Users|Volumes|Applications|Library|System|private|var|tmp)/)[^\r\n"'<>|,;）\)\]]+"#
+        pattern: #"(?:~/|/(?:Users|Volumes|Applications|Library|System|private|var|tmp)/)(?:<(?:redacted-user|redacted-volume|(?:item|account)_[0-9a-f]{4,16})>|[^\r\n"'<>|,;）\)\]])+"#
     )
     private static let apfsVolumeNameRegex = try! NSRegularExpression(
         pattern: #"\bAppPorts-(?!Diagnostic-|update-)([^\s"'<>/,;）\)\]]+)"#
@@ -294,8 +314,8 @@ final class DiagnosticRedactionSession: @unchecked Sendable {
     /// 对自由日志文本或完整多行日志执行脱敏。
     nonisolated func redactLogText(_ rawText: String) -> String {
         guard !rawText.isEmpty else { return rawText }
-        // 先处理跨行 XML plist VolumeName，再逐行做字段感知与全文脱敏
-        let plistProtected = replaceRegex(Self.plistVolumeNameRegex, in: rawText, template: "$1<redacted-volume>$2")
+        // 先处理跨行 XML plist 卷名字段（VolumeName / IORegistryEntryName / Name），再逐行做字段感知与全文脱敏
+        let plistProtected = redactPlistVolumeEntries(in: rawText)
         let lines = plistProtected.components(separatedBy: "\n")
         return lines.map(redactSingleLogLine).joined(separator: "\n")
     }
@@ -331,10 +351,13 @@ final class DiagnosticRedactionSession: @unchecked Sendable {
             if Sel
```

**File**: `AppPortsTests/AppLoggerTests.swift` (modified, +60/-0)
```diff
@@ -1120,6 +1120,66 @@ final class AppLoggerTests: XCTestCase {
         XCTAssertTrue(dirLookup.resolvedPaths.contains("/Volumes/hano/appdisks/AppPorts_Tools/.gradle"))
     }
 
+    func testRedactionCoversPlistRegistryNamesEscapedJSONPathsExtraKeysPlaceholderContinuationAndTaskPrefixes() {
+        let raw = """
+        \t<key>IORegistryEntryName</key>
+        \t<string>Devil</string>
+        \t<key>Name</key>
+        \t<string>Data_b</string>
+        \t<key>Name</key>
+        \t<string>Macintosh HD</string>
+        \t<key>IORegistryEntryName</key>
+        \t<string>AppPorts-com.tencent.WeWorkMac-cefcache-87cb09</string>
+        \t<key>IORegistryEntryName</key>
+        \t<string>AppPorts-CorpSecret-cs-918e28</string>
+        [2026-10-15 17:38:24] [ERROR] [session:TEST] [pid:1]   external_path: /Volumes/<redacted-volume>/00_System_Infra/SecretProject
+        [2026-10-15 17:38:24] [ERROR] [session:TEST] [pid:1]   local_path: /Users/alice/Documents/SecretProject
+        [2026-10-15 17:38:24] [ERROR] [session:TEST] [pid:1]   item_name: SecretProject
+        [2026-10-15 17:38:24] [ERROR] [session:TEST] [pid:1]   item_name: WeChat.app
+        [2026-10-15 17:38:24] [ERROR] [session:TEST] [pid:1]   custom_backup_path: /Volumes/Devil/PrivateBackup/Report.pdf
+        [2026-11-25 22:52:00] [ERROR] [session:TEST] [pid:1]   task_title: 正在还原「Group Containers: appstore」
+        [2026-11-25 22:52:00] [ERROR] [session:TEST] [pid:1]   path: ~/Library/Group Containers/6N38VWS5BX.ru.keepcoder.Telegram/appstore
+          "asiSignatures" : ["failed integrity checks for container at \\/Users\\/alice_real\\/Library\\/Containers\\/com.tencent.WeWorkMac\\/Data: Invalid argument"],
+        """
+
+        let session = DiagnosticRedactionSession(mode: .redactedPaths)
+        let redacted = session.redactLogText(raw)
+
+        // 1. Plist IORegistryEntryName & Name redact user external volumes while keeping system & standard AppPorts volume names.
+        XCTAssertTrue(redacted.contains("<key>IORegistryEntryName</key>\n\t<string><redacted-volume></string>"))
+        XCTAssertTrue(redacted.contains("<key>Name</key>\n\t<string><redacted-volume></string>"))
+        XCTAssertTrue(redacted.contains("<key>Name</key>\n\t<string>Macintosh HD</string>"))
+        XCTAssertTrue(redacted.contains("<string>AppPorts-com.tencent.WeWorkMac-cefcache-87cb09</string>"))
+        XCTAssertFalse(redacted.contains("Devil"))
+        XCTAssertFalse(redacted.contains("Data_b"))
+        XCTAssertFalse(redacted.contains("CorpSecret"))
+
+        // 2. Placeholder-containing paths and extra path/item_name keys are redacted cleanly.
+        XCTAssertFalse(redacted.contains("00_System_Infra"))
+        XCTAssertFalse(redacted.contains("SecretProject"))
+        XCTAssertFalse(redacted.contains("PrivateBackup"))
+        XCTAssertFalse(redacted.contains("Report.pdf"))
+        XCTAssertTrue(redacted.contains("item_name: WeChat.app"))
+        XCTAssertTrue(redacted.contains(".pdf"))
+
+        // 3. JSON-escaped paths redact username while preserving JSON escaping and trailing error text.
+        XCTAssertFalse(redacted.contains("alice_real"))
+        XCTAssertTrue(redacted.contains(#"\/Users\/<redacted-user>\/Library\/Containers\/com.tencent.WeWorkMac\/Data: Invalid argument"#))
+
+        // 4. task_title preserves category prefix without spurious [special_chars] and matches the path token.
+        XCTAssertFalse(redacted.contains("[special_chars]"))
+        XCTAssertTrue(redacted.contains("正在还原「Group Containers: <item_"))
+        let tokenRegex = try! NSRegularExpression(pattern: #"<item_[0-9a-f]+>"#)
+        let titleLine = redacted.components(separatedBy: "\n").first { $0.contains("task_title:") }!
+        let pathLine = redacted.components(separatedBy: "\n").first { $0.contains("6N38VWS5BX.ru.keepcoder.Telegram/") }!
+        let titleMatch = tokenRegex.firstMatch(in: titleLine, range: NSRange(titleLine.startIndex..<titleLine.endIndex, in: titleLine))!
+        let pathMatch = tokenRegex.firstMatch(in: pathLine, range: NSRange(pathLine.startIndex..<pathLine.endIndex, in: pathLine))!
+        XCTAssertEqual(
+            String(titleLine[Range(titleMatch.range, in: titleLine)!]),
+            String(pathLine[Range(pathMatch.range, in: pathLine)!])
+        )
+    }
+
     private func stringValues(in value: Any) -> [String] {
         if let string = value as? String { return [string] }
         if let array = value as? [Any] { return array.flatMap(stringValues) }
```

#### Recent Merged Pull Requests:
- **PR #125** (2026-12-05): feat: 工具目录补充开发相关目录并细分 ~/.local (@x22x22)
- **PR #122** (2026-12-04): feat: 允许创建不限容量的 APFS 卷，卷挂载成为目录迁移的可选载体 (@x22x22)
- **PR #121** (closed): feat: 关闭或最小化窗口后隐藏 Dock 图标（含菜单栏入口） (@x22x22)
- **PR #120** (2026-11-30): feat: 支持自定义外置目录名（不影响已有迁移） (@x22x22)
- **PR #119** (2026-11-28): chore(deps): bump katex and mermaid in /User_docs (@dependabot[bot])
- **PR #118** (2026-11-28): chore(deps): bump compression and serve in /User_docs (@dependabot[bot])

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

## X. transfer): 修复受保护应用管理员授权卡死、阶段误报与前台重试问题（Build 122）

**RULE**:
When implementing operations in `.agents/notes/implemented/bug-fix/2026-10-20-root应用迁移授权.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in wzh4869/AppPorts. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e6f80bab`: transfer): 修复受保护应用管理员授权卡死、阶段误报与前台重试问题（Build 122）. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.agents/notes/implemented/bug-fix/2026-10-20-root应用迁移授权.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
`retryTransfer` 默认作为后台维护路径，不弹授权框；前台异常恢复弹窗（`AppMigrationTaskRecoveryView`）显式传入 `allowsAdministratorPrompt: true` 以允许用户主动重试时重新获得授权机会，同时用户直接再次发起迁移也会通过 start/resume 获得授权机会；交换完成但清理待授权的事务仍保留原记录和基线。恢复格式与原件位置不变。

> 后续演进：关于管理员授权执行器改为独立可取消 `/usr/bin/osascript` 子进程（两阶段超时与标记文件协作）、提权判定扩展至 App Store 与非当前用户属主应用、以及「App 管理」权限前置引导，见[管理员授权可取消、分阶段超时与受保护应用重试](../../implemented/bug-fix/2026-12-04-管理员授权可取消与受保护应用重试.md)。
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
`retryTransfer` 是后台维护路径，不弹授权框。用户主动重试迁移会通过 start/resume 再次获得授权机会；交换完成但清理待授权的事务仍保留原记录和基线。恢复格式与原件位置不变。
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e6f80bab` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
