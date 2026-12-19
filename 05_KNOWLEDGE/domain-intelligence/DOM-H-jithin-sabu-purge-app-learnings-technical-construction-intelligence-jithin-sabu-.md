# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: jithin-sabu-purge-app-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "jithin-sabu-purge-app-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T16:43:13.741Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-jithin-sabu-purge-app-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jithin-sabu-purge-app-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T16:43:13.741Z`  
> **Learning ID**: `LEARN-EVO-jithin-sabu-purge-app-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), F (Design Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from jithin-sabu-purge-app-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/jithin-sabu-purge-app-learnings.md`  
> **Source**: github ([https://github.com/jithin-sabu/purge-app](https://github.com/jithin-sabu/purge-app))  
> **Source Version**: `1eee1280`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T16:42:57.909Z  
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
> **Harvest Timestamp**: 2026-12-19T16:42:57.903Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `jithin-sabu/purge-app`
- **Description**: Free up your Mac. Safely. A free, open-source native Mac app that clears the cache and junk your Mac piles up on its own. Files go to the Trash by default, so you can put them back.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 2249 stars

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
/// to try in order and gets the first this macOS knows. Two ops send nothing
/// to the service: `validate` takes `subscribe`'s input and only checks it,
/// and `fingerprint` {assetSets, aliases: {alias: [values]}} reports what this
/// macOS has (#387). Every op refuses what it is not given:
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
            let checked = try checkedSubscriptions(input)
            try UnifiedAssetCalls.send([
                "Operation": "Subscribe", "Subscriber": subscriber, "Subscriptions": checked.subscriptions,
                "UserInitiated": true,
            ], timeout: 60)
            return [
                "subscribed": checked.names,
                "usageAliases": checked.aliases,
                "leftOut": checked.leftOut,
            ]

        case "validate":
            // subscribe's checks, and nothing sent: no row is written (#387).
            let checked = try checkedSubscriptions(input)
            return ["valid": checked.names, "usageAliases": checked.aliases, "leftOut": checked.leftOut]

        case "fingerprint":
            let sets = (input["assetSets"] as? [String] ?? []).filter { !$0.isEmpty }
            let aliases = input["aliases"] as? [String: [String]] ?? [:]
            var types: [String: Any] = [:]
            for set in sets { types[set] = ((try? UnifiedAssetCalls.assetType(forSet: set)) ?? nil) ?? NSNull() }
            // A probe that throws, as when the validator is gone, ends the
            // probing but keeps the asset types and the interface report,
            // which say what changed.
            var accepted: [String: [String]] = [:]
            var probeError: Any = NSNull()
            do {
                for alias in aliases.keys.sorted() {
                    accepted[alias] = try (aliases[alias] ?? []).sorted().filter {
                        try UnifiedAssetCalls.accepts(alias: alias, value: $0)
                    }
                }
            } catch {
                probeError = describe(error)
            }
            return [
                "assetTypes": types, "interface": UnifiedAssetCalls.interfaceReport(sampleSet: sets.first),
                "acceptedValues": accepted, "probeError": probeError,
            ]

        default:
            throw UnifiedAssetCalls.CallError("unknown op \(op)")
        }
    }

    /// The subscriptions in `input`, each alias set to the first value this
    /// macOS knows and each checked with `isValid:error:`. Sends nothing.
    private static func checkedSubscriptions(_ input: [String: Any]) throws
        -> (subscriptions: [AnyObject], names: [String], aliases: [String: [String: String]], leftOut: [String: [String]]) {
        guard let requests = input["subscriptions"] as? [[String: Any]], !requests.isEmpty else {
            throw UnifiedAssetCalls.CallError("no subscriptions")
        }
        var subscriptions: [AnyObject] = []
        var sentAliases: [String: [String: String]] = [:]
        var leftOut: [String: [String]] = [:]
        for request in requests {
            let name = try string(request, "name")
            // A model this macOS doesn't know would fail the whole request,
            // so it is left out like an unknown alias (#387).
            var usages: [String: [String: String]] = [:]
            for (set, models) in request["assetSetUsages"] as? [String: [String: String]] ?? [:] {
                for model in models.keys.sorted() {
                    if try UnifiedAssetCalls.accepts(model: model, inSet: set) {
                        usages[set, default: [:]][model] = models[model]
                    } else {
                        leftOut[name, default: []].append("\(set) \(model)")
                    }
                }
            }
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
                    "this macOS knows none of the usage aliases or models for \(name): "
                        + (leftOut[name] ?? []).joined(separator: ", "))
            }
            sentAliases[name] = aliases
            subscriptions.append(try UnifiedAssetCalls.makeSubscription(name: name, assetSetUsages: usages, usageAliases: aliases))
        }
        return (subscriptions, requests.compactMap { $0["name"] as? String }, sentAliases, leftOut)
    }

    /// JSON can hold strings, numbers, bools, arrays and dictionaries; anything
    /// else a repl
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

    /// Whether macOS accepts `value` for `alias`, by the same `isValid:error:`
    /// check `firstKnownValue` uses. Sends nothing (#387).
    static func accepts(alias: String, value: String) throws -> Bool {
        let subscription = try newSubscription(name: "purge.aliasCheck", assetSetUsages: [:], usageAliases: [alias: value])
        return try validationError(subscription) == nil
    }

    /// Whether macOS knows `model` in `assetSet`, by a subscription that asks
    /// for it alone. `isValid:error:` refuses a name it doesn't know ("unknown
    /// usage type", checked on 27.0), and one refused name fails the whole
    /// request, so names saved on disk are checked one by one first (#387).
    static func accepts(model: String, inSet assetSet: String) throws -> Bool {
        let subscription = try newSubscription(
            name: "purge.modelCheck", assetSetUsages: [assetSet: [model: "ENABLED"]], usageAliases: [:])
        return try validationError(subscription) == nil
    }

    /// Whether each class and method Purge calls is there, by name, for the
    /// fingerprint of a macOS build (#387). Every call goes through `message`,
    /// which checks `responds(to:)` first, so a renamed method shows as false
    /// instead of crashing the worker before it replies.
    static func interfaceReport(sampleSet: String?) -> [String: Bool] {
        _ = dlopen(frameworkPath, RTLD_NOW)
        var report: [String: Bool] = [:]
        let manager: AnyClass? = NSClassFromString("UAFConfigurationManager")
        report["UAFConfigurationManager"] = manager != nil
        report["+[UAFConfigurationManager defaultManager]"] = manager.map { class_getClassMethod($0, Selector(("defaultManager"))) != nil } ?? false
        report["-[UAFConfigurationManager getAssetSet:]"] = manager.map { class_getInstanceMethod($0, Selector(("getAssetSet:"))) != nil } ?? false
        // The set object's class is private and unnamed here, so the method
        // is checked on what getAssetSet: returns for a set this macOS knows.
        let sample = sampleSet.flatMap { name in
            (try? configurationManager()).flatMap { message($0, "getAssetSet:", name) }
        }
        report["autoAssetType on getAssetSet:'s answer"] = sample?.responds(to: Selector(("autoAssetType"))) ?? false
        let interfaceClass: AnyClass? = NSClassFromString("UAFXPCProxyServiceInterface")
        report["+[UAFXPCProxyServiceInterface defaultInterface]"] = interfaceClass.map {
            class_getClassMethod($0, Selector(("defaultInterface"))) != nil
        } ?? false
        if let interfaceClass,
           let interface = message(interfaceClass as AnyObject, "defaultInterface") as? NSXPCInterface {
            let selector = Selector(("operationWithConfig:completion:"))
            report["operationWithConfig:completion:"] =
                protocol_getMethodDescription(interface.protocol, selector, true, true).name != nil
                || protocol_getMethodDescription(interface.protocol, selector, false, true).name != nil
        } else {
            report["operationWithConfig:completion:"] = false
        }
        let subscription: AnyClass? = NSClassFromString("UAFAssetSetSubscription")
        report["UAFAssetSetSubscription NSSecureCoding"] = subscription.map { class_conformsToProtocol($0, NSSecureCoding.self) } ?? false
        report["-[UAFAssetSetSubscription initWithName:assetSets:usageAliases:]"] = subscription.map {
            class_getInstanceMethod($0, Selector(("initWithName:assetSets:usageAliases:"))) != nil
        } ?? false
        report["-[UAFAssetSetSubscription isValid:error:]"] = subscription.map {
            class_getInstanceMethod($0, Selector(("isValid:error:"))) != nil
        } ?? false
        return report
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
            guard !finis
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
- **Issue #579** (2026-12-19): **Uninstall Purge leaves Time Machine exclusions on build folders**
  *Symptoms*: ## What happens  Skip build folders in Time Machine (#560, shipped in 1.22.0, off by default) sets the backup exclusion that `tmutil addexclusion` sets on build folders such as `node_modules` and `target`. Purge keeps the list of folders it marked in `backup-exclusions.json`, in its Application Support folder.  Uninstall Purge (#330) turns off five background parts: the deleted-app watcher, the admin helper, the Finder right-click item, the cleanup reminder and launch at login. The exclusions are not one of them.  - With "Also move settings and history to the Trash" ticked, the list goes to the Trash and the marks stay on the folders. - With it unticked, the list and the marks both stay.  Either way the folders stay out of backups with no app left to show or undo it. The only way to see them is `tmutil isexcluded <folder>`.  ## How much it matters  Only people who turned the setting on are affected. The marked folders are ones a Safe rule names in a project with a lockfile, so nothing is lost that can't be rebuilt, and a folder that gets replaced (a fresh `npm install`) loses the mark by itself. It is still a trace Purge leaves behind after it uninstalls itself.  ## Proposed fix  Add a part to Uninstall Purge, listed only when Purge's list has entries or can't be read. It turns the setting off and runs the existing clear pass (`BuildFolderBackupExclusion.clearAll`), which takes away only Purge's own marks, and only from a folder that is still the one it marked. A mark that ca

- **Issue #576** (2026-12-18): **An open file reads as closed when lsof prints its name escaped**
  *Symptoms*: Purge asks `lsof` which files are open before it moves, deletes or evicts some things. It reads an open file as closed when the file's path has a character `lsof` prints escaped.  ## What happens  `OpenFileCheck` runs `lsof -F pcn -u <uid>` and compares each `n` line to a path as printed. `lsof` does not print every name as it is on disk:  - a byte its locale can't print becomes `\xHH` - a backslash becomes `\\` - a control character becomes `\t`, `\n` or `^X`  launchd starts Purge in the C locale, so every byte outside ASCII is escaped. A file named `café.zip` is listed as `caf\xc3\xa9.zip`. That matches no path, so the check answers "free".  The paths this hits:  - an accent or any other non-ASCII letter, such as CJK text - macOS's narrow no-break space (U+202F), which macOS puts in names like `Screenshot 2026-12-18 at 6.59.48 PM.png` - a backslash, a tab or another control character  The same goes for a folder above the file, such as a home folder or project folder with an accent in its name.  ## Who calls the check  Every caller is affected: Move to… in Large Files, Keep Only in iCloud, command-line tools, AI models, old tool versions, finished worktrees, Xcode build folders, the Cowork VM image, VM folders in Large Files, and the build-cache check in scheduled cleans.  ## How it was found  In a live run of unreleased code for #368, a file with U+202F in its name was deleted while a process held it open. That code is not on `main`, but the check it called is.  ## Fix  Rea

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

### Incident Patch 1: `b4b9fc57` (2026-12-18)
**Commit Message**: fix: point the model block at an address that fails at once (#570) (#575)

* fix: point the model block at an address that fails at once (#570)

The block profile pointed model downloads at https://127.0.0.1:9. A refused
connection is a network error, so nsurlsessiond retried each download with
backoff for up to an hour. A macOS update downloads the new version's models
before it installs, waited on those retries, and sat at about 6.4 GB.

The profile now uses https://updates.cdn-apple.com/purge-blocked/. Apple's
server answers 403 at once, which the download service treats as final.
Measured on macOS 27.0 with test profiles:

- Font downloads: the CDN path failed in 1.6 s with no retry loop.
  127.0.0.1:9 and a .invalid host both backed off 1, 1, 2 ... 64 s.
- Model downloads, with Purge's profile swapped to the new address: all
  three blocked sets failed in about 1.8 s and were not queued again.
  With the old address each one held the queue for 17 min to 2.6 h.

A profile an earlier version installed still counts as Purge's block, and
the row offers Update Profile to replace it. Remove also replaces it before
it releases anything. The warning from #572 now shows only for an out

**File**: `PurgeTests/AppleIntelligenceModelReaderTests.swift` (modified, +68/-0)
```diff
@@ -381,6 +381,74 @@ struct AppleIntelligenceDownloadBlockTests {
         #expect(AppleIntelligenceDownloadBlock.installedBlocks(path: file.path) == ["com.apple.MobileAsset.UAF.FM.Visual"])
         #expect(AppleIntelligenceDownloadBlock.installedBlocks(path: file.path + ".missing") == [])
     }
+
+    /// A profile an earlier version installed still counts as Purge's block, so
+    /// Download Again still waits for it to go, and it is the only one marked
+    /// outdated (#570).
+    @Test func earlierProfilesCountAsBlocksAndAsOutdated() throws {
+        let file = FileManager.default.temporaryDirectory.appendingPathComponent("purge-ai-\(UUID().uuidString).plist")
+        defer { try? FileManager.default.removeItem(at: file) }
+        let earlier = try #require(AppleIntelligenceDownloadBlock.earlierBlockedURLs.first)
+        let managed: [String: Any] = [
+            "DownloadServerBaseURLOverride-com.apple.MobileAsset.UAF.FM.Visual": AppleIntelligenceDownloadBlock.blockedURL,
+            "DownloadServerBaseURLOverride-com.apple.MobileAsset.UAF.FM.CodeLM": earlier,
+            "DownloadServerBaseURLOverride-com.apple.MobileAsset.Other": "https://example.com/",
+        ]
+        try PropertyListSerialization.data(fromPropertyList: managed, format: .xml, options: 0).write(to: file)
+        #expect(AppleIntelligenceDownloadBlock.installedBlocks(path: file.path)
+            == ["com.apple.MobileAsset.UAF.FM.CodeLM", "com.apple.MobileAsset.UAF.FM.Visual"])
+        #expect(AppleIntelligenceDownloadBlock.outdatedBlocks(path: file.path) == ["com.apple.MobileAsset.UAF.FM.CodeLM"])
+        #expect(AppleIntelligenceDownloadBlock.outdatedBlocks(path: file.path + ".missing") == [])
+        // One read gives both lists, so they always describe the same profile.
+        #expect(AppleIntelligenceDownloadBlock.blocks(path: file.path) == AppleIntelligenceBlocks(
+            current: ["com.apple.MobileAsset.UAF.FM.Visual"], outdated: ["com.apple.MobileAsset.UAF.FM.CodeLM"]))
+        #expect(AppleIntelligenceDownloadBlock.blocks(path: file.path + ".missing") == AppleIntelligenceBlocks())
+        // A file that is there but can't be parsed proves nothing: not that no
+        // profile is in force.
+        try Data("not a property list".utf8).write(to: file)
+        #expect(AppleIntelligenceDownloadBlock.blocks(path: file.path) == AppleIntelligenceBlocks(isReadable: false))
+    }
+
+    /// A preferences file in a folder Purge can't search is not "no profile":
+    /// `fileExists` would answer false for it, as for a missing file (#570).
+    @Test func aFileInAFolderThatCantBeSearchedIsUnreadable() throws {
+        let folder = FileManager.default.temporaryDirectory.appendingPathComponent("purge-ai-\(UUID().uuidString)")
+        try FileManager.default.createDirectory(at: folder, withIntermediateDirectories: true)
+        defer {
+            try? FileManager.default.setAttributes([.posixPermissions: 0o755], ofItemAtPath: folder.path)
+            try? FileManager.default.removeItem(at: folder)
+        }
+        let file = folder.appendingPathComponent("com.apple.MobileAsset.plist")
+        let managed = ["DownloadServerBaseURLOverride-com.apple.MobileAsset.UAF.FM.Visual": AppleIntelligenceDownloadBlock.blockedURL]
+        try PropertyListSerialization.data(fromPropertyList: managed, format: .xml, options: 0).write(to: file)
+        #expect(AppleIntelligenceDownloadBlock.blocks(path: file.path).current == ["com.apple.MobileAsset.UAF.FM.Visual"])
+
+        try FileManager.default.setAttributes([.posixPermissions: 0o000], ofItemAtPath: folder.path)
+        #expect(!FileManager.default.fileExists(atPath: file.path))
+        #expect(AppleIntelligenceDownloadBlock.blocks(path: file.path) == AppleIntelligenceBlocks(isReadable: false))
+        #expect(AppleIntelligenceDownloadBlock.blocks(path: folder.path + "-missing/x.plist") == AppleIntelligenceBlocks())
+    }
+
+    /// The profile Purge writes points every type at Apple's server, which
+    /// refuses at once, and never at an address macOS retries for an hour per
+    /// asset while a macOS update waits (#570). It must stay a valid https URL:
+    /// `mobileassetd` drops one it can't parse and downloads from Apple.
+    @Test func newProfilesUseTheAddressThatFailsAtOnce() throws {
+        let types = AppleIntelligenceCatalog.sets.map(\.assetType)
+        let data = try AppleIntelligenceDownloadBlock.profileData(blocking: types)
+        let profile = try #require(try PropertyListSerialization.propertyList(from: data, format: nil) as? [String: Any])
+        let payload = try #require((profile["PayloadContent"] as? [[String: Any]])?.first)
+        let domain = try #require((payload["PayloadContent"] as? [String: Any])?["com.apple.MobileAsset"] as? [String: Any])
+        let settings = try #require((domain["Forced"] as? [[String: Any]])?.first?["mcx_preference_settings"] as? [String: String])
+        #expect(settings.count == types.c
```

**File**: `PurgeTests/AppleIntelligenceModelStoreTests.swift` (modified, +320/-7)
```diff
@@ -56,12 +56,49 @@ struct AppleIntelligenceModelStoreTests {
         #expect(!unread.remove && !unread.downloadAgain)
     }
 
-    /// The profile stalls macOS updates (#570), so the row says so for as long
-    /// as it is installed, and stays out of the way while Purge works.
-    @Test func updateNoteShowsOnlyWhileTheProfileIsInstalled() {
-        #expect(AppleIntelligenceModelStore.showsUpdateNote(isProfileInstalled: true, isIdle: true))
-        #expect(!AppleIntelligenceModelStore.showsUpdateNote(isProfileInstalled: true, isIdle: false))
-        #expect(!AppleIntelligenceModelStore.showsUpdateNote(isProfileInstalled: false, isIdle: true))
+    /// An earlier version's profile stalls macOS updates (#570), so the row
+    /// offers Update Profile for it, and stays out of the way while Purge works.
+    @Test func updateProfileShowsOnlyForAnOutdatedProfile() {
+        #expect(AppleIntelligenceModelStore.showsProfileUpdate(isProfileOutdated: true, isIdle: true))
+        #expect(!AppleIntelligenceModelStore.showsProfileUpdate(isProfileOutdated: true, isIdle: false))
+        #expect(!AppleIntelligenceModelStore.showsProfileUpdate(isProfileOutdated: false, isIdle: true))
+    }
+
+    /// Remove installs a profile until one read shows every type blocked at
+    /// today's address, so removing more sets also replaces an outdated
+    /// profile, and Update Profile waits for the same thing (#570). An old
+    /// address never counts, and neither does no block at all, which is what
+    /// a read finds once the old profile is gone and before the new one is in.
+    @Test func aProfileIsCurrentOnlyWithEveryTypeAtTodaysAddress() {
+        let a = catalog[0].assetType
+        let b = catalog[1].assetType
+        #expect(Store.profileIsCurrent(blocking: [a], in: AppleIntelligenceBlocks(current: [a, b])))
+        #expect(Store.profileIsCurrent(blocking: [a, b], in: AppleIntelligenceBlocks(current: [a, b])))
+        #expect(!Store.profileIsCurrent(blocking: [a, b], in: AppleIntelligenceBlocks(current: [a])))
+        #expect(!Store.profileIsCurrent(blocking: [a], in: AppleIntelligenceBlocks(outdated: [a])))
+        #expect(!Store.profileIsCurrent(blocking: [a, b], in: AppleIntelligenceBlocks(current: [a], outdated: [b])))
+        #expect(!Store.profileIsCurrent(blocking: [a], in: AppleIntelligenceBlocks()))
+    }
+
+    /// A refresh reads which blocks are outdated, and the row offers the update
+    /// only then. Update Profile does nothing for a current profile.
+    @Test(.enabled(if: Store.isSupported, "the removal is gated to macOS 27 on Apple silicon"))
+    @MainActor func refreshMarksAnOutdatedProfile() async {
+        let mac = FakeMac(reading: reading(present: 0), blocks: [catalog[0].assetType])
+        mac.outdated = [catalog[0].assetType]
+        let store = Store(defaults: defaults.defaults, services: mac.services)
+        await store.refresh()
+        #expect(store.isProfileInstalled)
+        #expect(store.isProfileOutdated)
+        #expect(store.showsProfileUpdate)
+
+        let current = FakeMac(reading: reading(present: 0), blocks: [catalog[0].assetType])
+        let currentStore = Store(defaults: defaults.defaults, services: current.services)
+        await currentStore.refresh()
+        #expect(!currentStore.isProfileOutdated)
+        await currentStore.updateProfile()
+        #expect(currentStore.phase == .idle)
+        #expect(currentStore.lastOutcome == nil)
     }
 
     /// One set can start minutes after the one before it, so the watch does not
@@ -336,6 +373,8 @@ struct AppleIntelligenceModelStoreTests {
     @MainActor
     private final class FakeMac {
         var blocks: [String]
+        /// Blocks an earlier version's profile installed, with the old address.
+        var outdated: [String] = []
         var siriLanguage: String? = "zh-TW"
         var resets: [String] = []
         /// Each release request as sent, so a test can see how many sets one named.
@@ -372,6 +411,43 @@ struct AppleIntelligenceModelStoreTests {
         var osBuild: String? = "26A428"
         /// Each validate request's subscriptions, as sent.
         var validated: [[[String: Any]]] = []
+        /// The types of each profile Purge offered for install. No profile is
+        /// written or opened, and System Settings stays shut.
+        var offeredProfiles: [[String]] = []
+        /// Whether the user installs an offered profile, so its types read as
+        /// blocked at today's address from then on.
+        var installsOfferedProfile = false
+        /// Whether the old profile goes once a profile is offered, and the new
+        /// one never arrives, so every later read finds no block at all.
+        var dropsOldProfileOnOffer = false
+        /// Runs once a profile is offered, as a click on Cancel would.
+        var afterOffer: (() -> Void)?
+        /// How long the store waits in System Settings before it gives up.
+        var settingsWait: TimeInterval = 0
```

**File**: `SECURITY.md` (modified, +9/-7)
```diff
@@ -156,13 +156,15 @@ and the one change it makes that outlasts the app:
   anything, and never sends a release with an empty list, which macOS would
   read as every asset on the Mac.
 - **One configuration profile**, which you install yourself in System
-  Settings. It only points the model downloads at a dead local address so
-  macOS does not fetch them again. It stays in Device Management until you
-  choose Download Again or remove it there. Download Again also asks macOS
-  for the models back. When a removal took nothing, the same button reads
-  Remove Profile and only removes the profile. The profile can make a macOS
-  update get stuck, because the update also tries to fetch the blocked
-  models. Remove the profile and restart the Mac before you update.
+  Settings. It only points the model downloads at a path on Apple's download
+  server that has nothing under it, so macOS asks, gets refused, and does not
+  fetch them again. Purge itself sends nothing there. It stays in Device
+  Management until you choose Download Again or remove it there. Download
+  Again also asks macOS for the models back. When a removal took nothing, the
+  same button reads Remove Profile and only removes the profile. Earlier
+  versions used a dead local address instead, which macOS kept retrying,
+  and that made macOS updates get stuck. Purge offers Update Profile to
+  replace that one.
 - **One log read, after a failure only.** When a request fails, Purge reads
   what the asset service, `assetsubscriptiond`, logged meanwhile with
   `log show`, so the row's Details can show it. Private values stay redacted,
```

**File**: `docs/features.md` (modified, +1/-1)
```diff
@@ -18,7 +18,7 @@ The [README](../README.md) gives the short version. This page covers every featu
 - **Scan Everything** (⇧⌘R) scans every category, one at a time so the Mac stays responsive. When you open Purge it does the same on its own. Large Files, the app list and leftovers need Full Disk Access. Without it Purge still scans App Caches and Dev Tools, and skips the places macOS protects, such as sandboxed apps' caches
 - Each byte is counted once: an app's cache folder counts under App Caches, not again under the app
 - **Hidden in System Data**: a card under the categories for space macOS counts as System Data. Its **Time Machine snapshots** row is where you remove local snapshots, and on macOS 27 it also holds the Apple Intelligence models
-- **Apple Intelligence models** (macOS 27, Apple silicon): the on-device models macOS files under System Data, with no switch to remove them. Remove releases them through Apple's asset service and installs a profile, which you approve once, so they don't download again. Download Again asks you to remove the profile in System Settings, then asks macOS for the sets Purge removed, in your Siri language. The profile can make a macOS update get stuck, so remove it and restart before you update; the row says so while the profile is installed. The size shown is Apple's figure; Purge records what the disk really gave back. If a removal fails, **Details** says what to try and shows everything macOS answered, and when nothing was removed the button reads **Remove Profile**
+- **Apple Intelligence models** (macOS 27, Apple silicon): the on-device models macOS files under System Data, with no switch to remove them. Remove releases them through Apple's asset service and installs a profile, which you approve once, so they don't download again. Download Again asks you to remove the profile in System Settings, then asks macOS for the sets Purge removed, in your Siri language. A profile from an earlier version can make a macOS update get stuck, so the row offers **Update Profile** to replace it. The size shown is Apple's figure; Purge records what the disk really gave back. If a removal fails, **Details** says what to try and shows everything macOS answered, and when nothing was removed the button reads **Remove Profile**
 
 ## App Caches
 
```

**File**: `purge/Models/AppleIntelligenceModels.swift` (modified, +11/-2)
```diff
@@ -210,6 +210,13 @@ nonisolated enum AppleIntelligenceOutcome: Equatable, Sendable {
     case stopped(removed: Int, left: Int)
     /// The profile was never installed, so nothing was released.
     case profileNotInstalled
+    /// Update Profile ended before the new profile was installed, so the old
+    /// one, with the address that stalls macOS updates, is still in force (#570).
+    case profileNotUpdated
+    /// Update Profile installed the new profile. A macOS update that was
+    /// already stuck on the old address stays stuck for up to about 2 hours,
+    /// so the row says so (#570).
+    case profileUpdated
     case notReady(String, details: String?)
     case downloadRequested
     /// Download Again was accepted, but nothing arrived while Purge watched.
@@ -223,7 +230,8 @@ nonisolated enum AppleIntelligenceOutcome: Equatable, Sendable {
         switch self {
         case .someLeft(_, _, _, let details), .notReady(_, let details), .downloadRequestFailed(_, let details):
             return details
-        case .removed, .stopped, .profileNotInstalled, .downloadRequested, .downloadNotStarted, .profileStillInstalled:
+        case .removed, .stopped, .profileNotInstalled, .profileNotUpdated, .profileUpdated, .downloadRequested,
+             .downloadNotStarted, .profileStillInstalled:
             return nil
         }
     }
@@ -248,7 +256,8 @@ nonisolated enum AppleIntelligenceOutcome: Equatable, Sendable {
                 String(localized: "Restart your Mac, then click Download Again."),
                 String(localized: "The profile is gone, so macOS also downloads the models by itself when you use a feature that needs them."),
             ]
-        case .removed, .stopped, .notReady, .profileNotInstalled, .downloadRequested, .downloadNotStarted,
+        case .removed, .stopped, .notReady, .profileNotInstalled, .profileNotUpdated, .profileUpdated, .downloadRequested,
+             .downloadNotStarted,
              .profileStillInstalled:
             return []
         }
```

**File**: `purge/Services/AppleIntelligenceModelReader.swift` (modified, +77/-10)
```diff
@@ -314,14 +314,23 @@ nonisolated enum KeyedArchiveReader {
 
 /// The configuration profile that keeps removed models from downloading again.
 /// It forces `DownloadServerBaseURLOverride-<assetType>` in `com.apple.MobileAsset`
-/// to a dead loopback URL, which `mobileassetd` reads from
+/// to an address that refuses the download, which `mobileassetd` reads from
 /// `/Library/Managed Preferences` (technique from pared). It holds nothing
 /// else; removing it is the whole undo, and only the user can do that.
 nonisolated enum AppleIntelligenceDownloadBlock {
     static let profileIdentifier = "io.getpurge.app.apple-intelligence-models"
     static let domain = "com.apple.MobileAsset"
     static let keyPrefix = "DownloadServerBaseURLOverride-"
-    static let blockedURL = "https://127.0.0.1:9/purge-blocked/"
+    /// Apple's download server, at a path it has nothing under. It answers 403
+    /// at once, which the download service takes as a final failure, so a
+    /// blocked download ends in about two seconds (#570). It has to be a valid
+    /// URL: `mobileassetd` drops one it can't parse and downloads from Apple.
+    static let blockedURL = "https://updates.cdn-apple.com/purge-blocked/"
+    /// What earlier versions put in the profile. A refused connection or a name
+    /// that never resolves is retried with backoff for up to an hour per asset,
+    /// and a macOS update waits on those downloads, so it stalled (#570). Still
+    /// read as Purge's block, but a profile with one of these needs replacing.
+    static let earlierBlockedURLs = ["https://127.0.0.1:9/purge-blocked/"]
     static let managedPreferences = "/Library/Managed Preferences/com.apple.MobileAsset.plist"
 
     /// The name System Settings lists the profile under. The steps that send the
@@ -386,15 +395,52 @@ nonisolated enum AppleIntelligenceDownloadBlock {
         return uuid.uuidString
     }
 
-    /// The asset types the installed managed preferences block with Purge's URL.
-    /// Empty when no profile is in force. Read from the file `mobileassetd`
-    /// itself reads, so it says what the daemon sees.
+    /// The asset types the installed managed preferences block with Purge's
+    /// URLs, from one read of the file `mobileassetd` itself reads, so it says
+    /// what the daemon sees. Empty when no profile is in force or the file
+    /// can't be read. One read, so the two lists always describe the same
+    /// profile: a profile that goes between two reads could otherwise look
+    /// current (#570).
+    static func blocks(path: String = managedPreferences, fileManager: FileManager = .default) -> AppleIntelligenceBlocks {
+        // Only "no such file" is no profile in force. Any other failure, such
+        // as a folder on the way that can't be searched, says nothing either
+        // way, so it is marked unreadable rather than taken for no profile.
+        // `fileExists` can't tell those apart: it answers false for both.
+        let data: Data
+        do {
+            data = try Data(contentsOf: URL(fileURLWithPath: path))
+        } catch let error as CocoaError where error.code == .fileReadNoSuchFile {
+            return AppleIntelligenceBlocks()
+        } catch {
+            return AppleIntelligenceBlocks(isReadable: false)
+        }
+        guard let plist = (try? PropertyListSerialization.propertyList(from: data, format: nil)) as? [String: Any] else {
+            return AppleIntelligenceBlocks(isReadable: false)
+        }
+        var blocks = AppleIntelligenceBlocks()
+        for (key, value) in plist {
+            guard key.hasPrefix(keyPrefix), let url = value as? String else { continue }
+            let type = String(key.dropFirst(keyPrefix.count))
+            if url == blockedURL {
+                blocks.current.append(type)
+            } else if earlierBlockedURLs.contains(url) {
+                blocks.outdated.append(type)
+            }
+        }
+        blocks.current.sort()
+        blocks.outdated.sort()
+        return blocks
+    }
+
+    /// Every type Purge's block covers, with today's address or an earlier one.
     static func installedBlocks(path: String = managedPreferences, fileManager: FileManager = .default) -> [String] {
-        guard let plist = readPlistDictionary(atPath: path, fileManager: fileManager) else { return [] }
-        return plist.compactMap { key, value -> String? in
-            guard key.hasPrefix(keyPrefix), value as? String == blockedURL else { return nil }
-            return String(key.dropFirst(keyPrefix.count))
-        }.sorted()
+        blocks(path: path, fileManager: fileManager).installed
+    }
+
+    /// The types an earlier version's profile blocks with an address that
+    /// stalls macOS updates (#570).
+    static func outdatedBlocks(path: String = managedPreferences, fileManager: FileManager = .default) -> [String] {
+        blocks(path: path, fileManager: fileManager).outdated
     }
 
     /// Where the profile
```

**File**: `purge/Services/AppleIntelligenceModelStore.swift` (modified, +177/-51)
```diff
@@ -36,8 +36,22 @@ final class AppleIntelligenceModelStore: ObservableObject {
     /// Nil until the first reading lands.
     @Published private(set) var reading: AppleIntelligenceReading?
     @Published private(set) var hasTriedReading = false
+    /// Purge's block as last read, both lists from one read.
+    @Published private(set) var blocks = AppleIntelligenceBlocks()
+    /// Remove replaced an earlier version's profile on its way. A macOS update
+    /// already stuck on the old address stays stuck for up to about 2 hours,
+    /// so the row says so after the removal too (#570). Cleared by the next action.
+    @Published private(set) var replacedOutdatedProfile = false
+    /// The types of an outdated profile's replacement that Remove or Update
+    /// Profile stopped waiting for, by timeout or a cancel. System Settings
+    /// can still install it after that, and a refresh then says to restart
+    /// if an update is stuck. Nothing is released then.
+    private var unfinishedReplacement: [String]?
     /// Asset types the installed profile blocks; empty when none is installed.
-    @Published private(set) var installedBlocks: [String] = []
+    var installedBlocks: [String] { blocks.installed }
+    /// The blocked types whose profile an earlier version installed, with an
+    /// address that stalls macOS updates (#570). Empty when it is current.
+    var outdatedBlocks: [String] { blocks.outdated }
     @Published private(set) var otherAccounts: [AppleIntelligenceAccount] = []
     @Published private(set) var phase: Phase = .idle
     @Published private(set) var lastOutcome: AppleIntelligenceOutcome?
@@ -86,7 +100,7 @@ final class AppleIntelligenceModelStore: ObservableObject {
     /// worker, no profile, no history entry.
     struct Services {
         var read: @Sendable () -> AppleIntelligenceReading = { AppleIntelligenceModelReader.read() }
-        var installedBlocks: @Sendable () -> [String] = { AppleIntelligenceDownloadBlock.installedBlocks() }
+        var blocks: @Sendable () -> AppleIntelligenceBlocks = { AppleIntelligenceDownloadBlock.blocks() }
         var runWorker: (String, [String: Any], TimeInterval) async -> AppleIntelligenceWorker.Outcome = {
             await AppleIntelligenceWorker.run($0, $1, timeout: $2)
         }
@@ -108,6 +122,22 @@ final class AppleIntelligenceModelStore: ObservableObject {
         var osBuild: () -> String? = { AppleIntelligenceRecoveryPlanner.currentBuild() }
         var recordKeys: @Sendable () -> [String] = { AppleIntelligenceModelReader.descriptorKeys() }
         var osVersion: () -> OperatingSystemVersion = { ProcessInfo.processInfo.operatingSystemVersion }
+        /// Writes the block profile for these types and opens it, so macOS
+        /// asks the user to install it. Returns the file, which goes once the
+        /// wait ends. Tests record the call instead.
+        var offerProfile: ([String]) throws -> URL = { types in
+            let url = try AppleIntelligenceDownloadBlock.writeProfile(
+                AppleIntelligenceDownloadBlock.profileData(blocking: types))
+            NSWorkspace.shared.open(url)
+            return url
+        }
+        /// Whether a profile install opens the Profiles pane and the guide
+        /// beside it. Tests turn it off, so nothing shows on the Mac.
+        var opensSettings = true
+        /// How long the user gets to act in System Settings, and how often
+        /// Purge looks. Tests shorten both.
+        var settingsWait: TimeInterval = AppleIntelligenceModelStore.settingsWait
+        var settingsPoll: Duration = .seconds(1)
 
         init() {}
     }
@@ -142,12 +172,21 @@ final class AppleIntelligenceModelStore: ObservableObject {
     var isBusy: Bool { phase != .idle }
     var isWaitingInSettings: Bool { phase == .waitingForProfileInstall || phase == .waitingForProfileRemoval }
     var isProfileInstalled: Bool { !installedBlocks.isEmpty }
-    /// The installed profile stalls macOS updates, so the row says to remove it
-    /// first (#570). While Purge works, the row's own line says what to do.
-    var showsUpdateNote: Bool { Self.showsUpdateNote(isProfileInstalled: isProfileInstalled, isIdle: phase == .idle) }
+    /// An earlier version's profile, whose address stalls macOS updates (#570).
+    var isProfileOutdated: Bool { !outdatedBlocks.isEmpty }
+    /// The row offers Update Profile. While Purge works, its own line says what to do.
+    var showsProfileUpdate: Bool { Self.showsProfileUpdate(isProfileOutdated: isProfileOutdated, isIdle: phase == .idle) }
+
+    nonisolated static func showsProfileUpdate(isProfileOutdated: Bool, isIdle: Bool) -> Bool {
+        isProfileOutdated && isIdle
+    }
 
-    nonisolated static func showsUpdateNote(isProfileInstalled: Bool, isIdle: Bool) -> Bool {
-        isProfileInstalled && isIdle
+    /// One read of the block shows every type in `blockTypes` with today's
+    /// address. Remove installs a new profile until this 
```

**File**: `purge/Views/AppleIntelligenceModelsRow.swift` (modified, +46/-16)
```diff
@@ -25,10 +25,17 @@ struct OverviewAppleIntelligenceRow: View {
 
     private static let info = String(localized: "These are the on-device models Apple Intelligence uses. macOS counts them as System Data. Remove has you install a profile that stops them downloading again, then asks macOS to delete them. Download Again has you remove the profile, then asks macOS to download them again. The size is Apple's number. You'll usually get back less than that.")
 
-    /// The block stalls a macOS update until the profile is gone and the Mac has
-    /// restarted (#570). The confirmation and the info popover both say so.
-    static let updateNoteLead = String(localized: "The Purge profile can make a macOS update get stuck.")
-    static let updateNoteDetail = String(localized: "Before you update macOS, remove the profile and restart your Mac. macOS then downloads the models again, and you can remove them after the update.")
+    /// An earlier version's profile stalls a macOS update (#570). A download
+    /// already stuck on it keeps the old address, even across a restart, until
+    /// Software Update gives up after about 2 hours of the Mac being awake, as
+    /// RemoveMacAI's users found (its issue 109). Removing the profile and
+    /// restarting ends it at once, but the update downloads again.
+    static let outdatedNoteLead = String(localized: "This profile can make a macOS update get stuck.")
+    static let outdatedNoteDetail = String(localized: "Update Profile replaces it with one macOS doesn't keep retrying. Do it a few hours before you update macOS. An update that's already stuck goes on by itself after about 2 hours with your Mac awake. Removing the profile and restarting is faster, but the update downloads again.")
+    /// For a current profile too: the new address is measured on downloads,
+    /// not on a whole macOS update, so the way out stays in reach (#570).
+    static let stuckUpdateLead = String(localized: "If a macOS update gets stuck")
+    static let stuckUpdateDetail = String(localized: "It goes on by itself after about 2 hours with your Mac awake. To go faster, remove this profile in System Settings > General > Device Management and restart your Mac.")
 
     var body: some View {
         HStack(spacing: AppStyle.Spacing.small) {
@@ -48,12 +55,25 @@ struct OverviewAppleIntelligenceRow: View {
                     .lineLimit(showsFailure ? 2 : 1)
                     .fixedSize(horizontal: false, vertical: true)
                     .help(detail)
-                if store.showsUpdateNote {
-                    Text("Before a macOS update, remove the profile and restart")
+                // A Remove that replaced an outdated profile says what Update
+                // Profile says once it's done (#570).
+                if store.replacedOutdatedProfile, store.phase == .idle, store.lastOutcome != .profileUpdated {
+                    Text("Profile updated. A stuck macOS update goes on within about 2 hours")
                         .font(AppStyle.Typography.metadata)
                         .foregroundStyle(AppColors.textSecondary)
                         .fixedSize(horizontal: false, vertical: true)
                 }
+                // On its own line rather than beside the row's other buttons,
+                // where a third one cut off the size and Download Again (#570).
+                if store.showsProfileUpdate {
+                    HStack(spacing: AppStyle.Spacing.xSmall) {
+                        Text("This profile can make macOS updates get stuck")
+                            .font(AppStyle.Typography.metadata)
+                            .foregroundStyle(AppColors.textSecondary)
+                            .fixedSize(horizontal: false, vertical: true)
+                        updateProfileButton
+                    }
+                }
             }
             Spacer(minLength: AppStyle.Spacing.small)
             trailing
@@ -79,8 +99,8 @@ struct OverviewAppleIntelligenceRow: View {
         switch store.lastOutcome {
         case .someLeft, .notReady, .downloadRequestFailed:
             return true
-        case .removed, .stopped, .profileNotInstalled, .downloadRequested, .downloadNotStarted,
-             .profileStillInstalled, nil:
+        case .removed, .stopped, .profileNotInstalled, .profileNotUpdated, .profileUpdated, .downloadRequested,
+             .downloadNotStarted, .profileStillInstalled, nil:
             return false
         }
     }
@@ -114,8 +134,10 @@ struct OverviewAppleIntelligenceRow: View {
         .popover(isPresented: $isShowingInfo, arrowEdge: .bottom) {
             VStack(alignment: .leading, spacing: AppStyle.Spacing.medium) {
                 AppleIntelligenceBreakdown(reading: store.reading)
-                if store.isProfileInstalled {
-                    RemovalNotice(tone: .caution, lead: Self.updateNoteLead, detail: Self.updateNoteDetail)
+                if store.isProfileOutdated {
+                    Rem
```

---

### Incident Patch 2: `e56eaed9` (2026-12-17)
**Commit Message**: fix: warn that the models profile can stall macOS updates (#570) (#572)

* fix: warn that the models profile can stall macOS updates (#570)

The profile that blocks the Apple Intelligence downloads also blocks the
copies a macOS update fetches first, so the update can stop at about 6 GB
with no error. Removing the profile and restarting cleared it in #570.

The confirmation now says so before anyone installs the profile. The row
and its info popover say so while the profile is installed, for people
who installed it earlier. The profile itself is unchanged.


* fix: use textSecondary for the update note on the row

textTertiary is for icons and timestamps, never a sentence (docs/design-system.md).

**File**: `PurgeTests/AppleIntelligenceModelStoreTests.swift` (modified, +8/-0)
```diff
@@ -56,6 +56,14 @@ struct AppleIntelligenceModelStoreTests {
         #expect(!unread.remove && !unread.downloadAgain)
     }
 
+    /// The profile stalls macOS updates (#570), so the row says so for as long
+    /// as it is installed, and stays out of the way while Purge works.
+    @Test func updateNoteShowsOnlyWhileTheProfileIsInstalled() {
+        #expect(AppleIntelligenceModelStore.showsUpdateNote(isProfileInstalled: true, isIdle: true))
+        #expect(!AppleIntelligenceModelStore.showsUpdateNote(isProfileInstalled: true, isIdle: false))
+        #expect(!AppleIntelligenceModelStore.showsUpdateNote(isProfileInstalled: false, isIdle: true))
+    }
+
     /// One set can start minutes after the one before it, so the watch does not
     /// end after a short pause; and it does not say "downloading" forever when
     /// nothing comes.
```

**File**: `SECURITY.md` (modified, +3/-1)
```diff
@@ -160,7 +160,9 @@ and the one change it makes that outlasts the app:
   macOS does not fetch them again. It stays in Device Management until you
   choose Download Again or remove it there. Download Again also asks macOS
   for the models back. When a removal took nothing, the same button reads
-  Remove Profile and only removes the profile.
+  Remove Profile and only removes the profile. The profile can make a macOS
+  update get stuck, because the update also tries to fetch the blocked
+  models. Remove the profile and restart the Mac before you update.
 - **One log read, after a failure only.** When a request fails, Purge reads
   what the asset service, `assetsubscriptiond`, logged meanwhile with
   `log show`, so the row's Details can show it. Private values stay redacted,
```

**File**: `docs/features.md` (modified, +1/-1)
```diff
@@ -18,7 +18,7 @@ The [README](../README.md) gives the short version. This page covers every featu
 - **Scan Everything** (⇧⌘R) scans every category, one at a time so the Mac stays responsive. When you open Purge it does the same on its own. Large Files, the app list and leftovers need Full Disk Access. Without it Purge still scans App Caches and Dev Tools, and skips the places macOS protects, such as sandboxed apps' caches
 - Each byte is counted once: an app's cache folder counts under App Caches, not again under the app
 - **Hidden in System Data**: a card under the categories for space macOS counts as System Data. Its **Time Machine snapshots** row is where you remove local snapshots, and on macOS 27 it also holds the Apple Intelligence models
-- **Apple Intelligence models** (macOS 27, Apple silicon): the on-device models macOS files under System Data, with no switch to remove them. Remove releases them through Apple's asset service and installs a profile, which you approve once, so they don't download again. Download Again asks you to remove the profile in System Settings, then asks macOS for the sets Purge removed, in your Siri language. The size shown is Apple's figure; Purge records what the disk really gave back. If a removal fails, **Details** says what to try and shows everything macOS answered, and when nothing was removed the button reads **Remove Profile**
+- **Apple Intelligence models** (macOS 27, Apple silicon): the on-device models macOS files under System Data, with no switch to remove them. Remove releases them through Apple's asset service and installs a profile, which you approve once, so they don't download again. Download Again asks you to remove the profile in System Settings, then asks macOS for the sets Purge removed, in your Siri language. The profile can make a macOS update get stuck, so remove it and restart before you update; the row says so while the profile is installed. The size shown is Apple's figure; Purge records what the disk really gave back. If a removal fails, **Details** says what to try and shows everything macOS answered, and when nothing was removed the button reads **Remove Profile**
 
 ## App Caches
 
```

**File**: `purge/Services/AppleIntelligenceModelStore.swift` (modified, +8/-0)
```diff
@@ -142,6 +142,14 @@ final class AppleIntelligenceModelStore: ObservableObject {
     var isBusy: Bool { phase != .idle }
     var isWaitingInSettings: Bool { phase == .waitingForProfileInstall || phase == .waitingForProfileRemoval }
     var isProfileInstalled: Bool { !installedBlocks.isEmpty }
+    /// The installed profile stalls macOS updates, so the row says to remove it
+    /// first (#570). While Purge works, the row's own line says what to do.
+    var showsUpdateNote: Bool { Self.showsUpdateNote(isProfileInstalled: isProfileInstalled, isIdle: phase == .idle) }
+
+    nonisolated static func showsUpdateNote(isProfileInstalled: Bool, isIdle: Bool) -> Bool {
+        isProfileInstalled && isIdle
+    }
+
     /// A removal can stop while it checks the sets or between releases.
     var canStop: Bool { phase == .checking || phase == .releasing }
 
```

**File**: `purge/Views/AppleIntelligenceModelsRow.swift` (modified, +20/-1)
```diff
@@ -25,6 +25,11 @@ struct OverviewAppleIntelligenceRow: View {
 
     private static let info = String(localized: "These are the on-device models Apple Intelligence uses. macOS counts them as System Data. Remove has you install a profile that stops them downloading again, then asks macOS to delete them. Download Again has you remove the profile, then asks macOS to download them again. The size is Apple's number. You'll usually get back less than that.")
 
+    /// The block stalls a macOS update until the profile is gone and the Mac has
+    /// restarted (#570). The confirmation and the info popover both say so.
+    static let updateNoteLead = String(localized: "The Purge profile can make a macOS update get stuck.")
+    static let updateNoteDetail = String(localized: "Before you update macOS, remove the profile and restart your Mac. macOS then downloads the models again, and you can remove them after the update.")
+
     var body: some View {
         HStack(spacing: AppStyle.Spacing.small) {
             // Apple's own mark for the feature, as an icon image with its own
@@ -43,6 +48,12 @@ struct OverviewAppleIntelligenceRow: View {
                     .lineLimit(showsFailure ? 2 : 1)
                     .fixedSize(horizontal: false, vertical: true)
                     .help(detail)
+                if store.showsUpdateNote {
+                    Text("Before a macOS update, remove the profile and restart")
+                        .font(AppStyle.Typography.metadata)
+                        .foregroundStyle(AppColors.textSecondary)
+                        .fixedSize(horizontal: false, vertical: true)
+                }
             }
             Spacer(minLength: AppStyle.Spacing.small)
             trailing
@@ -103,6 +114,9 @@ struct OverviewAppleIntelligenceRow: View {
         .popover(isPresented: $isShowingInfo, arrowEdge: .bottom) {
             VStack(alignment: .leading, spacing: AppStyle.Spacing.medium) {
                 AppleIntelligenceBreakdown(reading: store.reading)
+                if store.isProfileInstalled {
+                    RemovalNotice(tone: .caution, lead: Self.updateNoteLead, detail: Self.updateNoteDetail)
+                }
                 Text(Self.info)
                     .font(AppStyle.Typography.callout)
                     .foregroundStyle(AppColors.textSecondary)
@@ -361,7 +375,12 @@ struct OverviewAppleIntelligenceConfirmation: View {
                 detail: String(localized: "Download Again gets them back from Apple.")
             )
 
-            // The caution note follows the permanent one (#508).
+            // The caution notes follow the permanent one (#508).
+            RemovalNotice(
+                tone: .caution,
+                lead: OverviewAppleIntelligenceRow.updateNoteLead,
+                detail: OverviewAppleIntelligenceRow.updateNoteDetail
+            )
             if downloadAgainMayFail {
                 RemovalNotice(
                     tone: .caution,
```

**File**: `purge/ar.lproj/Localizable.strings` (modified, +3/-0)
```diff
@@ -1593,6 +1593,9 @@
 "Each tool's folder and the commands that start it go to the Trash, with the settings, keys and history inside. Purge checks nothing is using them first." = "يُنقل مجلد كل أداة والأوامر التي تشغّلها إلى سلة المهملات، ومعه الإعدادات والمفاتيح والسجل التي بداخله. يتحقق Purge أولًا من أن لا شيء يستخدمها.";
 "Every account on this Mac shares them: %@." = "تشترك فيها كل الحسابات على هذا Mac: %@.";
 "macOS asks you to install a profile that stops them downloading again. It's in System Settings > General > Device Management." = "يطلب منك macOS تثبيت ملف تعريف يمنع إعادة تنزيلها. يظهر في إعدادات النظام > عام > إدارة الأجهزة.";
+"The Purge profile can make a macOS update get stuck." = "قد يتسبب ملف تعريف Purge في توقف تحديث macOS.";
+"Before you update macOS, remove the profile and restart your Mac. macOS then downloads the models again, and you can remove them after the update." = "قبل تحديث macOS، أزل ملف التعريف وأعد تشغيل جهاز Mac. بعدها ينزّل macOS النماذج مجددًا، ويمكنك إزالتها بعد التحديث.";
+"Before a macOS update, remove the profile and restart" = "قبل تحديث macOS، أزل ملف التعريف وأعد التشغيل";
 "macOS deletes the models permanently. They don't go to the Trash." = "يحذف macOS النماذج نهائيًا. ولا تُنقل إلى سلة المهملات.";
 "No lockfile" = "لا يوجد ملف قفل";
 "No lockfile found for %@, so reinstalling may get slightly different versions." = "لم يُعثر على ملف قفل لـ%@، لذا قد تُنزَّل عند إعادة التثبيت إصدارات مختلفة قليلًا.";
```

**File**: `purge/pt-BR.lproj/Localizable.strings` (modified, +3/-0)
```diff
@@ -1563,6 +1563,9 @@
 "Runs the cask's own uninstall and Homebrew forgets the app. It can also stop background services and permanently delete helper tools and installer files." = "Roda a desinstalação do próprio cask, e o Homebrew esquece o app. Ela também pode parar serviços em segundo plano e apagar para sempre ferramentas auxiliares e arquivos de instalação.";
 "Couldn't check the snapshots, so nothing was removed." = "Não foi possível verificar os snapshots, então nada foi removido.";
 "macOS asks you to install a profile that stops them downloading again. It's in System Settings > General > Device Management." = "O macOS pede que você instale um perfil que impede que eles sejam baixados de novo. Ele fica em Ajustes do Sistema > Geral > Gerenciamento de Dispositivos.";
+"The Purge profile can make a macOS update get stuck." = "O perfil do Purge pode fazer uma atualização do macOS travar.";
+"Before you update macOS, remove the profile and restart your Mac. macOS then downloads the models again, and you can remove them after the update." = "Antes de atualizar o macOS, remova o perfil e reinicie o Mac. Depois disso, o macOS baixa os modelos de novo, e você pode removê-los após a atualização.";
+"Before a macOS update, remove the profile and restart" = "Antes de atualizar o macOS, remova o perfil e reinicie";
 "Loops that Logic Pro and GarageBand share. Logic Pro removes the packs you don't use under Sound Library > Open Sound Library Manager. GarageBand has no option to remove them." = "Loops que o Logic Pro e o GarageBand compartilham. O Logic Pro remove os pacotes que você não usa em Biblioteca de Sons > Abrir Gerenciador da Biblioteca de Sons. O GarageBand não tem opção para removê-los.";
 "No lockfile found for %@, so reinstalling may get slightly different versions." = "Nenhum lockfile encontrado para %@, então reinstalar pode trazer versões um pouco diferentes.";
 "The manager runs its own uninstall, with its own checks. Nothing goes to the Trash." = "O gerenciador roda a própria desinstalação, com as próprias verificações. Nada vai para o Lixo.";
```

**File**: `purge/ru.lproj/Localizable.strings` (modified, +3/-0)
```diff
@@ -1618,6 +1618,9 @@
 "Each tool's folder and the commands that start it go to the Trash, with the settings, keys and history inside. Purge checks nothing is using them first." = "Папка каждого инструмента и команды, которые его запускают, перемещаются в Корзину вместе с настройками, ключами и историей внутри. Сначала Purge проверит, что их никто не использует.";
 "Every account on this Mac shares them: %@." = "Их используют все учётные записи на этом Mac: %@.";
 "macOS asks you to install a profile that stops them downloading again. It's in System Settings > General > Device Management." = "macOS предложит установить профиль, который не даст им скачиваться снова. Он находится в «Системных настройках» > «Основные» > «Управление устройством».";
+"The Purge profile can make a macOS update get stuck." = "Из-за профиля Purge обновление macOS может зависнуть.";
+"Before you update macOS, remove the profile and restart your Mac. macOS then downloads the models again, and you can remove them after the update." = "Перед обновлением macOS удалите профиль и перезагрузите Mac. После этого macOS снова скачает модели, и их можно будет удалить после обновления.";
+"Before a macOS update, remove the profile and restart" = "Перед обновлением macOS удалите профиль и перезагрузите Mac";
 "macOS deletes the models permanently. They don't go to the Trash." = "macOS удаляет модели безвозвратно. В Корзину они не попадают.";
 "No lockfile" = "Нет lock-файла";
 "No lockfile found for %@, so reinstalling may get slightly different versions." = "Для %@ не найден lock-файл, поэтому при переустановке могут скачаться немного другие версии.";
```

---

### Incident Patch 3: `1eee1280` (2026-12-19)
**Commit Message**: fix: clear Time Machine exclusions when Purge uninstalls itself (#579) (#580)

* fix: clear Time Machine exclusions when Purge uninstalls itself (#579)

Skip build folders in Time Machine (#560) marks build folders and keeps
the list of them in Application Support. Uninstall Purge left the marks
on the folders, with the list in the Trash or orphaned.

Uninstall Purge now has a part for them, listed while the list holds an
entry or can't be read. It turns the switch off and runs the existing
clear pass, which takes away only Purge's own marks. A list that can't
be read fails the step before anything moves.

* fix: count the Time Machine part as on while the switch is on (#579)

With the switch on and nothing listed when the sheet opened, a project
scan that ended during the uninstall could mark folders after the part
was read as off. The part is now on while the switch is on, so the
uninstall turns the switch off before any later pass runs.

CLAUDE.md and the part's comment now say that a mark whose write was
never confirmed is left alone.

* fix: read a list Purge can't reach as unreadable, not empty (#579)

fileExists answers false for a file in a folder that can't be searched,
so

**File**: `CLAUDE.md` (modified, +2/-1)
```diff
@@ -65,7 +65,7 @@ Cloud sessions run on Linux, so they can build no Swift code. Run the three Linu
   - Homebrew cask apps (#254) are the fifth exception, and use the fourth's runner. `HomebrewCaskCatalog` reads the Caskroom link `Caskroom/<token>/<version>/<App>.app -> /Applications/<App>.app` and nothing else; an app is a cask's only when that link points at its bundle and the cask links no other app, re-read at delete time. A cask that installs several apps is never offered, because `brew uninstall --cask` removes them all. Homebrew's uninstall also runs the cask's own `uninstall` stanza (quit, launchctl, pkgutil, delete, scripts), all of it permanent, and the sheet says so. The review sheet offers two buttons when a cask app's bundle is ticked, Remove with Homebrew and Move All to Trash, and its permanent note says Homebrew deletes the app permanently. Return confirms neither. Purge runs `brew uninstall --cask <token>` through `PackageManagerUninstaller`, never `--force` or `--zap`, then `brew cleanup --scrub <token>` to drop the cask's cached download (a plain `brew cleanup` keeps it), and its own leftover review still moves the rest to the Trash. If Homebrew refuses, the app takes the ordinary Trash route and the completion screen shows Homebrew's message. Clean Safe Items and scheduled cleans never reach this.
   - Keep Only in iCloud (#106), Finder's Remove Download, is the sixth exception. Purge deletes no files there either. `FileManager.evictUbiquitousItem(at:)` drops the copy on this Mac, and the file stays in iCloud and at its path, so opening it downloads it again. `ICloudDownloadPolicy` is the gate, and `ICloudDownloadRemover` runs it again from disk right before each eviction. The file must sit under a folder Large Files walks, be a regular file with one name (not a link, not hard-linked), be in iCloud, be uploaded, have no sync conflict, be downloaded and current, carry the APFS purgeable flag (`EF_IS_PURGEABLE`, which a Keep Downloaded file lacks), be unchanged for five minutes, and not be open in any process (`OpenFileCheck`; when `lsof` can't be read nothing is evicted). Only `PurgeStore.confirmRemoveDownloads` calls the remover, after the user picks the rows and confirms. Clean Safe Items and scheduled cleans never do. Files in iCloud Drive's own folder (`~/Library/Mobile Documents/com~apple~CloudDocs`) are offered for Keep Only in iCloud only, never for the Trash, because trashing them removes them from every device. `PurgeTests/ICloudDownloadTests.swift` checks each gate.
   - Time Machine local snapshots (#105) are the seventh exception. Purge deletes no files there either. `LocalSnapshotReader` lists the startup disk's Data volume with `diskutil apfs listSnapshots -plist` and keeps only names of the form `com.apple.TimeMachine.<date>` with nothing, `.local` or `.backup` after the date, so the `com.apple.os.update-*` ones and other tools' snapshots are never counted or removed. It deletes each one by its APFS UUID with `diskutil apfs deleteSnapshot /System/Volumes/Data -uuid <UUID> -wait`: one snapshot on one volume. It never runs `tmutil deletelocalsnapshots` or `thinlocalsnapshots`. The date form of the first deletes that date on every mounted disk, and its volume form deletes every snapshot. `diskutil` deletes any snapshot it is given, so `LocalSnapshotReader.delete` takes the fresh reading, deletes only `reading.targets(of:)`, and `isDeletable` checks each one again before the call: the name, the UUID, and that it is not a `.backup`, mounted or non-purgeable snapshot. That function is the only place the command is built. It never deletes what `LocalSnapshots.kept` lists: the newest snapshot by APFS transaction number, every `.backup` one (Time Machine keeps one for each backup disk), any that macOS does not mark purgeable, and any that is mounted. `LocalSnapshotStore.remove` removes nothing while `tmutil currentphase` reports a backup or can't be read, and asks again before each snapshot, so a backup that starts partway stops the rest. It reads the list again right before it deletes (`LocalSnapshots.targets(of:)`), so a snapshot that became kept while the dialog was open is spared. Only the Overview row's confirmation calls it. Clean Safe Items and scheduled cleans never do. `PurgeTests/LocalSnapshotReaderTests.swift` checks the name filter, the kept snapshots and the delete gate, and `PurgeTests/LocalSnapshotStoreTests.swift` checks what Remove deletes and spares.
-  - Uninstall Purge (#330) is the eighth exception: the one place Purge moves its own files. `SelfUninstallPolicy` is the gate, run again from disk right before each move. The app moves only when it is the running copy's own bundle (same bundle ID, and a signature that satisfies the running process's designated requirement), a real `.app` folder and not a link, not translocated, not in a Trash, and on a writable volume. With the box ticked, the data that moves is exactly Purge's Application Support folder and its `Cac
```

**File**: `PurgeTests/BuildFolderBackupExclusionTests.swift` (modified, +236/-0)
```diff
@@ -317,6 +317,242 @@ struct BuildFolderBackupExclusionTests {
         #expect(controller.failedToClearCount == 0)
     }
 
+    // MARK: - Uninstall Purge (#579)
+
+    /// Records whether `folder` was still marked when each move ran.
+    private final class RecordingMover: SelfUninstallFileMover {
+        let folder: URL?
+        private(set) var markedAtDataMove: Bool??
+        private(set) var markedAtAppMove: Bool??
+        private(set) var dataMoves = 0
+        private(set) var appMoves = 0
+
+        init(watching folder: URL? = nil) {
+            self.folder = folder
+        }
+
+        func moveData() async -> SelfUninstallDataMove {
+            dataMoves += 1
+            markedAtDataMove = folder.map { BuildFolderBackupExclusion.isExcluded($0.path) }
+            return .moved
+        }
+
+        func appRefusal() async -> SelfUninstallPolicy.Refusal? { nil }
+
+        func moveApp() async -> SelfUninstallAppMove {
+            appMoves += 1
+            markedAtAppMove = folder.map { BuildFolderBackupExclusion.isExcluded($0.path) }
+            return .moved
+        }
+    }
+
+    @Test("Uninstall Purge clears Purge's marks and turns the switch off before anything moves")
+    func uninstallClearsMarksFirst() async throws {
+        let fixture = try Fixture()
+        let modules = try fixture.folder("app/node_modules")
+        let target = try fixture.folder("web/node_modules")
+        let ledger = ledger()
+        let controller = BuildFolderBackupController(defaults: defaults.defaults, ledger: ledger)
+        controller.setOn(true, artifacts: [artifact(.nodeModules, at: modules), artifact(.nodeModules, at: target)])
+        await controller.waitForPasses()
+        #expect(BuildFolderBackupExclusion.isExcluded(modules.path) == true)
+        #expect(BuildFolderBackupExclusion.isExcluded(target.path) == true)
+
+        let mover = RecordingMover(watching: modules)
+        let model = SelfUninstaller(parts: [TimeMachineMarksPart(controller: controller)], mover: mover)
+        await model.load()
+        #expect(model.partsOn == [.timeMachineMarks])
+        model.movesData = true
+        await model.start()
+
+        #expect(model.phase == .done)
+        #expect(mover.markedAtDataMove == .some(.some(false)))
+        #expect(mover.markedAtAppMove == .some(.some(false)))
+        #expect(BuildFolderBackupExclusion.isExcluded(target.path) == false)
+        #expect(!controller.isOn)
+        #expect(!defaults.defaults.bool(forKey: BuildFolderBackupExclusion.userDefaultsKey))
+        #expect(ledger.reload()?.isEmpty == true)
+    }
+
+    @Test("With the switch on and nothing listed, the part is still on, and a mark that lands after the sheet opens is cleared")
+    func uninstallCoversAScanThatEndsWhileTheSheetIsOpen() async throws {
+        let fixture = try Fixture()
+        let modules = try fixture.folder("app/node_modules")
+        let ledger = ledger()
+        let controller = BuildFolderBackupController(defaults: defaults.defaults, ledger: ledger)
+        controller.setOn(true, artifacts: [])
+        await controller.waitForPasses()
+        #expect(ledger.reload()?.isEmpty == true)
+
+        let mover = RecordingMover(watching: modules)
+        let model = SelfUninstaller(parts: [TimeMachineMarksPart(controller: controller)], mover: mover)
+        await model.load()
+        #expect(model.partsOn == [.timeMachineMarks])
+
+        // A project scan ends while the sheet is open.
+        controller.markIfOn([artifact(.nodeModules, at: modules)])
+        await controller.waitForPasses()
+        #expect(BuildFolderBackupExclusion.isExcluded(modules.path) == true)
+
+        model.movesData = true
+        await model.start()
+        #expect(model.phase == .done)
+        #expect(mover.markedAtDataMove == .some(.some(false)))
+        #expect(ledger.reload()?.isEmpty == true)
+
+        // And one that ends after the part is off marks nothing.
+        controller.markIfOn([artifact(.nodeModules, at: modules)])
+        await controller.waitForPasses()
+        #expect(BuildFolderBackupExclusion.isExcluded(modules.path) == false)
+    }
+
+    @Test("Only the released app clears the marks: a copy with another bundle ID leaves them")
+    func onlyTheReleasedAppClearsMarks() {
+        #expect(SelfUninstaller.clearsTimeMachineMarks(bundleIdentifier: SelfUninstallPolicy.releasedBundleIdentifier))
+        #expect(!SelfUninstaller.clearsTimeMachineMarks(bundleIdentifier: "io.getpurge.app.dev"))
+        #expect(!SelfUninstaller.clearsTimeMachineMarks(bundleIdentifier: ""))
+    }
+
+    @Test("Uninstall Purge leaves a folder the user excluded as it was")
+    func uninstallLeavesTheUsersOwnExclusion() async throws {
+        let fixture = try Fixture()
+        let modules = try fixture.folder("app/node_modules")
+        let own = try fixture.folder("mine/node_modules")
+        // Excluded before Purge looked, so it never joins Purge's list.
+        try
```

**File**: `docs/features.md` (modified, +1/-1)
```diff
@@ -196,7 +196,7 @@ You can also browse past versions on the [releases page](https://github.com/jith
 
 ## Uninstalling
 
-Choose **Uninstall Purge…** in the Purge menu, or **Settings → Uninstall → Uninstall…**. Purge lists what it runs in the background on your Mac (the deleted-app watcher, the admin helper, the Finder right-click item, the cleanup reminder and launch at login), turns each one off and checks it really stopped, then moves itself to the Trash and quits.
+Choose **Uninstall Purge…** in the Purge menu, or **Settings → Uninstall → Uninstall…**. Purge lists what it runs in the background on your Mac (the deleted-app watcher, the admin helper, the Finder right-click item, the cleanup reminder and launch at login), turns each one off and checks it really stopped, then moves itself to the Trash and quits. If **Skip build folders in Time Machine** is on or marked any folders, Purge turns it off and takes its marks away first, so those folders go back into your backups. If a mark can't be taken away, Purge stops and says so before anything moves; choosing **Uninstall Anyway** then leaves that folder out of backups. One rare mark stays without a warning: if Purge marked a folder but couldn't save its record of doing so, it can't tell that mark from one you or another app set, so it leaves it. To check a folder yourself, run `tmutil isexcluded` on it.
 
 Your settings and cleaning history stay on your Mac, so a reinstall picks up where you left off. Tick **Also move settings and history to the Trash** to move them too. Nothing is deleted permanently; you empty the Trash when you're ready.
 
```

**File**: `purge/Services/BuildFolderBackupController.swift` (modified, +45/-15)
```diff
@@ -5,8 +5,8 @@ import Foundation
 /// the passes that follow it. One pass runs at a time, in the order asked, so
 /// turning the switch off while a scan's pass runs clears that pass's marks too.
 ///
-/// Only the switch and the end of a project scan call it. Clean Safe Items and
-/// scheduled cleans never do.
+/// Only the switch, the end of a project scan and Uninstall Purge (#579) call
+/// it. Clean Safe Items and scheduled cleans never do.
 @MainActor
 final class BuildFolderBackupController: ObservableObject {
     @Published private(set) var isOn: Bool
@@ -63,20 +63,50 @@ final class BuildFolderBackupController: ObservableObject {
         if on {
             markIfOn(artifacts)
         } else {
-            enqueue { [ledger] in
-                let result = await Task.detached(priority: .userInitiated) {
-                    BuildFolderBackupExclusion.clearAll(ledger: ledger)
-                }.value
-                if result.listUnreadable {
-                    self.listUnreadable = true
-                    self.failedToClearCount = 0
-                    return
-                }
-                self.listUnreadable = false
-                self.saveFailed = result.saveFailed
-                self.failedToClearCount = result.failedPaths.count
-                self.listedCount = result.failedPaths.count
+            enqueueClear()
+        }
+    }
+
+    /// For Uninstall Purge (#579): whether the switch is on or a mark of
+    /// Purge's may still be on a folder. True while the switch is on, even
+    /// with nothing listed yet: a scan that ends while the sheet is open
+    /// would mark folders after the part was read as off. Also true while the
+    /// list on disk holds an entry, and when it can't be read, since its marks
+    /// can't be ruled out then. Waits for the passes asked for so far.
+    func needsTurningOffForUninstall() async -> Bool {
+        await lastPass?.value
+        if isOn { return true }
+        return await Task.detached(priority: .userInitiated) { [ledger] in
+            guard let listed = ledger.reload() else { return true }
+            return !listed.isEmpty
+        }.value
+    }
+
+    /// For Uninstall Purge (#579): turns the switch off and clears every mark
+    /// Purge added, then waits for that pass. It clears even when the switch
+    /// was already off, because marks an earlier pass couldn't take away stay
+    /// listed.
+    func turnOffForUninstall() async {
+        isOn = false
+        defaults.set(false, forKey: BuildFolderBackupExclusion.userDefaultsKey)
+        enqueueClear()
+        await lastPass?.value
+    }
+
+    private func enqueueClear() {
+        enqueue { [ledger] in
+            let result = await Task.detached(priority: .userInitiated) {
+                BuildFolderBackupExclusion.clearAll(ledger: ledger)
+            }.value
+            if result.listUnreadable {
+                self.listUnreadable = true
+                self.failedToClearCount = 0
+                return
             }
+            self.listUnreadable = false
+            self.saveFailed = result.saveFailed
+            self.failedToClearCount = result.failedPaths.count
+            self.listedCount = result.failedPaths.count
         }
     }
 
```

**File**: `purge/Services/JSONPathStore.swift` (modified, +9/-2)
```diff
@@ -98,10 +98,17 @@ nonisolated final class JSONPathStore<Entry: Codable & Sendable>: @unchecked Sen
     }
 
     /// The file's entries, empty when there is no file, nil when it exists but
-    /// can't be read or decoded.
+    /// can't be read or decoded, or when Purge can't tell whether it exists.
     private func readFromDisk() -> [String: Entry]? {
         ensureDirectory()
-        guard FileManager.default.fileExists(atPath: fileURL.path) else { return [:] }
+        // `lstat`, not `fileExists`, which also answers false for a file in a
+        // folder that can't be searched. Only a name that isn't there counts
+        // as no file (#579): a list that may still hold entries must never
+        // read as empty.
+        var info = stat()
+        if lstat(fileURL.path, &info) != 0 {
+            return errno == ENOENT || errno == ENOTDIR ? [:] : nil
+        }
         let decoder = JSONDecoder()
         decoder.dateDecodingStrategy = .iso8601
         guard let data = try? Data(contentsOf: fileURL),
```

**File**: `purge/Services/SelfUninstallParts.swift` (modified, +41/-7)
```diff
@@ -100,6 +100,28 @@ struct LoginItemPart: SelfUninstallPartControl {
     }
 }
 
+/// On while the Settings switch is on, or Purge's list of marked build folders
+/// holds an entry or can't be read. Turning it off sets the switch off, so no
+/// later scan marks a folder, and takes away only the marks on that list
+/// (`BuildFolderBackupExclusion.clearAll`). A mark that can't be taken away
+/// stays listed, so the part reads as still on and the run stops before the
+/// list can move to the Trash. One mark is left on purpose: an entry whose
+/// write was never confirmed is dropped without touching its folder, because
+/// that mark can't be told apart from another app's.
+@MainActor
+struct TimeMachineMarksPart: SelfUninstallPartControl {
+    let part = SelfUninstallPart.timeMachineMarks
+    let controller: BuildFolderBackupController
+
+    func isOn(thorough: Bool) async -> Bool {
+        await controller.needsTurningOffForUninstall()
+    }
+
+    func turnOff() async {
+        await controller.turnOffForUninstall()
+    }
+}
+
 /// Moves Purge's files through `SelfUninstallPolicy`, off the main thread.
 @MainActor
 struct LiveSelfUninstallFileMover: SelfUninstallFileMover {
@@ -230,6 +252,14 @@ enum SelfUninstallState {
 }
 
 extension SelfUninstaller {
+    /// Whether this copy may take away the Time Machine marks (#579). The list
+    /// of them is in the released app's Application Support folder, which a
+    /// copy with another bundle ID never moves (`SelfUninstallPolicy.dataFolders`),
+    /// so such a copy leaves the marks alone too: they are the released app's.
+    nonisolated static func clearsTimeMachineMarks(bundleIdentifier: String) -> Bool {
+        bundleIdentifier == SelfUninstallPolicy.releasedBundleIdentifier
+    }
+
     /// The real parts and mover, or none of them in the unit-test host.
     static func live(store: PurgeStore) -> SelfUninstaller {
         let setRunning: (Bool) -> Void = { [weak store] running in
@@ -246,14 +276,18 @@ extension SelfUninstaller {
         guard !TestHost.isActive() else {
             return SelfUninstaller(parts: [], mover: InertSelfUninstallFileMover(), setRunning: setRunning)
         }
+        var parts: [SelfUninstallPartControl] = [
+            DeletedAppsWatcherPart(),
+            AdminHelperPart(),
+            FinderServicePart(),
+            CleanupReminderPart(),
+            LoginItemPart()
+        ]
+        if clearsTimeMachineMarks(bundleIdentifier: Bundle.main.bundleIdentifier ?? "") {
+            parts.append(TimeMachineMarksPart(controller: store.buildFolderBackup))
+        }
         return SelfUninstaller(
-            parts: [
-                DeletedAppsWatcherPart(),
-                AdminHelperPart(),
-                FinderServicePart(),
-                CleanupReminderPart(),
-                LoginItemPart()
-            ],
+            parts: parts,
             mover: LiveSelfUninstallFileMover(),
             setRunning: setRunning,
             otherCopies: { SelfUninstallPolicy.otherCopies(of: Bundle.main.bundleURL, bundleIdentifier: Bundle.main.bundleIdentifier ?? "") }
```

**File**: `purge/Services/SelfUninstaller.swift` (modified, +6/-2)
```diff
@@ -1,14 +1,18 @@
 import Combine
 import Foundation
 
-/// The background parts Uninstall Purge turns off (#330). Each is listed only
-/// when it is on, read from macOS when the sheet opens.
+/// The parts Uninstall Purge turns off (#330). Each is listed only when it is
+/// on, read from macOS when the sheet opens.
 enum SelfUninstallPart: String, CaseIterable, Sendable {
     case deletedAppsWatcher
     case adminHelper
     case finderService
     case cleanupReminder
     case loginItem
+    /// The backup exclusions Skip build folders in Time Machine set (#579).
+    /// They sit on the user's build folders, so nothing would take them away
+    /// once Purge and its list of them are gone.
+    case timeMachineMarks
 }
 
 /// One background part, behind a seam so tests never touch `SMAppService`,
```

**File**: `purge/Views/SelfUninstallSheet.swift` (modified, +4/-1)
```diff
@@ -289,6 +289,7 @@ struct SelfUninstallSheet: View {
         case .part(.finderService): return String(localized: "Finder right-click item")
         case .part(.cleanupReminder): return String(localized: "Cleanup reminder")
         case .part(.loginItem): return String(localized: "Launch at login")
+        case .part(.timeMachineMarks): return String(localized: "Skip build folders in Time Machine")
         case .data: return String(localized: "Settings and history")
         case .app: return String(localized: "Move Purge to the Trash")
         }
@@ -301,6 +302,7 @@ struct SelfUninstallSheet: View {
         case .part(.finderService): return "filemenu.and.selection"
         case .part(.cleanupReminder): return "bell"
         case .part(.loginItem): return "power"
+        case .part(.timeMachineMarks): return "clock.arrow.circlepath"
         case .data: return "folder"
         case .app: return "trash"
         }
@@ -312,6 +314,7 @@ struct SelfUninstallSheet: View {
             return String(localized: "Still in Login Items")
         case .part(.finderService): return String(localized: "Still in Finder’s menu")
         case .part(.cleanupReminder): return String(localized: "Still scheduled")
+        case .part(.timeMachineMarks): return String(localized: "Some folders still skip backups")
         case .data: return String(localized: "Nothing moved")
         case .app: return String(localized: "Not moved")
         }
@@ -320,7 +323,7 @@ struct SelfUninstallSheet: View {
     static func isListedInLoginItems(_ kind: SelfUninstaller.StepKind) -> Bool {
         switch kind {
         case .part(.deletedAppsWatcher), .part(.adminHelper), .part(.loginItem): return true
-        case .part(.finderService), .part(.cleanupReminder), .data, .app: return false
+        case .part(.finderService), .part(.cleanupReminder), .part(.timeMachineMarks), .data, .app: return false
         }
     }
 
```

#### Recent Merged Pull Requests:
- **PR #580** (2026-12-19): fix: clear Time Machine exclusions when Purge uninstalls itself (#579) (@jithin-sabu)
- **PR #577** (2026-12-18): fix: see an open file whose name lsof prints escaped (#576) (@jithin-sabu)
- **PR #575** (2026-12-18): fix: point the model block at an address that fails at once (#570) (@jithin-sabu)
- **PR #573** (2026-12-18): feat: delete a clean's items from its finished screen (#368) (@obadasemary)
- **PR #572** (2026-12-17): fix: warn that the models profile can stall macOS updates (#570) (@obadasemary)
- **PR #571** (closed): feat: add opt-in Settings toggle to delete permanently instead of Trash (#368) (@mvanhorn)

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

## X. point the model block at an address that fails at once

**RULE**:
When implementing operations in `PurgeTests/AppleIntelligenceModelReaderTests.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in jithin-sabu/purge-app. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b4b9fc57`: point the model block at an address that fails at once. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `PurgeTests/AppleIntelligenceModelReaderTests.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:

    /// A profile an earlier version installed still counts as Purge's block, so
    /// Download Again still waits for it to go, and it is the only one marked
    /// outdated (#570).
    @Test func earlierProfilesCountAsBlocksAndAsOutdated() throws {
        let file = FileManager.default.temporaryDirectory.appendingPathComponent("purge-ai-\(UUID().uuidString).plist")
        defer { try? FileManager.default.removeItem(at: file) }
        let earlier = try #require(AppleIntelligenceDownloadBlock.earlierBlockedURLs.first)
        let managed: [String: Any] = [
            "DownloadServerBaseURLOverride-com.apple.MobileAsset.UAF.FM.Visual": AppleIntelligenceDownloadBlock.blockedURL,
            "DownloadServerBaseURLOverride-com.apple.MobileAsset.UAF.FM.CodeLM": earlier,
            "DownloadServerBaseURLOverride-com.apple.MobileAsset.Other": "https://example.com/",
        ]
        try PropertyListSerialization.data(fromPropertyList: managed, format: .xml, options: 0).write(to: file)
        #expect(AppleIntelligenceDownloadBlock.installedBlocks(path: file.path)
            == ["com.apple.MobileAsset.UAF.FM.CodeLM", "com.apple.MobileAsset.UAF.FM.Visual"])
        #expect(AppleIn
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b4b9fc57` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
