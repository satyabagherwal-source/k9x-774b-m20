# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: jithin-sabu-purge-app-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "jithin-sabu-purge-app-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-28T20:59:48.125Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-jithin-sabu-purge-app-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jithin-sabu-purge-app-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-28T20:59:48.125Z`  
> **Learning ID**: `LEARN-EVO-jithin-sabu-purge-app-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from jithin-sabu-purge-app-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/jithin-sabu-purge-app-learnings.md`  
> **Source**: github ([https://github.com/jithin-sabu/purge-app](https://github.com/jithin-sabu/purge-app))  
> **Source Version**: `3415e2ae`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-28T20:59:39.641Z  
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
> **Harvest Timestamp**: 2026-11-28T20:59:39.635Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `jithin-sabu/purge-app`
- **Description**: Free up your Mac. Safely. A free, open-source native Mac app that clears the cache and junk your Mac piles up on its own. Files go to the Trash by default, so you can put them back.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 2044 stars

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
- **Issue #464** (2026-11-28): **io.getpurge.watch repeatedly launches Purge.app unexpectedly without manually uninstalling/deleting an app**
  *Symptoms*: ### What happened?  Purge.app keeps opening on its own even though I am not manually deleting or uninstalling applications. This happens seemingly at random.   I tried using an LLM to troubleshoot further, and it told me " io.getpurge.watch (Contents/Library/LaunchAgents/io.getpurge.watch.plist, RunAtLoad = true, KeepAlive = true) stays running in the background and keeps open directory descriptors (kqueue) on /Applications, ~/Applications, and each .app bundle inside them.  ApplicationsFolderWatcher may be triggering purge://removed-apps (-removedApps.launchedForReview) on normal app updates, bundle replacements, or spurious filesystem events, or re-triggering unexpectedly"  ### What did you expect to happen?  I expect purge not to startup  ### Steps to reproduce  _No response_  ### Purge version  1.18.0  ### macOS version  macos 26  ### Logs, screenshots, or screen recording  _No response_

- **Issue #461** (2026-11-27): **Cleanup ledger names its files by the user's calendar**
  *Symptoms*: The cleanup ledger names its yearly files by the user's calendar, not the Gregorian one. A Mac set to a non-Gregorian calendar writes to a file named after that calendar's year.  Found while capturing shots for #458. A launch with `-AppleLocale ar_SA` (Islamic calendar) wrote `ledger/1448.jsonl` next to `ledger/2026.jsonl`, and copied every History clean into it.  ## Cause  `CleanupLedgerStore` takes `calendar: Calendar = .current` and uses it for the file name (`"\(year).jsonl"`) and for `sessionsMissing`. `sessionsMissing` looks for known sessions in the files for year - 1, year and year + 1. In the Islamic calendar those are 1447 to 1449, which don't exist, so it treats all of History as missing and imports it again into 1448.jsonl.  `CleanupYearTotals` in `purge/Models/CleanupLedger.swift` also defaults to `.current`, so the recap's year, months and days follow the user's calendar too.  ## Who it hits  Anyone whose calendar is not Gregorian: Islamic (ar_SA and others), Buddhist (th_TH), Japanese (ja_JP with the Japanese calendar), Persian (fa_IR), Hebrew. Their cleans go into a separate file per calendar year, and a user who switches calendar gets the same cleans in two files.  ## Fix  Pin the ledger to `Calendar(identifier: .gregorian)` for file names, the missing-sessions check and the year totals. Keep the user's time zone. Add a test that runs the store with an Islamic calendar set as current and checks it writes `2026.jsonl` and imports nothing twice.  Existing stray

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

### Incident Patch 1: `9ffe6fc8` (2026-11-28)
**Commit Message**: fix: stop the watcher opening Purge for apps an installer replaces (#464) (#469)

* fix: wait for the installer before reporting a deleted app (#464)

A pkg update whose preinstall removes the old app builds the new one in a
PackageKit sandbox outside /Applications, so /Applications stays quiet.
The watcher took that quiet as a deletion after 2 s and opened Purge,
which then found the app back and closed again.

The watcher now keeps following a deleted app while a <UUID>.activeSandbox
folder exists in /Library/InstallerSandboxes/.PKInstallSandboxManager* or
in the per-user PKInstallSandboxManager under DARWIN_USER_CACHE_DIR, for up
to 10 minutes. The Trash path and the 2 s report for a plain delete are
unchanged.

Reproduced on 1.18.1 before the fix: deleting a probe app and putting it
back 5 s later opened Purge in 6 of 6 runs, and a real per-user pkg did the
same. After the fix a real pkg install reported nothing, and a plain delete
afterwards was still reported.

The agent and watcher also log each departure and its outcome under the
io.getpurge.watch subsystem, so a report like this can be traced.

* fix: quit a review launch when its waiting review is withdrawn (#464)

When t

**File**: `PurgeTests/RemovedAppWatchPolicyTests.swift` (modified, +158/-2)
```diff
@@ -1,5 +1,6 @@
 import CoreServices
 import Foundation
+import os
 import ServiceManagement
 import Testing
 @testable import Purge
@@ -273,6 +274,72 @@ struct RemovedAppWatchPolicyTests {
         #expect(decide(.trashed, back: true) == .drop)
     }
 
+    /// A package update removes the old copy, then builds the new one in a
+    /// sandbox outside the roots, so the roots stay quiet. While the installer
+    /// runs, a deletion waits for it, past both the quiet period and the cap
+    /// (#464). Moves and Trash moves are not affected.
+    @Test
+    func aDeletionWaitsWhileAnInstallerRuns() {
+        let timing = RemovedAppWatchPolicy.FollowTiming.standard
+        func decide(
+            _ kind: RemovedAppWatchPolicy.DepartureKind = .deleted,
+            back: Bool = false,
+            deleted: Duration,
+            installer: Bool = true
+        ) -> RemovedAppWatchPolicy.FollowDecision {
+            RemovedAppWatchPolicy.followDecision(
+                kind: kind,
+                appIsBack: back,
+                sinceDeparture: deleted,
+                sinceDeleted: kind == .deleted ? deleted : nil,
+                sinceActivity: deleted,
+                installerActive: installer,
+                timing: timing
+            )
+        }
+        #expect(decide(deleted: .seconds(3)) == .keepFollowing)
+        #expect(decide(deleted: .seconds(45)) == .keepFollowing)
+        #expect(decide(deleted: timing.maxInstallerWait - .seconds(1)) == .keepFollowing)
+        // An installer that never finishes does not hold a removal forever.
+        #expect(decide(deleted: timing.maxInstallerWait) == .report)
+        // The installer moved the new copy in.
+        #expect(decide(back: true, deleted: .seconds(45)) == .drop)
+        // Once it ends with the app still gone (an uninstaller package), the
+        // usual rules report it.
+        #expect(decide(deleted: .seconds(45), installer: false) == .report)
+        #expect(decide(.trashed, deleted: .seconds(1)) == .report)
+        #expect(decide(.movedElsewhere, deleted: timing.movedFollowWindow) == .drop)
+    }
+
+    @Test
+    func installerSandboxesShowAnInstallUnderWay() {
+        #expect(!RemovedAppWatchPolicy.installerSandboxIsActive(entries: []))
+        #expect(!RemovedAppWatchPolicy.installerSandboxIsActive(entries: [".metadata_never_index", "Old.sandbox"]))
+        #expect(RemovedAppWatchPolicy.installerSandboxIsActive(
+            entries: ["998A1EB0-E3AF-4C9B-8B42-77A36E0FE359.activeSandbox"]
+        ))
+    }
+
+    /// Both places PackageKit builds installs: every manager folder under the
+    /// system root, and the one in the user's cache folder. A system root that
+    /// cannot be listed adds nothing.
+    @Test
+    func installerSandboxFoldersCoverTheMacAndTheUser() throws {
+        let fm = FileManager.default
+        let system = fm.temporaryDirectory.appendingPathComponent("purge-sandboxes-\(UUID().uuidString)")
+        defer { try? fm.removeItem(at: system) }
+        for name in [".PKInstallSandboxManager", ".PKInstallSandboxManager-SystemSoftware", "Unrelated"] {
+            try fm.createDirectory(at: system.appendingPathComponent(name), withIntermediateDirectories: true)
+        }
+        let folders = RemovedAppWatchPolicy.installerSandboxFolders(systemRoot: system.path, userCacheFolder: "/var/folders/xx/C/")
+        #expect(Set(folders) == [
+            system.appendingPathComponent(".PKInstallSandboxManager").path,
+            system.appendingPathComponent(".PKInstallSandboxManager-SystemSoftware").path,
+            "/var/folders/xx/C/PKInstallSandboxManager"
+        ])
+        #expect(RemovedAppWatchPolicy.installerSandboxFolders(systemRoot: "/purge-nowhere-\(UUID().uuidString)", userCacheFolder: nil).isEmpty)
+    }
+
     // MARK: Review decision
 
     @Test
@@ -819,7 +886,14 @@ struct ApplicationsFolderWatcherTests {
             movedFollowWindow: .seconds(5),
             pollInterval: .milliseconds(50)
         )
-        let watcher = ApplicationsFolderWatcher(roots: [root], tracksDestinations: true, timing: timing)
+        // No real installer state: a package install running on this Mac
+        // would hold the deleted departure for `maxInstallerWait`.
+        let watcher = ApplicationsFolderWatcher(
+            roots: [root],
+            tracksDestinations: true,
+            timing: timing,
+            installerActivity: { false }
+        )
         let clock = ContinuousClock()
         var departures: [(at: ContinuousClock.Instant, departure: ApplicationsFolderWatcher.Departure)] = []
         var indexes: [ApplicationsFolderWatcher.Index] = []
@@ -914,6 +988,81 @@ struct ApplicationsFolderWatcherTests {
         #expect(reported("com.test.upgraded") == nil)
     }
 
+    /// A pkg update whose preinstall removes the old copy builds the new one in
+    /// an installer sandbox outside the roots, so the roots stay quiet until it
+    /// moves in. That gap used
```

**File**: `PurgeWatch/PurgeWatchMain.swift` (modified, +14/-3)
```diff
@@ -1,5 +1,6 @@
 import AppKit
 import Foundation
+import os
 import Security
 
 /// Background agent that watches Applications folders when Purge itself is not
@@ -26,6 +27,9 @@ enum PurgeWatchMain {
     private static var replacedChecks = 0
     /// Nil while dormant.
     private static var watcher: ApplicationsFolderWatcher?
+    /// Shares its subsystem with the watcher's own lines, so one `log show`
+    /// predicate gives a departure from start to end (#464).
+    private static let log = Logger(subsystem: "io.getpurge.watch", category: "agent")
     /// The folders `watcher` was started on.
     private static var watchedRoots: [String] = []
 
@@ -57,14 +61,19 @@ enum PurgeWatchMain {
 
     private static func handle(_ departure: ApplicationsFolderWatcher.Departure) {
         guard watcher != nil else { return }
+        let id = departure.app.bundleID ?? "none"
         guard RemovedAppWatchPolicy.shouldOfferReview(
             for: departure.app,
             bundleStillExists: departure.bundleStillExists,
             installedBundleIDs: departure.installedBundleIDs,
             otherCopyExists: RemovedAppWatchPolicy.otherCopyExists(of: departure.app),
             removedByPurge: RemovedAppHandoff.isIgnored(path: departure.app.id)
-        ) else { return }
+        ) else {
+            log.notice("\(id, privacy: .public) not offered: still installed, removed by Purge, or no identifier")
+            return
+        }
         guard let bundleID = departure.app.bundleID, let appURL = containingApp() else { return }
+        log.notice("\(bundleID, privacy: .public) removed: opening Purge to review its leftovers")
 
         RemovedAppHandoff.enqueue(
             RemovedAppHandoff.Record(
@@ -121,7 +130,8 @@ enum PurgeWatchMain {
         // Dormant: its Purge is gone, and it watches nothing.
         guard let current = watcher else { return }
         guard RemovedAppWatchPolicy.installedAppRoots().map(\.path) != watchedRoots else { return }
-        // A removal being followed is reported within a minute; let it finish.
+        // A removal being followed is decided within a minute, or once an
+        // installer it waits for ends (#464); let it finish.
         guard !current.isFollowing else {
             Timer.scheduledTimer(withTimeInterval: 30, repeats: false) { _ in
                 MainActor.assumeIsolated { appFoldersMayHaveChanged() }
@@ -191,7 +201,8 @@ enum PurgeWatchMain {
             break
         case .replaced:
             replacedChecks += 1
-            // A removal being followed is reported within a minute; wait for it.
+            // A removal being followed is decided within a minute, or once an
+            // installer it waits for ends (#464); wait for it.
             guard watcher?.isFollowing != true else { return }
             // Finder copies a bundle file by file, and launchd waits minutes
             // before retrying a start that failed on a half-copied one. A valid
```

**File**: `purge/Services/ApplicationsFolderWatcher.swift` (modified, +24/-1)
```diff
@@ -1,5 +1,6 @@
 import CoreServices
 import Foundation
+import os
 
 /// Watches the app roots for bundles leaving them (issue #65).
 ///
@@ -80,6 +81,13 @@ final class ApplicationsFolderWatcher {
     private let rootPaths: [String]
     private let tracksDestinations: Bool
     private let timing: RemovedAppWatchPolicy.FollowTiming
+    /// Whether macOS's installer is running, read on each check of a followed
+    /// departure (`RemovedAppWatchPolicy.installerIsRunning`). Tests pass their own.
+    private let installerActivity: @Sendable () -> Bool
+    /// Departures and what became of them, for the background agent only, so a
+    /// report of Purge opening by itself can be traced (#464). Identifiers are
+    /// public; paths stay private.
+    private static let log = Logger(subsystem: "io.getpurge.watch", category: "departures")
     /// The last time anything changed under the roots, for the quiet period.
     private var lastActivity = ContinuousClock.now
     /// Event-only descriptors on each indexed bundle, keyed like `index.apps`.
@@ -104,12 +112,14 @@ final class ApplicationsFolderWatcher {
     init(
         roots: [URL] = RemovedAppWatchPolicy.installedAppRoots(),
         tracksDestinations: Bool = false,
-        timing: RemovedAppWatchPolicy.FollowTiming = .standard
+        timing: RemovedAppWatchPolicy.FollowTiming = .standard,
+        installerActivity: @escaping @Sendable () -> Bool = RemovedAppWatchPolicy.installerIsRunning
     ) {
         self.roots = roots
         rootPaths = roots.map(Self.eventPath(for:))
         self.tracksDestinations = tracksDestinations
         self.timing = timing
+        self.installerActivity = installerActivity
     }
 
     /// The form FSEvents reports a root in. `realpath` rather than
@@ -394,19 +404,24 @@ final class ApplicationsFolderWatcher {
             currentPath: handle.flatMap(Self.currentPath(of:)),
             fileNumber: fileNumber
         )
+        let bundleID = app.bundleID ?? "none"
         if kind == .trashed {
+            Self.log.notice("\(bundleID, privacy: .public) went to the Trash: reported")
             handle.map { _ = close($0) }
             report(app, fileNumber: fileNumber, kind: .trashed)
             return
         }
+        Self.log.notice("\(bundleID, privacy: .public) left (\(String(describing: kind), privacy: .public)): following")
         followTasks[app.id]?.cancel()
         let current = generation
         let timing = timing
+        let installerActivity = installerActivity
         followTasks[app.id] = Task { [weak self] in
             defer { handle.map { _ = close($0) } }
             let clock = ContinuousClock()
             let departedAt = clock.now
             var deletedAt: ContinuousClock.Instant?
+            var sawInstaller = false
             while true {
                 try? await Task.sleep(for: timing.pollInterval)
                 guard !Task.isCancelled, let self, self.generation == current else { return }
@@ -416,21 +431,29 @@ final class ApplicationsFolderWatcher {
                 )
                 if kind == .deleted, deletedAt == nil { deletedAt = clock.now }
                 let now = clock.now
+                let installerActive = kind == .deleted && installerActivity()
+                if installerActive, !sawInstaller {
+                    sawInstaller = true
+                    Self.log.notice("\(bundleID, privacy: .public) deleted while an installer runs: waiting for it")
+                }
                 let decision = RemovedAppWatchPolicy.followDecision(
                     kind: kind,
                     appIsBack: self.isBack(app),
                     sinceDeparture: now - departedAt,
                     sinceDeleted: deletedAt.map { now - $0 },
                     sinceActivity: now - self.lastActivity,
+                    installerActive: installerActive,
                     timing: timing
                 )
                 switch decision {
                 case .keepFollowing:
                     continue
                 case .drop:
+                    Self.log.notice("\(bundleID, privacy: .public) dropped after \(String(describing: now - departedAt), privacy: .public): back, or only moved")
                     self.followTasks[app.id] = nil
                     return
                 case .report:
+                    Self.log.notice("\(bundleID, privacy: .public) reported (\(String(describing: kind), privacy: .public)) after \(String(describing: now - departedAt), privacy: .public), quiet for \(String(describing: now - self.lastActivity), privacy: .public)")
                     self.followTasks[app.id] = nil
                     self.report(app, fileNumber: fileNumber, kind: kind)
                     return
```

**File**: `purge/Services/RemovedAppMonitor.swift` (modified, +41/-3)
```diff
@@ -2,6 +2,7 @@ import AppKit
 import Combine
 import Foundation
 import ServiceManagement
+import os
 
 /// Offers a leftovers review when an app leaves the Applications folders outside
 /// Purge, usually a Finder drag to the Trash (issue #65).
@@ -22,6 +23,11 @@ import ServiceManagement
 final class RemovedAppMonitor: ObservableObject {
     static let shared = RemovedAppMonitor()
 
+    /// Each step of a review the watcher asked for, so a report of Purge
+    /// opening or staying open by itself can be traced (#464). Identifiers
+    /// are public; paths stay private.
+    private static let log = Logger(subsystem: "io.getpurge.app", category: "deleted-app-review")
+
     private enum UDKeys {
         static let isEnabled = "removedApps.offerLeftoverReview"
     }
@@ -587,6 +593,7 @@ final class RemovedAppMonitor: ObservableObject {
                 // it must not open that review a second time.
                 let stillPending = Set(RemovedAppHandoff.pending().map(\.path))
                 for entry in checked where stillPending.contains(entry.record.path) {
+                    Self.log.notice("Record for \(entry.record.bundleID, privacy: .public): \(entry.stillRemoved ? "still removed" : "not a removal", privacy: .public)")
                     if entry.stillRemoved {
                         self.enqueue(entry.record)
                     } else {
@@ -626,16 +633,24 @@ final class RemovedAppMonitor: ObservableObject {
         }
         // Keep the queue. Onboarding finishing or Full Disk Access being granted
         // calls back into here.
-        guard FirstRunGate.hasCompletedOnboarding else { return }
+        guard FirstRunGate.hasCompletedOnboarding else {
+            Self.log.notice("Review waits for onboarding")
+            return
+        }
         // Closing it runs the queue again (see `attach`).
-        guard !store.isLookDeeperPresented else { return }
+        guard !store.isLookDeeperPresented else {
+            Self.log.notice("Review waits for the access sheet")
+            return
+        }
         guard !store.isShowingReviewOrCleaning else {
+            Self.log.notice("Review waits for the window to be free")
             waitForWindow(in: store)
             return
         }
         if !store.hasFullDiskAccess {
             store.refreshPermission()
             guard store.hasFullDiskAccess else {
+                Self.log.notice("Review waits for Full Disk Access")
                 showWindowForAccess()
                 return
             }
@@ -651,6 +666,7 @@ final class RemovedAppMonitor: ObservableObject {
         Task {
             let context = await RemovedAppPresence.reviewContext(for: next.app, fileNumber: next.fileNumber)
             guard phase == .preparing, current?.app.id == next.app.id else { return }
+            Self.log.notice("Preparing review of \(next.app.bundleID ?? "none", privacy: .public), still removed: \(context.stillRemoved, privacy: .public)")
             guard context.stillRemoved,
                   let plan = await store.removedAppLeftoverPlan(
                       for: next.app,
@@ -659,6 +675,7 @@ final class RemovedAppMonitor: ObservableObject {
                   )
             else {
                 guard phase == .preparing, current?.app.id == next.app.id else { return }
+                Self.log.notice("Nothing to review for \(next.app.bundleID ?? "none", privacy: .public)")
                 finishReview()
                 return
             }
@@ -692,6 +709,7 @@ final class RemovedAppMonitor: ObservableObject {
         }
         guard !revealedForBlockedReview, !store.isAnyCleanInProgress, !Self.appWindowIsOnScreen else { return }
         revealedForBlockedReview = true
+        Self.log.notice("Showing the window for what blocks the review")
         // Closed again with the review once it is over, like a window opened for
         // the review itself.
         openedWindowForReview = true
@@ -704,6 +722,7 @@ final class RemovedAppMonitor: ObservableObject {
     }
 
     private func present(_ plan: RemovedAppLeftoverPlan, in store: PurgeStore) {
+        Self.log.notice("Showing review of \(plan.app.bundleID ?? "none", privacy: .public)")
         if !openedWindowForReview {
             openedWindowForReview = !Self.appWindowIsOnScreen
         }
@@ -761,6 +780,7 @@ final class RemovedAppMonitor: ObservableObject {
                 installedBundleIDs: installedBundleIDs
             )
             guard !returned.isEmpty else { return }
+            Self.log.notice("Withdrew \(returned.count, privacy: .public) review(s): the app is back; phase \(String(describing: self.phase), privacy: .public)")
             queue.removeAll { returned.contains($0.app.id) }
             returned.forEach { RemovedAppHandoff.discard(path: $0) }
             if let current, returned.contains(current.app.id) {
@@ -773,6 +793,18 @@ final class RemovedAppMonitor: ObservableObject {
                 case .idle, .cleaning:
  
```

**File**: `purge/Services/RemovedAppWatchPolicy.swift` (modified, +54/-1)
```diff
@@ -45,6 +45,11 @@ nonisolated enum RemovedAppWatchPolicy {
         /// outside the roots being deleted, so it is polled; one `fcntl` and one
         /// `lstat` per check, only while a departure is being followed.
         var pollInterval: Duration
+        /// How long a deleted bundle waits while macOS's installer is running.
+        /// A package that removes the old copy first builds the new one in a
+        /// sandbox outside the roots, so the roots stay quiet until it moves in
+        /// (#464). Long enough for a large suite; past it, the usual rules apply.
+        var maxInstallerWait: Duration = .seconds(600)
 
         static let standard = FollowTiming(
             quietPeriod: .seconds(2),
@@ -62,13 +67,17 @@ nonisolated enum RemovedAppWatchPolicy {
 
     /// What to do with a departure that did not go straight to the Trash, at one
     /// check. `sinceDeleted` is how long the bundle has been known to be deleted
-    /// (nil while it still exists somewhere).
+    /// (nil while it still exists somewhere). `installerActive` is whether
+    /// macOS's installer is running (`installerIsRunning()`): a deletion waits
+    /// that out, since a package update removes the old copy before it moves
+    /// the new one in (#464).
     static func followDecision(
         kind: DepartureKind,
         appIsBack: Bool,
         sinceDeparture: Duration,
         sinceDeleted: Duration?,
         sinceActivity: Duration,
+        installerActive: Bool = false,
         timing: FollowTiming
     ) -> FollowDecision {
         // The update landed, or the app was put back: nothing was removed.
@@ -79,12 +88,56 @@ nonisolated enum RemovedAppWatchPolicy {
         case .movedElsewhere:
             return sinceDeparture >= timing.movedFollowWindow ? .drop : .keepFollowing
         case .deleted:
+            if installerActive, (sinceDeleted ?? .zero) < timing.maxInstallerWait { return .keepFollowing }
             if sinceActivity >= timing.quietPeriod { return .report }
             if let sinceDeleted, sinceDeleted >= timing.maxDeletedWait { return .report }
             return .keepFollowing
         }
     }
 
+    // MARK: Installer
+
+    /// Whether a sandbox folder's entries show a package install under way.
+    /// PackageKit builds each install in a `<UUID>.activeSandbox` folder and
+    /// removes it once the payload has moved into place.
+    static func installerSandboxIsActive(entries: [String]) -> Bool {
+        entries.contains { $0.hasSuffix(".activeSandbox") }
+    }
+
+    /// The folders PackageKit keeps its install sandboxes in: every
+    /// `.PKInstallSandboxManager*` folder under `/Library/InstallerSandboxes`
+    /// for installs to the whole Mac, and `PKInstallSandboxManager` in the
+    /// user's cache folder for installs to the home folder. Both can be listed
+    /// without any privilege.
+    static func installerSandboxFolders(
+        systemRoot: String = "/Library/InstallerSandboxes",
+        userCacheFolder: String? = userCacheFolder()
+    ) -> [String] {
+        let system = ((try? FileManager.default.contentsOfDirectory(atPath: systemRoot)) ?? [])
+            .filter { $0.hasPrefix(".PKInstallSandboxManager") }
+            .map { (systemRoot as NSString).appendingPathComponent($0) }
+        let user = userCacheFolder.map { [($0 as NSString).appendingPathComponent("PKInstallSandboxManager")] } ?? []
+        return system + user
+    }
+
+    /// Whether macOS's installer is running a package install right now. A
+    /// folder that cannot be listed counts as no install, so a Mac where these
+    /// cannot be read behaves as before.
+    static func installerIsRunning() -> Bool {
+        installerSandboxFolders().contains { folder in
+            installerSandboxIsActive(entries: (try? FileManager.default.contentsOfDirectory(atPath: folder)) ?? [])
+        }
+    }
+
+    /// `DARWIN_USER_CACHE_DIR`, the per-user folder under `/var/folders`.
+    private static func userCacheFolder() -> String? {
+        let length = confstr(_CS_DARWIN_USER_CACHE_DIR, nil, 0)
+        guard length > 0 else { return nil }
+        var buffer = [CChar](repeating: 0, count: length)
+        guard confstr(_CS_DARWIN_USER_CACHE_DIR, &buffer, length) > 0 else { return nil }
+        return String(cString: buffer)
+    }
+
     /// How long an unhandled removal record stays worth acting on. A record only
     /// waits when Purge cannot show it yet (onboarding, Full Disk Access), and a
     /// review about an app removed more than a week ago would read as a bug.
```

---

### Incident Patch 2: `27ef28bd` (2026-11-27)
**Commit Message**: fix: name ledger files by the Gregorian year (#461) (#466)

* fix: name ledger files by the Gregorian year (#461)

The ledger used Calendar.current for its file names, the History import
check and the year totals. On a Mac set to the Islamic calendar a clean
went to 1448.jsonl, and the import looked in 1447 to 1449, found nothing,
and copied all of History in a second time.

The store and CleanupYearTotals now take a time zone instead of a
calendar and always count in a Gregorian calendar in that zone, so no
caller can pass the user's calendar again.

At launch the store merges files an older build named by another
calendar. A file is stray when every clean in it is more than a year
from its name in Gregorian terms; a one-year gap is a time-zone change
and stays. Its cleans go into their Gregorian year file once each, and
the file is deleted only after every id in it reads back from there.

* fix: keep a stray file unless every clean in it is safely merged (#461)

Review fixes for the stray calendar-year merge.

- A History import in a Gregorian file no longer counts as holding a
  clean whose own line is in a stray file. The own line is copied, and
  loadYear and the year totals k

**File**: `PurgeTests/CleanupLedgerTests.swift` (modified, +243/-4)
```diff
@@ -13,6 +13,15 @@ struct CleanupLedgerTests {
         return calendar
     }
 
+    /// What the ledger is handed as the user's calendar in these tests. A Mac on
+    /// the Islamic calendar wrote `1448.jsonl` (#461), so every store and total
+    /// here fails if the ledger ever counts in the calendar it is given.
+    private static var islamicUTC: Calendar {
+        var calendar = Calendar(identifier: .islamicUmmAlQura)
+        calendar.timeZone = TimeZone(identifier: "UTC")!
+        return calendar
+    }
+
     private static func date(_ year: Int, _ month: Int, _ day: Int) -> Date {
         utc.date(from: DateComponents(year: year, month: month, day: day, hour: 12))!
     }
@@ -21,7 +30,7 @@ struct CleanupLedgerTests {
         CleanupLedgerStore(
             directory: directory,
             homePath: home,
-            calendar: utc,
+            calendar: islamicUTC,
             resolveBundleID: { ["company.thebrowser.dia": "Dia", "ru.keepcoder.Telegram": "Telegram"][$0] }
         )
     }
@@ -391,6 +400,236 @@ struct CleanupLedgerTests {
         #expect(store.sessions(inYear: 2026).isEmpty)
     }
 
+    // MARK: - Gregorian years (#461)
+
+    private static func ledgerSession(
+        id: UUID = UUID(),
+        _ date: Date,
+        bytes: Int64 = 10,
+        removedDirectly: Int64 = 0,
+        imported: Bool = false
+    ) -> CleanupLedgerSession {
+        CleanupLedgerSession(
+            id: id,
+            date: date,
+            trigger: .manual,
+            source: .clean,
+            bytesMovedToTrash: bytes,
+            bytesRemovedDirectly: removedDirectly,
+            bytesReclaimedOnVolume: nil,
+            skippedForSafetyCount: 0,
+            failedCount: 0,
+            importedFromHistory: imported,
+            items: [CleanupLedgerItem(path: "~/.npm", bytes: bytes, label: "npm", movedToTrash: true)]
+        )
+    }
+
+    /// Writes ledger lines the way an older build did, under any file name.
+    private static func writeLedgerFile(
+        _ name: String,
+        _ sessions: [CleanupLedgerSession],
+        extraLines: [String] = [],
+        in directory: URL
+    ) throws {
+        try FileManager.default.createDirectory(at: directory, withIntermediateDirectories: true)
+        let encoder = JSONEncoder()
+        encoder.dateEncodingStrategy = .iso8601
+        var data = Data()
+        for session in sessions {
+            data.append(try encoder.encode(session))
+            data.append(UInt8(ascii: "\n"))
+        }
+        for line in extraLines {
+            data.append(Data(line.utf8))
+            data.append(UInt8(ascii: "\n"))
+        }
+        try data.write(to: directory.appendingPathComponent(name))
+    }
+
+    private static func jsonlFiles(in directory: URL) -> [String] {
+        ((try? FileManager.default.contentsOfDirectory(atPath: directory.path)) ?? [])
+            .filter { $0.hasSuffix(".jsonl") }
+            .sorted()
+    }
+
+    /// A Mac on the Islamic calendar wrote `1447.jsonl` and `1448.jsonl` before
+    /// #461, and copied History into them. Launch moves every clean into the
+    /// Gregorian file once, then removes the stray files.
+    @Test
+    func strayCalendarFilesMergeIntoTheirGregorianYear() async throws {
+        let directory = Self.tempDirectory()
+        defer { try? FileManager.default.removeItem(at: directory) }
+
+        let inBoth = UUID()
+        let inHistory = UUID()
+        let onlyInLedger = UUID()
+        try Self.writeLedgerFile("1447.jsonl", [
+            Self.ledgerSession(id: inBoth, Self.date(2026, 5, 20)),
+            Self.ledgerSession(id: onlyInLedger, Self.date(2026, 6, 1), bytes: 30),
+        ], in: directory)
+        try Self.writeLedgerFile("1448.jsonl", [
+            Self.ledgerSession(id: inBoth, Self.date(2026, 5, 20)),
+            Self.ledgerSession(id: inHistory, Self.date(2026, 7, 1), bytes: 20),
+        ], in: directory)
+
+        let store = Self.makeStore(directory)
+        let history = [Self.historyEntry(id: inHistory, Self.date(2026, 7, 1), [("/Users/me/.npm", 20)])]
+        await store.reconcile(with: Self.legacy(history, lifetime: 60)).value
+
+        #expect(Self.jsonlFiles(in: directory) == ["2026.jsonl"])
+        let ids = store.sessions(inYear: 2026).map(\.id)
+        #expect(ids.count == 3)
+        #expect(Set(ids) == [inBoth, inHistory, onlyInLedger])
+        // The History clean kept the ledger's own line, not a second import.
+        #expect(store.sessions(inYear: 2026).allSatisfy { !$0.importedFromHistory })
+
+        await store.reconcile(with: Self.legacy(history, lifetime: 60)).value
+        #expect(store.sessions(inYear: 2026).count == 3)
+        #expect(await store.yearTotals(2026).bytesCleared == 60)
+    }
+
+    /// A clean filed under the next year after a time-zone change is not stray.
+    @Test
+    func neighbourYearFileIsNotStray() async throws {
+        let directory = Self.tempDirectory()
+        d
```

**File**: `purge/Models/CleanupLedger.swift` (modified, +43/-5)
```diff
@@ -1,5 +1,21 @@
 import Foundation
 
+/// The calendar every ledger year, month and day is counted in (#461).
+///
+/// Always Gregorian, whatever calendar the Mac is set to. A Mac on the Islamic,
+/// Buddhist, Japanese, Persian or Hebrew calendar would otherwise file its cleans
+/// as `1448.jsonl` or `2569.jsonl` and split the year. Only the time zone is
+/// taken from the user's calendar, so a clean on New Year's Eve counts on the day
+/// the user saw it. Callers pass the user's calendar rather than a time zone, so
+/// tests can hand in an Islamic one and prove it is never used as is.
+nonisolated enum CleanupLedgerCalendar {
+    static func gregorian(from userCalendar: Calendar = .current) -> Calendar {
+        var calendar = Calendar(identifier: .gregorian)
+        calendar.timeZone = userCalendar.timeZone
+        return calendar
+    }
+}
+
 /// Which part of Purge a clean came from. Stored with every ledger session so a
 /// year's totals can be split by feature later.
 nonisolated enum CleanupSource: String, Codable, Hashable, CaseIterable {
@@ -57,6 +73,26 @@ nonisolated struct CleanupLedgerSession: Codable, Identifiable, Hashable {
     let items: [CleanupLedgerItem]
 
     var bytesCleared: Int64 { bytesMovedToTrash + bytesRemovedDirectly }
+
+    /// One line per clean, in the order first seen. When a clean has both its
+    /// own line and a History import of it, the own line wins: the import has no
+    /// direct-removal bytes, a guessed source, and labels derived from paths.
+    /// Both can exist after a stray calendar-year file is merged (#461).
+    nonisolated static func onePerClean(_ sessions: [CleanupLedgerSession]) -> [CleanupLedgerSession] {
+        var result: [CleanupLedgerSession] = []
+        var indexByID: [UUID: Int] = [:]
+        for session in sessions {
+            guard let index = indexByID[session.id] else {
+                indexByID[session.id] = result.count
+                result.append(session)
+                continue
+            }
+            if result[index].importedFromHistory, !session.importedFromHistory {
+                result[index] = session
+            }
+        }
+        return result
+    }
 }
 
 // MARK: - Baseline
@@ -106,7 +142,8 @@ nonisolated struct CleanupLedgerBaseline: Codable, Equatable {
     /// The untracked bytes that belong to `year`. Exact when the window sits in
     /// one year, which is always true for 2026. A window that crosses a new year
     /// is split by days and flagged as an estimate.
-    func untrackedBytes(inYear year: Int, calendar: Calendar) -> (bytes: Int64, isEstimate: Bool) {
+    func untrackedBytes(inYear year: Int, calendar userCalendar: Calendar) -> (bytes: Int64, isEstimate: Bool) {
+        let calendar = CleanupLedgerCalendar.gregorian(from: userCalendar)
         let window = untrackedWindow
         guard untrackedBytes > 0,
               let yearInterval = calendar.dateInterval(of: .year, for: calendar.date(
@@ -232,6 +269,7 @@ nonisolated struct CleanupYearTotals: Equatable {
         let bytes: Int64
     }
 
+    /// A Gregorian year, whatever calendar the Mac uses (#461).
     let year: Int
     /// The first clean on record for the year. When imported history is the
     /// oldest data, this is where the record starts, not January 1.
@@ -276,8 +314,9 @@ nonisolated struct CleanupYearTotals: Equatable {
         year: Int,
         sessions: [CleanupLedgerSession],
         baseline: CleanupLedgerBaseline? = nil,
-        calendar: Calendar = .current
+        calendar userCalendar: Calendar = .current
     ) -> CleanupYearTotals {
+        let calendar = CleanupLedgerCalendar.gregorian(from: userCalendar)
         var totals = CleanupYearTotals(year: year)
         if let baseline {
             let untracked = baseline.untrackedBytes(inYear: year, calendar: calendar)
@@ -290,9 +329,8 @@ nonisolated struct CleanupYearTotals: Equatable {
 
         // A clean can sit in a neighbouring year's file when the time zone changed
         // since it was written, so callers pass several files. Ids keep it single.
-        var seenIDs = Set<UUID>()
-        let ordered = sessions
-            .filter { calendar.component(.year, from: $0.date) == year && seenIDs.insert($0.id).inserted }
+        let ordered = CleanupLedgerSession
+            .onePerClean(sessions.filter { calendar.component(.year, from: $0.date) == year })
             .sorted { $0.date < $1.date }
 
         for session in ordered {
```

**File**: `purge/Services/CleanupLedgerStore.swift` (modified, +127/-18)
```diff
@@ -1,7 +1,7 @@
 import Foundation
 
 /// The permanent record of every clean, one JSON line per clean in a file per
-/// calendar year (`ledger/2026.jsonl`).
+/// Gregorian year (`ledger/2026.jsonl`), whatever calendar the Mac is set to.
 ///
 /// `CleanupHistoryStore` keeps only the last 100 cleans, which can be a few weeks
 /// for a heavy user, so it cannot answer "what did this year add up to". The
@@ -31,12 +31,14 @@ final class CleanupLedgerStore {
     init(
         directory: URL,
         homePath: String = FileManager.default.homeDirectoryForCurrentUser.path,
-        calendar: Calendar = .current,
+        calendar userCalendar: Calendar = .current,
         resolveBundleID: @escaping @Sendable (String) -> String? = { appDisplayName(forBundleID: $0) }
     ) {
         self.directory = directory
         self.homePath = homePath
-        self.calendar = calendar
+        // Never `Calendar.current`: on the Islamic calendar that named the file
+        // `1448.jsonl` and imported all of History into it a second time (#461).
+        self.calendar = CleanupLedgerCalendar.gregorian(from: userCalendar)
         self.resolveBundleID = resolveBundleID
     }
 
@@ -98,11 +100,12 @@ final class CleanupLedgerStore {
         var now = Date()
     }
 
-    /// Run at every launch. The first time, saves the baseline. Every time, copies
-    /// in History cleans the ledger lacks: all of them on first run, and after
-    /// that only cleans an older version made following a downgrade, or a ledger
-    /// write that failed. History lines share their id with the ledger, so nothing
-    /// is counted twice. Reading and naming run off the main thread.
+    /// Run at every launch. The first time, saves the baseline. Every time, moves
+    /// cleans out of files an older build named by the Mac's own calendar, then
+    /// copies in History cleans the ledger lacks: all of them on first run, and
+    /// after that only cleans an older version made following a downgrade, or a
+    /// ledger write that failed. History lines share their id with the ledger, so
+    /// nothing is counted twice. Reading and naming run off the main thread.
     @discardableResult
     func reconcile(with legacy: LegacyRecord) -> Task<Void, Never> {
         captureBaselineIfNeeded(legacy)
@@ -116,10 +119,21 @@ final class CleanupLedgerStore {
         let startGeneration = generation
         let task = Task { [weak self] in
             await previous?.value
+            let strays = await Self.strayFiles(in: directory, calendar: calendar)
+            guard let self, self.generation == startGeneration else { return }
+            if !strays.files.isEmpty {
+                self.append(strays.missing)
+                let merged = await Self.filesFullyMerged(strays.files, directory: directory, calendar: calendar)
+                guard self.generation == startGeneration else { return }
+                for file in merged {
+                    try? FileManager.default.removeItem(at: file)
+                }
+            }
+
             let missing = await Self.sessionsMissing(
                 from: snapshot, directory: directory, calendar: calendar, homePath: homePath, resolve: resolve
             )
-            guard let self, self.generation == startGeneration else { return }
+            guard self.generation == startGeneration else { return }
             self.append(missing)
         }
         pendingReconcile = task
@@ -241,11 +255,7 @@ final class CleanupLedgerStore {
         let candidates = snapshot.filter { $0.belongsInLedger && !$0.items.isEmpty }
         guard !candidates.isEmpty else { return [] }
 
-        let years = Set(candidates.flatMap { entry -> [Int] in
-            let year = calendar.component(.year, from: entry.date)
-            return [year - 1, year, year + 1]
-        })
-        let known = Set(years.flatMap { loadSessions(fileURL(forYear: $0, in: directory)) }.map(\.id))
+        let known = Set(gregorianSessions(near: candidates.map(\.date), directory: directory, calendar: calendar).map(\.id))
 
         // One lookup per bundle ID: History repeats the same folders clean after clean.
         var names: [String: String?] = [:]
@@ -262,6 +272,104 @@ final class CleanupLedgerStore {
             .map { importedSession($0, homePath: homePath, resolve: cachedResolve) }
     }
 
+    /// Every line in the year files that could hold a clean dated `dates`: each
+    /// date's year and the years either side, for time-zone changes.
+    nonisolated private static func gregorianSessions(
+        near dates: [Date],
+        directory: URL,
+        calendar: Calendar
+    ) -> [CleanupLedgerSession] {
+        let years = Set(dates.flatMap { date -> [Int] in
+            let year = calendar.component(.year, from: date)
+            return [year - 1, year, year + 1]
+        })
+        return years.flatMap { loadSessions(fileURL(forYear: $0, in: directory)) }
+    }
+
+    // MARK: - Files named b
```

---

### Incident Patch 3: `b0703385` (2026-11-28)
**Commit Message**: feat: find Xcode build folders outside DerivedData (#480) (#482)

* feat: find Xcode build folders outside DerivedData (#480)

xcodebuild -derivedDataPath puts build files wherever it is told, and Purge
only looked in ~/Library/Developer/Xcode/DerivedData. On the Mac this was
built on, ~/Developer held 113 such folders, about 88 GB.

A folder is known by what is inside it, never by its name: Xcode's
info.plist with an absolute WorkspacePath, real Build and Logs folders, and
no name Xcode doesn't make. A folder holding a log or anything else someone
put there is not offered. The walk covers the folders Dev Projects walks,
three levels down, never follows a link, and skips hidden folders, bundles,
archives, a project's own build output and ~/Library.

Each folder is its own Check First row in Dev Tools, named after the folder,
with the project it was built from and the date Xcode last used it. A row
whose project is gone says so. A folder a process has open, or a LaunchAgent
starts a program from, is left off the list, and FileDeleter checks both
again right before the move. evaluate allows a marked folder below home and
outside ~/Library, with every link resolved.

On this Mac the s

**File**: `.github/workflows/site-safety-page.yml` (modified, +2/-0)
```diff
@@ -22,6 +22,7 @@ on:
       - purge/Services/CursorAgentLeftoverScanPolicy.swift
       - purge/Services/AgentWorktreeScanPolicy.swift
       - purge/Services/GoModuleCacheScanPolicy.swift
+      - purge/Services/XcodeBuildFolderScanPolicy.swift
       - purge/PrivilegedHelper/MacOSInstallLeftovers.swift
       - purge/Resources/explanations.json
       - purge/Models/ProjectArtifactCatalog.swift
@@ -43,6 +44,7 @@ on:
       - purge/Services/CursorAgentLeftoverScanPolicy.swift
       - purge/Services/AgentWorktreeScanPolicy.swift
       - purge/Services/GoModuleCacheScanPolicy.swift
+      - purge/Services/XcodeBuildFolderScanPolicy.swift
       - purge/PrivilegedHelper/MacOSInstallLeftovers.swift
       - purge/Resources/explanations.json
       - purge/Models/ProjectArtifactCatalog.swift
```

**File**: `PurgeTests/XcodeBuildFolderGroupTests.swift` (added, +81/-0)
```diff
@@ -0,0 +1,81 @@
+import Foundation
+import Testing
+@testable import Purge
+
+/// The Xcode build folders card in Dev Tools (#480): its parts, the state of
+/// each checkbox, and what a click ticks.
+@Suite("Xcode build folders card")
+struct XcodeBuildFolderGroupTests {
+    private typealias Group = XcodeBuildFolderGroup
+
+    private func member(
+        _ id: String, _ part: Group.Part, selected: Bool = false, bytes: Int64 = 100
+    ) -> Group.Member {
+        Group.Member(id: id, bytes: bytes, isSelected: selected, part: part)
+    }
+
+    @Test("no folders, no card")
+    func emptyIsNil() {
+        #expect(Group(members: []) == nil)
+    }
+
+    @Test("parts hold their folders, gone first, and empty parts are left out")
+    func partsSplitByProject() throws {
+        let group = try #require(Group(members: [
+            member("a", .projectHere, bytes: 300),
+            member("b", .projectGone, bytes: 200),
+            member("c", .projectHere, bytes: 100),
+        ]))
+        #expect(group.parts == [.projectGone, .projectHere])
+        #expect(group.members(in: .projectGone).map(\.id) == ["b"])
+        #expect(group.members(in: .projectHere).map(\.id) == ["a", "c"])
+        #expect(group.bytes == 600)
+        #expect(group.bytes(in: .projectHere) == 400)
+
+        let onlyHere = try #require(Group(members: [member("a", .projectHere)]))
+        #expect(onlyHere.parts == [.projectHere])
+    }
+
+    @Test("the card's checkbox reads every folder, a part's only its own")
+    func triStates() throws {
+        let group = try #require(Group(members: [
+            member("gone1", .projectGone, selected: true),
+            member("gone2", .projectGone, selected: true),
+            member("here", .projectHere),
+        ]))
+        #expect(group.state == .mixed)
+        #expect(group.state(in: .projectGone) == .all)
+        #expect(group.state(in: .projectHere) == .none)
+    }
+
+    @Test("a part's checkbox ticks only that part, and clears it once all are ticked")
+    func partToggleStaysInPart() throws {
+        let none = try #require(Group(members: [
+            member("gone1", .projectGone),
+            member("gone2", .projectGone, selected: true),
+            member("here", .projectHere),
+        ]))
+        #expect(none.toggled(part: .projectGone) == Group.Change(select: ["gone1"]))
+
+        let all = try #require(Group(members: [
+            member("gone1", .projectGone, selected: true),
+            member("here", .projectHere),
+        ]))
+        #expect(all.toggled(part: .projectGone) == Group.Change(deselect: ["gone1"]))
+    }
+
+    @Test("the card's checkbox ticks every folder, then clears them all")
+    func cardToggle() throws {
+        let mixed = try #require(Group(members: [
+            member("gone", .projectGone, selected: true),
+            member("here", .projectHere),
+        ]))
+        #expect(mixed.toggled() == Group.Change(select: ["here"]))
+
+        let all = try #require(Group(members: [
+            member("gone", .projectGone, selected: true),
+            member("here", .projectHere, selected: true),
+        ]))
+        #expect(all.toggled() == Group.Change(deselect: ["gone", "here"]))
+    }
+}
```

**File**: `PurgeTests/XcodeBuildFolderTests.swift` (added, +579/-0)
```diff
@@ -0,0 +1,579 @@
+import Foundation
+import Testing
+@testable import Purge
+
+/// Xcode build folders outside DerivedData (#480). Every fixture is a
+/// throwaway home folder, laid out as `xcodebuild -derivedDataPath` lays one out.
+private enum Fixture {
+    typealias Policy = XcodeBuildFolderScanPolicy
+
+    static func makeHome() throws -> URL {
+        let url = FileManager.default.temporaryDirectory
+            .appendingPathComponent("purge-test-480-\(UUID().uuidString)", isDirectory: true)
+        try FileManager.default.createDirectory(at: url, withIntermediateDirectories: true)
+        return url.standardizedFileURL
+    }
+
+    static func infoPlist(workspace: String?, lastAccessed: Date? = Date(timeIntervalSince1970: 1_793_000_000)) throws -> Data {
+        var plist: [String: Any] = [:]
+        if let workspace { plist["WorkspacePath"] = workspace }
+        if let lastAccessed { plist["LastAccessedDate"] = lastAccessed }
+        return try PropertyListSerialization.data(fromPropertyList: plist, format: .xml, options: 0)
+    }
+
+    /// A build folder as Xcode 26 leaves one, at `relative` below `home`.
+    @discardableResult
+    static func buildFolder(
+        _ home: URL,
+        _ relative: String,
+        workspace: String? = nil,
+        extraFiles: [String] = []
+    ) throws -> URL {
+        let folder = home.appendingPathComponent(relative, isDirectory: true)
+        let fm = FileManager.default
+        for name in ["Build/Products/Debug", "Logs/Build", "ModuleCache.noindex", "Index.noindex", "SourcePackages"] {
+            try fm.createDirectory(at: folder.appendingPathComponent(name), withIntermediateDirectories: true)
+        }
+        try Data(repeating: 1, count: 4096).write(to: folder.appendingPathComponent("Build/Products/Debug/App"))
+        let workspacePath = workspace ?? home.appendingPathComponent("Developer/App/App.xcodeproj").path
+        try infoPlist(workspace: workspacePath).write(to: folder.appendingPathComponent("info.plist"))
+        for name in extraFiles {
+            try Data("x".utf8).write(to: folder.appendingPathComponent(name))
+        }
+        return folder.standardizedFileURL
+    }
+
+    static let noOpenFiles: OpenFileCheck.Lister = { "" }
+
+    static func walk(_ home: URL, access: ScanAccess = .full) -> [String] {
+        Policy.buildFolders(
+            in: Policy.searchRoots(home: home), home: home, access: access, lister: noOpenFiles
+        ).map(\.path)
+    }
+}
+
+@Suite("Xcode build folders outside DerivedData (#480)")
+struct XcodeBuildFolderTests {
+    typealias Policy = XcodeBuildFolderScanPolicy
+
+    // MARK: The mark
+
+    @Test("a folder xcodebuild made is known by what is in it, whatever its name")
+    func markReadsXcodesInfoPlist() throws {
+        let home = try Fixture.makeHome()
+        let folder = try Fixture.buildFolder(home, "Developer/dd-460.noindex")
+        let mark = try #require(Policy.mark(at: folder.path))
+        #expect(mark.workspacePath == home.appendingPathComponent("Developer/App/App.xcodeproj").path)
+        #expect(mark.lastAccessed == Date(timeIntervalSince1970: 1_793_000_000))
+    }
+
+    @Test("a folder holding anything Xcode doesn't make is not a build folder")
+    func extraFileRemovesTheMark() throws {
+        let home = try Fixture.makeHome()
+        let withLog = try Fixture.buildFolder(home, "Developer/a", extraFiles: ["test.log"])
+        let withResult = try Fixture.buildFolder(home, "Developer/b")
+        try FileManager.default.createDirectory(
+            at: withResult.appendingPathComponent("run.xcresult"), withIntermediateDirectories: true
+        )
+        #expect(Policy.mark(at: withLog.path) == nil)
+        #expect(Policy.mark(at: withResult.path) == nil)
+        // Finder's own file doesn't count.
+        let withDSStore = try Fixture.buildFolder(home, "Developer/c", extraFiles: [".DS_Store"])
+        #expect(Policy.mark(at: withDSStore.path) != nil)
+    }
+
+    @Test("no info.plist, no WorkspacePath, a relative path or no Build folder means no mark")
+    func incompleteFoldersHaveNoMark() throws {
+        let home = try Fixture.makeHome()
+        let fm = FileManager.default
+
+        let noPlist = try Fixture.buildFolder(home, "Developer/no-plist")
+        try fm.removeItem(at: noPlist.appendingPathComponent("info.plist"))
+        #expect(Policy.mark(at: noPlist.path) == nil)
+
+        let noWorkspace = try Fixture.buildFolder(home, "Developer/no-workspace")
+        try Fixture.infoPlist(workspace: nil).write(to: noWorkspace.appendingPathComponent("info.plist"))
+        #expect(Policy.mark(at: noWorkspace.path) == nil)
+
+        let relative = try Fixture.buildFolder(home, "Developer/relative")
+        try Fixture.infoPlist(workspace: "App.xcodeproj").write(to: relative.appendingPathComponent("info.plist"))
+        #expect(Policy.mark(at: relative.path) == nil)
+
+        let noBuild = try Fixture.buildFolder(home, "De
```

**File**: `README.ar.md` (modified, +1/-0)
```diff
@@ -80,6 +80,7 @@
 خمس مجموعات في عرض واحد:
 
 - **ذاكرة التخزين المؤقت العامة لأدوات المطوّرين**: Xcode (Derived Data وArchives وDeviceSupport)، وHomebrew، وnpm، وpnpm، وYarn، وCocoaPods، وGradle، وذاكرة pub المؤقتة لـ Dart وFlutter، وDocker Desktop، وVS Code، وCursor، وJetBrains، وCargo، وTerraform، وغيرها
+- **مجلدات بناء Xcode في أماكن أخرى**: ملفات البناء التي وضعها `xcodebuild -derivedDataPath` خارج مجلد Xcode نفسه. يتعرّف عليها Purge من ملف `info.plist` الخاص بـ Xcode داخلها، لا من اسمها أبدًا. لكل مجلد صف خاص به بعلامة «افحص أولًا» يذكر المشروع الذي بُني منه. لا يلمس Purge مجلدًا في أعلاه شيء لا يصنعه Xcode، أو يفتحه برنامج قيد التشغيل، أو يشغّل منه LaunchAgent برنامجًا
 - **أجهزة محاكاة iOS**: كل جهاز محاكاة متوقف عن العمل، بصف لكل منها. يُدرج جهاز المحاكاة قيد التشغيل كي تُحسب مساحته، لكن لا يمكن تحديده
 - **بيئات تشغيل المحاكاة**: صف لكل بيئة تشغيل يعدّها `simctl` قابلة للحذف
 - **مكوّنات Xcode**: Metal Toolchain الاختياري في Xcode (نحو 900 MB)، ويُزال بالأمر `xcodebuild -deleteComponent` عندما يذكر Xcode كامل أنه مثبّت
```

**File**: `README.md` (modified, +1/-0)
```diff
@@ -78,6 +78,7 @@ Scans `~/Library/Caches`, sandbox container caches (these need Full Disk Access)
 Five groups in one view:
 
 - **Global dev tool caches**: Xcode (Derived Data, Archives, DeviceSupport), Homebrew, npm, pnpm, Yarn, CocoaPods, Gradle, the Dart and Flutter pub cache, Docker Desktop, VS Code, Cursor, JetBrains, Cargo, Terraform, and more
+- **Xcode build folders elsewhere**: build files that `xcodebuild -derivedDataPath` put outside Xcode's own folder, found by Xcode's `info.plist` inside them, never by name. Each folder is its own Check First row naming the project it was built from. A folder holding anything at its top that Xcode doesn't make, one a running program has open, or one a LaunchAgent starts a program from is left alone
 - **iOS Simulators**: every simulator that is shut down, one row each. A running simulator is listed so its space is counted, but it can't be selected
 - **Simulator Runtimes**: one row per runtime that `simctl` reports as deletable
 - **Xcode Components**: Xcode's optional Metal Toolchain (about 900 MB), removed with `xcodebuild -deleteComponent` when a full Xcode lists it as installed
```

**File**: `README.ru.md` (modified, +1/-0)
```diff
@@ -78,6 +78,7 @@
 Пять разделов в одном окне:
 
 - **Общие кэши инструментов разработчика**: Xcode (Derived Data, Archives, DeviceSupport), Homebrew, npm, pnpm, Yarn, CocoaPods, Gradle, кэш pub для Dart и Flutter, Docker Desktop, VS Code, Cursor, JetBrains, Cargo, Terraform и другие
+- **Папки сборки Xcode в других местах**: файлы сборки, которые `xcodebuild -derivedDataPath` положил вне папки самого Xcode. Purge узнаёт их по `info.plist` Xcode внутри, а не по имени. Каждая папка идёт отдельной строкой «Сначала проверить» с названием проекта, из которого её собрали. Папку, где на верхнем уровне есть что-то, чего Xcode не создаёт, которую держит открытой запущенная программа или из которой LaunchAgent запускает программу, Purge не трогает
 - **Симуляторы iOS**: каждый выключенный симулятор, по строке на каждый. Запущенный симулятор тоже показан, чтобы его место было учтено, но выбрать его нельзя
 - **Среды выполнения симулятора**: по строке на каждую среду, которую `simctl` помечает как удаляемую
 - **Компоненты Xcode**: необязательный Metal Toolchain для Xcode (около 900 МБ); удаляется через `xcodebuild -deleteComponent`, когда полная версия Xcode показывает его как установленный
```

**File**: `README.uk.md` (modified, +1/-0)
```diff
@@ -81,6 +81,7 @@
 П'ять груп в одному вікні:
 
 - **Глобальні кеші інструментів розробника**: Xcode (Derived Data, Archives, DeviceSupport), Homebrew, npm, pnpm, Yarn, CocoaPods, Gradle, кеш pub для Dart і Flutter, Docker Desktop, VS Code, Cursor, JetBrains, Cargo, Terraform тощо
+- **Теки збірки Xcode в інших місцях**: файли збірки, які `xcodebuild -derivedDataPath` поклав поза текою самого Xcode. Purge розпізнає їх за `info.plist` Xcode всередині, а не за назвою. Кожна тека йде окремим рядком «Спершу перевірте» з назвою проєкту, з якого її зібрано. Теку, де на верхньому рівні є щось, чого Xcode не створює, яку тримає відкритою запущена програма або з якої LaunchAgent запускає програму, Purge не чіпає
 - **Симулятори iOS**: кожен вимкнений симулятор, по рядку на кожен. Запущений симулятор показано, щоб його місце врахувалося, але вибрати його не можна
 - **Середовища виконання симуляторів**: рядок для кожного середовища, яке `simctl` позначає як придатне до видалення
 - **Компоненти Xcode**: необов'язковий Metal Toolchain для Xcode (близько 900 МБ), який видаляється через `xcodebuild -deleteComponent`, коли повний Xcode показує його як встановлений
```

**File**: `README.zh-CN.md` (modified, +1/-0)
```diff
@@ -82,6 +82,7 @@
 一个视图中包含五个部分：
 
 - **全局开发工具缓存**：Xcode（Derived Data、Archives、DeviceSupport）、Homebrew、npm、pnpm、Yarn、CocoaPods、Gradle、Dart 和 Flutter 的 pub 缓存、Docker Desktop、VS Code、Cursor、JetBrains、Cargo、Terraform 等
+- **其他位置的 Xcode 构建文件夹**：`xcodebuild -derivedDataPath` 放在 Xcode 自己文件夹之外的构建文件。Purge 靠文件夹里 Xcode 的 `info.plist` 认出它们，从不靠名称。每个文件夹单独一行，标为“先检查”，并写明它是从哪个项目构建的。文件夹顶层有 Xcode 不会创建的东西、正被运行中的程序打开，或有 LaunchAgent 从中启动程序时，Purge 不会动它
 - **iOS 模拟器**：每个已关闭的模拟器各占一行。正在运行的模拟器也会列出，以便计入它占用的空间，但无法选中
 - **模拟器运行时**：`simctl` 标记为可删除的运行时，每个一行
 - **Xcode 组件**：Xcode 可选的 Metal 工具链（约 900 MB），在完整的 Xcode 列出它已安装时，通过 `xcodebuild -deleteComponent` 移除
```

#### Recent Merged Pull Requests:
- **PR #486** (2026-11-28): feat: show a simulator runtime's dyld cache size (#473) (@jithin-sabu)
- **PR #485** (2026-11-28): feat: offer Claude's Cowork VM disk as Check First (#468) (@jithin-sabu)
- **PR #484** (2026-11-28): perf: update one uninstaller row at a time (#457) (@jithin-sabu)
- **PR #482** (2026-11-28): feat: find Xcode build folders outside DerivedData (#480) (@jithin-sabu)
- **PR #481** (2026-11-28): feat: list VirtualBox and Tart VMs in Large Files (#475) (@jithin-sabu)
- **PR #479** (2026-11-28): feat: add a language picker in Settings (#465) (@jithin-sabu)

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

## X. stop the watcher opening Purge for apps an installer replaces

**RULE**:
When implementing operations in `PurgeTests/RemovedAppWatchPolicyTests.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in jithin-sabu/purge-app. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9ffe6fc8`: stop the watcher opening Purge for apps an installer replaces. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `PurgeTests/RemovedAppWatchPolicyTests.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
import os
    /// A package update removes the old copy, then builds the new one in a
    /// sandbox outside the roots, so the roots stay quiet. While the installer
    /// runs, a deletion waits for it, past both the quiet period and the cap
    /// (#464). Moves and Trash moves are not affected.
    @Test
    func aDeletionWaitsWhileAnInstallerRuns() {
        let timing = RemovedAppWatchPolicy.FollowTiming.standard
        func decide(
            _ kind: RemovedAppWatchPolicy.DepartureKind = .deleted,
            back: Bool = false,
            deleted: Duration,
            installer: Bool = true
        ) -> RemovedAppWatchPolicy.FollowDecision {
            RemovedAppWatchPolicy.followDecision(
                kind: kind,
                appIsBack: back,
                sinceDeparture: deleted,
                sinceDeleted: kind == .deleted ? deleted : nil,
                sinceActivity: deleted,
                installerActive: installer,
                timing: timing
            )
        }
        #expect(decide(deleted: .seconds(3)) == .keepFollowing)
        #expect(decide(deleted: .seconds(45)) == .keepFollowing)
        #expect(decide(deleted: timing.maxInstallerWai
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        let watcher = ApplicationsFolderWatcher(roots: [root], tracksDestinations: true, timing: timing)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9ffe6fc8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
