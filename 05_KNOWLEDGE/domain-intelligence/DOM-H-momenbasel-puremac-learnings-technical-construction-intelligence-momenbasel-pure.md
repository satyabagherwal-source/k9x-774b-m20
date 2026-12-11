# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: momenbasel-puremac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel-puremac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T03:13:07.212Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-momenbasel-puremac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel-puremac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T03:13:07.212Z`  
> **Learning ID**: `LEARN-EVO-momenbasel-puremac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from momenbasel-puremac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/momenbasel-puremac-learnings.md`  
> **Source**: github ([https://github.com/momenbasel/PureMac](https://github.com/momenbasel/PureMac))  
> **Source Version**: `31e08afd`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T03:12:13.273Z  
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
> **Harvest Timestamp**: 2026-12-11T03:12:13.268Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `momenbasel/PureMac`
- **Description**: Free, open-source macOS cleaner. CleanMyMac alternative with zero telemetry. Native SwiftUI, scheduled auto-cleaning, Xcode/Homebrew/system cache cleanup. MIT licensed.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 8437 stars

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

### Incident Patch 1: `31e08afd` (2026-12-10)
**Commit Message**: chore: refresh star history

**File**: `assets/star-history-dark.svg` (modified, +9/-9)
```diff
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="62" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.6 366.79 L66.68 365.58 L71.66 364.4 L71.94 363.23 L72.32 362.05 L72.72 360.84 L73.03 359.66 L73.48 358.48 L74.16 357.27 L74.54 356.1 L75.18 354.92 L75.35 353.71 L75.54 352.53 L75.73 351.35 L75.88 350.18 L76.03 348.97 L76.14 347.79 L76.24 346.61 L76.37 345.4 L76.51 344.22 L76.66 343.05 L76.88 341.84 L76.99 340.66 L77.1 339.48 L77.21 338.3 L77.33 337.09 L77.42 335.92 L77.5 334.74 L77.61 333.53 L77.73 332.35 L77.88 331.17 L78 329.99 L78.16 328.79 L78.32 327.61 L78.59 326.43 L78.87 325.22 L79.3 324.04 L79.69 322.86 L80.15 321.65 L80.45 320.48 L80.75 319.3 L81.07 318.12 L81.39 316.91 L82.13 315.73 L82.85 314.56 L83.18 313.35 L83.5 312.17 L83.98 310.99 L84.62 309.78 L85.24 308.6 L85.47 307.43 L85.65 306.25 L85.79 305.04 L85.89 303.86 L86 302.68 L86.15 301.47 L86.29 300.3 L86.43 299.12 L86.57 297.91 L86.74 296.73 L86.9 295.55 L87.1 294.38 L87.37 293.17 L87.59 291.99 L88.01 290.81 L88.51 289.6 L88.91 288.42 L89.33 287.25 L89.82 286.07 L91.05 284.86 L92.23 283.68 L93.59 282.5 L94.49 281.29 L95.55 280.12 L97.1 278.94 L99.1 277.73 L99.94 276.55 L100.46 275.37 L101.36 274.19 L102.14 272.99 L103 271.81 L103.52 270.63 L104.72 269.42 L106.41 268.24 L108.62 267.06 L110.21 265.86 L111.81 264.68 L113.3 263.5 L114.31 262.32 L116.6 261.11 L119.92 259.93 L123.57 258.76 L127.07 257.55 L130.79 256.37 L137.28 255.19 L140.52 254.01 L141.05 252.8 L142.6 251.63 L144.28 250.45 L147.32 249.24 L150.01 248.06 L150.93 246.88 L152.01 245.67 L153.27 244.5 L154.2 243.32 L155.03 242.14 L156.19 240.93 L161.2 239.75 L164.98 238.58 L169.37 237.37 L174.61 236.19 L177.17 235.01 L183.35 233.8 L188.09 232.62 L194.68 231.45 L197.09 230.27 L202.85 229.06 L212.13 227.88 L220.94 226.7 L230.4 225.49 L236.4 224.32 L245.78 223.14 L253.51 221.93 L263.44 220.75 L271.53 219.57 L280.26 218.39 L290.02 217.19 L291.52 216.01 L301.17 214.83 L308.47 213.62 L314.69 212.44 L325.83 211.26 L333.93 210.09 L339.74 208.88 L340.94 207.7 L344.31 206.52 L347.18 205.31 L351.08 204.13 L358.13 202.96 L363.92 201.75 L371.64 200.57 L379.7 199.39 L384.17 198.21 L389.41 197 L396.17 195.83 L402.44 194.65 L408.39 193.44 L415.04 192.26 L422.42 191.08 L425.1 189.87 L427.99 188.7 L428.82 187.52 L429.9 186.34 L432.13 185.13 L436.75 183.95 L441.61 182.77 L448.06 181.57 L454.92 180.39 L463.32 179.21 L473.43 178.03 L477.18 176.82 L479.34 175.65 L483.65 174.47 L491.42 173.26 L496.5 172.08 L499.45 170.9 L502.95 169.69 L505.77 168.52 L511.34 167.34 L517.13 166.16 L522.18 164.95 L523.48 163.77 L525.88 162.59 L528.63 161.39 L532.79 160.21 L538.25 159.03 L544.89 157.82 L552.74 156.64 L557.6 155.46 L562.23 154.29 L567.39 153.08 L572.95 151.9 L576.96 150.72 L581.91 149.51 L587.21 148.33 L590.4 147.16 L593.87 145.95 L598.12 144.77 L602.13 143.59 L606.85 142.41 L608.15 141.2 L612.59 140.03 L617.79 138.85 L623.46 137.64 L625.69 136.46 L629.66 135.28 L633.65 134.11 L639.29 132.9 L645.87 131.72 L653.64 130.54 L659.34 129.33 L664.47 128.15 L670.96 126.98 L677.6 125.77 L683.53 124.59 L690.27 123.41 L697.43 122.23 L704.15 121.02 L710.5 119.85 L717.96 118.67 L724.77 117.46 L729.18 116.28 L730.18 115.1 L730.4 113.89 L730.83 112.72 L731.52 111.54 L732.99 110.36 L734.21 109.15 L736 107.97 L736 368 L62 368 Z" fill="url(#fill-starhistorydarksvg)"/>
-  <path d="M62 367.97 L65.6 366.79 L66.68 365.58 L71.66 364.4 L71.94 363.23 L72.32 362.05 L72.72 360.84 L73.03 359.66 L73.48 358.48 L74.16 357.27 L74.54 356.1 L75.18 354.92 L75.35 353.71 L75.54 352.53 L75.73 351.35 L75.88 350.18 L76.03 348.97 L76.14 347.79 L76.24 346.61 L76.37 345.4 L76.51 344.22 L76.66 343.05 L76.88 341.84 L76.99 340.66 L77.1 339.48 L77.21 338.3 L77.33 337.09 L77.42 335.92 L77.5 334.74 L77.61 333.53 L77.73 332.35 L77.88 331.17 L78 329.99 L78.16 328.79 L78.32 327.61 L78.59 326.43 L78.87 325.22 L79.3 324.04 L79.69 322.86 L80.15 321.65 L80.45 320.48 L80.75 319.3 L81.07 318.12 L81.39 316.91 L82.13 315.73 L82.85 314.56 L83.18 313.35 L83.5 312.17 L83.98 310.99 L84.62 309.78 L85.24 308.6 L85.47 307.43 L85.65 306.25 L85.79 305.04 L85.89 303.86 L86 302.68 L86.15 301.47 L86.29 300.3 L86.43 299.12 L86.57 297.91 L86.74 296.73 L86.9 295.55 L87.1 294.38 L87.37 293.17 L87.59 291.99 L88.01 290.81 L88.51 289.6 L88.91 288.42 L89.33 287.25 L89.82 286.07 L91.05 284.86 L92.23 283.68 L93.59 282.5 L94.49 281.29 L95.55 280.12 L97.1 278.94 L99.1 277.73 L99.94 276.55 L100.46 275.37 L101.36 274.19 L102.14 272.99 L103 271.81 L103.52 270.63 L104.72 269.42 L106.41 268.24 L108.62 267.06 L110.21 265.86 L111.81 264.68 L113.3 263.5 L114.31 262.32 L116.6 261.11 L119.92 259.93 L123.57 258.76 L127.07 257.55 L130.79 256.37 L137.28 255.19 L140.52 254.01 L141.05 252.8 L142.6 251.63 L144.28 250.45 L147.32 249.24 L150.01 248.06 L150.93 246.88 L152.01 245.67 L153.27 244.5 L154.2 243.32 L155.03 242.
```

**File**: `assets/star-history.svg` (modified, +9/-9)
```diff
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="62" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.6 366.79 L66.68 365.58 L71.66 364.4 L71.94 363.23 L72.32 362.05 L72.72 360.84 L73.03 359.66 L73.48 358.48 L74.16 357.27 L74.54 356.1 L75.18 354.92 L75.35 353.71 L75.54 352.53 L75.73 351.35 L75.88 350.18 L76.03 348.97 L76.14 347.79 L76.24 346.61 L76.37 345.4 L76.51 344.22 L76.66 343.05 L76.88 341.84 L76.99 340.66 L77.1 339.48 L77.21 338.3 L77.33 337.09 L77.42 335.92 L77.5 334.74 L77.61 333.53 L77.73 332.35 L77.88 331.17 L78 329.99 L78.16 328.79 L78.32 327.61 L78.59 326.43 L78.87 325.22 L79.3 324.04 L79.69 322.86 L80.15 321.65 L80.45 320.48 L80.75 319.3 L81.07 318.12 L81.39 316.91 L82.13 315.73 L82.85 314.56 L83.18 313.35 L83.5 312.17 L83.98 310.99 L84.62 309.78 L85.24 308.6 L85.47 307.43 L85.65 306.25 L85.79 305.04 L85.89 303.86 L86 302.68 L86.15 301.47 L86.29 300.3 L86.43 299.12 L86.57 297.91 L86.74 296.73 L86.9 295.55 L87.1 294.38 L87.37 293.17 L87.59 291.99 L88.01 290.81 L88.51 289.6 L88.91 288.42 L89.33 287.25 L89.82 286.07 L91.05 284.86 L92.23 283.68 L93.59 282.5 L94.49 281.29 L95.55 280.12 L97.1 278.94 L99.1 277.73 L99.94 276.55 L100.46 275.37 L101.36 274.19 L102.14 272.99 L103 271.81 L103.52 270.63 L104.72 269.42 L106.41 268.24 L108.62 267.06 L110.21 265.86 L111.81 264.68 L113.3 263.5 L114.31 262.32 L116.6 261.11 L119.92 259.93 L123.57 258.76 L127.07 257.55 L130.79 256.37 L137.28 255.19 L140.52 254.01 L141.05 252.8 L142.6 251.63 L144.28 250.45 L147.32 249.24 L150.01 248.06 L150.93 246.88 L152.01 245.67 L153.27 244.5 L154.2 243.32 L155.03 242.14 L156.19 240.93 L161.2 239.75 L164.98 238.58 L169.37 237.37 L174.61 236.19 L177.17 235.01 L183.35 233.8 L188.09 232.62 L194.68 231.45 L197.09 230.27 L202.85 229.06 L212.13 227.88 L220.94 226.7 L230.4 225.49 L236.4 224.32 L245.78 223.14 L253.51 221.93 L263.44 220.75 L271.53 219.57 L280.26 218.39 L290.02 217.19 L291.52 216.01 L301.17 214.83 L308.47 213.62 L314.69 212.44 L325.83 211.26 L333.93 210.09 L339.74 208.88 L340.94 207.7 L344.31 206.52 L347.18 205.31 L351.08 204.13 L358.13 202.96 L363.92 201.75 L371.64 200.57 L379.7 199.39 L384.17 198.21 L389.41 197 L396.17 195.83 L402.44 194.65 L408.39 193.44 L415.04 192.26 L422.42 191.08 L425.1 189.87 L427.99 188.7 L428.82 187.52 L429.9 186.34 L432.13 185.13 L436.75 183.95 L441.61 182.77 L448.06 181.57 L454.92 180.39 L463.32 179.21 L473.43 178.03 L477.18 176.82 L479.34 175.65 L483.65 174.47 L491.42 173.26 L496.5 172.08 L499.45 170.9 L502.95 169.69 L505.77 168.52 L511.34 167.34 L517.13 166.16 L522.18 164.95 L523.48 163.77 L525.88 162.59 L528.63 161.39 L532.79 160.21 L538.25 159.03 L544.89 157.82 L552.74 156.64 L557.6 155.46 L562.23 154.29 L567.39 153.08 L572.95 151.9 L576.96 150.72 L581.91 149.51 L587.21 148.33 L590.4 147.16 L593.87 145.95 L598.12 144.77 L602.13 143.59 L606.85 142.41 L608.15 141.2 L612.59 140.03 L617.79 138.85 L623.46 137.64 L625.69 136.46 L629.66 135.28 L633.65 134.11 L639.29 132.9 L645.87 131.72 L653.64 130.54 L659.34 129.33 L664.47 128.15 L670.96 126.98 L677.6 125.77 L683.53 124.59 L690.27 123.41 L697.43 122.23 L704.15 121.02 L710.5 119.85 L717.96 118.67 L724.77 117.46 L729.18 116.28 L730.18 115.1 L730.4 113.89 L730.83 112.72 L731.52 111.54 L732.99 110.36 L734.21 109.15 L736 107.97 L736 368 L62 368 Z" fill="url(#fill-starhistorysvg)"/>
-  <path d="M62 367.97 L65.6 366.79 L66.68 365.58 L71.66 364.4 L71.94 363.23 L72.32 362.05 L72.72 360.84 L73.03 359.66 L73.48 358.48 L74.16 357.27 L74.54 356.1 L75.18 354.92 L75.35 353.71 L75.54 352.53 L75.73 351.35 L75.88 350.18 L76.03 348.97 L76.14 347.79 L76.24 346.61 L76.37 345.4 L76.51 344.22 L76.66 343.05 L76.88 341.84 L76.99 340.66 L77.1 339.48 L77.21 338.3 L77.33 337.09 L77.42 335.92 L77.5 334.74 L77.61 333.53 L77.73 332.35 L77.88 331.17 L78 329.99 L78.16 328.79 L78.32 327.61 L78.59 326.43 L78.87 325.22 L79.3 324.04 L79.69 322.86 L80.15 321.65 L80.45 320.48 L80.75 319.3 L81.07 318.12 L81.39 316.91 L82.13 315.73 L82.85 314.56 L83.18 313.35 L83.5 312.17 L83.98 310.99 L84.62 309.78 L85.24 308.6 L85.47 307.43 L85.65 306.25 L85.79 305.04 L85.89 303.86 L86 302.68 L86.15 301.47 L86.29 300.3 L86.43 299.12 L86.57 297.91 L86.74 296.73 L86.9 295.55 L87.1 294.38 L87.37 293.17 L87.59 291.99 L88.01 290.81 L88.51 289.6 L88.91 288.42 L89.33 287.25 L89.82 286.07 L91.05 284.86 L92.23 283.68 L93.59 282.5 L94.49 281.29 L95.55 280.12 L97.1 278.94 L99.1 277.73 L99.94 276.55 L100.46 275.37 L101.36 274.19 L102.14 272.99 L103 271.81 L103.52 270.63 L104.72 269.42 L106.41 268.24 L108.62 267.06 L110.21 265.86 L111.81 264.68 L113.3 263.5 L114.31 262.32 L116.6 261.11 L119.92 259.93 L123.57 258.76 L127.07 257.55 L130.79 256.37 L137.28 255.19 L140.52 254.01 L141.05 252.8 L142.6 251.63 L144.28 250.45 L147.32 249.24 L150.01 248.06 L150.93 246.88 L152.01 245.67 L153.27 244.5 L154.2 243.32 L155.03 242.14 L
```

---

### Incident Patch 2: `8a1abf1d` (2026-12-09)
**Commit Message**: chore: refresh star history

**File**: `assets/star-history-dark.svg` (modified, +10/-10)
```diff
@@ -10,7 +10,7 @@
   <rect x="0.5" y="0.5" width="759" height="419" rx="8" fill="#0d1117" stroke="#30363d" stroke-width="1"/>
 
   <text x="24" y="32" fill="#e6edf3" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="15" font-weight="600">momenbasel/PureMac</text>
-  <text x="736" y="32" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.3k stars</text>
+  <text x="736" y="32" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.4k stars</text>
 
   <line x1="62" y1="368" x2="736" y2="368" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="372" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">0</text>
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="62" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.61 366.79 L66.62 365.61 L71.7 364.44 L71.97 363.26 L72.36 362.08 L72.74 360.9 L73.06 359.72 L73.48 358.55 L74.16 357.37 L74.57 356.19 L75.21 355.01 L75.37 353.83 L75.58 352.66 L75.77 351.48 L75.92 350.3 L76.09 349.12 L76.18 347.94 L76.28 346.77 L76.43 345.56 L76.54 344.38 L76.7 343.2 L76.9 342.02 L77.04 340.84 L77.14 339.67 L77.26 338.49 L77.37 337.31 L77.46 336.13 L77.55 334.95 L77.65 333.78 L77.76 332.6 L77.92 331.42 L78.04 330.24 L78.17 329.06 L78.34 327.89 L78.57 326.71 L78.86 325.53 L79.23 324.35 L79.68 323.17 L80.06 322 L80.46 320.82 L80.76 319.64 L81.09 318.46 L81.34 317.28 L81.89 316.11 L82.77 314.93 L83.2 313.75 L83.44 312.57 L83.9 311.39 L84.39 310.22 L85.18 309.04 L85.5 307.86 L85.71 306.68 L85.84 305.5 L85.94 304.33 L86.03 303.12 L86.2 301.94 L86.34 300.76 L86.47 299.58 L86.57 298.4 L86.76 297.23 L86.92 296.05 L87.13 294.87 L87.36 293.69 L87.59 292.52 L87.9 291.34 L88.36 290.16 L88.83 288.98 L89.18 287.8 L89.62 286.63 L90.49 285.45 L91.82 284.27 L93.25 283.09 L94.23 281.91 L95.09 280.74 L96.68 279.56 L98.01 278.38 L99.89 277.2 L100.31 276.02 L100.85 274.85 L101.9 273.67 L102.54 272.49 L103.3 271.31 L104.18 270.13 L105.36 268.96 L107.91 267.78 L109.17 266.6 L111.16 265.42 L112.93 264.24 L113.78 263.07 L115.77 261.89 L118.07 260.71 L121.51 259.5 L125.33 258.32 L128.26 257.14 L133.61 255.97 L138.7 254.79 L140.9 253.61 L141.57 252.43 L143.75 251.25 L146.11 250.08 L149.19 248.9 L150.46 247.72 L151.56 246.54 L152.6 245.36 L153.88 244.19 L154.86 243.01 L155.68 241.83 L157.64 240.65 L162.28 239.47 L166.36 238.3 L170.27 237.12 L175.57 235.94 L178.28 234.76 L184.87 233.58 L189.3 232.41 L195.6 231.23 L198.51 230.05 L204.15 228.87 L213.18 227.69 L222.41 226.52 L232.12 225.34 L238.16 224.16 L247.11 222.98 L255.87 221.8 L265.2 220.63 L272.96 219.45 L282.46 218.27 L291.02 217.06 L292.83 215.88 L302.71 214.71 L309.5 213.53 L315.73 212.35 L327.05 211.17 L335.1 209.99 L340.84 208.82 L342.05 207.64 L345.43 206.46 L348.3 205.28 L352 204.1 L359.23 202.93 L364.24 201.75 L372.12 200.57 L380.47 199.39 L385.3 198.21 L390.41 197.04 L397.28 195.86 L403.52 194.68 L409.08 193.5 L415.7 192.32 L423.82 191.15 L426.3 189.97 L429.37 188.79 L430.21 187.61 L431.27 186.43 L432.53 185.26 L437.74 184.08 L442.42 182.9 L448.49 181.72 L454.71 180.54 L463.27 179.36 L472.09 178.19 L478.51 177.01 L479.83 175.83 L484.23 174.65 L492.11 173.44 L496.18 172.27 L500.8 171.09 L503.93 169.91 L507.1 168.73 L512.14 167.55 L518.03 166.38 L523.84 165.2 L524.62 164.02 L527.05 162.84 L529.44 161.66 L532.58 160.49 L539.23 159.31 L544.2 158.13 L554.2 156.95 L557.78 155.77 L562.47 154.6 L566.79 153.42 L572.4 152.24 L577.4 151.06 L581.57 149.88 L588.14 148.71 L590.54 147.53 L594.44 146.35 L598.39 145.17 L603 143.99 L606.81 142.82 L609.51 141.64 L612.29 140.46 L617.56 139.28 L623.18 138.1 L626.51 136.93 L629.55 135.75 L634.14 134.57 L639.19 133.39 L644.85 132.21 L651.36 131.01 L657.91 129.83 L664.19 128.65 L670.4 127.47 L676.53 126.29 L683.32 125.12 L688.57 123.94 L695.86 122.76 L703.36 121.58 L710.05 120.4 L717.59 119.23 L722.98 118.05 L731.41 116.87 L732.51 115.69 L732.94 114.51 L733.23 113.34 L733.66 112.16 L734.64 110.98 L736 109.8 L736 368 L62 368 Z" fill="url(#fill-starhistorydarksvg)"/>
-  <path d="M62 367.97 L65.61 366.79 L66.62 365.61 L71.7 364.44 L71.97 363.26 L72.36 362.08 L72.74 360.9 L73.06 359.72 L73.48 358.55 L74.16 357.37 L74.57 356.19 L75.21 355.01 L75.37 353.83 L75.58 352.66 L75.77 351.48 L75.92 350.3 L76.09 349.12 L76.18 347.94 L76.28 346.77 L76.43 345.56 L76.54 344.38 L76.7 343.2 L76.9 342.02 L77.04 340.84 L77.14 339.67 L77.26 338.49 L77.37 337.31 L77.46 336.13 L77.55 334.95 L77.65 333.78 L77.76 332.6 L77.92 331.42 L78.04 330.24 L78.17 329.06 L78.34 327.89 L78.57 326.71 L78.86 325.53 L79.23 324.35 L79.68 323.17 L80.06 322 L80.46 320.82
```

**File**: `assets/star-history.svg` (modified, +10/-10)
```diff
@@ -10,7 +10,7 @@
   <rect x="0.5" y="0.5" width="759" height="419" rx="8" fill="#ffffff" stroke="#d1d9e0" stroke-width="1"/>
 
   <text x="24" y="32" fill="#1f2328" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="15" font-weight="600">momenbasel/PureMac</text>
-  <text x="736" y="32" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.3k stars</text>
+  <text x="736" y="32" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.4k stars</text>
 
   <line x1="62" y1="368" x2="736" y2="368" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="372" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">0</text>
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="62" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.61 366.79 L66.62 365.61 L71.7 364.44 L71.97 363.26 L72.36 362.08 L72.74 360.9 L73.06 359.72 L73.48 358.55 L74.16 357.37 L74.57 356.19 L75.21 355.01 L75.37 353.83 L75.58 352.66 L75.77 351.48 L75.92 350.3 L76.09 349.12 L76.18 347.94 L76.28 346.77 L76.43 345.56 L76.54 344.38 L76.7 343.2 L76.9 342.02 L77.04 340.84 L77.14 339.67 L77.26 338.49 L77.37 337.31 L77.46 336.13 L77.55 334.95 L77.65 333.78 L77.76 332.6 L77.92 331.42 L78.04 330.24 L78.17 329.06 L78.34 327.89 L78.57 326.71 L78.86 325.53 L79.23 324.35 L79.68 323.17 L80.06 322 L80.46 320.82 L80.76 319.64 L81.09 318.46 L81.34 317.28 L81.89 316.11 L82.77 314.93 L83.2 313.75 L83.44 312.57 L83.9 311.39 L84.39 310.22 L85.18 309.04 L85.5 307.86 L85.71 306.68 L85.84 305.5 L85.94 304.33 L86.03 303.12 L86.2 301.94 L86.34 300.76 L86.47 299.58 L86.57 298.4 L86.76 297.23 L86.92 296.05 L87.13 294.87 L87.36 293.69 L87.59 292.52 L87.9 291.34 L88.36 290.16 L88.83 288.98 L89.18 287.8 L89.62 286.63 L90.49 285.45 L91.82 284.27 L93.25 283.09 L94.23 281.91 L95.09 280.74 L96.68 279.56 L98.01 278.38 L99.89 277.2 L100.31 276.02 L100.85 274.85 L101.9 273.67 L102.54 272.49 L103.3 271.31 L104.18 270.13 L105.36 268.96 L107.91 267.78 L109.17 266.6 L111.16 265.42 L112.93 264.24 L113.78 263.07 L115.77 261.89 L118.07 260.71 L121.51 259.5 L125.33 258.32 L128.26 257.14 L133.61 255.97 L138.7 254.79 L140.9 253.61 L141.57 252.43 L143.75 251.25 L146.11 250.08 L149.19 248.9 L150.46 247.72 L151.56 246.54 L152.6 245.36 L153.88 244.19 L154.86 243.01 L155.68 241.83 L157.64 240.65 L162.28 239.47 L166.36 238.3 L170.27 237.12 L175.57 235.94 L178.28 234.76 L184.87 233.58 L189.3 232.41 L195.6 231.23 L198.51 230.05 L204.15 228.87 L213.18 227.69 L222.41 226.52 L232.12 225.34 L238.16 224.16 L247.11 222.98 L255.87 221.8 L265.2 220.63 L272.96 219.45 L282.46 218.27 L291.02 217.06 L292.83 215.88 L302.71 214.71 L309.5 213.53 L315.73 212.35 L327.05 211.17 L335.1 209.99 L340.84 208.82 L342.05 207.64 L345.43 206.46 L348.3 205.28 L352 204.1 L359.23 202.93 L364.24 201.75 L372.12 200.57 L380.47 199.39 L385.3 198.21 L390.41 197.04 L397.28 195.86 L403.52 194.68 L409.08 193.5 L415.7 192.32 L423.82 191.15 L426.3 189.97 L429.37 188.79 L430.21 187.61 L431.27 186.43 L432.53 185.26 L437.74 184.08 L442.42 182.9 L448.49 181.72 L454.71 180.54 L463.27 179.36 L472.09 178.19 L478.51 177.01 L479.83 175.83 L484.23 174.65 L492.11 173.44 L496.18 172.27 L500.8 171.09 L503.93 169.91 L507.1 168.73 L512.14 167.55 L518.03 166.38 L523.84 165.2 L524.62 164.02 L527.05 162.84 L529.44 161.66 L532.58 160.49 L539.23 159.31 L544.2 158.13 L554.2 156.95 L557.78 155.77 L562.47 154.6 L566.79 153.42 L572.4 152.24 L577.4 151.06 L581.57 149.88 L588.14 148.71 L590.54 147.53 L594.44 146.35 L598.39 145.17 L603 143.99 L606.81 142.82 L609.51 141.64 L612.29 140.46 L617.56 139.28 L623.18 138.1 L626.51 136.93 L629.55 135.75 L634.14 134.57 L639.19 133.39 L644.85 132.21 L651.36 131.01 L657.91 129.83 L664.19 128.65 L670.4 127.47 L676.53 126.29 L683.32 125.12 L688.57 123.94 L695.86 122.76 L703.36 121.58 L710.05 120.4 L717.59 119.23 L722.98 118.05 L731.41 116.87 L732.51 115.69 L732.94 114.51 L733.23 113.34 L733.66 112.16 L734.64 110.98 L736 109.8 L736 368 L62 368 Z" fill="url(#fill-starhistorysvg)"/>
-  <path d="M62 367.97 L65.61 366.79 L66.62 365.61 L71.7 364.44 L71.97 363.26 L72.36 362.08 L72.74 360.9 L73.06 359.72 L73.48 358.55 L74.16 357.37 L74.57 356.19 L75.21 355.01 L75.37 353.83 L75.58 352.66 L75.77 351.48 L75.92 350.3 L76.09 349.12 L76.18 347.94 L76.28 346.77 L76.43 345.56 L76.54 344.38 L76.7 343.2 L76.9 342.02 L77.04 340.84 L77.14 339.67 L77.26 338.49 L77.37 337.31 L77.46 336.13 L77.55 334.95 L77.65 333.78 L77.76 332.6 L77.92 331.42 L78.04 330.24 L78.17 329.06 L78.34 327.89 L78.57 326.71 L78.86 325.53 L79.23 324.35 L79.68 323.17 L80.06 322 L80.46 320.82 L80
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
