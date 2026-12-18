# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: momenbasel-puremac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel-puremac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T00:00:02.786Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-momenbasel-puremac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel-puremac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T00:00:02.786Z`  
> **Learning ID**: `LEARN-EVO-momenbasel-puremac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from momenbasel-puremac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/momenbasel-puremac-learnings.md`  
> **Source**: github ([https://github.com/momenbasel/PureMac](https://github.com/momenbasel/PureMac))  
> **Source Version**: `86ff47d2`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T23:59:04.653Z  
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
> **Harvest Timestamp**: 2026-12-17T23:59:04.647Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `momenbasel/PureMac`
- **Description**: Free, open-source macOS cleaner. CleanMyMac alternative with zero telemetry. Native SwiftUI, scheduled auto-cleaning, Xcode/Homebrew/system cache cleanup. MIT licensed.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 8595 stars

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

### Incident Patch 1: `86ff47d2` (2026-12-17)
**Commit Message**: chore: refresh star history

**File**: `assets/star-history-dark.svg` (modified, +9/-9)
```diff
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="62" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.54 366.76 L66.57 365.55 L71.41 364.34 L71.69 363.13 L72.08 361.92 L72.47 360.68 L72.77 359.48 L73.29 358.27 L73.88 357.06 L74.41 355.85 L74.83 354.64 L75.03 353.43 L75.2 352.22 L75.41 351.01 L75.57 349.8 L75.68 348.59 L75.78 347.35 L75.92 346.15 L76.04 344.94 L76.16 343.73 L76.35 342.52 L76.53 341.31 L76.62 340.1 L76.75 338.89 L76.84 337.68 L76.96 336.47 L77.03 335.26 L77.13 334.02 L77.25 332.82 L77.41 331.61 L77.53 330.4 L77.65 329.19 L77.82 327.98 L78.04 326.77 L78.34 325.56 L78.73 324.35 L79.15 323.14 L79.59 321.93 L79.91 320.69 L80.21 319.49 L80.52 318.28 L80.84 317.07 L81.52 315.86 L82.24 314.65 L82.59 313.44 L82.9 312.23 L83.39 311.02 L84.02 309.81 L84.62 308.6 L84.84 307.36 L85 306.15 L85.15 304.95 L85.24 303.74 L85.37 302.53 L85.51 301.32 L85.65 300.11 L85.78 298.9 L85.91 297.69 L86.09 296.48 L86.26 295.27 L86.5 294.03 L86.74 292.83 L87.05 291.62 L87.45 290.41 L87.94 289.2 L88.31 287.99 L88.74 286.78 L89.59 285.57 L90.88 284.36 L92.29 283.15 L93.22 281.94 L94.09 280.7 L95.75 279.5 L97.05 278.29 L98.79 277.08 L99.26 275.87 L99.9 274.66 L100.85 273.45 L101.51 272.24 L102.17 271.03 L103.41 269.82 L104.61 268.61 L107.16 267.37 L108.7 266.16 L110.12 264.96 L111.76 263.75 L112.73 262.54 L114.91 261.33 L118 260.12 L121.69 258.91 L125.03 257.7 L128.78 256.49 L135.19 255.28 L138.35 254.04 L138.95 252.84 L140.67 251.63 L142.34 250.42 L145.14 249.21 L147.61 248 L148.63 246.79 L149.7 245.58 L150.98 244.37 L151.92 243.16 L152.72 241.95 L154.78 240.71 L159.72 239.51 L163.57 238.3 L168.21 237.09 L172.49 235.88 L174.87 234.67 L181.84 233.46 L186.56 232.25 L191.93 231.04 L195.92 229.83 L202.98 228.59 L211.27 227.38 L222.18 226.18 L229.84 224.97 L235.33 223.76 L246.12 222.55 L252.89 221.34 L262.84 220.13 L271.81 218.92 L280.8 217.71 L284.6 216.5 L291.83 215.26 L299.89 214.05 L305.16 212.85 L316.93 211.64 L324.42 210.43 L331.87 209.22 L332.92 208.01 L335.65 206.8 L338.57 205.59 L342.26 204.38 L349.58 203.17 L354.69 201.93 L362.99 200.72 L370.88 199.52 L375.27 198.31 L380.66 197.1 L386.96 195.89 L393.21 194.68 L399.3 193.47 L406.38 192.26 L412.6 191.05 L415.34 189.84 L418.02 188.6 L418.78 187.39 L419.97 186.19 L423.38 184.98 L427.37 183.77 L432.54 182.56 L439.39 181.35 L447.61 180.14 L455.49 178.93 L464.24 177.72 L465.89 176.51 L469.64 175.27 L475.26 174.06 L481.07 172.86 L485.78 171.65 L489.37 170.44 L492.1 169.23 L496.52 168.02 L502.89 166.81 L508.87 165.6 L509.86 164.39 L512.22 163.18 L514.59 161.94 L517.71 160.73 L524.17 159.53 L529.42 158.32 L538.69 157.11 L542.8 155.9 L546.9 154.69 L551.77 153.48 L557.23 152.27 L562.03 151.06 L566.56 149.85 L572.3 148.61 L575.07 147.4 L579.07 146.2 L583.09 144.99 L586.96 143.78 L591.72 142.57 L592.99 141.36 L597.31 140.15 L602.62 138.94 L607.91 137.73 L610.15 136.52 L614.67 135.28 L618.47 134.07 L624.19 132.87 L630.58 131.66 L637.51 130.45 L643.35 129.24 L649.17 128.03 L656.11 126.82 L662.41 125.61 L667.5 124.4 L674.95 123.19 L682.48 121.95 L689.16 120.74 L696.31 119.54 L701.99 118.33 L710.26 117.12 L711.35 115.91 L711.75 114.7 L712.06 113.49 L712.55 112.28 L713.5 111.07 L715.05 109.86 L716.24 108.62 L719.97 107.41 L723.31 106.2 L726.65 105 L730.74 103.79 L736 102.58 L736 368 L62 368 Z" fill="url(#fill-starhistorydarksvg)"/>
-  <path d="M62 367.97 L65.54 366.76 L66.57 365.55 L71.41 364.34 L71.69 363.13 L72.08 361.92 L72.47 360.68 L72.77 359.48 L73.29 358.27 L73.88 357.06 L74.41 355.85 L74.83 354.64 L75.03 353.43 L75.2 352.22 L75.41 351.01 L75.57 349.8 L75.68 348.59 L75.78 347.35 L75.92 346.15 L76.04 344.94 L76.16 343.73 L76.35 342.52 L76.53 341.31 L76.62 340.1 L76.75 338.89 L76.84 337.68 L76.96 336.47 L77.03 335.26 L77.13 334.02 L77.25 332.82 L77.41 331.61 L77.53 330.4 L77.65 329.19 L77.82 327.98 L78.04 326.77 L78.34 325.56 L78.73 324.35 L79.15 323.14 L79.59 321.93 L79.91 320.69 L80.21 319.49 L80.52 318.28 L80.84 317.07 L81.52 315.86 L82.24 314.65 L82.59 313.44 L82.9 312.23 L83.39 311.02 L84.02 309.81 L84.62 308.6 L84.84 307.36 L85 306.15 L85.15 304.95 L85.24 303.74 L85.37 302.53 L85.51 301.32 L85.65 300.11 L85.78 298.9 L85.91 297.69 L86.09 296.48 L86.26 295.27 L86.5 294.03 L86.74 292.83 L87.05 291.62 L87.45 290.41 L87.94 289.2 L88.31 287.99 L88.74 286.78 L89.59 285.57 L90.88 284.36 L92.29 283.15 L93.22 281.94 L94.09 280.7 L95.75 279.5 L97.05 278.29 L98.79 277.08 L99.26 275.87 L99.9 274.66 L100.85 273.45 L101.51 272.24 L102.17 271.03 L103.41 269.82 L104.61 268.61 L107.16 267.37 L108.7 266.16 L110.12 264.96 L111.76 263.75 L112.73 262.54 L114.91 261.33 L118 260.12 L121.69 258.91 L125.03 257.7 L128.78 256.49 L135.19 255.28 L138.35 254.04 L138.95 252.84 L140.67 251.63 L142.34 250.42 L145.14 249.21 L147.61 248 L148.63 246.79 L149.7 245.58 L150.98 244.37 L151.92 243.16 L152.72 241.95 L154.78 
```

**File**: `assets/star-history.svg` (modified, +9/-9)
```diff
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="62" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.54 366.76 L66.57 365.55 L71.41 364.34 L71.69 363.13 L72.08 361.92 L72.47 360.68 L72.77 359.48 L73.29 358.27 L73.88 357.06 L74.41 355.85 L74.83 354.64 L75.03 353.43 L75.2 352.22 L75.41 351.01 L75.57 349.8 L75.68 348.59 L75.78 347.35 L75.92 346.15 L76.04 344.94 L76.16 343.73 L76.35 342.52 L76.53 341.31 L76.62 340.1 L76.75 338.89 L76.84 337.68 L76.96 336.47 L77.03 335.26 L77.13 334.02 L77.25 332.82 L77.41 331.61 L77.53 330.4 L77.65 329.19 L77.82 327.98 L78.04 326.77 L78.34 325.56 L78.73 324.35 L79.15 323.14 L79.59 321.93 L79.91 320.69 L80.21 319.49 L80.52 318.28 L80.84 317.07 L81.52 315.86 L82.24 314.65 L82.59 313.44 L82.9 312.23 L83.39 311.02 L84.02 309.81 L84.62 308.6 L84.84 307.36 L85 306.15 L85.15 304.95 L85.24 303.74 L85.37 302.53 L85.51 301.32 L85.65 300.11 L85.78 298.9 L85.91 297.69 L86.09 296.48 L86.26 295.27 L86.5 294.03 L86.74 292.83 L87.05 291.62 L87.45 290.41 L87.94 289.2 L88.31 287.99 L88.74 286.78 L89.59 285.57 L90.88 284.36 L92.29 283.15 L93.22 281.94 L94.09 280.7 L95.75 279.5 L97.05 278.29 L98.79 277.08 L99.26 275.87 L99.9 274.66 L100.85 273.45 L101.51 272.24 L102.17 271.03 L103.41 269.82 L104.61 268.61 L107.16 267.37 L108.7 266.16 L110.12 264.96 L111.76 263.75 L112.73 262.54 L114.91 261.33 L118 260.12 L121.69 258.91 L125.03 257.7 L128.78 256.49 L135.19 255.28 L138.35 254.04 L138.95 252.84 L140.67 251.63 L142.34 250.42 L145.14 249.21 L147.61 248 L148.63 246.79 L149.7 245.58 L150.98 244.37 L151.92 243.16 L152.72 241.95 L154.78 240.71 L159.72 239.51 L163.57 238.3 L168.21 237.09 L172.49 235.88 L174.87 234.67 L181.84 233.46 L186.56 232.25 L191.93 231.04 L195.92 229.83 L202.98 228.59 L211.27 227.38 L222.18 226.18 L229.84 224.97 L235.33 223.76 L246.12 222.55 L252.89 221.34 L262.84 220.13 L271.81 218.92 L280.8 217.71 L284.6 216.5 L291.83 215.26 L299.89 214.05 L305.16 212.85 L316.93 211.64 L324.42 210.43 L331.87 209.22 L332.92 208.01 L335.65 206.8 L338.57 205.59 L342.26 204.38 L349.58 203.17 L354.69 201.93 L362.99 200.72 L370.88 199.52 L375.27 198.31 L380.66 197.1 L386.96 195.89 L393.21 194.68 L399.3 193.47 L406.38 192.26 L412.6 191.05 L415.34 189.84 L418.02 188.6 L418.78 187.39 L419.97 186.19 L423.38 184.98 L427.37 183.77 L432.54 182.56 L439.39 181.35 L447.61 180.14 L455.49 178.93 L464.24 177.72 L465.89 176.51 L469.64 175.27 L475.26 174.06 L481.07 172.86 L485.78 171.65 L489.37 170.44 L492.1 169.23 L496.52 168.02 L502.89 166.81 L508.87 165.6 L509.86 164.39 L512.22 163.18 L514.59 161.94 L517.71 160.73 L524.17 159.53 L529.42 158.32 L538.69 157.11 L542.8 155.9 L546.9 154.69 L551.77 153.48 L557.23 152.27 L562.03 151.06 L566.56 149.85 L572.3 148.61 L575.07 147.4 L579.07 146.2 L583.09 144.99 L586.96 143.78 L591.72 142.57 L592.99 141.36 L597.31 140.15 L602.62 138.94 L607.91 137.73 L610.15 136.52 L614.67 135.28 L618.47 134.07 L624.19 132.87 L630.58 131.66 L637.51 130.45 L643.35 129.24 L649.17 128.03 L656.11 126.82 L662.41 125.61 L667.5 124.4 L674.95 123.19 L682.48 121.95 L689.16 120.74 L696.31 119.54 L701.99 118.33 L710.26 117.12 L711.35 115.91 L711.75 114.7 L712.06 113.49 L712.55 112.28 L713.5 111.07 L715.05 109.86 L716.24 108.62 L719.97 107.41 L723.31 106.2 L726.65 105 L730.74 103.79 L736 102.58 L736 368 L62 368 Z" fill="url(#fill-starhistorysvg)"/>
-  <path d="M62 367.97 L65.54 366.76 L66.57 365.55 L71.41 364.34 L71.69 363.13 L72.08 361.92 L72.47 360.68 L72.77 359.48 L73.29 358.27 L73.88 357.06 L74.41 355.85 L74.83 354.64 L75.03 353.43 L75.2 352.22 L75.41 351.01 L75.57 349.8 L75.68 348.59 L75.78 347.35 L75.92 346.15 L76.04 344.94 L76.16 343.73 L76.35 342.52 L76.53 341.31 L76.62 340.1 L76.75 338.89 L76.84 337.68 L76.96 336.47 L77.03 335.26 L77.13 334.02 L77.25 332.82 L77.41 331.61 L77.53 330.4 L77.65 329.19 L77.82 327.98 L78.04 326.77 L78.34 325.56 L78.73 324.35 L79.15 323.14 L79.59 321.93 L79.91 320.69 L80.21 319.49 L80.52 318.28 L80.84 317.07 L81.52 315.86 L82.24 314.65 L82.59 313.44 L82.9 312.23 L83.39 311.02 L84.02 309.81 L84.62 308.6 L84.84 307.36 L85 306.15 L85.15 304.95 L85.24 303.74 L85.37 302.53 L85.51 301.32 L85.65 300.11 L85.78 298.9 L85.91 297.69 L86.09 296.48 L86.26 295.27 L86.5 294.03 L86.74 292.83 L87.05 291.62 L87.45 290.41 L87.94 289.2 L88.31 287.99 L88.74 286.78 L89.59 285.57 L90.88 284.36 L92.29 283.15 L93.22 281.94 L94.09 280.7 L95.75 279.5 L97.05 278.29 L98.79 277.08 L99.26 275.87 L99.9 274.66 L100.85 273.45 L101.51 272.24 L102.17 271.03 L103.41 269.82 L104.61 268.61 L107.16 267.37 L108.7 266.16 L110.12 264.96 L111.76 263.75 L112.73 262.54 L114.91 261.33 L118 260.12 L121.69 258.91 L125.03 257.7 L128.78 256.49 L135.19 255.28 L138.35 254.04 L138.95 252.84 L140.67 251.63 L142.34 250.42 L145.14 249.21 L147.61 248 L148.63 246.79 L149.7 245.58 L150.98 244.37 L151.92 243.16 L152.72 241.95 L154.78 240.
```

---

### Incident Patch 2: `662f9a7e` (2026-12-16)
**Commit Message**: chore: refresh star history

**File**: `assets/star-history-dark.svg` (modified, +10/-10)
```diff
@@ -10,7 +10,7 @@
   <rect x="0.5" y="0.5" width="759" height="419" rx="8" fill="#0d1117" stroke="#30363d" stroke-width="1"/>
 
   <text x="24" y="32" fill="#e6edf3" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="15" font-weight="600">momenbasel/PureMac</text>
-  <text x="736" y="32" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.5k stars</text>
+  <text x="736" y="32" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.6k stars</text>
 
   <line x1="62" y1="368" x2="736" y2="368" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="372" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">0</text>
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="62" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.55 366.76 L66.59 365.55 L71.44 364.34 L71.73 363.13 L72.12 361.92 L72.49 360.72 L72.81 359.51 L73.3 358.3 L73.93 357.09 L74.41 355.88 L74.88 354.67 L75.07 353.46 L75.25 352.25 L75.45 351.04 L75.61 349.83 L75.73 348.63 L75.83 347.42 L75.97 346.21 L76.09 345 L76.21 343.79 L76.39 342.58 L76.58 341.37 L76.67 340.16 L76.8 338.95 L76.89 337.74 L77 336.54 L77.09 335.33 L77.18 334.12 L77.3 332.91 L77.47 331.7 L77.58 330.49 L77.7 329.28 L77.87 328.07 L78.09 326.86 L78.38 325.65 L78.74 324.45 L79.18 323.24 L79.61 322.03 L79.96 320.82 L80.25 319.61 L80.57 318.4 L80.87 317.19 L81.53 315.98 L82.28 314.77 L82.65 313.56 L82.95 312.36 L83.44 311.15 L84.02 309.94 L84.67 308.73 L84.91 307.52 L85.08 306.31 L85.22 305.1 L85.32 303.89 L85.44 302.68 L85.58 301.47 L85.71 300.27 L85.86 299.06 L86 297.85 L86.17 296.64 L86.33 295.43 L86.55 294.22 L86.82 293.01 L87.06 291.8 L87.48 290.59 L87.99 289.38 L88.35 288.18 L88.79 286.97 L89.51 285.76 L90.89 284.55 L92.14 283.34 L93.3 282.13 L94.14 280.92 L95.63 279.71 L97 278.5 L98.84 277.29 L99.32 276.09 L99.79 274.88 L100.85 273.67 L101.51 272.46 L102.27 271.25 L103.38 270.04 L104.38 268.83 L107.26 267.62 L108.3 266.41 L110 265.2 L111.67 264 L112.58 262.79 L114.77 261.58 L117.58 260.37 L120.81 259.16 L124.41 257.95 L128.45 256.74 L134.46 255.53 L138.27 254.32 L139.02 253.11 L140.06 251.91 L142.1 250.7 L144.97 249.49 L147.77 248.28 L148.75 247.07 L149.68 245.86 L150.99 244.65 L151.98 243.44 L152.79 242.23 L153.92 241.02 L159.03 239.82 L162.7 238.61 L167.05 237.4 L172.08 236.19 L174.49 235.01 L180.67 233.8 L185.34 232.59 L191.81 231.38 L194.61 230.17 L200.18 228.97 L209.21 227.76 L218.32 226.55 L228.29 225.34 L234.07 224.13 L243.36 222.92 L251.98 221.71 L260.86 220.5 L269.69 219.29 L279.07 218.08 L285.08 216.88 L289.13 215.67 L298.83 214.46 L305.24 213.25 L313.81 212.04 L322.92 210.83 L331.47 209.62 L333.53 208.41 L335.42 207.2 L338.65 205.99 L341.89 204.79 L347.93 203.58 L354.28 202.37 L361.05 201.16 L368.81 199.95 L376.1 198.74 L379.33 197.53 L386.45 196.32 L391.83 195.11 L398.4 193.9 L404.25 192.7 L413.01 191.49 L415.99 190.28 L419.03 189.07 L419.86 187.86 L420.93 186.65 L422.18 185.44 L427.35 184.23 L432.02 183.02 L437.99 181.81 L444.96 180.61 L453.33 179.4 L463.2 178.19 L467.18 176.98 L469.36 175.77 L474.02 174.56 L481.2 173.35 L486.42 172.14 L489.22 170.93 L492.49 169.72 L495.86 168.52 L501.32 167.31 L507.01 166.1 L511.19 164.89 L512.66 163.68 L515.62 162.47 L518.12 161.26 L523.76 160.05 L529.12 158.84 L536.5 157.63 L542.79 156.43 L547.63 155.22 L551.47 154.01 L556.34 152.8 L562.13 151.59 L566.47 150.38 L572.93 149.17 L575.49 147.96 L579.2 146.75 L583.17 145.54 L587.87 144.33 L591.37 143.13 L594.22 141.92 L596.97 140.71 L602.18 139.5 L607.68 138.29 L611.02 137.08 L613.84 135.87 L618.65 134.66 L623.67 133.45 L629.65 132.25 L637.09 131.04 L642.46 129.83 L648.22 128.62 L654.76 127.41 L661.5 126.2 L667.31 124.99 L674.37 123.78 L681.96 122.57 L687.97 121.36 L694.4 120.16 L701.6 118.95 L708.26 117.74 L713.08 116.53 L714.08 115.32 L714.3 114.11 L714.75 112.9 L715.43 111.69 L716.96 110.48 L718.08 109.27 L720.27 108.07 L723.97 106.86 L727.48 105.65 L731.16 104.44 L736 103.23 L736 368 L62 368 Z" fill="url(#fill-starhistorydarksvg)"/>
-  <path d="M62 367.97 L65.55 366.76 L66.59 365.55 L71.44 364.34 L71.73 363.13 L72.12 361.92 L72.49 360.72 L72.81 359.51 L73.3 358.3 L73.93 357.09 L74.41 355.88 L74.88 354.67 L75.07 353.46 L75.25 352.25 L75.45 351.04 L75.61 349.83 L75.73 348.63 L75.83 347.42 L75.97 346.21 L76.09 345 L76.21 343.79 L76.39 342.58 L76.58 341.37 L76.67 340.16 L76.8 338.95 L76.89 337.74 L77 336.54 L77.09 335.33 L77.18 334.12 L77.3 332.91 L77.47 331.7 L77.58 330.49 L77.7 329.28 L77.87 328.07 L78.09 326.86 L78.38 325.65 L78.74 324.45 L79.18 323.24 L79.61 322.03 L79.96 320.82 L80.25 319.6
```

**File**: `assets/star-history.svg` (modified, +10/-10)
```diff
@@ -10,7 +10,7 @@
   <rect x="0.5" y="0.5" width="759" height="419" rx="8" fill="#ffffff" stroke="#d1d9e0" stroke-width="1"/>
 
   <text x="24" y="32" fill="#1f2328" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="15" font-weight="600">momenbasel/PureMac</text>
-  <text x="736" y="32" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.5k stars</text>
+  <text x="736" y="32" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.6k stars</text>
 
   <line x1="62" y1="368" x2="736" y2="368" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="372" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">0</text>
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="62" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.55 366.76 L66.59 365.55 L71.44 364.34 L71.73 363.13 L72.12 361.92 L72.49 360.72 L72.81 359.51 L73.3 358.3 L73.93 357.09 L74.41 355.88 L74.88 354.67 L75.07 353.46 L75.25 352.25 L75.45 351.04 L75.61 349.83 L75.73 348.63 L75.83 347.42 L75.97 346.21 L76.09 345 L76.21 343.79 L76.39 342.58 L76.58 341.37 L76.67 340.16 L76.8 338.95 L76.89 337.74 L77 336.54 L77.09 335.33 L77.18 334.12 L77.3 332.91 L77.47 331.7 L77.58 330.49 L77.7 329.28 L77.87 328.07 L78.09 326.86 L78.38 325.65 L78.74 324.45 L79.18 323.24 L79.61 322.03 L79.96 320.82 L80.25 319.61 L80.57 318.4 L80.87 317.19 L81.53 315.98 L82.28 314.77 L82.65 313.56 L82.95 312.36 L83.44 311.15 L84.02 309.94 L84.67 308.73 L84.91 307.52 L85.08 306.31 L85.22 305.1 L85.32 303.89 L85.44 302.68 L85.58 301.47 L85.71 300.27 L85.86 299.06 L86 297.85 L86.17 296.64 L86.33 295.43 L86.55 294.22 L86.82 293.01 L87.06 291.8 L87.48 290.59 L87.99 289.38 L88.35 288.18 L88.79 286.97 L89.51 285.76 L90.89 284.55 L92.14 283.34 L93.3 282.13 L94.14 280.92 L95.63 279.71 L97 278.5 L98.84 277.29 L99.32 276.09 L99.79 274.88 L100.85 273.67 L101.51 272.46 L102.27 271.25 L103.38 270.04 L104.38 268.83 L107.26 267.62 L108.3 266.41 L110 265.2 L111.67 264 L112.58 262.79 L114.77 261.58 L117.58 260.37 L120.81 259.16 L124.41 257.95 L128.45 256.74 L134.46 255.53 L138.27 254.32 L139.02 253.11 L140.06 251.91 L142.1 250.7 L144.97 249.49 L147.77 248.28 L148.75 247.07 L149.68 245.86 L150.99 244.65 L151.98 243.44 L152.79 242.23 L153.92 241.02 L159.03 239.82 L162.7 238.61 L167.05 237.4 L172.08 236.19 L174.49 235.01 L180.67 233.8 L185.34 232.59 L191.81 231.38 L194.61 230.17 L200.18 228.97 L209.21 227.76 L218.32 226.55 L228.29 225.34 L234.07 224.13 L243.36 222.92 L251.98 221.71 L260.86 220.5 L269.69 219.29 L279.07 218.08 L285.08 216.88 L289.13 215.67 L298.83 214.46 L305.24 213.25 L313.81 212.04 L322.92 210.83 L331.47 209.62 L333.53 208.41 L335.42 207.2 L338.65 205.99 L341.89 204.79 L347.93 203.58 L354.28 202.37 L361.05 201.16 L368.81 199.95 L376.1 198.74 L379.33 197.53 L386.45 196.32 L391.83 195.11 L398.4 193.9 L404.25 192.7 L413.01 191.49 L415.99 190.28 L419.03 189.07 L419.86 187.86 L420.93 186.65 L422.18 185.44 L427.35 184.23 L432.02 183.02 L437.99 181.81 L444.96 180.61 L453.33 179.4 L463.2 178.19 L467.18 176.98 L469.36 175.77 L474.02 174.56 L481.2 173.35 L486.42 172.14 L489.22 170.93 L492.49 169.72 L495.86 168.52 L501.32 167.31 L507.01 166.1 L511.19 164.89 L512.66 163.68 L515.62 162.47 L518.12 161.26 L523.76 160.05 L529.12 158.84 L536.5 157.63 L542.79 156.43 L547.63 155.22 L551.47 154.01 L556.34 152.8 L562.13 151.59 L566.47 150.38 L572.93 149.17 L575.49 147.96 L579.2 146.75 L583.17 145.54 L587.87 144.33 L591.37 143.13 L594.22 141.92 L596.97 140.71 L602.18 139.5 L607.68 138.29 L611.02 137.08 L613.84 135.87 L618.65 134.66 L623.67 133.45 L629.65 132.25 L637.09 131.04 L642.46 129.83 L648.22 128.62 L654.76 127.41 L661.5 126.2 L667.31 124.99 L674.37 123.78 L681.96 122.57 L687.97 121.36 L694.4 120.16 L701.6 118.95 L708.26 117.74 L713.08 116.53 L714.08 115.32 L714.3 114.11 L714.75 112.9 L715.43 111.69 L716.96 110.48 L718.08 109.27 L720.27 108.07 L723.97 106.86 L727.48 105.65 L731.16 104.44 L736 103.23 L736 368 L62 368 Z" fill="url(#fill-starhistorysvg)"/>
-  <path d="M62 367.97 L65.55 366.76 L66.59 365.55 L71.44 364.34 L71.73 363.13 L72.12 361.92 L72.49 360.72 L72.81 359.51 L73.3 358.3 L73.93 357.09 L74.41 355.88 L74.88 354.67 L75.07 353.46 L75.25 352.25 L75.45 351.04 L75.61 349.83 L75.73 348.63 L75.83 347.42 L75.97 346.21 L76.09 345 L76.21 343.79 L76.39 342.58 L76.58 341.37 L76.67 340.16 L76.8 338.95 L76.89 337.74 L77 336.54 L77.09 335.33 L77.18 334.12 L77.3 332.91 L77.47 331.7 L77.58 330.49 L77.7 329.28 L77.87 328.07 L78.09 326.86 L78.38 325.65 L78.74 324.45 L79.18 323.24 L79.61 322.03 L79.96 320.82 L80.25 319.61 L8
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
