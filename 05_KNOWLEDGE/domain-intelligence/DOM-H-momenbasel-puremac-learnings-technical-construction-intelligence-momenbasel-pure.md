# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: momenbasel-puremac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel-puremac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T11:56:05.709Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-momenbasel-puremac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel-puremac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T11:56:05.709Z`  
> **Learning ID**: `LEARN-EVO-momenbasel-puremac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from momenbasel-puremac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/momenbasel-puremac-learnings.md`  
> **Source**: github ([https://github.com/momenbasel/PureMac](https://github.com/momenbasel/PureMac))  
> **Source Version**: `faba1cdb`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T11:55:19.036Z  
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
> **Harvest Timestamp**: 2026-12-02T11:55:19.031Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `momenbasel/PureMac`
- **Description**: Free, open-source macOS cleaner. CleanMyMac alternative with zero telemetry. Native SwiftUI, scheduled auto-cleaning, Xcode/Homebrew/system cache cleanup. MIT licensed.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 8051 stars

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

### Incident Patch 1: `faba1cdb` (2026-12-02)
**Commit Message**: chore: refresh star history

**File**: `assets/star-history-dark.svg` (modified, +9/-12)
```diff
@@ -23,18 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="62" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.62 366.82 L66.62 365.71 L71.97 364.56 L72.23 363.41 L72.57 362.3 L72.99 361.15 L73.33 360 L73.65 358.89 L74.29 357.74 L74.72 356.59 L75.38 355.48 L75.72 354.33 L75.91 353.18 L76.1 352.07 L76.27 350.92 L76.45 349.77 L76.55 348.66 L76.65 347.51 L76.78 346.39 L76.89 345.25 L77.03 344.1 L77.18 342.98 L77.39 341.84 L77.51 340.69 L77.61 339.57 L77.72 338.43 L77.83 337.28 L77.93 336.16 L78 335.02 L78.11 333.87 L78.22 332.75 L78.39 331.61 L78.51 330.46 L78.62 329.34 L78.79 328.2 L78.98 327.05 L79.26 325.93 L79.57 324.79 L80.05 323.64 L80.39 322.52 L80.84 321.38 L81.15 320.23 L81.45 319.11 L81.75 317.97 L82.06 316.82 L82.74 315.7 L83.52 314.56 L83.89 313.41 L84.16 312.29 L84.61 311.15 L85.17 310 L85.89 308.88 L86.22 307.74 L86.42 306.59 L86.56 305.47 L86.66 304.33 L86.76 303.21 L86.9 302.06 L87.06 300.92 L87.18 299.8 L87.3 298.65 L87.45 297.51 L87.62 296.39 L87.79 295.24 L87.99 294.1 L88.25 292.98 L88.47 291.83 L88.9 290.69 L89.35 289.57 L89.8 288.42 L90.15 287.28 L90.63 286.16 L91.57 285.01 L93.03 283.87 L94.39 282.75 L95.24 281.6 L96.15 280.46 L97.89 279.34 L99.14 278.19 L101.06 277.05 L101.43 275.93 L101.96 274.78 L103.09 273.64 L103.67 272.52 L104.54 271.37 L105.31 270.23 L106.39 269.11 L108.38 267.96 L110.32 266.82 L111.88 265.7 L113.37 264.55 L115.02 263.44 L115.98 262.29 L118.25 261.14 L121.09 260.03 L124.37 258.88 L128.08 257.73 L132.21 256.62 L138.21 255.47 L141.75 254.32 L143.48 253.21 L144.16 252.06 L146.5 250.91 L148.83 249.8 L152.12 248.65 L153.2 247.5 L154.3 246.39 L155.36 245.24 L156.69 244.09 L157.6 242.98 L158.32 241.83 L159.52 240.68 L164.63 239.57 L168.19 238.42 L172.87 237.27 L177.88 236.16 L180.78 235.01 L185.17 233.86 L191.83 232.75 L197.42 231.6 L200.95 230.45 L205.05 229.34 L213 228.19 L221.61 227.04 L231.71 225.93 L240.02 224.78 L245.89 223.63 L254.82 222.52 L263.49 221.37 L272.51 220.25 L280.95 219.11 L290.31 217.96 L298.05 216.84 L299.88 215.7 L309.61 214.55 L316.33 213.43 L322.12 212.29 L334.34 211.14 L341.39 210.02 L349.18 208.88 L350.25 207.73 L352.65 206.61 L355.58 205.47 L358.97 204.32 L365.14 203.2 L371.76 202.06 L378.14 200.91 L385.47 199.79 L394.19 198.65 L397.27 197.5 L403.53 196.38 L409.26 195.24 L415.47 194.09 L421.19 192.97 L428.87 191.83 L435.1 190.68 L437.68 189.56 L440.66 188.42 L441.52 187.27 L442.57 186.15 L443.9 185.01 L449.22 183.86 L453.83 182.74 L459.88 181.6 L466.15 180.48 L474.72 179.33 L482.52 178.19 L490.96 177.07 L491.86 175.92 L496.01 174.78 L501.67 173.66 L507.41 172.51 L512.64 171.37 L515.58 170.25 L518.7 169.1 L522.54 167.96 L527.65 166.84 L533.26 165.69 L538.15 164.55 L539.46 163.43 L541.86 162.28 L544.4 161.14 L548.41 160.02 L554.03 158.87 L560.1 157.73 L569.28 156.61 L573.57 155.46 L577.77 154.32 L581.99 153.2 L587.53 152.05 L592.55 150.91 L596.92 149.79 L603.67 148.64 L606.34 147.5 L609.57 146.38 L613.77 145.23 L617.97 144.09 L621.58 142.97 L625.97 141.82 L627.15 140.68 L631.75 139.56 L637.31 138.41 L642.88 137.3 L645 136.15 L649.24 135 L652.93 133.89 L658.37 132.74 L664.21 131.59 L671.68 130.48 L677.12 129.33 L683.03 128.18 L689.3 127.07 L695.95 125.92 L702.57 124.77 L707.71 123.66 L715.06 122.51 L722.66 121.36 L729.23 120.25 L736 119.1 L736 368 L62 368 Z" fill="url(#fill-starhistorydarksvg)"/>
-  <path d="M62 367.97 L65.62 366.82 L66.62 365.71 L71.97 364.56 L72.23 363.41 L72.57 362.3 L72.99 361.15 L73.33 360 L73.65 358.89 L74.29 357.74 L74.72 356.59 L75.38 355.48 L75.72 354.33 L75.91 353.18 L76.1 352.07 L76.27 350.92 L76.45 349.77 L76.55 348.66 L76.65 347.51 L76.78 346.39 L76.89 345.25 L77.03 344.1 L77.18 342.98 L77.39 341.84 L77.51 340.69 L77.61 339.57 L77.72 338.43 L77.83 337.28 L77.93 336.16 L78 335.02 L78.11 333.87 L78.22 332.75 L78.39 331.61 L78.51 330.46 L78.62 329.34 L78.79 328.2 L78.98 327.05 L79.26 325.93 L79.57 324.79 L80.05 323.64 L80.39 322.52 L80.84 321.38 L81.15 320.23 L81.45 319.11 L81.75 317.97 L82.06 316.82 L82.74 315.7 L83.52 314.56 L83.89 313.41 L84.16 312.29 L84.61 311.15 L85.17 310 L85.89 308.88 L86.22 307.74 L86.42 306.59 L86.56 305.47 L86.66 304.33 L86.76 303.21 L86.9 302.06 L87.06 300.92 L87.18 299.8 L87.3 298.65 L87.45 297.51 L87.62 296.39 L87.79 295.24 L87.99 294.1 L88.25 292.98 L88.47 291.83 L88.9 290.69 L89.35 289.57 L89.8 288.42 L90.15 287.28 L90.63 286.16 L91.57 285.01 L93.03 283.87 L94.39 282.75 L95.24 281.6 L96.15 280.46 L97.89 279.34 L99.14 278.19 L101.06 277.05 L101.43 275.93 L101.96 274.78 L103.09 273.64 L103.67 272.52 L104.54 271.37 L105.31 270.23 L106.39 269.11 L108.38 267.96 L110.32 266.82 L111.88 265.7 L113.37 264.55 L115.02 263.44 L115.98 262.29 L118.25 261.14 L121.09 260.03 L124.37 258.88 L128.08 257.73 L132.21 256.62 L138.21 255.47 L141.75 254.32 L143.48 253.21 L144.16 252.06 L146.5 250.91 L148.83 249.8 L152.12 248.65 L
```

**File**: `assets/star-history.svg` (modified, +9/-12)
```diff
@@ -23,18 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="62" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.62 366.82 L66.62 365.71 L71.97 364.56 L72.23 363.41 L72.57 362.3 L72.99 361.15 L73.33 360 L73.65 358.89 L74.29 357.74 L74.72 356.59 L75.38 355.48 L75.72 354.33 L75.91 353.18 L76.1 352.07 L76.27 350.92 L76.45 349.77 L76.55 348.66 L76.65 347.51 L76.78 346.39 L76.89 345.25 L77.03 344.1 L77.18 342.98 L77.39 341.84 L77.51 340.69 L77.61 339.57 L77.72 338.43 L77.83 337.28 L77.93 336.16 L78 335.02 L78.11 333.87 L78.22 332.75 L78.39 331.61 L78.51 330.46 L78.62 329.34 L78.79 328.2 L78.98 327.05 L79.26 325.93 L79.57 324.79 L80.05 323.64 L80.39 322.52 L80.84 321.38 L81.15 320.23 L81.45 319.11 L81.75 317.97 L82.06 316.82 L82.74 315.7 L83.52 314.56 L83.89 313.41 L84.16 312.29 L84.61 311.15 L85.17 310 L85.89 308.88 L86.22 307.74 L86.42 306.59 L86.56 305.47 L86.66 304.33 L86.76 303.21 L86.9 302.06 L87.06 300.92 L87.18 299.8 L87.3 298.65 L87.45 297.51 L87.62 296.39 L87.79 295.24 L87.99 294.1 L88.25 292.98 L88.47 291.83 L88.9 290.69 L89.35 289.57 L89.8 288.42 L90.15 287.28 L90.63 286.16 L91.57 285.01 L93.03 283.87 L94.39 282.75 L95.24 281.6 L96.15 280.46 L97.89 279.34 L99.14 278.19 L101.06 277.05 L101.43 275.93 L101.96 274.78 L103.09 273.64 L103.67 272.52 L104.54 271.37 L105.31 270.23 L106.39 269.11 L108.38 267.96 L110.32 266.82 L111.88 265.7 L113.37 264.55 L115.02 263.44 L115.98 262.29 L118.25 261.14 L121.09 260.03 L124.37 258.88 L128.08 257.73 L132.21 256.62 L138.21 255.47 L141.75 254.32 L143.48 253.21 L144.16 252.06 L146.5 250.91 L148.83 249.8 L152.12 248.65 L153.2 247.5 L154.3 246.39 L155.36 245.24 L156.69 244.09 L157.6 242.98 L158.32 241.83 L159.52 240.68 L164.63 239.57 L168.19 238.42 L172.87 237.27 L177.88 236.16 L180.78 235.01 L185.17 233.86 L191.83 232.75 L197.42 231.6 L200.95 230.45 L205.05 229.34 L213 228.19 L221.61 227.04 L231.71 225.93 L240.02 224.78 L245.89 223.63 L254.82 222.52 L263.49 221.37 L272.51 220.25 L280.95 219.11 L290.31 217.96 L298.05 216.84 L299.88 215.7 L309.61 214.55 L316.33 213.43 L322.12 212.29 L334.34 211.14 L341.39 210.02 L349.18 208.88 L350.25 207.73 L352.65 206.61 L355.58 205.47 L358.97 204.32 L365.14 203.2 L371.76 202.06 L378.14 200.91 L385.47 199.79 L394.19 198.65 L397.27 197.5 L403.53 196.38 L409.26 195.24 L415.47 194.09 L421.19 192.97 L428.87 191.83 L435.1 190.68 L437.68 189.56 L440.66 188.42 L441.52 187.27 L442.57 186.15 L443.9 185.01 L449.22 183.86 L453.83 182.74 L459.88 181.6 L466.15 180.48 L474.72 179.33 L482.52 178.19 L490.96 177.07 L491.86 175.92 L496.01 174.78 L501.67 173.66 L507.41 172.51 L512.64 171.37 L515.58 170.25 L518.7 169.1 L522.54 167.96 L527.65 166.84 L533.26 165.69 L538.15 164.55 L539.46 163.43 L541.86 162.28 L544.4 161.14 L548.41 160.02 L554.03 158.87 L560.1 157.73 L569.28 156.61 L573.57 155.46 L577.77 154.32 L581.99 153.2 L587.53 152.05 L592.55 150.91 L596.92 149.79 L603.67 148.64 L606.34 147.5 L609.57 146.38 L613.77 145.23 L617.97 144.09 L621.58 142.97 L625.97 141.82 L627.15 140.68 L631.75 139.56 L637.31 138.41 L642.88 137.3 L645 136.15 L649.24 135 L652.93 133.89 L658.37 132.74 L664.21 131.59 L671.68 130.48 L677.12 129.33 L683.03 128.18 L689.3 127.07 L695.95 125.92 L702.57 124.77 L707.71 123.66 L715.06 122.51 L722.66 121.36 L729.23 120.25 L736 119.1 L736 368 L62 368 Z" fill="url(#fill-starhistorysvg)"/>
-  <path d="M62 367.97 L65.62 366.82 L66.62 365.71 L71.97 364.56 L72.23 363.41 L72.57 362.3 L72.99 361.15 L73.33 360 L73.65 358.89 L74.29 357.74 L74.72 356.59 L75.38 355.48 L75.72 354.33 L75.91 353.18 L76.1 352.07 L76.27 350.92 L76.45 349.77 L76.55 348.66 L76.65 347.51 L76.78 346.39 L76.89 345.25 L77.03 344.1 L77.18 342.98 L77.39 341.84 L77.51 340.69 L77.61 339.57 L77.72 338.43 L77.83 337.28 L77.93 336.16 L78 335.02 L78.11 333.87 L78.22 332.75 L78.39 331.61 L78.51 330.46 L78.62 329.34 L78.79 328.2 L78.98 327.05 L79.26 325.93 L79.57 324.79 L80.05 323.64 L80.39 322.52 L80.84 321.38 L81.15 320.23 L81.45 319.11 L81.75 317.97 L82.06 316.82 L82.74 315.7 L83.52 314.56 L83.89 313.41 L84.16 312.29 L84.61 311.15 L85.17 310 L85.89 308.88 L86.22 307.74 L86.42 306.59 L86.56 305.47 L86.66 304.33 L86.76 303.21 L86.9 302.06 L87.06 300.92 L87.18 299.8 L87.3 298.65 L87.45 297.51 L87.62 296.39 L87.79 295.24 L87.99 294.1 L88.25 292.98 L88.47 291.83 L88.9 290.69 L89.35 289.57 L89.8 288.42 L90.15 287.28 L90.63 286.16 L91.57 285.01 L93.03 283.87 L94.39 282.75 L95.24 281.6 L96.15 280.46 L97.89 279.34 L99.14 278.19 L101.06 277.05 L101.43 275.93 L101.96 274.78 L103.09 273.64 L103.67 272.52 L104.54 271.37 L105.31 270.23 L106.39 269.11 L108.38 267.96 L110.32 266.82 L111.88 265.7 L113.37 264.55 L115.02 263.44 L115.98 262.29 L118.25 261.14 L121.09 260.03 L124.37 258.88 L128.08 257.73 L132.21 256.62 L138.21 255.47 L141.75 254.32 L143.48 253.21 L144.16 252.06 L146.5 250.91 L148.83 249.8 L152.12 248.65 L153.
```

---

### Incident Patch 2: `51982ae0` (2026-12-01)
**Commit Message**: chore: refresh star history

**File**: `assets/star-history-dark.svg` (modified, +11/-11)
```diff
@@ -23,18 +23,18 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="62" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.63 366.82 L66.64 365.71 L72.01 364.56 L72.26 363.41 L72.61 362.3 L73.03 361.15 L73.36 360.03 L73.7 358.89 L74.33 357.74 L74.76 356.62 L75.43 355.48 L75.76 354.33 L75.96 353.21 L76.15 352.07 L76.32 350.92 L76.48 349.8 L76.6 348.66 L76.7 347.54 L76.83 346.39 L76.94 345.25 L77.08 344.13 L77.22 342.98 L77.45 341.84 L77.55 340.72 L77.66 339.57 L77.78 338.43 L77.88 337.31 L77.98 336.16 L78.06 335.05 L78.15 333.9 L78.28 332.75 L78.43 331.64 L78.56 330.49 L78.68 329.34 L78.83 328.23 L79.02 327.08 L79.28 325.96 L79.59 324.82 L80.08 323.67 L80.43 322.55 L80.88 321.41 L81.2 320.26 L81.47 319.14 L81.8 318 L82.11 316.85 L82.77 315.73 L83.57 314.59 L83.95 313.47 L84.21 312.32 L84.66 311.18 L85.13 310.06 L85.93 308.91 L86.3 307.77 L86.45 306.65 L86.64 305.5 L86.74 304.36 L86.84 303.24 L86.96 302.09 L87.11 300.98 L87.25 299.83 L87.39 298.68 L87.52 297.57 L87.69 296.42 L87.86 295.27 L88.06 294.16 L88.32 293.01 L88.54 291.86 L88.98 290.75 L89.36 289.6 L89.85 288.49 L90.18 287.34 L90.64 286.19 L91.64 285.08 L92.94 283.93 L94.42 282.78 L95.34 281.66 L96.25 280.52 L97.87 279.37 L99.2 278.26 L101.04 277.11 L101.52 275.99 L102.06 274.85 L103.19 273.7 L103.77 272.58 L104.64 271.44 L105.3 270.29 L106.39 269.17 L108.1 268.02 L110.39 266.91 L111.91 265.76 L113.39 264.62 L115.02 263.5 L115.91 262.35 L118.15 261.21 L121.07 260.09 L124.44 258.94 L127.81 257.8 L132 256.68 L137.24 255.53 L141.62 254.42 L143.72 253.27 L144.32 252.12 L146.55 251.01 L148.98 249.86 L152.14 248.71 L153.44 247.6 L154.5 246.45 L155.58 245.3 L156.87 244.19 L157.73 243.04 L158.53 241.92 L159.43 240.78 L164.47 239.63 L167.97 238.51 L172.69 237.37 L177.86 236.22 L180.97 235.1 L184.35 233.96 L190.85 232.81 L196.17 231.69 L201.18 230.55 L205.15 229.43 L212.3 228.28 L220.89 227.14 L230.08 226.02 L239.07 224.87 L245.06 223.73 L254.57 222.61 L263.23 221.46 L272.36 220.32 L280.02 219.2 L289.4 218.05 L298.65 216.94 L300.2 215.79 L308.07 214.64 L316.45 213.53 L321.67 212.38 L333.63 211.23 L341.5 210.12 L349.66 208.97 L350.93 207.85 L352.91 206.71 L356.21 205.56 L359.4 204.44 L365.22 203.3 L372.01 202.15 L376.89 201.03 L385.37 199.89 L393.76 198.74 L397.26 197.62 L403.19 196.48 L409.32 195.36 L415.7 194.21 L421.64 193.07 L428.36 191.95 L436.18 190.8 L438.74 189.66 L441.85 188.54 L442.71 187.39 L443.67 186.25 L444.82 185.13 L449.19 183.98 L454.17 182.87 L459.95 181.72 L466.74 180.57 L474.51 179.46 L482.49 178.31 L491.55 177.16 L493.26 176.05 L496.85 174.9 L502.04 173.75 L508.24 172.64 L513.9 171.49 L516.51 170.38 L519.89 169.23 L522.79 168.08 L528.29 166.97 L534.32 165.82 L539.74 164.67 L540.52 163.56 L543.08 162.41 L545.63 161.26 L548.65 160.15 L555.51 159 L560.26 157.88 L570.93 156.74 L574.38 155.59 L579.18 154.47 L583 153.32 L587.91 152.18 L593.55 151.06 L597.89 149.92 L603.48 148.8 L607.71 147.65 L611.3 146.51 L614.76 145.39 L618.66 144.24 L622.8 143.1 L627.63 141.98 L628.89 140.83 L632.57 139.68 L638.15 138.57 L643.68 137.42 L646.19 136.31 L649.89 135.16 L654.2 134.01 L659.39 132.9 L665.21 131.75 L671.72 130.6 L678.22 129.49 L684.31 128.34 L690.92 127.19 L697.15 126.08 L703.2 124.93 L708.45 123.81 L715.81 122.67 L722.59 121.52 L729.29 120.4 L736 119.26 L736 368 L62 368 Z" fill="url(#fill-starhistorydarksvg)"/>
-  <path d="M62 367.97 L65.63 366.82 L66.64 365.71 L72.01 364.56 L72.26 363.41 L72.61 362.3 L73.03 361.15 L73.36 360.03 L73.7 358.89 L74.33 357.74 L74.76 356.62 L75.43 355.48 L75.76 354.33 L75.96 353.21 L76.15 352.07 L76.32 350.92 L76.48 349.8 L76.6 348.66 L76.7 347.54 L76.83 346.39 L76.94 345.25 L77.08 344.13 L77.22 342.98 L77.45 341.84 L77.55 340.72 L77.66 339.57 L77.78 338.43 L77.88 337.31 L77.98 336.16 L78.06 335.05 L78.15 333.9 L78.28 332.75 L78.43 331.64 L78.56 330.49 L78.68 329.34 L78.83 328.23 L79.02 327.08 L79.28 325.96 L79.59 324.82 L80.08 323.67 L80.43 322.55 L80.88 321.41 L81.2 320.26 L81.47 319.14 L81.8 318 L82.11 316.85 L82.77 315.73 L83.57 314.59 L83.95 313.47 L84.21 312.32 L84.66 311.18 L85.13 310.06 L85.93 308.91 L86.3 307.77 L86.45 306.65 L86.64 305.5 L86.74 304.36 L86.84 303.24 L86.96 302.09 L87.11 300.98 L87.25 299.83 L87.39 298.68 L87.52 297.57 L87.69 296.42 L87.86 295.27 L88.06 294.16 L88.32 293.01 L88.54 291.86 L88.98 290.75 L89.36 289.6 L89.85 288.49 L90.18 287.34 L90.64 286.19 L91.64 285.08 L92.94 283.93 L94.42 282.78 L95.34 281.66 L96.25 280.52 L97.87 279.37 L99.2 278.26 L101.04 277.11 L101.52 275.99 L102.06 274.85 L103.19 273.7 L103.77 272.58 L104.64 271.44 L105.3 270.29 L106.39 269.17 L108.1 268.02 L110.39 266.91 L111.91 265.76 L113.39 264.62 L115.02 263.5 L115.91 262.35 L118.15 261.21 L121.07 260.09 L124.44 258.94 L127.81 257.8 L132 256.68 L137.24 255.53 L141.62 254.42 L143.72 253.27 L144.32 252.12 L146.55 251.01 L148.98 249.86 L152.14 248.71 
```

**File**: `assets/star-history.svg` (modified, +11/-11)
```diff
@@ -23,18 +23,18 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="62" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.63 366.82 L66.64 365.71 L72.01 364.56 L72.26 363.41 L72.61 362.3 L73.03 361.15 L73.36 360.03 L73.7 358.89 L74.33 357.74 L74.76 356.62 L75.43 355.48 L75.76 354.33 L75.96 353.21 L76.15 352.07 L76.32 350.92 L76.48 349.8 L76.6 348.66 L76.7 347.54 L76.83 346.39 L76.94 345.25 L77.08 344.13 L77.22 342.98 L77.45 341.84 L77.55 340.72 L77.66 339.57 L77.78 338.43 L77.88 337.31 L77.98 336.16 L78.06 335.05 L78.15 333.9 L78.28 332.75 L78.43 331.64 L78.56 330.49 L78.68 329.34 L78.83 328.23 L79.02 327.08 L79.28 325.96 L79.59 324.82 L80.08 323.67 L80.43 322.55 L80.88 321.41 L81.2 320.26 L81.47 319.14 L81.8 318 L82.11 316.85 L82.77 315.73 L83.57 314.59 L83.95 313.47 L84.21 312.32 L84.66 311.18 L85.13 310.06 L85.93 308.91 L86.3 307.77 L86.45 306.65 L86.64 305.5 L86.74 304.36 L86.84 303.24 L86.96 302.09 L87.11 300.98 L87.25 299.83 L87.39 298.68 L87.52 297.57 L87.69 296.42 L87.86 295.27 L88.06 294.16 L88.32 293.01 L88.54 291.86 L88.98 290.75 L89.36 289.6 L89.85 288.49 L90.18 287.34 L90.64 286.19 L91.64 285.08 L92.94 283.93 L94.42 282.78 L95.34 281.66 L96.25 280.52 L97.87 279.37 L99.2 278.26 L101.04 277.11 L101.52 275.99 L102.06 274.85 L103.19 273.7 L103.77 272.58 L104.64 271.44 L105.3 270.29 L106.39 269.17 L108.1 268.02 L110.39 266.91 L111.91 265.76 L113.39 264.62 L115.02 263.5 L115.91 262.35 L118.15 261.21 L121.07 260.09 L124.44 258.94 L127.81 257.8 L132 256.68 L137.24 255.53 L141.62 254.42 L143.72 253.27 L144.32 252.12 L146.55 251.01 L148.98 249.86 L152.14 248.71 L153.44 247.6 L154.5 246.45 L155.58 245.3 L156.87 244.19 L157.73 243.04 L158.53 241.92 L159.43 240.78 L164.47 239.63 L167.97 238.51 L172.69 237.37 L177.86 236.22 L180.97 235.1 L184.35 233.96 L190.85 232.81 L196.17 231.69 L201.18 230.55 L205.15 229.43 L212.3 228.28 L220.89 227.14 L230.08 226.02 L239.07 224.87 L245.06 223.73 L254.57 222.61 L263.23 221.46 L272.36 220.32 L280.02 219.2 L289.4 218.05 L298.65 216.94 L300.2 215.79 L308.07 214.64 L316.45 213.53 L321.67 212.38 L333.63 211.23 L341.5 210.12 L349.66 208.97 L350.93 207.85 L352.91 206.71 L356.21 205.56 L359.4 204.44 L365.22 203.3 L372.01 202.15 L376.89 201.03 L385.37 199.89 L393.76 198.74 L397.26 197.62 L403.19 196.48 L409.32 195.36 L415.7 194.21 L421.64 193.07 L428.36 191.95 L436.18 190.8 L438.74 189.66 L441.85 188.54 L442.71 187.39 L443.67 186.25 L444.82 185.13 L449.19 183.98 L454.17 182.87 L459.95 181.72 L466.74 180.57 L474.51 179.46 L482.49 178.31 L491.55 177.16 L493.26 176.05 L496.85 174.9 L502.04 173.75 L508.24 172.64 L513.9 171.49 L516.51 170.38 L519.89 169.23 L522.79 168.08 L528.29 166.97 L534.32 165.82 L539.74 164.67 L540.52 163.56 L543.08 162.41 L545.63 161.26 L548.65 160.15 L555.51 159 L560.26 157.88 L570.93 156.74 L574.38 155.59 L579.18 154.47 L583 153.32 L587.91 152.18 L593.55 151.06 L597.89 149.92 L603.48 148.8 L607.71 147.65 L611.3 146.51 L614.76 145.39 L618.66 144.24 L622.8 143.1 L627.63 141.98 L628.89 140.83 L632.57 139.68 L638.15 138.57 L643.68 137.42 L646.19 136.31 L649.89 135.16 L654.2 134.01 L659.39 132.9 L665.21 131.75 L671.72 130.6 L678.22 129.49 L684.31 128.34 L690.92 127.19 L697.15 126.08 L703.2 124.93 L708.45 123.81 L715.81 122.67 L722.59 121.52 L729.29 120.4 L736 119.26 L736 368 L62 368 Z" fill="url(#fill-starhistorysvg)"/>
-  <path d="M62 367.97 L65.63 366.82 L66.64 365.71 L72.01 364.56 L72.26 363.41 L72.61 362.3 L73.03 361.15 L73.36 360.03 L73.7 358.89 L74.33 357.74 L74.76 356.62 L75.43 355.48 L75.76 354.33 L75.96 353.21 L76.15 352.07 L76.32 350.92 L76.48 349.8 L76.6 348.66 L76.7 347.54 L76.83 346.39 L76.94 345.25 L77.08 344.13 L77.22 342.98 L77.45 341.84 L77.55 340.72 L77.66 339.57 L77.78 338.43 L77.88 337.31 L77.98 336.16 L78.06 335.05 L78.15 333.9 L78.28 332.75 L78.43 331.64 L78.56 330.49 L78.68 329.34 L78.83 328.23 L79.02 327.08 L79.28 325.96 L79.59 324.82 L80.08 323.67 L80.43 322.55 L80.88 321.41 L81.2 320.26 L81.47 319.14 L81.8 318 L82.11 316.85 L82.77 315.73 L83.57 314.59 L83.95 313.47 L84.21 312.32 L84.66 311.18 L85.13 310.06 L85.93 308.91 L86.3 307.77 L86.45 306.65 L86.64 305.5 L86.74 304.36 L86.84 303.24 L86.96 302.09 L87.11 300.98 L87.25 299.83 L87.39 298.68 L87.52 297.57 L87.69 296.42 L87.86 295.27 L88.06 294.16 L88.32 293.01 L88.54 291.86 L88.98 290.75 L89.36 289.6 L89.85 288.49 L90.18 287.34 L90.64 286.19 L91.64 285.08 L92.94 283.93 L94.42 282.78 L95.34 281.66 L96.25 280.52 L97.87 279.37 L99.2 278.26 L101.04 277.11 L101.52 275.99 L102.06 274.85 L103.19 273.7 L103.77 272.58 L104.64 271.44 L105.3 270.29 L106.39 269.17 L108.1 268.02 L110.39 266.91 L111.91 265.76 L113.39 264.62 L115.02 263.5 L115.91 262.35 L118.15 261.21 L121.07 260.09 L124.44 258.94 L127.81 257.8 L132 256.68 L137.24 255.53 L141.62 254.42 L143.72 253.27 L144.32 252.12 L146.55 251.01 L148.98 249.86 L152.14 248.71 L153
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
