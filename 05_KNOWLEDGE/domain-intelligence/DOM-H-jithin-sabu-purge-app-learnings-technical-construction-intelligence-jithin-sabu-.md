# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: jithin-sabu-purge-app-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "jithin-sabu-purge-app-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T05:15:34.135Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-jithin-sabu-purge-app-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jithin-sabu-purge-app-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T05:15:34.135Z`  
> **Learning ID**: `LEARN-EVO-jithin-sabu-purge-app-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), F (Design Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from jithin-sabu-purge-app-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/jithin-sabu-purge-app-learnings.md`  
> **Source**: github ([https://github.com/jithin-sabu/purge-app](https://github.com/jithin-sabu/purge-app))  
> **Source Version**: `92d641bd`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T05:15:27.021Z  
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
> **Harvest Timestamp**: 2026-12-06T05:15:27.014Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `jithin-sabu/purge-app`
- **Description**: Free up your Mac. Safely. A free, open-source native Mac app that clears the cache and junk your Mac piles up on its own. Files go to the Trash by default, so you can put them back.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 2098 stars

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

### Incident Patch 1: `b9ee7e65` (2026-12-05)
**Commit Message**: fix: size the open folder first when Everything else is measured again (#527) (#531)

* fix: size the open folder first when Everything else is measured again (#527)

Measure again walked every root before it touched the folder on screen.
Someone who deleted a folder in Finder waited for the whole walk, about
7 to 9 seconds here, to see it go.

Now the open folders are sized again before the walk starts, the one on
screen first, and each shows its new tiles as soon as it lands. Once the
walk lands they are not sized a second time. A Stop during that sizing
starts no walk and closes no folder, because a stopped sizing returns
nothing and is no longer read as a folder that can't be read.

The landing code is shared with the sizing that runs after a walk.
Nothing here deletes anything.

Tests: 3254 passed, 0 failed (PurgeTests, without
FolderSizingConcurrencyTests).

* fix: stop waiting for a folder's sizing when it closes before the walk (#527)

The sizing before the walk was awaited inline, so going back up to the
whole map did not stop it. The walk waited for a sizing of a possibly
large folder, then threw the result away. Cancelling alone would not
help: the sizer can't stop partw

**File**: `PurgeTests/EverythingElseFolderTests.swift` (modified, +213/-19)
```diff
@@ -517,7 +517,7 @@ struct EverythingElseFolderStoreTests {
         #expect(try tile(store, "Work").bytes == 50 * gb)
         #expect(level.bytes == 50 * gb)
 
-        // Closing Work while the next walk sizes it again stops that sizing,
+        // Closing Work while the next walk sizes it again drops that sizing,
         // and its contents from the walk before go: reopening sizes it again.
         fake.everythingElseEvents = [
             .planned([root]),
@@ -538,10 +538,10 @@ struct EverythingElseFolderStoreTests {
         store.measureEverythingElseAgain()
         #expect(await eventually { fake.everythingElseFolderRequests.count == requestsBeforeHeld + 1 })
         store.closeEverythingElseFolders(keeping: 0)
-        #expect(store.everythingElseStaleContents.contains("\(base)/Work"))
         fake.holdsEverythingElseFolders = false
         fake.finishHeldEverythingElseFolders()
         #expect(await eventually { isIdle(store) })
+        #expect(store.everythingElseFolderContents["\(base)/Work"] == nil)
         store.openEverythingElseFolder(try tile(store, "Work"))
         #expect(await eventually { store.everythingElseOpenLevel() != nil })
         #expect(fake.everythingElseFolderRequests.count == requestsBeforeHeld + 2)
@@ -596,8 +596,9 @@ struct EverythingElseFolderStoreTests {
         }
         let renders = "\(base)/Work/Renders"
 
-        // A folder closed under one that stays open: Work is sized again, the
-        // sizing of Renders is thrown away, and Renders stays stale.
+        // A folder closed under one that stays open: Renders is sized first
+        // (#527), closed while held, so that sizing is thrown away; Work is
+        // sized after it, and Renders' old sizes go when the walk lands.
         store.openEverythingElseFolder(try tile(store, "Work"))
         #expect(await eventually { store.everythingElseOpenLevel() != nil })
         store.openEverythingElseFolder(try child(store.everythingElseOpenLevel(), "Renders"))
@@ -613,20 +614,23 @@ struct EverythingElseFolderStoreTests {
         var requests = fake.everythingElseFolderRequests.count
         store.measureEverythingElseAgain()
         #expect(await eventually { fake.everythingElseFolderRequests.count == requests + 1 })
+        #expect(fake.everythingElseFolderRequests.last?.path == renders)
         store.closeEverythingElseFolders(keeping: 1)
         fake.holdsEverythingElseFolders = false
         fake.finishHeldEverythingElseFolders()
         #expect(await eventually { isIdle(store) && !store.everythingElseStaleContents.contains("\(base)/Work") })
-        #expect(store.everythingElseStaleContents.contains(renders))
+        #expect(fake.everythingElseFolderRequests.count == requests + 2)
+        #expect(store.everythingElseFolderContents[renders] == nil)
         requests = fake.everythingElseFolderRequests.count
         store.openEverythingElseFolder(try child(store.everythingElseOpenLevel(), "Renders"))
         #expect(await eventually { store.everythingElseOpenFolders.count == 2 && !store.everythingElseStaleContents.contains(renders) })
         #expect(fake.everythingElseFolderRequests.count == requests + 1)
         #expect(store.everythingElseFolderContents[renders]?.folders.first?.bytes == 45 * gb)
         store.closeEverythingElseFolders(keeping: 0)
 
-        // A new walk starts while the sizing runs, and is stopped: Work, still
-        // open, is sized again against the figures back on screen.
+        // Work is sized again before a walk (#527), and the walk is stopped:
+        // Work keeps its new tiles, the map keeps the walk it showed, and Work
+        // is not sized a third time.
         store.openEverythingElseFolder(try tile(store, "Work"))
         #expect(await eventually { store.everythingElseOpenLevel() != nil })
         fake.everythingElseEvents = walk(work: 48)
@@ -637,24 +641,27 @@ struct EverythingElseFolderStoreTests {
             looseFileBytes: 8 * gb
         )
         fake.holdsEverythingElseFolders = true
+        fake.holdsEverythingElse = true
         requests = fake.everythingElseFolderRequests.count
+        let walks = fake.everythingElseAccesses.count
         store.measureEverythingElseAgain()
         #expect(await eventually { fake.everythingElseFolderRequests.count == requests + 1 })
-        fake.holdsEverythingElse = true
-        store.measureEverythingElseAgain()
-        #expect(await eventually { store.scanQueue.active == .everythingElse })
         fake.holdsEverythingElseFolders = false
-        store.stopEverythingElse()
         fake.finishHeldEverythingElseFolders()
-        #expect(await eventually { isIdle(store) && !store.everythingElseStaleContents.contains("\(base)/Work") })
-        #expect(fake.everythingElseFolderRequests.count == requests + 2)
+        #expect(await eventually { fake.everythingElseAccesses.count == walks + 1 })
+        store.stopEverythingElse()
+        fake.holdsEverythingElse = false
+        f
```

**File**: `PurgeTests/EverythingElseNoDeleteTests.swift` (modified, +3/-0)
```diff
@@ -25,6 +25,7 @@ struct EverythingElseNoDeleteTests {
         "purge/Models/EverythingElseFolderHint.swift",
         "purge/Models/EverythingElseFolderContents.swift",
         "purge/Services/EverythingElseFolderSizer.swift",
+        "purge/Services/EverythingElsePreSizing.swift",
         "purge/Models/TreemapLayout.swift",
         "purge/Models/SavedEverythingElse.swift",
         "purge/Models/SoundLibraryFolders.swift"
@@ -124,6 +125,8 @@ struct EverythingElseNoDeleteTests {
             "everythingElseOpenLevel",
             "sizeEverythingElseFolder",
             "resizeEverythingElseFolders",
+            "resizeOpenEverythingElseFoldersFirst",
+            "landResizedEverythingElseFolders",
             "cancelEverythingElseFolderSizing",
             "everythingElseLevel",
             "showPendingEverythingElseFolders",
```

**File**: `purge/Services/EverythingElsePreSizing.swift` (added, +50/-0)
```diff
@@ -0,0 +1,50 @@
+import Foundation
+
+/// One open folder sized again before an Everything else walk (#527), which
+/// the walk waits for. Closing the folder, or stopping the walk, ends the
+/// wait at once. The sizer can't stop partway through a big folder, so the
+/// sizing is cancelled and left to finish on its own, and its result is
+/// dropped. Reads only: nothing here changes a file.
+final class EverythingElsePreSizing {
+    enum Outcome {
+        /// The sizing finished. Nil contents: the folder can't be read.
+        case sized(EverythingElseFolderContents?)
+        /// The folder closed, or the walk stopped, before the sizing finished.
+        case abandoned
+    }
+
+    /// The folder being sized, by normalized path.
+    let path: String
+    private var continuation: CheckedContinuation<Outcome, Never>?
+    private var sizing: Task<Void, Never>?
+    private var isAbandoned = false
+
+    init(path: String) {
+        self.path = path
+    }
+
+    /// Runs `size` and waits for it, or until `abandon()`.
+    func run(_ size: @escaping @Sendable () async -> EverythingElseFolderContents?) async -> Outcome {
+        if isAbandoned { return .abandoned }
+        return await withCheckedContinuation { continuation in
+            self.continuation = continuation
+            sizing = Task { [weak self] in
+                let contents = await size()
+                self?.finish(.sized(contents))
+            }
+        }
+    }
+
+    /// Stops waiting. The sizing is cancelled, and its result, if it still
+    /// comes, goes nowhere.
+    func abandon() {
+        isAbandoned = true
+        sizing?.cancel()
+        finish(.abandoned)
+    }
+
+    private func finish(_ outcome: Outcome) {
+        continuation?.resume(returning: outcome)
+        continuation = nil
+    }
+}
```

**File**: `purge/Services/PurgeStore+EverythingElse.swift` (modified, +114/-34)
```diff
@@ -107,6 +107,11 @@ extension PurgeStore {
     /// stays usable, and the new figures replace it in one step when the walk
     /// is done. A walk of a big home folder reads millions of entries and takes
     /// longer than anyone should wait for a page to open.
+    ///
+    /// Folders open on that map are sized again before the walk starts, the
+    /// one on screen first, and each shows its new tiles as soon as it is
+    /// sized (#527). Someone who deleted a folder inside the one they are
+    /// looking at sees it go in seconds, not after the whole walk.
     func measureEverythingElse() async {
         refreshPermission()
         everythingElseMeasureGeneration += 1
@@ -141,10 +146,20 @@ extension PurgeStore {
                 everythingElseRefreshProgress = nil
             }
         }
+        // Sized again before the walk, so not again once it lands.
+        var sizedBeforeWalk: Set<String> = []
+        if previous != nil {
+            sizedBeforeWalk = await resizeOpenEverythingElseFoldersFirst(generation: generation, access: access)
+            guard everythingElseMeasureGeneration == generation else { return }
+        }
 
         // What the other tabs measured this session: the walk counts it without
         // reading it again, and the breakdown takes it back out as before.
-        for await event in scanSources.everythingElse(access, sizesMeasuredByOtherTabs()) {
+        // Stopped while the open folders were sized, the walk never starts.
+        let events = Task.isCancelled
+            ? AsyncStream { $0.finish() }
+            : scanSources.everythingElse(access, sizesMeasuredByOtherTabs())
+        for await event in events {
             guard everythingElseMeasureGeneration == generation else { return }
             guard !Task.isCancelled else { break }
             measurement.apply(event)
@@ -186,18 +201,23 @@ extension PurgeStore {
         everythingElseMeasurementRevision &+= 1
         if previous != nil {
             // Folders opened while the walk ran, or waiting to open, stay open,
-            // claimed against the new figures, and are sized again so their
-            // tiles add up to the new ones. Any other folder is sized again when
-            // next opened.
+            // claimed against the new figures. Those with contents from
+            // before the walk are sized again so their tiles add up to the new
+            // ones. A folder still on its first sizing is not: that sizing ran
+            // during the walk, as it did before #527. Nor is a folder sized
+            // just before this walk. Any other folder is sized again when next
+            // opened.
             let openFolders = everythingElseOpenFolders + everythingElsePendingFolders
             let openPaths = Set(openFolders.map { OverviewSizedItem.normalized($0.path) })
             everythingElseFolderContents = everythingElseFolderContents.filter { openPaths.contains($0.key) }
-            // What is kept was sized against the walk before.
-            everythingElseStaleContents = Set(everythingElseFolderContents.keys)
+            // The rest of what is kept was sized against the walk before.
+            everythingElseStaleContents = Set(everythingElseFolderContents.keys).subtracting(sizedBeforeWalk)
             everythingElseOpenableCache = [:]
             everythingElseFolderContentsRevision &+= 1
             everythingElseRefreshLandedCount &+= 1
-            resizeEverythingElseFolders(openFolders.filter { everythingElseFolderContents[OverviewSizedItem.normalized($0.path)] != nil })
+            resizeEverythingElseFolders(openFolders.filter {
+                everythingElseStaleContents.contains(OverviewSizedItem.normalized($0.path))
+            })
         }
         if let saved = SavedEverythingElse(measurement) {
             lastScanStore?.saveEverythingElse(saved)
@@ -338,6 +358,11 @@ extension PurgeStore {
            !everythingElseOpenFolders.contains(where: { OverviewSizedItem.normalized($0.path) == sizing.path }) {
             cancelEverythingElseFolderSizing()
         }
+        // A folder sized before a walk that closes: the walk stops waiting.
+        if let preSizing = everythingElsePreSizing,
+           !everythingElseOpenFolders.contains(where: { OverviewSizedItem.normalized($0.path) == preSizing.path }) {
+            preSizing.abandon()
+        }
     }
 
     /// The tiles for the folder open now, or nil on the whole map and while its
@@ -494,36 +519,91 @@ extension PurgeStore {
             }
             guard let self, !Task.isCancelled, self.everythingElseMeasureGeneration == generation else { return }
             self.everythingElseResizeTask = nil
-            if let index = self.everythingElseOpenFolders.firstIndex(where: {
-                unreadable.contains(OverviewSizedItem.normalized($0.path))
-            }) {
-                self.closeEverythingElseFolders(keeping: index)
-            } else if self.everythingEl
```

**File**: `purge/Services/PurgeStore.swift` (modified, +3/-0)
```diff
@@ -631,6 +631,9 @@ final class PurgeStore: ObservableObject {
     /// Sizes the open folders again after a walk lands behind them. A new walk
     /// or closing every folder stops it.
     var everythingElseResizeTask: Task<Void, Never>?
+    /// The open folder sized again before a walk starts (#527). Closing that
+    /// folder ends the walk's wait for it.
+    var everythingElsePreSizing: EverythingElsePreSizing?
     /// Folders whose contents in `everythingElseFolderContents` are from the
     /// walk before the one on screen, by normalized path. Opening one sizes it
     /// again; sizing it takes it off. However a sizing was stopped (a folder
```

---

### Incident Patch 2: `05b45bc6` (2026-12-05)
**Commit Message**: feat: find Grok Build worktrees (#528) (#529)

* feat: find Grok Build worktrees (#528)

Grok Build's terminal app keeps session worktrees in ~/.grok/worktrees/<repo>/<name>. Purge now looks there for orphaned worktrees, with the same rules as the other tools: listed only once the repository no longer lists them, never while a process works inside or Git holds a lock, and always Check First.

Grok's worktrees.db, plugin cache and settings sit next to that folder and are never found or allowed. Full unit suite: 3260 passed, 0 failed.

* test: refuse agent worktrees reached through a linked tool folder (#528)

A dotfiles setup can make ~/.grok, or a tool's worktree root, a link. The scan walk follows it, so the path rule and the last check before the Trash must refuse every leaf behind it. The new test links the tool folder, the root and a group for every tool in a throwaway home, with an unlinked control that passes.

* fix: check an orphaned agent worktree is unused right before its move (#528)

The scan skips an orphaned worktree a process works in, a Cursor window has open, or Git has locked, but the move only checked the path and that Git no longer lists it. Something arriving b

**File**: `PurgeTests/AgentWorktreeScanPolicyTests.swift` (modified, +164/-0)
```diff
@@ -38,12 +38,14 @@ struct AgentWorktreeScanPolicyTests {
         try orphan(at: home.appendingPathComponent(".codex/worktrees/1f2e/app"))
         try orphan(at: home.appendingPathComponent("conductor/workspaces/app/lisbon"))
         try orphan(at: home.appendingPathComponent(".t3/worktrees/app/feature"))
+        try orphan(at: home.appendingPathComponent(".grok/worktrees/app/feat"))
         let project = home.appendingPathComponent("Documents/app", isDirectory: true)
         try orphan(at: project.appendingPathComponent(".claude/worktrees/brave-turing"))
 
         #expect(found(home, projects: [project]).sorted() == [
             ".codex/worktrees/1f2e/app",
             ".cursor/worktrees/app/abc",
+            ".grok/worktrees/app/feat",
             ".t3/worktrees/app/feature",
             "Documents/app/.claude/worktrees/brave-turing",
             "conductor/workspaces/app/lisbon"
@@ -78,6 +80,23 @@ struct AgentWorktreeScanPolicyTests {
         #expect(found(home).isEmpty)
     }
 
+    /// Grok keeps its worktree list in `~/.grok/worktrees.db`, next to the root, and
+    /// real Git checkouts in its plugin cache. Only `~/.grok/worktrees` is walked.
+    @Test
+    func groksOwnFilesBesideItsWorktreesAreNeverFound() throws {
+        let fm = FileManager.default
+        let home = try makeHome()
+        defer { try? fm.removeItem(at: home) }
+        let grok = home.appendingPathComponent(".grok", isDirectory: true)
+        try fm.createDirectory(at: grok, withIntermediateDirectories: true)
+        try Data().write(to: grok.appendingPathComponent("worktrees.db"))
+        try orphan(at: grok.appendingPathComponent("marketplace-cache/c6b314fa"))
+        try orphan(at: grok.appendingPathComponent("sessions/app/abc"))
+        try orphan(at: grok.appendingPathComponent("worktrees/app/feat"))
+
+        #expect(found(home) == [".grok/worktrees/app/feat"])
+    }
+
     @Test
     func groupingFoldersAreNeverLeaves() throws {
         let home = try makeHome()
@@ -152,6 +171,80 @@ struct AgentWorktreeScanPolicyTests {
         #expect(found(home).isEmpty)
     }
 
+    /// The scan's in-use check runs again right before the move (#528): a process,
+    /// a Cursor window or an unreadable process list arriving after the scan keeps
+    /// the worktree out of the Trash. The home is resolved because the temp folder
+    /// sits behind the `/var` link.
+    @Test
+    func theMoveCheckReadsTheInUseStateAgain() throws {
+        let home = try makeHome().resolvingSymlinksInPath()
+        defer { try? FileManager.default.removeItem(at: home) }
+        let leaf = try orphan(at: home.appendingPathComponent(".grok/worktrees/app/feat"))
+        let passes = { (live: AgentWorktreeScanPolicy.LiveContext) in
+            AgentWorktreeScanPolicy.passesImmediateTrashBoundary(leaf, home: home, live: live)
+        }
+        #expect(passes(idle))
+
+        var working = idle
+        working.processWorkingDirectories = [leaf.appendingPathComponent("src").path]
+        #expect(!passes(working))
+
+        var unreadable = idle
+        unreadable.processWorkingDirectories = nil
+        #expect(!passes(unreadable))
+
+        var openInCursor = idle
+        openInCursor.openWorkspacePaths = [leaf.path]
+        #expect(!passes(openInCursor))
+    }
+
+    /// A Git lock that appears after the scan keeps the worktree out of the Trash.
+    /// The leaf's admin folder names another checkout, so it reads as orphaned and
+    /// the lock is the only thing in the way.
+    @Test
+    func aGitLockAfterTheScanFailsTheMoveCheck() throws {
+        let fm = FileManager.default
+        let home = try makeHome().resolvingSymlinksInPath()
+        defer { try? fm.removeItem(at: home) }
+        let leaf = home.appendingPathComponent(".grok/worktrees/app/feat", isDirectory: true)
+        let adminDir = home.appendingPathComponent("repo/.git/worktrees/feat", isDirectory: true)
+        let other = home.appendingPathComponent("other", isDirectory: true)
+        try fm.createDirectory(at: leaf, withIntermediateDirectories: true)
+        try fm.createDirectory(at: adminDir, withIntermediateDirectories: true)
+        try fm.createDirectory(at: other, withIntermediateDirectories: true)
+        try Data().write(to: other.appendingPathComponent(".git"))
+        try "\(other.path)/.git\n".write(to: adminDir.appendingPathComponent("gitdir"), atomically: true, encoding: .utf8)
+        try "gitdir: \(adminDir.path)\n".write(to: leaf.appendingPathComponent(".git"), atomically: true, encoding: .utf8)
+        #expect(AgentWorktreeScanPolicy.passesImmediateTrashBoundary(leaf, home: home, live: idle))
+
+        try Data().write(to: adminDir.appendingPathComponent("index.lock"))
+        #expect(!AgentWorktreeScanPolicy.passesImmediateTrashBoundary(leaf, home: home, live: idle))
+    }
+
+    /// `FileDeleter` asks the agent worktree check once before sizing and again in
+    /// its last move check, after sizing (#5
```

**File**: `docs/features.md` (modified, +1/-1)
```diff
@@ -48,7 +48,7 @@ In **Settings → Cleaning**, choose **Projects count as stale after** (1 month
 
 Developer projects also come from the folders and drives you add under **Settings → Other folders to scan**. Projects found outside your home folder are always Check First, so Clean Safe Items and scheduled cleans never take them. A folder you add inside your home folder keeps the usual rules. Without Full Disk Access, only added folders inside your home folder are searched.
 
-Git worktrees made by AI coding tools (Cursor, Codex, Conductor, T3 Code, and Claude Code) appear under **Orphaned Git Worktrees** only once their repository no longer lists them. A worktree Git still lists never appears there however old it is. It can appear under **Finished Git worktrees** instead, but only once everything in it is already in the default branch, and never while a terminal or agent is working inside it.
+Git worktrees made by AI coding tools (Cursor, Codex, Conductor, T3 Code, Grok Build, and Claude Code) appear under **Orphaned Git Worktrees** only once their repository no longer lists them. A worktree Git still lists never appears there however old it is. It can appear under **Finished Git worktrees** instead, but only once everything in it is already in the default branch, and never while a terminal or agent is working inside it.
 
 ## Large Files
 
```

**File**: `purge/Services/AgentWorktreeScanPolicy.swift` (modified, +28/-7)
```diff
@@ -18,7 +18,8 @@ nonisolated enum AgentWorktreeScanPolicy {
         ".cursor/worktrees",    // Cursor
         ".codex/worktrees",     // Codex app
         "conductor/workspaces", // Conductor
-        ".t3/worktrees"         // T3 Code
+        ".t3/worktrees",        // T3 Code
+        ".grok/worktrees"       // Grok Build's terminal app (#528)
     ]
 
     /// Claude Code puts them inside the project: `<project>/.claude/worktrees/<name>`.
@@ -160,21 +161,41 @@ nonisolated enum AgentWorktreeScanPolicy {
         return !name.isEmpty && !name.contains("/")
     }
 
-    /// The last check before Trash: the path shape, and the repository still not
-    /// listing the folder. A checkout its repository lists fails here, even if the
-    /// repository took it back after the scan; it can go only as a finished
-    /// worktree (#483), which `FinishedWorktreeScanPolicy` checks before the move.
+    /// The last check before Trash: the path shape, the repository still not
+    /// listing the folder, and nothing using it now. A checkout its repository
+    /// lists fails here, even if the repository took it back after the scan; it
+    /// can go only as a finished worktree (#483), which `FinishedWorktreeScanPolicy`
+    /// checks before the move. The scan's in-use check is read again, because a
+    /// process, a Cursor window or a Git lock can arrive between the scan and the
+    /// move (#528). `live` is for tests; nil reads the Mac as it is.
     static func passesImmediateTrashBoundary(
         _ url: URL,
-        home: URL = FileManager.default.homeDirectoryForCurrentUser
+        home: URL = FileManager.default.homeDirectoryForCurrentUser,
+        live: LiveContext? = nil
     ) -> Bool {
         let path = url.standardizedFileURL.path
         let homePath = home.standardizedFileURL.path
         guard isWhitelistedHomeRootPath(path, home: homePath)
                 || isWhitelistedProjectWorktreePath(path, home: homePath) else {
             return false
         }
-        return GitWorktreeRegistration.state(of: URL(fileURLWithPath: path, isDirectory: true)) == .orphaned
+        let worktree = URL(fileURLWithPath: path, isDirectory: true)
+        guard GitWorktreeRegistration.state(of: worktree) == .orphaned else { return false }
+        return !isLive(worktree, live: live ?? .current(home: home))
+    }
+
+    /// The part of `FileDeleter`'s move check that is this policy's, run again
+    /// right before the move, after sizing, which can take a while (#528). A path
+    /// shaped like an agent worktree must pass `passesImmediateTrashBoundary`,
+    /// unless git lists it: a finished worktree (#483) has its own check. Any
+    /// other path is not this policy's and passes.
+    static func passesMoveCheck(_ url: URL, home: String, live: LiveContext? = nil) -> Bool {
+        let homeURL = URL(fileURLWithPath: home, isDirectory: true)
+        guard looksLikeAgentWorktreePath(url, home: homeURL),
+              !FinishedWorktreeScanPolicy.isRegisteredWorktree(url) else {
+            return true
+        }
+        return passesImmediateTrashBoundary(url, home: homeURL, live: live)
     }
 
     // MARK: - Layout
```

**File**: `purge/Services/DeletionSafetyPolicy.swift` (modified, +2/-2)
```diff
@@ -2065,8 +2065,8 @@ enum DeletionSafetyPolicy {
             return .allow
         }
         // Agent worktree leaves under the tools' own home folders (Cursor, Codex,
-        // Conductor, T3 Code). Whether one is orphaned is a scan and trash-time
-        // check; this only proves the path is that kind of folder.
+        // Conductor, T3 Code, Grok Build). Whether one is orphaned is a scan and
+        // trash-time check; this only proves the path is that kind of folder.
         if AgentWorktreeScanPolicy.isWhitelistedHomeRootPath(path, home: home) {
             return .allow
         }
```

**File**: `purge/Services/FileDeleter.swift` (modified, +4/-1)
```diff
@@ -248,7 +248,8 @@ nonisolated final class FileDeleter: Sendable {
 
     /// The move check every real clean uses: nvm's rules, then Vite+'s, then
     /// rustup's, then uv's, then pyenv's, then an Android build-tools or platform version's (#467),
-    /// then an Xcode build folder's (#480), then a finished worktree's (#483), then Claude's Cowork VM disk's (#468), then a browser
+    /// then an Xcode build folder's (#480), then a finished worktree's (#483), then an orphaned agent
+    /// worktree's (#528), then Claude's Cowork VM disk's (#468), then a browser
     /// cache's shape (#440). Tests pass a throwaway home and fake reads to prove each part runs.
     static func defaultImmediateMoveCheck(
         home: String = FileManager.default.homeDirectoryForCurrentUser.standardizedFileURL.path,
@@ -259,6 +260,7 @@ nonisolated final class FileDeleter: Sendable {
         pyenv: PyenvPythonVersionPolicy.Context? = nil,
         androidSDKVersions: AndroidSDKVersionPolicy.Context? = nil,
         openFiles: @escaping OpenFileCheck.Lister = OpenFileCheck.liveListing,
+        agentWorktreeLive: AgentWorktreeScanPolicy.LiveContext? = nil,
         coworkVMImage: CoworkVMImageScanPolicy.Context? = nil
     ) -> @Sendable (URL) -> Bool {
         { url in
@@ -270,6 +272,7 @@ nonisolated final class FileDeleter: Sendable {
                 && AndroidSDKVersionPolicy.passesImmediateTrashBoundary(url, home: home, context: androidSDKVersions)
                 && XcodeBuildFolderScanPolicy.passesImmediateTrashBoundary(url, home: home, lister: openFiles)
                 && FinishedWorktreeScanPolicy.passesImmediateTrashBoundary(url, home: home, lister: openFiles)
+                && AgentWorktreeScanPolicy.passesMoveCheck(url, home: home, live: agentWorktreeLive)
                 && CoworkVMImageScanPolicy.passesImmediateTrashBoundary(url, home: home, context: coworkVMImage)
                 && SafetyTierList.passesChromiumShapeBoundary(url, home: home)
         }
```

---

### Incident Patch 3: `e105c623` (2026-12-05)
**Commit Message**: fix: add pt-BR text for the startup items strings (#532)

pt-BR (#517) and startup items (#525) merged back to back, and #525's 22 new strings had no pt-BR text, so the translation check failed on main and on every open PR. This adds them, using the terms the pt-BR file already uses (Lixo, Itens de Início, Reinicie o Mac). The translation check, its 7 tests, the design lint and the repo weight check pass.

**File**: `purge/pt-BR.lproj/Localizable.strings` (modified, +24/-0)
```diff
@@ -1677,3 +1677,27 @@
 "App updates" = "Atualizações de apps";
 
 "The picture could not be made." = "Não foi possível criar a imagem.";
+
+/* Startup items and helper tools left after an uninstall (#462) */
+"Helper Tools" = "Ferramentas Auxiliares";
+"Startup items that run the app" = "Itens de início que executam o app";
+"Startup items listed under the app, check each one" = "Itens de início listados sob o app, verifique cada um";
+"Helper tools that run as root, check each one" = "Ferramentas auxiliares que rodam como root, verifique cada uma";
+"Startup items whose program is gone" = "Itens de início cujo programa não existe mais";
+"Startup items whose apps are gone" = "Itens de início cujos apps não existem mais";
+"Starts a program inside this app" = "Inicia um programa dentro deste app";
+"Listed under this app, but runs a program outside it" = "Listado sob este app, mas executa um programa fora dele";
+"Runs as root for a startup item of this app" = "Roda como root para um item de início deste app";
+"Starts a program that is no longer on this Mac" = "Inicia um programa que não está mais neste Mac";
+"Names only apps that are no longer on this Mac" = "Cita apenas apps que não estão mais neste Mac";
+"A startup item that runs part of %@ in the background. It stops working once the app is gone." = "Um item de início que executa parte de %@ em segundo plano. Ele para de funcionar quando o app sai do Mac.";
+"Reinstalling %@ puts it back." = "Reinstalar %@ o traz de volta.";
+"A startup item that macOS lists under %@ in Login Items & Extensions. The program it runs is outside the app, so another app from the same developer may use it too. Check before removing." = "Um item de início que o macOS lista sob %@ em Itens de Início e Extensões. O programa que ele executa fica fora do app, então outro app do mesmo desenvolvedor também pode usá-lo. Verifique antes de remover.";
+"Removed items go to the Trash, so you can put them back until you empty it. Reinstalling %@ also puts it back." = "Itens removidos vão para o Lixo, então você pode recuperá-los até esvaziá-lo. Reinstalar %@ também o traz de volta.";
+"A helper tool that runs as root for a startup item of %@. Another app from the same developer may use it too. Check before removing." = "Uma ferramenta auxiliar que roda como root para um item de início de %@. Outro app do mesmo desenvolvedor também pode usá-la. Verifique antes de remover.";
+"This startup item belongs to apps that are no longer on this Mac, and no installed app claims it. It may keep running in the background until you restart. Check the name before removing it." = "Este item de início pertence a apps que não estão mais neste Mac, e nenhum app instalado o reivindica. Ele pode continuar rodando em segundo plano até você reiniciar. Verifique o nome antes de removê-lo.";
+"This startup item starts a program that is no longer on this Mac, and no installed app claims it, so it does nothing now. Check the name before removing it." = "Este item de início inicia um programa que não está mais neste Mac, e nenhum app instalado o reivindica, então ele não faz nada agora. Verifique o nome antes de removê-lo.";
+"A startup item whose apps are no longer on this Mac runs this helper tool, and no installed app claims it. Check the name before removing it." = "Um item de início cujos apps não estão mais neste Mac executa esta ferramenta auxiliar, e nenhum app instalado a reivindica. Verifique o nome antes de removê-la.";
+"Restart your Mac to start paused startup items again." = "Reinicie o Mac para iniciar de novo os itens de início pausados.";
+"Restart your Mac to finish removing startup items." = "Reinicie o Mac para terminar de remover os itens de início.";
+"Empty your Trash, then restart your Mac to finish." = "Esvazie o Lixo e reinicie o Mac para terminar.";
```

#### Recent Merged Pull Requests:
- **PR #535** (2026-12-05): feat: move Large Files to another drive (#434) (@jithin-sabu)
- **PR #533** (2026-12-05): feat: list every git worktree with its pull request state (#530) (@jithin-sabu)
- **PR #532** (2026-12-05): fix: add pt-BR text for the startup items strings (#525) (@jithin-sabu)
- **PR #531** (2026-12-05): fix: size the open folder first when Everything else is measured again (#527) (@jithin-sabu)
- **PR #529** (2026-12-05): feat: find Grok Build worktrees (#528) (@jithin-sabu)
- **PR #525** (2026-12-05): feat: remove leftover startup items and helper tools after uninstall (#462) (@jithin-sabu)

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

## X. size the open folder first when Everything else is measured again

**RULE**:
When implementing operations in `PurgeTests/EverythingElseFolderTests.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in jithin-sabu/purge-app. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b9ee7e65`: size the open folder first when Everything else is measured again. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `PurgeTests/EverythingElseFolderTests.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
        // Closing Work while the next walk sizes it again drops that sizing,
        #expect(store.everythingElseFolderContents["\(base)/Work"] == nil)
        // A folder closed under one that stays open: Renders is sized first
        // (#527), closed while held, so that sizing is thrown away; Work is
        // sized after it, and Renders' old sizes go when the walk lands.
        #expect(fake.everythingElseFolderRequests.last?.path == renders)
        #expect(fake.everythingElseFolderRequests.count == requests + 2)
        #expect(store.everythingElseFolderContents[renders] == nil)
        // Work is sized again before a walk (#527), and the walk is stopped:
        // Work keeps its new tiles, the map keeps the walk it showed, and Work
        // is not sized a third time.
        fake.holdsEverythingElse = true
        let walks = fake.everythingElseAccesses.count
        #expect(await eventually { fake.everythingElseAccesses.count == walks + 1 })
        store.stopEverythingElse()
        fake.holdsEverythingElse = false
        f
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        // Closing Work while the next walk sizes it again stops that sizing,
        #expect(store.everythingElseStaleContents.contains("\(base)/Work"))
        // A folder closed under one that stays open: Work is sized again, the
        // sizing of Renders is thrown away, and Renders stays stale.
        #expect(store.everythingElseStaleContents.contains(renders))
        // A new walk starts while the sizing runs, and is stopped: Work, still
        // open, is sized again against the figures back on screen.
        fake.holdsEverythingElse = true
        store.measureEverythingElseAgain()
        #expect(await eventually { store.scanQueue.active == .everythingElse })
        store.stopEverythingElse()
        #expect(await eventually { isIdle(store) && !store.everythingElseStaleContents.contains("\(base)/Work") })
        #expect(fake.everythingElseFolderRequests.count == requests + 2)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b9ee7e65` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
