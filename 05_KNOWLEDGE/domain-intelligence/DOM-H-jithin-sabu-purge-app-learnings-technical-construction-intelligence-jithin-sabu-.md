# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: jithin-sabu-purge-app-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "jithin-sabu-purge-app-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T04:43:16.351Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-jithin-sabu-purge-app-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jithin-sabu-purge-app-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T04:43:16.351Z`  
> **Learning ID**: `LEARN-EVO-jithin-sabu-purge-app-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from jithin-sabu-purge-app-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/jithin-sabu-purge-app-learnings.md`  
> **Source**: github ([https://github.com/jithin-sabu/purge-app](https://github.com/jithin-sabu/purge-app))  
> **Source Version**: `60f05622`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T04:42:26.800Z  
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
> **Harvest Timestamp**: 2026-12-30T04:42:26.794Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `jithin-sabu/purge-app`
- **Description**: Free up your Mac. Safely. A free, open-source native Mac app that clears the cache and junk your Mac piles up on its own. Files go to the Trash by default, so you can put them back.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 2306 stars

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

    /// The window opened. Scans as `startLaunchScans` does, unless Settings' Scan
    /// when Purge opens is off (#366). Steps already asked for start either way.
    /// `accessJustGranted` is the launch after macOS's "Quit & Reopen", where the
    /// grant asks for the scan whatever the switch says.
    func startScansOnOpen(accessJustGranted: Bool = false) {
        guard accessJustGranted || ScanOnOpenPreference.isEnabled(userDefaults: defaults) else {
            skippedScanOnOpen = true
            refreshPermission()
            startScanQueueIfIdle()
            return
        }
        startLaunchScans()
    }

    /// App Caches or Dev Tools was opened. The scan at launch normally covers both,
    /// so this scans only when Settings turned that off, or had it off when the window
    /// opened (#366).
    func requestCacheScanForOpenedTab() {
        guard skippedScanOnOpen || !ScanOnOpenPreference.isEnabled(userDefaults: defaults) else { return }
        requestScanIfNeeded(.cachesAndDevTools)
    }

    /// Scans what has no results yet, one step after another, in the order
    /// App Caches and Dev Tools, Large Files, apps, leftovers.
    func startLaunchScans() {
        skippedScanOnOpen = false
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
        requestScansIfNeeded(steps)
    }

    /// The Uninstaller opened, or its section changed: scan what it has not got.
    /// Command-line tools go first while that section is open (#578), so their
    /// short scan doesn't wait behind every app being measured. A step that is
    /// already running still finishes first.
    func requestUninstallerScans() {
        switch uninstallSection {
        case .installedApps, .leftovers:
            requestScansIfNeeded([.apps, .leftovers, .commandLineTools])
        case .commandLineTools:
            requestScansIfNeeded([.commandLineTools, .apps, .leftovers])
        }
    }

    private func requestScansIfNeeded(_ steps: [ScanStep]) {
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

    /// Purge is uninstalling itself: stops the queue, and remembers what it cut short.
    func pauseScansForUninstall() {
        scansPausedForUninstall = [scanQueue.active].compactMap { $0 } + scanQueue.pending
        stopScans()
    }

    /// The uninstall stopped. What it cut short runs again, whatever Settings' Scan
    /// when Purge opens says (#366). The Everything else walk is left out: its page
    /// offers to measure again.
    func resumeScansAfterUninstall() {
        scanQueue.enqueue(scansPausedForUninstall.filter {
            $0 != .everythingElse && !hasSessionResults(for: $0)
        })
        scansPausedForUninstall = []
        startScansOnOpen()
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
///
/// Each item runs in an autorelease pool of its own. The lanes loop over many
/// items without returning to a run loop, so the Foundation objects one item
/// made would otherwise stay in memory until the whole map is done.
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
        guard lanes > 1 else { return items.map { item in autoreleasepool { transform(item) } } }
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
                let value = autoreleasepool { transform(items[index]) }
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

                let steps = autoreleasepool { read(item) }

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
nonisolated final class CancellationFla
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
- **Issue #662** (2026-12-28): **Uninstalling while the app list loads can trash files another app still uses**
  *Symptoms*: Uninstalling an app while Purge is still loading the app list can move files to the Trash that another installed app still uses.  ## What happens  When you uninstall an app, Purge keeps any leftover another installed app shares, such as the settings two copies of one app use. It looked for those other apps in the list on screen. A scan empties that list when it starts and fills it app by app, and Stop leaves it short. An app that isn't on the list yet is missed.  ## What you would see  1. Have two copies of an app, such as one in Applications and one on an external drive. 2. Open the App Uninstaller, and uninstall one copy before the other shows up in the list. 3. The review sheet has the shared files ticked, without "Kept, still used by". They move to the Trash with the app. 4. The other copy opens without its settings.  The files are in the Trash, so you can put them back. The same can happen when you tap Retry on an app that would not move.  ## What should happen  Purge keeps the shared files, whatever the list shows at that moment.  Found in the safety review of 1.23.0 by reading the code, then confirmed with tests. Nobody has reported it.  Affected: v1.5.1 to v1.23.0. 

- **Issue #579** (2026-12-19): **Uninstall Purge leaves Time Machine exclusions on build folders**
  *Symptoms*: ## What happens  Skip build folders in Time Machine (#560, shipped in 1.22.0, off by default) sets the backup exclusion that `tmutil addexclusion` sets on build folders such as `node_modules` and `target`. Purge keeps the list of folders it marked in `backup-exclusions.json`, in its Application Support folder.  Uninstall Purge (#330) turns off five background parts: the deleted-app watcher, the admin helper, the Finder right-click item, the cleanup reminder and launch at login. The exclusions are not one of them.  - With "Also move settings and history to the Trash" ticked, the list goes to the Trash and the marks stay on the folders. - With it unticked, the list and the marks both stay.  Either way the folders stay out of backups with no app left to show or undo it. The only way to see them is `tmutil isexcluded <folder>`.  ## How much it matters  Only people who turned the setting on are affected. The marked folders are ones a Safe rule names in a project with a lockfile, so nothing is lost that can't be rebuilt, and a folder that gets replaced (a fresh `npm install`) loses the mark by itself. It is still a trace Purge leaves behind after it uninstalls itself.  ## Proposed fix  Add a part to Uninstall Purge, listed only when Purge's list has entries or can't be read. It turns the setting off and runs the existing clear pass (`BuildFolderBackupExclusion.clearAll`), which takes away only Purge's own marks, and only from a folder that is still the one it marked. A mark that ca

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

### Incident Patch 1: `0d715e1a` (2026-12-28)
**Commit Message**: fix: stop treating bin and obj beside a lone .sln as build output (#653)

dotnet build writes bin and obj beside each project file, not beside the
solution. A bin next to a lone .sln can be the user's own scripts, and it was
Safe, so a scheduled clean could take it. In every version since v1.4.0.

Only a .csproj, .fsproj or .vbproj unlocks them now. Skip build folders in Time
Machine also left such folders out of backups in v1.22.0, so while it is on the
next Dev Projects scan takes those marks off. It leaves a mark alone when it
can't list the folder beside it, and without Full Disk Access it looks only
where a limited scan may.

**File**: `PurgeTests/BuildFolderBackupExclusionTests.swift` (modified, +96/-0)
```diff
@@ -159,6 +159,102 @@ struct BuildFolderBackupExclusionTests {
         #expect(try Data(contentsOf: ledger.fileURL) == garbage)
     }
 
+    /// v1.22.0 took a `bin` beside a lone `.sln` for build output.
+    @Test("A listed bin that no project file vouches for goes back into backups")
+    func unprovenBuildOutputIsUnmarked() throws {
+        let fixture = try Fixture()
+        let ledger = ledger()
+        defer { try? FileManager.default.removeItem(at: ledger.fileURL) }
+        let scripts = try fixture.folder("solution/bin")
+        let output = try fixture.folder("project/bin")
+        let modules = try fixture.folder("app/node_modules")
+        let theirs = try fixture.folder("other/bin")
+        try Data().write(to: scripts.deletingLastPathComponent().appendingPathComponent("All.sln"))
+        try Data().write(to: output.deletingLastPathComponent().appendingPathComponent("App.csproj"))
+        _ = BuildFolderBackupExclusion.mark([scripts.path, output.path, modules.path], ledger: ledger)
+        try setExcluded(true, theirs)
+
+        #expect(BuildFolderBackupExclusion.clearMarksOnUnprovenBuildOutput(ledger: ledger, access: { .full }) == [scripts.path])
+
+        #expect(BuildFolderBackupExclusion.isExcluded(scripts.path) == false)
+        for kept in [output, modules, theirs] {
+            #expect(BuildFolderBackupExclusion.isExcluded(kept.path) == true, "\(kept.path)")
+        }
+        #expect(BuildFolderBackupExclusion.listedCount(ledger: ledger) == 2)
+    }
+
+    @Test("Without Full Disk Access, a listed bin a limited scan may not look at keeps its mark")
+    func limitedScanLeavesProtectedMarks() throws {
+        let fixture = try Fixture()
+        let ledger = ledger()
+        defer { try? FileManager.default.removeItem(at: ledger.fileURL) }
+        let home = try fixture.folder("home")
+        let open = try fixture.folder("home/Developer/solution/bin")
+        let guarded = try fixture.folder("home/Documents/solution/bin")
+        let outside = try fixture.folder("drive/solution/bin")
+        // Marked as a real folder, then moved away with a link left in its place.
+        let linked = try fixture.folder("home/Developer/moved/bin")
+        _ = BuildFolderBackupExclusion.mark([open.path, guarded.path, outside.path, linked.path], ledger: ledger)
+        let away = outside.deletingLastPathComponent().appendingPathComponent("moved")
+        try FileManager.default.moveItem(at: linked.deletingLastPathComponent(), to: away)
+        try FileManager.default.createSymbolicLink(at: linked.deletingLastPathComponent(), withDestinationURL: away)
+
+        #expect(BuildFolderBackupExclusion.clearMarksOnUnprovenBuildOutput(ledger: ledger, home: home, access: { .limited }) == [open.path])
+        for kept in [guarded, outside, linked] {
+            #expect(BuildFolderBackupExclusion.isExcluded(kept.path) == true, "\(kept.path)")
+        }
+        #expect(BuildFolderBackupExclusion.clearMarksOnUnprovenBuildOutput(ledger: ledger, home: home, access: { .full }) == [guarded.path, outside.path, linked.path])
+    }
+
+    @Test("A mark stays when the folder beside it can't be listed, was replaced or is locked")
+    func marksTheRepairCannotJudgeOrChangeStay() throws {
+        let fixture = try Fixture()
+        let ledger = ledger()
+        defer { try? FileManager.default.removeItem(at: ledger.fileURL) }
+        let unlisted = try fixture.folder("unlisted/bin")
+        let replaced = try fixture.folder("replaced/bin")
+        let locked = try fixture.folder("locked/bin")
+        _ = BuildFolderBackupExclusion.mark([unlisted.path, replaced.path, locked.path], ledger: ledger)
+
+        let parent = unlisted.deletingLastPathComponent().path
+        try FileManager.default.setAttributes([.posixPermissions: 0o311], ofItemAtPath: parent)
+        defer { try? FileManager.default.setAttributes([.posixPermissions: 0o755], ofItemAtPath: parent) }
+        // The same name, marked by someone else.
+        try FileManager.default.moveItem(at: replaced, to: replaced.deletingLastPathComponent().appendingPathComponent("old"))
+        _ = try fixture.folder("replaced/bin")
+        try setExcluded(true, replaced)
+        try #require(chflags(locked.path, UInt32(UF_IMMUTABLE)) == 0)
+        defer { chflags(locked.path, 0) }
+
+        #expect(BuildFolderBackupExclusion.clearMarksOnUnprovenBuildOutput(ledger: ledger, access: { .full }).isEmpty)
+        for kept in [unlisted, replaced, locked] {
+            #expect(BuildFolderBackupExclusion.isExcluded(kept.path) == true, "\(kept.path)")
+        }
+        #expect(BuildFolderBackupExclusion.listedCount(ledger: ledger) == 3, "a later scan tries again")
+    }
+
+    @Test("A folder that just lost its mark isn't marked again by the same pass")
+    func clearedFolderIsNotMarkedAgain() async throws {
+        let fixture = try Fixture()
+        let ledger = ledger()
+        defer { try? FileManager.default.removeItem(at: l
```

**File**: `PurgeTests/ProjectArtifactCatalogTests.swift` (modified, +14/-0)
```diff
@@ -164,6 +164,20 @@ struct AnchoredArtifactTests {
         )
     }
 
+    /// `dotnet build` writes `bin` and `obj` beside each project file. Beside a
+    /// lone solution a `bin` is as likely the user's own scripts, and it would
+    /// be Safe, so a scheduled clean would take it.
+    @Test(arguments: ["bin", "obj"])
+    func aSolutionAloneDoesNotUnlockBuildOutput(folder: String) throws {
+        let solution = try ProjectFixture(files: ["All.sln", "\(folder)/deploy.sh"], folders: ["src/App/\(folder)"])
+        defer { solution.cleanUp() }
+        #expect(!DeletionSafetyPolicy.isWhitelistedProjectArtifactPath(solution.url(folder), home: solution.containingHome))
+
+        let both = try ProjectFixture(files: ["All.sln", "App.csproj"], folders: [folder])
+        defer { both.cleanUp() }
+        #expect(DeletionSafetyPolicy.isWhitelistedProjectArtifactPath(both.url(folder), home: both.containingHome))
+    }
+
     @Test("a nested artifact anchors on the project root, not its parent folder")
     func nestedArtifactAnchorsOnRoot() throws {
         let fixture = try ProjectFixture(files: ["ios/Podfile"], folders: ["ios/Pods"])
```

**File**: `purge/Models/ProjectArtifactCatalog.swift` (modified, +5/-2)
```diff
@@ -259,11 +259,14 @@ nonisolated enum ProjectArtifactCatalog {
 
         // MARK: .NET
 
+        // A project file, not a solution: `dotnet build` writes `bin` and `obj`
+        // beside each project file, so a `bin` beside a lone `.sln` is as likely
+        // the user's own scripts, which no build brings back.
         .init(kind: .dotnetBin, projectType: .dotnet, folder: "bin",
-              rootMarkers: [], rootMarkerExtensions: ["csproj", "fsproj", "vbproj", "sln"], rebuildMarkers: [],
+              rootMarkers: [], rootMarkerExtensions: ["csproj", "fsproj", "vbproj"], rebuildMarkers: [],
               reinstall: .command("cd \"{root}\" && dotnet build")),
         .init(kind: .dotnetObj, projectType: .dotnet, folder: "obj",
-              rootMarkers: [], rootMarkerExtensions: ["csproj", "fsproj", "vbproj", "sln"], rebuildMarkers: [],
+              rootMarkers: [], rootMarkerExtensions: ["csproj", "fsproj", "vbproj"], rebuildMarkers: [],
               reinstall: .command("cd \"{root}\" && dotnet build")),
 
         // MARK: PHP / Ruby
```

**File**: `purge/Services/BuildFolderBackupController.swift` (modified, +13/-3)
```diff
@@ -34,9 +34,14 @@ final class BuildFolderBackupController: ObservableObject {
 
     private let defaults: UserDefaults
     let ledger: BuildFolderBackupExclusion.Ledger
+    private let access: @Sendable () -> ScanAccess
     private var lastPass: Task<Void, Never>?
 
-    init(defaults: UserDefaults, ledger: BuildFolderBackupExclusion.Ledger) {
+    init(
+        defaults: UserDefaults, ledger: BuildFolderBackupExclusion.Ledger,
+        access: @escaping @Sendable () -> ScanAccess = { PermissionChecker().hasFullDiskAccess() ? .full : .limited }
+    ) {
+        self.access = access
         self.defaults = defaults
         self.ledger = ledger
         isOn = defaults.bool(forKey: BuildFolderBackupExclusion.userDefaultsKey)
@@ -112,13 +117,18 @@ final class BuildFolderBackupController: ObservableObject {
 
     /// Marks the eligible folders in `artifacts` while the switch is on.
     func markIfOn(_ artifacts: [ProjectCacheArtifact]) {
-        enqueue { [ledger] in
+        enqueue { [ledger, access] in
             // Read when the pass starts, so a pass queued before the switch
             // went off marks nothing.
             guard self.isOn else { return }
             let result = await Task.detached(priority: .utility) {
+                let cleared = BuildFolderBackupExclusion.clearMarksOnUnprovenBuildOutput(ledger: ledger, access: access)
                 // Off the main actor: the added folders may be read from disk.
-                BuildFolderBackupExclusion.mark(BuildFolderBackupExclusion.candidates(artifacts), ledger: ledger)
+                // Not a folder that just lost its mark: its project file went
+                // after the scan listed it. Without case, as most drives compare.
+                let lost = Set(cleared.map { $0.lowercased() })
+                let candidates = BuildFolderBackupExclusion.candidates(artifacts).filter { !lost.contains($0.path.lowercased()) }
+                return BuildFolderBackupExclusion.mark(candidates, ledger: ledger)
             }.value
             self.failedToClearCount = 0
             self.listUnreadable = result.listUnreadable
```

**File**: `purge/Services/BuildFolderBackupExclusion.swift` (modified, +37/-0)
```diff
@@ -229,6 +229,43 @@ nonisolated enum BuildFolderBackupExclusion {
         return result
     }
 
+    /// v1.22.0 also marked a `bin` or `obj` beside a lone `.sln`, which can hold
+    /// the user's own files, and those then stayed out of backups. Takes the mark
+    /// off each listed one that no project file vouches for, so Time Machine
+    /// keeps it again, and returns those. Without Full Disk Access it looks only
+    /// where a limited scan may; the rest waits for a full one. Blocking: call
+    /// it off the main actor.
+    static func clearMarksOnUnprovenBuildOutput(
+        ledger: Ledger,
+        home: URL = FileManager.default.homeDirectoryForCurrentUser,
+        access: () -> ScanAccess
+    ) -> Set<String> {
+        guard let listed = ledger.reload()?.filter({ ["bin", "obj"].contains(($0.key as NSString).lastPathComponent) }),
+              !listed.isEmpty else { return [] }
+        let access = access()
+        var cleared: [String: Mark] = [:]
+        for (path, mark) in listed {
+            let url = URL(fileURLWithPath: path, isDirectory: true)
+            let project = url.deletingLastPathComponent()
+            guard access == .full || (PathContainment.isInside(path, home.path)
+                      && ProtectedLocations.resolvedStayingInside(path, root: home) != nil),
+                  ProtectedLocations.isReadable(url, access: access, home: home),
+                  // A folder that can't be listed may still hold a project file.
+                  (try? FileManager.default.contentsOfDirectory(atPath: project.path)) != nil,
+                  let rules = ProjectArtifactCatalog.rulesByFolderName[url.lastPathComponent],
+                  !rules.contains(where: { $0.matchesRoot(project) }),
+                  case .ours(let identity) = ownership(path, mark),
+                  setExcluded(false, path: path, identity: identity) == .done else { continue }
+            cleared[path] = mark
+        }
+        guard !cleared.isEmpty else { return [] }
+        _ = ledger.update { entries in
+            for (path, mark) in cleared where entries[path] == mark { entries.removeValue(forKey: path) }
+            return true
+        }
+        return Set(cleared.keys)
+    }
+
     struct ClearResult: Equatable, Sendable {
         /// Marks taken away.
         var cleared = 0
```

---

### Incident Patch 2: `fdacacc6` (2026-12-28)
**Commit Message**: fix: offer DaVinci Resolve's CacheClip folder as Check First (#664)

* fix: offer DaVinci Resolve's CacheClip folder as Check First

~/Movies/CacheClip holds two kinds of files. Resolve renders the render
cache again by itself. It makes optimized media again only when the user
picks Generate Optimized Media, so the folder is not Safe.

Clean Safe Items and scheduled cleans no longer take it. The folder stays
in the allowlist, so the user can still pick it. The explanation now says
which part comes back by itself, in every language.

A new test checks that the folder doesn't count as Safe cleanup. The
safety notes have an entry for v1.8.1 to v1.23.0.

* docs: link the CacheClip safety note to its pull request

**File**: `PurgeTests/AllowlistAuditTests.swift` (modified, +42/-1)
```diff
@@ -101,6 +101,47 @@ struct AllowlistNoLongerSafeTests {
         #expect(info.level == .medium, "\(label) is \(info.level)")
     }
 
+    /// DaVinci Resolve's `CacheClip` holds its render cache, which Resolve renders
+    /// again by itself, and optimized media, which it makes again only when the
+    /// user picks Generate Optimized Media. The second half forces the same row
+    /// Safe, to show the first is kept out by its level. Nothing is moved.
+    @MainActor
+    @Test
+    func resolveCacheClipIsNotSafeCleanup() throws {
+        let info = ExplanationResolver.initialSafetyForCacheFolder(
+            folderName: "CacheClip", friendlyHeadline: "CacheClip", path: AuditPaths.url("Movies/CacheClip")
+        )
+        #expect(info.level == .medium)
+
+        let scans = FakeScans()
+        defer { scans.cleanUp() }
+        scans.hasAccess = true
+        let store = scans.makeStore()
+        func row(_ safetyInfo: SafetyInfo) -> CacheItem {
+            CacheItem(
+                definitionKey: "davinci-cacheclip",
+                location: CacheLocation(
+                    path: AuditPaths.url("Movies/CacheClip"),
+                    sizeBytes: 1_000,
+                    lastModified: .distantPast,
+                    folderName: "CacheClip"
+                ),
+                appName: safetyInfo.headline,
+                safetyInfo: safetyInfo,
+                gitStatus: .clean
+            )
+        }
+
+        store.cacheItems = [row(info)]
+        #expect(store.manualSafeCleanupCandidates().isEmpty)
+        #expect(store.safeCleanupSummary.appCacheBytes == 0)
+
+        store.cacheItems = [row(SafetyInfo(
+            level: .safe, headline: "CacheClip", explanation: "", recoverySteps: "", reinstallCommand: nil
+        ))]
+        #expect(store.safeCleanupSummary.appCacheBytes == 1_000)
+    }
+
     /// Project `.gradle` folders share the old key and stay Safe; only the global
     /// `~/.gradle/caches` row moved.
     @Test
@@ -811,7 +852,7 @@ struct AllowlistAdditionTests {
 
     @Test(arguments: [
         ("Device Software Updates", SafetyLevel.safe),
-        ("CacheClip", .safe),
+        ("CacheClip", .medium),
         ("Aerial Wallpaper Videos", .medium),
         ("Messages Previews", .safe),
         ("Mail Downloads", .medium),
```

**File**: `PurgeTests/SafetyAllowlistSummaryTests.swift` (modified, +1/-1)
```diff
@@ -45,7 +45,7 @@ struct SafetyAllowlistSummaryTests {
         }
     }
 
-    /// DaVinci Resolve's `~/Movies/CacheClip` is allowlisted and Safe, so the
+    /// DaVinci Resolve's `~/Movies/CacheClip` is allowlisted (Check First), so the
     /// line must not say cleaning never touches movies.
     @Test
     func moviesIsNotNamedWhileCacheClipIsCleaned() {
```

**File**: `docs/safety-notes.md` (modified, +38/-0)
```diff
@@ -11,6 +11,44 @@ that belongs here, [SECURITY.md](../SECURITY.md) says how to report it.
 
 Newest first.
 
+## 2026-12-28: DaVinci Resolve's optimized media was Safe to Clean
+
+**Found internally** while reviewing which video editors Purge covers, no report. **Fixed:** [#664](https://github.com/jithin-sabu/purge-app/pull/664), not shipped yet. **Affected:** v1.8.1 to v1.23.0.
+
+### What happened
+
+DaVinci Resolve keeps two kinds of files in `~/Movies/CacheClip`. It renders
+the render cache again by itself while caching is on. Optimized media is
+different: these are lighter copies of the user's clips, made only when the
+user picks Generate Optimized Media. The
+[Resolve 14.3 manual](https://documents.blackmagicdesign.com/UserManuals/DaVinci_Resolve_14_Reference_Manual.pdf)
+says both go to the same folder and that optimized media is kept until it is
+deleted. In a
+[thread on Blackmagic's forum](https://forum.blackmagicdesign.com/viewtopic.php?t=60000),
+one user deleted the folder's contents and saw clips go offline until they
+generated the media again.
+
+Purge offered the whole folder as Safe to Clean, and its explanation said
+Resolve renders everything again as you work.
+
+### Who was affected
+
+Nobody reported a loss. Anyone who ran Clean Safe Items or a scheduled clean
+with this folder present had it moved to the Trash. The original clips were
+never touched, but making optimized media again takes time on a large project.
+
+### What changed
+
+The folder is Check First, so only a clean where the user picks it can take it.
+The explanation says which part Resolve makes again only when asked.
+
+### What would have caught it earlier
+
+Checking each part of a folder against the app's own manual, not only the part
+the folder is best known for. `resolveCacheClipIsNotSafeCleanup` in
+[`PurgeTests/AllowlistAuditTests.swift`](../PurgeTests/AllowlistAuditTests.swift)
+fails if the folder counts as Safe again.
+
 ## 2026-12-26: An audit found five removals that could take too much
 
 **Found internally** in an audit of the whole code base, no report. **Fixed:** [#651](https://github.com/jithin-sabu/purge-app/pull/651), [#652](https://github.com/jithin-sabu/purge-app/pull/652), [#653](https://github.com/jithin-sabu/purge-app/pull/653), [#654](https://github.com/jithin-sabu/purge-app/pull/654) and [#655](https://github.com/jithin-sabu/purge-app/pull/655), shipped in v1.23.0. **Affected:** the versions named below, up to v1.22.0.
```

**File**: `purge/Resources/explanations.json` (modified, +2/-2)
```diff
@@ -3363,8 +3363,8 @@
   {
     "key": "davinci-cacheclip",
     "display_name": "DaVinci Resolve Render Cache",
-    "tag": "safe",
-    "explanation": "Render cache and optimized media DaVinci Resolve keeps in your Movies folder. Resolve renders it again as you work, which takes time on large projects.",
+    "tag": "medium",
+    "explanation": "Render cache and optimized media from DaVinci Resolve. Resolve renders the cache again as you work, but makes optimized media again only if you ask it to.",
     "bundle_ids": [],
     "aliases": [
       "CacheClip"
```

**File**: `purge/ar.lproj/Explanations.strings` (modified, +1/-1)
```diff
@@ -318,7 +318,7 @@
 "Rebar3 Cache" = "ذاكرة Rebar3 المؤقتة";
 "Records of app crashes saved by macOS. Safe to delete. These are only useful if you are reporting a bug to an app developer." = "سجلات أعطال التطبيقات التي يحفظها macOS. آمنة للحذف. لا تفيد إلا إن كنت تبلّغ مطوّر التطبيق عن خطأ.";
 "Reminders Service" = "خدمة التذكيرات";
-"Render cache and optimized media DaVinci Resolve keeps in your Movies folder. Resolve renders it again as you work, which takes time on large projects." = "ذاكرة العرض المؤقتة والوسائط المحسّنة من DaVinci Resolve في مجلد الأفلام. يعيد Resolve إنشاءها أثناء العمل، وهذا يستغرق وقتًا في المشاريع الكبيرة.";
+"Render cache and optimized media from DaVinci Resolve. Resolve renders the cache again as you work, but makes optimized media again only if you ask it to." = "ذاكرة العرض المؤقتة والوسائط المحسّنة من DaVinci Resolve. يعيد Resolve إنشاء الذاكرة المؤقتة أثناء العمل، أما الوسائط المحسّنة فلا يعيد إنشاءها إلا بطلب منك.";
 "Rendered frames EffectCraft keeps so effects preview without rendering again. Safe to delete; EffectCraft renders them again when you open a project." = "إطارات معروضة يحفظها EffectCraft لمعاينة التأثيرات دون إعادة عرضها. آمنة للحذف؛ يعيد EffectCraft عرضها عند فتح مشروع.";
 "Rendered previews and conformed audio from Premiere Pro and After Effects. The apps rebuild them on next launch, which can take minutes on large projects." = "معاينات معروضة وصوت مُطابق من Premiere Pro وAfter Effects. يعيد التطبيقان بناءها عند التشغيل التالي، وقد يستغرق ذلك دقائق في المشاريع الكبيرة.";
 "RevenueCat Purchases" = "مشتريات RevenueCat";
```

**File**: `purge/pt-BR.lproj/Explanations.strings` (modified, +1/-1)
```diff
@@ -317,7 +317,7 @@
 "Rebar3 Cache" = "Cache do Rebar3";
 "Records of app crashes saved by macOS. Safe to delete. These are only useful if you are reporting a bug to an app developer." = "Registros de falhas de apps salvos pelo macOS. Pode apagar. Só servem para relatar um bug ao desenvolvedor do app.";
 "Reminders Service" = "Serviço de Lembretes";
-"Render cache and optimized media DaVinci Resolve keeps in your Movies folder. Resolve renders it again as you work, which takes time on large projects." = "Cache de render e mídia otimizada do DaVinci Resolve na pasta Filmes. O Resolve renderiza de novo ao trabalhar, o que demora em projetos grandes.";
+"Render cache and optimized media from DaVinci Resolve. Resolve renders the cache again as you work, but makes optimized media again only if you ask it to." = "Cache de render e mídia otimizada do DaVinci Resolve. O Resolve renderiza o cache de novo ao trabalhar, mas só recria a mídia otimizada se você pedir.";
 "Rendered frames EffectCraft keeps so effects preview without rendering again. Safe to delete; EffectCraft renders them again when you open a project." = "Quadros que o EffectCraft guarda para prévias sem renderizar de novo. Pode apagar; o EffectCraft os renderiza de novo ao abrir um projeto.";
 "Rendered previews and conformed audio from Premiere Pro and After Effects. The apps rebuild them on next launch, which can take minutes on large projects." = "Prévias renderizadas e áudio conformado do Premiere Pro e do After Effects. Os apps os recriam ao abrir, o que pode levar minutos em projetos grandes.";
 "RevenueCat Purchases" = "Compras RevenueCat";
```

**File**: `purge/ru.lproj/Explanations.strings` (modified, +1/-1)
```diff
@@ -318,7 +318,7 @@
 "Rebar3 Cache" = "Кэш Rebar3";
 "Records of app crashes saved by macOS. Safe to delete. These are only useful if you are reporting a bug to an app developer." = "Записи macOS о сбоях приложений. Можно удалить. Они нужны, только если вы сообщаете разработчику об ошибке.";
 "Reminders Service" = "Служба напоминаний";
-"Render cache and optimized media DaVinci Resolve keeps in your Movies folder. Resolve renders it again as you work, which takes time on large projects." = "Кэш рендеринга и оптимизированные медиа DaVinci Resolve в «Фильмах». Resolve создаст их снова по ходу работы, это долго.";
+"Render cache and optimized media from DaVinci Resolve. Resolve renders the cache again as you work, but makes optimized media again only if you ask it to." = "Кэш рендеринга и оптимизированные медиа DaVinci Resolve. Кэш создаётся снова сам, оптимизированные медиа — только по запросу.";
 "Rendered frames EffectCraft keeps so effects preview without rendering again. Safe to delete; EffectCraft renders them again when you open a project." = "Кадры EffectCraft для превью эффектов без рендеринга. Можно удалить: EffectCraft отрендерит их при открытии проекта.";
 "Rendered previews and conformed audio from Premiere Pro and After Effects. The apps rebuild them on next launch, which can take minutes on large projects." = "Превью и подготовленное аудио Premiere Pro и After Effects. Создаются заново при запуске; на больших проектах это минуты.";
 "RevenueCat Purchases" = "Покупки RevenueCat";
```

**File**: `purge/tr.lproj/Explanations.strings` (modified, +1/-1)
```diff
@@ -813,7 +813,7 @@
 "iPhone, iPad or iPod updates Finder downloaded to update or restore a device, often 5 to 8 GB each. Finder downloads the current one again when needed." = "Finder'ın aygıt güncelleme veya geri yükleme için indirdiği iPhone, iPad, iPod güncellemeleri (çoğu 5 ila 8 GB). Finder gerekince en yenisini indirir.";
 
 "DaVinci Resolve Render Cache" = "DaVinci Resolve Render Önbelleği";
-"Render cache and optimized media DaVinci Resolve keeps in your Movies folder. Resolve renders it again as you work, which takes time on large projects." = "DaVinci Resolve'un Filmler klasöründeki render önbelleği ve optimize medya. Siz çalışırken Resolve yeniden işler; büyük projelerde zaman alır.";
+"Render cache and optimized media from DaVinci Resolve. Resolve renders the cache again as you work, but makes optimized media again only if you ask it to." = "DaVinci Resolve'un render önbelleği ve optimize medyası. Resolve önbelleği siz çalışırken yeniden işler, optimize medyayı ise yalnızca isterseniz.";
 
 "Aerial Wallpaper Videos" = "Aerial Duvar Kâğıdı Videoları";
 "Videos for the macOS aerial wallpapers and screen savers, often several GB. Nothing is lost, but the ones you use, and maybe others, download again." = "macOS aerial duvar kâğıtları ve ekran koruyucuları için videolar; çoğunlukla birkaç GB. Hiçbir şey kaybolmaz ancak kullandıklarınız ve belki diğerleri yeniden indirilir.";
```

---

### Incident Patch 3: `aa259b04` (2026-12-28)
**Commit Message**: fix: check the kept copy right before an extra copy goes (#652)

Delete extra copies trusted the list from the scan. If the copy it keeps was
deleted or edited after that, it moved the last good one to the Trash. Retry
had the same gap, and so did Delete Now, which deletes permanently.

The scan now stamps each copy when it compares them. DuplicateKeeperCheck looks
at both files right before each move, again on Retry, and at the kept file
before Delete Now deletes a copy. When only a file's change time moved, it reads
the file again and compares the contents. On exFAT and FAT, which keep no change
time, it always does. A copy that stays is listed with the reason.

The safety notes get one entry for this and the four fixes before it (#651,
#653, #654, #655).

**File**: `CLAUDE.md` (modified, +3/-2)
```diff
@@ -54,6 +54,7 @@ Cloud sessions run on Linux, so they can build no Swift code. Run the three Linu
   - Eleven rules in `evaluate` allow a path by its shape and have no entry: Application Support caches, Chromium caches outside it, container caches, Telegram media, gem downloads, Unity Asset Store downloads (#474), unfinished downloads, editor workspace storage, old CLI versions, Gradle leftovers and VN projects (#591). `isOfferedForCleanup` asks `DeletionSafetyPolicy.shapeLinkRefusesDeletion` for them (#424). The rule is the same, with the folder the shape names in place of the entry (`shapeMatchedFolder`): the cache folder, a container's `Data/Library/Caches`, Telegram's `media`, a gem `cache` folder, a Unity `Asset Store` folder, or the entry itself. The links macOS makes in an app container are not on the way to `Caches`, so they refuse nothing. A new shape rule, or a new shape in an old one, needs a row in `shapeMatchedFolder` and in `ShapeLinkTests`. The shape rules outside home (old browser frameworks, macOS installers, the clang module cache) and the project rules, which follow #190, have no such check.
   - A scheduled clean and the Clean Safe Junk shortcut leave a build cache in use alone, because both can start with nobody at the Mac while a build is running. `PurgeStore.performScheduledClean` and `IntentRouter.cleanSafeJunk` pass `BuildCacheInUseCheck` to `FileDeleter.deleteItems`, which asks it about each item right before the move. A build cache stays when a process has something open in it (`lsof`), names it on its command line (`KERN_PROCARGS2`, which gives the program and arguments in one read; a running `npx` server has nothing open in `~/.npm/_npx`), or is a build tool that keeps its cache there (`toolsByCacheFolder`), and when either list, or the arguments of a running interpreter such as `node`, can't be read. Both lists hold only the user's own processes, so another account's tool using the cache is not seen. A new Safe cache of a build tool needs a row in `toolsByCacheFolder`: `everySafeToolCacheHasARow` fails without one for a fixed Dev Tools cache, and `everyKnownToolFolderInLibraryCachesHasARow` for a folder App Caches finds in `~/Library/Caches` by an alias of a Safe `packages` or `build` entry in `explanations.json`. Any other item is free without a look, because browsers and most apps keep their caches open all day. A clean the user starts in Purge with one click (Clean Safe Items, the menu bar's Clean, the first scheduled clean's list) doesn't pass the check. The confirm sheet does (#567): `BuildCacheInUseOwners` names what is using each build cache on it, in a note above the list, and a normal app gets a Quit button there (a compiler or build driver inside an app's bundle is that app's only when the app is above it in the process tree, so a terminal `xcodebuild` is a build with no button), which sends the app's own Quit and never a force quit, only on a click, and never to Purge, an app in `/System` or an app with no Dock icon. A tool outside any bundle is shown as the normal app above it in the process tree (`proc_pidinfo`; the private responsible-process call is not used), so an `npx` server Claude started reads as Claude. A tool with no app above it, or one started in a terminal app (`terminalBundles`, or any app that starts the tool's shell through `login`), gets a Stop button: `PurgeStore.askToClose` sends SIGTERM, never SIGKILL, only on a click, and only to a process that still has the program path and start time the sheet found (`BuildCacheInUseOwners.isStillRunning`), never to Purge, launchd or a program in `/System`, `/usr/libexec`, `/usr/sbin`, `/sbin` or `/Library/Apple`. A build never gets a button. The sheet's main button leaves the picks in use where they are and passes `confirmedCleanInUseCheck` for the rest, so a tool that started again keeps its cache. Clean Anyway moves every pick with no check, as before. When the lists can't be read, a clean confirmed on the sheet goes ahead. A kept cache has no Retry. The Retry of any other failed row from a clean confirmed on the sheet asks `confirmedCleanInUseCheck` again first (`DeletionSession.checksBuildCachesInUse`), and not after Clean Anyway. The command-line tool removal sheet has the same Quit and Stop buttons, through the same `askToClose`, when a process holds files in a ticked tool's folder. There the removal is refused until the files are free, with no Clean Anyway. A click on Quit or Stop never starts the removal: that takes its own click, which checks the open files again. After a refusal the sheet only watches the processes that refusal found (`updateCommandLineToolsInUse`), because the background jobs Purge started again hold the same files. There a process `lsof` listed earns a button only when it was already running before the listing began, so its id can't have changed hands, and an app earns Quit only when it opened no later than that process (`BuildCacheInUseOwners.holding`). `PurgeTests/BuildCacheIn
```

**File**: `PurgeTests/DuplicateKeeperCheckTests.swift` (added, +300/-0)
```diff
@@ -0,0 +1,300 @@
+import Foundation
+import Testing
+@testable import Purge
+
+/// Delete extra copies promises to keep one good copy. The list it works from can
+/// be days old, so each copy moves only while the kept one is still there and
+/// both are still the files that were compared.
+@MainActor
+@Suite("Delete extra copies keeps a copy that is really there")
+struct DuplicateKeeperCheckTests {
+    private let fm = FileManager.default
+
+    /// Two identical files in a throwaway home, scanned, with the review open.
+    @MainActor
+    private final class Fixture {
+        let home: URL
+        let keeper: URL
+        let copy: URL
+        let trash = FakeTrash()
+        let scans = FakeScans()
+        let store: PurgeStore
+
+        init(keeperName: String = "Movies/film.bin", copyName: String = "Downloads/film copy.bin") async throws {
+            let fm = FileManager.default
+            home = fm.temporaryDirectory.appendingPathComponent("purge-keeper-\(UUID().uuidString)", isDirectory: true)
+            keeper = home.appendingPathComponent(keeperName)
+            copy = home.appendingPathComponent(copyName)
+            let date = Date(timeIntervalSince1970: 1_700_000_000)
+            for url in [keeper, copy] {
+                try fm.createDirectory(at: url.deletingLastPathComponent(), withIntermediateDirectories: true)
+                try Data(repeating: 0x5A, count: 64 * 1024).write(to: url)
+                try fm.setAttributes([.modificationDate: date], ofItemAtPath: url.path)
+            }
+            scans.hasAccess = true
+            scans.largeFileEvents = [keeper, copy].map {
+                .file(LargeFile(path: $0, sizeBytes: 64 * 1024, lastUsed: date, category: .other))
+            }
+            store = scans.makeStore(fileDeleter: FileDeleter(home: home, trash: trash.trash))
+            await store.scanLargeFiles()
+            let store = store
+            try #require(await eventually { !store.largeFileDuplicates.isChecking && !store.largeFileDuplicates.index.isEmpty })
+            store.requestDuplicateCleanup()
+            try #require(store.pendingDuplicateCleanup?.sets.count == 1)
+        }
+
+        /// Confirms the review, keeping `keeper`.
+        func confirm() async throws {
+            let set = try #require(store.pendingDuplicateCleanup?.sets.first)
+            await store.confirmDuplicateCleanup(keeperByGroupID: [set.id: keeper.standardizedFileURL.path])
+        }
+
+        var copyPath: String { copy.standardizedFileURL.path }
+
+        func cleanUp() {
+            scans.cleanUp()
+            try? FileManager.default.removeItem(at: home)
+        }
+    }
+
+    /// Nothing moved, and the finished screen says why.
+    private func expectCopyStayed(_ fixture: Fixture, _ comment: Comment) throws {
+        #expect(fixture.trash.trashedPaths == [], comment)
+        let session = try #require(fixture.store.manualDeletionSession)
+        #expect(session.failedItems.map(\.path) == [fixture.copyPath], comment)
+        #expect(session.failedItems.first?.reason.explanation.hasPrefix("One of these copies") == true, comment)
+        #expect(session.failedItems.first?.reason.showsRetry == false, comment)
+    }
+
+    @Test func anUnchangedPairLosesItsExtraCopy() async throws {
+        let fixture = try await Fixture()
+        defer { fixture.cleanUp() }
+        try await fixture.confirm()
+        #expect(fixture.trash.trashedPaths == [fixture.copyPath])
+        #expect(fixture.store.manualDeletionSession?.failedItems.isEmpty == true)
+    }
+
+    @Test func aCopyStaysWhenTheKeptOneIsGone() async throws {
+        let fixture = try await Fixture()
+        defer { fixture.cleanUp() }
+        try fm.removeItem(at: fixture.keeper)
+        try await fixture.confirm()
+        try expectCopyStayed(fixture, "the kept file was deleted")
+    }
+
+    @Test func aCopyStaysWhenEitherFileWasEdited() async throws {
+        for editsKeeper in [true, false] {
+            let fixture = try await Fixture()
+            defer { fixture.cleanUp() }
+            // The same size, so only the date tells.
+            try Data(repeating: 0x33, count: 64 * 1024).write(to: editsKeeper ? fixture.keeper : fixture.copy)
+            try await fixture.confirm()
+            try expectCopyStayed(fixture, "edited the \(editsKeeper ? "kept file" : "copy")")
+        }
+    }
+
+    /// An app can edit a file and put its date back. Only the change time tells,
+    /// and a Finder tag moves that too, so then the contents are read again.
+    @Test func anEditThatPutsTheDateBackIsSeenAndATagIsNotAnEdit() async throws {
+        let edited = try await Fixture()
+        defer { edited.cleanUp() }
+        let date = try #require(fm.attributesOfItem(atPath: edited.keeper.path)[.modificationDate] as? Date)
+        try Data(repeating: 0x33, count: 64 * 1024).write(to: edited.keeper)
+        try fm.setAttributes([.modificationDate: date], ofItemAtPath: edited.k
```

**File**: `PurgeTests/TrashedCopyTests.swift` (modified, +34/-0)
```diff
@@ -601,6 +601,40 @@ struct TrashedCopyAccountingTests {
         #expect(CleanupLedgerStore.HistorySnapshot(saved).bytesMovedToTrash == 5)
     }
 
+    /// Delete extra copies kept one file and moved the other here. Nothing deleted
+    /// from the Trash comes back, so the kept one is looked at once more.
+    @Test func anExtraCopyStaysInTheTrashOnceTheKeptOneIsGone() async throws {
+        defer { fixture.cleanUp() }
+        let scans = FakeScans()
+        defer { scans.cleanUp() }
+        let kept = ["one", "two"].map { fixture.root.appendingPathComponent($0) }
+        var sets: [DuplicateCopySet] = []
+        var copies: [TrashedCopy] = []
+        for (index, url) in kept.enumerated() {
+            try Data("same".utf8).write(to: url)
+            let stamp = try #require(DuplicateFileStamp(path: url.path))
+            let item = "/368/copy\(index)"
+            copies.append(try fixture.trashFile("copy\(index)", item: item, size: 2))
+            let files = [url, URL(fileURLWithPath: item)].map {
+                LargeFile(path: $0, sizeBytes: 4, lastUsed: Date(), category: .other)
+            }
+            sets.append(DuplicateCopySet(
+                id: "set\(index)", copies: files, suggestedKeeperID: files[0].id,
+                stamps: [files[0].id: stamp, files[1].id: stamp]
+            ))
+        }
+        let session = session(copies, moved: 2)
+        session.duplicateKeeperCheck = DuplicateKeeperCheck(sets: sets, keeperByGroupID: [:])
+        try FileManager.default.removeItem(at: kept[0])
+
+        await scans.makeOfferingStore(trashedCopyRemover: fixture.remover).deleteTrashedCopies(of: session)
+
+        #expect(session.keptInTrash == [KeptInTrash(itemPath: "/368/copy0", reason: .keptCopyChanged)])
+        #expect(session.trashedCopies.isEmpty, "a second try would end the same way")
+        #expect(try FileManager.default.contentsOfDirectory(atPath: fixture.trash.path) == ["copy0"])
+        #expect(session.movedToTrashCount == 1 && session.removedPermanentlyCount == 1)
+    }
+
     /// One entry of a folder was put back and one is locked, so neither is claimed.
     @Test func aFolderDeletedInPartIsSplitInHistory() async throws {
         defer { fixture.cleanUp() }
```

**File**: `docs/features.md` (modified, +1/-1)
```diff
@@ -63,7 +63,7 @@ Find space-hogging personal files without digging through folders:
 - Filter by **size** (5 MB to 1 GB) and **last used** (any time up to over 1 year ago)
 - Category chips for videos, audio, images, PDFs, archives, documents, AI models, virtual machines, and other files
 - **Installers**: the `.dmg`, `.pkg`, `.mpkg`, `.iso` and `.xip` files in Downloads and on the Desktop, at any size. The chip has a size filter of its own, which starts at **Any size**. Installers under the main size filter show only here, not under All or in the Overview's figures. Nothing is ticked for you, and it is never part of Clean Safe Items or a scheduled clean
-- **Duplicates**: a byte-for-byte scan finds identical copies, groups them together, and shows how much you'd reclaim by keeping one. A **Duplicates** chip gathers them in one place. **Delete extra copies** clears a whole tab of duplicates in one go. It suggests a copy to keep per set and marks the rest for Trash, and you can move the keeper to a different copy before anything is deleted. Nothing is removed until you review and confirm
+- **Duplicates**: a byte-for-byte scan finds identical copies, groups them together, and shows how much you'd reclaim by keeping one. A **Duplicates** chip gathers them in one place. **Delete extra copies** clears a whole tab of duplicates in one go. It suggests a copy to keep per set and marks the rest for Trash, and you can move the keeper to a different copy before anything is deleted. Each copy goes only while the one you keep is still there and unchanged since the scan. Nothing is removed until you review and confirm
 - Sort by size, date, or name; select files and review before deleting
 - **Quick Look** preview and **Show in Finder** from each row
 - Deletions move files to **Trash**, so nothing is permanently erased unless you turn on **Offer to delete cleaned items permanently** in Settings and then choose **Delete Now…** on the finished screen
```

**File**: `docs/safety-notes.md` (modified, +59/-0)
```diff
@@ -11,6 +11,65 @@ that belongs here, [SECURITY.md](../SECURITY.md) says how to report it.
 
 Newest first.
 
+## 2026-12-26: An audit found five removals that could take too much
+
+**Found internally** in an audit of the whole code base, no report. **Fixed:** not yet shipped. **Affected:** the versions named below, up to v1.22.0.
+
+### What happened
+
+Everything here went to the Trash, except the Homebrew formulae and what
+Delete Now… removes, which are gone permanently.
+
+- **Xcode Archives turned Safe** (since v1.1.0). The row is Check First, but the
+  code made it Safe when the folder held no `.xcarchive`. A folder of zipped
+  archives or exported apps then went with Clean Safe Items and scheduled
+  cleans. It also read as Safe when the folder couldn't be listed.
+- **Delete extra copies trusted an old list** (since v1.5.0). It never checked
+  that the copy it keeps was still there. Delete that copy in Finder after the
+  scan, or edit it, and the review moved the last good one. A Retry had the same
+  gap. So did Delete Now… (since v1.22.0), which deletes from the Trash
+  permanently when its switch in Settings is on.
+- **A `.sln` made `bin` and `obj` Safe** (since v1.4.0). `dotnet build` writes
+  them beside each project file. Beside a lone solution, a `bin` can be the
+  user's own scripts. In v1.22.0, Skip build folders in Time Machine also left
+  such a folder out of backups when it was on.
+- **Old editor data was offered for projects on an unplugged drive** (since
+  v1.8.1). Purge checked only paths that start with `/Volumes`. A project behind
+  a link in home, or in a folder a disk is mounted on, read as deleted. A
+  project that came back after the scan wasn't noticed either. The row is Check
+  First, and the data can hold AI chats.
+- **Removing a Homebrew tool removed others** (since v1.13.0). `brew uninstall`
+  goes on to remove every formula nothing needs any more. The confirm sheet
+  named only the tools the user ticked.
+
+### What changed
+
+Xcode Archives is always Check First. `DuplicateKeeperCheck` compares both files
+with what the scan read, right before each move and again on Retry. Before
+Delete Now… deletes a copy, it compares the kept file. On exFAT and FAT, which
+keep no change time, it compares the contents every time. Only a project file
+unlocks `bin` and `obj`, and the next Dev Projects scan puts the folders v1.22.0
+marked back into backups. A missing project counts as present when a link on the
+way leads nowhere, when nothing of it is left below the top of a drive, when its
+cloud provider's folder is gone, or when the deepest folder left is empty, and
+`FileDeleter` reads it again right before the move. `brew` runs with
+`HOMEBREW_NO_AUTOREMOVE`, and not at all while one of Homebrew's own settings
+files turns that off again.
+
+### What would have caught it earlier
+
+A test for each rule in the state where it is wrong, not only where it is right:
+`xcodeArchivesAreCheckFirstWhateverTheyHold` and
+`aProjectOnAnAbsentDriveCountsAsPresent` in `PurgeTests/AllowlistAuditTests.swift`,
+`PurgeTests/DuplicateKeeperCheckTests.swift`,
+`anExtraCopyStaysInTheTrashOnceTheKeptOneIsGone` in
+`PurgeTests/TrashedCopyTests.swift`,
+`aSolutionAloneDoesNotUnlockBuildOutput` in
+`PurgeTests/ProjectArtifactCatalogTests.swift`, and the `HOMEBREW_NO_AUTOREMOVE`
+checks in `PurgeTests/PackageManagerToolScannerTests.swift`,
+`PurgeTests/HomebrewCaskCatalogTests.swift` and
+`PurgeTests/PackageManagerUninstallerTests.swift`.
+
 ## 2026-12-18: An open file read as closed when its name had an accent or a narrow space
 
 **Found internally** in a live run for [#368](https://github.com/jithin-sabu/purge-app/issues/368), no report ([#576](https://github.com/jithin-sabu/purge-app/issues/576)). **Fixed:** [#576](https://github.com/jithin-sabu/purge-app/issues/576), not yet shipped. **Affected:** v1.13.0 to v1.21.1.
```

**File**: `purge/Models/CleanFailure.swift` (modified, +10/-5)
```diff
@@ -52,6 +52,8 @@ nonisolated enum CleanFailureReason: String, Equatable, Error {
     case cacheInUse
     /// A build cache left alone because Purge couldn't tell if something uses it.
     case cacheNotChecked
+    /// An extra copy left alone because it or the one to keep is gone or has changed.
+    case extraCopyKept
     case keptForOtherApp
     /// Xcode was updated and its license waits to be accepted, so `simctl` won't run.
     case xcodeLicenseNotAccepted
@@ -83,6 +85,8 @@ nonisolated enum CleanFailureReason: String, Equatable, Error {
             String(localized: "An app or tool is using this, so Purge left it alone.")
         case .cacheNotChecked:
             String(localized: "Purge couldn't check whether an app or tool is using this, so it left it alone.")
+        case .extraCopyKept:
+            String(localized: "One of these copies is missing or has changed since the scan, so Purge left this one alone. Scan again to compare them.")
         case .keptForOtherApp:
             String(localized: "Another app you still have installed uses this too, so Purge kept it.")
         case .xcodeLicenseNotAccepted:
@@ -110,7 +114,7 @@ nonisolated enum CleanFailureReason: String, Equatable, Error {
             "app.badge.fill"
         case .systemProtected:
             "lock.shield.fill"
-        case .safetySkipped, .cacheInUse, .cacheNotChecked:
+        case .safetySkipped, .cacheInUse, .cacheNotChecked, .extraCopyKept:
             "hand.raised.fill"
         case .keptForOtherApp:
             "square.on.square"
@@ -138,7 +142,7 @@ nonisolated enum CleanFailureReason: String, Equatable, Error {
         case .inUse, .unknown, .needsAdministrator, .needsAdministratorAccount, .xcodeLicenseNotAccepted,
              .moveInFinder:
             true
-        case .needsFullDiskAccess, .systemProtected, .safetySkipped, .cacheInUse, .cacheNotChecked, .keptForOtherApp,
+        case .needsFullDiskAccess, .systemProtected, .safetySkipped, .cacheInUse, .cacheNotChecked, .extraCopyKept, .keptForOtherApp,
              .simulatorServiceNeedsRestart, .simulatorToolsMissing:
             false
         }
@@ -147,7 +151,7 @@ nonisolated enum CleanFailureReason: String, Equatable, Error {
     /// Whether Purge chose to leave the item, rather than tried and failed.
     var isSafetySkip: Bool {
         switch self {
-        case .safetySkipped, .cacheInUse, .cacheNotChecked:
+        case .safetySkipped, .cacheInUse, .cacheNotChecked, .extraCopyKept:
             true
         case .needsFullDiskAccess, .needsAdministrator, .needsAdministratorAccount, .inUse, .systemProtected,
              .keptForOtherApp, .xcodeLicenseNotAccepted, .simulatorServiceNeedsRestart, .simulatorToolsMissing,
@@ -161,6 +165,7 @@ nonisolated enum CleanFailureReason: String, Equatable, Error {
         switch reasonKey {
         case BuildCacheInUseCheck.inUseReasonKey: .cacheInUse
         case BuildCacheInUseCheck.unavailableReasonKey: .cacheNotChecked
+        case DuplicateKeeperCheck.reasonKey: .extraCopyKept
         default: .safetySkipped
         }
     }
@@ -174,7 +179,7 @@ nonisolated enum CleanFailureReason: String, Equatable, Error {
             String(localized: "Set Up Secure Removal")
         case .needsAdministratorAccount:
             String(localized: "Enter Password")
-        case .needsFullDiskAccess, .inUse, .systemProtected, .safetySkipped, .cacheInUse, .cacheNotChecked, .keptForOtherApp,
+        case .needsFullDiskAccess, .inUse, .systemProtected, .safetySkipped, .cacheInUse, .cacheNotChecked, .extraCopyKept, .keptForOtherApp,
              .xcodeLicenseNotAccepted, .simulatorServiceNeedsRestart, .simulatorToolsMissing,
              .moveInFinder, .unknown:
             String(localized: "Retry")
@@ -356,7 +361,7 @@ struct CleanFailureItem: Identifiable, Equatable {
         switch reason {
         case .needsAdministratorAccount, .inUse, .moveInFinder, .unknown:
             return true
-        case .needsFullDiskAccess, .needsAdministrator, .systemProtected, .safetySkipped, .cacheInUse, .cacheNotChecked, .keptForOtherApp,
+        case .needsFullDiskAccess, .needsAdministrator, .systemProtected, .safetySkipped, .cacheInUse, .cacheNotChecked, .extraCopyKept, .keptForOtherApp,
              .xcodeLicenseNotAccepted, .simulatorServiceNeedsRestart, .simulatorToolsMissing:
             return false
         }
```

**File**: `purge/Models/DuplicateGroup.swift` (modified, +38/-2)
```diff
@@ -1,5 +1,37 @@
 import Foundation
 
+/// What a file looked like when its contents were compared. While all of it
+/// still matches, the comparison still holds. Not the device or inode, which can
+/// change when a drive is plugged in again.
+nonisolated struct DuplicateFileStamp: Hashable, Sendable {
+    let size: Int64
+    let modifiedSeconds: Int
+    let modifiedNanoseconds: Int
+    /// Moves on every write, and on a rename or a Finder tag too. It can't be
+    /// set back by hand, as an app that edits a file and keeps its date does
+    /// with the modified time.
+    let changedSeconds: Int
+    let changedNanoseconds: Int
+
+    /// The file at `path` now. Nil when nothing is there, when it is a link or
+    /// anything else that isn't a regular file, and when its contents are only
+    /// in the cloud.
+    init?(path: String) {
+        var info = stat()
+        guard lstat(path, &info) == 0, info.st_mode & S_IFMT == S_IFREG,
+              info.st_flags & UInt32(SF_DATALESS) == 0 else { return nil }
+        size = Int64(info.st_size)
+        modifiedSeconds = info.st_mtimespec.tv_sec
+        modifiedNanoseconds = info.st_mtimespec.tv_nsec
+        changedSeconds = info.st_ctimespec.tv_sec
+        changedNanoseconds = info.st_ctimespec.tv_nsec
+    }
+
+    func hasSameSizeAndDate(as other: DuplicateFileStamp) -> Bool {
+        size == other.size && modifiedSeconds == other.modifiedSeconds && modifiedNanoseconds == other.modifiedNanoseconds
+    }
+}
+
 /// A set of Large Files whose contents are byte-for-byte identical.
 ///
 /// Membership is by `LargeFile.id` (the standardized path) rather than by value,
@@ -21,6 +53,10 @@ nonisolated struct DuplicateGroup: Identifiable, Hashable {
     /// and the cards inside it never quote different numbers.
     let sizeBytes: Int64
 
+    /// Each copy as it was when it was read, by `LargeFile.id`. Delete extra
+    /// copies compares the kept file with it right before each move.
+    var stamps: [String: DuplicateFileStamp] = [:]
+
     var copyCount: Int { fileIDs.count }
 
     /// What deleting all but one copy would free. Deliberately not
@@ -111,7 +147,7 @@ nonisolated struct DuplicateIndex: Equatable {
         }
         let restated = groups.map { group -> DuplicateGroup in
             guard let size = group.fileIDs.compactMap({ sizeByFileID[$0] }).min() else { return group }
-            return DuplicateGroup(id: group.id, fileIDs: group.fileIDs, sizeBytes: size)
+            return DuplicateGroup(id: group.id, fileIDs: group.fileIDs, sizeBytes: size, stamps: group.stamps)
         }
         return DuplicateIndex(groups: restated)
     }
@@ -126,7 +162,7 @@ nonisolated struct DuplicateIndex: Equatable {
             let kept = group.fileIDs.filter { !removed.contains($0) }
             guard kept.count > 1 else { return nil }
             guard kept.count != group.fileIDs.count else { return group }
-            return DuplicateGroup(id: group.id, fileIDs: kept, sizeBytes: group.sizeBytes)
+            return DuplicateGroup(id: group.id, fileIDs: kept, sizeBytes: group.sizeBytes, stamps: group.stamps)
         }
         return DuplicateIndex(groups: surviving)
     }
```

**File**: `purge/Services/DeletionProgress.swift` (modified, +3/-0)
```diff
@@ -74,6 +74,9 @@ final class DeletionSession: ObservableObject, Identifiable {
     /// The folder each VN project in this clean stood for when the user picked it,
     /// so a Retry moves that one or nothing (#591).
     var vnProjectsByPath: [String: TrashedCopy.Identity] = [:]
+    /// Set for Delete extra copies. A Retry and Delete Now… can come long after
+    /// the clean, so they look at the kept copy again too.
+    var duplicateKeeperCheck: DuplicateKeeperCheck?
 
     @Published private(set) var phase: Phase
     @Published private(set) var bytesMovedToTrash: Int64 = 0
```

#### Recent Merged Pull Requests:
- **PR #667** (2026-12-29): feat: offer old Claude Code sessions in Check First (#597) (@jithin-sabu)
- **PR #664** (2026-12-28): fix: offer DaVinci Resolve's CacheClip folder as Check First (@jithin-sabu)
- **PR #663** (2026-12-28): docs: name the video editors Purge covers in the README (@jithin-sabu)
- **PR #661** (2026-12-28): fix: keep files a second app uses when an uninstall runs during a scan (#662) (@jithin-sabu)
- **PR #660** (2026-12-28): fix: keep a build cache in use when a notification starts the clean (#567) (@jithin-sabu)
- **PR #659** (2026-12-28): perf: list leftovers and large files in batches while they scan (#643) (@jithin-sabu)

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

## X. stop treating bin and obj beside a lone .sln as build output

**RULE**:
When implementing operations in `PurgeTests/BuildFolderBackupExclusionTests.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in jithin-sabu/purge-app. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0d715e1a`: stop treating bin and obj beside a lone .sln as build output. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `PurgeTests/BuildFolderBackupExclusionTests.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    /// v1.22.0 took a `bin` beside a lone `.sln` for build output.
    @Test("A listed bin that no project file vouches for goes back into backups")
    func unprovenBuildOutputIsUnmarked() throws {
        let fixture = try Fixture()
        let ledger = ledger()
        defer { try? FileManager.default.removeItem(at: ledger.fileURL) }
        let scripts = try fixture.folder("solution/bin")
        let output = try fixture.folder("project/bin")
        let modules = try fixture.folder("app/node_modules")
        let theirs = try fixture.folder("other/bin")
        try Data().write(to: scripts.deletingLastPathComponent().appendingPathComponent("All.sln"))
        try Data().write(to: output.deletingLastPathComponent().appendingPathComponent("App.csproj"))
        _ = BuildFolderBackupExclusion.mark([scripts.path, output.path, modules.path], ledger: ledger)
        try setExcluded(true, theirs)

        #expect(BuildFolderBackupExclusion.clearMarksOnUnprovenBuildOutput(ledger: ledger, access: { .full }) == [scripts.path])

        #expect(BuildFolderBackupExclusion.isExcluded(scripts.path) == false)
        for kept in [output, modules, theirs] {
            #expect(BuildFolderBac
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0d715e1a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
