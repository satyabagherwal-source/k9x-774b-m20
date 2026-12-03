# Domain G — Architecture Intelligence: Architecture Intelligence: jithin-sabu-purge-app-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "jithin-sabu-purge-app-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T15:00:54.100Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-jithin-sabu-purge-app-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jithin-sabu-purge-app-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T15:00:54.100Z`  
> **Learning ID**: `LEARN-EVO-jithin-sabu-purge-app-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from jithin-sabu-purge-app-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/jithin-sabu-purge-app-learnings.md`  
> **Source**: github ([https://github.com/jithin-sabu/purge-app](https://github.com/jithin-sabu/purge-app))  
> **Source Version**: `bf6a4f40`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T15:00:47.393Z  
> **Learning ID**: `learn-github-jithin-sabu-purge-app`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): jithin-sabu/purge-app

> **Canonical Artifact**: `07_PROJECT_LEARNING/jithin-sabu-purge-app-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/jithin-sabu/purge-app](https://github.com/jithin-sabu/purge-app))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T15:00:47.388Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `jithin-sabu/purge-app`
- **Description**: Free up your Mac. Safely. A free, open-source native Mac app that clears the cache and junk your Mac piles up on its own. Files go to the Trash by default, so you can put them back.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 2077 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `PurgeAssetWorker/PurgeAssetWorkerMain.swift`
```
import Foundation

/// Throwaway child process for Purge's two private Apple Intelligence calls
/// (issue #133): releasing the model sets and asking for them again. Purge runs
/// it as `io.getpurge.assetworker <op> <json>` from its own bundle, once per
/// call, and reads one JSON object back on stdout. A changed private interface
/// crashes this process, which Purge reports as such, and never Purge itself.
///
/// Ops: `load`, `asset-type` {assetSet}, `reset` {assetSets}, `unsubscribe`
/// {subscriber, names}, `subscribe` {subscriber, subscriptions: [{name,
/// usageAliasCandidates, assetSetUsages}]}, where each alias lists the values
/// to try in order and gets the first this macOS knows. Every op refuses what it is not given:
/// a reset with no sets is never sent, because the service reads that as all.
@main
enum PurgeAssetWorkerMain {
    static func main() {
        let arguments = Array(CommandLine.arguments.dropFirst())
        guard let op = arguments.first else {
            reply(["ok": false, "error": "no op"])
            return
        }
        let input: [String: Any]
        if arguments.count > 1, let data = arguments[1].data(using: .utf8),
           let object = try? JSONSerialization.jsonObject(with: data) as? [String: Any] {
            input = object
        } else {
            input = [:]
        }
        do {
            reply(["ok": true, "result": try perform(op, input)])
        } catch {
            var failure: [String: Any] = ["ok": false, "error": describe(error)]
            // The domain and code go apart from the text, so Purge can put the
            // well-known ones in plain words and keep the whole text for the
            // details (#343). The worker's own refusals have neither.
            if !(error is UnifiedAssetCalls.CallError) {
                let nsError = error as NSError
                failure["errorDomain"] = nsError.domain
                failure["errorCode"] = nsError.code
                failure["errorSummary"] = summary(nsError)
            }
            reply(failure)
        }
    }

    private static func reply(_ object: [String: Any]) {
        guard let data = try? JSONSerialization.data(withJSONObject: jsonSafe(object)) else {
            FileHandle.standardOutput.write(Data("{\"ok\":false,\"error\":\"reply could not be encoded\"}".utf8))
            return
        }
        FileHandle.standardOutput.write(data)
    }

    /// The error without its userInfo: short enough for one line.
    private static func summary(_ error: NSError) -> String {
        "\(error.domain) \(error.code): \(error.localizedDescription)"
    }

    private static func describe(_ error: Error) -> String {
        if let failure = error as? UnifiedAssetCalls.CallError { return failure.description }
        let nsError = error as NSError
        var parts = [summary(nsError)]
        if let reason = nsError.localizedFailureReason { parts.append(reason) }
        for (key, value) in nsError.userInfo
        where key != NSLocalizedDescriptionKey && key != NSLocalizedFailureReasonErrorKey {
            parts.append("\(key): \(value)")
        }
        return parts.joined(separator: "; ")
    }

    private static func string(_ input: [String: Any], _ key: String) throws -> String {
        guard let value = input[key] as? String, !value.isEmpty else {
            throw UnifiedAssetCalls.CallError("worker input has no \(key)")
        }
        return value
    }

    private static func perform(_ op: String, _ input: [String: Any]) throws -> [String: Any] {
        switch op {
        case "load":
            try UnifiedAssetCalls.load()
            return ["available": true]

        case "asset-type":
            let set = try string(input, "assetSet")
            if let type = try UnifiedAssetCalls.assetType(forSet: set) {
                return ["assetType": type]
            }
            return ["assetType": NSNull()]

        case "reset":
            guard let sets = input["assetSets"] as? [String], !sets.isEmpty,
                  sets.allSatisfy({ !$0.isEmpty })
            else { throw UnifiedAssetCalls.CallError("refusing a reset with no asset sets") }
            try UnifiedAssetCalls.send(["Operation": "ResetAssetSets", "AssetSets": sets], timeout: 120)
            return ["reset": sets]

        case "unsubscribe":
            let subscriber = try string(input, "subscriber")
            guard let names = input["names"] as? [String], !names.isEmpty else {
                throw UnifiedAssetCalls.CallError("no subscription names")
            }
            try UnifiedAssetCalls.send([
                "Operation": "Unsubscribe", "Subscriber": subscriber, "Subscriptions": names, "UserInitiated": true,
            ], timeout: 60)
            return ["unsubscribed": names]

        case "subscribe":
            let subscriber = try string(input, "subscriber")
            guard let requests = input["subscriptions"] as? [[String: Any]], !requests.isEmpty else {
                throw UnifiedAssetCalls.CallError("no subscriptions")
            }
            var subscriptions: [AnyObject] = []
            var sentAliases: [String: [String: String]] = [:]
            var leftOut: [String: [String]] = [:]
            for request in requests {
                let name = try string(request, "name")
                let usages = request["assetSetUsages"] as? [String: [String: String]] ?? [:]
                let candidates = request["usageAliasCandidates"] as? [String: [String]] ?? [:]
                // Each alias gets the first value this macOS knows. One it knows
                // no value for is left out rather than failing the whole request,
                // the way 27.2's removed GenerativePlayground alias did (#385).
                var aliases: [String: String] = [:]
                for alias in candidates.keys.sorted() {
                    if let value = try UnifiedAssetCalls.firstKnownValue(forAlias: alias, candidates: candidates[alias] ?? []) {
                        aliases[alias] = value
                    } else {
                        leftOut[name, default: []].append(alias)
                    }
                }
                // A subscription with nothing left in it would ask for nothing.
                guard !aliases.isEmpty || !usages.isEmpty else {
                    throw UnifiedAssetCalls.CallError(
                        "this macOS knows none of the usage aliases for \(name): \(candidates.keys.sorted().joined(separator: ", "))")
                }
                sentAliases[name] = aliases
                subscriptions.append(try UnifiedAssetCalls.makeSubscription(name: name, assetSetUsages: usages, usageAliases: aliases))
            }
            try UnifiedAssetCalls.send([
                "Operation": "Subscribe", "Subscriber": subscriber, "Subscriptions": subscriptions, "UserInitiated": true,
            ], timeout: 60)
            return [
                "subscribed": requests.compactMap { $0["name"] as? String },
                "usageAliases": sentAliases,
                "leftOut": leftOut,
            ]

        default:
            throw UnifiedAssetCalls.CallError("unknown op \(op)")
        }
    }

    /// JSON can hold strings, numbers, bools, arrays and dictionaries; anything
    /// else a reply carries becomes its description rather than failing the reply.
    private static func jsonSafe(_ value: Any) -> Any {
        switch value {
        case let dictionary as [String: Any]:
            var out: [String: Any] = [:]
            for (key, inner) in dictionary { out[key] = jsonSafe(inner) }
            return out
        case let array as [Any]:
            return array.map(jsonSafe)
        case is String, is NSNumber, is NSNull:
            return value
        default:
            return String(describing: value)
        }
    }
}

```

### Core Architecture Module: `PurgeAssetWorker/UnifiedAssetCalls.swift`
```
import Foundation
import ObjectiveC

/// Apple's private UnifiedAssetFramework and its subscription service, reached
/// through the Objective-C runtime so nothing is linked at build time and every
/// class and selector is checked before use. Mapped by pared
/// (github.com/4evy/pared, MIT) and checked on macOS 27.0 by the spike in
/// `spikes/apple-intelligence-models`. Only the worker target compiles this.
enum UnifiedAssetCalls {
    struct CallError: Error, CustomStringConvertible {
        let description: String
        init(_ description: String) { self.description = description }
    }

    static let frameworkPath =
        "/System/Library/PrivateFrameworks/UnifiedAssetFramework.framework/UnifiedAssetFramework"

    static func load() throws {
        guard dlopen(frameworkPath, RTLD_NOW) != nil else {
            throw CallError("UnifiedAssetFramework is missing on this macOS")
        }
    }

    /// Sends a message that takes no argument or one object, checking first that
    /// the receiver answers it. Nil when it does not, or the reply is not an object.
    private static func message(_ target: AnyObject, _ name: String, _ argument: Any? = nil) -> AnyObject? {
        let selector = Selector((name))
        guard target.responds(to: selector) else { return nil }
        let result: Unmanaged<AnyObject>?
        if let argument {
            result = target.perform(selector, with: argument)
        } else {
            result = target.perform(selector)
        }
        return result?.takeUnretainedValue()
    }

    private static func configurationManager() throws -> AnyObject {
        guard let managerClass = NSClassFromString("UAFConfigurationManager"),
              let manager = message(managerClass as AnyObject, "defaultManager")
        else { throw CallError("UAFConfigurationManager +defaultManager is missing") }
        return manager
    }

    /// The MobileAsset type macOS maps an asset set to, or nil when the set is
    /// unknown to this macOS. Purge compares it with its catalog before sending
    /// anything, so a renamed set is left alone.
    static func assetType(forSet name: String) throws -> String? {
        try load()
        let manager = try configurationManager()
        guard manager.responds(to: Selector(("getAssetSet:"))) else {
            throw CallError("UAFConfigurationManager -getAssetSet: is missing")
        }
        guard let set = message(manager, "getAssetSet:", name) else { return nil }
        guard set.responds(to: Selector(("autoAssetType"))) else {
            throw CallError("the asset set has no autoAssetType")
        }
        return message(set, "autoAssetType") as? String
    }

    /// The first of `candidates` that macOS accepts for the usage alias, or nil
    /// when it accepts none of them. Each is tried as a subscription holding
    /// that alias alone, through the same `isValid:error:` check every
    /// subscription already passes, so this needs nothing more from the
    /// framework. A value a release moved to `UsageAliases/Deprecated` still
    /// passes. Nil is how an alias macOS removed shows up, as
    /// `VisualGeneration.GenerativePlayground` did in 27.2 (#385). A missing
    /// class or method still throws.
    static func firstKnownValue(forAlias alias: String, candidates: [String]) throws -> String? {
        for value in candidates {
            let subscription = try newSubscription(name: "purge.aliasCheck", assetSetUsages: [:], usageAliases: [alias: value])
            if try validationError(subscription) == nil { return value }
        }
        return nil
    }

    /// Sends one operation to the subscription service and waits for its reply.
    /// `config` carries "Operation" and its arguments. Throws on a missing
    /// interface, a transport error, a timeout, or an error reply.
    ///
    /// `AppleIntelligenceModelRoute` picks the service. When the subscription
    /// service refuses or drops the connection, as it does from macOS 27.3,
    /// the same request goes out once more through siriknowledged's service.
    static func send(_ config: [String: Any], timeout: TimeInterval) throws {
        try load()
        guard let interfaceClass = NSClassFromString("UAFXPCProxyServiceInterface"),
              let interface = message(interfaceClass as AnyObject, "defaultInterface") as? NSXPCInterface
        else { throw CallError("UAFXPCProxyServiceInterface +defaultInterface is missing") }
        let selector = Selector(("operationWithConfig:completion:"))
        // A proxy answers every selector, so the interface's protocol is what is checked.
        let described = protocol_getMethodDescription(interface.protocol, selector, true, true).name != nil
            || protocol_getMethodDescription(interface.protocol, selector, false, true).name != nil
        guard described else { throw CallError("the service interface no longer has operationWithConfig:completion:") }

        do {
            try AppleIntelligenceModelRoute.send(timeout: timeout) { service, timeout in
                try send(config, to: service, interface: interface, selector: selector, timeout: timeout)
            }
        } catch let failure as AppleIntelligenceModelRoute.SecondTryFailure {
            // A worker refusal has no domain or code, so the first try joins its text.
            if let second = failure.error as? CallError {
                throw CallError("\(second.description); \(failure.firstTry)")
            }
            throw failure.withFirstTry
        }
    }

    /// One try at one Mach service.
    private static func send(_ config: [String: Any], to service: String, interface: NSXPCInterface,
                             selector: Selector, timeout: TimeInterval) throws {
        let connection = NSXPCConnection(machServiceName: service, options: [])
        connection.remoteObjectInterface = interface
        connection.resume()

        let done = DispatchSemaphore(value: 0)
        let lock = NSLock()
        var finished = false
        var replyError: Error?
        let finish: (Error?) -> Void = { error in
            lock.lock()
            defer { lock.unlock() }
            guard !finished else { return }
            finished = true
            replyError = error
            done.signal()
        }
        let proxy = connection.remoteObjectProxyWithErrorHandler { error in finish(error) } as AnyObject
        let completion: @convention(block) (NSError?) -> Void = { error in finish(error) }
        // Blocks are objects; this hands the completion over as one.
        let completionObject = unsafeBitCast(completion, to: AnyObject.self)
        // The method is `oneway void`: the returned value means nothing and is left alone.
        _ = proxy.perform(selector, with: config as NSDictionary, with: completionObject)

        let waited = done.wait(timeout: .now() + timeout)
        connection.invalidate()
        guard waited == .success else {
            throw CallError("no reply from \(service) in \(Int(timeout)) seconds; the request may still have run")
        }
        if let replyError { throw replyError }
    }

    /// A `UAFAssetSetSubscription` for a Subscribe operation, validated by macOS.
    /// Built with its initializer's implementation directly, since it takes three
    /// arguments, and checked against the configuration manager before it is sent.
    static func makeSubscription(name: String, assetSetUsages: [String: [String: String]],
                                 usageAliases: [String: String]) throws -> AnyObject {
        let subscription = try newSubscription(name: name, assetSetUsages: assetSetUsages, usageAliases: usageAliases)
        if let rejection = try validationError(subscription) { throw rejection }
        return subscription
    }

    /// A `UAFAssetSetSubscription`, not yet validated.
    private static func newSubscription(name: String, assetSetUsages: [String: [String: String]],
                                        usageAliases: [String: String]) throws -> AnyObject {
        try load()
        guard let type = NSClassFromString("UAFAssetSetSubscription") else {
            throw CallError("UAFAssetSetSubscription is missing")
        }
        guard class_conformsToProtocol(type, NSSecureCoding.self) else {
            throw CallError("UAFAssetSetSubscription is not NSSecureCoding, so it cannot cross XPC")
        }
        let initSelector = Selector(("initWithName:assetSets:usageAliases:"))
        guard let initMethod = class_getInstanceMethod(type, initSelector) else {
            throw CallError("UAFAssetSetSubscription initializer is missing")
        }
        guard let allocated = message(type as AnyObject, "alloc") else {
            throw CallError("UAFAssetSetSubscription could not be allocated")
        }
        typealias Initialize = @convention(c) (AnyObject, Selector, NSString, NSDictionary, NSDictionary) -> Unmanaged<AnyObject>?
        let initialize = unsafeBitCast(method_getImplementation(initMethod), to: Initialize.self)
        // alloc gave +1, init consumes it and returns +1.
        guard let subscription = initialize(
            allocated, initSelector, name as NSString, assetSetUsages as NSDictionary, usageAliases as NSDictionary
        )?.takeRetainedValue() else {
            throw CallError("UAFAssetSetSubscription returned nil")
        }
        return subscription
    }

    /// Why macOS rejects `subscription`, or nil when it accepts it. Throws only
    /// when the validator itself is missing.
    private static func validationError(_ subscription: AnyObject) throws -> Error? {
        let validSelector = Selector(("isValid:error:"))
        guard let validMethod = class_getInstanceMethod(type(of: subscription), validSelector) else {
            throw CallError("UAFAssetSetSubscription validator is missing")
        }
        let manager = try configurationManager()
        typealias Validate = @convention(c) (AnyObject, Sel
```

### Core Architecture Module: `purge/Models/ScanQueue.swift`
```
import Foundation

/// One unit of work in the scan queue. App Caches and Dev Tools stay one step
/// because `scanAll` already runs them back to back and they share a generation
/// and cancellation; splitting them would mean two scan pipelines for no gain.
nonisolated enum ScanStep: String, CaseIterable, Sendable {
    case cachesAndDevTools
    case largeFiles
    case apps
    case leftovers
    /// The Everything else walk (#220). Measures only; it feeds no category and
    /// nothing it finds is offered for cleaning.
    case everythingElse
    /// The uninstaller's Command-line tools section (#225). Runs when the tab
    /// opens; it feeds no Overview category.
    case commandLineTools

    /// The Overview categories whose figures this step refreshes.
    var categories: [OverviewCategory] {
        switch self {
        case .cachesAndDevTools: return [.appCaches, .devTools]
        case .largeFiles: return [.largeFiles]
        case .apps: return [.apps]
        case .leftovers: return [.leftovers]
        case .everythingElse, .commandLineTools: return []
        }
    }

    /// Large Files, the uninstaller and orphan leftovers read places a limited
    /// scan must never touch, so they only run with Full Disk Access. The
    /// Everything else walk skips those places instead and says so on its rows.
    var needsFullDiskAccess: Bool {
        switch self {
        case .cachesAndDevTools, .everythingElse, .commandLineTools: return false
        case .largeFiles, .apps, .leftovers: return true
        }
    }

    /// The Everything else walk takes minutes on a big home folder, so it runs
    /// only when the row is opened: never at launch, and not from Scan Everything.
    var runsOnlyOnDemand: Bool {
        switch self {
        case .everythingElse, .commandLineTools: return true
        case .cachesAndDevTools, .largeFiles, .apps, .leftovers: return false
        }
    }
}

/// Which half of the App Caches and Dev Tools step is running, or neither.
nonisolated enum CacheScanStage: Equatable, Sendable {
    case idle
    case appCaches
    case devTools
}

/// The categories the Overview breaks the disk into, in the order each byte is
/// claimed: a file found by an earlier category is never counted again by a later one.
nonisolated enum OverviewCategory: String, CaseIterable, Sendable {
    case appCaches
    case devTools
    case largeFiles
    case apps
    case leftovers

    var step: ScanStep {
        switch self {
        case .appCaches, .devTools: return .cachesAndDevTools
        case .largeFiles: return .largeFiles
        case .apps: return .apps
        case .leftovers: return .leftovers
        }
    }
}

/// What is running and what is waiting. Scans run strictly one at a time: two
/// walks of the same disk slow each other down, and the cache scan already fans
/// out across the cooperative pool, so a second heavy scan beside it risks
/// starving that pool.
nonisolated struct ScanQueueState: Equatable, Sendable {
    private(set) var active: ScanStep?
    private(set) var pending: [ScanStep] = []

    var isRunning: Bool { active != nil || !pending.isEmpty }

    /// A category scan is running or waiting. The Everything else walk is left
    /// out: it feeds no category, so callers waiting on fresh results, and the
    /// Scan Everything button, look past it.
    var isRunningCategoryScan: Bool {
        (active != nil && active != .everythingElse) || pending.contains { $0 != .everythingElse }
    }

    func isQueued(_ step: ScanStep) -> Bool {
        pending.contains(step)
    }

    /// Adds steps to the back in the order given, skipping any already running or waiting.
    mutating func enqueue(_ steps: [ScanStep]) {
        for step in steps where step != active && !pending.contains(step) {
            pending.append(step)
        }
    }

    /// Moves steps to the front, keeping their relative order, so a tab the user
    /// opens runs next instead of waiting behind the rest of a launch scan. A step
    /// that is already running is left alone, unless `requeueingActive` asks for it
    /// to run again once it ends: a Scan button, or access that changed mid-scan.
    mutating func prioritize(_ steps: [ScanStep], requeueingActive: Bool = false) {
        let front = requeueingActive ? steps : steps.filter { $0 != active }
        pending.removeAll { front.contains($0) }
        var seen = Set<ScanStep>()
        pending.insert(contentsOf: front.filter { seen.insert($0).inserted }, at: 0)
    }

    /// Makes the next waiting step the active one and returns it.
    mutating func startNext() -> ScanStep? {
        guard !pending.isEmpty else {
            active = nil
            return nil
        }
        let next = pending.removeFirst()
        active = next
        return next
    }

    mutating func finishActive() {
        active = nil
    }

    /// Drops one waiting step. The running step is the caller's to stop.
    mutating func remove(_ step: ScanStep) {
        pending.removeAll { $0 == step }
    }

    /// Drops everything still waiting. The running step is the caller's to stop.
    mutating func clearPending() {
        pending.removeAll()
    }
}

/// Which steps run when the window opens: every one that has no results in this
/// session, in order.
///
/// A saved record is not a reason to skip a step. It only holds totals, so a skipped
/// step would look finished on the Overview and then scan anyway the moment its tab
/// opened. Scanning everything at launch means each tab is ready once its row is.
nonisolated enum LaunchScanPlan {
    static func steps(
        hasFullDiskAccess: Bool,
        loadedThisSession: Set<ScanStep>
    ) -> [ScanStep] {
        ScanStep.allCases.filter { step in
            !step.runsOnlyOnDemand
                && !loadedThisSession.contains(step)
                && (!step.needsFullDiskAccess || hasFullDiskAccess)
        }
    }
}

```

### Core Architecture Module: `purge/Services/PurgeStore+ScanQueue.swift`
```
import Combine
import Foundation

/// Runs scans one at a time. Every scan the Overview, a tab, Scan Everything, the
/// menu bar or Settings asks for goes through here, and a scheduled clean holds the
/// queue while it rescans, so two heavy walks never run side by side. Onboarding
/// calls `scanAll` itself, which replaces any cache scan in flight rather than
/// running beside it.
extension PurgeStore {
    /// Scan Everything: every category, whether or not it has recent results.
    /// A running or queued Everything else walk is stopped first: the queue
    /// runs one step at a time, the walk can take minutes and feeds no
    /// category, and the page offers to measure again.
    func scanEverything() {
        refreshPermission()
        stopEverythingElse()
        let steps = ScanStep.allCases.filter { !$0.runsOnlyOnDemand && (!$0.needsFullDiskAccess || hasFullDiskAccess) }
        scanQueueForcedSteps.formUnion(steps)
        scanQueue.enqueue(steps)
        startScanQueueIfIdle()
    }

    /// The window opened: scan what has no results yet, one step after another,
    /// in the order App Caches and Dev Tools, Large Files, apps, leftovers.
    func startLaunchScans() {
        refreshPermission()
        let steps = LaunchScanPlan.steps(
            hasFullDiskAccess: hasFullDiskAccess,
            loadedThisSession: Set(ScanStep.allCases.filter { hasSessionResults(for: $0) })
        )
        scanQueue.enqueue(steps)
        startScanQueueIfIdle()
    }

    /// Full Disk Access just landed. App Caches and Dev Tools already have results,
    /// but limited ones, so they rescan first; then the steps access unlocks queue
    /// as they would at launch. A limited scan still running stops rather than
    /// finishing results that are already out of date, and the rescan runs after it.
    func scanAfterAccessGranted() {
        interruptLimitedCacheScan()
        requestScan(.cachesAndDevTools)
        startLaunchScans()
    }

    /// A Scan button: rescan these next, ahead of anything waiting. A step that is
    /// running now runs again once it ends, since the click asked for a fresh scan.
    func requestScan(_ steps: ScanStep...) {
        requestScans(steps)
    }

    private func requestScans(_ steps: [ScanStep]) {
        let allowed = steps.filter { !$0.needsFullDiskAccess || hasFullDiskAccess }
        scanQueueForcedSteps.formUnion(allowed)
        scanQueue.prioritize(allowed, requeueingActive: true)
        startScanQueueIfIdle()
    }

    /// For callers outside the window (the menu bar, Settings) that need a scan and
    /// its results: asks the queue and returns once the step has run, was stopped,
    /// or was never allowed to run. `forced` rescans even when this session already
    /// has results; otherwise results already here are enough.
    func scanThroughQueue(_ step: ScanStep, forced: Bool) async {
        if forced {
            requestScans([step])
        } else {
            requestScanIfNeeded(step)
        }
        await waitUntilSettled(step)
    }

    /// Returns once `step` is neither running nor waiting in the queue.
    func waitUntilSettled(_ step: ScanStep) async {
        for await state in $scanQueue.values where state.active != step && !state.isQueued(step) {
            return
        }
    }

    /// Runs `work` with the queue idle and held: a running step finishes first, and
    /// nothing queued starts until `work` returns. For a scheduled clean, whose own
    /// rescan would otherwise walk the disk beside a queued scan or cut a queued
    /// full scan short.
    func withScanQueueHeld<T>(_ work: () async -> T) async -> T {
        // The Everything else walk can take minutes and feeds no category, so a
        // clean doesn't wait for it. The page offers to measure again.
        stopEverythingElse()
        while scanQueueTask != nil || isScanQueueHeld, !Task.isCancelled {
            try? await Task.sleep(for: .milliseconds(100))
        }
        let wasHeld = isScanQueueHeld
        isScanQueueHeld = true
        let result = await work()
        // A cancelled wait can reach here while another holder still runs; that
        // holder releases the queue, not this one.
        if !wasHeld {
            isScanQueueHeld = false
            startScanQueueIfIdle()
        }
        return result
    }

    /// A tab was opened: if it has nothing to show yet, scan it next.
    func requestScanIfNeeded(_ steps: ScanStep...) {
        refreshPermission()
        let needed = steps.filter { step in
            (!step.needsFullDiskAccess || hasFullDiskAccess)
                && !hasSessionResults(for: step)
                && scanQueue.active != step
        }
        guard !needed.isEmpty else { return }
        scanQueue.prioritize(needed)
        // A rescan someone asked for stays ahead of a tab that merely opened: after
        // a grant, the limited App Caches results must be redone before a long
        // Large Files or apps walk starts.
        scanQueue.prioritize(scanQueue.pending.filter { scanQueueForcedSteps.contains($0) })
        startScanQueueIfIdle()
    }

    /// Stop drops everything still waiting and stops the running step. A running App
    /// Caches and Dev Tools step is left to finish: it takes seconds, and the menu bar
    /// and sidebar both track that scan to its end.
    func stopScans() {
        scanQueue.clearPending()
        scanQueueForcedSteps.removeAll()
        guard let active = scanQueue.active, active != .cachesAndDevTools else { return }
        scanQueueStepTask?.cancel()
        scanQueueStepTask = nil
        scanQueueTask?.cancel()
        scanQueueTask = nil
        // The cancelled runner is still unwinding; a new ID stops it from touching
        // the queue state of a runner started after this.
        scanQueueRunID += 1
        if active == .apps {
            cancelRemovableTotals()
        }
        scanQueue.finishActive()
    }

    func isScanQueued(_ step: ScanStep) -> Bool {
        scanQueue.isQueued(step)
    }

    private func startScanQueueIfIdle() {
        guard scanQueueTask == nil, !isScanQueueHeld, !isUninstallingPurge, !scanQueue.pending.isEmpty else { return }
        scanQueueRunID += 1
        let runID = scanQueueRunID
        scanQueueTask = Task { @MainActor [weak self] in
            guard let self else { return }
            while !Task.isCancelled, let step = self.scanQueue.startNext() {
                let forced = self.scanQueueForcedSteps.remove(step) != nil
                if step == .cachesAndDevTools, self.cacheStepStartsNewScan(forced: forced) {
                    self.markCacheScanStarting()
                }
                let stepTask = Task { @MainActor [weak self] in
                    guard let self else { return }
                    await self.runScanStep(step, forced: forced)
                }
                self.scanQueueStepTask = stepTask
                if step == .cachesAndDevTools {
                    await Self.waitForStep(stepTask, patience: self.cacheStepPatience)
                } else {
                    await stepTask.value
                }
                guard self.scanQueueRunID == runID else { return }
                self.scanQueueStepTask = nil
                self.scanQueue.finishActive()
            }
            guard self.scanQueueRunID == runID else { return }
            self.scanQueueTask = nil
            // A request that arrived while the last step was finishing.
            self.startScanQueueIfIdle()
        }
    }

    /// Returns when the step finishes or its patience runs out, whichever comes first.
    static func waitForStep(_ task: Task<Void, Never>, patience: TimeInterval) async {
        await withCheckedContinuation { (continuation: CheckedContinuation<Void, Never>) in
            let gate = ResumeOnce(continuation)
            let timeout = Task { @MainActor in
                try? await Task.sleep(nanoseconds: UInt64(patience * 1_000_000_000))
                gate.resume()
            }
            Task { @MainActor in
                await task.value
                timeout.cancel()
                gate.resume()
            }
        }
    }

    /// Whether the App Caches and Dev Tools step starts a scan of its own. A full scan
    /// someone else started is waited on instead, unless it runs with less access
    /// than Purge has now: then its results would be out of date as they land.
    private func cacheStepStartsNewScan(forced: Bool) -> Bool {
        if isScanningAll, !cacheResultsNeedAccessRescan { return false }
        return forced || !hasSessionResults(for: .cachesAndDevTools)
    }

    private func runScanStep(_ step: ScanStep, forced: Bool) async {
        if step.needsFullDiskAccess, let fullAccessStep = scanSources.fullAccessStep {
            await fullAccessStep(step, forced)
            return
        }
        switch step {
        case .cachesAndDevTools:
            if cacheStepStartsNewScan(forced: forced) {
                await scanAll()
            } else if isScanningAll {
                await awaitInFlightFullScan()
            }
            await awaitProjectDiscovery()
        case .largeFiles:
            if forced {
                await scanLargeFiles()
            } else {
                await scanLargeFilesIfNeeded()
            }
        case .apps:
            if forced {
                await scanInstalledApps()
            } else {
                await scanInstalledAppsIfNeeded()
            }
            await awaitRemovableTotals()
        case .leftovers:
            if forced {
                await scanOrphanLeftovers()
            } else {
                await scanOrphanLeftoversIfNeeded()
            }
        case .everythingElse:
            // Only ever queued on demand, so it always measures afresh.
            await measureEverythingElse()
        case .commandLineTools:
            if forced {
                await scanCommandLineTools()

```

### Core Architecture Module: `purge/Utilities/AccessTimeUpdates.swift`
```
import Darwin

/// Reads that leave a file's access time alone (#373).
///
/// Large Files shows a file's access time as "Last used", so Purge's own reads
/// must not move it. On APFS a plain `read()` moves it only when it is older
/// than the modification time, which is a file nobody has read since it was
/// written. With updates off for the thread, it doesn't move at all.
nonisolated enum AccessTimeUpdates {
    /// Runs `body` with access-time updates off for this thread, then puts the
    /// thread's policy back.
    ///
    /// This covers `read()` only. A memory-mapped read still moves the access
    /// time, and so does a read in another process, such as Quick Look's: those
    /// go through `FileAccessLedger`. `body` must not suspend, because a task
    /// can resume on another thread and leave this one with updates off for
    /// whatever runs on it next.
    static func off<T>(_ body: () throws -> T) rethrows -> T {
        let previous = getiopolicy_np(IOPOL_TYPE_VFS_ATIME_UPDATES, IOPOL_SCOPE_THREAD)
        let changed = previous >= 0
            && setiopolicy_np(IOPOL_TYPE_VFS_ATIME_UPDATES, IOPOL_SCOPE_THREAD, IOPOL_ATIME_UPDATES_OFF) == 0
        defer {
            if changed {
                _ = setiopolicy_np(IOPOL_TYPE_VFS_ATIME_UPDATES, IOPOL_SCOPE_THREAD, previous)
            }
        }
        return try body()
    }
}

```

### Core Architecture Module: `purge/Utilities/AppSupportFolder.swift`
```
import Foundation

/// Purge's folder in Application Support, where its stores keep their files.
/// While the tests run it is the run's scratch folder: the tests run inside a
/// hosted copy of the app, and nothing they write may reach the user's own
/// files (#185).
nonisolated enum AppSupportFolder {
    static func url() -> URL {
        if TestHost.isActive() { return TestHost.supportDirectory() }
        return FileManager.default.urls(for: .applicationSupportDirectory, in: .userDomainMask)[0]
            .appendingPathComponent("io.getpurge.app", isDirectory: true)
    }
}

```

### Core Architecture Module: `purge/Utilities/ByteFormatter.swift`
```
import Foundation

/// Made once: `formatBytes` runs per row per render. Foundation's formatters are
/// safe to share across threads once configured.
nonisolated(unsafe) private let byteCountFormatter: ByteCountFormatter = {
    let formatter = ByteCountFormatter()
    formatter.allowedUnits = [.useBytes, .useKB, .useMB, .useGB, .useTB]
    formatter.countStyle = .file
    formatter.includesUnit = true
    return formatter
}()

nonisolated func formatBytes(_ bytes: Int64) -> String {
    guard bytes > 0 else { return String(localized: "0 bytes") }
    return byteCountFormatter.string(fromByteCount: bytes)
}

/// Writes a figure with zero or one fraction digit and no grouping, in the locale's own
/// digits and decimal separator. A `NumberFormatter`, not a `FormatStyle`: only the
/// formatter follows a separator the user picked in System Settings, the way
/// `formatBytes` does (#460).
nonisolated private func makeOneDecimalFormatter(_ locale: Locale) -> NumberFormatter {
    let formatter = NumberFormatter()
    formatter.locale = locale
    formatter.numberStyle = .decimal
    formatter.minimumFractionDigits = 0
    formatter.maximumFractionDigits = 1
    formatter.usesGroupingSeparator = false
    return formatter
}

/// Made once, like `byteCountFormatter`: storage figures run per row per render.
nonisolated(unsafe) private let oneDecimalFormatter = makeOneDecimalFormatter(.autoupdatingCurrent)

/// Formats volume figures for the storage sidebar — one decimal at most (e.g. "313.4 GB").
func formatStorageBytes(_ bytes: Int64) -> String {
    formatOneDecimal(bytes, roundingDown: false)
}

/// Formats a ceiling, rounding **down** so the figure can never overstate.
///
/// `formatBytes` rounds to nearest, which would turn 1.29 GB into "1.3 GB" and quietly
/// promise more than exists. An "up to" figure has to under-promise by construction: the
/// measured outcome must always be able to meet or beat it.
nonisolated func formatBytesRoundedDown(_ bytes: Int64) -> String {
    formatOneDecimal(bytes, roundingDown: true)
}

/// Decimal units with one decimal at most, rounded to nearest or truncated.
/// `locale` is injected so the tests can check other regions and digit settings
/// without touching the process-wide locale; `nil` means the user's own.
nonisolated func formatOneDecimal(
    _ bytes: Int64,
    roundingDown: Bool,
    locale: Locale? = nil
) -> String {
    guard bytes > 0 else { return String(localized: "0 bytes") }

    // Units come from the string tables, so a Mac set to Russian reads "217,5 ГБ"
    // and not "217.5 GB", the way `formatBytes` already writes its own figures.
    let units: [(threshold: Int64, suffix: String)] = [
        (1_000_000_000_000, String(localized: "TB")),
        (1_000_000_000, String(localized: "GB")),
        (1_000_000, String(localized: "MB")),
        (1_000, String(localized: "KB"))
    ]

    for unit in units where bytes >= unit.threshold {
        // The rounding is done here in whole tenths, so the formatter below never
        // rounds again and a ceiling stays rounded down.
        let tenths = (bytes * 10 + (roundingDown ? 0 : unit.threshold / 2)) / unit.threshold
        let value = NSDecimalNumber(mantissa: UInt64(tenths), exponent: -1, isNegative: false)
        // The locale writes the digits and the separator, so an Arabic or Persian Mac
        // gets its own digits here, the same as `formatBytes` and the counts (#460).
        let formatter = locale.map(makeOneDecimalFormatter) ?? oneDecimalFormatter
        let figure = formatter.string(from: value) ?? "\(value)"
        return "\(figure) \(unit.suffix)"
    }

    return String(localized: "\(bytes) bytes")
}

```

### Core Architecture Module: `purge/Utilities/CacheHeadline.swift`
```
import Foundation

/// The on-screen title for a cache row Purge could not match to a bundled
/// explanation.
///
/// Those rows get a title built in English from the app's name, like "Slack Cache"
/// or "Arc Old Version 120.0". The same text is stored and matched on (exclusions,
/// row icons), so the model keeps it in English and only the generic words are
/// translated here, at display time. The app name stays as macOS shows it: brand
/// names are not translated.
///
/// The title alone is ambiguous: "Visual Studio Code Cache" is the plain cache of an
/// app called "Visual Studio Code", while "Slack Code Cache" is Slack's `Code Cache`
/// folder. So the caller also passes the cache folder's own name, and only a folder
/// literally named `Code Cache` reads as a code cache.
nonisolated enum CacheHeadline {
    enum Pattern: Equatable {
        case cache(app: String)
        case codeCache(app: String)
        case serviceWorkerCache(app: String)
        case serviceWorkerScriptCache(app: String)
        case oldVersion(app: String, version: String)
    }

    /// `appFolder` is the Application Support folder the row came from, when it has
    /// one. Its cache folders share one row titled "<appFolder> Cache", so that title
    /// is always a plain cache, whichever folder is largest: "T3 Code Cache" is not
    /// T3's code cache.
    static func pattern(of headline: String, cacheFolder: String, appFolder: String? = nil) -> Pattern? {
        if let appFolder, !appFolder.isEmpty, headline == "\(appFolder) Cache" {
            return .cache(app: appFolder)
        }
        if let range = headline.range(of: " Old Version ", options: .backwards),
           range.lowerBound > headline.startIndex,
           range.upperBound < headline.endIndex {
            return .oldVersion(
                app: String(headline[..<range.lowerBound]),
                version: String(headline[range.upperBound...])
            )
        }
        // Longest suffix first, so "X Service Worker Cache" never reads as a plain cache.
        if let app = app(in: headline, before: " Service Worker Script Cache") {
            return .serviceWorkerScriptCache(app: app)
        }
        if let app = app(in: headline, before: " Service Worker Cache") {
            return .serviceWorkerCache(app: app)
        }
        if cacheFolder == "Code Cache", let app = app(in: headline, before: " Code Cache") {
            return .codeCache(app: app)
        }
        if let app = app(in: headline, before: " Cache") {
            return .cache(app: app)
        }
        return nil
    }

    private static func app(in headline: String, before suffix: String) -> String? {
        guard headline.hasSuffix(suffix), headline.count > suffix.count else { return nil }
        return String(headline.dropLast(suffix.count))
    }

    /// `cacheFolder` is the last path component of the row's cache folder.
    static func localized(_ headline: String, cacheFolder: String, appFolder: String? = nil) -> String {
        switch pattern(of: headline, cacheFolder: cacheFolder, appFolder: appFolder) {
        case .cache(let app): return String(localized: "\(app) Cache")
        case .codeCache(let app): return String(localized: "\(app) Code Cache")
        case .serviceWorkerCache(let app): return String(localized: "\(app) Service Worker Cache")
        case .serviceWorkerScriptCache(let app): return String(localized: "\(app) Service Worker Script Cache")
        case .oldVersion(let app, let version): return String(localized: "\(app) Old Version \(version)")
        case nil: return headline
        }
    }

    /// The app folder directly under `Library/Application Support` in `path`, if any.
    static func applicationSupportAppFolder(of path: String) -> String? {
        let parts = path.split(separator: "/").map(String.init)
        guard let index = parts.indices.dropLast().first(where: {
            parts[$0] == "Library" && parts[$0 + 1] == "Application Support"
        }), index + 2 < parts.count else { return nil }
        return parts[index + 2]
    }
}

```

### Core Architecture Module: `purge/Utilities/ConcurrentMap.swift`
```
import Foundation

/// Runs a blocking read for each item on several threads at once and returns
/// the results in the items' order. For independent reads only, such as code
/// signatures or folder listings: `transform` must not depend on another
/// item's result.
///
/// Blocks the calling thread until every item is done, so call it off the main
/// actor. At most `width` items run at once, never more than there are cores;
/// a walk of the disk passes a small width so a scan leaves the rest of the Mac
/// room to work.
nonisolated enum ConcurrentMap {
    /// `outer` runs each lane on a thread of its own instead of through
    /// `concurrentPerform`, for a map whose items run maps of their own: GCD
    /// runs a `concurrentPerform` nested inside another with little or no
    /// parallelism. Plain maps keep `concurrentPerform`, which shares the cores
    /// out between maps that run at the same time.
    static func values<T, R>(
        _ items: [T],
        width: Int = ProcessInfo.processInfo.activeProcessorCount,
        outer: Bool = false,
        _ transform: (T) -> R
    ) -> [R] {
        let lanes = min(max(1, width), items.count)
        guard lanes > 1 else { return items.map(transform) }
        var results = [R?](repeating: nil, count: items.count)
        var next = 0
        let lock = NSLock()
        // Each lane takes the next item when it is free, so one slow item holds
        // up only its own lane.
        let lane: (Int) -> Void = { _ in
            while true {
                lock.lock()
                let index = next
                next += 1
                lock.unlock()
                guard index < items.count else { return }
                let value = transform(items[index])
                lock.lock()
                results[index] = value
                lock.unlock()
            }
        }
        if outer {
            runLanes(lanes, lane)
        } else {
            DispatchQueue.concurrentPerform(iterations: lanes, execute: lane)
        }
        return results.map { $0! }
    }

    /// Runs `body` for lanes `0..<count` side by side and returns when all are
    /// done. Lane 0 runs on the calling thread, the rest on queues of their
    /// own, so a `concurrentPerform` inside a lane is not nested in another.
    fileprivate static func runLanes(_ count: Int, _ body: (Int) -> Void) {
        guard count > 1 else {
            body(0)
            return
        }
        withoutActuallyEscaping(body) { body in
            // The queued blocks hold the closure unretained: a block can outlive
            // its `leave()` for a moment, and a retained copy then would still be
            // alive when this returns, which `withoutActuallyEscaping` traps on.
            // The one retain is dropped after every lane is done.
            let lanes = Unmanaged.passRetained(LaneBody(body))
            let group = DispatchGroup()
            // At the priority of the calling thread, as `concurrentPerform` ran.
            let qos = DispatchQoS(qosClass: DispatchQoS.QoSClass(rawValue: qos_class_self()) ?? .default, relativePriority: 0)
            for lane in 1..<count {
                group.enter()
                DispatchQueue(label: "purge.concurrent-map", qos: qos).async {
                    lanes.takeUnretainedValue().run(lane)
                    group.leave()
                }
            }
            body(0)
            group.wait()
            lanes.release()
        }
    }
}

private nonisolated final class LaneBody {
    let run: (Int) -> Void

    init(_ run: @escaping (Int) -> Void) {
        self.run = run
    }
}

extension ConcurrentMap {
    /// Runs two independent blocking reads side by side and returns both,
    /// each free to run maps of its own. Blocks the calling thread until both
    /// are done.
    static func both<A, B>(_ first: () -> A, _ second: () -> B) -> (A, B) {
        var a: A?
        var b: B?
        let lock = NSLock()
        runLanes(2) { index in
            if index == 0 {
                let value = first()
                lock.lock()
                a = value
                lock.unlock()
            } else {
                let value = second()
                lock.lock()
                b = value
                lock.unlock()
            }
        }
        lock.lock()
        defer { lock.unlock() }
        return (a!, b!)
    }
}

/// One step of a folder that `ConcurrentMap.tree` reads: something found, or
/// a subfolder to read next.
nonisolated enum TreeStep<Value, Child> {
    case value(Value)
    case child(Child)
}

extension ConcurrentMap {
    /// Reads a tree on several threads at once: `read` lists one folder and
    /// returns its steps in listing order. A thread takes the next folder as
    /// soon as it is free, so no folder waits for the others at its depth.
    /// Returns every value in the order one depth-first walk meets them, and
    /// hands them to `onValues` in that order as soon as every folder before
    /// them is read, so a caller can show them while the walk goes on.
    /// `onValues` runs on a reading thread with the walk's lock held, so it
    /// must be quick. Blocks the calling thread; once `isCancelled` turns true
    /// it stops and returns the values handed out so far.
    ///
    /// Kept out of line, and `roots` is read once and copied into a buffer of
    /// its own. In 1.16.0 the walk was inlined into Large Files' async scan,
    /// and the optimized build let `items` take over `roots`' buffer without a
    /// copy: growing `items` freed the buffer `roots` still pointed at. A root
    /// folder with one visible entry then made the walk read a root that did
    /// not exist, and Purge crashed a few seconds after every launch.
    @inline(never)
    static func tree<Item, Value>(
        _ roots: [Item],
        width: Int,
        isCancelled: () -> Bool,
        onValues: (([Value]) -> Void)? = nil,
        read: (Item) -> [TreeStep<Value, Item>]
    ) -> [Value] {
        let rootCount = roots.count
        // Each node's steps, with children replaced by their node's index; nil
        // until the node is read.
        var nodes: [[TreeStep<Value, Int>]?] = Array(repeating: nil, count: rootCount)
        var items: [Item] = []
        items.reserveCapacity(rootCount)
        items.append(contentsOf: roots)
        var queue = Array((0..<rootCount).reversed())
        var busy = 0
        let condition = NSCondition()

        // Where a depth-first walk over the nodes read so far has got to. It
        // stops at the first node not read yet, so values come out in walk
        // order however the reads finish.
        var values: [Value] = []
        var path: [(node: Int, step: Int)] = []
        var nextRoot = 0
        func advance() -> [Value] {
            var ready: [Value] = []
            while true {
                if path.isEmpty {
                    guard nextRoot < rootCount else { break }
                    path.append((nextRoot, 0))
                    nextRoot += 1
                }
                let (node, step) = path[path.count - 1]
                guard let steps = nodes[node] else { break }
                guard step < steps.count else {
                    path.removeLast()
                    continue
                }
                path[path.count - 1].step += 1
                switch steps[step] {
                case .value(let value): ready.append(value)
                case .child(let child): path.append((child, 0))
                }
            }
            return ready
        }

        DispatchQueue.concurrentPerform(iterations: max(1, width)) { _ in
            while true {
                condition.lock()
                while queue.isEmpty, busy > 0 { condition.wait() }
                guard !isCancelled(), let index = queue.popLast() else {
                    condition.broadcast()
                    condition.unlock()
                    return
                }
                let item = items[index]
                busy += 1
                condition.unlock()

                let steps = read(item)

                condition.lock()
                var resolved: [TreeStep<Value, Int>] = []
                resolved.reserveCapacity(steps.count)
                var added: [Int] = []
                for step in steps {
                    switch step {
                    case .value(let value):
                        resolved.append(.value(value))
                    case .child(let child):
                        let childIndex = items.count
                        items.append(child)
                        nodes.append(nil)
                        resolved.append(.child(childIndex))
                        added.append(childIndex)
                    }
                }
                nodes[index] = resolved
                // Reversed, so the first subfolder is read next.
                queue.append(contentsOf: added.reversed())
                busy -= 1
                // Handed out with the lock held, so batches never overtake
                // one another.
                let ready = advance()
                values += ready
                if !ready.isEmpty { onValues?(ready) }
                if !added.isEmpty || busy == 0 { condition.broadcast() }
                condition.unlock()
            }
        }
        return values
    }
}

/// A stop signal that work on `ConcurrentMap`'s threads can read. There
/// `Task.isCancelled` is always false, since those threads run no task, so the
/// caller raises this from `withTaskCancellationHandler`'s `onCancel` instead.
nonisolated final class CancellationFlag: @unchecked Sendable {
    private let lock = NSLock()
    private var raised = false

    var isRaised: Bool {
        lock.lock()
        defer { lock.unlock() }
        return raised
    }

    func raise() {
        lock.lock()
        raised = true
        lock.unlock()
    }
}

```

### Core Architecture Module: `purge/Utilities/ContainerAccessGate.swift`
```
import Foundation

/// Lets one thread at a time look up a path inside other apps' containers.
///
/// Opening a folder in `~/Library/Containers` or `~/Library/Group Containers`
/// makes macOS check, inside the `open` call, that Purge may read it. When two
/// threads of Purge did that at once, one of them sometimes waited 5 to 6 s
/// (measured 2026-11-12: about one cache scan in eight). One at a time it never
/// did, which is how scans met these folders when every folder was sized by a
/// `du` process of its own. Reads that run side by side take this gate for
/// each such lookup; everything outside the containers stays parallel.
nonisolated enum ContainerAccessGate {
    private static let lock = NSLock()

    private static let containerRoots: [String] = {
        let library = FileManager.default.homeDirectoryForCurrentUser
            .appendingPathComponent("Library", isDirectory: true).standardizedFileURL.path
        return ["\(library)/Containers/", "\(library)/Group Containers/"]
    }()

    /// Whether `path` is inside another app's container, spelled as walks
    /// spell it (no trailing slash needed).
    static func isInsideContainers(_ path: String) -> Bool {
        containerRoots.contains { path.hasPrefix($0) }
    }

    /// Runs `body` holding the gate when `path` is inside the containers.
    static func access<T>(_ path: String, _ body: () -> T) -> T {
        guard isInsideContainers(path) else { return body() }
        lock.lock()
        defer { lock.unlock() }
        return body()
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #506** (2026-12-01): **Apple Intelligence rows in Cleaning history are misaligned**
  *Symptoms*: In the Cleaning history sheet, the row for an Apple Intelligence removal looks out of line. The right side reads "18.81 GB" with "5 model sets released, Apple counted 18.73 GB" under it. The detail text is long, so it wraps onto a second line, and the wrapped text doesn't line up with the size above it. The date on the left then sits beside a two-line block, which makes the whole row look off.  ## Where  `purge/Views/CleanupHistorySummaryRow.swift`. The right column is a `VStack(alignment: .trailing)`, but the detail `Text` has no `.multilineTextAlignment(.trailing)`, so its wrapped lines align left inside their frame. The detail for these entries (`detailText`, `.appleIntelligenceModels` case) is much longer than for a normal clean.  ## Expected  The row reads as cleanly as a normal clean row. Options to weigh:  - Shorten the detail so it fits one line, for example "5 model sets, Apple counted 18.73 GB", and move the rest to the detail view. - Or let the detail wrap but align it to the trailing edge and cap it at two lines. - Or put the detail under the title on the left, where there is more room.  Check every entry kind in the sheet: manual clean, automatic clean, a clean with items deleted permanently, Apple Intelligence models (measured and "Not measured"), and Kept only in iCloud. Check it in zh-Hans too, where the text length changes.  ## Screenshot  ![history-apple-intelligence-row-dark](https://github.com/jithin-sabu/purge-screenshots/blob/1131393ffe5d342bd750f254d3c4

- **Issue #505** (2026-12-01): **Uneven spacing in the "done in 2 seconds" line**
  *Symptoms*: The "done in 2 seconds" line on the completion screen has uneven spacing. The gap between "in" and "2" is almost gone, so it reads "done in2 seconds", while the gap between the bolt and "done" is wide.  ## Cause (likely)  `CompletionTimeTagline` in `purge/Views/AppChrome.swift` builds the line from two `Text` views in an `HStack(spacing: 0)`: `"done in "` and the time. The word gap depends on the trailing space at the end of the first `Text`, which doesn't survive as a full space here. The time is also a different font from the words (see the SF Rounded issue), which changes the spacing around the digit. The bolt or clock sits in an outer `HStack(spacing: 5)`, so its gap is set apart from the text gaps.  There is a translation problem in the same code. "done in " and the time are separate strings, so a language that puts the time first can't reorder them. zh-Hans has "耗时 " plus the time, which happens to work.  ## Expected  - Even spacing: one normal word space between "in" and the time, and an icon gap that looks matched to it. - One localized string with the time as an argument, for example `String(localized: "done in \(time)")`, with the time styled inside it (AttributedString or `Text` interpolation) so it can still be semibold and SF Rounded. - Check the short forms too: "0.4 seconds", "1 second", and "2m 5s".  ## Screenshot  ![done-in-line-dark](https://github.com/jithin-sabu/purge-screenshots/blob/5a2c433668b3c1c5f56651bb1dd3c5d92b1a1cfa/505/done-in-line-dark.webp?raw=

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

### Incident Patch 1: `46ee0177` (2026-12-02)
**Commit Message**: fix: delete Time Machine snapshots one at a time on the startup disk (#519) (#520)

* fix: delete Time Machine snapshots one at a time on the startup disk (#519)

Remove deleted each snapshot with tmutil deletelocalsnapshots <date>. The
manual says that form deletes the date on all mounted disks, so a snapshot on
another disk in the backup could go without ever being listed, including that
disk's newest one.

Purge now lists the startup disk's Data volume with diskutil apfs
listSnapshots -plist and deletes with diskutil apfs deleteSnapshot -uuid: one
snapshot, by APFS's own identifier, on one volume. It needs no password and no
Full Disk Access, measured on macOS 27.0. diskutil deletes any snapshot it is
given, so only a name of the form com.apple.TimeMachine.<date>, ending in
nothing, .local or .backup, is read in, and the name and identifier are
checked again before each call.

What Remove keeps is wider. The newest snapshot is now the last one APFS made,
by transaction number, not the latest date in a name, so a clock that went
back no longer picks the wrong one. Every .backup snapshot is kept, since Time
Machine keeps one for each backup disk. A snapshot that is mounted, or tha

**File**: `CLAUDE.md` (modified, +1/-1)
```diff
@@ -60,7 +60,7 @@ Cloud sessions run on Linux, so they can build no Swift code. Run the three Linu
   - Package-manager tools (#225) are the fourth exception. Purge deletes no files there either. It runs the manager's own uninstall (`brew uninstall --formula`, `npm uninstall -g`, `pipx uninstall`, `uv tool uninstall`, `cargo uninstall`) for each tool the user ticked and confirmed, one at a time, with an absolute program path, argv and no shell, through `PackageManagerUninstaller`. It never adds a flag that skips the manager's dependency checks. Names come from folders on disk, so `PackageManager.isValidPackageName` checks them first. Nothing a manager owns is ever a `FileDeleter` candidate.
   - Homebrew cask apps (#254) are the fifth exception, and use the fourth's runner. `HomebrewCaskCatalog` reads the Caskroom link `Caskroom/<token>/<version>/<App>.app -> /Applications/<App>.app` and nothing else; an app is a cask's only when that link points at its bundle and the cask links no other app, re-read at delete time. A cask that installs several apps is never offered, because `brew uninstall --cask` removes them all. Homebrew's uninstall also runs the cask's own `uninstall` stanza (quit, launchctl, pkgutil, delete, scripts), all of it permanent, and the sheet says so. The review sheet offers two buttons when a cask app's bundle is ticked, Remove with Homebrew and Move All to Trash, and its permanent note says Homebrew deletes the app permanently. Return confirms neither. Purge runs `brew uninstall --cask <token>` through `PackageManagerUninstaller`, never `--force` or `--zap`, then `brew cleanup --scrub <token>` to drop the cask's cached download (a plain `brew cleanup` keeps it), and its own leftover review still moves the rest to the Trash. If Homebrew refuses, the app takes the ordinary Trash route and the completion screen shows Homebrew's message. Clean Safe Items and scheduled cleans never reach this.
   - Keep Only in iCloud (#106), Finder's Remove Download, is the sixth exception. Purge deletes no files there either. `FileManager.evictUbiquitousItem(at:)` drops the copy on this Mac, and the file stays in iCloud and at its path, so opening it downloads it again. `ICloudDownloadPolicy` is the gate, and `ICloudDownloadRemover` runs it again from disk right before each eviction. The file must sit under a folder Large Files walks, be a regular file with one name (not a link, not hard-linked), be in iCloud, be uploaded, have no sync conflict, be downloaded and current, carry the APFS purgeable flag (`EF_IS_PURGEABLE`, which a Keep Downloaded file lacks), be unchanged for five minutes, and not be open in any process (`OpenFileCheck`; when `lsof` can't be read nothing is evicted). Only `PurgeStore.confirmRemoveDownloads` calls the remover, after the user picks the rows and confirms. Clean Safe Items and scheduled cleans never do. Files in iCloud Drive's own folder (`~/Library/Mobile Documents/com~apple~CloudDocs`) are offered for Keep Only in iCloud only, never for the Trash, because trashing them removes them from every device. `PurgeTests/ICloudDownloadTests.swift` checks each gate.
-  - Time Machine local snapshots (#105) are the seventh exception. Purge deletes no files there either. `LocalSnapshotReader` lists the startup disk's snapshots with `tmutil listlocalsnapshots /` and keeps only `com.apple.TimeMachine.*` names, so the `com.apple.os.update-*` ones are never counted or removed. It deletes each by its date stamp with `tmutil deletelocalsnapshots <stamp>`, never the volume-wide form and never `thinlocalsnapshots`. It never deletes the newest snapshot or the newest one from a backup (`LocalSnapshots.keptStamps`), and `LocalSnapshotStore.remove` reads the list again right before it deletes, so a snapshot that became one of those while the dialog was open is spared. Only the Overview row's confirmation calls it. Clean Safe Items and scheduled cleans never do. `PurgeTests/LocalSnapshotReaderTests.swift` checks the name filter and the kept snapshots, and `PurgeTests/LocalSnapshotStoreTests.swift` checks what Remove deletes and spares.
+  - Time Machine local snapshots (#105) are the seventh exception. Purge deletes no files there either. `LocalSnapshotReader` lists the startup disk's Data volume with `diskutil apfs listSnapshots -plist` and keeps only names of the form `com.apple.TimeMachine.<date>` with nothing, `.local` or `.backup` after the date, so the `com.apple.os.update-*` ones and other tools' snapshots are never counted or removed. It deletes each one by its APFS UUID with `diskutil apfs deleteSnapshot /System/Volumes/Data -uuid <UUID> -wait`: one snapshot on one volume. It never runs `tmutil deletelocalsnapshots` or `thinlocalsnapshots`. The date form of the first deletes that date on every mounted disk, and its volume form deletes every snapshot. `diskutil` deletes any snapshot it is given, so `LocalSnapshotReader.delete` takes the fresh reading, deletes only `reading.targets(of:)`, and `isD
```

**File**: `PurgeTests/LocalSnapshotReaderTests.swift` (modified, +533/-87)
```diff
@@ -4,139 +4,581 @@ import Testing
 
 @Suite("Only Time Machine snapshots are counted")
 struct LocalSnapshotReaderTests {
-    /// `tmutil listlocalsnapshots /` on a Mac with no Time Machine snapshots: only the
-    /// update snapshots macOS manages.
-    private let updateSnapshotsOnly = """
-        Snapshots for volume group containing disk /:
-        com.apple.os.update-5203530F8BB20B9DABC5CE76A0FFE87CCC885EE69B8A5488C24B458A7555E3AB
-        com.apple.os.update-812A4CBD06167AC3F7093454298849D8371BD030C10902FF624EB9871B6117416A494C9C37F4F7351377AE3D81F3EA01
-        com.apple.os.update-MSUPrepareUpdate
+    /// `diskutil apfs listSnapshots -plist /System/Volumes/Data` on macOS 27.0 after
+    /// `tmutil localsnapshot`, twice.
+    private let twoOnTheDataVolume = Data("""
+        <?xml version="1.0" encoding="UTF-8"?>
+        <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
+        <plist version="1.0">
+        <dict>
+        	<key>Snapshots</key>
+        	<array>
+        		<dict>
+        			<key>LimitingContainerShrink</key>
+        			<true/>
+        			<key>Purgeable</key>
+        			<true/>
+        			<key>RevertTo</key>
+        			<false/>
+        			<key>RootTo</key>
+        			<false/>
+        			<key>SnapshotName</key>
+        			<string>com.apple.TimeMachine.2026-12-02-150353.local</string>
+        			<key>SnapshotUUID</key>
+        			<string>AC422A9D-14DA-4F58-88E6-7B6AF2AB16E0</string>
+        			<key>SnapshotXID</key>
+        			<integer>15380263</integer>
+        		</dict>
+        		<dict>
+        			<key>LimitingContainerShrink</key>
+        			<false/>
+        			<key>Purgeable</key>
+        			<true/>
+        			<key>RevertTo</key>
+        			<false/>
+        			<key>RootTo</key>
+        			<false/>
+        			<key>SnapshotName</key>
+        			<string>com.apple.TimeMachine.2026-12-02-150405.local</string>
+        			<key>SnapshotUUID</key>
+        			<string>187783DC-32B6-4A82-953E-608D081815D3</string>
+        			<key>SnapshotXID</key>
+        			<integer>15380286</integer>
+        		</dict>
+        	</array>
+        </dict>
+        </plist>
+        """.utf8)
 
-        """
+    /// The same command on a volume with no snapshots.
+    private let none = Data("""
+        <?xml version="1.0" encoding="UTF-8"?>
+        <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
+        <plist version="1.0">
+        <dict>
+        	<key>Snapshots</key>
+        	<array/>
+        </dict>
+        </plist>
+        """.utf8)
 
-    /// The same Mac after `tmutil localsnapshot`, twice.
-    private let mixed = """
-        Snapshots for volume group containing disk /:
-        com.apple.TimeMachine.2026-10-06-112200.local
-        com.apple.TimeMachine.2026-10-01-090503.local
-        com.apple.os.update-5203530F8BB20B9DABC5CE76A0FFE87CCC885EE69B8A5488C24B458A7555E3AB
-        com.apple.os.update-MSUPrepareUpdate
+    private func parse(_ entries: [SnapshotFixtures.Entry], mounted: [String] = []) -> LocalSnapshots? {
+        LocalSnapshotReader.parse(plist: SnapshotFixtures.plist(entries), mountSources: mounted, timeZone: .gmt)
+    }
+
+    private func entry(_ ending: String, order: Int) -> SnapshotFixtures.Entry {
+        SnapshotFixtures.entry(ending, order: order)
+    }
+
+    @Test func readsWhatDiskutilReports() throws {
+        let snapshots = try #require(LocalSnapshotReader.parse(plist: twoOnTheDataVolume, mountSources: [], timeZone: .gmt))
+        #expect(snapshots.all.map(\.name) == [
+            "com.apple.TimeMachine.2026-12-02-150353.local",
+            "com.apple.TimeMachine.2026-12-02-150405.local"
+        ])
+        #expect(snapshots.all.map(\.uuid) == [
+            "AC422A9D-14DA-4F58-88E6-7B6AF2AB16E0",
+            "187783DC-32B6-4A82-953E-608D081815D3"
+        ])
+        #expect(snapshots.all.map(\.xid) == [15_380_263, 15_380_286])
+        #expect(snapshots.all.allSatisfy { $0.isPurgeable && !$0.isMounted })
+        #expect(snapshots.oldest == date(2026, 12, 2, 15, 3, 53))
+        #expect(snapshots.newest == date(2026, 12, 2, 15, 4, 5))
+    }
 
-        """
+    @Test func noSnapshotsIsAReadingOfNone() throws {
+        let snapshots = try #require(LocalSnapshotReader.parse(plist: none, mountSources: []))
+        #expect(snapshots.count == 0)
+        #expect(snapshots.oldest == nil)
+    }
 
-    @Test func updateSnapshotsAreNotCounted() {
-        #expect(LocalSnapshotReader.parse(updateSnapshotsOnly).count == 0)
+    /// What `diskutil` prints for a volume that isn't APFS, with exit status 0. It is
+    /// not a reading of no snapshots.
+    @Test func outputThatIsNotTheListIsNoReading() {
+        #expect(LocalSnapshotReader.parse(plist: Data("disk6s1 is not an APFS Volume\n".utf8), mountSources: []) == nil)
+        #expect(LocalSnapshotReader.parse(plist: Data(), mountSources: []) == nil)
+        le
```

**File**: `PurgeTests/LocalSnapshotStoreTests.swift` (modified, +328/-82)
```diff
@@ -7,43 +7,73 @@ import Testing
 @MainActor
 @Suite("Local snapshot removal")
 struct LocalSnapshotStoreTests {
-    private static let oldest = "com.apple.TimeMachine.2026-11-01-080000.local"
-    private static let older = "com.apple.TimeMachine.2026-11-01-090000.local"
-    private static let fromBackup = "com.apple.TimeMachine.2026-11-01-100000.backup"
-    private static let newest = "com.apple.TimeMachine.2026-11-01-110000.local"
+    private static let oldest = "2026-11-01-080000.local"
+    private static let older = "2026-11-01-090000.local"
+    private static let fromBackup = "2026-11-01-100000.backup"
+    private static let newest = "2026-11-01-110000.local"
 
-    /// A Mac's snapshots as `tmutil` would list and delete them.
-    private final class FakeTimeMachine: @unchecked Sendable {
+    /// A Mac's snapshots as `diskutil` would list and delete them.
+    private final class FakeMac: @unchecked Sendable {
         private let lock = NSLock()
-        private var names: [String]
+        private var entries: [SnapshotFixtures.Entry]
+        private var mounted: Set<String> = []
         private var readable = true
+        private var backingUp: Bool? = false
         private var stuck: Set<String> = []
-        private var deleted: [[String]] = []
+        private var deleted: [String] = []
+        private var afterEachDelete: (@Sendable (Int) -> Void)?
         private var available: [Int64]
 
-        init(_ names: [String], available: [Int64] = []) {
-            self.names = names
+        /// Snapshots named by their endings, taken in the order given.
+        init(_ endings: [String], available: [Int64] = []) {
+            entries = endings.enumerated().map { SnapshotFixtures.entry($1, order: $0 + 1) }
             self.available = available
         }
 
-        var deleteCalls: [[String]] { lock.withLock { deleted } }
+        /// The identifier of each snapshot a delete was asked for, in order.
+        var deleteCalls: [String] { lock.withLock { deleted } }
+
+        /// Runs after each delete, with how many have been asked for so far.
+        func onDelete(_ action: @escaping @Sendable (Int) -> Void) { lock.withLock { afterEachDelete = action } }
+        var names: [String] { lock.withLock { entries.map(\.name) } }
 
         func failReadings() { lock.withLock { readable = false } }
+        func setBackingUp(_ value: Bool?) { lock.withLock { backingUp = value } }
         /// Time Machine dropping a snapshot on its own.
-        func expire(_ name: String) { lock.withLock { names.removeAll { $0 == name } } }
-        func refuse(stamp: String) { lock.withLock { _ = stuck.insert(stamp) } }
+        func expire(_ ending: String) { lock.withLock { entries.removeAll { $0.name == SnapshotFixtures.prefix + ending } } }
+        func mount(_ ending: String) { lock.withLock { _ = mounted.insert(SnapshotFixtures.prefix + ending) } }
+        func refuse(_ ending: String) { lock.withLock { _ = stuck.insert(SnapshotFixtures.prefix + ending) } }
+        /// The same name on a new snapshot, with its own identifier.
+        func replace(_ ending: String, order: Int) {
+            lock.withLock {
+                entries.removeAll { $0.name == SnapshotFixtures.prefix + ending }
+                entries.append(SnapshotFixtures.entry(ending, order: order))
+            }
+        }
 
-        func read() -> LocalSnapshots? {
+        func rename(_ ending: String, to newEnding: String) {
             lock.withLock {
-                readable ? LocalSnapshotReader.parse(names.joined(separator: "\n"), timeZone: .gmt) : nil
+                guard let index = entries.firstIndex(where: { $0.name == SnapshotFixtures.prefix + ending }) else { return }
+                entries[index].name = SnapshotFixtures.prefix + newEnding
             }
         }
 
-        func delete(_ stamps: [String]) {
+        func read() -> LocalSnapshots? {
             lock.withLock {
-                deleted.append(stamps)
-                names.removeAll { name in stamps.contains { !stuck.contains($0) && name.contains($0) } }
+                readable ? SnapshotFixtures.reading(entries, mounted: mounted) : nil
+            }
+        }
+
+        func isBackingUp() -> Bool? { lock.withLock { backingUp } }
+
+        func delete(_ snapshots: [LocalSnapshot]) {
+            let (count, action) = lock.withLock { () -> (Int, (@Sendable (Int) -> Void)?) in
+                deleted.append(contentsOf: snapshots.map(\.uuid))
+                let uuids = Set(snapshots.map(\.uuid))
+                entries.removeAll { uuids.contains($0.uuid) && !stuck.contains($0.name) }
+                return (deleted.count, afterEachDelete)
             }
+            action?(count)
         }
 
         /// Free space, one figure per reading; the last one repeats.
@@ -55,171 +85,387 @@ struct LocalSnapshotStoreTests {
             }
         }
 
+        /// What a confirmation opened now would list for these endings.
+        func
```

**File**: `PurgeTests/SnapshotDayGroupTests.swift` (added, +87/-0)
```diff
@@ -0,0 +1,87 @@
+import Foundation
+import Testing
+@testable import Purge
+
+/// The confirmation lists the snapshots to remove a day at a time: the day once,
+/// then each time.
+@Suite("Snapshots to remove are listed by day")
+struct SnapshotDayGroupTests {
+    private var calendar: Calendar {
+        var calendar = Calendar(identifier: .gregorian)
+        calendar.timeZone = .gmt
+        return calendar
+    }
+
+    /// Noon on 2 December 2026.
+    private var now: Date {
+        calendar.date(from: DateComponents(year: 2026, month: 12, day: 2, hour: 12))!
+    }
+
+    private func groups(_ endings: [String]) -> [SnapshotDayGroup] {
+        SnapshotDayGroup.groups(of: SnapshotFixtures.reading(endings: endings).all, now: now, calendar: calendar)
+    }
+
+    private func endings(_ group: SnapshotDayGroup) -> [String] {
+        group.snapshots.map { String($0.name.dropFirst(SnapshotFixtures.prefix.count)) }
+    }
+
+    @Test func eachDayIsOneGroupOldestFirst() {
+        let groups = groups([
+            "2026-11-30-181200.local",
+            "2026-12-01-140300.local", "2026-12-01-150400.local", "2026-12-01-180100.local",
+            "2026-12-02-080200.local", "2026-12-02-090000.local", "2026-12-02-100100.local"
+        ])
+        #expect(groups.map(\.snapshots.count) == [1, 3, 3])
+        #expect(groups[1].day == String(localized: "Yesterday"))
+        #expect(groups[2].day == String(localized: "Today"))
+        #expect(endings(groups[2]) == ["2026-12-02-080200.local", "2026-12-02-090000.local", "2026-12-02-100100.local"])
+    }
+
+    /// An older day gets a short date, not a name. The date is written the way the
+    /// Mac's own language writes it, so the test formats it the same way: Arabic
+    /// writes 30 as ٣٠.
+    @Test func anOlderDayIsADate() {
+        let day = groups(["2026-11-30-181200.local"])[0].day
+        var style = Date.FormatStyle.dateTime.month(.abbreviated).day()
+        style.calendar = calendar
+        style.timeZone = calendar.timeZone
+        let november30 = calendar.date(from: DateComponents(year: 2026, month: 11, day: 30))!
+        #expect(day == november30.formatted(style))
+        #expect(day != String(localized: "Today"))
+        #expect(day != String(localized: "Yesterday"))
+    }
+
+    /// The reading is in the order APFS made the snapshots. After the clock went
+    /// back that is not the order of the times in their names, and the list still
+    /// shows one group for each day with the times in order.
+    @Test func aDayIsNeverSplitWhenTheClockWentBack() {
+        let groups = groups([
+            "2026-12-02-090000.local", "2026-12-01-180100.local",
+            "2026-12-02-080200.local", "2026-12-01-140300.local"
+        ])
+        #expect(groups.map(\.day) == [String(localized: "Yesterday"), String(localized: "Today")])
+        #expect(endings(groups[0]) == ["2026-12-01-140300.local", "2026-12-01-180100.local"])
+        #expect(endings(groups[1]) == ["2026-12-02-080200.local", "2026-12-02-090000.local"])
+    }
+
+    /// Midnight in the calendar's time zone is where one day ends.
+    @Test func midnightSplitsTheDays() {
+        let groups = groups(["2026-12-01-235900.local", "2026-12-02-000100.local"])
+        #expect(groups.map(\.day) == [String(localized: "Yesterday"), String(localized: "Today")])
+    }
+
+    /// Every snapshot handed in is listed once: grouping only arranges them.
+    @Test func groupingKeepsEverySnapshot() {
+        let all = SnapshotFixtures.reading(endings: [
+            "2026-11-30-181200.local", "2026-12-01-140300.backup", "2026-12-01-140300.local",
+            "2026-12-02-080200.local", "2026-12-02-090000.local"
+        ]).all
+        let grouped = SnapshotDayGroup.groups(of: all, now: now, calendar: calendar).flatMap(\.snapshots)
+        #expect(grouped.count == all.count)
+        #expect(Set(grouped.map(\.uuid)) == Set(all.map(\.uuid)))
+    }
+
+    @Test func noSnapshotsNoGroups() {
+        #expect(SnapshotDayGroup.groups(of: [], now: now, calendar: calendar).isEmpty)
+    }
+}
```

**File**: `PurgeTests/Support/SnapshotFixtures.swift` (added, +56/-0)
```diff
@@ -0,0 +1,56 @@
+import Foundation
+@testable import Purge
+
+/// Local Time Machine snapshots for tests, built the way `diskutil` reports them.
+enum SnapshotFixtures {
+    static let prefix = "com.apple.TimeMachine."
+
+    /// One entry of `diskutil apfs listSnapshots -plist`.
+    struct Entry {
+        var name: String
+        var uuid: String
+        var xid: Int
+        var purgeable: Bool? = true
+    }
+
+    /// A valid snapshot UUID that is different for each number.
+    static func uuid(_ number: Int) -> String {
+        String(format: "00000000-0000-4000-8000-%012d", number)
+    }
+
+    /// `com.apple.TimeMachine.<ending>` taken as the `order`-th snapshot.
+    static func entry(_ ending: String, order: Int, purgeable: Bool? = true) -> Entry {
+        Entry(name: prefix + ending, uuid: uuid(order), xid: 15_380_000 + order, purgeable: purgeable)
+    }
+
+    /// The plist `diskutil apfs listSnapshots -plist` prints for these entries.
+    static func plist(_ entries: [Entry]) -> Data {
+        let snapshots = entries.map { entry -> [String: Any] in
+            var fields: [String: Any] = [
+                "LimitingContainerShrink": false,
+                "RevertTo": false,
+                "RootTo": false,
+                "SnapshotName": entry.name,
+                "SnapshotUUID": entry.uuid,
+                "SnapshotXID": entry.xid
+            ]
+            if let purgeable = entry.purgeable { fields["Purgeable"] = purgeable }
+            return fields
+        }
+        return try! PropertyListSerialization.data(fromPropertyList: ["Snapshots": snapshots], format: .xml, options: 0)
+    }
+
+    /// The reading `LocalSnapshotReader` makes of these entries.
+    static func reading(_ entries: [Entry], mounted: Set<String> = []) -> LocalSnapshots {
+        LocalSnapshotReader.parse(
+            plist: plist(entries),
+            mountSources: mounted.map { "\($0)@/dev/disk3s5" },
+            timeZone: .gmt
+        )!
+    }
+
+    /// Snapshots named by their endings, taken in the order given.
+    static func reading(endings: [String], mounted: Set<String> = []) -> LocalSnapshots {
+        reading(endings.enumerated().map { entry($1, order: $0 + 1) }, mounted: mounted)
+    }
+}
```

**File**: `README.ar.md` (modified, +1/-1)
```diff
@@ -177,7 +177,7 @@ shasum -a 256 -c Purgev*.dmg.sha256
 
 - أجهزة محاكاة iOS وبيئات تشغيل المحاكاة، عبر أداة `simctl` في Xcode
 - حزمة Metal Toolchain في Xcode، التي ينزّلها Xcode مجددًا عندما يحتاج إليها مشروع
-- اللقطات المحلية لـ Time Machine. يحتفظ Purge بأحدثها وباللقطة الخاصة بآخر نسخة احتياطية
+- اللقطات المحلية لـ Time Machine. يحتفظ Purge بأحدثها، وبكل لقطة محفوظة من نسخة احتياطية، وبأي لقطة قيد الاستخدام أو يحميها macOS
 - نماذج Apple Intelligence على macOS 27، والتي يستطيع Purge تنزيلها مجددًا
 - أدوات سطر الأوامر وتطبيقات Homebrew، عندما تختار إزالتها بمدير الحزم الخاص بها
 
```

**File**: `README.md` (modified, +1/-1)
```diff
@@ -167,7 +167,7 @@ Files and folders go to the Trash, and Purge never empties it. A few things can'
 
 - iOS simulators and simulator runtimes, through Xcode's `simctl`
 - Xcode's Metal Toolchain, which Xcode downloads again when a project needs it
-- Time Machine local snapshots. Purge keeps the newest one and the one from your last backup
+- Time Machine local snapshots. Purge keeps the newest one, every one kept from a backup, and any that is in use or that macOS protects
 - The Apple Intelligence models on macOS 27, which Purge can download again
 - Command-line tools and Homebrew apps, when you choose to remove them with their package manager
 
```

**File**: `README.ru.md` (modified, +1/-1)
```diff
@@ -167,7 +167,7 @@ shasum -a 256 -c Purgev*.dmg.sha256
 
 - Симуляторы iOS и среды выполнения симуляторов, через `simctl` из Xcode
 - Metal Toolchain для Xcode, который Xcode скачивает снова, когда он нужен проекту
-- Локальные снимки Time Machine. Purge оставляет самый новый снимок и снимок вашей последней резервной копии
+- Локальные снимки Time Machine. Purge оставляет самый новый снимок, все снимки, оставшиеся от резервных копий, и те, что сейчас используются или защищены macOS
 - Модели Apple Intelligence на macOS 27, которые Purge может скачать снова
 - Инструменты командной строки и приложения Homebrew, если вы решите удалить их через их пакетный менеджер
 
```

---

### Incident Patch 2: `01ead736` (2026-11-29)
**Commit Message**: feat: offer finished git worktrees and the build folders made from them (#483) (#488)

* feat: offer finished git worktrees and the build folders made from them (#483)

Dev Tools gets a Check First card with one row per finished linked
worktree. A worktree is finished when its work is in the default branch
(by ancestry or a merge-tree squash check), git status is empty, no
commit is missing from its upstream, no stash was made on its branch,
it is not locked, and no process or editor is using it. Xcode build
folders built from it are listed under its row and go with it.

Removal moves the worktree to the Trash, then its own folder in
.git/worktrees, so Git forgets it. Purge never runs git worktree prune.
Putting both back restores the worktree. Every check runs again right
before the move.

* fix: tighten the finished worktree checks from review (#483)

A worktree now stays when a .git file or folder sits anywhere inside it,
when a file is marked assume-unchanged or skip-worktree, when a rebase,
merge or bisect is under way, when it is in iCloud or a synced folder,
or when its HEAD moved during the check. An upstream that can't be read
keeps it. The finish cache tells detached work

**File**: `.github/workflows/site-safety-page.yml` (modified, +4/-0)
```diff
@@ -24,6 +24,8 @@ on:
       - purge/Services/AgentWorktreeScanPolicy.swift
       - purge/Services/GoModuleCacheScanPolicy.swift
       - purge/Services/XcodeBuildFolderScanPolicy.swift
+      - purge/Services/FinishedWorktreeScanPolicy.swift
+      - purge/Services/GitWorktreeInspector.swift
       - purge/PrivilegedHelper/MacOSInstallLeftovers.swift
       - purge/Resources/explanations.json
       - purge/Models/ProjectArtifactCatalog.swift
@@ -47,6 +49,8 @@ on:
       - purge/Services/AgentWorktreeScanPolicy.swift
       - purge/Services/GoModuleCacheScanPolicy.swift
       - purge/Services/XcodeBuildFolderScanPolicy.swift
+      - purge/Services/FinishedWorktreeScanPolicy.swift
+      - purge/Services/GitWorktreeInspector.swift
       - purge/PrivilegedHelper/MacOSInstallLeftovers.swift
       - purge/Resources/explanations.json
       - purge/Models/ProjectArtifactCatalog.swift
```

**File**: `CLAUDE.md` (modified, +2/-0)
```diff
@@ -63,6 +63,7 @@ Cloud sessions run on Linux, so they can build no Swift code. Run the three Linu
   - Time Machine local snapshots (#105) are the seventh exception. Purge deletes no files there either. `LocalSnapshotReader` lists the startup disk's snapshots with `tmutil listlocalsnapshots /` and keeps only `com.apple.TimeMachine.*` names, so the `com.apple.os.update-*` ones are never counted or removed. It deletes each by its date stamp with `tmutil deletelocalsnapshots <stamp>`, never the volume-wide form and never `thinlocalsnapshots`. It never deletes the newest snapshot or the newest one from a backup (`LocalSnapshots.keptStamps`), and `LocalSnapshotStore.remove` reads the list again right before it deletes, so a snapshot that became one of those while the dialog was open is spared. Only the Overview row's confirmation calls it. Clean Safe Items and scheduled cleans never do. `PurgeTests/LocalSnapshotReaderTests.swift` checks the name filter and the kept snapshots, and `PurgeTests/LocalSnapshotStoreTests.swift` checks what Remove deletes and spares.
   - Uninstall Purge (#330) is the eighth exception: the one place Purge moves its own files. `SelfUninstallPolicy` is the gate, run again from disk right before each move. The app moves only when it is the running copy's own bundle (same bundle ID, and a signature that satisfies the running process's designated requirement), a real `.app` folder and not a link, not translocated, not in a Trash, and on a writable volume. With the box ticked, the data that moves is exactly Purge's Application Support folder and its `Caches` and `HTTPStorages` folders, matched by exact path, plus a copy of its preferences plist; the defaults domain itself is cleared at quit. The data moves all or nothing (`SelfUninstallPolicy.moveAllOrNothing` puts back what already went when one item fails, and when that fails too the sheet offers no way back to a running Purge). The box is off while Launch Services knows another copy of Purge (`SelfUninstallPolicy.otherCopies`), checked again right before the move, because every copy shares that data: an Xcode build with the released bundle ID once took the installed copy's data this way. The Application Support folder moves only for the released bundle ID. Everything goes to the Trash. Only `SelfUninstaller` calls it, after the user confirms the sheet and every background part reads as off, unless the user picks Uninstall Anyway. Clean Safe Items and scheduled cleans never reach it. `PurgeTests/SelfUninstallPolicyTests.swift` and `SelfUninstallerTests.swift` check each gate.
   - Xcode components (#132), today the Metal Toolchain, are the ninth exception. Purge deletes no files there either. `xcodebuild -deleteComponent metalToolchain` removes the download from Apple's asset store, and the `<id>.asset` folder on the row is only a handle. `XcodeBuildTool` runs `<developer dir>/usr/bin/xcodebuild` only when the selected developer directory is inside an Xcode app, never the `/usr/bin` shim (#298) and never on a Command Line Tools-only Mac. The scan launches nothing unless an `.asset` folder sits in `AssetsV2/com_apple_MobileAsset_MetalToolchain`, because `-showComponent` can mount the toolchain, and it offers the row only when `-showComponent -json` says installed and names an asset folder directly in that folder (`XcodeComponent.parseShowComponent`), and only when that folder is the only `.asset` there (`XcodeComponent.isOnlyDownload`): `-deleteComponent` takes no asset ID, so with a second download it could remove more than the row shows. `FileDeleter.removeXcodeComponent` reads `-showComponent` again right before the delete and refuses when there is no full Xcode, the component is no longer installed, the asset folder differs from the one ticked, or a second download is there. When `xcodebuild` no longer lists it and the ticked folder is gone, it is already gone: nothing is booked, and a Retry drops the row. Exit 0 is not trusted: it waits until `-showComponent` says not installed and the folder is gone, then books what the volume gave back, or the scan's size when the volume can't be read, since the folder is confirmed gone. Rows are always Check First, and the user must pick the row and confirm. Clean Safe Items and scheduled cleans never pass components to `FileDeleter`. A component path that reaches `FileDeleter` without its handle goes to `evaluate`, which refuses it. The download is shared by every account on the Mac and comes back with `xcodebuild -downloadComponent MetalToolchain` or when a build needs it; the explanation says both. `PurgeTests/XcodeComponentTests.swift`, `FileDeleterXcodeComponentTests.swift`, and `XcodeComponentStoreTests.swift` check each gate.
+- Finished worktrees (#483) go through `evaluate`, which allows a linked worktree git still lists inside home. `FinishedWorktreeScanPolicy.passesImmediateTrashBoundary` reads every listed worktree again right before the move: its work is in the default branch (by histo
```

**File**: `PurgeTests/FinishedWorktreeGroupTests.swift` (added, +28/-0)
```diff
@@ -0,0 +1,28 @@
+import Testing
+@testable import Purge
+
+@Suite("The finished worktrees card's checkbox")
+struct FinishedWorktreeGroupTests {
+    private func member(_ id: String, _ selected: Bool) -> FinishedWorktreeGroup.Member {
+        .init(id: id, bytes: 10, isSelected: selected)
+    }
+
+    @Test func emptyMakesNoCard() {
+        #expect(FinishedWorktreeGroup(members: []) == nil)
+    }
+
+    @Test func ticksTheRestThenClearsAll() throws {
+        let mixed = try #require(FinishedWorktreeGroup(members: [member("a", true), member("b", false)]))
+        #expect(mixed.state == .mixed)
+        #expect(mixed.toggled() == .init(select: ["b"]))
+        #expect(mixed.bytes == 20)
+
+        let all = try #require(FinishedWorktreeGroup(members: [member("a", true), member("b", true)]))
+        #expect(all.state == .all)
+        #expect(all.toggled() == .init(deselect: ["a", "b"]))
+
+        let none = try #require(FinishedWorktreeGroup(members: [member("a", false)]))
+        #expect(none.state == .none)
+        #expect(none.toggled() == .init(select: ["a"]))
+    }
+}
```

**File**: `PurgeTests/FinishedWorktreeTests.swift` (added, +927/-0)
```diff
@@ -0,0 +1,927 @@
+import Foundation
+import Testing
+@testable import Purge
+
+/// Real repositories, real `git worktree add`, and the real merge strategies,
+/// so the checks read what git writes (#483).
+@Suite("A worktree is offered only when everything in it is already in the default branch")
+struct FinishedWorktreeInspectorTests {
+    private typealias Inspector = GitWorktreeInspector
+
+    private func finish(
+        _ fixture: TemporaryGitRepository,
+        _ worktree: URL,
+        gitVersion: (Int, Int)? = Inspector.installedVersion,
+        deadline: Date = .distantFuture
+    ) throws -> Inspector.Finish? {
+        let repository = try #require(Inspector.repository(at: fixture.repo.path))
+        let entries = try #require(Inspector.worktrees(ofRepository: fixture.repo.path))
+        let identity = try #require(FileIdentity(path: worktree.path))
+        let entry = try #require(entries.first { FileIdentity(path: $0.path) == identity })
+        return Inspector.finish(of: entry, in: repository, gitVersion: gitVersion, deadline: deadline)
+    }
+
+    @Test func aFastForwardedBranchIsFinished() throws {
+        let fixture = try TemporaryGitRepository.make()
+        defer { fixture.remove() }
+        let worktree = try fixture.addWorktree("wt", branch: "feature")
+        try fixture.commit("file.txt", "one\nTWO\nthree\n", in: worktree)
+        try fixture.git("merge", "-q", "--ff-only", "feature")
+
+        #expect(try finish(fixture, worktree) == .contained)
+    }
+
+    @Test(.enabled(if: GitWorktreeInspector.supportsMergeTree(GitWorktreeInspector.installedVersion)))
+    func aSquashMergedBranchIsFinished() throws {
+        let fixture = try TemporaryGitRepository.make()
+        defer { fixture.remove() }
+        let worktree = try fixture.addWorktree("wt", branch: "feature")
+        try fixture.commit("file.txt", "one\nTWO\nthree\n", in: worktree)
+        try fixture.commit("new.txt", "added\n", in: worktree)
+        try fixture.squashMerge("feature")
+        let squash = try fixture.git("rev-parse", "HEAD")
+
+        #expect(try finish(fixture, worktree) == .mergedIn(commit: squash))
+    }
+
+    /// Comparing with the default branch's tip alone conflicts once the
+    /// default branch changed the same lines later. The walk finds the squash.
+    @Test(.enabled(if: GitWorktreeInspector.supportsMergeTree(GitWorktreeInspector.installedVersion)))
+    func aSquashFoundBehindLaterChangesToTheSameLines() throws {
+        let fixture = try TemporaryGitRepository.make()
+        defer { fixture.remove() }
+        let worktree = try fixture.addWorktree("wt", branch: "feature")
+        try fixture.commit("file.txt", "one\nTWO\nthree\n", in: worktree)
+        try fixture.squashMerge("feature")
+        let squash = try fixture.git("rev-parse", "HEAD")
+        try fixture.commit("file.txt", "one\nTwo, later\nthree\n")
+
+        #expect(try finish(fixture, worktree) == .mergedIn(commit: squash))
+    }
+
+    @Test func aDetachedWorktreeInTheHistoryIsFinished() throws {
+        let fixture = try TemporaryGitRepository.make()
+        defer { fixture.remove() }
+        let worktree = try fixture.addDetachedWorktree("wt")
+        try fixture.commit("later.txt", "later\n")
+
+        #expect(try finish(fixture, worktree) == .contained)
+    }
+
+    @Test func aDetachedCommitOutsideTheHistoryIsNot() throws {
+        let fixture = try TemporaryGitRepository.make()
+        defer { fixture.remove() }
+        let worktree = try fixture.addDetachedWorktree("wt")
+        try fixture.commit("file.txt", "detached work\n", in: worktree)
+
+        #expect(try finish(fixture, worktree) == nil)
+    }
+
+    @Test func anUnmergedBranchIsNot() throws {
+        let fixture = try TemporaryGitRepository.make()
+        defer { fixture.remove() }
+        let worktree = try fixture.addWorktree("wt", branch: "feature")
+        try fixture.commit("file.txt", "one\nTWO\nthree\n", in: worktree)
+        try fixture.commit("other.txt", "main moved on\n")
+
+        #expect(try finish(fixture, worktree) == nil)
+    }
+
+    /// A squash that left part of the branch out doesn't count: merging the
+    /// branch there would still change something.
+    @Test func aSquashMissingPartOfTheBranchIsNot() throws {
+        let fixture = try TemporaryGitRepository.make()
+        defer { fixture.remove() }
+        let worktree = try fixture.addWorktree("wt", branch: "feature")
+        try fixture.commit("file.txt", "one\nTWO\nthree\n", in: worktree)
+        try fixture.commit("extra.txt", "only on the branch\n", in: worktree)
+        try fixture.commit("file.txt", "one\nTWO\nthree\n", message: "Part of feature")
+
+        #expect(try finish(fixture, worktree) == nil)
+    }
+
+    @Test func aModifiedFileKeepsIt() throws {
+        let fixture = try TemporaryGitRepository.make()
+        defer { fixture.remove() }
+        let worktree = try fixture.addDetachedWorktree("wt")
+       
```

**File**: `PurgeTests/Support/TemporaryGitRepository.swift` (added, +114/-0)
```diff
@@ -0,0 +1,114 @@
+import Foundation
+import Testing
+
+/// A real repository made with real `git`, for tests that read what git
+/// writes (#483). `root` holds the main checkout at `repo` and anything else
+/// the test adds next to it. The caller removes `root`, or hands a
+/// `RealHomeFolders` folder in as `root` and lets that remove it.
+struct TemporaryGitRepository {
+    let root: URL
+    let repo: URL
+
+    /// A repository with one commit of `file.txt` on `main`.
+    init(root: URL) throws {
+        self.root = root
+        repo = root.appendingPathComponent("repo", isDirectory: true)
+        try FileManager.default.createDirectory(at: repo, withIntermediateDirectories: true)
+        try git("init", "-q")
+        // The developer's own global ignores would hide the test's files.
+        try git("config", "core.excludesFile", "/dev/null")
+        try write("file.txt", "one\ntwo\nthree\n")
+        try git("add", "file.txt")
+        try git("commit", "-q", "-m", "first")
+    }
+
+    /// A repository in a new temporary folder.
+    static func make() throws -> TemporaryGitRepository {
+        let root = FileManager.default.temporaryDirectory
+            .appendingPathComponent("purge-git-\(UUID().uuidString)", isDirectory: true)
+        do {
+            return try TemporaryGitRepository(root: root)
+        } catch {
+            // No fixture comes back, so no caller can remove it.
+            try? FileManager.default.removeItem(at: root)
+            throw error
+        }
+    }
+
+    func remove() {
+        try? FileManager.default.removeItem(at: root)
+    }
+
+    /// Runs git in `directory` (the main checkout by default) and returns
+    /// its output, trimmed. Fails the test when git does.
+    @discardableResult
+    func git(in directory: URL? = nil, _ arguments: String...) throws -> String {
+        try gitArguments(in: directory, arguments)
+    }
+
+    @discardableResult
+    func gitArguments(in directory: URL? = nil, _ arguments: [String]) throws -> String {
+        let process = Process()
+        process.executableURL = URL(fileURLWithPath: "/usr/bin/git")
+        process.arguments = [
+            "-C", (directory ?? repo).path,
+            "-c", "user.name=Purge Tests",
+            "-c", "user.email=tests@purge.invalid",
+            "-c", "commit.gpgsign=false",
+            "-c", "init.defaultBranch=main",
+        ] + arguments
+        // Nothing from the environment points git elsewhere.
+        process.environment = ProcessInfo.processInfo.environment.filter { !$0.key.hasPrefix("GIT_") }
+        let output = Pipe()
+        process.standardOutput = output
+        process.standardError = FileHandle.nullDevice
+        try process.run()
+        let data = output.fileHandleForReading.readDataToEndOfFile()
+        process.waitUntilExit()
+        try #require(process.terminationStatus == 0, "git \(arguments.joined(separator: " ")) failed")
+        return String(decoding: data, as: UTF8.self).trimmingCharacters(in: .whitespacesAndNewlines)
+    }
+
+    /// Writes `text` to `name` in `directory` (the main checkout by default).
+    func write(_ name: String, _ text: String, in directory: URL? = nil) throws {
+        let url = (directory ?? repo).appendingPathComponent(name)
+        try FileManager.default.createDirectory(at: url.deletingLastPathComponent(), withIntermediateDirectories: true)
+        try Data(text.utf8).write(to: url)
+    }
+
+    /// Commits `text` as `name` in `directory`.
+    func commit(_ name: String, _ text: String, in directory: URL? = nil, message: String = "change") throws {
+        try write(name, text, in: directory)
+        try git(in: directory, "add", name)
+        try git(in: directory, "commit", "-q", "-m", message)
+    }
+
+    /// `git worktree add` of a new branch named `branch` at `root/<name>`.
+    func addWorktree(_ name: String, branch: String) throws -> URL {
+        let url = root.appendingPathComponent(name, isDirectory: true)
+        try git("worktree", "add", "-q", "-b", branch, url.path)
+        return url
+    }
+
+    /// The same, detached at `commit`.
+    func addDetachedWorktree(_ name: String, at commit: String = "HEAD") throws -> URL {
+        let url = root.appendingPathComponent(name, isDirectory: true)
+        try git("worktree", "add", "-q", "--detach", url.path, commit)
+        return url
+    }
+
+    /// Squash-merges `branch` into `main` in the main checkout.
+    func squashMerge(_ branch: String) throws {
+        try git("merge", "-q", "--squash", branch)
+        try git("commit", "-q", "-m", "Squash \(branch)")
+    }
+
+    /// The objects in the repository's object folder, loose and packed.
+    func objectFileCount() -> Int {
+        let objects = repo.appendingPathComponent(".git/objects")
+        let files = FileManager.default.enumerator(at: objects, includingPropertiesForKeys: [.isRegularFileKey])?
+            .compactMap { $0 as? URL }
+            .filter
```

**File**: `README.ar.md` (modified, +1/-0)
```diff
@@ -109,6 +109,7 @@ shasum -a 256 -c Purgev*.dmg.sha256
 
 - الذاكرة المؤقتة لـ Xcode (Derived Data وArchives وDevice Support) وHomebrew وnpm وpnpm وYarn وCocoaPods وGradle وFlutter وDocker Desktop وVS Code وCursor وJetBrains وCargo وTerraform وغيرها.
 - مجلدات بناء Xcode التي وضعها `xcodebuild -derivedDataPath` خارج Derived Data. كل مجلد منها بتصنيف «افحص أولًا» ويذكر اسم المشروع الذي بُني منه.
+- مسارات عمل Git المنتهية: مسارات العمل المرتبطة التي صار عملها في الفرع الافتراضي ولا شيء فيها غير مُودَع. كل منها بتصنيف «افحص أولًا»، ومعه مجلدات بناء Xcode التي بُنيت منه. يُنقل مسار العمل وسجل Git الخاص به إلى سلة المهملات معًا.
 - أجهزة محاكاة iOS، وبيئات تشغيل المحاكاة، وحزمة Metal Toolchain الاختيارية في Xcode.
 - مجلدات البناء في المشاريع التي لم تعد تعمل عليها: `node_modules`، والبيئات الافتراضية لـ Python، و`target` في Rust، ومخرجات بناء Flutter، و`Pods` وغيرها، مجمّعة حسب المشروع. تختار أنت العمر الذي يجب أن يبلغه المشروع، من شهر واحد إلى سنتين. يُحسب العمر من آخر تغيير في أي مكان في المشروع، بما في ذلك نشاط git، ولا يظهر أبدًا مشروع تعمل فيه طرفية أو خادم تطوير.
 - مجلدات Git worktree التي تركتها أدوات البرمجة بالذكاء الاصطناعي، متى لم يعد مستودعها يدرجها.
```

**File**: `README.md` (modified, +1/-0)
```diff
@@ -99,6 +99,7 @@ A result ending in `OK` means the file is exactly the one that was published.
 
 - Caches from Xcode (Derived Data, Archives, Device Support), Homebrew, npm, pnpm, Yarn, CocoaPods, Gradle, Flutter, Docker Desktop, VS Code, Cursor, JetBrains, Cargo, Terraform and more.
 - Xcode build folders that `xcodebuild -derivedDataPath` put outside Derived Data. Each one is Check First and names the project it was built from.
+- Finished Git worktrees: linked worktrees whose work is already in the default branch, with nothing uncommitted. Each is Check First, with the Xcode build folders built from it. The worktree and Git's entry for it go to the Trash together.
 - iOS simulators, simulator runtimes, and Xcode's optional Metal Toolchain.
 - Build folders in projects you no longer work on: `node_modules`, Python virtual environments, Rust `target`, Flutter build output, `Pods` and more, grouped by project. You choose how old a project must be, from 1 month to 2 years. Age counts from the last change anywhere in the project, git activity included, and a project with a terminal or dev server running in it never shows.
 - Git worktrees that AI coding tools left behind, once their repository no longer lists them.
```

**File**: `README.ru.md` (modified, +1/-0)
```diff
@@ -99,6 +99,7 @@ shasum -a 256 -c Purgev*.dmg.sha256
 
 - Кэши Xcode (Derived Data, Archives, Device Support), Homebrew, npm, pnpm, Yarn, CocoaPods, Gradle, Flutter, Docker Desktop, VS Code, Cursor, JetBrains, Cargo, Terraform и других.
 - Папки сборки Xcode, которые `xcodebuild -derivedDataPath` создал вне Derived Data. Каждая помечена «Сначала проверить» и называет проект, из которого она собрана.
+- Завершённые рабочие деревья Git: связанные рабочие деревья, чья работа уже в основной ветке и где нет незакоммиченных изменений. Каждое помечено «Сначала проверить» и идёт вместе с папками сборки Xcode, собранными из него. Рабочее дерево и его запись в Git уходят в Корзину вместе.
 - Симуляторы iOS, среды выполнения симуляторов и необязательный Metal Toolchain для Xcode.
 - Папки сборки в проектах, с которыми вы больше не работаете: `node_modules`, виртуальные окружения Python, `target` в Rust, результаты сборки Flutter, `Pods` и другие, сгруппированные по проектам. Вы сами выбираете, насколько старым должен быть проект: от 1 месяца до 2 лет. Возраст отсчитывается от последнего изменения в любом месте проекта, включая активность в git, а проект, в котором запущен терминал или сервер разработки, не показывается никогда.
 - Рабочие деревья git, которые оставили ИИ-инструменты для программирования, после того как они перестали значиться в своём репозитории.
```

---

### Incident Patch 3: `f83fb0f1` (2026-11-30)
**Commit Message**: fix: give each ProcessRunner run's pipes back as it returns (#500) (#501)

* fix: give each ProcessRunner run's pipes back as it returns (#500)

ProcessRunner made two pipes per child and never closed them; they closed
only when their autoreleased objects were freed. A Swift concurrency
thread never drains an autorelease pool on its own, so a clean of many
finished worktrees, which runs dozens of git and lsof children per
worktree from one task, reached the open-file limit (about 2,560 open,
nearly all pipes) and spun in poll at 193% CPU.

The read ends are now closed when the run ends, on every path, and the
run sits in its own autorelease pool. A test runs 300 children from one
task: open files grew by 600 before the fix and by 0 after.

* test: measure the pipe leak above other tests' noise (#500)

The open-file test counted /dev/fd with a margin of 50, which pipes from
tests running in parallel could exceed with no leak. It now runs 1,500
children and allows growth under 1,000: a leak adds 3,000, other tests a
few dozen. A failed count throws instead of reading as -1. The test moves
above the pool saturation test, whose doc comment it had split off.

Against the old ProcessRunn

**File**: `PurgeTests/ProcessRunnerTests.swift` (modified, +28/-0)
```diff
@@ -133,6 +133,34 @@ struct ProcessRunnerTests {
         #expect(result.stdout.isEmpty)
     }
 
+    /// A clean of many finished worktrees runs dozens of children per worktree from one
+    /// task (#500). A cooperative-pool thread never drains an autorelease pool on its own,
+    /// so each run must give its pipes back as it returns. The first 1.19.0 build reached
+    /// the open-file limit partway through such a clean and spun in `poll`.
+    ///
+    /// `/dev/fd` counts every open file in the test process, and other tests run at the
+    /// same time. Over 3,000 runs a leak of even one descriptor per three runs reaches the
+    /// bound and fails, while other tests hold a few dozen at most, so their pipes can't
+    /// decide the result. Every run must launch and succeed, or the count would measure
+    /// nothing.
+    @Test("Many runs from one task give their pipes back")
+    func runsGiveTheirPipesBack() async throws {
+        func openFileCount() throws -> Int {
+            try FileManager.default.contentsOfDirectory(atPath: "/dev/fd").count
+        }
+        let runs = 3_000
+        let before = try openFileCount()
+        var succeeded = 0
+        for _ in 0..<runs {
+            if ProcessRunner.run(executablePath: "/usr/bin/true", arguments: [], timeout: 10)?.succeeded == true {
+                succeeded += 1
+            }
+        }
+        let after = try openFileCount()
+        #expect(succeeded == runs)
+        #expect(after - before < 1_000, "open files grew from \(before) to \(after) over \(runs) runs")
+    }
+
     /// The second freeze, caused by the first fix: draining on two helper queues meant every
     /// `run` blocked its thread waiting for work that needed *more* threads. Callers like
     /// `CacheScanner.runSizeJobs` invoke this straight from Swift concurrency tasks, so those
```

**File**: `purge/Utilities/ProcessRunner.swift` (modified, +22/-0)
```diff
@@ -50,11 +50,27 @@ nonisolated enum ProcessRunner {
     /// against reintroducing the launch freeze: this must never run on the main queue.
     ///
     /// `environment`, when given, replaces the inherited one whole.
+    ///
+    /// Each run gives its pipes back before it returns (#500). The read ends are closed
+    /// here, and the run sits in its own autorelease pool, because a Swift concurrency
+    /// thread never drains one on its own: a clean of many worktrees ran thousands of
+    /// children from one task, reached the open-file limit, and spun.
     static func run(
         executablePath: String,
         arguments: [String],
         timeout: TimeInterval,
         environment: [String: String]? = nil
+    ) -> Output? {
+        autoreleasepool {
+            runInPool(executablePath: executablePath, arguments: arguments, timeout: timeout, environment: environment)
+        }
+    }
+
+    private static func runInPool(
+        executablePath: String,
+        arguments: [String],
+        timeout: TimeInterval,
+        environment: [String: String]?
     ) -> Output? {
         #if DEBUG
         dispatchPrecondition(condition: .notOnQueue(.main))
@@ -79,6 +95,12 @@ nonisolated enum ProcessRunner {
         }
 
         return withExtendedLifetime((outPipe, errPipe)) {
+            // Only Purge holds the read ends, so closing them here can't touch a
+            // descriptor anyone else has reused.
+            defer {
+                try? outPipe.fileHandleForReading.close()
+                try? errPipe.fileHandleForReading.close()
+            }
             let stdoutFD = outPipe.fileHandleForReading.fileDescriptor
             let stderrFD = errPipe.fileHandleForReading.fileDescriptor
             // Required: `drainReadable` keeps reading until EAGAIN, which a blocking descriptor
```

#### Recent Merged Pull Requests:
- **PR #521** (2026-12-02): feat: show Logic Pro and GarageBand sound libraries in Everything else (#476) (@jithin-sabu)
- **PR #520** (2026-12-02): fix: delete Time Machine snapshots one at a time on the startup disk (#519) (@jithin-sabu)
- **PR #518** (2026-12-02): feat: offer Xcode's copied device logs as Check First (#478) (@jithin-sabu)
- **PR #515** (2026-12-02): feat: one warning structure on removal confirmation sheets (#508) (@jithin-sabu)
- **PR #514** (2026-12-01): fix: list what Purge cleans in short About rows (#513) (@jithin-sabu)
- **PR #512** (2026-12-01): feat: open a clean's details inside the Cleaning history sheet (#507) (@jithin-sabu)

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

## X. delete Time Machine snapshots one at a time on the startup disk

**RULE**:
When implementing operations in `CLAUDE.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in jithin-sabu/purge-app. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `46ee0177`: delete Time Machine snapshots one at a time on the startup disk. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `CLAUDE.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
  - Time Machine local snapshots (#105) are the seventh exception. Purge deletes no files there either. `LocalSnapshotReader` lists the startup disk's Data volume with `diskutil apfs listSnapshots -plist` and keeps only names of the form `com.apple.TimeMachine.<date>` with nothing, `.local` or `.backup` after the date, so the `com.apple.os.update-*` ones and other tools' snapshots are never counted or removed. It deletes each one by its APFS UUID with `diskutil apfs deleteSnapshot /System/Volumes/Data -uuid <UUID> -wait`: one snapshot on one volume. It never runs `tmutil deletelocalsnapshots` or `thinlocalsnapshots`. The date form of the first deletes that date on every mounted disk, and its volume form deletes every snapshot. `diskutil` deletes any snapshot it is given, so `LocalSnapshotReader.delete` takes the fresh reading, deletes only `reading.targets(of:)`, and `isD
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
  - Time Machine local snapshots (#105) are the seventh exception. Purge deletes no files there either. `LocalSnapshotReader` lists the startup disk's snapshots with `tmutil listlocalsnapshots /` and keeps only `com.apple.TimeMachine.*` names, so the `com.apple.os.update-*` ones are never counted or removed. It deletes each by its date stamp with `tmutil deletelocalsnapshots <stamp>`, never the volume-wide form and never `thinlocalsnapshots`. It never deletes the newest snapshot or the newest one from a backup (`LocalSnapshots.keptStamps`), and `LocalSnapshotStore.remove` reads the list again right before it deletes, so a snapshot that became one of those while the dialog was open is spared. Only the Overview row's confirmation calls it. Clean Safe Items and scheduled cleans never do. `PurgeTests/LocalSnapshotReaderTests.swift` checks the name filter and the kept snapshots, and `PurgeTests/LocalSnapshotStoreTests.swift` checks what Remove deletes and spares.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `46ee0177` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
