# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: momenbasel-puremac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel-puremac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T02:12:03.822Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-momenbasel-puremac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel-puremac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T02:12:03.822Z`  
> **Learning ID**: `LEARN-EVO-momenbasel-puremac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from momenbasel-puremac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/momenbasel-puremac-learnings.md`  
> **Source**: github ([https://github.com/momenbasel/PureMac](https://github.com/momenbasel/PureMac))  
> **Source Version**: `fe585b31`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T02:11:16.837Z  
> **Learning ID**: `learn-github-momenbasel-puremac`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): momenbasel/PureMac

> **Canonical Artifact**: `07_PROJECT_LEARNING/momenbasel-puremac-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/momenbasel/PureMac](https://github.com/momenbasel/PureMac))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T02:11:16.832Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `momenbasel/PureMac`
- **Description**: Free, open-source macOS cleaner. CleanMyMac alternative with zero telemetry. Native SwiftUI, scheduled auto-cleaning, Xcode/Homebrew/system cache cleanup. MIT licensed.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 8029 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `PureMac/Core/AppConstants.swift`
```
//
//  AppConstants.swift
//  PureMac
//
//  Created by Theo Sementa on 12/04/2026.
//

import Foundation

struct AppConstants {
    
    static let appVersion: String = Bundle.main.infoDictionary?["CFBundleShortVersionString"] as? String ?? "0"
    
}

```

### Core Architecture Module: `PureMac/Logic/Utilities/CLI.swift`
```
import Foundation

struct CLI {
    private static let knownCommands: Set<String> = [
        "scan", "disk-info", "list",
        "help", "--help", "-h",
        "version", "--version", "-v",
    ]

    static func isKnownCommand(_ arg: String) -> Bool {
        knownCommands.contains(arg)
    }

    static func run() -> Never {
        let args = Array(CommandLine.arguments.dropFirst())

        guard let command = args.first else {
            printUsage()
            exit(0)
        }

        switch command {
        case "scan":
            handleScan(args: Array(args.dropFirst()))
        case "disk-info":
            handleDiskInfo()
        case "list":
            handleList()
        case "help", "--help", "-h":
            printUsage()
        case "version", "--version", "-v":
            printVersion()
        default:
            printError("Unknown command: \(command)")
            printUsage()
            exit(1)
        }
        exit(0)
    }

    // MARK: - Commands

    private static func handleScan(args: [String]) {
        let json = args.contains("--json")
        let categoryFilter = extractValue(for: "--category", in: args)

        let engine = ScanEngine()
        let categories: [CleaningCategory]

        if let filter = categoryFilter {
            guard let cat = CleaningCategory.scannable.first(where: {
                $0.rawValue.lowercased().replacingOccurrences(of: " ", with: "") ==
                filter.lowercased().replacingOccurrences(of: " ", with: "")
            }) else {
                printError("Unknown category: \(filter)")
                print("Available: \(CleaningCategory.scannable.map(\.rawValue).joined(separator: ", "))")
                exit(1)
            }
            categories = [cat]
        } else {
            categories = CleaningCategory.scannable
        }

        var allResults: [(String, Int, Int64)] = []

        let group = DispatchGroup()
        let queue = DispatchQueue(label: "cli.scan")

        for category in categories {
            group.enter()
            Task {
                let result = await engine.scanCategory(category)
                queue.sync {
                    allResults.append((category.rawValue, result.itemCount, result.totalSize))
                }
                group.leave()
            }
        }
        group.wait()

        if json {
            printJSON(allResults)
        } else {
            printTable(allResults)
        }
    }

    private static func handleDiskInfo() {
        let engine = ScanEngine()
        var info = DiskInfo()
        let group = DispatchGroup()
        group.enter()
        Task {
            info = await engine.getDiskInfo()
            group.leave()
        }
        group.wait()

        print("Disk Usage:")
        print("  Total:     \(info.formattedTotal)")
        print("  Used:      \(info.formattedUsed)")
        print("  Free:      \(info.formattedFree)")
        if info.purgeableSpace > 0 {
            print("  Purgeable: \(info.formattedPurgeable)")
        }
    }

    private static func handleList() {
        let apps = AppInfoFetcher.shared.fetchInstalledApps()
        print("Installed Apps (\(apps.count)):")
        for app in apps {
            let size = ByteCountFormatter.string(fromByteCount: app.size, countStyle: .file)
            print("  \(app.appName.padding(toLength: 35, withPad: " ", startingAt: 0)) \(size.padding(toLength: 12, withPad: " ", startingAt: 0)) \(app.bundleIdentifier)")
        }
    }

    // MARK: - Output

    private static func printTable(_ results: [(String, Int, Int64)]) {
        var totalSize: Int64 = 0
        var totalItems = 0

        print("Category                Items     Size")
        print("----------------------  -----     --------")
        for (name, count, size) in results {
            let sizeStr = ByteCountFormatter.string(fromByteCount: size, countStyle: .file)
            print("\(name.padding(toLength: 22, withPad: " ", startingAt: 0))  \(String(count).padding(toLength: 5, withPad: " ", startingAt: 0))     \(sizeStr)")
            totalSize += size
            totalItems += count
        }
        print("----------------------  -----     --------")
        let totalStr = ByteCountFormatter.string(fromByteCount: totalSize, countStyle: .file)
        print("Total                   \(String(totalItems).padding(toLength: 5, withPad: " ", startingAt: 0))     \(totalStr)")
    }

    private static func printJSON(_ results: [(String, Int, Int64)]) {
        var entries: [String] = []
        for (name, count, size) in results {
            entries.append("    {\"category\": \"\(name)\", \"items\": \(count), \"bytes\": \(size)}")
        }
        print("[\n\(entries.joined(separator: ",\n"))\n]")
    }

    private static func printUsage() {
        print("""
        PureMac CLI

        Usage: puremac <command> [options]

        Commands:
          scan                    Scan all categories
          scan --category <name>  Scan a specific category
          scan --json             Output as JSON
          disk-info               Show disk usage
          list                    List installed apps
          version                 Show version
          help                    Show this help

        Categories:
          \(CleaningCategory.scannable.map(\.rawValue).joined(separator: ", "))
        """)
    }

    private static func printVersion() {
        let version = Bundle.main.object(forInfoDictionaryKey: "CFBundleShortVersionString") as? String ?? "2.0.0"
        print("PureMac \(version)")
    }

    private static func printError(_ message: String) {
        FileHandle.standardError.write(Data("Error: \(message)\n".utf8))
    }

    private static func extractValue(for flag: String, in args: [String]) -> String? {
        guard let index = args.firstIndex(of: flag), index + 1 < args.count else { return nil }
        return args[index + 1]
    }
}

```

### Core Architecture Module: `PureMac/Logic/Utilities/DevToolCaches.swift`
```
import Foundation

/// The "Dev Tool Caches" category: one row per cache root of a developer tool.
///
/// `roots` is the single GUI list. It mirrors the "Dev Tools" targets in
/// `cli/Sources/puremac/Core/Catalog.swift` (paths and `selectedByDefault`);
/// the deviations are listed in `docs/DEV-TOOL-CACHES.md`. Project-level
/// artifacts (`node_modules`, Rust `target`) are deliberately not here.
///
/// Every root is an exact directory. `CleaningEngine` removes only a path that
/// equals one of these roots, never a descendant and never a parent.
enum DevToolCaches {
    /// How a root is emptied. The tool's own CLI is preferred whenever the tool
    /// manages its cache (lock handling, read-only files).
    enum Removal: Equatable {
        /// Plain `FileManager.removeItem` on the root.
        case unlink
        /// Plain removal, refused while a Gradle daemon or build is running.
        case unlinkUnlessGradleRunning
        /// `uv cache clean --cache-dir <root>` when `uv` exists, else plain removal.
        case uvCacheClean
        /// `go clean -cache` when `go` exists, else plain removal.
        case goCleanCache
        /// `go clean -modcache` when `go` exists. Never removed without `go`:
        /// module files are read-only, so plain removal fails midway.
        case goCleanModcache
    }

    struct Root: Equatable {
        /// Stable identifier, also used by tests and docs.
        let id: String
        /// Localization key shown as the row name.
        let nameKey: String
        /// Path relative to the home directory.
        let relativePath: String
        var selectedByDefault = true
        var removal: Removal = .unlink

        func path(home: String) -> String {
            (home as NSString).appendingPathComponent(relativePath)
        }
    }

    // Order matches the scan order shown in the UI.
    static let roots: [Root] = [
        Root(id: "bun", nameKey: "Bun cache", relativePath: ".bun/install/cache"),
        Root(id: "uv-xdg", nameKey: "uv cache", relativePath: ".cache/uv", removal: .uvCacheClean),
        Root(id: "uv-library", nameKey: "uv cache", relativePath: "Library/Caches/uv", removal: .uvCacheClean),
        Root(id: "pip-library", nameKey: "pip cache", relativePath: "Library/Caches/pip"),
        Root(id: "pip-xdg", nameKey: "pip cache", relativePath: ".cache/pip"),
        Root(id: "poetry-library", nameKey: "Poetry cache", relativePath: "Library/Caches/pypoetry"),
        Root(id: "poetry-xdg", nameKey: "Poetry cache", relativePath: ".cache/pypoetry"),
        Root(id: "cocoapods", nameKey: "CocoaPods cache", relativePath: "Library/Caches/CocoaPods"),
        Root(id: "swiftpm", nameKey: "Swift Package Manager cache", relativePath: "Library/Caches/org.swift.swiftpm"),
        Root(id: "gradle-caches", nameKey: "Gradle caches", relativePath: ".gradle/caches", removal: .unlinkUnlessGradleRunning),
        Root(id: "gradle-wrapper", nameKey: "Gradle wrapper distributions", relativePath: ".gradle/wrapper/dists", removal: .unlinkUnlessGradleRunning),
        // Cargo: only these four. ~/.cargo/bin and ~/.cargo/config.toml are never touched.
        Root(id: "cargo-registry-cache", nameKey: "Cargo registry cache", relativePath: ".cargo/registry/cache"),
        Root(id: "cargo-registry-index", nameKey: "Cargo registry index", relativePath: ".cargo/registry/index"),
        Root(id: "cargo-git-db", nameKey: "Cargo git database", relativePath: ".cargo/git/db"),
        Root(id: "cargo-git-checkouts", nameKey: "Cargo git checkouts", relativePath: ".cargo/git/checkouts"),
        Root(id: "go-build", nameKey: "Go build cache", relativePath: "Library/Caches/go-build", removal: .goCleanCache),
        // The CLI lists go/pkg/mod/cache (the download subset). `go clean -modcache`
        // removes all of GOMODCACHE, so the GUI row and its size cover go/pkg/mod.
        Root(id: "go-modcache", nameKey: "Go module cache", relativePath: "go/pkg/mod", removal: .goCleanModcache),
        Root(id: "deno-library", nameKey: "Deno cache", relativePath: "Library/Caches/deno"),
        Root(id: "deno-xdg", nameKey: "Deno cache", relativePath: ".cache/deno"),
        // The CLI lists all of ~/.pub-cache. bin/ and global_packages/ hold
        // `dart pub global activate` tools, so only downloaded packages are listed.
        Root(id: "pub-hosted", nameKey: "Dart pub packages", relativePath: ".pub-cache/hosted"),
        Root(id: "pub-git", nameKey: "Dart pub git packages", relativePath: ".pub-cache/git"),
        Root(id: "playwright-library", nameKey: "Playwright browsers", relativePath: "Library/Caches/ms-playwright"),
        Root(id: "playwright-xdg", nameKey: "Playwright browsers", relativePath: ".cache/ms-playwright"),
        Root(id: "puppeteer", nameKey: "Puppeteer browsers", relativePath: ".cache/puppeteer"),
        Root(id: "node-gyp-library", nameKey: "node-gyp headers", relativePath: "Library/Caches/node-gyp"),
        Root(id: "node-gyp-xdg", nameKey: "node-gyp headers", relativePath: ".cache/node-gyp"),
        Root(id: "electron", nameKey: "Electron download cache", relativePath: "Library/Caches/electron"),
        Root(id: "electron-builder", nameKey: "Electron Builder cache", relativePath: "Library/Caches/electron-builder"),
        // Opt-in: these can hold things that are not re-downloadable.
        Root(id: "maven", nameKey: "Maven repository (may hold local installs)", relativePath: ".m2/repository", selectedByDefault: false),
        Root(id: "nuget-packages", nameKey: "NuGet packages (may hold local packages)", relativePath: ".nuget/packages", selectedByDefault: false),
        Root(id: "nuget-http", nameKey: "NuGet HTTP cache", relativePath: ".local/share/NuGet/http-cache", selectedByDefault: false),
    ]

    /// Directories searched for `uv` and `go`. The GUI app does not inherit the
    /// shell `PATH`.
    static func toolSearchDirectories(home: String) -> [String] {
        [
            "/opt/homebrew/bin",
            "/usr/local/bin",
            "/usr/local/go/bin",
            "\(home)/.local/bin",
            "\(home)/.cargo/bin",
        ]
    }

    /// Process command-line fragments that identify a live Gradle daemon,
    /// wrapper client or test worker.
    static let gradleProcessMarkers = [
        "GradleDaemon",
        "GradleWrapperMain",
        "GradleWorkerMain",
        "org.gradle.launcher.GradleMain",
    ]

    /// Absolute, standardized root paths for `home`.
    static func absolutePaths(home: String) -> [String] {
        roots.map { ($0.path(home: home) as NSString).standardizingPath }
    }

    static func contains(_ path: String, home: String) -> Bool {
        let normalized = (path as NSString).standardizingPath
        return absolutePaths(home: home).contains {
            normalized == $0 || normalized.hasPrefix($0 + "/")
        }
    }

    /// The root whose path equals `path` exactly (after standardizing), or nil.
    /// Descendants, parents and relative paths do not match.
    static func root(forPath path: String, home: String) -> Root? {
        guard path.hasPrefix("/"), !path.utf8.contains(0) else { return nil }
        let standardized = (path as NSString).standardizingPath
        guard standardized == path else { return nil }
        let normalizedHome = (home as NSString).standardizingPath
        return roots.first { ($0.path(home: normalizedHome) as NSString).standardizingPath == standardized }
    }

    /// True when `path` or any directory between `home` and `path` is a symbolic
    /// link. `lstat` semantics: the link itself is inspected, never followed.
    static func hasSymlinkBelowHome(_ path: String, home: String) -> Bool {
        let normalizedHome = (home as NSString).standardizingPath
        var current = (path as NSString).standardizingPath
        guard current.hasPrefix(normalizedHome + "/") else { return true }
        while current.count > normalizedHome.count {
            var info = stat()
            if lstat(current, &info) == 0, (info.st_mode & S_IFMT) == S_IFLNK { return true }
            current = (current as NSString).deletingLastPathComponent
        }
        return false
    }

    /// True when any entry of `commandLines` names a Gradle process.
    static func containsGradleProcess(_ commandLines: [String]) -> Bool {
        commandLines.contains { line in
            gradleProcessMarkers.contains { line.contains($0) }
        }
    }
}

/// Everything about the host that the dev tool cache scan and clean read:
/// where tools live, whether Gradle runs, how long a tool may take. Injected
/// by tests so no real `uv`, `go` or process list is ever consulted.
struct DevToolCacheEnvironment: Sendable {
    /// Directories searched for `uv` and `go`. Empty means "use the defaults for home".
    var searchDirectories: [String]?
    /// Command line of every running process, read-only. nil when the process
    /// list cannot be read; callers then treat Gradle as running.
    var processCommandLines: @Sendable () -> [String]?
    /// Upper bound for a single `uv` or `go` invocation.
    var commandTimeout: TimeInterval
    /// Test seam: runs with the root path after the clean's first checks and
    /// before the final symlink re-check that precedes a plain unlink. Lets a
    /// test swap the root for a symlink inside the race window.
    var beforeUnlinkRecheck: @Sendable (String) -> Void = { _ in }

    static let live = DevToolCacheEnvironment(
        searchDirectories: nil,
        processCommandLines: { DevToolCacheEnvironment.livePSCommandLines() },
        commandTimeout: 300
    )

    func isGradleRunning() -> Bool {
        guard let lines = processCommandLines() else { return true }
        return DevToolCaches.containsGradleProcess(lines)
    }

    func locate(_ tool: String, home: String, fileManager: FileManager = .default) -> String? {
        let directories = searchDirectories ?? DevToolCaches.toolSearchDirectories(home: home)
        for dir
```

### Core Architecture Module: `PureMac/Logic/Utilities/FileProtection.swift`
```
import Foundation

/// Shared SIP/immutability check used by both ScanEngine (so protected
/// entries never surface as cleanable items) and CleaningEngine (so a
/// protected survivor is reported as "skipped, protected by macOS" instead
/// of a scary removal error).
enum FileProtection {

    /// True when the entry is SIP-protected or immutable: BSD flags carry
    /// SF_RESTRICTED/SF_IMMUTABLE/UF_IMMUTABLE, or the path has the
    /// com.apple.rootless xattr. Deleting these fails even with admin
    /// privileges.
    static func isProtectedFromDeletion(path: String) -> Bool {
        var sb = stat()
        if lstat(path, &sb) == 0 {
            // SF_RESTRICTED (0x00080000) isn't exported by Darwin's Swift
            // overlay, so spell out the literal; the immutable flags are.
            let protectedFlags: UInt32 = 0x0008_0000 | UInt32(SF_IMMUTABLE) | UInt32(UF_IMMUTABLE)
            if sb.st_flags & protectedFlags != 0 {
                return true
            }
        }

        // SIP also marks paths with the com.apple.rootless xattr, which
        // can be present even when st_flags reads 0.
        let bufSize = listxattr(path, nil, 0, XATTR_NOFOLLOW)
        if bufSize > 0 {
            var buffer = [CChar](repeating: 0, count: bufSize)
            let read = listxattr(path, &buffer, bufSize, XATTR_NOFOLLOW)
            if read > 0 {
                let names = Data(bytes: &buffer, count: read)
                    .split(separator: 0)
                    .compactMap { String(data: $0, encoding: .utf8) }
                if names.contains("com.apple.rootless") {
                    return true
                }
            }
        }

        return false
    }
}

```

### Core Architecture Module: `PureMac/Logic/Utilities/FileSize.swift`
```
import Darwin
import Foundation

/// Allocated-size calculation that works for both files and directories.
///
/// `URLResourceValues.totalFileAllocatedSize` does **not** recurse: on a
/// directory URL it returns only the directory inode's own allocation
/// (~96 bytes to a few KB on APFS), not the sum of the bundle's contents.
/// Reading it directly on an `.app` bundle or a support folder is what made
/// items display as a handful of bytes. For directories we enumerate and sum
/// the regular files instead.
enum FileSizeCalculator {
    private static let fileManager = FileManager.default

    /// On-disk allocated size of `url`. Recurses into directories.
    /// Returns `nil` if the item can't be read at all.
    static func size(of url: URL) -> Int64? {
        let values = try? url.resourceValues(forKeys: [.isDirectoryKey, .isSymbolicLinkKey])
        // Treat a symlink as a file (size of the link itself), never recursing
        // into its target. `.isDirectoryKey` resolves symlinks, so without this
        // guard a top-level symlink-to-directory would be walked as the target's
        // full tree — inflating the size, escaping the item's real footprint,
        // and mismatching deletion (removeItem deletes only the link). Check
        // isSymbolicLink first so the directory branch only sees real dirs.
        if values?.isSymbolicLink != true, values?.isDirectory == true {
            return directorySize(of: url)
        }
        return fileSize(of: url)
    }

    private static func fileSize(of url: URL) -> Int64? {
        if let values = try? url.resourceValues(forKeys: [.totalFileAllocatedSizeKey]),
           let size = values.totalFileAllocatedSize {
            return Int64(size)
        }
        if let values = try? url.resourceValues(forKeys: [.fileAllocatedSizeKey]),
           let size = values.fileAllocatedSize {
            return Int64(size)
        }
        guard let attrs = try? fileManager.attributesOfItem(atPath: url.path),
              let size = (attrs[.size] as? NSNumber)?.int64Value else { return nil }
        return size
    }

    static func directorySize(
        of url: URL,
        includeHidden: Bool = false,
        onEntry: (URL) -> Void = { _ in }
    ) -> Int64 {
        guard let root = FileAllocation(at: url), root.isDirectory, !root.isDataless else { return 0 }
        guard let enumerator = fileManager.enumerator(
            at: url,
            includingPropertiesForKeys: [],
            options: includeHidden ? [] : [.skipsHiddenFiles],
            errorHandler: { _, _ in true }
        ) else { return 0 }

        var total: Int64 = 0
        var ledger = FileAllocation.Ledger()
        for case let fileURL as URL in enumerator {
            if Task.isCancelled { break }
            onEntry(fileURL)
            guard let allocation = FileAllocation(at: fileURL) else { continue }
            if allocation.isDataless {
                if allocation.isDirectory { enumerator.skipDescendants() }
                continue
            }
            guard allocation.isRegularFile, let bytes = ledger.additionalBytes(for: allocation) else { continue }
            total += bytes
        }
        return total
    }
}

struct FileAllocation {
    private struct Identity: Hashable {
        let device: dev_t
        let id: UInt64
    }

    struct Ledger {
        private var linkedFiles: Set<Identity> = []
        private var cloneGroups: Set<Identity> = []

        mutating func additionalBytes(for allocation: FileAllocation) -> Int64? {
            if let link = allocation.hardLink, !linkedFiles.insert(link).inserted {
                return nil
            }
            if let data = allocation.sharedData, !cloneGroups.insert(data.id).inserted {
                return allocation.bytes - data.bytes
            }
            return allocation.bytes
        }
    }

    private let hardLink: Identity?
    private let sharedData: (id: Identity, bytes: Int64)?
    let isRegularFile: Bool
    let isDirectory: Bool
    let isDataless: Bool
    let bytes: Int64

    init?(at url: URL) {
        guard let allocation = url.withUnsafeFileSystemRepresentation({ path in
            path.flatMap { FileAllocation(atPath: $0) }
        }) else { return nil }
        self = allocation
    }

    private init?(atPath path: UnsafePointer<CChar>) {
        var info = stat()
        guard lstat(path, &info) == 0 else { return nil }
        let type = info.st_mode & S_IFMT
        isRegularFile = type == S_IFREG
        isDirectory = type == S_IFDIR
        isDataless = info.st_flags & UInt32(SF_DATALESS) != 0
        bytes = max(0, Int64(info.st_blocks)) * 512
        hardLink = isRegularFile && info.st_nlink > 1 ? Identity(device: info.st_dev, id: info.st_ino) : nil
        if isRegularFile && bytes > 0 && !isDataless, let stream = Self.sharedDataStream(atPath: path) {
            sharedData = (Identity(device: info.st_dev, id: stream.id), min(bytes, stream.bytes))
        } else {
            sharedData = nil
        }
    }

    private static func sharedDataStream(atPath path: UnsafePointer<CChar>) -> (id: UInt64, bytes: Int64)? {
        var attributes = attrlist()
        attributes.bitmapcount = UInt16(ATTR_BIT_MAP_COUNT)
        attributes.fileattr = attrgroup_t(ATTR_FILE_DATAALLOCSIZE)
        attributes.forkattr = attrgroup_t(ATTR_CMNEXT_CLONEID | ATTR_CMNEXT_EXT_FLAGS)

        return withUnsafeTemporaryAllocation(of: UInt32.self, capacity: 7) { storage in
            let buffer = UnsafeMutableRawBufferPointer(storage)
            let status = getattrlist(path, &attributes, buffer.baseAddress, buffer.count,
                                     UInt32(FSOPT_NOFOLLOW | FSOPT_ATTR_CMN_EXTENDED))
            guard status == 0, storage[0] == UInt32(buffer.count) else { return nil }
            let dataBytes = buffer.loadUnaligned(fromByteOffset: 4, as: Int64.self)
            let cloneID = buffer.loadUnaligned(fromByteOffset: 12, as: UInt64.self)
            let flags = buffer.loadUnaligned(fromByteOffset: 20, as: UInt64.self)
            guard dataBytes > 0, cloneID != 0, flags & UInt64(EF_MAY_SHARE_BLOCKS) != 0 else { return nil }
            return (cloneID, dataBytes)
        }
    }
}

```

### Core Architecture Module: `PureMac/Logic/Utilities/Logger.swift`
```
import Foundation
import os

struct LogEntry: Identifiable, Sendable {
    let id = UUID()
    let timestamp = Date()
    let message: String
    let level: LogLevel
    let source: String
}

enum LogLevel: String, Sendable, CaseIterable {
    case debug
    case info
    case warning
    case error

    fileprivate var osLogType: OSLogType {
        switch self {
        case .debug: return .debug
        case .info: return .info
        case .warning: return .default
        case .error: return .error
        }
    }
}

@MainActor
final class Logger: ObservableObject {

    static let shared = Logger()

    @Published private(set) var entries: [LogEntry] = []

    private static let maxEntries = 1000

    private let osLogger: os.Logger

    private init() {
        let subsystem = Bundle.main.bundleIdentifier ?? "com.puremac.app"
        self.osLogger = os.Logger(subsystem: subsystem, category: "general")
    }

    nonisolated func log(_ message: String, level: LogLevel = .info, source: String = #function) {
        osLogger.log(level: level.osLogType, "\(message, privacy: .public)")

        let entry = LogEntry(message: message, level: level, source: source)
        Task { @MainActor [weak self] in
            self?.append(entry)
        }
    }

    private func append(_ entry: LogEntry) {
        entries.append(entry)
        if entries.count > Self.maxEntries {
            entries.removeFirst(entries.count - Self.maxEntries)
        }
    }
}

```

### Core Architecture Module: `PureMac/Logic/Utilities/OrphanSafetyPolicy.swift`
```
import Foundation

enum OrphanSafetyPolicy {
    private static let home = FileManager.default.homeDirectoryForCurrentUser.path

    // Conservative allowlist: only volatile data directories.
    static let allowedRoots: [String] = [
        "\(home)/Library/Caches",
        "\(home)/Library/Logs",
        "\(home)/Library/Saved Application State",
        "\(home)/Library/HTTPStorages",
        "\(home)/Library/WebKit",
        "\(home)/Library/Application Support/CrashReporter",
        "/Library/Caches",
        "/Library/Logs",
    ]

    private static let blockedFragments: [String] = [
        "/Library/Preferences",
        "/Library/PreferencePanes",
        "/Library/Containers",
        "/Library/Group Containers",
        "/Library/Application Scripts",
        "/Library/LaunchAgents",
        "/Library/LaunchDaemons",
        "/Library/PrivilegedHelperTools",
        "/Library/Keychains",
        "/Library/Mail",
        "/Library/Safari",
        "/Library/Messages",
        "/Library/Calendars",
        "/Library/Accounts",
        "/Library/Mobile Documents",
        "/Library/CloudStorage",
    ]

    static func isSafeCandidate(_ url: URL) -> Bool {
        let path = normalizedPath(url)
        let lowerPath = path.lowercased()

        // Belt-and-suspenders: reject any high-risk home dotpath (defined in
        // Conditions.swift). The allowedRoots filter below would catch most
        // of these, but this early block keeps the rule obvious.
        for root in highRiskHomeDotPaths {
            if path == root || path.hasPrefix(root + "/") {
                return false
            }
        }

        // Require the match to land STRICTLY inside the allowed root, not at a
        // sibling like /tmpfoo. Trailing "/" prevents hasPrefix from matching
        // sibling directories whose names merely start with the root name.
        guard allowedRoots.contains(where: { root in
            let rootWithSlash = root.lowercased() + "/"
            return lowerPath.hasPrefix(rootWithSlash)
        }) else {
            return false
        }

        if blockedFragments.contains(where: { lowerPath.contains($0.lowercased()) }) {
            return false
        }

        let name = url.lastPathComponent.lowercased()
        if name.hasPrefix("com.apple.") || name == ".globalpreferences.plist" {
            return false
        }

        return true
    }

    private static func normalizedPath(_ url: URL) -> String {
        let standardized = url.standardizedFileURL
        return standardized.resolvingSymlinksInPath().path
    }
}

```

### Core Architecture Module: `PureMac/Logic/Utilities/ProviderPaths.swift`
```
import Foundation

/// Hard denylist for cloud File Provider state (issue #142).
///
/// iCloud Drive, and every other provider that plugs into FileProvider.framework,
/// keeps a database of what it believes is on disk. Removing a file underneath it
/// with `unlink` does not tell the provider anything, so its snapshot and the
/// filesystem drift apart. `fileproviderctl check` then reports invariants like
/// `is_on_disk_but_not_in_FS_Snapshot`, and Finder copies out of iCloud Drive slow
/// from instant to tens of seconds because every read goes through reconciliation.
/// A user reported exactly this after one cleanup: 513 of 19693 files broken, and
/// the live service rebuilt the inconsistent state ~10s after each repair.
///
/// These directories are implementation detail owned by `bird`, `cloudd`, and
/// `fileproviderd`. They are never junk, they are never safe to reclaim, and no
/// amount of space saved justifies corrupting a user's cloud sync state.
enum ProviderPaths {

    /// Roots that must never be scanned, offered, or deleted. Any path equal to
    /// or beneath one of these is off limits.
    ///
    /// The engines canonicalize a symlinked home, so the roots are spelled
    /// under every form of the home: literal, symlink-resolved, and resolved
    /// then standardized. Otherwise a canonical path under a symlinked home
    /// would never match a root built from the literal home.
    static func deniedRoots(
        homeDirectory: URL = FileManager.default.homeDirectoryForCurrentUser
    ) -> [String] {
        let resolved = homeDirectory.resolvingSymlinksInPath()
        var homes: [String] = []
        for home in [homeDirectory.standardizedFileURL.path, resolved.path, resolved.standardizedFileURL.path]
        where !homes.contains(home) {
            homes.append(home)
        }
        return homes.flatMap { home in
            [
                // iCloud Drive user-visible root and its per-app containers.
                "\(home)/Library/Mobile Documents",
                // Third-party providers (Dropbox, OneDrive, Google Drive, ...).
                "\(home)/Library/CloudStorage",
                // FileProvider framework state and per-provider domains.
                "\(home)/Library/Application Support/FileProvider",
                "\(home)/Library/Application Support/CloudDocs",
                // Provider extension containers.
                "\(home)/Library/Daemon Containers",
                // Live databases, not reclaimable caches, despite living in Caches.
                "\(home)/Library/Caches/CloudKit",
                "\(home)/Library/Caches/com.apple.bird",
                "\(home)/Library/Caches/com.apple.cloudkit",
                "\(home)/Library/Caches/com.apple.cloudd",
                "\(home)/Library/Caches/com.apple.FileProvider",
            ]
        }
    }

    /// True when `path` is inside provider-owned state and must be left alone.
    ///
    /// The check runs against both the literal path and its symlink-resolved
    /// form. That second pass matters: with "Desktop & Documents Folders" sync
    /// enabled, `~/Desktop` and `~/Documents` resolve into
    /// `~/Library/Mobile Documents/com~apple~CloudDocs`, so an innocuous-looking
    /// root can walk straight into iCloud state.
    static func isProviderOwned(
        _ path: String,
        homeDirectory: URL = FileManager.default.homeDirectoryForCurrentUser
    ) -> Bool {
        let roots = deniedRoots(homeDirectory: homeDirectory)
        let candidates = [
            (path as NSString).standardizingPath,
            URL(fileURLWithPath: path).resolvingSymlinksInPath().path,
        ]
        for candidate in candidates {
            // Any component of the form `com~apple~CloudDocs` (or any other
            // provider domain) marks provider territory regardless of location.
            if candidate.contains("com~apple~") { return true }
            for root in roots where candidate == root || candidate.hasPrefix(root + "/") {
                return true
            }
        }
        return false
    }
}

```

### Core Architecture Module: `PureMac/Logic/Utilities/SimulatorRuntimeSupport.swift`
```
import Foundation

/// Parsing + selection policy for `xcrun simctl runtime`.
/// Kept free of Process I/O so unit tests can cover the scan/clean contract
/// without talking to CoreSimulator.
enum SimulatorRuntimeSupport {
    static let xcrunPath = "/usr/bin/xcrun"
    static let xcodeSelectPath = "/usr/bin/xcode-select"
    static let missingXcrunMessage =
        String(localized: "Xcode command-line tools not found — install Xcode or run xcode-select --install")

    struct RuntimeInfo: Equatable {
        let identifier: String
        let displayName: String
        let sizeBytes: Int64
        let deletable: Bool
        let lastUsedAt: Date?
    }

    /// True when an active developer directory is configured. `/usr/bin/xcrun`
    /// is a base-OS shim and exists even without developer tools; invoking it
    /// in that state can show Apple's command-line-tools installer dialog.
    static func isXcrunAvailable(
        statusRunner: (_ executablePath: String, _ arguments: [String]) -> Int32 = runStatus
    ) -> Bool {
        statusRunner(xcodeSelectPath, ["-p"]) == 0
    }

    /// Parse stdout from `xcrun simctl runtime list -j`.
    /// Returns nil when the payload is empty or not the expected dictionary.
    static func parseRuntimeListJSON(_ jsonText: String) -> [RuntimeInfo]? {
        let trimmed = jsonText.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !trimmed.isEmpty,
              let data = trimmed.data(using: .utf8),
              let json = try? JSONSerialization.jsonObject(with: data) as? [String: [String: Any]]
        else {
            return nil
        }

        let isoFormatter = ISO8601DateFormatter()
        isoFormatter.formatOptions = [.withInternetDateTime]

        var runtimes: [RuntimeInfo] = []
        for (key, info) in json {
            let identifier = (info["identifier"] as? String) ?? key
            let version = info["version"] as? String
            let build = info["build"] as? String
            let platform = platformName(from: info["platformIdentifier"] as? String)
            let sizeBytes = (info["sizeBytes"] as? NSNumber)?.int64Value ?? 0
            let deletable = info["deletable"] as? Bool ?? true
            let lastUsedAt: Date? = {
                guard let raw = info["lastUsedAt"] as? String else { return nil }
                return isoFormatter.date(from: raw)
            }()

            let displayName: String = {
                var parts: [String] = []
                if let platform { parts.append(platform) }
                if let version { parts.append(version) }
                let base = parts.isEmpty ? String(localized: "Simulator runtime") : parts.joined(separator: " ")
                if let build { return "\(base) (\(build))" }
                return base
            }()

            runtimes.append(RuntimeInfo(
                identifier: identifier,
                displayName: displayName,
                sizeBytes: sizeBytes,
                deletable: deletable,
                lastUsedAt: lastUsedAt
            ))
        }

        return runtimes.sorted {
            if $0.sizeBytes != $1.sizeBytes { return $0.sizeBytes > $1.sizeBytes }
            return $0.displayName.localizedStandardCompare($1.displayName) == .orderedAscending
        }
    }

    /// Build opt-in cleanable rows. Runtime downloads are recoverable only by
    /// downloading them again, so Smart Scan must never preselect them.
    static func makeCleanableItems(from runtimes: [RuntimeInfo]) -> [CleanableItem] {
        runtimes.compactMap { runtime in
            guard runtime.sizeBytes > 0 else { return nil }
            return CleanableItem(
                name: runtime.displayName,
                path: CleanableItem.simctlRuntimePathPrefix + runtime.identifier,
                size: runtime.sizeBytes,
                category: .xcodeJunk,
                isSelected: false,
                lastModified: runtime.lastUsedAt
            )
        }
    }

    static func platformName(from platformIdentifier: String?) -> String? {
        guard let platformIdentifier else { return nil }
        switch platformIdentifier {
        case "com.apple.platform.iphonesimulator": return "iOS"
        case "com.apple.platform.watchsimulator": return "watchOS"
        case "com.apple.platform.appletvsimulator": return "tvOS"
        case "com.apple.platform.xrsimulator": return "visionOS"
        default:
            if platformIdentifier.contains("iphone") { return "iOS" }
            if platformIdentifier.contains("watch") { return "watchOS" }
            if platformIdentifier.contains("tv") { return "tvOS" }
            if platformIdentifier.contains("xr") || platformIdentifier.contains("vision") {
                return "visionOS"
            }
            return nil
        }
    }

    /// Run `/usr/bin/xcrun` after an availability check. Returns status -1 and
    /// `missingXcrunMessage` when the binary is absent so callers can skip
    /// scan rows / surface a clean delete error.
    static func runXcrun(
        _ arguments: [String],
        availabilityCheck: () -> Bool = { isXcrunAvailable() }
    ) -> (status: Int32, stdout: String, stderr: String) {
        guard availabilityCheck() else {
            Logger.shared.log("No active developer directory reported by xcode-select", level: .warning)
            return (-1, "", missingXcrunMessage)
        }

        let task = Process()
        task.executableURL = URL(fileURLWithPath: xcrunPath)
        task.arguments = arguments
        let stdoutPipe = Pipe()
        let stderrPipe = Pipe()
        task.standardOutput = stdoutPipe
        task.standardError = stderrPipe
        do {
            try task.run()
        } catch {
            Logger.shared.log(
                "xcrun \(arguments.joined(separator: " ")) failed to launch: \(error.localizedDescription)",
                level: .warning
            )
            return (-1, "", error.localizedDescription)
        }
        let outData = stdoutPipe.fileHandleForReading.readDataToEndOfFile()
        let errData = stderrPipe.fileHandleForReading.readDataToEndOfFile()
        task.waitUntilExit()
        return (
            task.terminationStatus,
            String(data: outData, encoding: .utf8) ?? "",
            String(data: errData, encoding: .utf8) ?? ""
        )
    }

    static func runStatus(_ executablePath: String, _ arguments: [String]) -> Int32 {
        let task = Process()
        task.executableURL = URL(fileURLWithPath: executablePath)
        task.arguments = arguments
        task.standardOutput = Pipe()
        task.standardError = Pipe()
        do {
            try task.run()
            task.waitUntilExit()
            return task.terminationStatus
        } catch {
            return -1
        }
    }
}

```

### Core Architecture Module: `PureMac/Services/CleaningEngine.swift`
```
import Foundation

actor CleaningEngine {
    private let fileManager = FileManager.default
    /// Always symlink-resolved so allow-listed roots agree with ScanEngine and
    /// XcodeBuildMCPDerivedDataSupport path checks on symlinked homes.
    private let homeDirectory: URL
    private let binaryThinner = BinaryThinner()
    private let devTools: DevToolCacheEnvironment

    init(
        homeDirectory: URL = FileManager.default.homeDirectoryForCurrentUser,
        devToolEnvironment: DevToolCacheEnvironment = .live
    ) {
        self.homeDirectory = XcodeBuildMCPDerivedDataSupport.canonicalHomeDirectory(homeDirectory)
        self.devTools = devToolEnvironment
    }

    struct CleaningResult {
        var freedSpace: Int64 = 0
        var itemsCleaned: Int = 0
        var errors: [String] = []
        var cleanedPaths: Set<String> = []
        /// Destination paths returned by FileManager.trashItem. Keeping these
        /// lets callers and tests distinguish recoverable Trash moves from
        /// irreversible removals.
        var trashedPaths: Set<String> = []
        // Items that user-level FileManager.removeItem refused with EACCES /
        // EPERM. These are root-owned and need an admin-privileged second
        // pass via cleanWithAdminPrivileges(items:).
        var requiresAdmin: [CleanableItem] = []
        // Paths skipped because they are SIP-protected or immutable (see
        // FileProtection). Deleting these fails even as root, so they are
        // recorded here — not in errors — and must never trigger the
        // "Couldn't clean everything" alert.
        var protectedPaths: Set<String> = []
        var skippedProtected: Int { protectedPaths.count }
        // Paths deliberately left alone because the owning tool is busy (uv
        // cache locked, Gradle running). The reason is in `errors`; unlike a
        // survivor, Full Disk Access cannot fix these, so they must not raise
        // the Grant Access prompt.
        var skippedPaths: Set<String> = []
        var receiptRows: [CleanupReceipt.Row] = []
        var permissionDenied: Set<UUID> = []

        mutating func merge(_ other: Self) {
            freedSpace += other.freedSpace
            itemsCleaned += other.itemsCleaned
            errors.append(contentsOf: other.errors)
            cleanedPaths.formUnion(other.cleanedPaths)
            trashedPaths.formUnion(other.trashedPaths)
            protectedPaths.formUnion(other.protectedPaths)
            skippedPaths.formUnion(other.skippedPaths)
            permissionDenied.formUnion(other.permissionDenied)
            requiresAdmin.append(contentsOf: other.requiresAdmin)
            receiptRows.append(contentsOf: other.receiptRows)
        }
    }

    // MARK: - Public API

    func cleanItems(_ items: [CleanableItem], progressHandler: @Sendable (Double) -> Void) async -> CleaningResult {
        var result = CleaningResult()
        let exclusions = CleanupExclusions.paths()
        for (index, item) in items.enumerated() {
            var single = checkedIdentityResult(for: item) ?? CleaningResult()
            if single.receiptRows.isEmpty {
                single = await cleanItem(item, exclusions: exclusions)
                if single.requiresAdmin.isEmpty && single.receiptRows.isEmpty {
                    let disposition: CleanupDisposition
                    if single.protectedPaths.contains(item.path) {
                        disposition = .protected
                    } else if single.skippedPaths.contains(item.path) || CleanupExclusions.excludes(item.path, paths: exclusions) {
                        disposition = .skipped
                    } else if !single.errors.isEmpty {
                        disposition = .failed
                    } else if single.cleanedPaths.contains(item.path) {
                        let operation = CleanupOperation(item, homeDirectory: homeDirectory)
                        if operation == .trash && single.itemsCleaned > 0 {
                            disposition = .trashed
                        } else if single.itemsCleaned > 0 || item.isActionItem {
                            disposition = operation == .delete ? .removed : .completed
                        } else {
                            disposition = .missing
                        }
                    } else {
                        disposition = .skipped
                    }
                    single.receiptRows.append(.init(
                        item: item, disposition: disposition,
                        bytes: disposition == .trashed ? item.size : single.freedSpace,
                        detail: single.errors.first, trashPath: single.trashedPaths.first
                    ))
                }
            }
            result.merge(single)
            progressHandler(Double(index + 1) / Double(items.count))
        }
        return result
    }

    func putBack(_ recovery: TrackedTrashMove) throws {
        let path = recovery.originalURL.path
        guard XcodeBuildMCPDerivedDataSupport.isManagedDerivedDataPath(path, homeDirectory: homeDirectory) else {
            throw TrackedTrashMove.Failure.unavailable
        }
        if XcodeBuildMCPDerivedDataSupport.workspaceKey(forManagedDerivedDataPath: path, homeDirectory: homeDirectory) != nil {
            guard let lock = XcodeBuildMCPDerivedDataSupport.acquireLifecycleLock(
                forManagedDerivedDataPath: path, homeDirectory: homeDirectory, createParentIfMissing: false
            ) else { throw TrackedTrashMove.Failure.workspaceBusy }
            defer { XcodeBuildMCPDerivedDataSupport.releaseLifecycleLock(lock) }
            try recovery.putBack()
        } else {
            try recovery.putBack()
        }
    }

    private func checkedIdentityResult(for item: CleanableItem) -> CleaningResult? {
        guard let expected = item.reviewedIdentity else { return nil }
        let current = CleanupFileIdentity.read(item)
        var result = CleaningResult()
        if current == .missing {
            result.cleanedPaths.insert(item.path)
            result.receiptRows = [.init(item: item, disposition: .missing)]
        } else if current == .unreadable || expected == .unreadable || current != expected {
            let detail = current == .unreadable || expected == .unreadable
                ? String(localized: "Could not verify this item.")
                : String(localized: "Changed since review. Scan again to review this item.")
            result.skippedPaths.insert(item.path)
            result.receiptRows = [.init(item: item, disposition: .skipped, detail: detail, requiresRescan: true)]
        } else {
            return nil
        }
        return result
    }

    private func cleanItem(_ item: CleanableItem, exclusions: [String]) async -> CleaningResult {
        var result = CleaningResult()
        if CleanupExclusions.excludes(item.path, paths: exclusions) {
            result.errors.append(String(localized: "Excluded from cleanup: \(item.name)"))
            return result
        }

        if item.category == .aiApps, !isSupportedAIAppPath(item.path) {
            result.errors.append("Unsupported AI app cleanup path: \(item.path)")
            return result
        }

        if item.category == .purgeableSpace {
            let purged = await purgePurgeableSpace()
            result.freedSpace += purged
            if purged > 0 { result.itemsCleaned += 1 }
            // Purgeable space is a one-shot reclaim action, not a file
            // unlink. Mark it handled so it isn't later mistaken for an
            // item that "couldn't be removed" (the purge ran regardless of
            // how much APFS chose to release). See issue #112.
            result.cleanedPaths.insert(item.path)
            return result
        }

        if item.category == .universalBinaries {
            // Thinning is a lipo rewrite plus re-sign, not a file unlink,
            // so it bypasses the delete path entirely. The item path is
            // the app bundle; the per-binary work list is re-derived here
            // so a stale scan can't strip slices that no longer exist.
            let thinOutcome = await thinUniversalBinaryItem(item)
            result.freedSpace += thinOutcome.freed
            if thinOutcome.cleaned {
                result.itemsCleaned += 1
                result.cleanedPaths.insert(item.path)
            }
            if let error = thinOutcome.error {
                result.errors.append(error)
            }
            return result
        }

        if item.category == .languageFiles {
            // Localizations are sealed into the bundle's CodeResources; a
            // plain unlink would break the app's code signature, so the
            // folder is removed through BinaryThinner's staged re-sign
            // flow instead of the delete path.
            let lprojOutcome = await removeLanguageFileItem(item)
            result.freedSpace += lprojOutcome.freed
            if lprojOutcome.cleaned {
                result.itemsCleaned += 1
                result.cleanedPaths.insert(item.path)
            }
            if let error = lprojOutcome.error {
                result.errors.append(error)
            }
            return result
        }

        if item.category == .devToolCaches {
            // Developer tool caches never take the generic unlink path:
            // each root is validated by exact match, and tools that manage
            // their own cache (uv, go) are cleaned through their CLI.
            let outcome = await cleanDevToolCache(item)
            result.freedSpace += outcome.freed
            if outcome.removed { result.itemsCleaned += 1 }
            if outcome.handled { result.cleanedPaths.insert(item.path) }
            if outcome.skipped { result.skippedPaths.insert(item.path) }
            if let error = outcome.error { result.errors.append(error) }
            return result
        }

        if item.cat
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #144** (2026-08-10): **[Bug] PureMac corrupts applications on default settings, reinstalls needed**
  *Symptoms*: After a cleanup, several apps stop working and require to be reinstalled.  In my case and single run: - Cursor - GitKraken - Jetbrains Toolbox - Figma - Keka - Ableton Live 12 - Stats  Steps to reproduce the behavior: 1. Do a Cleanup. 2. Test every app, you'll find one that uses cache completely broken.  Keka shows permission prompts during the cleanup. Clearly touching stuff that shouldn't.  <img width="302" height="410" alt="Image" src="https://github.com/user-attachments/assets/6ceaff45-b464-41a5-a7ca-d1b559d98877" />  Screenshot on opening all apps mentioned.  - macOS version: macOS Tahoe Version 26.5.2 (25F84) - PureMac version: 2.9.4 (24) - Install method: (Homebrew / DMG / App Store / Source): DMG

- **Issue #142** (2026-08-21): **[Bug] Cleanup appears to corrupt iCloud Drive File Provider metadata and causes severe Finder copy delays**
  *Symptoms*: **Describe the bug**  Immediately after running a cleanup with PureMac, Finder operations involving iCloud Drive became extremely slow. Copying a fully downloaded folder containing 36 files (19.9 MB total) from iCloud Drive to the local Downloads folder, which was effectively instant before the cleanup, started taking approximately 9–23 seconds.  The timing strongly suggests that the PureMac cleanup triggered the problem, because:  - the slowdown started immediately after using PureMac; - there had been no recent macOS update before the symptom appeared; - PureMac was not running afterward and no persistent PureMac background job was found; - the SSD, memory, network, and ordinary local file I/O tested normally; - Safe Mode did not change the behavior; - Apple's File Provider consistency checker now reports hundreds of broken invariants.  I cannot conclusively identify which PureMac cleaning category caused the damage because PureMac does not expose a persistent, user-readable log of the exact paths removed. Please treat the PureMac causal link as a strong timeline-based suspicion, not as a proven identification of a specific source-code path. The application should retain a detailed cleanup transaction log so destructive side effects can be audited.  **To reproduce**  1. Enable iCloud Drive and keep a folder containing multiple small, fully downloaded files. 2. Confirm that copying the folder from iCloud Drive to a local folder such as Downloads is fast. 3. Run a PureMac cle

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

### Incident Patch 1: `fe585b31` (2026-11-30)
**Commit Message**: chore: refresh star history

**File**: `assets/star-history-dark.svg` (modified, +11/-11)
```diff
@@ -23,18 +23,18 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="62" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.65 366.82 L66.66 365.71 L72.05 364.56 L72.29 363.44 L72.65 362.3 L73.07 361.18 L73.41 360.03 L73.75 358.89 L74.37 357.77 L74.81 356.62 L75.48 355.51 L75.81 354.36 L76.02 353.24 L76.2 352.1 L76.38 350.98 L76.54 349.83 L76.66 348.69 L76.76 347.57 L76.89 346.42 L77 345.31 L77.13 344.16 L77.28 343.05 L77.49 341.9 L77.62 340.75 L77.73 339.64 L77.84 338.49 L77.94 337.37 L78.05 336.23 L78.12 335.11 L78.22 333.96 L78.34 332.82 L78.5 331.7 L78.63 330.55 L78.75 329.44 L78.89 328.29 L79.08 327.17 L79.34 326.03 L79.65 324.88 L80.13 323.76 L80.48 322.62 L80.93 321.5 L81.24 320.35 L81.54 319.24 L81.85 318.09 L82.16 316.97 L82.78 315.83 L83.6 314.68 L84.02 313.56 L84.27 312.42 L84.7 311.3 L85.17 310.15 L85.98 309.04 L86.38 307.89 L86.55 306.74 L86.74 305.63 L86.84 304.48 L86.94 303.37 L87.06 302.22 L87.21 301.1 L87.35 299.96 L87.49 298.81 L87.62 297.69 L87.79 296.55 L87.96 295.43 L88.16 294.28 L88.4 293.17 L88.65 292.02 L89.02 290.87 L89.43 289.76 L89.95 288.61 L90.26 287.49 L90.72 286.35 L91.64 285.23 L92.97 284.08 L94.36 282.97 L95.44 281.82 L96.31 280.67 L97.66 279.56 L98.96 278.41 L100.91 277.29 L101.62 276.15 L102.15 275.03 L103.22 273.88 L103.86 272.74 L104.64 271.62 L105.25 270.47 L106.47 269.36 L107.88 268.21 L110.43 267.1 L111.7 265.95 L113.35 264.8 L115.08 263.69 L115.95 262.54 L118.24 261.42 L121.14 260.27 L124.01 259.16 L127.88 258.01 L130.87 256.9 L136.39 255.75 L141.66 254.6 L143.93 253.49 L144.61 252.34 L146.62 251.22 L148.17 250.08 L151.01 248.96 L153.78 247.81 L154.7 246.67 L155.65 245.55 L156.9 244.4 L157.94 243.29 L158.88 242.14 L159.7 241.02 L164.35 239.88 L167.89 238.73 L171.85 237.61 L177 236.47 L180.62 235.35 L184.04 234.2 L190.57 233.09 L195.05 231.94 L201.22 230.79 L204.49 229.68 L210.68 228.53 L219.04 227.42 L228.5 226.27 L238.17 225.15 L243.87 224.01 L253.4 222.89 L260.96 221.74 L270.9 220.6 L279.24 219.48 L288.31 218.33 L297.4 217.22 L300.75 216.07 L306.99 214.95 L316.12 213.81 L322.38 212.66 L332.08 211.54 L340.43 210.4 L349.71 209.28 L352 208.13 L353.49 207.02 L357.07 205.87 L359.85 204.72 L364.11 203.61 L371.16 202.46 L376.92 201.34 L385.02 200.2 L393.09 199.08 L397.83 197.93 L403.01 196.82 L409.66 195.67 L416.08 194.52 L421.67 193.41 L427.68 192.26 L436.24 191.15 L439.53 190 L442.56 188.88 L444.18 187.74 L444.85 186.59 L446.16 185.47 L449.84 184.33 L454.14 183.21 L458.96 182.06 L466.28 180.95 L472.81 179.8 L482.33 178.65 L491.63 177.54 L494.97 176.39 L496.42 175.27 L501.48 174.13 L508.85 173.01 L513.54 171.86 L517.86 170.72 L520.99 169.6 L524.19 168.45 L528.88 167.34 L534.91 166.19 L541.04 165.07 L542.25 163.93 L543.8 162.81 L546.97 161.66 L549.53 160.52 L555.43 159.4 L561.02 158.25 L567.26 157.14 L574.93 155.99 L579.33 154.88 L583.97 153.73 L589.13 152.58 L594.56 151.47 L598.76 150.32 L603.21 149.2 L609.04 148.06 L612.16 146.94 L616.14 145.79 L619.68 144.64 L624.04 143.53 L628.05 142.38 L630.71 141.27 L633.46 140.12 L638.32 139 L643.56 137.86 L648.26 136.71 L650.85 135.59 L655.26 134.45 L659.56 133.33 L665.03 132.18 L671.63 131.07 L679.05 129.92 L684.96 128.8 L690.28 127.66 L696.96 126.51 L703.14 125.39 L709.42 124.25 L715.28 123.13 L723.73 121.98 L730.11 120.87 L736 119.72 L736 368 L62 368 Z" fill="url(#fill-starhistorydarksvg)"/>
-  <path d="M62 367.97 L65.65 366.82 L66.66 365.71 L72.05 364.56 L72.29 363.44 L72.65 362.3 L73.07 361.18 L73.41 360.03 L73.75 358.89 L74.37 357.77 L74.81 356.62 L75.48 355.51 L75.81 354.36 L76.02 353.24 L76.2 352.1 L76.38 350.98 L76.54 349.83 L76.66 348.69 L76.76 347.57 L76.89 346.42 L77 345.31 L77.13 344.16 L77.28 343.05 L77.49 341.9 L77.62 340.75 L77.73 339.64 L77.84 338.49 L77.94 337.37 L78.05 336.23 L78.12 335.11 L78.22 333.96 L78.34 332.82 L78.5 331.7 L78.63 330.55 L78.75 329.44 L78.89 328.29 L79.08 327.17 L79.34 326.03 L79.65 324.88 L80.13 323.76 L80.48 322.62 L80.93 321.5 L81.24 320.35 L81.54 319.24 L81.85 318.09 L82.16 316.97 L82.78 315.83 L83.6 314.68 L84.02 313.56 L84.27 312.42 L84.7 311.3 L85.17 310.15 L85.98 309.04 L86.38 307.89 L86.55 306.74 L86.74 305.63 L86.84 304.48 L86.94 303.37 L87.06 302.22 L87.21 301.1 L87.35 299.96 L87.49 298.81 L87.62 297.69 L87.79 296.55 L87.96 295.43 L88.16 294.28 L88.4 293.17 L88.65 292.02 L89.02 290.87 L89.43 289.76 L89.95 288.61 L90.26 287.49 L90.72 286.35 L91.64 285.23 L92.97 284.08 L94.36 282.97 L95.44 281.82 L96.31 280.67 L97.66 279.56 L98.96 278.41 L100.91 277.29 L101.62 276.15 L102.15 275.03 L103.22 273.88 L103.86 272.74 L104.64 271.62 L105.25 270.47 L106.47 269.36 L107.88 268.21 L110.43 267.1 L111.7 265.95 L113.35 264.8 L115.08 263.69 L115.95 262.54 L118.24 261.42 L121.14 260.27 L124.01 259.16 L127.88 258.01 L130.87 256.9 L136.39 255.75 L141.66 254.6 L143.93 253.49 L144.61 252.34 L146.62 251.22 L148.17 250.08 L151.01 2
```

**File**: `assets/star-history.svg` (modified, +11/-11)
```diff
@@ -23,18 +23,18 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="62" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.65 366.82 L66.66 365.71 L72.05 364.56 L72.29 363.44 L72.65 362.3 L73.07 361.18 L73.41 360.03 L73.75 358.89 L74.37 357.77 L74.81 356.62 L75.48 355.51 L75.81 354.36 L76.02 353.24 L76.2 352.1 L76.38 350.98 L76.54 349.83 L76.66 348.69 L76.76 347.57 L76.89 346.42 L77 345.31 L77.13 344.16 L77.28 343.05 L77.49 341.9 L77.62 340.75 L77.73 339.64 L77.84 338.49 L77.94 337.37 L78.05 336.23 L78.12 335.11 L78.22 333.96 L78.34 332.82 L78.5 331.7 L78.63 330.55 L78.75 329.44 L78.89 328.29 L79.08 327.17 L79.34 326.03 L79.65 324.88 L80.13 323.76 L80.48 322.62 L80.93 321.5 L81.24 320.35 L81.54 319.24 L81.85 318.09 L82.16 316.97 L82.78 315.83 L83.6 314.68 L84.02 313.56 L84.27 312.42 L84.7 311.3 L85.17 310.15 L85.98 309.04 L86.38 307.89 L86.55 306.74 L86.74 305.63 L86.84 304.48 L86.94 303.37 L87.06 302.22 L87.21 301.1 L87.35 299.96 L87.49 298.81 L87.62 297.69 L87.79 296.55 L87.96 295.43 L88.16 294.28 L88.4 293.17 L88.65 292.02 L89.02 290.87 L89.43 289.76 L89.95 288.61 L90.26 287.49 L90.72 286.35 L91.64 285.23 L92.97 284.08 L94.36 282.97 L95.44 281.82 L96.31 280.67 L97.66 279.56 L98.96 278.41 L100.91 277.29 L101.62 276.15 L102.15 275.03 L103.22 273.88 L103.86 272.74 L104.64 271.62 L105.25 270.47 L106.47 269.36 L107.88 268.21 L110.43 267.1 L111.7 265.95 L113.35 264.8 L115.08 263.69 L115.95 262.54 L118.24 261.42 L121.14 260.27 L124.01 259.16 L127.88 258.01 L130.87 256.9 L136.39 255.75 L141.66 254.6 L143.93 253.49 L144.61 252.34 L146.62 251.22 L148.17 250.08 L151.01 248.96 L153.78 247.81 L154.7 246.67 L155.65 245.55 L156.9 244.4 L157.94 243.29 L158.88 242.14 L159.7 241.02 L164.35 239.88 L167.89 238.73 L171.85 237.61 L177 236.47 L180.62 235.35 L184.04 234.2 L190.57 233.09 L195.05 231.94 L201.22 230.79 L204.49 229.68 L210.68 228.53 L219.04 227.42 L228.5 226.27 L238.17 225.15 L243.87 224.01 L253.4 222.89 L260.96 221.74 L270.9 220.6 L279.24 219.48 L288.31 218.33 L297.4 217.22 L300.75 216.07 L306.99 214.95 L316.12 213.81 L322.38 212.66 L332.08 211.54 L340.43 210.4 L349.71 209.28 L352 208.13 L353.49 207.02 L357.07 205.87 L359.85 204.72 L364.11 203.61 L371.16 202.46 L376.92 201.34 L385.02 200.2 L393.09 199.08 L397.83 197.93 L403.01 196.82 L409.66 195.67 L416.08 194.52 L421.67 193.41 L427.68 192.26 L436.24 191.15 L439.53 190 L442.56 188.88 L444.18 187.74 L444.85 186.59 L446.16 185.47 L449.84 184.33 L454.14 183.21 L458.96 182.06 L466.28 180.95 L472.81 179.8 L482.33 178.65 L491.63 177.54 L494.97 176.39 L496.42 175.27 L501.48 174.13 L508.85 173.01 L513.54 171.86 L517.86 170.72 L520.99 169.6 L524.19 168.45 L528.88 167.34 L534.91 166.19 L541.04 165.07 L542.25 163.93 L543.8 162.81 L546.97 161.66 L549.53 160.52 L555.43 159.4 L561.02 158.25 L567.26 157.14 L574.93 155.99 L579.33 154.88 L583.97 153.73 L589.13 152.58 L594.56 151.47 L598.76 150.32 L603.21 149.2 L609.04 148.06 L612.16 146.94 L616.14 145.79 L619.68 144.64 L624.04 143.53 L628.05 142.38 L630.71 141.27 L633.46 140.12 L638.32 139 L643.56 137.86 L648.26 136.71 L650.85 135.59 L655.26 134.45 L659.56 133.33 L665.03 132.18 L671.63 131.07 L679.05 129.92 L684.96 128.8 L690.28 127.66 L696.96 126.51 L703.14 125.39 L709.42 124.25 L715.28 123.13 L723.73 121.98 L730.11 120.87 L736 119.72 L736 368 L62 368 Z" fill="url(#fill-starhistorysvg)"/>
-  <path d="M62 367.97 L65.65 366.82 L66.66 365.71 L72.05 364.56 L72.29 363.44 L72.65 362.3 L73.07 361.18 L73.41 360.03 L73.75 358.89 L74.37 357.77 L74.81 356.62 L75.48 355.51 L75.81 354.36 L76.02 353.24 L76.2 352.1 L76.38 350.98 L76.54 349.83 L76.66 348.69 L76.76 347.57 L76.89 346.42 L77 345.31 L77.13 344.16 L77.28 343.05 L77.49 341.9 L77.62 340.75 L77.73 339.64 L77.84 338.49 L77.94 337.37 L78.05 336.23 L78.12 335.11 L78.22 333.96 L78.34 332.82 L78.5 331.7 L78.63 330.55 L78.75 329.44 L78.89 328.29 L79.08 327.17 L79.34 326.03 L79.65 324.88 L80.13 323.76 L80.48 322.62 L80.93 321.5 L81.24 320.35 L81.54 319.24 L81.85 318.09 L82.16 316.97 L82.78 315.83 L83.6 314.68 L84.02 313.56 L84.27 312.42 L84.7 311.3 L85.17 310.15 L85.98 309.04 L86.38 307.89 L86.55 306.74 L86.74 305.63 L86.84 304.48 L86.94 303.37 L87.06 302.22 L87.21 301.1 L87.35 299.96 L87.49 298.81 L87.62 297.69 L87.79 296.55 L87.96 295.43 L88.16 294.28 L88.4 293.17 L88.65 292.02 L89.02 290.87 L89.43 289.76 L89.95 288.61 L90.26 287.49 L90.72 286.35 L91.64 285.23 L92.97 284.08 L94.36 282.97 L95.44 281.82 L96.31 280.67 L97.66 279.56 L98.96 278.41 L100.91 277.29 L101.62 276.15 L102.15 275.03 L103.22 273.88 L103.86 272.74 L104.64 271.62 L105.25 270.47 L106.47 269.36 L107.88 268.21 L110.43 267.1 L111.7 265.95 L113.35 264.8 L115.08 263.69 L115.95 262.54 L118.24 261.42 L121.14 260.27 L124.01 259.16 L127.88 258.01 L130.87 256.9 L136.39 255.75 L141.66 254.6 L143.93 253.49 L144.61 252.34 L146.62 251.22 L148.17 250.08 L151.01 248.9
```

---

### Incident Patch 2: `0e64c5ef` (2026-11-29)
**Commit Message**: chore: refresh star history

**File**: `assets/star-history-dark.svg` (modified, +11/-11)
```diff
@@ -23,18 +23,18 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="62" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.51 366.85 L66.67 365.71 L72.09 364.59 L72.33 363.44 L72.68 362.33 L73.12 361.18 L73.45 360.06 L73.77 358.92 L74.35 357.8 L74.86 356.65 L75.52 355.54 L75.87 354.39 L76.06 353.28 L76.26 352.13 L76.43 351.01 L76.58 349.87 L76.71 348.75 L76.82 347.6 L76.94 346.49 L77.05 345.34 L77.18 344.22 L77.33 343.08 L77.54 341.96 L77.68 340.81 L77.76 339.7 L77.89 338.55 L77.99 337.43 L78.11 336.29 L78.19 335.17 L78.27 334.02 L78.4 332.91 L78.55 331.76 L78.68 330.65 L78.81 329.5 L78.94 328.38 L79.14 327.24 L79.4 326.12 L79.68 324.97 L80.14 323.86 L80.52 322.71 L80.99 321.59 L81.29 320.45 L81.6 319.33 L81.92 318.18 L82.2 317.07 L82.74 315.92 L83.62 314.8 L84.1 313.66 L84.34 312.54 L84.74 311.39 L85.22 310.28 L86.02 309.13 L86.44 308.02 L86.63 306.87 L86.82 305.75 L86.93 304.61 L87.03 303.49 L87.15 302.34 L87.28 301.23 L87.43 300.08 L87.56 298.96 L87.7 297.82 L87.86 296.7 L88.05 295.55 L88.24 294.44 L88.49 293.29 L88.71 292.17 L89.07 291.03 L89.49 289.91 L89.99 288.76 L90.34 287.65 L90.79 286.5 L91.53 285.39 L92.98 284.27 L94.21 283.12 L95.29 282.01 L96.18 280.86 L97.3 279.74 L98.82 278.6 L100.85 277.48 L101.72 276.33 L102.25 275.22 L103.12 274.07 L103.91 272.95 L104.65 271.81 L105.27 270.69 L106.57 269.54 L107.49 268.43 L110.55 267.28 L111.38 266.16 L113.37 265.02 L115.19 263.9 L116.03 262.76 L118.07 261.64 L120.47 260.49 L123.96 259.38 L127.64 258.23 L130.3 257.11 L135.94 255.97 L141.26 254.85 L144.21 253.7 L144.76 252.59 L145.85 251.44 L147.94 250.32 L150.97 249.18 L153.94 248.06 L154.76 246.91 L155.81 245.8 L156.88 244.65 L158.1 243.54 L159.03 242.39 L159.87 241.27 L162.77 240.13 L167.82 239.01 L171.57 237.86 L176.28 236.75 L180.82 235.6 L183.25 234.48 L190.13 233.34 L194.44 232.22 L201.19 231.07 L203.44 229.96 L209.44 228.81 L217.58 227.69 L227.44 226.55 L237.01 225.43 L243.64 224.28 L249.89 223.17 L260.4 222.02 L267.94 220.91 L277.97 219.76 L286.42 218.64 L295.4 217.5 L301.32 216.38 L305.46 215.23 L315.53 214.12 L322.21 212.97 L329.19 211.85 L339.76 210.71 L347.75 209.59 L352.82 208.44 L354.08 207.33 L357.56 206.18 L360.41 205.06 L363.79 203.92 L370.92 202.8 L376.16 201.69 L383.86 200.54 L392.04 199.42 L398.96 198.28 L402.17 197.16 L409.4 196.01 L414.31 194.9 L421.59 193.75 L427.46 192.63 L434.91 191.49 L439.87 190.37 L442.92 189.22 L445.37 188.11 L446.12 186.96 L447.25 185.84 L449.68 184.7 L454.34 183.58 L459.21 182.43 L465.32 181.32 L471.77 180.17 L480.34 179.05 L488.9 177.91 L496.26 176.79 L497.41 175.65 L501.48 174.53 L507.67 173.38 L513.3 172.27 L518.31 171.12 L521.52 170 L524.57 168.86 L528.42 167.74 L533.54 166.59 L539.28 165.48 L543.84 164.33 L545.26 163.21 L547.85 162.07 L550.47 160.95 L554.67 159.8 L560.42 158.69 L566.17 157.54 L575.35 156.43 L579.74 155.28 L583.93 154.16 L588.44 153.01 L593.95 151.9 L598.9 150.75 L603.43 149.64 L610.19 148.49 L612.82 147.37 L616.08 146.23 L620.32 145.11 L624.58 143.96 L628.24 142.85 L632.67 141.7 L633.85 140.58 L638.53 139.44 L643.99 138.32 L649.79 137.17 L651.87 136.06 L656.19 134.91 L659.76 133.8 L665.1 132.65 L670.99 131.53 L678.65 130.39 L684.11 129.27 L690.29 128.12 L696.7 127.01 L703.2 125.86 L709.58 124.74 L714.75 123.6 L722.22 122.48 L729.17 121.33 L736 120.22 L736 368 L62 368 Z" fill="url(#fill-starhistorydarksvg)"/>
-  <path d="M62 367.97 L65.51 366.85 L66.67 365.71 L72.09 364.59 L72.33 363.44 L72.68 362.33 L73.12 361.18 L73.45 360.06 L73.77 358.92 L74.35 357.8 L74.86 356.65 L75.52 355.54 L75.87 354.39 L76.06 353.28 L76.26 352.13 L76.43 351.01 L76.58 349.87 L76.71 348.75 L76.82 347.6 L76.94 346.49 L77.05 345.34 L77.18 344.22 L77.33 343.08 L77.54 341.96 L77.68 340.81 L77.76 339.7 L77.89 338.55 L77.99 337.43 L78.11 336.29 L78.19 335.17 L78.27 334.02 L78.4 332.91 L78.55 331.76 L78.68 330.65 L78.81 329.5 L78.94 328.38 L79.14 327.24 L79.4 326.12 L79.68 324.97 L80.14 323.86 L80.52 322.71 L80.99 321.59 L81.29 320.45 L81.6 319.33 L81.92 318.18 L82.2 317.07 L82.74 315.92 L83.62 314.8 L84.1 313.66 L84.34 312.54 L84.74 311.39 L85.22 310.28 L86.02 309.13 L86.44 308.02 L86.63 306.87 L86.82 305.75 L86.93 304.61 L87.03 303.49 L87.15 302.34 L87.28 301.23 L87.43 300.08 L87.56 298.96 L87.7 297.82 L87.86 296.7 L88.05 295.55 L88.24 294.44 L88.49 293.29 L88.71 292.17 L89.07 291.03 L89.49 289.91 L89.99 288.76 L90.34 287.65 L90.79 286.5 L91.53 285.39 L92.98 284.27 L94.21 283.12 L95.29 282.01 L96.18 280.86 L97.3 279.74 L98.82 278.6 L100.85 277.48 L101.72 276.33 L102.25 275.22 L103.12 274.07 L103.91 272.95 L104.65 271.81 L105.27 270.69 L106.57 269.54 L107.49 268.43 L110.55 267.28 L111.38 266.16 L113.37 265.02 L115.19 263.9 L116.03 262.76 L118.07 261.64 L120.47 260.49 L123.96 259.38 L127.64 258.23 L130.3 257.11 L135.94 255.97 L141.26 254.85 L144.21 253.7 L144.76 252.59 L145.85 251.44 L147.94 250.32
```

**File**: `assets/star-history.svg` (modified, +11/-11)
```diff
@@ -23,18 +23,18 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="62" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.51 366.85 L66.67 365.71 L72.09 364.59 L72.33 363.44 L72.68 362.33 L73.12 361.18 L73.45 360.06 L73.77 358.92 L74.35 357.8 L74.86 356.65 L75.52 355.54 L75.87 354.39 L76.06 353.28 L76.26 352.13 L76.43 351.01 L76.58 349.87 L76.71 348.75 L76.82 347.6 L76.94 346.49 L77.05 345.34 L77.18 344.22 L77.33 343.08 L77.54 341.96 L77.68 340.81 L77.76 339.7 L77.89 338.55 L77.99 337.43 L78.11 336.29 L78.19 335.17 L78.27 334.02 L78.4 332.91 L78.55 331.76 L78.68 330.65 L78.81 329.5 L78.94 328.38 L79.14 327.24 L79.4 326.12 L79.68 324.97 L80.14 323.86 L80.52 322.71 L80.99 321.59 L81.29 320.45 L81.6 319.33 L81.92 318.18 L82.2 317.07 L82.74 315.92 L83.62 314.8 L84.1 313.66 L84.34 312.54 L84.74 311.39 L85.22 310.28 L86.02 309.13 L86.44 308.02 L86.63 306.87 L86.82 305.75 L86.93 304.61 L87.03 303.49 L87.15 302.34 L87.28 301.23 L87.43 300.08 L87.56 298.96 L87.7 297.82 L87.86 296.7 L88.05 295.55 L88.24 294.44 L88.49 293.29 L88.71 292.17 L89.07 291.03 L89.49 289.91 L89.99 288.76 L90.34 287.65 L90.79 286.5 L91.53 285.39 L92.98 284.27 L94.21 283.12 L95.29 282.01 L96.18 280.86 L97.3 279.74 L98.82 278.6 L100.85 277.48 L101.72 276.33 L102.25 275.22 L103.12 274.07 L103.91 272.95 L104.65 271.81 L105.27 270.69 L106.57 269.54 L107.49 268.43 L110.55 267.28 L111.38 266.16 L113.37 265.02 L115.19 263.9 L116.03 262.76 L118.07 261.64 L120.47 260.49 L123.96 259.38 L127.64 258.23 L130.3 257.11 L135.94 255.97 L141.26 254.85 L144.21 253.7 L144.76 252.59 L145.85 251.44 L147.94 250.32 L150.97 249.18 L153.94 248.06 L154.76 246.91 L155.81 245.8 L156.88 244.65 L158.1 243.54 L159.03 242.39 L159.87 241.27 L162.77 240.13 L167.82 239.01 L171.57 237.86 L176.28 236.75 L180.82 235.6 L183.25 234.48 L190.13 233.34 L194.44 232.22 L201.19 231.07 L203.44 229.96 L209.44 228.81 L217.58 227.69 L227.44 226.55 L237.01 225.43 L243.64 224.28 L249.89 223.17 L260.4 222.02 L267.94 220.91 L277.97 219.76 L286.42 218.64 L295.4 217.5 L301.32 216.38 L305.46 215.23 L315.53 214.12 L322.21 212.97 L329.19 211.85 L339.76 210.71 L347.75 209.59 L352.82 208.44 L354.08 207.33 L357.56 206.18 L360.41 205.06 L363.79 203.92 L370.92 202.8 L376.16 201.69 L383.86 200.54 L392.04 199.42 L398.96 198.28 L402.17 197.16 L409.4 196.01 L414.31 194.9 L421.59 193.75 L427.46 192.63 L434.91 191.49 L439.87 190.37 L442.92 189.22 L445.37 188.11 L446.12 186.96 L447.25 185.84 L449.68 184.7 L454.34 183.58 L459.21 182.43 L465.32 181.32 L471.77 180.17 L480.34 179.05 L488.9 177.91 L496.26 176.79 L497.41 175.65 L501.48 174.53 L507.67 173.38 L513.3 172.27 L518.31 171.12 L521.52 170 L524.57 168.86 L528.42 167.74 L533.54 166.59 L539.28 165.48 L543.84 164.33 L545.26 163.21 L547.85 162.07 L550.47 160.95 L554.67 159.8 L560.42 158.69 L566.17 157.54 L575.35 156.43 L579.74 155.28 L583.93 154.16 L588.44 153.01 L593.95 151.9 L598.9 150.75 L603.43 149.64 L610.19 148.49 L612.82 147.37 L616.08 146.23 L620.32 145.11 L624.58 143.96 L628.24 142.85 L632.67 141.7 L633.85 140.58 L638.53 139.44 L643.99 138.32 L649.79 137.17 L651.87 136.06 L656.19 134.91 L659.76 133.8 L665.1 132.65 L670.99 131.53 L678.65 130.39 L684.11 129.27 L690.29 128.12 L696.7 127.01 L703.2 125.86 L709.58 124.74 L714.75 123.6 L722.22 122.48 L729.17 121.33 L736 120.22 L736 368 L62 368 Z" fill="url(#fill-starhistorysvg)"/>
-  <path d="M62 367.97 L65.51 366.85 L66.67 365.71 L72.09 364.59 L72.33 363.44 L72.68 362.33 L73.12 361.18 L73.45 360.06 L73.77 358.92 L74.35 357.8 L74.86 356.65 L75.52 355.54 L75.87 354.39 L76.06 353.28 L76.26 352.13 L76.43 351.01 L76.58 349.87 L76.71 348.75 L76.82 347.6 L76.94 346.49 L77.05 345.34 L77.18 344.22 L77.33 343.08 L77.54 341.96 L77.68 340.81 L77.76 339.7 L77.89 338.55 L77.99 337.43 L78.11 336.29 L78.19 335.17 L78.27 334.02 L78.4 332.91 L78.55 331.76 L78.68 330.65 L78.81 329.5 L78.94 328.38 L79.14 327.24 L79.4 326.12 L79.68 324.97 L80.14 323.86 L80.52 322.71 L80.99 321.59 L81.29 320.45 L81.6 319.33 L81.92 318.18 L82.2 317.07 L82.74 315.92 L83.62 314.8 L84.1 313.66 L84.34 312.54 L84.74 311.39 L85.22 310.28 L86.02 309.13 L86.44 308.02 L86.63 306.87 L86.82 305.75 L86.93 304.61 L87.03 303.49 L87.15 302.34 L87.28 301.23 L87.43 300.08 L87.56 298.96 L87.7 297.82 L87.86 296.7 L88.05 295.55 L88.24 294.44 L88.49 293.29 L88.71 292.17 L89.07 291.03 L89.49 289.91 L89.99 288.76 L90.34 287.65 L90.79 286.5 L91.53 285.39 L92.98 284.27 L94.21 283.12 L95.29 282.01 L96.18 280.86 L97.3 279.74 L98.82 278.6 L100.85 277.48 L101.72 276.33 L102.25 275.22 L103.12 274.07 L103.91 272.95 L104.65 271.81 L105.27 270.69 L106.57 269.54 L107.49 268.43 L110.55 267.28 L111.38 266.16 L113.37 265.02 L115.19 263.9 L116.03 262.76 L118.07 261.64 L120.47 260.49 L123.96 259.38 L127.64 258.23 L130.3 257.11 L135.94 255.97 L141.26 254.85 L144.21 253.7 L144.76 252.59 L145.85 251.44 L147.94 250.32 L15
```

#### Recent Merged Pull Requests:
- **PR #210** (2026-11-19): Translate the new cleanup keys and announce sidebar section state (@momenbasel)
- **PR #209** (2026-11-19): Land the developer cleanup and sidebar PRs (@momenbasel)
- **PR #208** (2026-11-19): Complete the French translation and add 101 missing keys (@Shirowwww)
- **PR #206** (2026-11-19): l10n: complete Japanese (ja) translations (@sogapiano)
- **PR #205** (closed): Complete Russian localization (@xamelion)
- **PR #204** (closed): Add Korean localization (@noolldeman)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
