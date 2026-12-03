# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: gee1k-upic-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gee1k-upic-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T12:57:32.127Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gee1k-upic-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gee1k-upic-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T12:57:32.127Z`  
> **Learning ID**: `LEARN-EVO-gee1k-upic-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gee1k-upic-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gee1k-upic-learnings.md`  
> **Source**: github ([https://github.com/gee1k/uPic](https://github.com/gee1k/uPic))  
> **Source Version**: `c9d8b18f`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T12:57:14.606Z  
> **Learning ID**: `learn-github-gee1k-upic`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): gee1k/uPic

> **Canonical Artifact**: `07_PROJECT_LEARNING/gee1k-upic-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/gee1k/uPic](https://github.com/gee1k/uPic))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T12:57:14.436Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `gee1k/uPic`
- **Description**: 📤 uPic — Native image & file uploader for macOS, iOS, and iPadOS. Upload directly to your own storage.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 3758 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Packages/UPicKit/Sources/UPicEngine/ContinuedUploadSession.swift`
```
import UPicLocalization
#if os(iOS) && !targetEnvironment(macCatalyst)
import BackgroundTasks
import Foundation
import UIKit

/// Runtime for one user-started upload batch in the containing app. Transfers
/// remain in a default/ephemeral URLSession so their redirect delegate is honored.
/// The system can expire this runtime or terminate the app; it is not a transfer
/// daemon and cannot promise completion after process termination.
@available(iOS 26.0, *)
@available(iOSApplicationExtension, unavailable, message: "Only the containing app manages continued upload runtime.")
@MainActor
public final class ContinuedUploadSession {
    public static let shared = ContinuedUploadSession()

    public enum Failure: LocalizedError, Sendable {
        case notRegistered, invalidConfiguration, alreadyRunning, foregroundRequired
        case capacityUnavailable, unavailable, permissionDenied, submissionFailed

        public var errorDescription: String? {
            switch self {
            case .notRegistered: L10n.tr("尚未注册后台上传任务；保持 uPic 在前台可继续上传。")
            case .invalidConfiguration: L10n.tr("后台上传配置无效；保持 uPic 在前台可继续上传。")
            case .alreadyRunning: L10n.tr("已有一批上传正在使用后台运行时间。")
            case .foregroundRequired: L10n.tr("请在 uPic 前台发起上传，才能申请继续在后台运行。")
            case .capacityUnavailable: L10n.tr("系统暂未提供后台运行时间；请保持 uPic 在前台继续上传。")
            case .unavailable: L10n.tr("当前设备或系统设置不支持后台继续上传；请保持 uPic 在前台。")
            case .permissionDenied: L10n.tr("系统未允许此次后台上传；请保持 uPic 在前台继续上传。")
            case .submissionFailed: L10n.tr("未能申请后台运行时间；请保持 uPic 在前台继续上传。")
            }
        }
    }

    private struct Work {
        let token: UUID
        let title: String
        var completed: Double
        var total: Double
        var onExpiration: (@MainActor @Sendable () async -> Void)?
        var finishedBeforeDelivery: Bool?
        var expiring = false
    }

    private var identifier: String?
    private var task: BGContinuedProcessingTask?
    private var work: Work?

    public var isActive: Bool { work != nil && work?.finishedBeforeDelivery == nil && work?.expiring == false }
    private init() {}

    /// Register once with a static identifier also listed in the main app's
    /// BGTaskSchedulerPermittedIdentifiers. Repeated calls for that ID are safe.
    /// WWDC25 session 227 explicitly supports static identifiers for these tasks.
    public func register(for identifier: String) throws {
        if let registered = self.identifier {
            guard registered == identifier else { throw Failure.invalidConfiguration }
            return
        }
        guard let bundleID = Bundle.main.bundleIdentifier,
              identifier.hasPrefix(bundleID + "."), !identifier.contains("*"),
              let permitted = Bundle.main.object(forInfoDictionaryKey: "BGTaskSchedulerPermittedIdentifiers") as? [String],
              permitted.contains(identifier) else { throw Failure.invalidConfiguration }

        let registered = BGTaskScheduler.shared.register(forTaskWithIdentifier: identifier, using: .main) { [weak self] task in
            // The scheduler uses the explicitly supplied main operation queue.
            MainActor.assumeIsolated {
                guard let self, let continued = task as? BGContinuedProcessingTask else {
                    task.setTaskCompleted(success: false)
                    return
                }
                self.receive(continued)
            }
        }
        guard registered else { throw Failure.invalidConfiguration }
        self.identifier = identifier
    }

    /// Call only for an explicit foreground upload action. Submission uses .fail
    /// so lack of capacity is reported immediately rather than silently queueing.
    /// A thrown error does not cancel uploads; the caller can continue in front.
    public func begin(title: String, count: Int,
                      onExpiration: @escaping @MainActor @Sendable () async -> Void) throws {
        guard let identifier else { throw Failure.notRegistered }
        guard work == nil else { throw Failure.alreadyRunning }
        guard UIApplication.shared.applicationState == .active else { throw Failure.foregroundRequired }
        guard count > 0, !title.isEmpty else { throw Failure.invalidConfiguration }

        work = Work(token: UUID(), title: title, completed: 0, total: min(Double(count), 1_000_000_000), onExpiration: onExpiration)
        let request = BGContinuedProcessingTaskRequest(identifier: identifier, title: title, subtitle: L10n.tr("准备上传 \(count) 个文件"))
        request.strategy = .fail
        // Default resources allow CPU and network. No GPU entitlement is needed.
        do { try BGTaskScheduler.shared.submit(request) }
        catch {
            work = nil
            let error = error as NSError
            guard error.domain == BGTaskScheduler.errorDomain else { throw Failure.submissionFailed }
            switch error.code {
            case BGTaskScheduler.Error.Code.immediateRunIneligible.rawValue,
                 BGTaskScheduler.Error.Code.tooManyPendingTaskRequests.rawValue: throw Failure.capacityUnavailable
            case BGTaskScheduler.Error.Code.unavailable.rawValue: throw Failure.unavailable
            case BGTaskScheduler.Error.Code.notPermitted.rawValue: throw Failure.permissionDenied
            default: throw Failure.submissionFailed
            }
        }
    }

    /// Fractional file counts are supported: include each active file's transfer
    /// progress so a large single upload does not appear stalled to the system.
    public func update(completed: Double, total: Double) {
        guard completed.isFinite, total.isFinite, total > 0, var work,
              work.finishedBeforeDelivery == nil, !work.expiring else { return }
        work.total = min(total, 1_000_000_000)
        work.completed = min(max(0, completed), work.total)
        self.work = work
        publishProgress()
    }

    public func finish(success: Bool) {
        guard var work else { return }
        work.onExpiration = nil
        if let task {
            self.task = nil
            self.work = nil
            if success { task.progress.completedUnitCount = task.progress.totalUnitCount }
            task.setTaskCompleted(success: success)
        } else {
            // A small upload may finish before the main-queue launch callback.
            // Keep the outcome until that callback, then complete exactly once.
            work.finishedBeforeDelivery = success
            self.work = work
        }
    }

    private func receive(_ task: BGContinuedProcessingTask) {
        guard task.identifier == identifier, let work, self.task == nil else {
            task.setTaskCompleted(success: false)
            return
        }
        if let result = work.finishedBeforeDelivery {
            self.work = nil
            task.setTaskCompleted(success: result)
            return
        }
        self.task = task
        let token = work.token
        task.expirationHandler = { [weak self] in
            Task { @MainActor in await self?.expire(token: token) }
        }
        publishProgress()
    }

    private func publishProgress() {
        guard let task, let work else { return }
        task.progress.totalUnitCount = max(1, Int64(work.total * 1000))
        task.progress.completedUnitCount = Int64(work.completed * 1000)
        task.updateTitle(work.title, subtitle: L10n.tr("已完成 \(Int(work.completed)) / \(Int(work.total)) 个文件"))
    }

    private func expire(token: UUID) async {
        guard work?.token == token, work?.expiring == false else { return }
        work?.expiring = true
        let cleanup = work?.onExpiration
        work?.onExpiration = nil
        // The caller cancels its native transfers and records unresolved results
        // before we tell the system that runtime can be reclaimed.
        await cleanup?()
        guard work?.token == token else { return }
        finish(success: false)
    }
}
#endif

```

### Core Architecture Module: `Packages/UPicKit/Sources/UPicEngine/Entitlements.swift`
```
import UPicLocalization
import Foundation
import Observation
import StoreKit
import OSLog
import UPicDomain
import UPicData

/// Pure decisions shared by the StoreKit adapter and deterministic boundary tests.
enum EntitlementPolicy {
    static let trialDuration: TimeInterval = 7 * 86_400

    static func grantsLegacyMacPro(originalVersion: String, environment: AppStore.Environment) -> Bool {
        // Sandbox always reports originalAppVersion 1.0, including new users.
        guard environment == .production else { return false }
        // macOS uses CFBundleShortVersionString, not CFBundleVersion. uPic 2.0.0
        // is the free + IAP transition; the existing paid 1.x app keeps Pro.
        // https://developer.apple.com/documentation/storekit/apptransaction/originalappversion
        let components = originalVersion.split(separator: ".", omittingEmptySubsequences: false)
        guard (1...3).contains(components.count), components.allSatisfy({ component in
            !component.isEmpty && component.utf8.allSatisfy { (48...57).contains($0) }
                && Int(component) != nil
        }), let major = components.first.flatMap({ Int($0) }) else { return false }
        return major == 1
    }

    static func grantsPermanentPro(productID: String, expectedProductID: String,
                                   productType: Product.ProductType, revocationDate: Date?,
                                   expirationDate: Date?) -> Bool {
        productID == expectedProductID && productType == .nonConsumable
            && revocationDate == nil && expirationDate == nil
    }

    /// Only the configured, verified non-consumable can establish a trial.
    /// Its original acquisition time is preserved on restore and repurchase.
    static func trialPurchaseDate(productID: String, expectedProductID: String,
                                  productType: Product.ProductType, originalPurchaseDate: Date) -> Date? {
        guard productID == expectedProductID, productType == .nonConsumable,
              originalPurchaseDate.timeIntervalSince1970.isFinite else { return nil }
        return originalPurchaseDate
    }

    static func remainingTrialDays(start: Date?, now: Date, latestSeen: Date) -> Int {
        guard let start, start.timeIntervalSince1970.isFinite,
              now.timeIntervalSince1970.isFinite, latestSeen.timeIntervalSince1970.isFinite else { return 0 }
        let seconds = start.addingTimeInterval(trialDuration).timeIntervalSince(max(now, latestSeen))
        guard seconds.isFinite, seconds > 0 else { return 0 }
        // Bound the floating-point input before Int conversion, including a moved-back clock.
        return Int(ceil(min(trialDuration, seconds) / 86_400))
    }
}

@MainActor @Observable public final class Entitlements {
    /// Ordinary extensions cannot use StoreKit. They read only state published
    /// by their containing application after Apple transaction verification.
    public enum Source: Sendable { case appStore, sharedSnapshot }
    private let source: Source
    private let sharedCommerceStore: SharedCommerceStore
    private var extensionSnapshot: SharedCommerceSnapshot?
    public var isExtensionReader: Bool { source == .sharedSnapshot }
    public private(set) var isPro = false
    public private(set) var trialStartedAt: Date?
    public private(set) var products: [Product] = []
    public private(set) var message: String?
    public private(set) var busy = false
    public private(set) var productsLoading = false
    private var productLoadingMessage: String?
    private var hasActiveTrialTransaction = false
    private var hasPermanentTransaction = false
    private var hasLegacyMacPro = false
    private var entitlementRevision: UInt64 = 0
    private let clockDefaultsKey: String
    private var latestSeen: Date = .distantPast
    private var refreshTask: Task<Void, Never>?
    private var refreshRequested = false
    public let productID: String
    public let trialProductID: String
    public var proProduct: Product? { products.first { $0.id == productID } }
    public var trialProduct: Product? { products.first { $0.id == trialProductID && $0.price == 0 } }
    public var remainingDays: Int {
        if isExtensionReader { return extensionSnapshot?.remainingTrialDays(at: .now) ?? 0 }
        guard hasActiveTrialTransaction else { return 0 }
        return EntitlementPolicy.remainingTrialDays(start: trialStartedAt, now: .now, latestSeen: latestSeen)
    }
    public var canUpload: Bool {
        if isExtensionReader { return extensionSnapshot?.canUpload(at: .now) ?? false }
        return isPro || remainingDays > 0
    }
    public var status: String {
        if isPro { return L10n.tr("uPic Pro · 永久使用") }
        if trialStartedAt == nil { return L10n.tr("尚未开始体验") }
        return remainingDays > 0 ? L10n.tr("体验还剩 \(remainingDays) 天") : L10n.tr("体验已结束")
    }
    public init(vault: CredentialVault, productID: String, trialProductID: String, source: Source = .appStore) {
        self.productID = productID; self.trialProductID = trialProductID
        self.source = source
        #if os(macOS)
        let platform = SharedCommerceSnapshot.Platform.macOS
        #else
        let platform = SharedCommerceSnapshot.Platform.iOS
        #endif
        sharedCommerceStore = SharedCommerceStore(vault: vault, platform: platform,
            productID: productID, trialProductID: trialProductID,
            role: source == .appStore ? .publisher : .reader)
        // This is a local clock-rollback guard, never evidence of ownership.
        // The old development Keychain trial is deliberately not consulted.
        clockDefaultsKey = vault.service + "." + trialProductID + ".lastSeen"
    }
    isolated deinit {
        if !isExtensionReader { StoreKitTransactionHub.shared.unsubscribe(self) }
        refreshTask?.cancel()
    }
    /// Begin observing at application launch, before lengthy store preparation.
    /// The process-wide connection is reused; extensions read shared state only.
    public func startObservingTransactions() {
        guard !isExtensionReader, !Task.isCancelled else { return }
        StoreKitTransactionHub.shared.subscribe(self)
    }
    /// Stop receiving new transaction events when this model's owner closes.
    /// A later explicit refresh can start a new observation.
    public func cancelTransactionObservation() {
        refreshTask?.cancel()
        if !isExtensionReader { StoreKitTransactionHub.shared.unsubscribe(self) }
        entitlementRevision &+= 1
    }
    /// Wait for an already-delivered event to finish before releasing its
    /// StoreKit environment. Cancellation alone does not drain `finish()`.
    public func stopObservingTransactions() async {
        let scan = refreshTask
        cancelTransactionObservation()
        scan?.cancel()
        await scan?.value
        if !isExtensionReader { await StoreKitTransactionHub.shared.drainFinishingTransactions() }
    }
    public func refresh() async {
        await performRefresh(appTransaction: nil)
    }
    private func performRefresh(appTransaction: VerificationResult<AppTransaction>?) async {
        guard !Task.isCancelled else { return }
        if isExtensionReader { refreshSharedSnapshot(); return }
        // Every caller awaits a committed snapshot. A refresh requested during
        // a StoreKit scan schedules another scan before any waiter returns;
        // callers must not proceed with stale Pro after a concurrent refund.
        if let refreshTask {
            refreshRequested = true
            await refreshTask.value
            // A new caller must not inherit a previous owner's cancelled scan.
            if refreshTask.isCancelled, !Task.isCancelled { await performRefresh(appTransaction: appTransaction) }
            return
        }
        let task = Task { [weak self] in
            guard let self else { return }
            var oneShotAppTransaction = appTransaction
            repeat {
                refreshRequested = false
                // A verified event received during the scan is newer evidence.
                // Do not immediately rescan an older receipt over that event.
                let override = oneShotAppTransaction
                oneShotAppTransaction = nil
                guard await scanEntitlements(appTransactionOverride: override) else { break }
            } while refreshRequested && !Task.isCancelled
            refreshTask = nil
        }
        refreshTask = task
        await task.value
    }
    private func scanEntitlements(appTransactionOverride: VerificationResult<AppTransaction>? = nil) async -> Bool {
        guard !Task.isCancelled else { return false }
        startObservingTransactions()
        let revision = entitlementRevision
        var currentPro = false
        var legacyPro = false
        var currentTrialDate: Date?
        var firstTrialOriginalID: UInt64?
        var trialSignedDate = Date.distantPast
        for await result in Transaction.currentEntitlements {
            if case .verified(let transaction) = result,
               EntitlementPolicy.grantsPermanentPro(productID: transaction.productID, expectedProductID: productID,
                   productType: transaction.productType, revocationDate: transaction.revocationDate,
                   expirationDate: transaction.expirationDate) { currentPro = true }
            if case .verified(let transaction) = result,
               transaction.revocationDate == nil, transaction.expirationDate == nil,
               let date = trialDate(transaction) {
                if currentTrialDate == nil || date < currentTrialDate! {
                    firstTrialOriginalID = transaction.originalID
                    trialSignedDate = transaction.signedDate
                }
                currentTrialDate = min(currentTrialDate ?? date, date)
            }
        }
        // Include expired/revoked acquisitions so restoring or refunding a
        // t
```

### Core Architecture Module: `Packages/UPicKit/Sources/UPicEngine/NativeTransfer.swift`
```
import UPicLocalization
import Foundation
import UPicDomain

public struct TransferReceipt: Codable, Sendable {
    public var response: PluginResponse?
    public var error: String?
    public var cancelled: Bool
}

/// A URLSession owns file transfers, not the JavaScript VM. Receipts survive process termination.
public final class NativeTransfer: NSObject, URLSessionDataDelegate, URLSessionTaskDelegate, @unchecked Sendable {
    public let identifier: String?
    private let directory: URL
    private let lock = NSLock()
    private var buffers: [Int: Data] = [:]
    private var waiters: [UUID: [CheckedContinuation<TransferReceipt, Never>]] = [:]
    private var tasks: [UUID: URLSessionUploadTask] = [:]
    private var completed: [UUID: TransferReceipt] = [:]
    private var cancellations: Set<UUID> = []
    private var responseErrors: [Int: String] = [:]
    private var progressHandler: (@Sendable (UUID, Double) -> Void)?
    private var session: URLSession!

    public init(directory: URL, identifier: String? = nil, sharedContainerIdentifier: String? = nil) throws {
        self.directory = directory; self.identifier = identifier
        try FileManager.default.createDirectory(at: directory, withIntermediateDirectories: true,
                                                attributes: [.posixPermissions: 0o700])
        try FileManager.default.setAttributes([.posixPermissions: 0o700], ofItemAtPath: directory.path)
        super.init()
        // Background URLSession follows redirects without consulting the delegate.
        // Use a default session plus iOS 26 continued-processing tasks so every
        // redirect is denied before provider credentials can leave an approved origin.
        let configuration = URLSessionConfiguration.default
        configuration.httpCookieStorage = nil; configuration.httpShouldSetCookies = false
        configuration.urlCredentialStorage = nil; configuration.urlCache = nil
        configuration.timeoutIntervalForRequest = 90
        configuration.timeoutIntervalForResource = 24 * 3600
        session = URLSession(configuration: configuration, delegate: self, delegateQueue: nil)
    }

    public func setProgressHandler(_ handler: @escaping @Sendable (UUID, Double) -> Void) {
        lock.withLock { progressHandler = handler }
    }
    /// A short-lived invocation owns this session exclusively. Allow any final
    /// cancellation callbacks to finish, then release URLSession's delegate.
    func finishTasksAndInvalidate() {
        session.finishTasksAndInvalidate()
    }
    public func receipt(for id: UUID) -> TransferReceipt? {
        lock.withLock { completed[id] ?? persistedReceipt(for: id) }
    }
    private func persistedReceipt(for id: UUID) -> TransferReceipt? {
        guard let data = try? Data(contentsOf: receiptURL(id)) else { return nil }
        return try? JSONDecoder().decode(TransferReceipt.self, from: data)
    }
    public func forget(_ id: UUID) throws {
        try lock.withLock {
            guard tasks[id] == nil else { throw UPicError.message(L10n.tr("原传输尚未停止，请稍后重试。")) }
            if FileManager.default.fileExists(atPath: receiptURL(id).path) {
                try FileManager.default.removeItem(at: receiptURL(id))
            }
            completed.removeValue(forKey: id); cancellations.remove(id)
        }
    }
    private func receiptURL(_ id: UUID) -> URL { directory.appendingPathComponent(id.uuidString + ".json") }

    public func activeIDs() async -> Set<UUID> {
        lock.withLock { Set(tasks.keys) }
    }
    public func cancel(_ id: UUID) async {
        cancelImmediately(id)
    }
    /// No executor hop between the coordinator's generation check and native
    /// cancellation. Queuing a separate Task could cancel a later reused ID.
    func cancelImmediately(_ id: UUID) {
        let task = lock.withLock { cancellations.insert(id); return tasks[id] }
        task?.cancel()
    }
    public func upload(id: UUID, request: URLRequest, file: URL) async -> TransferReceipt {
        await withTaskCancellationHandler {
            await withCheckedContinuation { continuation in
                let task: URLSessionUploadTask? = lock.withLock {
                    guard !Task.isCancelled, !cancellations.contains(id) else {
                        continuation.resume(returning: TransferReceipt(response: nil, error: nil, cancelled: true))
                        return nil
                    }
                    if let receipt = completed[id] ?? persistedReceipt(for: id) {
                        continuation.resume(returning: receipt)
                        return nil // Reusing an ID requires an explicit forget/retry.
                    }
                    guard tasks[id] == nil else {
                        continuation.resume(returning: TransferReceipt(response: nil, error: L10n.tr("此任务已有正在运行的传输。"), cancelled: false))
                        return nil
                    }
                    let task = session.uploadTask(with: request, fromFile: file)
                    task.taskDescription = id.uuidString
                    completed.removeValue(forKey: id)
                    waiters[id, default: []].append(continuation)
                    tasks[id] = task
                    return task
                }
                task?.resume()
            }
        } onCancel: { self.cancelImmediately(id) }
    }
    public func waitForExisting(_ id: UUID) async -> TransferReceipt {
        await withTaskCancellationHandler {
            await withCheckedContinuation { continuation in
                lock.withLock {
                    if let receipt = completed[id] ?? persistedReceipt(for: id) { continuation.resume(returning: receipt) }
                    else if tasks[id] != nil { waiters[id, default: []].append(continuation) }
                    else {
                        continuation.resume(returning: TransferReceipt(response: nil,
                            error: L10n.tr("原传输已不在运行，且没有可恢复的结果。"), cancelled: false))
                    }
                }
            }
        } onCancel: { self.cancelImmediately(id) }
    }
    public func urlSession(_ session: URLSession, dataTask: URLSessionDataTask, didReceive data: Data) {
        let oversized = lock.withLock {
            var buffer = buffers[dataTask.taskIdentifier] ?? Data()
            guard buffer.count + data.count <= 2 * 1024 * 1024 else {
                responseErrors[dataTask.taskIdentifier] = L10n.tr("存储服务响应超过允许的大小，无法确认上传结果。")
                return true
            }
            buffer.append(data); buffers[dataTask.taskIdentifier] = buffer; return false
        }
        if oversized { dataTask.cancel() }
    }
    public func urlSession(_ session: URLSession, task: URLSessionTask, didSendBodyData bytesSent: Int64,
                           totalBytesSent: Int64, totalBytesExpectedToSend: Int64) {
        guard let id = task.taskDescription.flatMap(UUID.init(uuidString:)), totalBytesExpectedToSend > 0 else { return }
        lock.withLock { progressHandler }?(id, min(1, Double(totalBytesSent) / Double(totalBytesExpectedToSend)))
    }
    public func urlSession(_ session: URLSession, task: URLSessionTask,
                           willPerformHTTPRedirection response: HTTPURLResponse, newRequest request: URLRequest,
                           completionHandler: @escaping @Sendable (URLRequest?) -> Void) {
        completionHandler(nil) // Never forward provider credentials through redirects.
    }
    public func urlSession(_ session: URLSession, task: URLSessionTask, didCompleteWithError error: (any Error)?) {
        guard let id = task.taskDescription.flatMap(UUID.init(uuidString:)) else { return }
        lock.withLock {
            let body = buffers.removeValue(forKey: task.taskIdentifier) ?? Data()
            let responseError = responseErrors.removeValue(forKey: task.taskIdentifier)
            let http = task.response as? HTTPURLResponse
            let response = http.map { response in
                PluginResponse(status: response.statusCode,
                    headers: response.allHeaderFields.reduce(into: [:]) { $0[String(describing: $1.key).lowercased()] = String(describing: $1.value) },
                    body: String(data: body, encoding: .utf8) ?? "")
            }
            var receipt = TransferReceipt(response: response, error: responseError ?? error?.localizedDescription,
                                          cancelled: responseError == nil && (error as? URLError)?.code == .cancelled)
            do {
                try FileRuntimeActivity.critical(reason: "uPic Transfer Receipt") { activity in
                    try activity.check()
                    try JSONEncoder().encode(receipt).write(to: receiptURL(id), options: .atomic)
                    try FileManager.default.setAttributes([.posixPermissions: 0o600], ofItemAtPath: receiptURL(id).path)
                }
                completed.removeValue(forKey: id)
            } catch {
                receipt.response = nil
                receipt.error = L10n.tr("无法保存传输结果，请检查本机存储空间。远端文件可能已经存在。")
                // Retain only the small failure receipt if persistence fails, so a
                // late observer still completes without retaining response bodies.
                completed[id] = receipt
            }
            tasks.removeValue(forKey: id)
            for waiter in waiters.removeValue(forKey: id) ?? [] { waiter.resume(returning: receipt) }
        }
    }
}

```

### Core Architecture Module: `Packages/UPicKit/Sources/UPicEngine/NoRedirectHTTPClient.swift`
```
import UPicLocalization
import Foundation
import UPicDomain

/// Executes one short-lived HTTP request without following redirects, cookies,
/// or shared credential storage. Used for WebDAV MKCOL preflight and remote delete.
final class NoRedirectHTTPClient: NSObject, URLSessionDataDelegate, URLSessionTaskDelegate, @unchecked Sendable {
    private static let maximumResponseBytes = 2 * 1024 * 1024
    private let lock = NSLock()
    private var continuation: CheckedContinuation<PluginResponse, any Error>?
    private var session: URLSession?
    private var task: URLSessionDataTask?
    private var buffer = Data()
    private var terminalError: (any Error)?
    private var cancelled = false

    static func send(_ request: URLRequest, protocolClasses: [AnyClass]? = nil) async throws -> PluginResponse {
        try Task.checkCancellation()
        let client = NoRedirectHTTPClient()
        return try await withTaskCancellationHandler {
            try await withCheckedThrowingContinuation { continuation in
                client.start(request, protocolClasses: protocolClasses, continuation: continuation)
            }
        } onCancel: {
            client.cancel()
        }
    }

    private func start(_ request: URLRequest, protocolClasses: [AnyClass]?,
                       continuation: CheckedContinuation<PluginResponse, any Error>) {
        lock.lock()
        if cancelled {
            lock.unlock()
            continuation.resume(throwing: CancellationError())
            return
        }
        self.continuation = continuation
        let configuration = URLSessionConfiguration.ephemeral
        configuration.httpCookieStorage = nil
        configuration.httpShouldSetCookies = false
        configuration.urlCredentialStorage = nil
        configuration.urlCache = nil
        configuration.timeoutIntervalForRequest = 30
        configuration.timeoutIntervalForResource = 120
        if let protocolClasses { configuration.protocolClasses = protocolClasses }
        let session = URLSession(configuration: configuration, delegate: self, delegateQueue: nil)
        self.session = session
        var sanitized = request
        sanitized.httpShouldHandleCookies = false
        let task = session.dataTask(with: sanitized)
        self.task = task
        lock.unlock()
        task.resume()
    }

    private func cancel() {
        let active = lock.withLock { () -> URLSessionDataTask? in
            cancelled = true
            return task
        }
        active?.cancel()
    }

    func urlSession(_ session: URLSession, task: URLSessionTask,
                    willPerformHTTPRedirection response: HTTPURLResponse, newRequest request: URLRequest,
                    completionHandler: @escaping @Sendable (URLRequest?) -> Void) {
        // Never forward provider credentials across redirects.
        completionHandler(nil)
    }

    func urlSession(_ session: URLSession, dataTask: URLSessionDataTask, didReceive data: Data) {
        let oversized = lock.withLock { () -> Bool in
            guard buffer.count + data.count <= Self.maximumResponseBytes else {
                terminalError = UPicError.message(L10n.tr("存储服务响应超过允许的大小，无法确认上传结果。"))
                return true
            }
            buffer.append(data)
            return false
        }
        if oversized { dataTask.cancel() }
    }

    func urlSession(_ session: URLSession, task: URLSessionTask, didCompleteWithError error: (any Error)?) {
        let (continuation, outcome): (CheckedContinuation<PluginResponse, any Error>?, Result<PluginResponse, any Error>) = lock.withLock {
            let continuation = self.continuation
            self.continuation = nil
            self.session = nil
            self.task = nil
            let body = buffer
            buffer = Data()

            if cancelled || ((error as? URLError)?.code == .cancelled && terminalError == nil) {
                return (continuation, .failure(CancellationError()))
            }
            if let failure = terminalError ?? error {
                return (continuation, .failure(failure))
            }
            guard let http = task.response as? HTTPURLResponse else {
                return (continuation, .failure(UPicError.message(L10n.tr("未收到存储服务响应，请检查远端文件。"))))
            }
            let headers = http.allHeaderFields.reduce(into: [String: String]()) { partial, item in
                partial[String(describing: item.key).lowercased()] = String(describing: item.value)
            }
            return (continuation, .success(PluginResponse(status: http.statusCode, headers: headers,
                                                          body: String(data: body, encoding: .utf8) ?? "")))
        }
        session.invalidateAndCancel()
        continuation?.resume(with: outcome)
    }
}

```

### Core Architecture Module: `Packages/UPicKit/Sources/UPicEngine/PluginConfiguration.swift`
```
import UPicLocalization
import Foundation
import UPicDomain

/// Preserve the complete destination in persistence and job snapshots. Only the
/// execution boundary splits its fields into the plugin SDK's two dictionaries.
struct PluginConfiguration: Sendable {
    let values: [String: String]
    let secrets: [String: String]

    init(_ configuration: [String: String], manifest: PluginManifest, displayManifest: PluginManifest? = nil) throws {
        let secretKeys = Set(manifest.fields.filter { $0.type == .secret }.map(\.id))
        var values = configuration.filter { !secretKeys.contains($0.key) }
        let secrets = configuration.filter { secretKeys.contains($0.key) }
        for field in manifest.fields {
            if field.type != .secret, values[field.id] == nil { values[field.id] = field.defaultValue }
            let value = field.type == .secret ? secrets[field.id] : values[field.id]
            if field.required && (value ?? "").trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
                let label = displayManifest?.fields.first { $0.id == field.id }?.label ?? field.label
                throw UPicError.message(L10n.tr("请在存储服务配置中填写：\(label)"))
            }
        }
        self.values = values
        self.secrets = secrets
    }
}

```

### Core Architecture Module: `Packages/UPicKit/Sources/UPicEngine/RemoteURLDownloader.swift`
```
import UPicLocalization
import Foundation
import UniformTypeIdentifiers
import UPicDomain
import Darwin

/// Downloads a public HTTP(S) resource into a local staging directory for re-hosting.
/// Sends no stored cookies or credentials, streams directly to disk, enforces a byte cap,
/// and sanitizes the resulting filename.
public enum RemoteURLDownloader {
    public static let defaultMaximumBytes: Int64 = 100 * 1024 * 1024
    private static let maximumRedirects = 5

    public static func download(from url: URL, into directory: URL,
                                maximumBytes: Int64 = defaultMaximumBytes) async throws -> URL {
        try await download(from: url, into: directory, maximumBytes: maximumBytes, protocolClasses: nil)
    }

    static func download(from url: URL, into directory: URL,
                         maximumBytes: Int64 = defaultMaximumBytes,
                         protocolClasses: [AnyClass]? = nil) async throws -> URL {
        try Task.checkCancellation()
        guard maximumBytes > 0 else {
            throw UPicError.message(L10n.tr("远程文件超过允许下载的大小限制。"))
        }
        try validateRemoteURL(url)
        guard directory.isFileURL,
              !directory.pathComponents.contains(".."),
              !directory.pathComponents.contains(".") else {
            throw UPicError.message(L10n.tr("待上传文件或暂存目录的路径无效。"))
        }
        try FileManager.default.createDirectory(at: directory, withIntermediateDirectories: true)
        let session = DownloadSession(url: url, directory: directory, maximumBytes: maximumBytes,
                                      protocolClasses: protocolClasses)
        return try await withTaskCancellationHandler {
            try await withCheckedThrowingContinuation { continuation in
                session.start(continuation: continuation)
            }
        } onCancel: {
            session.cancel()
        }
    }

    static func validateRemoteURL(_ url: URL) throws {
        guard let scheme = url.scheme?.lowercased(), scheme == "https" || scheme == "http",
              let host = url.host, !host.isEmpty,
              url.user == nil, url.password == nil,
              !url.absoluteString.contains("\\"),
              !url.absoluteString.unicodeScalars.contains(where: { $0.value < 33 || $0.value == 127 }) else {
            throw UPicError.message(L10n.tr("仅支持下载公开的 HTTP 或 HTTPS 网址。"))
        }
    }

    static func sanitizeFilename(contentDisposition: String?, url: URL?, contentType: String?) -> String {
        let mimeExtension = extensionForContentType(contentType)
        let rawCandidate = parseContentDispositionFilename(contentDisposition)
            ?? extractFilenameFromURL(url)
            ?? "download"

        let cleaned = sanitizeBasename(rawCandidate)
        let baseName = cleaned.isEmpty ? "download" : cleaned

        let nsName = baseName as NSString
        var stem = nsName.deletingPathExtension
        var ext = nsName.pathExtension

        if ext.isEmpty, let mimeExtension, !mimeExtension.isEmpty {
            ext = mimeExtension
        }
        if stem.isEmpty {
            stem = "download"
        }
        return boundedFilename(stem: stem, ext: ext, maximumBytes: 200)
    }

    private static func parseContentDispositionFilename(_ header: String?) -> String? {
        guard let header, !header.isEmpty else { return nil }
        let parts = header.split(separator: ";").map { $0.trimmingCharacters(in: .whitespacesAndNewlines) }
        // Prefer RFC 5987 filename*=charset'lang'percent-encoded-value
        for part in parts {
            let lower = part.lowercased()
            if lower.hasPrefix("filename*=") {
                var value = String(part.dropFirst("filename*=".count)).trimmingCharacters(in: .whitespacesAndNewlines)
                if value.hasPrefix("\""), value.hasSuffix("\""), value.count >= 2 {
                    value = String(value.dropFirst().dropLast())
                }
                if let firstQuote = value.firstIndex(of: "'"),
                   let secondQuote = value[value.index(after: firstQuote)...].firstIndex(of: "'") {
                    let encoded = String(value[value.index(after: secondQuote)...])
                    if let decoded = encoded.removingPercentEncoding, !decoded.isEmpty {
                        return decoded
                    }
                    if !encoded.isEmpty { return encoded }
                }
            }
        }
        for part in parts {
            let lower = part.lowercased()
            if lower.hasPrefix("filename=") {
                var value = String(part.dropFirst("filename=".count)).trimmingCharacters(in: .whitespacesAndNewlines)
                if value.hasPrefix("\""), value.hasSuffix("\""), value.count >= 2 {
                    value = String(value.dropFirst().dropLast())
                    value = value.replacingOccurrences(of: "\\\"", with: "\"")
                        .replacingOccurrences(of: "\\\\", with: "\\")
                }
                if !value.isEmpty { return value }
            }
        }
        return nil
    }

    private static func extractFilenameFromURL(_ url: URL?) -> String? {
        guard let url else { return nil }
        let path = url.path
        guard !path.isEmpty, path != "/" else { return nil }
        let candidate = (path as NSString).lastPathComponent
        guard !candidate.isEmpty, candidate != "/", candidate != ".", candidate != ".." else { return nil }
        return candidate
    }

    private static func sanitizeBasename(_ raw: String) -> String {
        // Strip any directory separators before filtering characters.
        let lastSegment = raw.split(whereSeparator: { $0 == "/" || $0 == "\\" }).last.map(String.init) ?? ""
        let forbidden: Set<Character> = [":", "*", "?", "\"", "<", ">", "|"]
        var filtered = String(lastSegment.unicodeScalars.filter { scalar in
            scalar.value >= 32 && scalar.value != 127
        })
        filtered = String(filtered.map { forbidden.contains($0) ? "_" : $0 })
        filtered = filtered.trimmingCharacters(in: .whitespacesAndNewlines)
        while filtered.hasPrefix(".") {
            filtered.removeFirst()
        }
        filtered = filtered.trimmingCharacters(in: .whitespacesAndNewlines)
        if filtered == "." || filtered == ".." { return "" }
        return filtered
    }

    private static func extensionForContentType(_ contentType: String?) -> String? {
        guard let contentType else { return nil }
        let mime = contentType.split(separator: ";").first?
            .trimmingCharacters(in: .whitespacesAndNewlines)
            .lowercased() ?? ""
        guard !mime.isEmpty, mime != "application/octet-stream", mime != "binary/octet-stream" else { return nil }
        let known: [String: String] = [
            "image/jpeg": "jpg", "image/jpg": "jpg", "image/png": "png",
            "image/webp": "webp", "image/avif": "avif", "image/gif": "gif",
            "image/heic": "heic", "image/heif": "heif", "image/svg+xml": "svg",
            "image/tiff": "tiff", "image/bmp": "bmp", "image/x-icon": "ico",
            "video/mp4": "mp4", "video/quicktime": "mov", "video/webm": "webm",
            "audio/mpeg": "mp3", "audio/wav": "wav",
            "application/pdf": "pdf", "text/plain": "txt", "text/markdown": "md",
            "application/json": "json", "application/zip": "zip"
        ]
        if let mapped = known[mime] { return mapped }
        return UTType(mimeType: mime)?.preferredFilenameExtension
    }

    private static func boundedFilename(stem: String, ext: String, maximumBytes: Int) -> String {
        let safeExt = String(ext.unicodeScalars.filter { $0.isASCII && (Character($0).isLetter || Character($0).isNumber) }.prefix(16))
        let suffix = safeExt.isEmpty ? "" : "." + safeExt
        let maxStemBytes = max(1, maximumBytes - suffix.utf8.count)
        var truncatedStem = ""
        for character in stem {
            let next = truncatedStem + String(character)
            if next.utf8.count > maxStemBytes { break }
            truncatedStem = next
        }
        if truncatedStem.isEmpty { truncatedStem = "download" }
        return truncatedStem + suffix
    }

    private final class DownloadSession: NSObject, URLSessionDataDelegate, URLSessionTaskDelegate, @unchecked Sendable {
        private let lock = NSLock()
        private let sourceURL: URL
        private let directory: URL
        private let maximumBytes: Int64
        private let protocolClasses: [AnyClass]?
        private var continuation: CheckedContinuation<URL, any Error>?
        private var session: URLSession?
        private var task: URLSessionDataTask?
        private var fileHandle: FileHandle?
        private var outputURL: URL?
        private var bytesWritten: Int64 = 0
        private var redirectCount = 0
        private var terminalError: (any Error)?
        private var cancelled = false

        init(url: URL, directory: URL, maximumBytes: Int64, protocolClasses: [AnyClass]?) {
            self.sourceURL = url
            self.directory = directory
            self.maximumBytes = maximumBytes
            self.protocolClasses = protocolClasses
        }

        func start(continuation: CheckedContinuation<URL, any Error>) {
            lock.lock()
            if cancelled {
                lock.unlock()
                continuation.resume(throwing: CancellationError())
                return
            }
            self.continuation = continuation
            let configuration = URLSessionConfiguration.ephemeral
            configuration.httpCookieStorage = nil
            configuration.httpShouldSetCookies = false
            configuration.urlCredentialStorage = nil
            configuration.urlCache = nil
            configuration.timeoutIntervalForRequest = 30
            configuration.timeoutIntervalForResource = 300
            if let protocolClasses { configuration.protocolClasses = protocolC
```

### Core Architecture Module: `Packages/UPicKit/Sources/UPicEngine/StoreKitTransactionHub.swift`
```
import Foundation
import StoreKit

/// One StoreKit update connection for the containing application's lifetime.
/// Subscribers receive verified events synchronously; ownership snapshots are
/// never cached or replayed by this hub. Extensions never subscribe.
@MainActor final class StoreKitTransactionHub {
    static let shared = StoreKitTransactionHub()

    private struct Subscriber {
        weak var entitlements: Entitlements?
    }
    private struct Event: Hashable {
        let transactionID: UInt64
        let signedDate: Date
        let revocationDate: Date?

        init(_ transaction: Transaction) {
            transactionID = transaction.id
            signedDate = transaction.signedDate
            revocationDate = transaction.revocationDate
        }
    }

    private var subscribers: [ObjectIdentifier: Subscriber] = [:]
    private var listener: Task<Void, Never>?
    // Only overlapping completion operations are deduplicated. finish() has
    // no success result; a later redelivery must remain eligible for retry.
    private var finishing: [Event: Task<Void, Never>] = [:]

    private init() {}

    func subscribe(_ entitlements: Entitlements) {
        subscribers[ObjectIdentifier(entitlements)] = Subscriber(entitlements: entitlements)
        guard listener == nil else { return }
        listener = Task { [weak self] in
            for await result in Transaction.updates {
                guard !Task.isCancelled else { return }
                guard case .verified(let transaction) = result else { continue }
                await self?.receive(transaction)
            }
        }
    }

    func unsubscribe(_ entitlements: Entitlements) {
        subscribers.removeValue(forKey: ObjectIdentifier(entitlements))
        // Keep the process-wide iterator alive when a view/model closes.
        // Rebuilding its StoreKit connection can miss external approval events.
    }

    /// Purchase results and external updates share delivery and completion.
    /// Unverified or unrelated products never reach the completion operation.
    @discardableResult
    func receive(_ transaction: Transaction) async -> Bool {
        guard dispatch(transaction) else { return false }
        let event = Event(transaction)
        if let task = finishing[event] {
            await task.value
            return true
        }
        let task = Task<Void, Never> { [weak self] in
            await transaction.finish()
            self?.finishing.removeValue(forKey: event)
        }
        finishing[event] = task
        await task.value
        return true
    }

    /// No strong subscriber reference crosses an asynchronous finish call.
    private func dispatch(_ transaction: Transaction) -> Bool {
        var accepted = false
        var expired: [ObjectIdentifier] = []
        for (identifier, subscriber) in subscribers {
            guard let entitlements = subscriber.entitlements else {
                expired.append(identifier)
                continue
            }
            if entitlements.acceptVerifiedTransaction(transaction) { accepted = true }
        }
        for identifier in expired { subscribers.removeValue(forKey: identifier) }
        return accepted
    }

    /// Await already-delivered transactions before a test resets its shared
    /// StoreKit environment. This does not stop the application's iterator.
    func drainFinishingTransactions() async {
        while !finishing.isEmpty {
            let tasks = Array(finishing.values)
            for task in tasks { await task.value }
        }
    }
}

```

### Core Architecture Module: `Packages/UPicKit/Sources/UPicEngine/TemporaryUploadFiles.swift`
```
import UPicLocalization
import Darwin
import Foundation
import UPicDomain

/// Own short-lived copies from Photos and Shortcuts until the upload queue has
/// staged them. Each file keeps its name in a separate private directory.
public enum TemporaryUploadFiles {
    private static let prefix = "uPicImport-"
    private static let blockSize = 256 * 1024

    /// Always copies off the caller's actor, but returns only when the source is
    /// no longer needed. In a Transferable importer, await this before returning.
    @concurrent public static func copy(_ source: URL, filename: String? = nil) async throws -> URL {
        try copyFile(source, filename: filename, checkCancellation: Task.checkCancellation)
    }

    @concurrent public static func write(_ data: Data, filename: String) async throws -> URL {
        try writeData(data, filename: filename, checkCancellation: Task.checkCancellation)
    }

    public static func cleanUp(_ files: [URL]) {
        for root in Set(files.compactMap(ownedRoot)) { try? FileManager.default.removeItem(at: root) }
    }

    static func copyFile(_ source: URL, filename: String?, checkCancellation: () throws -> Void) throws -> URL {
        try checkCancellation()
        guard source.isFileURL else { throw UPicError.message(L10n.tr("请选择本机文件，不能直接上传网址。")) }
        let name = try checkedFilename(filename ?? source.lastPathComponent)
        let scoped = source.startAccessingSecurityScopedResource()
        defer { if scoped { source.stopAccessingSecurityScopedResource() } }
        let descriptor = open(source.path, O_RDONLY | O_NOFOLLOW | O_NONBLOCK | O_CLOEXEC)
        guard descriptor >= 0 else { throw posixError() }
        let reader = FileHandle(fileDescriptor: descriptor, closeOnDealloc: true)
        defer { try? reader.close() }
        var initial = stat()
        guard fstat(descriptor, &initial) == 0, initial.st_mode & S_IFMT == S_IFREG, initial.st_size >= 0 else {
            throw UPicError.message(L10n.tr("请选择普通文件，暂不支持文件夹、符号链接或特殊文件。"))
        }
        return try createFile(filename: name, checkCancellation: checkCancellation) { writer in
            var remaining = initial.st_size
            while remaining > 0 {
                try checkCancellation()
                let block = try reader.read(upToCount: Int(min(remaining, Int64(blockSize)))) ?? Data()
                guard !block.isEmpty else { throw UPicError.message(L10n.tr("文件在读取时发生变化，请重新选择。")) }
                try checkCancellation()
                try writer.write(contentsOf: block)
                remaining -= Int64(block.count)
            }
            var final = stat()
            guard fstat(descriptor, &final) == 0, final.st_size == initial.st_size,
                  final.st_mtimespec.tv_sec == initial.st_mtimespec.tv_sec,
                  final.st_mtimespec.tv_nsec == initial.st_mtimespec.tv_nsec else {
                throw UPicError.message(L10n.tr("文件在读取时发生变化，请重新选择。"))
            }
        }
    }

    static func writeData(_ data: Data, filename: String, checkCancellation: () throws -> Void) throws -> URL {
        try checkCancellation()
        let name = try checkedFilename(filename)
        return try createFile(filename: name, checkCancellation: checkCancellation) { writer in
            var offset = data.startIndex
            while offset < data.endIndex {
                try checkCancellation()
                let end = min(offset + blockSize, data.endIndex)
                try writer.write(contentsOf: data[offset..<end])
                offset = end
            }
        }
    }

    private static func createFile(filename: String, checkCancellation: () throws -> Void,
                                   write: (FileHandle) throws -> Void) throws -> URL {
        try checkCancellation()
        let root = FileManager.default.temporaryDirectory.appendingPathComponent(prefix + UUID().uuidString, isDirectory: true)
        try FileManager.default.createDirectory(at: root, withIntermediateDirectories: false, attributes: [.posixPermissions: 0o700])
        var completed = false
        defer { if !completed { try? FileManager.default.removeItem(at: root) } }
        let directoryDescriptor = open(root.path, O_RDONLY | O_DIRECTORY | O_NOFOLLOW | O_CLOEXEC)
        guard directoryDescriptor >= 0 else { throw posixError() }
        defer { close(directoryDescriptor) }
        let descriptor = openat(directoryDescriptor, filename, O_WRONLY | O_CREAT | O_EXCL | O_NOFOLLOW | O_CLOEXEC, 0o600)
        guard descriptor >= 0 else { throw posixError() }
        let writer = FileHandle(fileDescriptor: descriptor, closeOnDealloc: true)
        defer { try? writer.close() }
        try write(writer)
        try checkCancellation()
        try writer.close()
        try checkCancellation()
        completed = true
        return root.appendingPathComponent(filename)
    }

    private static func checkedFilename(_ name: String) throws -> String {
        guard !name.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty,
              name != ".", name != "..", !name.contains("/"), !name.contains("\\"),
              name.rangeOfCharacter(from: .controlCharacters) == nil, name.utf8.count <= 255 else {
            throw UPicError.message(L10n.tr("文件名无效，请重命名后再上传。"))
        }
        return name
    }

    private static func ownedRoot(_ file: URL) -> URL? {
        guard file.isFileURL, !file.pathComponents.contains(".."), !file.pathComponents.contains(".") else { return nil }
        let root = file.deletingLastPathComponent()
        let name = root.lastPathComponent
        guard name.hasPrefix(prefix), UUID(uuidString: String(name.dropFirst(prefix.count))) != nil,
              root.deletingLastPathComponent().standardizedFileURL.resolvingSymlinksInPath()
                == FileManager.default.temporaryDirectory.standardizedFileURL.resolvingSymlinksInPath() else { return nil }
        var attributes = stat()
        guard lstat(root.path, &attributes) == 0, attributes.st_mode & S_IFMT == S_IFDIR else { return nil }
        return root
    }

    private static func posixError() -> POSIXError { POSIXError(POSIXErrorCode(rawValue: errno) ?? .EIO) }
}

```

### Core Architecture Module: `Packages/UPicKit/Sources/UPicEngine/UploadCheckpoint.swift`
```
import UPicLocalization
import Foundation
import Security
import UPicData
import UPicDomain

/// The exact request and clock values that produced a transfer. This contains
/// authorization headers and possibly short-lived form tokens: persist only in
/// the device-local Keychain, never alongside ordinary upload-job metadata.
public struct UploadCheckpoint: Codable, Equatable, Sendable {
    public var prepared: PreparedUpload
    public var file: UploadFileInfo
    public var timestamp: String
    public var nowSeconds: Int64

    public init(prepared: PreparedUpload, file: UploadFileInfo, timestamp: String, nowSeconds: Int64) {
        self.prepared = prepared; self.file = file
        self.timestamp = timestamp; self.nowSeconds = nowSeconds
    }
    public init(prepared: PreparedUpload, context: PluginContext) {
        self.init(prepared: prepared, file: context.file, timestamp: context.timestamp, nowSeconds: context.nowSeconds)
    }
}

public enum UploadCheckpointError: LocalizedError, Equatable, Sendable {
    case keychain(OSStatus), invalidData, immutableIdentifier, resourceLimit

    public var errorDescription: String? {
        switch self {
        case .keychain: L10n.tr("暂时无法访问钥匙串中的上传恢复信息。")
        case .invalidData: L10n.tr("上传恢复信息已损坏，无法确认原始上传请求。")
        case .immutableIdentifier: L10n.tr("此上传任务已有不同的恢复信息，请先明确重试。")
        case .resourceLimit: L10n.tr("插件生成的上传恢复信息过大。")
        }
    }
}

public protocol UploadCheckpointing: Sendable {
    func save(_ checkpoint: UploadCheckpoint, id: UUID) throws
    func load(id: UUID) throws -> UploadCheckpoint?
    func remove(id: UUID) throws
}

/// Checkpoints have their own Keychain namespace, are never synchronizable, and
/// cannot migrate to another device through a backup. There is no disk fallback.
/// Reusing a job ID requires explicit removal before saving a different request.
public struct UploadCheckpointStore: UploadCheckpointing {
    private let accessGroup: String?
    private let service: String
    private static let maximumBytes = 2 * 1024 * 1024

    public init(privateVault: CredentialVault) {
        accessGroup = privateVault.accessGroup
        service = privateVault.service + ".upload-checkpoints"
    }

    public func save(_ checkpoint: UploadCheckpoint, id: UUID) throws {
        let encoder = JSONEncoder(); encoder.outputFormatting = [.sortedKeys]
        let data = try encoder.encode(checkpoint)
        guard data.count <= Self.maximumBytes else { throw UploadCheckpointError.resourceLimit }
        var query = baseQuery(id: id)
        query[kSecValueData as String] = data
        query[kSecAttrAccessible as String] = kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly
        let status = SecItemAdd(query as CFDictionary, nil)
        if status == errSecDuplicateItem {
            guard try load(id: id) == checkpoint else { throw UploadCheckpointError.immutableIdentifier }
        } else if status != errSecSuccess { throw UploadCheckpointError.keychain(status) }
    }

    public func load(id: UUID) throws -> UploadCheckpoint? {
        var query = baseQuery(id: id)
        query[kSecReturnData as String] = true
        query[kSecMatchLimit as String] = kSecMatchLimitOne
        var result: CFTypeRef?
        let status = SecItemCopyMatching(query as CFDictionary, &result)
        if status == errSecItemNotFound { return nil }
        guard status == errSecSuccess else { throw UploadCheckpointError.keychain(status) }
        guard let data = result as? Data, data.count <= Self.maximumBytes,
              let checkpoint = try? JSONDecoder().decode(UploadCheckpoint.self, from: data) else {
            throw UploadCheckpointError.invalidData
        }
        return checkpoint
    }

    public func remove(id: UUID) throws {
        let status = SecItemDelete(baseQuery(id: id) as CFDictionary)
        guard status == errSecSuccess || status == errSecItemNotFound else { throw UploadCheckpointError.keychain(status) }
    }

    /// Internal so namespace and non-synchronization can be tested without
    /// accessing the developer's Keychain or requiring signing entitlements.
    func baseQuery(id: UUID) -> [String: Any] {
        var query: [String: Any] = [
            kSecClass as String: kSecClassGenericPassword,
            kSecAttrService as String: service,
            kSecAttrAccount as String: id.uuidString.lowercased(),
            kSecAttrSynchronizable as String: false
        ]
        #if os(macOS)
        query[kSecUseDataProtectionKeychain as String] = true
        #endif
        if let accessGroup { query[kSecAttrAccessGroup as String] = accessGroup }
        return query
    }
}

/// Explicitly ephemeral implementation for tests and non-persistent callers.
/// Production callers inject UploadCheckpointStore; failed Keychain operations
/// must never silently fall back to this store or to ordinary files.
public final class MemoryUploadCheckpointStore: UploadCheckpointing, @unchecked Sendable {
    private let lock = NSLock()
    private var checkpoints: [UUID: UploadCheckpoint] = [:]
    public init() {}

    public func save(_ checkpoint: UploadCheckpoint, id: UUID) throws {
        try lock.withLock {
            if let previous = checkpoints[id], previous != checkpoint { throw UploadCheckpointError.immutableIdentifier }
            checkpoints[id] = checkpoint
        }
    }
    public func load(id: UUID) throws -> UploadCheckpoint? { lock.withLock { checkpoints[id] } }
    public func remove(id: UUID) throws { lock.withLock { checkpoints[id] = nil } }
}

```

### Core Architecture Module: `Packages/UPicKit/Sources/UPicEngine/UploadCoordinator.swift`
```
import UPicLocalization
import Foundation
import Darwin
import UPicDomain
import UPicPlugins
import UPicData

/// Main-app coordinators resume the library. A share session may only execute
/// jobs it admitted itself, including a retry the person explicitly requested.
public enum UploadExecutionScope: Sendable, Equatable {
    case library
    case newJobsOnly
}

public actor UploadCoordinator {
    public let store: LibraryStore
    public nonisolated let executionScope: UploadExecutionScope
    private let catalog: PluginCatalog
    private let runtime: any PluginExecuting
    private let checkpoints: any UploadCheckpointing
    private let fileActivity: FileRuntimeActivity.Factory
    public nonisolated let transfer: NativeTransfer
    private var processing: Set<UUID> = []
    private var processingTasks: [UUID: Task<Void, Never>] = [:]
    private var generations: [UUID: UUID] = [:]
    private var processingAttempts: [UUID: UUID] = [:]
    private var cancellations: [UUID: UUID] = [:]
    private struct ScopedAdmission: Equatable {
        let generation: UUID
        let attemptID: UUID
        let token = UUID()
    }
    private var scopedAdmissions: [UUID: ScopedAdmission] = [:]
    // Completion ends permission to execute that attempt, but the share UI
    // may still present or auto-copy its own completed results.
    private var sessionJobs: [UUID: ScopedAdmission] = [:]
    private var presentationAttempts: [UUID: ScopedAdmission] = [:]
    private static let activeStates: Set<UploadState> = [.queued, .preparing, .uploading, .finishing]

    public init(store: LibraryStore, catalog: PluginCatalog, runtime: any PluginExecuting,
                transfer: NativeTransfer,
                checkpoints: any UploadCheckpointing = MemoryUploadCheckpointStore(),
                executionScope: UploadExecutionScope = .library,
                fileActivity: @escaping FileRuntimeActivity.Factory = FileRuntimeActivity.begin) {
        self.store = store; self.catalog = catalog; self.runtime = runtime
        self.transfer = transfer
        self.checkpoints = checkpoints
        self.executionScope = executionScope
        self.fileActivity = fileActivity
        transfer.setProgressHandler { [weak self] id, progress in
            Task { await self?.updateProgress(id, progress) }
        }
    }

    /// Admission is checked by the caller before this operation. A batch admitted before trial expiry continues.
    public func enqueue(files: [URL], destination: Destination, expectedGeneration: UUID? = nil) async throws -> [UUID] {
        try Task.checkCancellation()
        let namingDate = Date.now
        let namingTimeZone = TimeZone.current
        let generation: UUID
        if let expectedGeneration { generation = expectedGeneration }
        else { generation = try await store.accountGeneration() }
        guard try await store.snapshot(expectedGeneration: generation).destinations.contains(where: {
            $0.id == destination.id && $0.revision == destination.revision && $0.deletedAt == nil
        }) else { throw UPicError.message(L10n.tr("上传目标已更改，请重新选择后上传。")) }
        let package = try await catalog.package(id: destination.pluginID)
        guard try await catalog.isTrusted(package) else { throw UPicError.message(L10n.tr("请先在插件中确认此插件的发布者和权限。")) }
        _ = try PluginConfiguration(destination.configuration, manifest: package.manifest,
                                    displayManifest: package.localizedManifest())
        let capability = package.manifest.effectiveFileSaveCapability
        try destination.fileSaveOptions.validate(capability: capability)
        let batchID = UUID()
        var jobs: [UploadJob] = []
        var stagedFiles: [URL] = []
        var admitted = false
        do {
            for (position, source) in files.enumerated() {
                try Task.checkCancellation()
                let id = UUID()
                let staged = try await UploadPreparation.stageWithMetadata(source, directory: store.stagingDirectory, id: id, options: destination.imageOptions)
                let file = staged.url
                stagedFiles.append(file)
                let name: String
                if file.pathExtension != source.pathExtension { name = source.deletingPathExtension().lastPathComponent + "." + file.pathExtension }
                else { name = source.lastPathComponent }
                let location: FileSaveLocation
                if capability == .serverAssigned {
                    // Old plugins have not promised naming control. Preserve their ABI input.
                    let date = namingDate.formatted(.iso8601.year().month().day().dateSeparator(.dash))
                    location = .init(objectKey: "\(date)/\(id.uuidString.lowercased()).\(file.pathExtension.isEmpty ? "bin" : file.pathExtension)", filename: name)
                } else {
                    var rules = destination.fileSaveOptions
                    if capability == .filename { rules.directoryMode = .root }
                    location = try rules.resolve(filename: name, date: namingDate, identifier: id, timeZone: namingTimeZone, contentMD5: staged.md5)
                }
                jobs.append(UploadJob(id: id, batchID: batchID, position: position, destination: destination,
                    pluginVersion: package.manifest.version, filename: source.lastPathComponent, stagedFileName: file.lastPathComponent, objectKey: location.objectKey,
                    createdAt: namingDate, transferSessionID: transfer.identifier, uploadFilename: location.filename,
                    originalByteCount: staged.originalByteCount, uploadedByteCount: staged.stagedByteCount))
            }
            try Task.checkCancellation()
            try await store.saveJobs(jobs, expectedGeneration: generation, requiringDestination: destination)
            admitted = true
            recordAdmissions(jobs, generation: generation)
            if Task.isCancelled {
                // Cancellation may arrive while the database commits. Preserve
                // the admitted files and explicitly stop the whole batch before
                // throwing, since the caller will not receive its job IDs.
                if executionScope == .newJobsOnly {
                    try? await cancelOwnedAdmissions(Set(jobs.map(\.id)), expectedGeneration: generation)
                } else {
                    for job in jobs { try? await cancel(job.id, expectedGeneration: generation) }
                }
                throw CancellationError()
            }
        } catch {
            if !admitted {
                for file in stagedFiles { try? FileManager.default.removeItem(at: file) }
            }
            throw error
        }
        Task { await self.runPending() }
        return jobs.map(\.id)
    }

    public func runPending() async {
        guard !Task.isCancelled else { return }
        guard let generation = try? await store.accountGeneration() else { return }
        let admissionsBeforeSnapshot = scopedAdmissions
        guard let snapshot = try? await store.snapshot(expectedGeneration: generation) else { return }
        let currentJobs = Dictionary(uniqueKeysWithValues: snapshot.jobs.map { ($0.id, $0) })
        for (id, admission) in admissionsBeforeSnapshot where admission.generation == generation &&
            (currentJobs[id]?.state.isTerminal != false || currentJobs[id]?.executionAttemptID != admission.attemptID) {
            retireAdmission(id, matching: admission)
            if currentJobs[id]?.state != .succeeded || currentJobs[id]?.executionAttemptID != admission.attemptID {
                retireResultOwnership(id, matching: admission)
            }
        }
        for id in processing where snapshot.jobs.first(where: { $0.id == id })?.state == .cancelled {
            cancellations[id] = generation; processingTasks[id]?.cancel(); await transfer.cancel(id)
        }
        for job in snapshot.jobs.sorted(by: { $0.createdAt < $1.createdAt }) where !job.state.isTerminal {
            guard !Task.isCancelled else { break }
            guard (try? await store.accountGeneration()) == generation else { break }
            guard permitsExecution(of: job, generation: generation) else { continue }
            guard !processing.contains(job.id) else { continue }
            guard cancellations[job.id] != generation else { continue }
            guard processing.count < 3 else { break }
            processing.insert(job.id)
            generations[job.id] = generation
            processingAttempts[job.id] = job.executionAttemptID
            // Register before the first suspension so another runPending pass
            // cannot start this job while its disk work runs off this actor.
            let task = Task { await self.process(job) }
            processingTasks[job.id] = task
            // Cancelling this scheduler only stops its next iteration. An
            // admitted upload stops through cancel/account/runtime expiration.
            await task.value
        }
    }

    private func permitsExecution(of job: UploadJob, generation: UUID) -> Bool {
        executionScope == .library || (scopedAdmissions[job.id]?.generation == generation &&
            scopedAdmissions[job.id]?.attemptID == job.executionAttemptID)
    }

    private func recordAdmissions(_ jobs: [UploadJob], generation: UUID) {
        guard executionScope == .newJobsOnly else { return }
        for job in jobs {
            let admission = ScopedAdmission(generation: generation, attemptID: job.executionAttemptID)
            scopedAdmissions[job.id] = admission
            sessionJobs[job.id] = admission
            presentationAttempts[job.id] = admission
        }
    }

    private func retireAdmission(_ id: UUID, matching admission: ScopedAdmission?) {
        guard let admission, scopedAdmissions[id] == admission else { return }
        scopedAdmissions.removeValue(forKey: id)
    }

    private func retireResul
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #262** (2026-06-12): **feat: 迁移 SM.MS 到 S.EE 新 API**
  *Symptoms*: - 更新 API 端点从 smms.app 到 s.ee - 更新请求头 referer 和 origin - 更新表单字段名从 smfile 到 file - 适配新的响应格式（code: 0 表示成功） - 更新获取 API Token 的链接地址  根据 SM.MS 官方迁移通知，所有服务已迁移至 S.EE 平台。 此更新确保 uPic 能够继续正常使用图床服务。  ## Summary of this pull request  ## Does this solve an existing issue? If so, add a link to it  ## Steps to test this feature  ## Screenshots  ## Additional info 

- **Issue #260** (2026-12-03): **几项改进**
  *Symptoms*: 1. 使用 `.xcconfig` 文件控制多 Target 版本号 2. 数据库双击快速复制 URL 3. 数据库页面支持多选操作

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

### Incident Patch 1: `b24a7e87` (2026-12-03)
**Commit Message**: fix(ci,tests): resolve macOS 26 localization, loopback DNS hang, and test contention

**File**: `.github/workflows/ci.yml` (modified, +1/-1)
```diff
@@ -124,7 +124,7 @@ jobs:
       - name: Run all Swift Package tests
         run: |
           set -o pipefail
-          swift test --package-path Packages/UPicKit 2>&1 | tee artifacts/logs/swift-tests.log
+          swift test --package-path Packages/UPicKit --no-parallel 2>&1 | tee artifacts/logs/swift-tests.log
       - name: Build macOS App and share extension without signing
         run: |
           set -o pipefail
```

**File**: `Packages/UPicKit/Tests/UPicDomainTests/FileRuntimeActivityTests.swift` (modified, +26/-4)
```diff
@@ -42,14 +42,36 @@ private final class RuntimeProbe: @unchecked Sendable {
         defer { _ = flock(owner, LOCK_UN); Darwin.close(owner); Darwin.close(waiter) }
         #expect(flock(owner, LOCK_EX | LOCK_NB) == 0)
         let activity = FileRuntimeActivity(granted: true)
-        DispatchQueue.global().asyncAfter(deadline: .now() + 0.02) { activity.expire() }
+        final class ExpiryClock: @unchecked Sendable {
+            let started = DispatchSemaphore(value: 0)
+            let finished = DispatchSemaphore(value: 0)
+            private let lock = NSLock()
+            private var instant: ContinuousClock.Instant?
+            var expiredAt: ContinuousClock.Instant? { lock.withLock { instant } }
+            func markExpired() { lock.withLock { instant = ContinuousClock.now } }
+        }
+        let clock = ExpiryClock()
+        // Use a dedicated thread rather than DispatchQueue.global() so CPU saturation
+        // from concurrent test suites cannot starve expiry past acquireLock's deadline.
+        Thread.detachNewThread {
+            clock.started.signal()
+            usleep(20_000)
+            clock.markExpired()
+            activity.expire()
+            clock.finished.signal()
+        }
+        clock.started.wait()
+        defer { clock.finished.wait() }
         let start = ContinuousClock.now
         #expect(throws: CancellationError.self) {
             try FileRuntimeActivity.critical(reason: "waiting", factory: { _ in activity }) { scope in
-                try scope.acquireLock(waiter)
+                try scope.acquireLock(waiter, timeout: 5)
             }
         }
-        #expect(start.duration(to: .now) < .milliseconds(500))
+        let finishedAt = ContinuousClock.now
+        let expiredAt = try #require(clock.expiredAt)
+        #expect(expiredAt.duration(to: finishedAt) < .seconds(1))
+        #expect(start.duration(to: finishedAt) < .seconds(4))
         #expect(activity.isFinished)
         #expect(flock(waiter, LOCK_EX | LOCK_NB) != 0 && errno == EWOULDBLOCK)
     }
