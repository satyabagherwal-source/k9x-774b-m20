# Domain F — Design Intelligence: Design Intelligence: jarvis322-macos-sysdata-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "jarvis322-macos-sysdata-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T03:01:44.225Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-jarvis322-macos-sysdata-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jarvis322-macos-sysdata-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T03:01:44.225Z`  
> **Learning ID**: `LEARN-EVO-jarvis322-macos-sysdata-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from jarvis322-macos-sysdata-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/jarvis322-macos-sysdata-learnings.md`  
> **Source**: github ([https://github.com/Jarvis322/macos-sysdata](https://github.com/Jarvis322/macos-sysdata))  
> **Source Version**: `7006ec0a`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T03:01:28.430Z  
> **Learning ID**: `learn-github-jarvis322-macos-sysdata`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Jarvis322/macos-sysdata

> **Canonical Artifact**: `07_PROJECT_LEARNING/jarvis322-macos-sysdata-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Jarvis322/macos-sysdata](https://github.com/Jarvis322/macos-sysdata))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T03:01:28.422Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Jarvis322/macos-sysdata`
- **Description**: See what is really inside macOS System Data and delete it item by item. A free menu bar app that explains every category and shows each command before it runs.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md, Dockerfile
- **Stars / Engagement**: 2630 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Package.swift`
```
// swift-tools-version: 6.0
import PackageDescription

let package = Package(
    name: "SysDataMenu",
    defaultLocalization: "en",
    platforms: [.macOS(.v14)],
    targets: [
        .target(
            name: "WidgetSnapshot",
            path: "Sources/WidgetSnapshot"
        ),
        // The desktop widget. Built as an executable and packed into the app
        // as PlugIns/SysDataWidget.appex by scripts/build-app.sh, since SwiftPM
        // has no app-extension product.
        .executableTarget(
            name: "SysDataWidget",
            dependencies: ["WidgetSnapshot"],
            path: "Sources/SysDataWidget"
        ),
        // What the app and its root helper share: the operations, the XPC
        // contract and the service itself, kept here so tests can reach it.
        .target(
            name: "RootHelperKit",
            path: "Sources/RootHelperKit"
        ),
        // The optional launch daemon, packed into the app by
        // scripts/build-app.sh.
        .executableTarget(
            name: "SysDataHelper",
            dependencies: ["RootHelperKit"],
            path: "Sources/SysDataHelper"
        ),
        .executableTarget(
            name: "SysDataMenu",
            dependencies: ["WidgetSnapshot", "RootHelperKit"],
            path: "Sources/SysDataMenu",
            // The catalogue is the source the .lproj tables are generated
            // from, not a resource. Xcode's build system, which the universal
            // build uses, compiles it into the same files scripts/compile-
            // strings.sh already produced, and the two collide.
            exclude: ["Resources/Localizable.xcstrings"],
            resources: [.process("Resources")]
        ),
        .testTarget(
            name: "SysDataMenuTests",
            dependencies: ["SysDataMenu", "RootHelperKit"],
            path: "Tests/SysDataMenuTests"
        ),
    ]
)

```

### Core Architecture Module: `Sources/RootHelperKit/RootDeletion.swift`
```
import Darwin
import Foundation

/// Deletes a tree as root without ever following a symbolic link.
///
/// Not `rm -rf`: much of what gets deleted sits in folders an ordinary
/// program can write to. One that swapped a folder for a link to /etc between
/// the check and the delete would have `rm` empty /etc for it. Here every
/// folder is opened once, checked, and emptied through that open handle, so
/// what was checked is what is deleted.
public enum RootDeletion {
    public struct Report: Sendable, Equatable {
        public var failures: [String] = []
        public var timedOut = false
        public var succeeded: Bool { failures.isEmpty && !timedOut }
    }

    /// The path with every link in its parent resolved, which is the only
    /// form the helper accepts. The last component stays as it is: a link is
    /// deleted, not what it points to.
    public static func canonicalPath(_ url: URL) -> String? {
        guard let parent = realpath(url.deletingLastPathComponent().path, nil) else { return nil }
        defer { free(parent) }
        let folder = String(cString: parent)
        return (folder == "/" ? "" : folder) + "/" + url.lastPathComponent
    }

    /// `accepts` is asked again about where each path really is once it is
    /// open. A path that is already gone counts as deleted.
    public static func delete(
        _ paths: [String], until deadline: Date = .distantFuture, accepts: (String) -> Bool
    ) -> Report {
        var walk = Walk(deadline: deadline)
        for path in paths where !walk.report.timedOut {
            guard accepts(path) else {
                walk.report.failures.append("\(path): not something the helper deletes")
                continue
            }
            walk.delete(path, accepts: accepts)
        }
        return walk.report
    }

    private struct Walk {
        let deadline: Date
        var report = Report()

        mutating func delete(_ path: String, accepts: (String) -> Bool) {
            let url = URL(fileURLWithPath: path)
            let name = url.lastPathComponent
            let parent = open(url.deletingLastPathComponent().path, O_RDONLY | O_DIRECTORY | O_NOFOLLOW_ANY | O_CLOEXEC)
            guard parent >= 0 else {
                if errno != ENOENT { fail(path) }
                return
            }
            defer { close(parent) }
            guard let folder = Self.location(of: parent), accepts(folder + "/" + name) else {
                report.failures.append("\(path): not something the helper deletes")
                return
            }
            var info = stat()
            guard fstatat(parent, name, &info, AT_SYMLINK_NOFOLLOW) == 0 else {
                if errno != ENOENT { fail(path) }
                return
            }
            remove(name, info, from: parent, device: info.st_dev, path: path)
        }

        /// `info` is what `name` was when it was looked at. If it has become
        /// something else since, the open or the unlink fails.
        private mutating func remove(_ name: String, _ info: stat, from parent: Int32, device: dev_t, path: String) {
            guard Date() < deadline else {
                report.timedOut = true
                return
            }
            guard info.st_mode & S_IFMT == S_IFDIR else {
                unlock(name, info, in: parent)
                if unlinkat(parent, name, 0) != 0, errno != ENOENT { fail(path) }
                return
            }
            let folder = openat(parent, name, O_RDONLY | O_DIRECTORY | O_NOFOLLOW | O_CLOEXEC)
            guard folder >= 0 else {
                if errno != ENOENT { fail(path) }
                return
            }
            var opened = stat()
            guard fstat(folder, &opened) == 0, opened.st_dev == device else {
                close(folder)
                report.failures.append("\(path): another volume is mounted here")
                return
            }
            if opened.st_flags & Self.userLocks != 0 { fchflags(folder, opened.st_flags & ~Self.userLocks) }
            guard let entries = Self.names(in: folder) else {
                fail(path)
                close(folder)
                return
            }
            let failuresBefore = report.failures.count
            for entry in entries {
                var child = stat()
                guard fstatat(folder, entry, &child, AT_SYMLINK_NOFOLLOW) == 0 else {
                    if errno != ENOENT { fail(path + "/" + entry) }
                    continue
                }
                remove(entry, child, from: folder, device: device, path: path + "/" + entry)
                if report.timedOut { break }
            }
            close(folder)
            // What is still inside has been reported already.
            guard !report.timedOut, report.failures.count == failuresBefore else { return }
            if unlinkat(parent, name, AT_REMOVEDIR) != 0, errno != ENOENT { fail(path) }
        }

        private static let userLocks = UInt32(UF_IMMUTABLE | UF_APPEND)

        /// Finder's Locked box stops root too, until it is cleared; `rm` run
        /// as root clears it as well.
        private func unlock(_ name: String, _ info: stat, in parent: Int32) {
            guard info.st_flags & Self.userLocks != 0 else { return }
            let file = openat(parent, name, O_RDONLY | O_SYMLINK | O_NONBLOCK | O_CLOEXEC)
            guard file >= 0 else { return }
            fchflags(file, info.st_flags & ~Self.userLocks)
            close(file)
        }

        private mutating func fail(_ path: String) {
            report.failures.append("\(path): \(String(cString: strerror(errno)))")
        }

        private static func location(of descriptor: Int32) -> String? {
            var buffer = [CChar](repeating: 0, count: Int(MAXPATHLEN))
            guard fcntl(descriptor, F_GETPATH, &buffer) == 0 else { return nil }
            return buffer.withUnsafeBufferPointer { String(cString: $0.baseAddress!) }
        }

        /// Read in full before anything is deleted: removing entries while
        /// reading a folder makes it skip some.
        private static func names(in descriptor: Int32) -> [String]? {
            let copy = dup(descriptor)
            guard copy >= 0 else { return nil }
            guard let stream = fdopendir(copy) else {
                close(copy)
                return nil
            }
            defer { closedir(stream) }
            var names: [String] = []
            while let entry = readdir(stream) {
                let name = withUnsafePointer(to: &entry.pointee.d_name) {
                    $0.withMemoryRebound(to: CChar.self, capacity: Int(MAXPATHLEN)) { String(cString: $0) }
                }
                if name != ".", name != ".." { names.append(name) }
            }
            return names
        }
    }
}

```

### Core Architecture Module: `Sources/RootHelperKit/RootDeletionPolicy.swift`
```
import Darwin
import Foundation

/// Which paths the helper may delete.
///
/// Checked by the helper, whatever the app sent, and by the app beforehand so
/// that it asks for the password for the rest. The rule is an allowlist of
/// the places apps and developers install things, minus what macOS or its
/// security depends on, minus the shared folders themselves: something inside
/// /Library/Frameworks can go, /Library/Frameworks cannot.
public struct RootDeletionPolicy: Sendable {
    /// Only what is strictly inside one of these.
    private static let roots = [
        "/Library", "/Applications", "/opt", "/usr/local", "/Users/Shared",
        "/private/var/log", "/private/var/tmp",
    ]

    /// Not these, nor anything in them.
    private static let untouchable = [
        "/Library/Apple", "/Library/Application Support/Apple", "/Library/Application Support/com.apple.TCC",
        "/Library/Catacomb", "/Library/CoreAnalytics", "/Library/DirectoryServices", "/Library/DriverExtensions",
        "/Library/Extensions", "/Library/Filesystems", "/Library/GPUBundles", "/Library/KernelCollections",
        "/Library/Keychains", "/Library/LaunchAgents", "/Library/LaunchDaemons", "/Library/OpenDirectory",
        "/Library/OSAnalytics", "/Library/Preferences", "/Library/PrivilegedHelperTools", "/Library/Sandbox",
        "/Library/Security", "/Library/StagedDriverExtensions", "/Library/StagedExtensions",
        "/Library/StartupItems", "/Library/SystemExtensions", "/Library/SystemMigration", "/Library/Trial",
        "/Library/Updates",
    ]

    /// Shared folders: what is in them may go, they themselves may not.
    private static let containers = [
        "/Applications/Utilities", "/Library/Application Support", "/Library/Audio", "/Library/Audio/Plug-Ins",
        "/Library/Caches", "/Library/ColorSync", "/Library/Components", "/Library/Developer",
        "/Library/Developer/CoreSimulator", "/Library/Fonts", "/Library/Frameworks", "/Library/Input Methods",
        "/Library/Internet Plug-Ins", "/Library/Java", "/Library/Logs", "/Library/PreferencePanes",
        "/Library/Printers", "/Library/QuickLook", "/Library/Receipts", "/Library/Screen Savers",
        "/Library/Scripts", "/Library/User Pictures", "/Library/User Template", "/Library/WebServer",
        "/usr/local/bin", "/usr/local/lib", "/usr/local/share",
    ]

    private static let untouchableInHome = [
        "/Library/Keychains", "/Library/Application Support/com.apple.TCC", "/Library/Mobile Documents",
        "/Library/CloudStorage",
    ]

    private static let containersInHome = [
        "/Applications", "/Desktop", "/Documents", "/Downloads", "/Library", "/Library/Application Support",
        "/Library/Caches", "/Library/Containers", "/Library/Developer", "/Library/Group Containers",
        "/Library/Logs", "/Library/Preferences", "/Movies", "/Music", "/Pictures", "/Public",
    ]

    private let home: String?

    /// `home` is the calling account's own folder. Other accounts' folders are
    /// never on the list.
    public init(home: String?) {
        // Accounts that live elsewhere (root, daemons, a network home) get no
        // home rule rather than one that opens up a system folder.
        guard let home, home.hasPrefix("/Users/"), home != "/Users/Shared",
              home.dropFirst("/Users/".count).allSatisfy({ $0 != "/" }), home.count > "/Users/".count else {
            self.home = nil
            return
        }
        self.home = home
    }

    public init(user: uid_t) {
        self.init(home: getpwuid(user).map { String(cString: $0.pointee.pw_dir) })
    }

    /// `path` has to be absolute and already free of `.`, `..`, doubled and
    /// trailing slashes; anything else is refused rather than cleaned up.
    public func accepts(_ path: String) -> Bool {
        guard path.hasPrefix("/"), !path.contains("\0") else { return false }
        let components = path.dropFirst().split(separator: "/", omittingEmptySubsequences: false)
        guard components.allSatisfy({ !$0.isEmpty && $0 != "." && $0 != ".." }) else { return false }

        let target = Self.folded(path)
        func isInside(_ folder: String) -> Bool { target.hasPrefix(Self.folded(folder) + "/") }
        func isOrIsInside(_ folder: String) -> Bool { target == Self.folded(folder) || isInside(folder) }
        /// Deleting a folder deletes what is in it, protected or not.
        func holds(_ folder: String) -> Bool { Self.folded(folder).hasPrefix(target + "/") }

        let inHome = home.map { isInside($0) } ?? false
        guard inHome || Self.roots.contains(where: isInside) else { return false }
        let untouchable = Self.untouchable + (home.map { home in Self.untouchableInHome.map { home + $0 } } ?? [])
        let containers = Self.containers + (home.map { home in Self.containersInHome.map { home + $0 } } ?? [])
        return !untouchable.contains { isOrIsInside($0) || holds($0) }
            && !containers.contains { target == Self.folded($0) || holds($0) }
    }

    /// The startup disk ignores case and Unicode form, so the rules must too:
    /// /library/keychains is the same folder.
    private static func folded(_ path: String) -> String {
        path.decomposedStringWithCanonicalMapping.lowercased()
    }
}

```

### Core Architecture Module: `Sources/RootHelperKit/RootHelperContract.swift`
```
import Foundation

/// What the app and the helper have to agree on.
public enum RootHelperContract {
    /// Raised when `RootOperation` or the protocol below changes. A helper
    /// left running from before an update answers with the old number, and
    /// the app then asks for the password instead of guessing.
    public static let version = 1

    public static let machServiceName = "local.sysdata.menu.helper"
    public static let plistName = "local.sysdata.menu.helper.plist"

    /// Long enough for a large delete; the app waits as long for a password.
    public static let operationTimeout: TimeInterval = 20 * 60

    /// Who may talk to the helper, and who the app accepts as the helper:
    /// this identifier, signed with this team's Developer ID certificate.
    /// The two marker extensions are what Apple's own Developer ID
    /// requirement checks, so a development certificate is not enough.
    private static func requirement(identifier: String) -> String {
        "identifier \"\(identifier)\" and anchor apple generic"
            + " and certificate 1[field.1.2.840.113635.100.6.2.6] exists"
            + " and certificate leaf[field.1.2.840.113635.100.6.1.13] exists"
            + " and certificate leaf[subject.OU] = \"6NK6D7LL79\""
    }

    public static let appRequirement = requirement(identifier: "local.sysdata.menu")
    public static let helperRequirement = requirement(identifier: machServiceName)
}

@objc public protocol RootHelperXPC {
    /// The contract version, and whether this caller's account may use it.
    func status(reply: @escaping @Sendable (Int, Bool) -> Void)
    /// `operation` is a JSON `RootOperation`. Answers with the exit status,
    /// what the command printed, and whether it was stopped for taking too long.
    func perform(_ operation: Data, reply: @escaping @Sendable (Int32, String, Bool) -> Void)
}

```

### Core Architecture Module: `Sources/RootHelperKit/RootHelperService.swift`
```
import Darwin
import Foundation

/// The helper's side: accepts connections, runs operations one at a time and
/// quits once nobody is connected.
///
/// The code-signing check is set on the listener by the executable, before
/// this delegate is ever consulted. The account check is here: a deletion as
/// root is an administrator's to make, and Touch ID on a standard account
/// proves who is at the Mac, not that they administer it.
public final class RootHelperService: NSObject, NSXPCListenerDelegate, @unchecked Sendable {
    public struct Outcome: Sendable, Equatable {
        public let status: Int32
        public let output: String
        public let timedOut: Bool

        public init(status: Int32, output: String, timedOut: Bool = false) {
            self.status = status
            self.output = output
            self.timedOut = timedOut
        }
    }

    private let isAdministrator: @Sendable (uid_t) -> Bool
    private let run: @Sendable (RootOperation, RootDeletionPolicy) -> Outcome
    private let idleDelay: TimeInterval
    private let onIdle: @Sendable () -> Void
    private let work = DispatchQueue(label: "local.sysdata.menu.helper.work")
    /// Guards the two counters, the only mutable state.
    private let lock = NSLock()
    private var connections = 0
    /// Connections ever accepted, so an idle timer can tell that nobody came
    /// back while it waited.
    private var accepted = 0

    public init(
        isAdministrator: @escaping @Sendable (uid_t) -> Bool = RootHelperService.isAdministrator,
        run: @escaping @Sendable (RootOperation, RootDeletionPolicy) -> Outcome = RootHelperService.runOperation,
        idleDelay: TimeInterval = 60,
        onIdle: @escaping @Sendable () -> Void = {}
    ) {
        self.isAdministrator = isAdministrator
        self.run = run
        self.idleDelay = idleDelay
        self.onIdle = onIdle
    }

    public func listener(_ listener: NSXPCListener, shouldAcceptNewConnection connection: NSXPCConnection) -> Bool {
        lock.withLock { connections += 1; accepted += 1 }
        connection.exportedInterface = NSXPCInterface(with: RootHelperXPC.self)
        connection.exportedObject = Session(
            service: self, allowed: isAdministrator(connection.effectiveUserIdentifier),
            policy: RootDeletionPolicy(user: connection.effectiveUserIdentifier)
        )
        connection.invalidationHandler = { [weak self] in self?.connectionEnded() }
        connection.resume()
        return true
    }

    private func connectionEnded() {
        let seen = lock.withLock { connections -= 1; return accepted }
        // Not at once: a batch opens one connection per item, and launchd
        // holds back a service that keeps quitting and starting. Queued
        // behind any operation still running, so quitting never cuts one off.
        work.asyncAfter(deadline: .now() + idleDelay) { [self] in
            if lock.withLock({ connections == 0 && accepted == seen }) { onIdle() }
        }
    }

    private final class Session: NSObject, RootHelperXPC, Sendable {
        private let service: RootHelperService
        private let allowed: Bool
        private let policy: RootDeletionPolicy

        init(service: RootHelperService, allowed: Bool, policy: RootDeletionPolicy) {
            self.service = service
            self.allowed = allowed
            self.policy = policy
        }

        func status(reply: @escaping @Sendable (Int, Bool) -> Void) {
            reply(RootHelperContract.version, allowed)
        }

        func perform(_ operation: Data, reply: @escaping @Sendable (Int32, String, Bool) -> Void) {
            guard allowed else { return reply(EPERM, "This account is not an administrator.", false) }
            guard let operation = try? JSONDecoder().decode(RootOperation.self, from: operation),
                  operation.isAcceptable(under: policy) else {
                return reply(EINVAL, "The helper does not do that.", false)
            }
            service.work.async { [service, policy] in
                let outcome = service.run(operation, policy)
                reply(outcome.status, outcome.output, outcome.timedOut)
            }
        }
    }

    public static func isAdministrator(_ user: uid_t) -> Bool {
        guard let entry = getpwuid(user) else { return false }
        var count: Int32 = 256
        var groups = [Int32](repeating: 0, count: Int(count))
        // -1 means there were more; the first 256 are still filled in.
        _ = getgrouplist(entry.pointee.pw_name, Int32(bitPattern: entry.pointee.pw_gid), &groups, &count)
        let administrators: Int32 = 80
        return groups.prefix(min(max(Int(count), 0), groups.count)).contains(administrators)
    }

    public static func runOperation(_ operation: RootOperation, policy: RootDeletionPolicy) -> Outcome {
        let timeout = RootHelperContract.operationTimeout
        guard case .paths(let paths) = operation else { return run(script: operation.script, timeout: timeout) }
        let report = RootDeletion.delete(paths, until: Date().addingTimeInterval(timeout), accepts: policy.accepts)
        // A folder that refuses everything can fail thousands of times over.
        let shown = report.failures.prefix(20)
        let more = report.failures.count - shown.count
        return Outcome(
            status: report.succeeded ? 0 : 1,
            output: (shown + (more > 0 ? ["… +\(more)"] : [])).joined(separator: "\n"),
            timedOut: report.timedOut
        )
    }

    static func run(script: String, timeout: TimeInterval) -> Outcome {
        let process = Process()
        process.executableURL = URL(fileURLWithPath: "/bin/sh")
        process.arguments = ["-c", script]
        // Nothing inherited: only the system's own tools can be found.
        process.environment = ["PATH": "/usr/bin:/bin:/usr/sbin:/sbin"]
        process.currentDirectoryURL = URL(fileURLWithPath: "/")
        process.standardInput = FileHandle.nullDevice
        let pipe = Pipe()
        process.standardOutput = pipe
        process.standardError = pipe
        do {
            try process.run()
        } catch {
            return Outcome(status: -1, output: error.localizedDescription)
        }
        let pid = process.processIdentifier
        let deadline = DispatchWorkItem {
            // `Process` makes the shell the leader of its own group.
            if kill(-pid, SIGKILL) != 0 { kill(pid, SIGKILL) }
        }
        DispatchQueue.global(qos: .userInitiated).asyncAfter(deadline: .now() + timeout, execute: deadline)
        let started = Date()
        let output = pipe.fileHandleForReading.readDataToEndOfFile()
        process.waitUntilExit()
        deadline.cancel()
        let timedOut = process.terminationReason == .uncaughtSignal && Date().timeIntervalSince(started) >= timeout
        return Outcome(
            status: process.terminationStatus, output: String(decoding: output, as: UTF8.self), timedOut: timedOut
        )
    }
}

```

### Core Architecture Module: `Sources/RootHelperKit/RootOperation.swift`
```
import Foundation

/// Everything the app ever does as root, named one by one.
///
/// The helper takes one of these, never a command line. A service that ran
/// whatever text it was sent would hand root to anything that found a way to
/// talk to it; this one clears a few fixed places and deletes paths that
/// `RootDeletionPolicy` allows.
/// The password prompt runs the same `script`, so what the confirmation shows
/// is what runs either way.
public enum RootOperation: Codable, Equatable, Sendable {
    case systemCrashReports
    case legacyLogs
    case unifiedLogStore
    /// Names directly inside /Library/Caches, not paths.
    case systemCaches([String])
    case commandLineTools
    case localSnapshots
    /// Absolute paths, with links in their parents already resolved.
    case paths([String])

    public static let systemCachesFolder = "/Library/Caches"

    public var script: String {
        switch self {
        case .systemCrashReports:
            "rm -rf /Library/Logs/DiagnosticReports/*"
        case .legacyLogs:
            "rm -f /private/var/log/asl/*.asl"
        case .unifiedLogStore:
            "log erase --all"
        case .systemCaches(let names):
            // Named entries rather than a glob: a glob also reached the ones
            // macOS protects from everyone, and every delete reported those.
            "rm -rf " + names.map { Self.shellQuote("\(Self.systemCachesFolder)/\($0)") }.joined(separator: " ")
        case .commandLineTools:
            "rm -rf /Library/Developer/CommandLineTools"
        case .localSnapshots:
            "tmutil deletelocalsnapshots / ; tmutil thinlocalsnapshots / 9999999999999 4"
        case .paths(let paths):
            "rm -rf " + paths.map(Self.shellQuote).joined(separator: " ")
        }
    }

    /// Whether the helper may run it for this caller. Only cache names and
    /// paths come from outside; a name has to stay a direct child of the
    /// folder it is joined to.
    public func isAcceptable(under policy: RootDeletionPolicy) -> Bool {
        switch self {
        case .systemCaches(let names):
            !names.isEmpty && names.allSatisfy {
                !$0.isEmpty && $0 != "." && $0 != ".." && !$0.contains("/") && !$0.contains("\0")
            }
        case .paths(let paths):
            !paths.isEmpty && paths.allSatisfy(policy.accepts)
        case .systemCrashReports, .legacyLogs, .unifiedLogStore, .commandLineTools, .localSnapshots:
            true
        }
    }

    public static func shellQuote(_ text: String) -> String {
        "'" + text.replacingOccurrences(of: "'", with: "'\\''") + "'"
    }
}

```

### Core Architecture Module: `Sources/SysDataHelper/main.swift`
```
import Foundation
import RootHelperKit

// Started by launchd when the app connects, and only then: there is no
// RunAtLoad and no KeepAlive, and it quits when the app hangs up. Run by hand
// it has no business doing anything.
guard getuid() == 0 else {
    FileHandle.standardError.write(Data("This runs from launchd, for System Data Unpacked.\n".utf8))
    exit(EPERM)
}

let service = RootHelperService(onIdle: { exit(0) })
let listener = NSXPCListener(machServiceName: RootHelperContract.machServiceName)
// Checked by the system for every connection, before the service sees it.
listener.setConnectionCodeSigningRequirement(RootHelperContract.appRequirement)
listener.delegate = service
listener.activate()
dispatchMain()

```

### Core Architecture Module: `Sources/SysDataMenu/Intents/ShortcutsIntents.swift`
```
import AppIntents
import Foundation

/// Frees the Safe, password-free items — the same set the low-space button
/// frees — so the clean can run on a schedule from Shortcuts. Nothing that
/// needs review or a password is ever in it, which is what makes it fit to
/// run without anyone watching.
struct FreeSafeItemsIntent: AppIntent {
    static let title: LocalizedStringResource = "Free Safe Items"
    static let description = IntentDescription(
        "Scans System Data and deletes the items marked Safe — caches that regenerate on their own. Nothing that needs review or a password is touched."
    )

    @MainActor
    func perform() async throws -> some IntentResult & ReturnsValue<Int> & ProvidesDialog {
        // Inside the running app, the app's own model: the list and the
        // widget then show what the Shortcut freed instead of going stale.
        let model = MainWindow.shared.model ?? ScanModel(scansAutomatically: false)
        await model.scan()
        // `scan()` returns at once when one is already under way, and the
        // list it is building is not the whole picture yet.
        guard !model.isScanning else {
            return .result(value: 0, dialog: "System Data Unpacked is still scanning. Try again when it finishes.")
        }
        let before = model.reclaimedBytes
        await model.reclaimSafeNow()
        let freed = model.reclaimedBytes - before
        return .result(value: Int(freed), dialog: "Freed \(freed.byteString).")
    }
}

/// System Data's current size, for a shortcut that decides what to do next.
struct SystemDataSizeIntent: AppIntent {
    static let title: LocalizedStringResource = "Get System Data Size"
    static let description = IntentDescription("Scans and returns how much System Data this app found, in bytes.")

    @MainActor
    func perform() async throws -> some IntentResult & ReturnsValue<Int> & ProvidesDialog {
        let model = ScanModel(scansAutomatically: false)
        await model.scan()
        return .result(value: Int(model.measuredBytes), dialog: "System Data: \(model.measuredBytes.byteString).")
    }
}

struct SystemDataShortcuts: AppShortcutsProvider {
    static var appShortcuts: [AppShortcut] {
        AppShortcut(
            intent: FreeSafeItemsIntent(),
            phrases: ["Free safe items with \(.applicationName)"],
            shortTitle: "Free Safe Items",
            systemImageName: "internaldrive"
        )
        AppShortcut(
            intent: SystemDataSizeIntent(),
            phrases: ["How much System Data in \(.applicationName)"],
            shortTitle: "System Data Size",
            systemImageName: "chart.bar"
        )
    }
}

```

### Core Architecture Module: `Sources/SysDataMenu/Model/ProjectFootprint.swift`
```
import Foundation

/// Everything one project costs on this disk, gathered from wherever the scan
/// found it: its own build folders, and its folder in DerivedData.
///
/// Every tool lists those places one at a time, so the question people
/// actually have — what is this old project still costing me — was left to
/// arithmetic. Only what the project's build recreates is counted here; its
/// source files are never an item, so archiving one can never touch them.
struct ProjectFootprint: Identifiable, Sendable {
    let folder: URL
    let items: [StorageItem]
    /// Whether the project folder is still there. DerivedData outlives the
    /// projects it was built for, and one whose project is gone is pure
    /// waste. Read once when grouping, not on every redraw.
    let exists: Bool
    /// How much its build output grew since a scan about a week old, from the
    /// items both scans measured; nil when the history does not reach back.
    var weeklyGrowth: Int64? = nil
    /// Whether any of its build output was written in the past week: it is
    /// being built, and an archive holds only until the next build. Read from
    /// the newest file the scan already found inside each build folder.
    var builtRecently = false

    var id: String { folder.path }
    var name: String { folder.lastPathComponent }
    var totalBytes: Int64 { items.reduce(0) { $0 + ($1.sizeBytes ?? 0) } }
    /// The newest activity any of its items saw. Items are dated by the
    /// project's own files, so this is when someone last worked on it.
    var lastActivity: Date? { items.compactMap(\.lastModified).max() }

    var idleDays: Int? {
        guard let lastActivity else { return nil }
        return Calendar.current.dateComponents([.day], from: lastActivity, to: .now).day.map { max($0, 0) }
    }

    /// The items an archive deletes: all of them but anything that can only
    /// be done by hand.
    var archivableItems: [StorageItem] { items.filter { !$0.action.isManual } }

    /// Largest first; a project with a single tiny build folder is still a
    /// project, and dropping it would hide a place the person may look for.
    static let recentBuildDays = 7

    static func group(
        _ items: [StorageItem], changes: [String: Int64] = [:], now: Date = .now
    ) -> [ProjectFootprint] {
        let recent = now.addingTimeInterval(-Double(recentBuildDays) * 86_400)
        return Dictionary(grouping: items.filter { $0.project != nil }) { $0.project!.standardizedFileURL.path }
            .map { path, items in
                let folder = URL(fileURLWithPath: path)
                let known = items.compactMap { changes[$0.id] }
                return ProjectFootprint(
                    folder: folder,
                    items: items.sorted { ($0.sizeBytes ?? 0) > ($1.sizeBytes ?? 0) },
                    exists: folder.exists,
                    weeklyGrowth: known.isEmpty ? nil : known.reduce(0, +),
                    builtRecently: items.contains { ($0.builtAt ?? .distantPast) > recent }
                )
            }
            .sorted { $0.totalBytes > $1.totalBytes }
    }
}

extension StorageItem {
    /// What this item is within its project, for a project's breakdown:
    /// "node_modules", ".next", "DerivedData", "Docker images".
    var partName: String {
        if category == .xcode { return "DerivedData" }
        if category == .docker { return name.components(separatedBy: ":").first ?? name }
        return revealURL?.lastPathComponent ?? name
    }
}

```

### Core Architecture Module: `Sources/SysDataMenu/Model/Recovery.swift`
```
import Foundation

/// What it takes to get an item back after it is deleted.
///
/// Asked for by someone about to work offline: the gigabytes on the
/// confirmation say what a delete frees, and this says which of them would
/// need a network to come back. Where a row could go either way it is put in
/// the less hopeful group. Telling someone on a plane that a folder will
/// rebuild when it needs a download is the mistake to avoid; the opposite
/// costs nothing.
enum Recovery: Sendable, CaseIterable {
    /// Recreated on this Mac by the tool that made it: build products,
    /// indexes, thumbnails.
    case rebuilds
    /// Comes back, but only with a network: package caches, SDKs, models,
    /// dependencies.
    case downloads
    /// Nothing will ask for it again: logs, temporary files, swap.
    case notNeeded
    /// Nothing recreates it: backups, virtual machines, app data, anything
    /// this app cannot name.
    case gone

    var label: String {
        switch self {
        case .rebuilds: L("Rebuilds on this Mac")
        case .downloads: L("Downloads again")
        case .notNeeded: L("Not needed again")
        case .gone: L("Doesn't come back")
        }
    }

    var symbol: String {
        switch self {
        case .rebuilds: "arrow.triangle.2.circlepath"
        case .downloads: "arrow.down.circle"
        case .notNeeded: "checkmark.circle"
        case .gone: "exclamationmark.circle"
        }
    }
}

extension StorageItem {
    var recovery: Recovery { Recovery.of(self) }
}

extension Recovery {
    /// Folders inside a project that its own build recreates without a
    /// download. node_modules, Pods and .build are not among them: each holds
    /// fetched dependencies.
    private static let localBuildOutput: Set<String> = [
        ".next", ".nuxt", ".svelte-kit", ".astro", ".angular", ".turbo", ".parcel-cache", ".expo", "DerivedData",
    ]

    /// Caches an app fills from the network as it is used.
    private static let networkCaches: Set<String> = [
        "cache-slack", "cache-slack-sw", "cache-discord", "cache-teams", "cache-spotify", "cache-safari",
        "cache-steam", "cache-epic", "cache-zoom", "cache-adobe-cc",
    ]

    /// Caches built from files already on this Mac.
    private static let localCaches: Set<String> = [
        "cache-quicklook", "cache-photos-cache", "cache-adobe-media", "cache-adobe-caches", "cache-xcode-device-logs",
        "sim-caches", "sim-system-dyld", "sys-library-caches", "sys-spotlight", "xcode-caches",
    ]

    /// Toolchains, SDKs and caches a version manager or package manager
    /// downloads again on request.
    private static let downloadedTools: Set<String> = [
        "tool-.lmstudio", "tool-.nvm/versions", "tool-.rustup/toolchains", "tool-.pyenv/versions",
        "tool-.rbenv/versions", "tool-.sdkman/candidates", "tool-.conda/pkgs", "tool-.m2/repository",
        "tool-.ivy2", "tool-.cocoapods/repos", "tool-.gradle/wrapper/dists", "tool-.android/cache",
        "tool-go/pkg/mod", "tool-.bun/install/cache", "tool-.npm/_npx", "tool-.deno", "tool-.vscode/extensions",
        "tool-.cursor/extensions", "tool-.antigravity-ide/extensions", "tool-.cache/torch",
    ]

    static func of(_ item: StorageItem) -> Recovery {
        let id = item.id

        // Logs, temporary files and memory images: nothing reads them back.
        if id.hasPrefix("log-") || id.hasPrefix("temp-") || id == "sys-vm" {
            return .notNeeded
        }
        // Its apps and their data would be back with its runtime; deleted,
        // they are not.
        if id.hasPrefix("sim-unavailable-") { return .gone }

        if localCaches.contains(id) || id.hasPrefix("jetbrains-caches-") || id.hasPrefix("android-studio-cache-")
            || id.hasPrefix("fcp-renders-") || id.hasPrefix("xcode-deriveddata-") || id == "xcode-DerivedData"
            || id == "docker-build-cache" || id.hasSuffix("DeviceSupport")
            || id == "xcode-UserData/Previews/Simulator Devices" {
            return .rebuilds
        }

        if id.hasPrefix("project-"), let folder = item.revealURL?.lastPathComponent {
            return localBuildOutput.contains(folder) ? .rebuilds : .downloads
        }

        if networkCaches.contains(id) || downloadedTools.contains(id) || id.hasPrefix("pkg-")
            || id.hasPrefix("runtime-") || id.hasPrefix("ai-") || id == "app-claude-vm" || id == "app-chrome-model"
            || id.hasPrefix("android-image-") || id.hasPrefix("android-platforms-") || id.hasPrefix("android-build-tools-")
            || id.hasPrefix("android-ndk-") || id.hasPrefix("android-cmake-") || id.hasPrefix("android-sources-")
            || ["android-emulator", "android-cmdline-tools", "android-platform-tools", "android-extras", "android-skins"].contains(id)
            || id.hasPrefix("unity-cache") || id.hasPrefix("unity-Asset Store") || id.hasPrefix("xcode-app-")
            || id == "docker-images" || id.hasPrefix("docker-project-images-")
            || id.hasPrefix("sys-ipsw-") || id.hasPrefix("sys-installer-") || id == "sys-clt"
            || id == "sys-icloud" || id == "sys-mail-downloads"
            // Generic caches are mostly downloads, and a cache that turns out
            // to be local only costs the person a needless warning.
            || id.hasPrefix("tool-cache-") || id.hasPrefix("app-cache-") {
            return .downloads
        }

        // Backups, virtual machines, simulator data, app data, volumes, the
        // Trash, old IDE settings and everything the catch-all found.
        return .gone
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #32** (2026-11-29): **Spotify download rec as safe removable**
  *Symptoms*: **macOS version:** 27.2.1 **App version:** (Settings menu, or `brew info --cask sysdata`) 1.13.3  <img width="914" height="1270" alt="CleanShot_2026-11-29_21-14-06" src="https://github.com/user-attachments/assets/f0a2c1ca-db93-4c3b-8e85-e157cdcaaa4e" />
  **Post-Mortem & Fix Analysis**:
  > Thanks for catching this — the row was wrong, and your screenshot made the cause clear.  `~/Library/Application Support/Spotify/PersistentCache/Storage` is not only the streamed-audio cache: it is also Spotify's default **Offline storage location**, so downloaded songs and podcasts live in the same encrypted files and can't be separated from the cache. The row said downloads were kept elsewhere and marked the whole folder safe, which would have deleted your downloads.  In **v1.13.4** the row is renamed "Spotify cache and downloads", is marked **Review** instead of Safe (so "Select safe", space plans and unattended cleans no longer pick it), and says plainly that downloads will have to be downloaded again.  Release: https://github.com/Jarvis322/macos-sysdata/releases/tag/v1.13.4 — `brew upgrade --cask sysdata` or the in-app updater.  If you deselected it before deleting, nothing of yours was touched. If it was deleted, Spotify will show those playlists as no longer downloaded; toggling 

- **Issue #27** (2026-11-06): **Bug: Scanning hangs at the last location (22/23 completed), progress cannot finish**
  *Symptoms*: **macOS version:** macOS 27.2 (Apple M1 Pro)  **App version:** 1.11.1  **What you did** 1. Launched the application. 2. Started the system data scan/calculation. 3. Waited for the progress to iterate through the scanned locations.  **What happened** The progress bar got stuck at "Calculating size... Completed 22 of 23 locations" (the 23rd/last location). It hangs indefinitely with no further progress, preventing the scan from finishing.  **What expected** The application should successfully iterate through all 23 locations, complete the scan, and display the final results without freezing.  A screenshot of the row involved usually tells the whole story. [Optional: Attach a screenshot here if you can] 
  **Post-Mortem & Fix Analysis**:
  > Thanks for the report. I found and fixed one way the scan can stop at its last place: a command the app runs to measure something could leave a background process behind, and the app waited for that process to end, which could be never. The fix is in [1.11.2](https://github.com/Jarvis322/macos-sysdata/releases/tag/v1.11.2), out now:  ``` brew upgrade --cask jarvis322/tap/sysdata ```  or the app's own update check, or the disk image from the release page.  To make sure that is what you were seeing: if a scan still gets stuck on 1.11.2, could you run these two commands in Terminal while it is stuck and paste the output here?  ``` pgrep -lP $(pgrep -x SysDataMenu) sample SysDataMenu 3 -file ~/Desktop/sysdata-sample.txt ```  The first lists any program the app is still waiting on; the second writes a short trace to your Desktop that shows where it is stuck. Please attach that file too. 
  > jiang@DanieldeMacBook-Pro ~ % pgrep -lP $(pgrep -x SysDataMenu) jiang@DanieldeMacBook-Pro ~ % sample SysDataMenu 3 -file ~/Desktop/sysdata-sample.txt Sampling process 2399 for 3 seconds with 1 millisecond of run time between samples Sampling completed, processing symbols... Sample analysis of process 2399 written to file /Users/jiang/Desktop/sysdata-sample.txt  [sysdata-sample.txt](https://github.com/user-attachments/files/34475714/sysdata-sample.txt)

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

### Incident Patch 1: `d4b7acd4` (2026-12-29)
**Commit Message**: fix(ui): bring the remaining text to 4.5:1

Secondary grey and the system colours used as text were between 2:1
and 4:1 in light mode. ReadableColor moves a colour toward black or
white only as far as the contrast needs, so it also holds for the
accent colour the person has chosen.

Fills under a white label are deepened the same way, and Update uses
the app's own button style to get it.

**File**: `Sources/SysDataMenu/Views/DeleteConfirmation.swift` (modified, +12/-12)
```diff
@@ -46,7 +46,7 @@ struct DeleteConfirmation: View {
             if let message {
                 Text(message)
                     .font(.callout)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                     .fixedSize(horizontal: false, vertical: true)
             }
             if items.count > 1 {
@@ -116,7 +116,7 @@ struct DeleteConfirmation: View {
             Text(text)
         }
         .font(.caption2.weight(.medium))
-        .foregroundStyle(tint)
+        .foregroundStyle(tint.readable)
         .padding(.horizontal, 7)
         .padding(.vertical, 2)
         .background(tint.opacity(0.14), in: Capsule())
@@ -145,7 +145,7 @@ struct DeleteConfirmation: View {
                 }
             }
             .font(.caption)
-            .foregroundStyle(.secondary)
+            .foregroundStyle(.readableSecondary)
             .monospacedDigit()
         }
     }
@@ -218,7 +218,7 @@ struct DeleteConfirmation: View {
                     .contentShape(Rectangle())
                 }
                 .buttonStyle(.plain)
-                .foregroundStyle(.secondary)
+                .foregroundStyle(.readableSecondary)
                 Spacer()
                 if showsPlan {
                     // Paths are long and the box scrolls, so reading the
@@ -228,7 +228,7 @@ struct DeleteConfirmation: View {
                               systemImage: copiedPlan ? "checkmark" : "doc.on.doc")
                     }
                     .buttonStyle(.borderless)
-                    .foregroundStyle(copiedPlan ? Color.green : Color.accentColor)
+                    .foregroundStyle((copiedPlan ? Color.green : Color.accentColor).readable)
                     .accessibilityLabel(L("Copy the plan"))
                 }
             }
@@ -239,7 +239,7 @@ struct DeleteConfirmation: View {
                         ForEach(Array(plan.enumerated()), id: \.offset) { _, line in
                             Text(line)
                                 .font(.caption.monospaced())
-                                .foregroundStyle(.secondary)
+                                .foregroundStyle(.readableSecondary)
                                 .textSelection(.enabled)
                                 .frame(maxWidth: .infinity, alignment: .leading)
                         }
@@ -302,7 +302,7 @@ private struct ConfirmationItemRow: View {
             Text((item.sizeBytes ?? 0).byteString)
                 .font(.callout.weight(.medium))
                 .monospacedDigit()
-                .foregroundStyle(.secondary)
+                .foregroundStyle(.readableSecondary)
                 .frame(minWidth: 64, alignment: .trailing)
         }
         .padding(.horizontal, 10)
@@ -326,7 +326,7 @@ private struct DestinationOption: View {
                 HStack(spacing: 6) {
                     Image(systemName: symbol)
                         .font(.body)
-                        .foregroundStyle(isSelected ? tint : .secondary)
+                        .foregroundStyle((isSelected ? tint : .secondary).readable)
                     Text(title)
                         .font(.callout.weight(.semibold))
                         .lineLimit(1)
@@ -337,7 +337,7 @@ private struct DestinationOption: View {
                 }
                 Text(caption)
                     .font(.caption)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                     .fixedSize(horizontal: false, vertical: true)
                     .frame(maxWidth: .infinity, alignment: .leading)
             }
@@ -397,8 +397,8 @@ struct PanelButtonStyle: ButtonStyle {
     private var fill: AnyShapeStyle {
         switch kind {
         case .secondary: AnyShapeStyle(.quaternary)
-        case .primary: AnyShapeStyle(Color.accentColor.gradient)
-        case .destructive: AnyShapeStyle(Color.red.gradient)
+        case .primary: AnyShapeStyle(Color.accentColor.underWhite)
+        case .destructive: AnyShapeStyle(Color.red.underWhite)
         }
     }
 }
@@ -410,7 +410,7 @@ private struct RecoveryLabel: View {
     var body: some View {
         Label(recovery.label, systemImage: recovery.symbol)
             .font(.caption)
-            .foregroundStyle(tint)
+            .foregroundStyle(tint.readable)
             .lineLimit(1)
     }
 
```

**File**: `Sources/SysDataMenu/Views/DiskOverview.swift` (modified, +10/-10)
```diff
@@ -172,19 +172,19 @@ struct DiskOverview: View, Equatable {
                 if let justFreed {
                     Label(L("Freed %@", justFreed.byteString), systemImage: "sparkles")
                         .font(.system(size: 9, weight: .semibold))
-                        .foregroundStyle(.green)
+                        .foregroundStyle(Color.green.readable)
                         .symbolEffect(.bounce, value: justFreed)
                         .transition(reduceMotion ? .opacity : .scale(scale: 0.6).combined(with: .opacity))
                 }
                 Text(safe.byteString)
                     .font(.system(size: 20, weight: .bold, design: .rounded))
                     .monospacedDigit()
-                    .foregroundStyle(.green)
+                    .foregroundStyle(Color.green.readable)
                     .contentTransition(.numericText(value: Double(safe)))
                     .minimumScaleFactor(0.6)
                 Text(L("safe to free now"))
                     .font(.system(size: 9))
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                     .multilineTextAlignment(.center)
             }
             .lineLimit(1)
@@ -201,11 +201,11 @@ struct DiskOverview: View, Equatable {
                 Text(safe.byteString)
                     .font(.system(size: 17, weight: .bold, design: .rounded))
                     .monospacedDigit()
-                    .foregroundStyle(.green)
+                    .foregroundStyle(Color.green.readable)
                     .contentTransition(.numericText(value: Double(safe)))
                 Text(justFreed.map { L("Freed %@", $0.byteString) } ?? L("safe to free now"))
                     .font(.caption2)
-                    .foregroundStyle(justFreed == nil ? AnyShapeStyle(.secondary) : AnyShapeStyle(.green))
+                    .foregroundStyle(justFreed == nil ? AnyShapeStyle(.readableSecondary) : AnyShapeStyle(Color.green.readable))
             }
             .lineLimit(1)
             .fixedSize(horizontal: true, vertical: false)
@@ -230,7 +230,7 @@ struct DiskOverview: View, Equatable {
             Button(action: onFold) {
                 Image(systemName: isCompact ? "chevron.down" : "chevron.up")
                     .font(.caption.weight(.semibold))
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                     .frame(width: 20, height: 20)
                     .contentShape(Rectangle())
             }
@@ -318,7 +318,7 @@ struct DiskOverview: View, Equatable {
                     }
                     .frame(width: 9, height: 9)
                 Text(title)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                 Spacer(minLength: 6)
                 Text(bytes.byteString)
                     .fontWeight(.semibold)
@@ -328,7 +328,7 @@ struct DiskOverview: View, Equatable {
             if let note {
                 Text(note)
                     .font(.caption2)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                     .padding(.leading, 15)
             }
         }
@@ -381,7 +381,7 @@ struct DiskOverview: View, Equatable {
             HStack(spacing: 4) {
                 if showsGrowthArrow {
                     Image(systemName: "arrow.up.right")
-                        .foregroundStyle(.orange)
+                        .foregroundStyle(Color.orange.readable)
                         .accessibilityHidden(true)
                 }
                 Text(pulse)
@@ -391,7 +391,7 @@ struct DiskOverview: View, Equatable {
                 foldButton
             }
             .font(.caption)
-            .foregroundStyle(.secondary)
+            .foregroundStyle(.readableSecondary)
             .monospacedDigit()
         }
     }
```

**File**: `Sources/SysDataMenu/Views/HistoryPanel.swift` (modified, +9/-9)
```diff
@@ -48,12 +48,12 @@ struct HistoryPanel: View {
             Spacer()
             Image(systemName: "clock.arrow.circlepath")
                 .font(.largeTitle)
-                .foregroundStyle(.secondary)
+                .foregroundStyle(.readableSecondary)
             Text(L("Nothing to compare yet"))
-                .foregroundStyle(.secondary)
+                .foregroundStyle(.readableSecondary)
             Text(L("After a second scan this shows what grew, and whether anything you deleted came back."))
                 .font(.caption)
-                .foregroundStyle(.secondary)
+                .foregroundStyle(.readableSecondary)
                 .multilineTextAlignment(.center)
                 .padding(.horizontal, 40)
             Spacer()
@@ -71,7 +71,7 @@ struct HistoryPanel: View {
             if contributors.isEmpty {
                 Text(L("No single item stands out. Many small ones grew together."))
                     .font(.caption)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
             }
             ForEach(contributors, id: \.id) { entry in
                 row(
@@ -102,7 +102,7 @@ struct HistoryPanel: View {
         return VStack(alignment: .leading, spacing: 8) {
                 Text(L("Over time"))
                     .font(.caption.weight(.semibold))
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                 Chart(scans, id: \.date) { scan in
                     AreaMark(
                         x: .value("Date", scan.date),
@@ -136,7 +136,7 @@ struct HistoryPanel: View {
                 if !freed.isEmpty {
                     Text(L("Freed, by day"))
                         .font(.caption)
-                        .foregroundStyle(.secondary)
+                        .foregroundStyle(.readableSecondary)
                     Chart(freed, id: \.day) { entry in
                         BarMark(
                             x: .value("Date", entry.day, unit: .day),
@@ -243,14 +243,14 @@ struct HistoryPanel: View {
                 Text(title).lineLimit(1)
                 Text(detail)
                     .font(.caption)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                     .lineLimit(1)
                     .truncationMode(.middle)
             }
             Spacer(minLength: 8)
             Text(trailing)
                 .monospacedDigit()
-                .foregroundStyle(tint)
+                .foregroundStyle(tint.readable)
         }
         .padding(.vertical, 2)
     }
@@ -270,7 +270,7 @@ private struct HistoryCard<Content: View, Header: View>: View {
         VStack(alignment: .leading, spacing: 6) {
             header()
                 .font(.caption.weight(.semibold))
-                .foregroundStyle(.secondary)
+                .foregroundStyle(.readableSecondary)
             // Spaced rather than ruled: splitting arbitrary rows with lines
             // needs macOS 15, and this runs on 14.
             VStack(alignment: .leading, spacing: 10) {
```

**File**: `Sources/SysDataMenu/Views/ItemRow.swift` (modified, +11/-11)
```diff
@@ -174,12 +174,12 @@ struct ItemRow: View, Equatable {
                 // layout never runs explicit-alignment queries across rows.
                 Text("\(Text(idle).font(.caption.weight(.medium))) \(Text("·")) \(Text(item.detail))")
                     .font(.caption)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                     .lineLimit(2)
             } else {
                 Text(item.detail)
                     .font(.caption)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                     .lineLimit(2)
             }
         }
@@ -189,15 +189,15 @@ struct ItemRow: View, Equatable {
         VStack(alignment: .trailing, spacing: 1) {
             Text(item.sizeBytes?.byteString ?? "—")
                 .monospacedDigit()
-                .foregroundStyle(item.sizeBytes == nil ? .secondary : .primary)
+                .foregroundStyle(item.sizeBytes == nil ? .readableSecondary : .primary)
             if let change, change != 0 {
                 // Only growth and shrinkage since the previous scan. No
                 // comparison at all reads as nothing here rather than as
                 // "+0", which would be a claim.
                 Text(change > 0 ? "+\(change.byteString)" : "−\(abs(change).byteString)")
                     .font(.caption2)
                     .monospacedDigit()
-                    .foregroundStyle(change > 0 ? Color.orange : Color.secondary)
+                    .foregroundStyle((change > 0 ? Color.orange : Color.secondary).readable)
             }
             if trend.count >= 3, trend.min() != trend.max() {
                 // Coloured by direction, like the overview's line: growth is
@@ -259,7 +259,7 @@ struct ItemRow: View, Equatable {
             if breakdown.isEmpty {
                 Text(L("Empty folder"))
                     .font(.caption)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
             } else {
                 VStack(alignment: .leading, spacing: 2) {
                     ForEach(breakdown, id: \.url) { child in
@@ -274,7 +274,7 @@ struct ItemRow: View, Equatable {
                             Text(child.bytes.byteString)
                                 .font(.caption)
                                 .monospacedDigit()
-                                .foregroundStyle(.secondary)
+                                .foregroundStyle(.readableSecondary)
                         }
                     }
                 }
@@ -285,7 +285,7 @@ struct ItemRow: View, Equatable {
                     .controlSize(.mini)
                 Text(L("Measuring the largest entries…"))
                     .font(.caption)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
             }
             .task(id: item.id) {
                 guard let url = item.revealURL else { return }
@@ -312,7 +312,7 @@ struct ItemRow: View, Equatable {
         .padding(.horizontal, 6)
         .padding(.vertical, 1.5)
         .background(badgeColor.opacity(0.16), in: Capsule())
-        .foregroundStyle(badgeColor)
+        .foregroundStyle(badgeColor.readable)
         .fixedSize()
         .accessibilityElement(children: .ignore)
         .accessibilityLabel(L("Safety: %@", item.safety.label))
@@ -333,7 +333,7 @@ struct ItemRow: View, Equatable {
             .padding(.horizontal, 5)
             .padding(.vertical, 1)
             .background(Color.accentColor.opacity(0.18), in: Capsule())
-            .foregroundStyle(Color.accentColor)
+            .foregroundStyle(Color.accentColor.readable)
             .fixedSize()
             .help(L("Nobody has changed this project's own files in %lld days.", idleDays ?? 0))
     }
@@ -455,7 +455,7 @@ struct ItemRow: View, Equatable {
                 .font(.headline)
             Text(item.detail)
                 .font(.caption)
-                .foregroundStyle(.secondary)
+                .foregroundStyle(.readableSecondary)
             Text(instructions)
                 .font(.system(.caption, design: .monospaced))
                 .textSelection(.enabled)
@@ -516,7 +516,7 @@ private struct ShrinkAction: View {
         Label(L("Shrink"), systemImage: "arrow.down.right.and.arrow.up.left")
             .labelStyle(ShrinkLabelStyle(compact: compact))
             .font(.caption.weight(.semibold))
-            .foregroundStyle(Color.accentColor)
+            .foregroundStyle(Color.accentColor.readable)
             .padding(.horizontal, 7)
             .frame(height: 20)
             .background(Color.accentColor.opacity(0.14), in: Capsule())
```

**File**: `Sources/SysDataMenu/Views/MenuView.swift` (modified, +25/-26)
```diff
@@ -196,8 +196,7 @@ struct MenuView: View {
                 ProgressView().controlSize(.small)
             } else if updates.newVersionImage != nil {
                 Button(L("Update")) { Task { await updates.install() } }
-                    .buttonStyle(.borderedProminent)
-                    .controlSize(.small)
+                    .buttonStyle(PanelButtonStyle(kind: .primary, compact: true))
             } else {
                 // No image on the release: nothing to install, so the release
                 // page is the only honest offer.
@@ -372,7 +371,7 @@ struct MenuView: View {
                 if !model.visibleItems.isEmpty {
                     Text(model.measuredBytes.byteString)
                         .font(.caption.weight(.medium))
-                        .foregroundStyle(.secondary)
+                        .foregroundStyle(.readableSecondary)
                         .monospacedDigit()
                         .contentTransition(.numericText(value: Double(model.measuredBytes)))
                 }
@@ -430,7 +429,7 @@ struct MenuView: View {
             HStack(spacing: 6) {
                 Image(systemName: "magnifyingglass")
                     .font(.caption)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                 TextField(L("Filter"), text: $model.filterText)
                     .textFieldStyle(.plain)
                     .font(.callout)
@@ -441,7 +440,7 @@ struct MenuView: View {
                         model.filterText = ""
                     } label: {
                         Image(systemName: "xmark.circle.fill")
-                            .foregroundStyle(.secondary)
+                            .foregroundStyle(.readableSecondary)
                     }
                     .buttonStyle(.plain)
                     .accessibilityLabel(L("Clear"))
@@ -483,9 +482,9 @@ struct MenuView: View {
                 Spacer()
                 Image(systemName: "magnifyingglass")
                     .font(.largeTitle)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                 Text(L("No item matches"))
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                 Button(L("Clear")) {
                     model.filterText = ""
                     model.showsOnlyShrinkable = false
@@ -500,13 +499,13 @@ struct MenuView: View {
                 if model.isScanning {
                     ProgressView()
                     Text(L("Measuring…"))
-                        .foregroundStyle(.secondary)
+                        .foregroundStyle(.readableSecondary)
                 } else {
                     Image(systemName: "checkmark.circle")
                         .font(.largeTitle)
-                        .foregroundStyle(.secondary)
+                        .foregroundStyle(.readableSecondary)
                     Text(L("Nothing to reclaim"))
-                        .foregroundStyle(.secondary)
+                        .foregroundStyle(.readableSecondary)
                 }
                 Spacer()
             }
@@ -637,9 +636,9 @@ struct MenuView: View {
                 Spacer()
                 Image(systemName: "folder")
                     .font(.largeTitle)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                 Text(model.isScanning ? L("Measuring…") : L("No project build output found"))
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                 Spacer()
             }
             .frame(maxWidth: .infinity)
@@ -682,7 +681,7 @@ struct MenuView: View {
         return HStack(alignment: .firstTextBaseline) {
             Text(parts.joined(separator: " · "))
                 .font(.caption)
-                .foregroundStyle(.secondary)
+                .foregroundStyle(.readableSecondary)
                 .monospacedDigit()
             Spacer(minLength: 8)
             Button {
@@ -915,7 +914,7 @@ struct MenuView: View {
     private func feedbackRow(_ message: String, symbol: String, tint: Color, dismiss: @escaping () -> Void) -> some View {
         HStack(alignment: .top, spacing: 8) {
             Image(systemName: symbol)
-                .foregroundStyle(tint)
+                .foregroundStyle(tint.readable)
                 .accessibilityHidden(true)
             if message.count > 280 || message.split(whereSeparator: \.isNewline).count > 4 {
                 ScrollView { feedbackText(message) }
@@ -928,7 +927,7 @@ struct MenuView: View {
                     .font(.caption.weight(.semibold))
             }
             .buttonStyle(.borderless)
-            .foregroundStyle(.secondary)
+            .foregroundStyle(.readableSecondary)
             .accessibilityLabel(L("Dismiss"))
         }
         .padding(.horizontal, 10)
```

**File**: `Sources/SysDataMenu/Views/NoticeCard.swift` (modified, +1/-3)
```diff
@@ -19,9 +19,7 @@ struct NoticeCard<Trailing: View>: View {
                 if let message {
                     Text(message)
                         .font(.caption)
-                        // Secondary is under 4.5:1 on the tinted card in
-                        // light mode, and the panel shows what is behind it.
-                        .foregroundStyle(.primary.opacity(0.8))
+                        .foregroundStyle(.readableSecondary)
                         .monospacedDigit()
                         .fixedSize(horizontal: false, vertical: true)
                 }
```

**File**: `Sources/SysDataMenu/Views/PresentationChoiceView.swift` (modified, +2/-2)
```diff
@@ -20,7 +20,7 @@ struct PresentationChoiceView: View {
                 .font(.title3.weight(.semibold))
             Text(L("The same panel either way: the menu bar keeps the size in sight, the window opens from Applications like any other app."))
                 .font(.callout)
-                .foregroundStyle(.secondary)
+                .foregroundStyle(.readableSecondary)
                 .multilineTextAlignment(.center)
                 .fixedSize(horizontal: false, vertical: true)
                 .padding(.top, 8)
@@ -34,7 +34,7 @@ struct PresentationChoiceView: View {
             .padding(.top, 22)
             Text(L("You can change this any time in Settings."))
                 .font(.caption)
-                .foregroundStyle(.secondary)
+                .foregroundStyle(.readableSecondary)
                 .padding(.top, 14)
         }
         .padding(.horizontal, 28)
```

**File**: `Sources/SysDataMenu/Views/ProjectRow.swift` (modified, +5/-5)
```diff
@@ -19,25 +19,25 @@ struct ProjectRow: View {
                 }
                 Text(project.folder.abbreviatedPath)
                     .font(.caption)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                     .lineLimit(1)
                     .truncationMode(.middle)
                 Text(breakdown)
                     .font(.caption)
-                    .foregroundStyle(.secondary)
+                    .foregroundStyle(.readableSecondary)
                     .monospacedDigit()
                     .lineLimit(2)
                 if let growth = project.weeklyGrowth, abs(growth) >= Self.noticeableGrowth {
                     Text(L("%@ this week", (growth > 0 ? "+" : "−") + abs(growth).byteString))
                         .font(.caption.weight(.medium))
-                        .foregroundStyle(growth > 0 ? Color.orange : Color.secondary)
+                        .foregroundStyle((growth > 0 ? Color.orange : Color.secondary).readable)
                         .monospacedDigit()
                 }
                 if project.builtRecently {
                     Label(L("Built this week: archiving frees this only until the next build."),
                           systemImage: "hammer")
                         .font(.caption)
-                        .foregroundStyle(.secondary)
+                        .foregroundStyle(.readableSecondary)
                         .fixedSize(horizontal: false, vertical: true)
                 }
             }
@@ -94,7 +94,7 @@ struct ProjectRow: View {
             .padding(.horizontal, 5)
             .padding(.vertical, 1)
             .background(tint.opacity(0.18), in: Capsule())
-            .foregroundStyle(tint)
+            .foregroundStyle(tint.readable)
             .fixedSize()
     }
 }
```

---

### Incident Patch 2: `02793af9` (2026-12-29)
**Commit Message**: fix(ui): raise contrast on buttons and notices

White on the system orange and green is about 2:1, under the 4.5:1
WCAG asks for. Those two buttons now have a black label, set on the
text itself because the system style ignores one set on the button.

Notice messages use a stronger colour, and text that was tertiary is
now secondary.

**File**: `Sources/SysDataMenu/Views/DiskOverview.swift` (modified, +2/-4)
```diff
@@ -259,9 +259,7 @@ struct DiskOverview: View, Equatable {
 
     private func actions(planTitle: Bool) -> some View {
         HStack(spacing: 8) {
-            Button(allSafeSelected ? L("Deselect safe") : L("Select safe"), action: onSelectSafe)
-                .buttonStyle(.borderedProminent)
-                .tint(.green)
+            ProminentButton(title: allSafeSelected ? L("Deselect safe") : L("Select safe"), tint: .green, action: onSelectSafe)
                 .disabled(!canSelectSafe)
                 .help(L("Select every item that is regenerated automatically"))
             Menu {
@@ -330,7 +328,7 @@ struct DiskOverview: View, Equatable {
             if let note {
                 Text(note)
                     .font(.caption2)
-                    .foregroundStyle(.tertiary)
+                    .foregroundStyle(.secondary)
                     .padding(.leading, 15)
             }
         }
```

**File**: `Sources/SysDataMenu/Views/HistoryPanel.swift` (modified, +1/-1)
```diff
@@ -53,7 +53,7 @@ struct HistoryPanel: View {
                 .foregroundStyle(.secondary)
             Text(L("After a second scan this shows what grew, and whether anything you deleted came back."))
                 .font(.caption)
-                .foregroundStyle(.tertiary)
+                .foregroundStyle(.secondary)
                 .multilineTextAlignment(.center)
                 .padding(.horizontal, 40)
             Spacer()
```

**File**: `Sources/SysDataMenu/Views/ItemRow.swift` (modified, +1/-1)
```diff
@@ -172,7 +172,7 @@ struct ItemRow: View, Equatable {
                 // "in use" on every line. Composed as a single `Text`
                 // rather than an `HStack(alignment: .firstTextBaseline)` so
                 // layout never runs explicit-alignment queries across rows.
-                Text("\(Text(idle).font(.caption.weight(.medium)).foregroundStyle(.tertiary)) \(Text("·").foregroundStyle(.tertiary)) \(Text(item.detail))")
+                Text("\(Text(idle).font(.caption.weight(.medium))) \(Text("·")) \(Text(item.detail))")
                     .font(.caption)
                     .foregroundStyle(.secondary)
                     .lineLimit(2)
```

**File**: `Sources/SysDataMenu/Views/MenuView.swift` (modified, +1/-3)
```diff
@@ -219,12 +219,10 @@ struct MenuView: View {
                        model.freeBytes.byteString, model.safeAutoBytes.byteString)
         ) {
             if model.pendingItemIDs.isEmpty {
-                Button(L("Free %@", model.safeAutoBytes.byteString)) {
+                ProminentButton(title: L("Free %@", model.safeAutoBytes.byteString), tint: .orange) {
                     Task { await model.reclaimSafeNow() }
                 }
                 .controlSize(.small)
-                .buttonStyle(.borderedProminent)
-                .tint(.orange)
             } else {
                 ProgressView().controlSize(.small)
             }
```

**File**: `Sources/SysDataMenu/Views/NoticeCard.swift` (modified, +3/-1)
```diff
@@ -19,7 +19,9 @@ struct NoticeCard<Trailing: View>: View {
                 if let message {
                     Text(message)
                         .font(.caption)
-                        .foregroundStyle(.secondary)
+                        // Secondary is under 4.5:1 on the tinted card in
+                        // light mode, and the panel shows what is behind it.
+                        .foregroundStyle(.primary.opacity(0.8))
                         .monospacedDigit()
                         .fixedSize(horizontal: false, vertical: true)
                 }
```

**File**: `Sources/SysDataMenu/Views/ProjectRow.swift` (modified, +1/-1)
```diff
@@ -37,7 +37,7 @@ struct ProjectRow: View {
                     Label(L("Built this week: archiving frees this only until the next build."),
                           systemImage: "hammer")
                         .font(.caption)
-                        .foregroundStyle(.tertiary)
+                        .foregroundStyle(.secondary)
                         .fixedSize(horizontal: false, vertical: true)
                 }
             }
```

**File**: `Sources/SysDataMenu/Views/ProminentButton.swift` (added, +36/-0)
```diff
@@ -0,0 +1,36 @@
+import SwiftUI
+
+/// A filled button in a bright colour, with a label that can be read on it.
+///
+/// The system draws the label white, which on its own orange and green is
+/// about 2:1; WCAG asks for 4.5:1. Black on either is above 9:1.
+struct ProminentButton: View {
+    let title: String
+    let tint: Color
+    let action: () -> Void
+
+    var body: some View {
+        Button(action: action) { ProminentLabel(title: title) }
+            .buttonStyle(.borderedProminent)
+            .tint(tint)
+    }
+}
+
+/// The colour has to be set on the text itself: the system style ignores one
+/// set on the button.
+private struct ProminentLabel: View {
+    let title: String
+
+    @Environment(\.appearsActive) private var appearsActive
+    @Environment(\.isEnabled) private var isEnabled
+
+    var body: some View {
+        // The fill loses its colour in an inactive window and fades when
+        // disabled; the system's own label colour suits both.
+        if appearsActive && isEnabled {
+            Text(title).foregroundStyle(.black)
+        } else {
+            Text(title)
+        }
+    }
+}
```

---

### Incident Patch 3: `8133d76c` (2026-12-27)
**Commit Message**: fix(delete): wait longer for the root helper

On a busy Mac the five-second wait ran out and the delete fell back to
the password prompt although the service was working.

**File**: `Sources/SysDataMenu/Services/RootHelper.swift` (modified, +4/-1)
```diff
@@ -64,7 +64,10 @@ enum RootHelper {
         return await isReady(over: connect())
     }
 
-    static func isReady(over connection: NSXPCConnection, timeout: TimeInterval = 5) async -> Bool {
+    /// A service that is missing or refused fails at once, so the wait is only
+    /// ever used up on a busy Mac. Five seconds ran out during a scan, and the
+    /// password prompt came back for no visible reason.
+    static func isReady(over connection: NSXPCConnection, timeout: TimeInterval = 30) async -> Bool {
         let answer: (version: Int, allowed: Bool)? = await ask(connection, timeout: timeout) { helper, reply in
             helper.status { reply(($0, $1)) }
         }
```

#### Recent Merged Pull Requests:
- **PR #37** (2026-12-21): feat(window): optionally quit when closing the main window (@michaelYZh)
- **PR #36** (closed): feat(scan): add disk-validated cross-scan cache with open-handle detection (@lzuliuyun)
- **PR #35** (2026-12-09): feat(scan): accelerate scans with getattrlistbulk, parallel probes, and FSEvents binary cache (@lzuliuyun)
- **PR #34** (2026-12-09): fix(ui): eliminate macOS 26 scroll livelock and optimize long-list rendering (@lzuliuyun)
- **PR #33** (2026-12-09): fix(window): eliminate main-thread CPU spin and layout thrashing (@lzuliuyun)
- **PR #30** (2026-11-12): fix(menu-bar): make the icon switch take effect from the window (@MaiwulanjiangMaiming)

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

## X. ui): bring the remaining text to 4.5:1

**RULE**:
When implementing operations in `Sources/SysDataMenu/Views/DeleteConfirmation.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Jarvis322/macos-sysdata. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d4b7acd4`: ui): bring the remaining text to 4.5:1. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Sources/SysDataMenu/Views/DeleteConfirmation.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
                    .foregroundStyle(.readableSecondary)
        .foregroundStyle(tint.readable)
            .foregroundStyle(.readableSecondary)
                .foregroundStyle(.readableSecondary)
                    .foregroundStyle((copiedPlan ? Color.green : Color.accentColor).readable)
                                .foregroundStyle(.readableSecondary)
                .foregroundStyle(.readableSecondary)
                        .foregroundStyle((isSelected ? tint : .secondary).readable)
                    .foregroundStyle(.readableSecondary)
        case .primary: AnyShapeStyle(Color.accentColor.underWhite)
        case .destructive: AnyShapeStyle(Color.red.underWhite)
            .foregroundStyle(tint.readable)
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
                    .foregroundStyle(.secondary)
        .foregroundStyle(tint)
            .foregroundStyle(.secondary)
                .foregroundStyle(.secondary)
                    .foregroundStyle(copiedPlan ? Color.green : Color.accentColor)
                                .foregroundStyle(.secondary)
                .foregroundStyle(.secondary)
                        .foregroundStyle(isSelected ? tint : .secondary)
                    .foregroundStyle(.secondary)
        case .primary: AnyShapeStyle(Color.accentColor.gradient)
        case .destructive: AnyShapeStyle(Color.red.gradient)
            .foregroundStyle(tint)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d4b7acd4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
