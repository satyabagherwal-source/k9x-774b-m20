# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: momenbasel-puremac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel-puremac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T23:55:44.427Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-momenbasel-puremac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel-puremac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T23:55:44.427Z`  
> **Learning ID**: `LEARN-EVO-momenbasel-puremac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from momenbasel-puremac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/momenbasel-puremac-learnings.md`  
> **Source**: github ([https://github.com/momenbasel/PureMac](https://github.com/momenbasel/PureMac))  
> **Source Version**: `cbc62b7b`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T23:54:57.560Z  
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
> **Harvest Timestamp**: 2026-12-04T23:54:57.555Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `momenbasel/PureMac`
- **Description**: Free, open-source macOS cleaner. CleanMyMac alternative with zero telemetry. Native SwiftUI, scheduled auto-cleaning, Xcode/Homebrew/system cache cleanup. MIT licensed.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 8086 stars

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

### Incident Patch 1: `cbc62b7b` (2026-12-04)
**Commit Message**: chore: refresh star history

**File**: `assets/star-history-dark.svg` (modified, +9/-9)
```diff
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="62" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.59 366.82 L66.6 365.68 L71.88 364.56 L72.13 363.41 L72.48 362.27 L72.91 361.12 L73.23 359.97 L73.59 358.86 L74.18 357.71 L74.62 356.56 L75.26 355.41 L75.59 354.27 L75.78 353.12 L75.97 352 L76.15 350.86 L76.32 349.71 L76.42 348.56 L76.53 347.42 L76.66 346.3 L76.76 345.15 L76.9 344.01 L77.04 342.86 L77.25 341.71 L77.37 340.6 L77.48 339.45 L77.59 338.3 L77.7 337.16 L77.79 336.01 L77.87 334.89 L77.97 333.75 L78.09 332.6 L78.25 331.45 L78.37 330.3 L78.49 329.19 L78.65 328.04 L78.84 326.89 L79.14 325.75 L79.48 324.6 L79.93 323.45 L80.29 322.34 L80.72 321.19 L81.02 320.04 L81.37 318.9 L81.63 317.75 L81.92 316.63 L82.77 315.49 L83.4 314.34 L83.74 313.19 L84.04 312.05 L84.52 310.93 L85.06 309.78 L85.79 308.64 L86.02 307.49 L86.22 306.34 L86.35 305.23 L86.45 304.08 L86.54 302.93 L86.71 301.78 L86.85 300.64 L86.98 299.52 L87.08 298.37 L87.23 297.23 L87.42 296.08 L87.61 294.93 L87.83 293.79 L88.07 292.67 L88.33 291.52 L88.75 290.38 L89.26 289.23 L89.64 288.08 L90.03 286.97 L90.56 285.82 L91.78 284.67 L92.98 283.52 L94.35 282.38 L95.19 281.26 L96.26 280.12 L97.84 278.97 L99.22 277.82 L100.84 276.67 L101.29 275.56 L101.95 274.41 L102.94 273.26 L103.59 272.12 L104.3 270.97 L105.41 269.82 L106.33 268.71 L109.17 267.56 L110.28 266.41 L112.19 265.27 L113.99 264.12 L114.84 263 L116.73 261.86 L118.8 260.71 L122.42 259.56 L125.89 258.42 L128.84 257.3 L132.85 256.15 L139.26 255.01 L142.49 253.86 L142.94 252.71 L144.02 251.6 L146.13 250.45 L149.08 249.3 L152.02 248.15 L152.82 247.01 L153.84 245.89 L154.89 244.74 L156.1 243.6 L156.99 242.45 L157.88 241.3 L160.99 240.16 L165.72 239.04 L169.38 237.89 L174.56 236.75 L178.48 235.6 L180.87 234.45 L187.73 233.34 L192.16 232.19 L198.4 231.04 L201.37 229.9 L206.99 228.75 L215.92 227.63 L224.92 226.49 L234.46 225.34 L240.38 224.19 L248.24 223.04 L257 221.93 L266.88 220.78 L275.29 219.63 L284.1 218.49 L292.67 217.34 L296.52 216.22 L302.23 215.08 L311.61 213.93 L317.58 212.78 L327.46 211.64 L335.66 210.49 L344.78 209.37 L347.03 208.23 L348.56 207.08 L352.12 205.93 L354.76 204.79 L359.34 203.67 L365.99 202.52 L371.69 201.38 L380.49 200.23 L388.05 199.08 L392.22 197.97 L397.58 196.82 L404.3 195.67 L410.64 194.52 L415.93 193.38 L422.05 192.26 L430.66 191.11 L433.59 189.97 L436.66 188.82 L437.76 187.67 L438.57 186.53 L439.79 185.41 L443.99 184.26 L448.65 183.12 L454.39 181.97 L460.66 180.82 L468.75 179.71 L476.72 178.56 L486.02 177.41 L487.74 176.27 L490.95 175.12 L495.82 174 L502.43 172.86 L507.77 171.71 L510.64 170.56 L513.96 169.41 L516.75 168.3 L522.06 167.15 L528.13 166 L533.61 164.86 L534.41 163.71 L536.8 162.59 L539.23 161.45 L542.41 160.3 L549.07 159.15 L553.89 158.01 L564.43 156.86 L567.73 155.74 L572.58 154.6 L576.35 153.45 L581.2 152.3 L586.76 151.16 L591.04 150.04 L596.72 148.89 L600.8 147.75 L604.31 146.6 L608.02 145.45 L611.62 144.33 L615.76 143.19 L620.61 142.04 L621.8 140.89 L626.23 139.75 L631.25 138.63 L637.25 137.48 L639.11 136.34 L643.03 135.19 L647.03 134.04 L652 132.93 L658.06 131.78 L664.9 130.63 L671 129.49 L676.96 128.34 L683.4 127.19 L689.4 126.08 L696.01 124.93 L701.07 123.78 L708.63 122.64 L716.15 121.49 L722.87 120.37 L728.57 119.23 L736 118.08 L736 368 L62 368 Z" fill="url(#fill-starhistorydarksvg)"/>
-  <path d="M62 367.97 L65.59 366.82 L66.6 365.68 L71.88 364.56 L72.13 363.41 L72.48 362.27 L72.91 361.12 L73.23 359.97 L73.59 358.86 L74.18 357.71 L74.62 356.56 L75.26 355.41 L75.59 354.27 L75.78 353.12 L75.97 352 L76.15 350.86 L76.32 349.71 L76.42 348.56 L76.53 347.42 L76.66 346.3 L76.76 345.15 L76.9 344.01 L77.04 342.86 L77.25 341.71 L77.37 340.6 L77.48 339.45 L77.59 338.3 L77.7 337.16 L77.79 336.01 L77.87 334.89 L77.97 333.75 L78.09 332.6 L78.25 331.45 L78.37 330.3 L78.49 329.19 L78.65 328.04 L78.84 326.89 L79.14 325.75 L79.48 324.6 L79.93 323.45 L80.29 322.34 L80.72 321.19 L81.02 320.04 L81.37 318.9 L81.63 317.75 L81.92 316.63 L82.77 315.49 L83.4 314.34 L83.74 313.19 L84.04 312.05 L84.52 310.93 L85.06 309.78 L85.79 308.64 L86.02 307.49 L86.22 306.34 L86.35 305.23 L86.45 304.08 L86.54 302.93 L86.71 301.78 L86.85 300.64 L86.98 299.52 L87.08 298.37 L87.23 297.23 L87.42 296.08 L87.61 294.93 L87.83 293.79 L88.07 292.67 L88.33 291.52 L88.75 290.38 L89.26 289.23 L89.64 288.08 L90.03 286.97 L90.56 285.82 L91.78 284.67 L92.98 283.52 L94.35 282.38 L95.19 281.26 L96.26 280.12 L97.84 278.97 L99.22 277.82 L100.84 276.67 L101.29 275.56 L101.95 274.41 L102.94 273.26 L103.59 272.12 L104.3 270.97 L105.41 269.82 L106.33 268.71 L109.17 267.56 L110.28 266.41 L112.19 265.27 L113.99 264.12 L114.84 263 L116.73 261.86 L118.8 260.71 L122.42 259.56 L125.89 258.42 L128.84 257.3 L132.85 256.15 L139.26 255.01 L142.49 253.86 L142.94 252.71 L144.02 251.6 L146.13 250.45 L149.08 249.3 L152.02 248.15 L15
```

**File**: `assets/star-history.svg` (modified, +9/-9)
```diff
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="62" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.59 366.82 L66.6 365.68 L71.88 364.56 L72.13 363.41 L72.48 362.27 L72.91 361.12 L73.23 359.97 L73.59 358.86 L74.18 357.71 L74.62 356.56 L75.26 355.41 L75.59 354.27 L75.78 353.12 L75.97 352 L76.15 350.86 L76.32 349.71 L76.42 348.56 L76.53 347.42 L76.66 346.3 L76.76 345.15 L76.9 344.01 L77.04 342.86 L77.25 341.71 L77.37 340.6 L77.48 339.45 L77.59 338.3 L77.7 337.16 L77.79 336.01 L77.87 334.89 L77.97 333.75 L78.09 332.6 L78.25 331.45 L78.37 330.3 L78.49 329.19 L78.65 328.04 L78.84 326.89 L79.14 325.75 L79.48 324.6 L79.93 323.45 L80.29 322.34 L80.72 321.19 L81.02 320.04 L81.37 318.9 L81.63 317.75 L81.92 316.63 L82.77 315.49 L83.4 314.34 L83.74 313.19 L84.04 312.05 L84.52 310.93 L85.06 309.78 L85.79 308.64 L86.02 307.49 L86.22 306.34 L86.35 305.23 L86.45 304.08 L86.54 302.93 L86.71 301.78 L86.85 300.64 L86.98 299.52 L87.08 298.37 L87.23 297.23 L87.42 296.08 L87.61 294.93 L87.83 293.79 L88.07 292.67 L88.33 291.52 L88.75 290.38 L89.26 289.23 L89.64 288.08 L90.03 286.97 L90.56 285.82 L91.78 284.67 L92.98 283.52 L94.35 282.38 L95.19 281.26 L96.26 280.12 L97.84 278.97 L99.22 277.82 L100.84 276.67 L101.29 275.56 L101.95 274.41 L102.94 273.26 L103.59 272.12 L104.3 270.97 L105.41 269.82 L106.33 268.71 L109.17 267.56 L110.28 266.41 L112.19 265.27 L113.99 264.12 L114.84 263 L116.73 261.86 L118.8 260.71 L122.42 259.56 L125.89 258.42 L128.84 257.3 L132.85 256.15 L139.26 255.01 L142.49 253.86 L142.94 252.71 L144.02 251.6 L146.13 250.45 L149.08 249.3 L152.02 248.15 L152.82 247.01 L153.84 245.89 L154.89 244.74 L156.1 243.6 L156.99 242.45 L157.88 241.3 L160.99 240.16 L165.72 239.04 L169.38 237.89 L174.56 236.75 L178.48 235.6 L180.87 234.45 L187.73 233.34 L192.16 232.19 L198.4 231.04 L201.37 229.9 L206.99 228.75 L215.92 227.63 L224.92 226.49 L234.46 225.34 L240.38 224.19 L248.24 223.04 L257 221.93 L266.88 220.78 L275.29 219.63 L284.1 218.49 L292.67 217.34 L296.52 216.22 L302.23 215.08 L311.61 213.93 L317.58 212.78 L327.46 211.64 L335.66 210.49 L344.78 209.37 L347.03 208.23 L348.56 207.08 L352.12 205.93 L354.76 204.79 L359.34 203.67 L365.99 202.52 L371.69 201.38 L380.49 200.23 L388.05 199.08 L392.22 197.97 L397.58 196.82 L404.3 195.67 L410.64 194.52 L415.93 193.38 L422.05 192.26 L430.66 191.11 L433.59 189.97 L436.66 188.82 L437.76 187.67 L438.57 186.53 L439.79 185.41 L443.99 184.26 L448.65 183.12 L454.39 181.97 L460.66 180.82 L468.75 179.71 L476.72 178.56 L486.02 177.41 L487.74 176.27 L490.95 175.12 L495.82 174 L502.43 172.86 L507.77 171.71 L510.64 170.56 L513.96 169.41 L516.75 168.3 L522.06 167.15 L528.13 166 L533.61 164.86 L534.41 163.71 L536.8 162.59 L539.23 161.45 L542.41 160.3 L549.07 159.15 L553.89 158.01 L564.43 156.86 L567.73 155.74 L572.58 154.6 L576.35 153.45 L581.2 152.3 L586.76 151.16 L591.04 150.04 L596.72 148.89 L600.8 147.75 L604.31 146.6 L608.02 145.45 L611.62 144.33 L615.76 143.19 L620.61 142.04 L621.8 140.89 L626.23 139.75 L631.25 138.63 L637.25 137.48 L639.11 136.34 L643.03 135.19 L647.03 134.04 L652 132.93 L658.06 131.78 L664.9 130.63 L671 129.49 L676.96 128.34 L683.4 127.19 L689.4 126.08 L696.01 124.93 L701.07 123.78 L708.63 122.64 L716.15 121.49 L722.87 120.37 L728.57 119.23 L736 118.08 L736 368 L62 368 Z" fill="url(#fill-starhistorysvg)"/>
-  <path d="M62 367.97 L65.59 366.82 L66.6 365.68 L71.88 364.56 L72.13 363.41 L72.48 362.27 L72.91 361.12 L73.23 359.97 L73.59 358.86 L74.18 357.71 L74.62 356.56 L75.26 355.41 L75.59 354.27 L75.78 353.12 L75.97 352 L76.15 350.86 L76.32 349.71 L76.42 348.56 L76.53 347.42 L76.66 346.3 L76.76 345.15 L76.9 344.01 L77.04 342.86 L77.25 341.71 L77.37 340.6 L77.48 339.45 L77.59 338.3 L77.7 337.16 L77.79 336.01 L77.87 334.89 L77.97 333.75 L78.09 332.6 L78.25 331.45 L78.37 330.3 L78.49 329.19 L78.65 328.04 L78.84 326.89 L79.14 325.75 L79.48 324.6 L79.93 323.45 L80.29 322.34 L80.72 321.19 L81.02 320.04 L81.37 318.9 L81.63 317.75 L81.92 316.63 L82.77 315.49 L83.4 314.34 L83.74 313.19 L84.04 312.05 L84.52 310.93 L85.06 309.78 L85.79 308.64 L86.02 307.49 L86.22 306.34 L86.35 305.23 L86.45 304.08 L86.54 302.93 L86.71 301.78 L86.85 300.64 L86.98 299.52 L87.08 298.37 L87.23 297.23 L87.42 296.08 L87.61 294.93 L87.83 293.79 L88.07 292.67 L88.33 291.52 L88.75 290.38 L89.26 289.23 L89.64 288.08 L90.03 286.97 L90.56 285.82 L91.78 284.67 L92.98 283.52 L94.35 282.38 L95.19 281.26 L96.26 280.12 L97.84 278.97 L99.22 277.82 L100.84 276.67 L101.29 275.56 L101.95 274.41 L102.94 273.26 L103.59 272.12 L104.3 270.97 L105.41 269.82 L106.33 268.71 L109.17 267.56 L110.28 266.41 L112.19 265.27 L113.99 264.12 L114.84 263 L116.73 261.86 L118.8 260.71 L122.42 259.56 L125.89 258.42 L128.84 257.3 L132.85 256.15 L139.26 255.01 L142.49 253.86 L142.94 252.71 L144.02 251.6 L146.13 250.45 L149.08 249.3 L152.02 248.15 L152.82
```

---

### Incident Patch 2: `d0647800` (2026-12-03)
**Commit Message**: chore: refresh star history

**File**: `assets/star-history-dark.svg` (modified, +10/-10)
```diff
@@ -10,7 +10,7 @@
   <rect x="0.5" y="0.5" width="759" height="419" rx="8" fill="#0d1117" stroke="#30363d" stroke-width="1"/>
 
   <text x="24" y="32" fill="#e6edf3" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="15" font-weight="600">momenbasel/PureMac</text>
-  <text x="736" y="32" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.0k stars</text>
+  <text x="736" y="32" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.1k stars</text>
 
   <line x1="62" y1="368" x2="736" y2="368" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="372" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">0</text>
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="62" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.6 366.82 L66.6 365.71 L71.92 364.56 L72.18 363.41 L72.52 362.27 L72.94 361.15 L73.27 360 L73.63 358.86 L74.23 357.71 L74.66 356.59 L75.32 355.45 L75.65 354.3 L75.84 353.15 L76.03 352.04 L76.21 350.89 L76.38 349.74 L76.48 348.59 L76.58 347.48 L76.71 346.33 L76.82 345.18 L76.96 344.04 L77.1 342.92 L77.32 341.77 L77.43 340.63 L77.53 339.51 L77.65 338.36 L77.76 337.22 L77.85 336.07 L77.93 334.95 L78.03 333.81 L78.15 332.66 L78.31 331.51 L78.43 330.4 L78.55 329.25 L78.72 328.1 L78.9 326.96 L79.2 325.84 L79.52 324.69 L79.97 323.55 L80.36 322.4 L80.76 321.28 L81.08 320.14 L81.37 318.99 L81.69 317.84 L81.99 316.73 L82.8 315.58 L83.46 314.43 L83.8 313.29 L84.1 312.17 L84.57 311.02 L85.07 309.88 L85.83 308.76 L86.12 307.61 L86.31 306.46 L86.45 305.32 L86.54 304.2 L86.63 303.06 L86.8 301.91 L86.94 300.76 L87.07 299.65 L87.17 298.5 L87.32 297.35 L87.51 296.2 L87.66 295.09 L87.89 293.94 L88.17 292.79 L88.39 291.65 L88.8 290.53 L89.3 289.38 L89.71 288.24 L90.13 287.09 L90.63 285.97 L91.82 284.83 L92.99 283.68 L94.32 282.56 L95.14 281.42 L96.18 280.27 L97.81 279.12 L99.12 278.01 L100.94 276.86 L101.42 275.71 L101.95 274.57 L102.97 273.45 L103.62 272.3 L104.36 271.16 L105.25 270.01 L106.41 268.89 L108.69 267.75 L110.16 266.6 L112.21 265.45 L113.84 264.34 L114.96 263.19 L116.24 262.04 L118.24 260.9 L121.62 259.78 L125.32 258.63 L128.61 257.49 L132.25 256.37 L138.67 255.22 L142.44 254.08 L143.21 252.93 L144.13 251.81 L146.28 250.67 L148.9 249.52 L152.24 248.37 L153 247.26 L154.03 246.11 L155.08 244.96 L156.32 243.81 L157.28 242.7 L158.11 241.55 L160.34 240.4 L165.37 239.26 L169 238.14 L172.9 236.99 L178.13 235.85 L180.95 234.7 L186.91 233.58 L191.79 232.44 L198.56 231.29 L200.85 230.14 L205.95 229.03 L214.4 227.88 L223.14 226.73 L232.99 225.62 L240.44 224.47 L246.53 223.32 L256.99 222.18 L263.97 221.06 L273.99 219.91 L282.58 218.77 L291.41 217.62 L297.29 216.5 L301.34 215.36 L311.27 214.21 L317.83 213.06 L324.7 211.95 L335.09 210.8 L343.16 209.65 L347.94 208.51 L349.24 207.39 L352.63 206.24 L355.53 205.1 L359.29 203.95 L366.46 202.83 L370.94 201.69 L379.11 200.54 L387.03 199.42 L393.34 198.28 L396.81 197.13 L404.02 195.98 L409.07 194.87 L416.11 193.72 L422.25 192.57 L430.56 191.42 L434.16 190.31 L437.09 189.16 L439.07 188.01 L439.81 186.87 L441 185.75 L444.59 184.6 L448.66 183.46 L453.42 182.31 L460.53 181.19 L467.12 180.05 L475.24 178.9 L485.48 177.75 L489.25 176.64 L490.54 175.49 L495.52 174.34 L502.97 173.23 L507.14 172.08 L511.73 170.93 L514.88 169.79 L517.75 168.67 L522.47 167.52 L527.64 166.38 L534.82 165.23 L536 164.11 L537.54 162.97 L540.67 161.82 L543.2 160.67 L549.02 159.56 L554.54 158.41 L560.76 157.26 L568.38 156.12 L572.66 155 L577.2 153.85 L582.45 152.7 L588.01 151.56 L591.91 150.44 L596.47 149.29 L602.26 148.15 L605.12 147 L609.04 145.89 L612.49 144.74 L617.18 143.59 L621.49 142.48 L623.45 141.33 L626.24 140.18 L631.59 139.03 L637.09 137.92 L640.67 136.77 L643.71 135.62 L648.11 134.48 L652.77 133.36 L657.7 132.21 L664.29 131.07 L671.7 129.92 L677.28 128.8 L682.6 127.66 L690.39 126.51 L695.98 125.36 L701.74 124.25 L708.52 123.1 L715.99 121.95 L722.32 120.81 L728.94 119.69 L736 118.54 L736 368 L62 368 Z" fill="url(#fill-starhistorydarksvg)"/>
-  <path d="M62 367.97 L65.6 366.82 L66.6 365.71 L71.92 364.56 L72.18 363.41 L72.52 362.27 L72.94 361.15 L73.27 360 L73.63 358.86 L74.23 357.71 L74.66 356.59 L75.32 355.45 L75.65 354.3 L75.84 353.15 L76.03 352.04 L76.21 350.89 L76.38 349.74 L76.48 348.59 L76.58 347.48 L76.71 346.33 L76.82 345.18 L76.96 344.04 L77.1 342.92 L77.32 341.77 L77.43 340.63 L77.53 339.51 L77.65 338.36 L77.76 337.22 L77.85 336.07 L77.93 334.95 L78.03 333.81 L78.15 332.66 L78.31 331.51 L78.43 330.4 L78.55 329.25 L78.72 328.1 L78.9 326.96 L79.2 325.84 L79.52 324.69 L79.97 323.55 L80.36 322.4 L80.76
```

**File**: `assets/star-history.svg` (modified, +10/-10)
```diff
@@ -10,7 +10,7 @@
   <rect x="0.5" y="0.5" width="759" height="419" rx="8" fill="#ffffff" stroke="#d1d9e0" stroke-width="1"/>
 
   <text x="24" y="32" fill="#1f2328" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="15" font-weight="600">momenbasel/PureMac</text>
-  <text x="736" y="32" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.0k stars</text>
+  <text x="736" y="32" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.1k stars</text>
 
   <line x1="62" y1="368" x2="736" y2="368" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="372" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">0</text>
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="62" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.6 366.82 L66.6 365.71 L71.92 364.56 L72.18 363.41 L72.52 362.27 L72.94 361.15 L73.27 360 L73.63 358.86 L74.23 357.71 L74.66 356.59 L75.32 355.45 L75.65 354.3 L75.84 353.15 L76.03 352.04 L76.21 350.89 L76.38 349.74 L76.48 348.59 L76.58 347.48 L76.71 346.33 L76.82 345.18 L76.96 344.04 L77.1 342.92 L77.32 341.77 L77.43 340.63 L77.53 339.51 L77.65 338.36 L77.76 337.22 L77.85 336.07 L77.93 334.95 L78.03 333.81 L78.15 332.66 L78.31 331.51 L78.43 330.4 L78.55 329.25 L78.72 328.1 L78.9 326.96 L79.2 325.84 L79.52 324.69 L79.97 323.55 L80.36 322.4 L80.76 321.28 L81.08 320.14 L81.37 318.99 L81.69 317.84 L81.99 316.73 L82.8 315.58 L83.46 314.43 L83.8 313.29 L84.1 312.17 L84.57 311.02 L85.07 309.88 L85.83 308.76 L86.12 307.61 L86.31 306.46 L86.45 305.32 L86.54 304.2 L86.63 303.06 L86.8 301.91 L86.94 300.76 L87.07 299.65 L87.17 298.5 L87.32 297.35 L87.51 296.2 L87.66 295.09 L87.89 293.94 L88.17 292.79 L88.39 291.65 L88.8 290.53 L89.3 289.38 L89.71 288.24 L90.13 287.09 L90.63 285.97 L91.82 284.83 L92.99 283.68 L94.32 282.56 L95.14 281.42 L96.18 280.27 L97.81 279.12 L99.12 278.01 L100.94 276.86 L101.42 275.71 L101.95 274.57 L102.97 273.45 L103.62 272.3 L104.36 271.16 L105.25 270.01 L106.41 268.89 L108.69 267.75 L110.16 266.6 L112.21 265.45 L113.84 264.34 L114.96 263.19 L116.24 262.04 L118.24 260.9 L121.62 259.78 L125.32 258.63 L128.61 257.49 L132.25 256.37 L138.67 255.22 L142.44 254.08 L143.21 252.93 L144.13 251.81 L146.28 250.67 L148.9 249.52 L152.24 248.37 L153 247.26 L154.03 246.11 L155.08 244.96 L156.32 243.81 L157.28 242.7 L158.11 241.55 L160.34 240.4 L165.37 239.26 L169 238.14 L172.9 236.99 L178.13 235.85 L180.95 234.7 L186.91 233.58 L191.79 232.44 L198.56 231.29 L200.85 230.14 L205.95 229.03 L214.4 227.88 L223.14 226.73 L232.99 225.62 L240.44 224.47 L246.53 223.32 L256.99 222.18 L263.97 221.06 L273.99 219.91 L282.58 218.77 L291.41 217.62 L297.29 216.5 L301.34 215.36 L311.27 214.21 L317.83 213.06 L324.7 211.95 L335.09 210.8 L343.16 209.65 L347.94 208.51 L349.24 207.39 L352.63 206.24 L355.53 205.1 L359.29 203.95 L366.46 202.83 L370.94 201.69 L379.11 200.54 L387.03 199.42 L393.34 198.28 L396.81 197.13 L404.02 195.98 L409.07 194.87 L416.11 193.72 L422.25 192.57 L430.56 191.42 L434.16 190.31 L437.09 189.16 L439.07 188.01 L439.81 186.87 L441 185.75 L444.59 184.6 L448.66 183.46 L453.42 182.31 L460.53 181.19 L467.12 180.05 L475.24 178.9 L485.48 177.75 L489.25 176.64 L490.54 175.49 L495.52 174.34 L502.97 173.23 L507.14 172.08 L511.73 170.93 L514.88 169.79 L517.75 168.67 L522.47 167.52 L527.64 166.38 L534.82 165.23 L536 164.11 L537.54 162.97 L540.67 161.82 L543.2 160.67 L549.02 159.56 L554.54 158.41 L560.76 157.26 L568.38 156.12 L572.66 155 L577.2 153.85 L582.45 152.7 L588.01 151.56 L591.91 150.44 L596.47 149.29 L602.26 148.15 L605.12 147 L609.04 145.89 L612.49 144.74 L617.18 143.59 L621.49 142.48 L623.45 141.33 L626.24 140.18 L631.59 139.03 L637.09 137.92 L640.67 136.77 L643.71 135.62 L648.11 134.48 L652.77 133.36 L657.7 132.21 L664.29 131.07 L671.7 129.92 L677.28 128.8 L682.6 127.66 L690.39 126.51 L695.98 125.36 L701.74 124.25 L708.52 123.1 L715.99 121.95 L722.32 120.81 L728.94 119.69 L736 118.54 L736 368 L62 368 Z" fill="url(#fill-starhistorysvg)"/>
-  <path d="M62 367.97 L65.6 366.82 L66.6 365.71 L71.92 364.56 L72.18 363.41 L72.52 362.27 L72.94 361.15 L73.27 360 L73.63 358.86 L74.23 357.71 L74.66 356.59 L75.32 355.45 L75.65 354.3 L75.84 353.15 L76.03 352.04 L76.21 350.89 L76.38 349.74 L76.48 348.59 L76.58 347.48 L76.71 346.33 L76.82 345.18 L76.96 344.04 L77.1 342.92 L77.32 341.77 L77.43 340.63 L77.53 339.51 L77.65 338.36 L77.76 337.22 L77.85 336.07 L77.93 334.95 L78.03 333.81 L78.15 332.66 L78.31 331.51 L78.43 330.4 L78.55 329.25 L78.72 328.1 L78.9 326.96 L79.2 325.84 L79.52 324.69 L79.97 323.55 L80.36 322.4 L80.76 321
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