@@ -64,7 +86,7 @@ private final class RuntimeProbe: @unchecked Sendable {
         defer { activity.finish() }
         let start = ContinuousClock.now
         #expect(throws: POSIXError.self) { try activity.acquireLock(waiter, timeout: 0.03) }
-        #expect(start.duration(to: .now) < .milliseconds(500))
+        #expect(start.duration(to: .now) < .seconds(1))
     }
 
     @Test(arguments: [false, true])
```

**File**: `Packages/UPicKit/Tests/UPicEngineTests/RemoteDeleteAndExtendedUploadTests.swift` (modified, +39/-7)
```diff
@@ -28,7 +28,7 @@ private final class InlineLoopbackServer: @unchecked Sendable {
         let ready = root.appendingPathComponent("ready.json")
         let stderrLog = root.appendingPathComponent("stderr.log")
         let pythonCode = #"""
-import argparse, json
+import argparse, json, socketserver
 from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
 from pathlib import Path
 
@@ -37,9 +37,17 @@ class Server(ThreadingHTTPServer):
     def __init__(self):
         super().__init__(("127.0.0.1", 0), Handler)
         self.events = []
+    def server_bind(self):
+        # Skip HTTPServer.server_bind()'s socket.getfqdn("127.0.0.1") reverse DNS lookup,
+        # which can stall for 10-35s on macOS CI runners.
+        socketserver.TCPServer.server_bind(self)
+        host, port = self.server_address[:2]
+        self.server_name = host
+        self.server_port = port
 
 class Handler(BaseHTTPRequestHandler):
     protocol_version = "HTTP/1.1"
+    def address_string(self): return self.client_address[0]
     def log_message(self, *_): pass
 
     def reply(self, status, obj):
@@ -117,33 +125,57 @@ server.serve_forever(poll_interval=0.05)
         posix_spawn_file_actions_addopen(&actions, STDOUT_FILENO, "/dev/null", O_WRONLY, 0)
         posix_spawn_file_actions_addopen(&actions, STDERR_FILENO, stderrLog.path, O_WRONLY | O_CREAT | O_TRUNC, 0o600)
 
+        var attributes: posix_spawnattr_t?
+        posix_spawnattr_init(&attributes)
+        defer { posix_spawnattr_destroy(&attributes) }
+        var defaultSignals = sigset_t()
+        sigfillset(&defaultSignals)
+        var emptyMask = sigset_t()
+        sigemptyset(&emptyMask)
+        posix_spawnattr_setsigdefault(&attributes, &defaultSignals)
+        posix_spawnattr_setsigmask(&attributes, &emptyMask)
+        posix_spawnattr_setflags(&attributes, Int16(POSIX_SPAWN_SETSIGDEF | POSIX_SPAWN_SETSIGMASK | POSIX_SPAWN_CLOEXEC_DEFAULT))
+
         var arguments: [UnsafeMutablePointer<CChar>?] = []
         for argument in ["/usr/bin/env", "python3", script.path, "--ready-file", ready.path] {
             arguments.append(strdup(argument))
         }
         arguments.append(nil)
         defer { for argument in arguments { free(argument) } }
 
-        let path = ProcessInfo.processInfo.environment["PATH"] ?? "/usr/bin:/bin:/opt/homebrew/bin"
+        let inherited = ProcessInfo.processInfo.environment
+        let path = inherited["PATH"] ?? "/usr/bin:/bin:/opt/homebrew/bin"
+        var environmentValues = ["PATH=" + path, "PYTHONIOENCODING=utf-8", "PYTHONDONTWRITEBYTECODE=1"]
+        for key in ["HOME", "TMPDIR", "DEVELOPER_DIR"] {
+            if let value = inherited[key] { environmentValues.append("\(key)=\(value)") }
+        }
         var environment: [UnsafeMutablePointer<CChar>?] = []
-        for value in ["PATH=" + path, "PYTHONIOENCODING=utf-8"] {
+        for value in environmentValues {
             environment.append(strdup(value))
         }
         environment.append(nil)
         defer { for value in environment { free(value) } }
 
         var child: pid_t = 0
-        let status = posix_spawn(&child, "/usr/bin/env", &actions, nil, &arguments, &environment)
+        let status = posix_spawn(&child, "/usr/bin/env", &actions, &attributes, &arguments, &environment)
         guard status == 0 else { throw POSIXError(POSIXErrorCode(rawValue: status) ?? .EIO) }
         self.pid = child
 
-        let deadline = ContinuousClock.now.advanced(by: .seconds(10))
+        let deadline = ContinuousClock.now.advanced(by: .seconds(15))
         while !FileManager.default.fileExists(atPath: ready.path) {
+            var waitStatus: Int32 = 0
+            if waitpid(child, &waitStatus, WNOHANG) == child {
+                reaped = true
+                let stderr = ((try? String(contentsOf: stderrLog, encoding: .utf8)) ?? "").trimmingCharacters(in: .whitespacesAndNewlines)
+                throw UPicError.message("Loopback server exited early (\(waitStatus)): \(stderr)")
+            }
             guard ContinuousClock.now < deadline else {
                 kill(child, SIGKILL)
-                var waitStatus: Int32 = 0
                 _ = waitpid(child, &waitStatus, 0)
-                throw UPicError.message("Loopback server startup timeout")
+                reaped = true
+                let stderr = ((try? String(contentsOf: stderrLog, encoding: .utf8)) ?? "").trimmingCharacters(in: .whitespacesAndNewlines)
+                let message = stderr.isEmpty ? "Loopback server startup timeout" : "Loopback server startup timeout: \(stderr)"
+                throw UPicError.message(message)
             }
             try await Task.sleep(for: .milliseconds(20))
         }
```

**File**: `Packages/UPicKit/Tests/UPicEngineTests/TemporaryUploadFilesTests.swift` (modified, +13/-5)
```diff
@@ -56,7 +56,7 @@ struct TemporaryUploadFilesTests {
         for invalid in [fixture.directory, link, fifo] {
             await #expect(throws: (any Error).self) { try await TemporaryUploadFiles.copy(invalid) }
         }
-        #expect(started.duration(to: .now) < .seconds(1))
+        #expect(started.duration(to: .now) < .seconds(5))
         #expect(try Data(contentsOf: source) == Data([1, 2, 3]))
     }
 
@@ -114,15 +114,15 @@ struct TemporaryUploadFilesTests {
         defer { fixture.cleanUp() }
         let name = "running-cancellation-\(UUID()).bin"
         let source = try fixture.file(name, Data())
-        let sourceSize: UInt64 = 1024 * 1024 * 1024
+        let sourceSize: UInt64 = 4 * 1024 * 1024 * 1024
         // A sparse file supplies a long copy without allocating a giant Data or
         // filling the disk; cancel as soon as a partial output becomes visible.
         let writer = try FileHandle(forWritingTo: source)
         try writer.truncate(atOffset: sourceSize)
         try writer.close()
         let copying = Task { @MainActor in try await TemporaryUploadFiles.copy(source) }
         var observedRoot: URL?
-        let deadline = ContinuousClock.now.advanced(by: .seconds(3))
+        let deadline = ContinuousClock.now.advanced(by: .seconds(10))
         while ContinuousClock.now < deadline {
             await Task.yield()
             if let root = TemporaryFileFixture.importRoots(containing: name).first,
@@ -202,7 +202,15 @@ private struct TemporaryFileFixture {
     }
     func cleanUp() { try? FileManager.default.removeItem(at: directory) }
     static func importRoots(containing name: String) -> Set<URL> {
-        Set((try? FileManager.default.contentsOfDirectory(at: FileManager.default.temporaryDirectory, includingPropertiesForKeys: nil))?
-            .filter { $0.lastPathComponent.hasPrefix("uPicImport-") && FileManager.default.fileExists(atPath: $0.appendingPathComponent(name).path) } ?? [])
+        let base = FileManager.default.temporaryDirectory
+        guard let entries = try? FileManager.default.contentsOfDirectory(atPath: base.path) else { return [] }
+        var roots: Set<URL> = []
+        for entry in entries where entry.hasPrefix("uPicImport-") {
+            let root = base.appendingPathComponent(entry, isDirectory: true)
+            if FileManager.default.fileExists(atPath: root.appendingPathComponent(name).path) {
+                roots.insert(root)
+            }
+        }
+        return roots
     }
 }
```

**File**: `Packages/UPicKit/Tests/UPicEngineTests/UploadFilesTests.swift` (modified, +43/-15)
```diff
@@ -1,3 +1,4 @@
+import Darwin
 import Foundation
 import Testing
 import UPicDomain
@@ -271,10 +272,10 @@ struct UploadFilesTests {
         let copying = Task.detached {
             try UploadFiles.stage(source, directory: staging, id: id, options: .init())
         }
-        let observedPartialWrite = await waitForPartialWrite(output)
-        copying.cancel()
+        let watcher = PartialWriteCanceller(output: output, maxSize: Self.sparseFileSize) { copying.cancel() }
         await #expect(throws: CancellationError.self) { try await copying.value }
-        #expect(observedPartialWrite, "The test must cancel a real in-progress copy, not merely a task before it starts.")
+        watcher.finish()
+        #expect(watcher.observedPartialWrite, "The test must cancel a real in-progress copy, not merely a task before it starts.")
         #expect(!FileManager.default.fileExists(atPath: output.path))
         #expect(try FileManager.default.contentsOfDirectory(atPath: staging.path).isEmpty)
         try assertSparseSourcePreserved(source)
@@ -288,10 +289,10 @@ struct UploadFilesTests {
             try UploadFiles.multipart(file: source, info: info, body: .init(kind: .multipart, fileField: "file"),
                                       to: output, boundary: "fixture")
         }
-        let observedPartialWrite = await waitForPartialWrite(output)
-        composing.cancel()
+        let watcher = PartialWriteCanceller(output: output, maxSize: Self.sparseFileSize) { composing.cancel() }
         await #expect(throws: CancellationError.self) { try await composing.value }
-        #expect(observedPartialWrite)
+        watcher.finish()
+        #expect(watcher.observedPartialWrite)
         #expect(!FileManager.default.fileExists(atPath: output.path))
         try assertSparseSourcePreserved(source)
     }
@@ -479,7 +480,7 @@ struct UploadFilesTests {
         #expect(px[0] > 240 && px[1] > 240 && px[2] > 240)
     }
 
-    private static let sparseFileSize: Int64 = 256 * 1024 * 1024
+    private static let sparseFileSize: Int64 = 1024 * 1024 * 1024
     private static let sparseMarker = Data("uPic-cancellation-fixture".utf8)
 
     private func largeSparseFile(in root: URL) throws -> URL {
@@ -503,14 +504,41 @@ struct UploadFilesTests {
         #expect(try handle.read(upToCount: Self.sparseMarker.count) == Self.sparseMarker)
     }
 
-    private func waitForPartialWrite(_ output: URL) async -> Bool {
-        let deadline = ContinuousClock.now.advanced(by: .seconds(5))
-        while ContinuousClock.now < deadline {
-            if let attributes = try? FileManager.default.attributesOfItem(atPath: output.path),
-               let size = attributes[.size] as? NSNumber,
-               size.int64Value >= 1024 * 1024, size.int64Value < Self.sparseFileSize { return true }
-            try? await Task.sleep(for: .milliseconds(1))
+    /// Watches the output file from a dedicated thread and cancels the task the
+    /// moment a partial write is visible, avoiding Swift cooperative-pool starvation
+    /// under constrained CI CPUs.
+    private final class PartialWriteCanceller: @unchecked Sendable {
+        private let lock = NSLock()
+        private var stopRequested = false
+        private var observed = false
+        private let finished = DispatchSemaphore(value: 0)
+
+        var observedPartialWrite: Bool { lock.withLock { observed } }
+
+        init(output: URL, maxSize: Int64, cancel: @escaping @Sendable () -> Void) {
+            let path = output.path
+            let started = DispatchSemaphore(value: 0)
+            Thread.detachNewThread {
+                started.signal()
+                let deadline = ContinuousClock.now.advanced(by: .seconds(15))
+                while ContinuousClock.now < deadline {
+                    if self.lock.withLock({ self.stopRequested }) { break }
+                    var info = stat()
+                    if stat(path, &info) == 0, info.st_size >= 1024 * 1024, info.st_size < maxSize {
+                        self.lock.withLock { self.observed = true }
+                        cancel()
+                        break
+                    }
+                    usleep(1_000)
+                }
+                self.finished.signal()
+            }
+            started.wait()
+        }
+
+        func finish() {
+            lock.withLock { stopRequested = true }
+            finished.wait()
         }
-        return false
     }
 }
```

**File**: `Packages/UPicKit/Tests/UPicEngineTests/UploadIntegrationTests.swift` (modified, +34/-9)
```diff
@@ -28,30 +28,49 @@ private final class LoopbackProcess: @unchecked Sendable {
         posix_spawn_file_actions_addopen(&actions, STDIN_FILENO, "/dev/null", O_RDONLY, 0)
         posix_spawn_file_actions_addopen(&actions, STDOUT_FILENO, "/dev/null", O_WRONLY, 0)
         posix_spawn_file_actions_addopen(&actions, STDERR_FILENO, diagnostics.path, O_WRONLY | O_CREAT | O_TRUNC, 0o600)
+        var attributes: posix_spawnattr_t?
+        posix_spawnattr_init(&attributes)
+        defer { posix_spawnattr_destroy(&attributes) }
+        var defaultSignals = sigset_t()
+        sigfillset(&defaultSignals)
+        var emptyMask = sigset_t()
+        sigemptyset(&emptyMask)
+        posix_spawnattr_setsigdefault(&attributes, &defaultSignals)
+        posix_spawnattr_setsigmask(&attributes, &emptyMask)
+        posix_spawnattr_setflags(&attributes, Int16(POSIX_SPAWN_SETSIGDEF | POSIX_SPAWN_SETSIGMASK | POSIX_SPAWN_CLOEXEC_DEFAULT))
         var arguments: [UnsafeMutablePointer<CChar>?] = []
         for argument in ["/usr/bin/env", "python3", script.path, "--ready-file", ready.path] {
             arguments.append(strdup(argument))
         }
         arguments.append(nil)
         defer { for argument in arguments { free(argument) } }
-        let path = ProcessInfo.processInfo.environment["PATH"] ?? "/usr/bin:/bin:/opt/homebrew/bin"
+        let inherited = ProcessInfo.processInfo.environment
+        let path = inherited["PATH"] ?? "/usr/bin:/bin:/opt/homebrew/bin"
+        var environmentValues = ["PATH=" + path, "PYTHONIOENCODING=utf-8", "PYTHONDONTWRITEBYTECODE=1"]
+        for key in ["HOME", "TMPDIR", "DEVELOPER_DIR"] {
+            if let value = inherited[key] { environmentValues.append("\(key)=\(value)") }
+        }
         var environment: [UnsafeMutablePointer<CChar>?] = []
-        for value in ["PATH=" + path, "PYTHONIOENCODING=utf-8"] {
+        for value in environmentValues {
             environment.append(strdup(value))
         }
         environment.append(nil)
         defer { for value in environment { free(value) } }
         var child: pid_t = 0
-        let result = posix_spawn(&child, "/usr/bin/env", &actions, nil, &arguments, &environment)
+        let result = posix_spawn(&child, "/usr/bin/env", &actions, &attributes, &arguments, &environment)
         guard result == 0 else { throw POSIXError(POSIXErrorCode(rawValue: result) ?? .EIO) }
         pid = child
     }
 
+    func stderrText() -> String {
+        ((try? String(contentsOf: diagnostics, encoding: .utf8)) ?? "").trimmingCharacters(in: .whitespacesAndNewlines)
+    }
+
     func checkRunning() throws {
         var status: Int32 = 0
         if waitpid(pid, &status, WNOHANG) == pid {
             reaped = true
-            throw FixtureFailure.serverExited(status, (try? String(contentsOf: diagnostics, encoding: .utf8)) ?? "")
+            throw FixtureFailure.serverExited(status, stderrText())
         }
     }
 
@@ -193,6 +212,8 @@ private final class UploadFixture: @unchecked Sendable {
         self.source = source; self.payload = payload; self.destination = destination
     }
 
+    private static let defaultPayload: Data = Data((0..<(1024 * 1024 + 257)).map { UInt8(truncatingIfNeeded: $0) })
+
     static func make(path: String = "/upload", multipart: Bool = false, trusted: Bool = true,
                      acceptedStatus: Int = 200, finishFailure: Bool = false,
                      fileSaveCapability: FileSaveCapability? = nil) async throws -> UploadFixture {
@@ -204,10 +225,14 @@ private final class UploadFixture: @unchecked Sendable {
         let server = project.appendingPathComponent("Scripts/mock-upload-server.py")
         let process = try LoopbackProcess(script: server, ready: ready, diagnostics: root.appendingPathComponent("server-error.log"))
         do {
-            let deadline = ContinuousClock.now.advanced(by: .seconds(10))
+            let deadline = ContinuousClock.now.advanced(by: .seconds(15))
             while !FileManager.default.fileExists(atPath: ready.path) {
                 try process.checkRunning()
-                guard ContinuousClock.now < deadline else { throw FixtureFailure.timeout("Python loopback server startup") }
+                guard ContinuousClock.now < deadline else {
+                    let details = process.stderrText()
+                    let message = details.isEmpty ? "Python loopback server startup" : "Python loopback server startup: \(details)"
+                    throw FixtureFailure.timeout(message)
+                }
                 try await Task.sleep(for: .milliseconds(20))
             }
             struct Ready: Decodable { var origin: String }
@@ -264,7 +289,7 @@ private final class UploadFixture: @unchecked Sendable {
                 transfer: transfer)
             let source = root.appendingPathComponent("payload.bin")
             // Cross the 1 MiB streaming buffer boundary and include arbitrary non-UTF-8 bytes.
-            let payload = Data((0
```

**File**: `Packages/UPicKit/Tests/UPicLocalizationTests/LocalizationTests.swift` (modified, +8/-1)
```diff
@@ -4,7 +4,14 @@ import Testing
 
 struct LocalizationTests {
     private func bundle(_ language: String) throws -> Bundle {
-        let url = try #require(L10n.resourceBundle.url(forResource: language, withExtension: "lproj"))
+        // SwiftPM's native/llbuild resource processor lowercases .lproj directory names
+        // (zh-hans.lproj), while Xcode and Swift Build preserve BCP-47 casing (zh-Hans.lproj).
+        // Resolve through the bundle's localization list while still requiring an exact
+        // case-insensitive match so a missing localization cannot silently fall back to English.
+        let localization = try #require(
+            L10n.resourceBundle.localizations.first { $0.caseInsensitiveCompare(language) == .orderedSame }
+        )
+        let url = try #require(L10n.resourceBundle.url(forResource: localization, withExtension: "lproj"))
         return try #require(Bundle(url: url))
     }
 
```

**File**: `Packages/UPicKit/Tests/UPicUITests/SharedFilesTests.swift` (modified, +2/-2)
```diff
@@ -105,7 +105,7 @@ import Darwin
                                         type: UTType.png.identifier, prefersSourceName: true, checkCancellation: {})
             }
         }
-        #expect(start.duration(to: .now) < .seconds(1))
+        #expect(start.duration(to: .now) < .seconds(5))
         #expect(try FileManager.default.contentsOfDirectory(atPath: fixture.root.path).isEmpty)
         #expect(try Data(contentsOf: source) == Data([8]))
     }
@@ -144,7 +144,7 @@ import Darwin
         let start = ContinuousClock.now
         receiving.cancel()
         await #expect(throws: CancellationError.self) { try await receiving.value }
-        #expect(start.duration(to: .now) < .seconds(1))
+        #expect(start.duration(to: .now) < .seconds(5))
         #expect(provider.progress.isCancelled)
         #expect(!FileManager.default.fileExists(atPath: stagedRoot.path))
 
```

---

### Incident Patch 2: `c9d8b18f` (2026-12-03)
**Commit Message**: fix(plugin-sdk,ci): support npm 11/12 pack --json output and clean OIDC Trusted Publishing

**File**: `.github/workflows/publish-sdk.yml` (modified, +2/-3)
```diff
@@ -33,13 +33,12 @@ jobs:
       - uses: actions/setup-node@v7
         with:
           node-version: '24'
-          registry-url: 'https://registry.npmjs.org'
           package-manager-cache: false
 
-      - name: Ensure npm supports OIDC Trusted Publishing
+      - name: Verify npm supports OIDC Trusted Publishing
         run: |
-          npm install -g npm@latest
           npm --version
+          node -e 'const [maj, min, pat] = require("node:child_process").execSync("npm --version", { encoding: "utf8" }).trim().split(".").map(Number); if (maj < 11 || (maj === 11 && (min < 5 || (min === 5 && pat < 1)))) { throw new Error(`npm >= 11.5.1 required for OIDC Trusted Publishing, got ${maj}.${min}.${pat}`); }'
 
       - name: Verify package metadata and tag version
         env:
```

**File**: `PluginSDK/tests/build.test.mjs` (modified, +2/-1)
```diff
@@ -275,7 +275,8 @@ test('a real npm tarball consumer typechecks every public export and runs all th
     };
     // A packed dependency must work without a symlink back to repository node_modules.
     // npm pack also verifies the generated declarations through its real prepack hook.
-    const pack = JSON.parse(run('npm', ['pack', '--offline', '--json', '--pack-destination', f.root], sdkRoot))[0];
+    const packed = JSON.parse(run('npm', ['pack', '--offline', '--json', '--pack-destination', f.root], sdkRoot));
+    const pack = Array.isArray(packed) ? packed[0] : packed;
     const tarball = join(f.root, pack.filename);
     const tarListing = run('tar', ['-tvzf', tarball], f.root);
     for (const binScript of ['scripts/build.mjs', 'scripts/package.mjs', 'scripts/update-metadata.mjs']) {
```

---

### Incident Patch 3: `c4cce5e7` (2026-12-03)
**Commit Message**: chore(plugin-sdk): remove unused legacy signed-update.json test fixture

**File**: `PluginSDK/tests/fixtures/signed-update.json` (removed, +0/-18)
```diff
@@ -1,18 +0,0 @@
-{
-  "note": "Test-only public fixture generated with the signing CLI implementation; no private key retained.",
-  "source": {
-    "pluginID": "test.signed",
-    "indexURL": "https://example.invalid/update.json",
-    "publicKeyBase64": "lT6jvsMzdRHf1U1wwtFPprexcUxRoAWMy7PZ+qmwtsA="
-  },
-  "envelope": {
-    "payload": "eyJpZCI6InRlc3Quc2lnbmVkIiwidmVyc2lvbiI6IjEuMi4zIiwicGFja2FnZVVSTCI6Imh0dHBzOi8vZXhhbXBsZS5pbnZhbGlkL3Rlc3Quc2lnbmVkLTEuMi4zLnVwaWNwbHVnaW4iLCJzaGEyNTYiOiJmOGZiMmU2MDEyM2IxYjY1ZmNkYjNiZjI5YjI5OGEwNjM4ODZjNTcxNjE0YTdmMmZiZjhkNjJlYzYwZGJmMmJhIn0=",
-    "signature": "0xdz8HctJ3pwTMQOciybraeoZPZjTNZAkOGl2y49H+BH2GrkFU8rCFhCypCSRr+gt9pO6jfq1nGzhCQ5OmddAg=="
-  },
-  "offer": {
-    "id": "test.signed",
-    "version": "1.2.3",
-    "packageURL": "https://example.invalid/test.signed-1.2.3.upicplugin",
-    "sha256": "f8fb2e60123b1b65fcdb3bf29b298a063886c571614a7f2fbf8d62ec60dbf2ba"
-  }
-}
```

#### Recent Merged Pull Requests:
- **PR #262** (2026-06-12): feat: 迁移 SM.MS 到 S.EE 新 API (@Liu-Vince)
- **PR #260** (closed): 几项改进 (@L1cardo)
- **PR #259** (2025-11-05): 修复 Action Extension 不出现的问题 (@L1cardo)
- **PR #258** (2025-11-05): uPic 2.0 (@L1cardo)
- **PR #257** (2025-09-28): 多项迁移 (@L1cardo)
- **PR #256** (2025-09-09): feat: add reveal toggle for secure text fields in configuration views (@missuo)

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

## X. ci,tests): resolve macOS 26 localization, loopback DNS hang, and test contention

**RULE**:
When implementing operations in `.github/workflows/ci.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in gee1k/uPic. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b24a7e87`: ci,tests): resolve macOS 26 localization, loopback DNS hang, and test contention. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
          swift test --package-path Packages/UPicKit --no-parallel 2>&1 | tee artifacts/logs/swift-tests.log
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
          swift test --package-path Packages/UPicKit 2>&1 | tee artifacts/logs/swift-tests.log
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b24a7e87` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
