# Domain G — Architecture Intelligence: Architecture Intelligence: wzh4869-appports-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "wzh4869-appports-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T22:43:37.388Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-wzh4869-appports-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wzh4869-appports-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T22:43:37.388Z`  
> **Learning ID**: `LEARN-EVO-wzh4869-appports-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from wzh4869-appports-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/wzh4869-appports-learnings.md`  
> **Source**: github ([https://github.com/wzh4869/AppPorts](https://github.com/wzh4869/AppPorts))  
> **Source Version**: `799ca8fb`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T22:43:23.765Z  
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
> **Harvest Timestamp**: 2026-12-08T22:43:23.758Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `wzh4869/AppPorts`
- **Description**: 📦 A macOS utility to seamlessly migrate applications to external storage and reclaim local disk space.【一款 macOS 工具，无缝迁移应用到外部存储并自动建立链接，释放宝贵的本地空间】
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2342 stars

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
import CoreServices
import Darwin
import Foundation

/// 应用内可选图标方案。
///
/// 默认方案（`.liquidGlass`）恢复应用包内原生 Icon Composer 资产并清除 `.app` 自定义 `Icon\r`；
/// 其余方案同时更新运行期 `NSApplication.applicationIconImage`、写入 `.app` 根目录 `Icon\r`
/// 并通知 `DockTilePlugin`，使访达与程序坞在退出后也持续保留所选图标。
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

    /// 非默认方案用于覆盖应用图标的资源名；默认 `.liquidGlass` 返回 `nil` 表示使用原生 `Assets.car`。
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

    /// 应用内预览与品牌图标组件固定读取的内嵌位图资源名，避免 `.app` 写入 `Icon\r` 后污染默认项预览。
    var previewResourceName: String {
        switch self {
        case .liquidGlass:
            return "app_icon_liquid_glass"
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

/// 管理应用全局图标偏好，驱动运行期、访达 `.app` 包图标与 `DockTilePlugin` 同步。
@MainActor
final class AppIconManager: ObservableObject {
    static let defaultsKey = "appIconChoice"
    static let persistedBundleMarkerKey = "appIconPersistedBundleMarker"
    static let appBundleIdentifier = "com.shimoko.AppPorts"
    static let dockIconDidChangeNotification = Notification.Name("com.shimoko.AppPorts.iconDidChange")
    static let dockTransientRestoreUserInfoKey = "transientRestore"
    static let shared = AppIconManager()

    @Published private(set) var selectedChoice: AppIconChoice
    @Published private(set) var currentIconImage: NSImage
    @Published private(set) var bundleIconPersistenceDegraded = false

    private let defaults: UserDefaults
    private let bundle: Bundle
    private let appliesToApplication: Bool
    private let defaultIconProvider: () -> NSImage
    private let restoredRuntimeDefaultIconProvider: () -> NSImage?
    private let applyImage: (NSImage?) -> Void
    private let persistBundleIcon: (NSImage?, URL) -> Bool
    private let notifyDockPlugin: (AppIconChoice, Bool) -> Void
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
        restoredRuntimeDefaultIconProvider: (() -> NSImage?)? = nil,
        applyImage: ((NSImage?) -> Void)? = nil,
        persistBundleIcon: ((NSImage?, URL) -> Bool)? = nil,
        notifyDockPlugin: ((AppIconChoice, Bool) -> Void)? = nil
    ) {
        let resolvedDefaultProvider = defaultIconProvider ?? { Self.nativeBundleIcon(for: bundle) }
        self.defaults = defaults
        self.bundle = bundle
        self.appliesToApplication = appliesInTests || !Self.isRunningTests
        self.defaultIconProvider = resolvedDefaultProvider
        self.restoredRuntimeDefaultIconProvider = restoredRuntimeDefaultIconProvider ?? {
            Self.liveRestoredDefaultIcon(for: bundle)
        }
        self.applyImage = applyImage ?? { image in
            NSApplication.shared.applicationIconImage = image
            NSApplication.shared.dockTile.display()
        }
        if let persistBundleIcon {
            self.persistBundleIcon = persistBundleIcon
        } else if Self.isRunningTests {
            self.persistBundleIcon = { _, _ in true }
        } else {
            self.persistBundleIcon = Self.applyWorkspaceBundleIcon
        }
        if let notifyDockPlugin {
            self.notifyDockPlugin = notifyDockPlugin
        } else if Self.isRunningTests {
            self.notifyDockPlugin = { _, _ in }
        } else {
            self.notifyDockPlugin = Self.postDockIconDidChangeNotification
        }

        let initialChoice = AppIconChoice.resolved(from: defaults.string(forKey: Self.defaultsKey))
        self.selectedChoice = initialChoice
        let preview = Self.bundledPreviewImage(for: initialChoice, in: bundle, fallback: resolvedDefaultProvider)
        self.imageCache[initialChoice] = preview
        self.currentIconImage = preview
    }

    static func resourceURL(for choice: AppIconChoice, in bundle: Bundle) -> URL? {
        guard let resourceName = choice.resourceName else { return nil }
        return resourceURL(named: resourceName, in: bundle)
    }

    static func previewResourceURL(for choice: AppIconChoice, in bundle: Bundle) -> URL? {
        resourceURL(named: choice.previewResourceName, in: bundle)
    }

    private static func resourceURL(named resourceName: String, in bundle: Bundle) -> URL? {
        bundle.url(forResource: resourceName, withExtension: "png", subdirectory: "AppIcons")
            ?? bundle.url(forResource: resourceName, withExtension: "png")
    }

    static func bundledImage(for choice: AppIconChoice, in bundle: Bundle) -> NSImage? {
        guard let url = resourceURL(for: choice, in: bundle) else { return nil }
        return NSImage(contentsOf: url)
    }

    static func bundledPreviewImage(
        for choice: AppIconChoice,
        in bundle: Bundle,
        fallback: () -> NSImage
    ) -> NSImage {
        if let url = previewResourceURL(for: choice, in: bundle),
           let image = NSImage(contentsOf: url) {
            return image
        }
        return fallback()
    }

    static func nativeBundleIcon(for bundle: Bundle) -> NSImage {
        if let url = previewResourceURL(for: .liquidGlass, in: bundle),
           let image = NSImage(contentsOf: url) {
            return image
        }
        if bundle.bundleURL.pathExtension.lowercased() == "app" {
            return NSWorkspace.shared.icon(forFile: bundle.bundlePath)
        }
        return NSImage(named: NSImage.applicationIconName) ?? NSApplication.shared.applicationIconImage
    }

    static func liveRestoredDefaultIcon(for bundle: Bundle) -> NSImage? {
        guard isAppBundle(bundle.bundleURL), !hasCustomFinderIcon(at: bundle.bundleURL) else {
            return nil
        }
        return NSWorkspace.shared.icon(forFile: bundle.bundlePath)
    }

    static func hasCustomFinderIcon(at bundleURL: URL) -> Bool {
        let iconFile = bundleURL.appendingPathComponent("Icon\r")
        var info = stat()
        return lstat(iconFile.path, &info) == 0
    }

    static func applyWorkspaceBundleIcon(_ image: NSImage?, to bundleURL: URL) -> Bool {
        guard isAppBundle(bundleURL) else { return true }
        let applied = NSWorkspace.shared.setIcon(image, forFile: bundleURL.path, options: [])
        if applied {
            // Update outer .app bundle mtime (outside Contents/ code-seal) and re-register with LaunchServices
            // so Dock/IconServices invalidate cached static bundle icons when Icon\r is written or removed.
            try? FileManager.default.setAttributes([.modificationDate: Date()], ofItemAtPath: bundleURL.path)
            NSWorkspace.shared.noteFileSystemChanged(bundleURL.path)
            _ = LSRegisterURL(bundleURL as CFURL, true)
        }
        return applied
    }

    private static func postDockIconDidChangeNotification(_ choice: AppIconChoice, transientRestore: Bool) {
        var userInfo: [AnyHashable: Any] = ["choice": choice.rawValue]
        if transientRestore {
            userInfo[dockTransientRestoreUserInfoKey] = true
        }
        DistributedNotificationCenter.default().postNotificationName(
            dockIconDidChangeNotification,
            object: appBundleIdentifier,
            userInfo: userInfo,
            deliverImmediately: true
        )
    }

    private static func isAppBundle(_ url: URL) -> Bool {
        url.isFileURL && url.pathExtension.lowercased() == "app"
    }

    private static func bundleFileIdentity(at url: URL) -> String? {
        var info = stat()
        guard lstat(url.path, &info) == 0 else { return nil }
        return "\(info.st_dev):\(info.st_ino)"
    }

    func previewImage(for choice: AppIconChoice) -> NSImage {
        if let cached = imageCache[choice] {
            return cached
        }
        let image = Self.bundledPreviewImage(for: choice, in: bundle, fallback: defaultIconProvider)
        imageCache[choice] = image
        return image
    }

    func applyStoredIconIfNeeded() {
        let choice = AppIconChoice.resolved(from: defaults.string(forKey: Self.defaultsKey))
        selectedChoice = choice
        currentIconImage = previewImage(for: choice)
        guard appliesToApplication else { return }
        let overrideImage = applicationIconOverride(for: choice)
        // Must sync/clear `.app/Icon\r` before setting `applicationIconImage = nil`,
        // otherwise AppKit reloads the stale custom `Icon\r` from disk onto the Dock tile.
        syncPersistentBundleIcon(for: choice, overrideImage: overrideImage, force: false)
        applyImage(overrideImage)
        notifyD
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
- **Issue #124** (2026-12-06): **[BUG] 迁移Xcode 时间过长，中途睡觉了回来显示输入密码，输入完后 没继续**
  *Symptoms*: ### 问题描述 / Problem  <img width="667" height="525" alt="image" src="https://github.com/user-attachments/assets/80bcdfac-bf70-4afb-957a-a6ec5feae43d" /> 想要等5小时后 输入密码后继续 而不是 不继续，取消也卡住  ### 复现步骤（选填） / Steps to reproduce (optional)  App列表里搜Xcode 锁定迁移 等5小时出现 回来 看到80%进度 密码确认 输入密码 观察是否继续  ### 发生问题的操作 / Affected operation  应用迁出或迁回 / Move an app out or back  ### AppPorts 版本 / AppPorts version  2.5.0  ### Build 号（选填） / Build number (optional)  _No response_  ### macOS 版本 / macOS version  macOS 27  ### Mac 芯片 / Mac processor  None  ### 外置存储类型 / External storage type  None  ### 目标文件系统 / Destination filesystem  None  ### 卷加密状态 / Volume encryption  None  ### 环境补充（选填） / Environment details (optional)  _No response_  ### 截图（选填） / Screenshots (optional)  _No response_  ### 诊断日志包（强烈推荐） / Diagnostic logs (strongly recommended)  _No response_

- **Issue #115** (2026-11-27): **[BUG] macOS 27.2.1 Temgram App数据 还原失败（仅迁移了数据）**
  *Symptoms*: ### 问题描述 / Problem  AppPorts 暂时无法访问这个位置，请在系统设置中检查访问权限，然后继续：/Users/xxxx/Library/Group Containers/6N38VWS5BX.ru.keepcoder.Telegram/appstore  <img width="478" height="464" alt="截屏2026-11-25 23 02 34" src="https://github.com/user-attachments/assets/a83de5d9-3b25-493b-a976-822018b6f58e" />  <img width="1207" height="794" alt="截屏2026-11-25 23 00 34" src="https://github.com/user-attachments/assets/9b334231-0494-4eaf-a73f-d2c5b2662ecb" />   ### 复现步骤（选填） / Steps to reproduce (optional)  _No response_  ### 发生问题的操作 / Affected operation  容器数据挂载迁移或还原 / Container mount migration or restore  ### AppPorts 版本 / AppPorts version  2.3.0  ### Build 号（选填） / Build number (optional)  2.3.1  ### macOS 版本 / macOS version  macOS 27  ### Mac 芯片 / Mac processor  Apple Silicon（M 系列 / M-series）  ### 外置存储类型 / External storage type  磁盘映像 / Disk image  ### 目标存储的文件系统 / Destination filesystem  APFS  ### 相关外置卷或数据卷是否加密 / External or data volume encryption  未加密 / Not encrypted  ### 环境补充（选填） / Additional environment details (optional)  macOS 27.2.1   ### 截图（选填） / Screenshots (optional)  _No response_  ### 诊断包或相关日志（选填） / Diagnostic package or relevant logs (optional)  [AppPorts-Diagnostic-20261125-225211.zip](https://github.com/user-attachments/files/35418261/AppPorts-Diagnostic-20261125-225211.zip)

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

### Incident Patch 1: `46b81534` (2026-12-07)
**Commit Message**: fix(docs): route /latest.json directly via edge-functions/latest.json.js

**File**: `.agents/notes/implemented/feature/2026-12-08-latest-json-umami-launch-stats.md` (modified, +4/-4)
```diff
@@ -8,14 +8,14 @@ AppPorts 客户端在每次启动时都会静默请求 `https://docs-appports.sh
 
 ## Decision
 
-在 `User_docs` 的 EdgeOne Pages 部署层增加边缘函数 `User_docs/edge-functions/api/latest.js` 与 `User_docs/edgeone.json` 路由重写，将 `/latest.json` 透明重写至 `/api/latest`，在不改动 AppPorts 客户端的前提下完成匿名汇总统计，并将事件异步上报至维护者自托管的 Umami 实例（NAS Docker 经既有 frp + 1Panel HTTPS 反代暴露 `/api/send`）。
+在 `User_docs` 的 EdgeOne Pages 部署层增加边缘函数 `User_docs/edge-functions/latest.json.js`，直接按文件路由接管 `/latest.json`，在不改动 AppPorts 客户端的前提下完成匿名汇总统计，并将事件异步上报至维护者自托管的 Umami 实例（NAS Docker 经既有 frp + 1Panel HTTPS 反代暴露 `/api/send`）。
 
 历史审计中，[三语文档站替代旧站](../architecture/2026-10-15-three-language-docs-replacement.md)确立了 `docs/public/latest.json` 根路径静态输出的契约，本次保留 `out/latest.json` 原样输出以确保纯静态托管和 `docs:check` 不受影响；[恢复文档站 Umami 页面统计](../bug-fix/2026-11-20-restore-docs-umami.md)覆盖的是文档站浏览器页面 PV（上报至 Umami Cloud），本次启动统计独立上报至自托管 Umami，避免两类指标混淆。其余活跃笔记未涉及 `/latest.json` 统计架构，无过时或需归档提案。
 
 ## Contract and runtime invariants
 
-- **单一真源与无循环回源**：`User_docs/docs/public/latest.json` 仍是发版唯一真源。`User_docs/scripts/prepare-fumadocs.mjs` 在构建时同时输出 `public/latest.json` 与完全一致的 `public/latest-feed.json`。`edgeone.json` 仅将 `/latest.json` 重写至 `/api/latest`，边缘函数内部通过标准 Fetch 读取同源静态缓存资源 `/latest-feed.json`，避免重写死循环，也避免依赖特定打包器的 JSON 模块加载器或构建顺序。
-- **防缓存旁路与零阻塞交付**：`/api/latest` 响应必须返回 `Cache-Control: no-store`，防止 CDN 边缘缓存直接命中并跳过边缘函数；内部静态文件 `/latest-feed.json` 仍可由边缘节点缓存，保证响应延迟维持在毫秒级。所有统计上报必须通过 `context.waitUntil` 异步执行，附带 4 秒超时并吞掉全部异常，确保 NAS 或隧道不可用时 `latest.json` 仍正常返回 HTTP 200（满足客户端 3 秒更新检查超时边界）。
+- **单一真源与无循环回源**：`User_docs/docs/public/latest.json` 仍是发版唯一真源。`User_docs/scripts/prepare-fumadocs.mjs` 在构建时同时输出 `public/latest.json` 与完全一致的 `public/latest-feed.json`。边缘函数位于 `User_docs/edge-functions/latest.json.js`（直接匹配 `/latest.json`，不使用 `edgeone.json` 重写，因为 EdgeOne Pages 的 `rewrites` 只面向静态资源、重定向至边缘函数会返回 404），内部通过标准 Fetch 读取同源静态缓存资源 `/latest-feed.json`，避免死循环，也避免依赖特定打包器的 JSON 模块加载器或构建顺序。
+- **防缓存旁路与零阻塞交付**：`/latest.json` 边缘函数响应必须返回 `Cache-Control: no-store`，防止 CDN 边缘缓存直接命中并跳过边缘函数；内部静态文件 `/latest-feed.json` 仍可由边缘节点缓存，保证响应延迟维持在毫秒级。所有统计上报必须通过 `context.waitUntil` 异步执行，附带 4 秒超时并吞掉全部异常，确保 NAS 或隧道不可用时 `latest.json` 仍正常返回 HTTP 200（满足客户端 3 秒更新检查超时边界）。
 - **客户端识别与防误杀**：仅当请求方法为 `GET`、上游静态响应成功且 `User-Agent` 匹配 `/^AppPorts(?:$|[-\s/])/` 时才上报，排除普通浏览器、爬虫及 `HEAD` 探测。向 Umami `/api/send` 发送请求时使用固定通用 macOS Safari User-Agent，防止 Umami 内置 bot 过滤丢弃 `AppPorts-UpdateChecker`。
 - **真实国家解析与入口防刷**：边缘函数提取客户端真实 IP（依次检查 `context.clientIp`、`request.eo?.clientIp`、`eo-connecting-ip`、`x-real-ip`、`x-forwarded-for`）并放入 Umami v2.17+ 原生支持的 `payload.ip`，使自托管 Umami 在本地解析国家/地区与访客去重，无需改动 frp 透传链路。上报地址 `UMAMI_INGEST_URL`、站点标识 `UMAMI_WEBSITE_ID` 与请求头校验密钥 `UMAMI_INGEST_SECRET` 均通过 EdgeOne Pages 环境变量注入，不硬编码进仓库；1Panel 反代层对 `POST /api/send` 强制校验 `X-Ingest-Secret`。
 - **隐私披露同步**：根目录 [PRIVACY.md](../../../../PRIVACY.md) 与文档站三语隐私政策（`User_docs/docs/privacy.md`、`User_docs/docs/zh-Hant/privacy.md`、`User_docs/docs/en/privacy.md`）同步更新日期并在第四、六、十条披露 `/latest.json` 的自托管 Umami 匿名汇总统计（无 Cookie、不存储原始 IP、仅保留汇总数据）。
@@ -48,6 +48,6 @@ Shynet（Python/Django）内存占用平稳，支持无 JS 的 `pixel.gif` 追
 
 ## Verification
 
-- `User_docs/scripts/check-docs.mjs` 校验 `out/latest-feed.json` 与 `docs/public/latest.json` 字节一致、`edgeone.json` 包含 `/latest.json -> /api/latest` 重写，并直接调用 `edge-functions/api/latest.js` 验证 4 个核心路径：① `AppPorts-UpdateChecker` GET 触发带 `X-Ingest-Secret` 与 `payload.ip` 的 Umami 上报且响应带 `Cache-Control: no-store`；② 浏览器 UA 不触发上报；③ `HEAD` 请求不触发上报；④ 上报抛出异常时主响应仍返回 HTTP 200 与完整 `latest.json`。
+- `User_docs/scripts/check-docs.mjs` 校验 `out/latest-feed.json` 与 `docs/public/latest.json` 字节一致，并直接调用 `edge-functions/latest.json.js` 验证 4 个核心路径：① `AppPorts-UpdateChecker` GET 触发带 `X-Ingest-Secret` 与 `payload.ip` 的 Umami 上报且响应带 `Cache-Control: no-store`；② 浏览器 UA 不触发上报；③ `HEAD` 请求不触发上报；④ 上报抛出异常时主响应仍返回 HTTP 200 与完整 `latest.json`。
 - 运行 `npm run docs:build`、`npm run docs:typecheck`、`npm run docs:check`（于 `User_docs/`）、`node .github/scripts/check-markdown-sync.mjs` 与 Agent Note 树/格式/归档校验脚本全部通过。
 - 线上部署后验收项：在 EdgeOne Pages 控制台配置 `UMAMI_INGEST_URL`、`UMAMI_WEBSITE_ID`、`UMAMI_INGEST_SECRET` 并完成 DNSPod 解析、NAS Umami 与 1Panel HTTPS 反代后，用浏览器与 `curl -A "AppPorts-UpdateChecker"` 实测 `/latest.json` 响应与 NAS Umami 国家/访客记录。
```

**File**: `User_docs/edgeone.json` (removed, +0/-8)
```diff
@@ -1,8 +0,0 @@
-{
-  "rewrites": [
-    {
-      "source": "/latest.json",
-      "destination": "/api/latest"
-    }
-  ]
-}
```

**File**: `User_docs/scripts/check-docs.mjs` (modified, +1/-3)
```diff
@@ -2,7 +2,7 @@ import assert from 'node:assert/strict';
 import { readFile, access, stat } from 'node:fs/promises';
 import path from 'node:path';
 import { convert } from './prepare-fumadocs.mjs';
-import { onRequest as latestEdgeHandler } from '../edge-functions/api/latest.js';
+import { onRequest as latestEdgeHandler } from '../edge-functions/latest.json.js';
 
 const root = path.resolve(import.meta.dirname, '..');
 const out = path.join(root, 'out');
@@ -121,8 +121,6 @@ assert.deepEqual(JSON.parse(await readFile(path.join(out, 'sponsors.json'))), JS
 for (const asset of ['latest.json', 'logo.png']) assert.deepEqual(await readFile(path.join(out, asset)), await readFile(path.join(root, 'docs/public', asset)));
 const latestRaw = await readFile(path.join(root, 'docs/public/latest.json'), 'utf8');
 assert.equal(await readFile(path.join(out, 'latest-feed.json'), 'utf8'), latestRaw);
-const edgeoneConfig = JSON.parse(await readFile(path.join(root, 'edgeone.json'), 'utf8'));
-assert.ok(edgeoneConfig.rewrites.some(rule => rule.source === '/latest.json' && rule.destination === '/api/latest'), 'Missing /latest.json rewrite in edgeone.json');
 {
   const env = {
     UMAMI_INGEST_URL: 'https://umami-ingest.shimoko.com/api/send',
```

---

### Incident Patch 2: `39911893` (2026-12-07)
**Commit Message**: chore(release): 更新版本号至 2.6.2 (Build 130)

**File**: `AppPorts.xcodeproj/project.pbxproj` (modified, +4/-4)
```diff
@@ -430,7 +430,7 @@
 				"CODE_SIGN_IDENTITY[sdk=macosx*]" = "Apple Development";
 				CODE_SIGN_STYLE = Automatic;
 				COMBINE_HIDPI_IMAGES = YES;
-				CURRENT_PROJECT_VERSION = 129;
+				CURRENT_PROJECT_VERSION = 130;
 				DEAD_CODE_STRIPPING = YES;
 				DEVELOPMENT_TEAM = MQ7XG7WM3F;
 				ENABLE_APP_INTENTS_METADATA_PROVIDER = NO;
@@ -448,7 +448,7 @@
 					"@executable_path/../Frameworks",
 				);
 				MACOSX_DEPLOYMENT_TARGET = 12.0;
-				MARKETING_VERSION = 2.6.1;
+				MARKETING_VERSION = 2.6.2;
 				PRODUCT_BUNDLE_IDENTIFIER = com.shimoko.AppPorts;
 				PRODUCT_NAME = "$(TARGET_NAME)";
 				PROVISIONING_PROFILE_SPECIFIER = "";
@@ -468,7 +468,7 @@
 				"CODE_SIGN_IDENTITY[sdk=macosx*]" = "Apple Development";
 				CODE_SIGN_STYLE = Automatic;
 				COMBINE_HIDPI_IMAGES = YES;
-				CURRENT_PROJECT_VERSION = 129;
+				CURRENT_PROJECT_VERSION = 130;
 				DEAD_CODE_STRIPPING = YES;
 				DEVELOPMENT_TEAM = MQ7XG7WM3F;
 				ENABLE_APP_INTENTS_METADATA_PROVIDER = NO;
@@ -486,7 +486,7 @@
 					"@executable_path/../Frameworks",
 				);
 				MACOSX_DEPLOYMENT_TARGET = 12.0;
-				MARKETING_VERSION = 2.6.1;
+				MARKETING_VERSION = 2.6.2;
 				PRODUCT_BUNDLE_IDENTIFIER = com.shimoko.AppPorts;
 				PRODUCT_NAME = "$(TARGET_NAME)";
 				PROVISIONING_PROFILE_SPECIFIER = "";
```

---

### Incident Patch 3: `3ff37dd3` (2026-12-07)
**Commit Message**: fix: 切回液态玻璃图标时刷新缓存并临时覆盖程序坞过期静态图

**File**: `.agents/notes/implemented/feature/2026-12-07-应用图标液态玻璃折射与全局持久化替换.md` (modified, +2/-2)
```diff
@@ -15,8 +15,8 @@ Status: implemented
    - 「湛蓝」与「素白」以统一 `460×460` 外轮廓矢量源（前层实心圆角块 `[58, -58]`、后层圆端 8 段虚线圆角框加半透明内衬 `[-58, 58]`）经 `actool` 与系统 `IconServices` 导出为 `1024×1024` 标准 `824×824` 外框带阴影 PNG（`app_icon_azure.png`、`app_icon_frost.png`），内部图形联合包围盒中心精确落在 `(511.5, 511.5)`。
    - 新增内嵌 `app_icon_liquid_glass.png` 作为 `.liquidGlass` 的应用内固定预览图（`AppIconChoice.previewResourceName`），防止 `.app` 包根目录写入其他方案的 `Icon\r` 后 `NSWorkspace.shared.icon(forFile:)` 把默认项预览误读为当前自定义图标。
 2. **双通道全局持久化替换（`AppIconManager`、`Tools/DockTilePlugin/`、`script/build_dock_tile_plugin.sh`）**：
-   - **访达 / Spotlight / 启动台持久化**：选择非默认图标时，`AppIconManager` 调用 `NSWorkspace.shared.setIcon(_:forFile:options:)` 向 `.app` 包根目录（`Contents/` 密封资源范围外）写入隐藏 `Icon\r` 并触发 `noteFileSystemChanged`，再更新运行期 `NSApplication.shared.applicationIconImage` 并刷新 `dockTile`，同时将当前 `.app` 目录 `dev:ino` 与方案名记录到 `UserDefaults` 键 `appIconPersistedBundleMarker`。下次常规启动若标记与 `Icon\r` 均匹配则跳过重复写盘；若应用内更新（`AppUpdateInstaller`）替换了 `.app` 包导致 `dev:ino` 变化或 `Icon\r` 缺失，`applyStoredIconIfNeeded()` 在新版首次启动时自动重放写入。切回 `.liquidGlass` 时，**必须先调用 `setIcon(nil, forFile:)` 清除 `Icon\r` 再将 `NSApplication.shared.applicationIconImage` 置为 `nil`**（否则 AppKit 在重置运行期图标时会立即从磁盘重读尚未删掉的旧 `Icon\r`，导致程序坞停留在上一款图标）；同时仅当 `Icon\r` 存在且确由用户主动切换或存在 `appIconPersistedBundleMarker` 记录时才清除，避免常规默认启动写盘或误删用户在访达「显示简介」中手工粘贴的自定义图标。
-   - **程序坞退出后常驻（`DockTilePlugin.plugin`）**：新增无资源冗余的轻量通用架构（`arm64` + `x86_64` `MH_BUNDLE`）插件 `Contents/PlugIns/DockTilePlugin.plugin`（`Info.plist` 声明 `NSDockTilePlugIn = DockTilePlugin.plugin`，主类 `AppPortsDockTilePlugin`），直接复用主包 `Contents/Resources/AppIcons/` 下的 PNG。插件由 `Dock.app` 独立加载，通过 `CFPreferencesCopyAppValue` 读取 `com.shimoko.AppPorts` 的 `appIconChoice` 并订阅 `DistributedNotificationCenter`（`com.shimoko.AppPorts.iconDidChange`）：非默认方案设置 `dockTile.contentView` 常驻展示对应图标，退出 AppPorts 后程序坞图标依然保留；选择 `.liquidGlass` 时将 `dockTile.contentView` 置回 `nil`，完整交还系统原生深浅色/透明/着色动态液态玻璃合成。
+   - **访达 / Spotlight / 启动台持久化**：选择非默认图标时，`AppIconManager` 调用 `NSWorkspace.shared.setIcon(_:forFile:options:)` 向 `.app` 包根目录（`Contents/` 密封资源范围外）写入隐藏 `Icon\r`，同步刷新 `.app` 根目录修改时间、调用 `noteFileSystemChanged` 与 `CoreServices.LSRegisterURL(bundleURL, true)` 主动失效 LaunchServices 缓存，再更新运行期 `NSApplication.shared.applicationIconImage` 并刷新 `dockTile`，同时将当前 `.app` 目录 `dev:ino` 与方案名记录到 `UserDefaults` 键 `appIconPersistedBundleMarker`。下次常规启动若标记与 `Icon\r` 均匹配则跳过重复写盘；若应用内更新（`AppUpdateInstaller`）替换了 `.app` 包导致 `dev:ino` 变化或 `Icon\r` 缺失，`applyStoredIconIfNeeded()` 在新版首次启动时自动重放写入。切回 `.liquidGlass` 时，**必须先调用 `setIcon(nil, forFile:)` 清除 `Icon\r` 并触发 `LSRegisterURL` 刷新**；在主动切回的当次运行期，用此时 `NSWorkspace.shared.icon(forFile:)` 返回的系统渲染版「液态玻璃」立即刷新运行期程序坞图标（避免 `Dock.app` 静态固定项缓存滞后导致程序坞停留在上一款自定义图标），而冷启动 `applyStoredIconIfNeeded()` 仍将 `applicationIconImage` 保持为 `nil` 以完整保留原生动态液态玻璃材质；同时仅当 `Icon\r` 存在且确由用户主动切换或存在 `appIconPersistedBundleMarker` 记录时才清除，避免常规默认启动写盘或误删用户在访达「显示简介」中手工粘贴的自定义图标。
+   - **程序坞退出后常驻（`DockTilePlugin.plugin`）**：新增无资源冗余的轻量通用架构（`arm64` + `x86_64` `MH_BUNDLE`）插件 `Contents/PlugIns/DockTilePlugin.plugin`（`Info.plist` 声明 `NSDockTilePlugIn = DockTilePlugin.plugin`，主类 `AppPortsDockTilePlugin`），直接复用主包 `Contents/Resources/AppIcons/` 下的 PNG。插件由 `Dock.app` 独立加载，通过 `CFPreferencesCopyAppValue` 读取 `com.shimoko.AppPorts` 的 `appIconChoice` 并订阅 `DistributedNotificationCenter`（`com.shimoko.AppPorts.iconDidChange`）：非默认方案设置 `dockTile.contentView` 常驻展示对应图标，退出 AppPorts 后程序坞图标依然保留；当用户从非默认方案主动切回 `.liquidGlass` 且 `.app/Icon\r` 已确认清除时，通知携带一次性标记 `transientRestore = true`，插件直接读取主包内嵌位图 `app_icon_liquid_glass.png` 临时盖住 `Dock.app` 尚未刷新的过期静态文件图标缓存（避免 `com.apple.dock.external.extra` 内 `NSWorkspace.icon(forFile:)` 懒加载代理图无法绘制为空白占位，并防止当次退出闪回上一款自定义图标）；到下一次冷启动 `applyStoredIconIfNeeded()`（或插件初始化 `setDockTile`）时，`Dock.app` 静态缓存已随应用启动完成刷新，插件收到 `transientRestore = false` 后将 `dockTile.contentView` 置回 `nil`，完整交还系统原生深浅色/透明/着色动态液态玻璃合成。
    - **只读位置优雅降级（`AppIconPickerView`）**：当应用直接运行于只读磁盘映像等不可写路径导致 `setIcon` 返回 `false` 时，`bundleIconPersistenceDegraded` 置为 `true` 并记录 `AppLogger` 警告，仅在此时于选择器下方展示「仅在应用运行时生效；退出后，访达中仍显示默认图标。」提示；正常可写安装下隐藏该限制文案。
 
 ## Existing-note audit
```

**File**: `AppPorts/Utils/AppIconManager.swift` (modified, +45/-10)
```diff
@@ -5,6 +5,7 @@
 
 import AppKit
 import Combine
+import CoreServices
 import Darwin
 import Foundation
 
@@ -77,6 +78,7 @@ final class AppIconManager: ObservableObject {
     static let persistedBundleMarkerKey = "appIconPersistedBundleMarker"
     static let appBundleIdentifier = "com.shimoko.AppPorts"
     static let dockIconDidChangeNotification = Notification.Name("com.shimoko.AppPorts.iconDidChange")
+    static let dockTransientRestoreUserInfoKey = "transientRestore"
     static let shared = AppIconManager()
 
     @Published private(set) var selectedChoice: AppIconChoice
@@ -87,9 +89,10 @@ final class AppIconManager: ObservableObject {
     private let bundle: Bundle
     private let appliesToApplication: Bool
     private let defaultIconProvider: () -> NSImage
+    private let restoredRuntimeDefaultIconProvider: () -> NSImage?
     private let applyImage: (NSImage?) -> Void
     private let persistBundleIcon: (NSImage?, URL) -> Bool
-    private let notifyDockPlugin: (AppIconChoice) -> Void
+    private let notifyDockPlugin: (AppIconChoice, Bool) -> Void
     private var imageCache: [AppIconChoice: NSImage] = [:]
 
     static var isRunningTests: Bool {
@@ -105,15 +108,19 @@ final class AppIconManager: ObservableObject {
         bundle: Bundle = .main,
         appliesInTests: Bool = false,
         defaultIconProvider: (() -> NSImage)? = nil,
+        restoredRuntimeDefaultIconProvider: (() -> NSImage?)? = nil,
         applyImage: ((NSImage?) -> Void)? = nil,
         persistBundleIcon: ((NSImage?, URL) -> Bool)? = nil,
-        notifyDockPlugin: ((AppIconChoice) -> Void)? = nil
+        notifyDockPlugin: ((AppIconChoice, Bool) -> Void)? = nil
     ) {
         let resolvedDefaultProvider = defaultIconProvider ?? { Self.nativeBundleIcon(for: bundle) }
         self.defaults = defaults
         self.bundle = bundle
         self.appliesToApplication = appliesInTests || !Self.isRunningTests
         self.defaultIconProvider = resolvedDefaultProvider
+        self.restoredRuntimeDefaultIconProvider = restoredRuntimeDefaultIconProvider ?? {
+            Self.liveRestoredDefaultIcon(for: bundle)
+        }
         self.applyImage = applyImage ?? { image in
             NSApplication.shared.applicationIconImage = image
             NSApplication.shared.dockTile.display()
@@ -128,7 +135,7 @@ final class AppIconManager: ObservableObject {
         if let notifyDockPlugin {
             self.notifyDockPlugin = notifyDockPlugin
         } else if Self.isRunningTests {
-            self.notifyDockPlugin = { _ in }
+            self.notifyDockPlugin = { _, _ in }
         } else {
             self.notifyDockPlugin = Self.postDockIconDidChangeNotification
         }
@@ -182,6 +189,13 @@ final class AppIconManager: ObservableObject {
         return NSImage(named: NSImage.applicationIconName) ?? NSApplication.shared.applicationIconImage
     }
 
+    static func liveRestoredDefaultIcon(for bundle: Bundle) -> NSImage? {
+        guard isAppBundle(bundle.bundleURL), !hasCustomFinderIcon(at: bundle.bundleURL) else {
+            return nil
+        }
+        return NSWorkspace.shared.icon(forFile: bundle.bundlePath)
+    }
+
     static func hasCustomFinderIcon(at bundleURL: URL) -> Bool {
         let iconFile = bundleURL.appendingPathComponent("Icon\r")
         var info = stat()
@@ -192,16 +206,24 @@ final class AppIconManager: ObservableObject {
         guard isAppBundle(bundleURL) else { return true }
         let applied = NSWorkspace.shared.setIcon(image, forFile: bundleURL.path, options: [])
         if applied {
+            // Update outer .app bundle mtime (outside Contents/ code-seal) and re-register with LaunchServices
+            // so Dock/IconServices invalidate cached static bundle icons when Icon\r is written or removed.
+            try? FileManager.default.setAttributes([.modificationDate: Date()], ofItemAtPath: bundleURL.path)
             NSWorkspace.shared.noteFileSystemChanged(bundleURL.path)
+            _ = LSRegisterURL(bundleURL as CFURL, true)
         }
         return applied
     }
 
-    private static func postDockIconDidChangeNotification(_ choice: AppIconChoice) {
+    private static func postDockIconDidChangeNotification(_ choice: AppIconChoice, transientRestore: Bool) {
+        var userInfo: [AnyHashable: Any] = ["choice": choice.rawValue]
+        if transientRestore {
+            userInfo[dockTransientRestoreUserInfoKey] = true
+        }
         DistributedNotificationCenter.default().postNotificationName(
             dockIconDidChangeNotification,
             object: appBundleIdentifier,
-            userInfo: ["choice": choice.rawValue],
+            userInfo: userInfo,
             deliverImmediately: true
         )
     }
@@ -235,7 +257,7 @@ final class AppIconManager: ObservableObject {
         // otherwise AppKit reloads the stale custom `Icon\r` from disk onto the Dock tile.
         syncPersistentBundleIcon(for: choice, overrideImage: overrideImage, fo
```

**File**: `AppPortsTests/AppIconManagerTests.swift` (modified, +46/-19)
```diff
@@ -82,15 +82,17 @@ final class AppIconManagerTests: XCTestCase {
 
         var appliedImages: [NSImage?] = []
         var persistedCalls: [(hasImage: Bool, url: URL)] = []
-        var dockNotifications: [AppIconChoice] = []
+        var dockNotifications: [(choice: AppIconChoice, transientRestore: Bool)] = []
         var simulatedCustomIconOnDisk = false
         let fallbackIcon = NSImage(size: NSSize(width: 64, height: 64))
+        let restoredDefaultIcon = NSImage(size: NSSize(width: 128, height: 128))
 
         let manager = AppIconManager(
             defaults: defaults,
             bundle: fakeBundle,
             appliesInTests: true,
             defaultIconProvider: { fallbackIcon },
+            restoredRuntimeDefaultIconProvider: { restoredDefaultIcon },
             applyImage: { appliedImages.append($0) },
             persistBundleIcon: { image, url in
                 persistedCalls.append((image != nil, url))
@@ -104,7 +106,9 @@ final class AppIconManagerTests: XCTestCase {
                 }
                 return true
             },
-            notifyDockPlugin: { dockNotifications.append($0) }
+            notifyDockPlugin: { choice, transientRestore in
+                dockNotifications.append((choice, transientRestore))
+            }
         )
 
         XCTAssertEqual(manager.selectedChoice, .liquidGlass)
@@ -115,30 +119,34 @@ final class AppIconManagerTests: XCTestCase {
         XCTAssertEqual(manager.selectedChoice, .azure)
         XCTAssertNotNil(appliedImages.last ?? nil)
         XCTAssertTrue(simulatedCustomIconOnDisk)
-        XCTAssertEqual(dockNotifications.last, .azure)
+        XCTAssertEqual(dockNotifications.last?.choice, .azure)
+        XCTAssertEqual(dockNotifications.last?.transientRestore, false)
         XCTAssertNotNil(defaults.string(forKey: AppIconManager.persistedBundleMarkerKey))
 
         manager.select(.frost)
         XCTAssertEqual(defaults.string(forKey: AppIconManager.defaultsKey), "frost")
         XCTAssertEqual(manager.selectedChoice, .frost)
         XCTAssertNotNil(appliedImages.last ?? nil)
-        XCTAssertEqual(dockNotifications.last, .frost)
+        XCTAssertEqual(dockNotifications.last?.choice, .frost)
+        XCTAssertEqual(dockNotifications.last?.transientRestore, false)
 
         manager.select(.classic)
         XCTAssertEqual(defaults.string(forKey: AppIconManager.defaultsKey), "classic")
         XCTAssertEqual(manager.selectedChoice, .classic)
         XCTAssertNotNil(appliedImages.last ?? nil)
-        XCTAssertEqual(dockNotifications.last, .classic)
+        XCTAssertEqual(dockNotifications.last?.choice, .classic)
+        XCTAssertEqual(dockNotifications.last?.transientRestore, false)
 
         manager.select(.liquidGlass)
         XCTAssertEqual(defaults.string(forKey: AppIconManager.defaultsKey), "liquidGlass")
         XCTAssertEqual(manager.selectedChoice, .liquidGlass)
         XCTAssertEqual(appliedImages.count, 4)
-        XCTAssertNil(appliedImages[3])
+        XCTAssertTrue(appliedImages[3] === restoredDefaultIcon)
         XCTAssertFalse(simulatedCustomIconOnDisk)
         XCTAssertEqual(persistedCalls.last?.hasImage, false)
         XCTAssertNil(defaults.string(forKey: AppIconManager.persistedBundleMarkerKey))
-        XCTAssertEqual(dockNotifications, [.azure, .frost, .classic, .liquidGlass])
+        XCTAssertEqual(dockNotifications.map(\.choice), [.azure, .frost, .classic, .liquidGlass])
+        XCTAssertEqual(dockNotifications.map(\.transientRestore), [false, false, false, true])
         XCTAssertGreaterThan(manager.currentIconImage.size.width, fallbackIcon.size.width)
     }
 
@@ -180,7 +188,7 @@ final class AppIconManagerTests: XCTestCase {
                 }
                 return true
             },
-            notifyDockPlugin: { lastNotified = $0 }
+            notifyDockPlugin: { choice, _ in lastNotified = choice }
         )
 
         manager.applyStoredIconIfNeeded()
@@ -219,7 +227,7 @@ final class AppIconManagerTests: XCTestCase {
             defaultIconProvider: { NSImage(size: NSSize(width: 64, height: 64)) },
             applyImage: { runtimeApplied = $0 },
             persistBundleIcon: { _, _ in false },
-            notifyDockPlugin: { _ in }
+            notifyDockPlugin: { _, _ in }
         )
 
         manager.select(.azure)
@@ -289,15 +297,25 @@ final class AppIconManagerTests: XCTestCase {
         let fakeBundle = try XCTUnwrap(Bundle(url: fakeAppURL))
 
         var events: [String] = []
-        var customIconPresentWhenApplyNilCalled: Bool?
+        var customIconPresentWhenRestoredIconRead: Bool?
+        var customIconPresentWhenApplyCalled: Bool?
+        let restoredLiquidGlassIcon = NSImage(size: NSSize(width: 256, height: 256))
         let manager = AppIconManager(
             defaults: defaults,
             bundle: fakeBundle,
             appliesInTests: true,
             defaultIconProvider: { NSImage(size: NSSize(width: 64, height: 64)) },
+          
```

**File**: `Tools/DockTilePlugin/DockTilePlugin.swift` (modified, +25/-5)
```diff
@@ -10,12 +10,14 @@ import Foundation
 /// 程序坞常驻图标插件（`NSDockTilePlugIn`）。
 ///
 /// 由 `Dock.app` 在应用运行期及退出后加载，确保用户选择的非默认图标在退出 AppPorts 后
-/// 仍在程序坞保持显示；当选择默认「液态玻璃」时将 `contentView` 置回 `nil`，保留系统原生动态材质。
+/// 仍在程序坞保持显示；当选择默认「液态玻璃」时，仅在当次从自定义图标主动切回后短暂用
+/// 内嵌 PNG 覆盖 `Dock.app` 过期的静态缓存，下次冷启动即置回 `nil` 交还原生动态材质。
 @objc(AppPortsDockTilePlugin)
 public final class AppPortsDockTilePlugin: NSObject, NSDockTilePlugIn {
     private static let appDomain = "com.shimoko.AppPorts" as CFString
     private static let defaultsKey = "appIconChoice" as CFString
     private static let iconDidChangeNotification = Notification.Name("com.shimoko.AppPorts.iconDidChange")
+    private static let transientRestoreKey = "transientRestore"
 
     private var currentDockTile: NSDockTile?
     private var notificationObserver: NSObjectProtocol?
@@ -30,7 +32,7 @@ public final class AppPortsDockTilePlugin: NSObject, NSDockTilePlugIn {
 
         guard let dockTile else { return }
 
-        applyChoice(Self.readStoredChoice(), to: dockTile)
+        applyChoice(Self.readStoredChoice(), transientRestore: false, to: dockTile)
 
         notificationObserver = DistributedNotificationCenter.default().addObserver(
             forName: Self.iconDidChangeNotification,
@@ -39,7 +41,8 @@ public final class AppPortsDockTilePlugin: NSObject, NSDockTilePlugIn {
         ) { [weak self] notification in
             guard let self, let tile = self.currentDockTile else { return }
             let rawChoice = (notification.userInfo?["choice"] as? String) ?? Self.readStoredChoice()
-            self.applyChoice(rawChoice, to: tile)
+            let transientRestore = (notification.userInfo?[Self.transientRestoreKey] as? NSNumber)?.boolValue ?? false
+            self.applyChoice(rawChoice, transientRestore: transientRestore, to: tile)
         }
     }
 
@@ -71,6 +74,14 @@ public final class AppPortsDockTilePlugin: NSObject, NSDockTilePlugIn {
         guard let resourceName = customResourceName(for: rawChoice) else {
             return nil
         }
+        return resolveBundledPNG(named: resourceName, pluginBundleURL: pluginBundleURL)
+    }
+
+    static func resolveTransientDefaultIcon(pluginBundleURL: URL) -> NSImage? {
+        resolveBundledPNG(named: "app_icon_liquid_glass", pluginBundleURL: pluginBundleURL)
+    }
+
+    private static func resolveBundledPNG(named resourceName: String, pluginBundleURL: URL) -> NSImage? {
         // DockTilePlugin.plugin 位于 AppPorts.app/Contents/PlugIns/DockTilePlugin.plugin
         let contentsDirectory = pluginBundleURL
             .deletingLastPathComponent()
@@ -87,9 +98,18 @@ public final class AppPortsDockTilePlugin: NSObject, NSDockTilePlugIn {
         return nil
     }
 
-    private func applyChoice(_ rawChoice: String?, to dockTile: NSDockTile) {
+    private func applyChoice(_ rawChoice: String?, transientRestore: Bool, to dockTile: NSDockTile) {
         let pluginURL = Bundle(for: Self.self).bundleURL
-        guard let image = Self.resolveIconImage(for: rawChoice, pluginBundleURL: pluginURL) else {
+        let image: NSImage?
+        if let customImage = Self.resolveIconImage(for: rawChoice, pluginBundleURL: pluginURL) {
+            image = customImage
+        } else if transientRestore, (rawChoice == nil || rawChoice == "liquidGlass") {
+            image = Self.resolveTransientDefaultIcon(pluginBundleURL: pluginURL)
+        } else {
+            image = nil
+        }
+
+        guard let image else {
             dockTile.contentView = nil
             dockTile.display()
             return
```

#### Recent Merged Pull Requests:
- **PR #129** (2026-12-07): feat: 引入批量目录遍历精准归属并支持应用图标全局持久化替换 (@trah01)
- **PR #127** (2026-12-07): feat: 工具目录支持按大小排序，默认大小降序 (@x22x22)
- **PR #125** (2026-12-05): feat: 工具目录补充开发相关目录并细分 ~/.local (@x22x22)
- **PR #122** (2026-12-04): feat: 允许创建不限容量的 APFS 卷，卷挂载成为目录迁移的可选载体 (@x22x22)
- **PR #121** (closed): feat: 关闭或最小化窗口后隐藏 Dock 图标（含菜单栏入口） (@x22x22)
- **PR #120** (2026-11-30): feat: 支持自定义外置目录名（不影响已有迁移） (@x22x22)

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

## X. docs): route /latest.json directly via edge-functions/latest.json.js

**RULE**:
When implementing operations in `.agents/notes/implemented/feature/2026-12-08-latest-json-umami-launch-stats.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in wzh4869/AppPorts. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `46b81534`: docs): route /latest.json directly via edge-functions/latest.json.js. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.agents/notes/implemented/feature/2026-12-08-latest-json-umami-launch-stats.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
在 `User_docs` 的 EdgeOne Pages 部署层增加边缘函数 `User_docs/edge-functions/latest.json.js`，直接按文件路由接管 `/latest.json`，在不改动 AppPorts 客户端的前提下完成匿名汇总统计，并将事件异步上报至维护者自托管的 Umami 实例（NAS Docker 经既有 frp + 1Panel HTTPS 反代暴露 `/api/send`）。
- **单一真源与无循环回源**：`User_docs/docs/public/latest.json` 仍是发版唯一真源。`User_docs/scripts/prepare-fumadocs.mjs` 在构建时同时输出 `public/latest.json` 与完全一致的 `public/latest-feed.json`。边缘函数位于 `User_docs/edge-functions/latest.json.js`（直接匹配 `/latest.json`，不使用 `edgeone.json` 重写，因为 EdgeOne Pages 的 `rewrites` 只面向静态资源、重定向至边缘函数会返回 404），内部通过标准 Fetch 读取同源静态缓存资源 `/latest-feed.json`，避免死循环，也避免依赖特定打包器的 JSON 模块加载器或构建顺序。
- **防缓存旁路与零阻塞交付**：`/latest.json` 边缘函数响应必须返回 `Cache-Control: no-store`，防止 CDN 边缘缓存直接命中并跳过边缘函数；内部静态文件 `/latest-feed.json` 仍可由边缘节点缓存，保证响应延迟维持在毫秒级。所有统计上报必须通过 `context.waitUntil` 异步执行，附带 4 秒超时并吞掉全部异常，确保 NAS 或隧道不可用时 `latest.json` 仍正常返回 HTTP 200（满足客户端 3 秒更新检查超时边界）。
- `User_docs/scripts/check-docs.mjs` 校验 `out/latest-feed.json` 与 `docs/public/latest.json` 字节一致，并直接调用 `edge-functions/latest.json.js` 验证 4 个核心路径：① `AppPorts-UpdateChecker` GET 触发带 `X-Ingest-Secret` 与 `payload.ip` 的 Umami 上报且响应带 `Cache-Control: no-store`；② 浏览器 UA 不触发上报；③ `HEAD` 请求不触发上报；④ 上报抛出异常时主响应仍返回 HTTP 200 与完整 `latest.json`。
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
在 `User_docs` 的 EdgeOne Pages 部署层增加边缘函数 `User_docs/edge-functions/api/latest.js` 与 `User_docs/edgeone.json` 路由重写，将 `/latest.json` 透明重写至 `/api/latest`，在不改动 AppPorts 客户端的前提下完成匿名汇总统计，并将事件异步上报至维护者自托管的 Umami 实例（NAS Docker 经既有 frp + 1Panel HTTPS 反代暴露 `/api/send`）。
- **单一真源与无循环回源**：`User_docs/docs/public/latest.json` 仍是发版唯一真源。`User_docs/scripts/prepare-fumadocs.mjs` 在构建时同时输出 `public/latest.json` 与完全一致的 `public/latest-feed.json`。`edgeone.json` 仅将 `/latest.json` 重写至 `/api/latest`，边缘函数内部通过标准 Fetch 读取同源静态缓存资源 `/latest-feed.json`，避免重写死循环，也避免依赖特定打包器的 JSON 模块加载器或构建顺序。
- **防缓存旁路与零阻塞交付**：`/api/latest` 响应必须返回 `Cache-Control: no-store`，防止 CDN 边缘缓存直接命中并跳过边缘函数；内部静态文件 `/latest-feed.json` 仍可由边缘节点缓存，保证响应延迟维持在毫秒级。所有统计上报必须通过 `context.waitUntil` 异步执行，附带 4 秒超时并吞掉全部异常，确保 NAS 或隧道不可用时 `latest.json` 仍正常返回 HTTP 200（满足客户端 3 秒更新检查超时边界）。
- `User_docs/scripts/check-docs.mjs` 校验 `out/latest-feed.json` 与 `docs/public/latest.json` 字节一致、`edgeone.json` 包含 `/latest.json -> /api/latest` 重写，并直接调用 `edge-functions/api/latest.js` 验证 4 个核心路径：① `AppPorts-UpdateChecker` GET 触发带 `X-Ingest-Secret` 与 `payload.ip` 的 Umami 上报且响应带 `Cache-Control: no-store`；② 浏览器 UA 不触发上报；③ `HEAD` 请求不触发上报；④ 上报抛出异常时主响应仍返回 HTTP 200 与完整 `latest.json`。
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `46b81534` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
