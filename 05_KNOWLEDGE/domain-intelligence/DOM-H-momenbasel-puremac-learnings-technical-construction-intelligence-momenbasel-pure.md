# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: momenbasel-puremac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel-puremac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T16:51:46.041Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-momenbasel-puremac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel-puremac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T16:51:46.041Z`  
> **Learning ID**: `LEARN-EVO-momenbasel-puremac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from momenbasel-puremac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/momenbasel-puremac-learnings.md`  
> **Source**: github ([https://github.com/momenbasel/PureMac](https://github.com/momenbasel/PureMac))  
> **Source Version**: `7793f32c`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T16:50:49.130Z  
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
> **Harvest Timestamp**: 2026-12-14T16:50:49.124Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `momenbasel/PureMac`
- **Description**: Free, open-source macOS cleaner. CleanMyMac alternative with zero telemetry. Native SwiftUI, scheduled auto-cleaning, Xcode/Homebrew/system cache cleanup. MIT licensed.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 8534 stars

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

### Incident Patch 1: `7793f32c` (2026-12-14)
**Commit Message**: chore: refresh star history

**File**: `assets/star-history-dark.svg` (modified, +9/-9)
```diff
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="62" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.58 366.76 L66.62 365.55 L71.51 364.37 L71.79 363.16 L72.2 361.96 L72.57 360.75 L72.88 359.57 L73.37 358.36 L74.01 357.15 L74.47 355.94 L74.98 354.73 L75.15 353.55 L75.35 352.35 L75.54 351.14 L75.71 349.93 L75.84 348.72 L75.93 347.54 L76.07 346.33 L76.19 345.12 L76.31 343.91 L76.47 342.74 L76.67 341.53 L76.77 340.32 L76.9 339.11 L77.01 337.9 L77.11 336.72 L77.2 335.51 L77.28 334.3 L77.41 333.09 L77.57 331.89 L77.69 330.71 L77.81 329.5 L77.97 328.29 L78.15 327.08 L78.45 325.9 L78.8 324.69 L79.25 323.48 L79.65 322.27 L80.06 321.07 L80.32 319.89 L80.69 318.68 L80.93 317.47 L81.4 316.26 L82.32 315.05 L82.77 313.87 L83.01 312.67 L83.47 311.46 L84 310.25 L84.73 309.07 L85.04 307.86 L85.24 306.65 L85.37 305.44 L85.48 304.23 L85.57 303.06 L85.73 301.85 L85.88 300.64 L86.01 299.43 L86.14 298.22 L86.3 297.04 L86.49 295.83 L86.68 294.62 L86.92 293.41 L87.15 292.24 L87.57 291.03 L88 289.82 L88.46 288.61 L88.85 287.4 L89.37 286.22 L90.56 285.01 L91.72 283.8 L93.08 282.6 L93.96 281.39 L95.01 280.21 L96.56 279 L98.51 277.79 L99.34 276.58 L99.87 275.4 L100.89 274.19 L101.56 272.99 L102.39 271.78 L103.07 270.57 L104.13 269.39 L106.37 268.18 L107.99 266.97 L109.84 265.76 L111.59 264.55 L112.66 263.38 L114.32 262.17 L116.52 260.96 L120.22 259.75 L123.68 258.57 L126.53 257.36 L131.98 256.15 L137.15 254.94 L139.32 253.73 L139.98 252.56 L142.12 251.35 L144.53 250.14 L147.56 248.93 L148.74 247.72 L149.92 246.54 L150.87 245.33 L152.15 244.12 L153.11 242.92 L153.92 241.74 L156.66 240.53 L161.55 239.32 L165.21 238.11 L170.25 236.9 L173.9 235.72 L177.18 234.51 L183.97 233.31 L188.71 232.1 L193.89 230.89 L197.72 229.71 L205.57 228.5 L213.88 227.29 L224.46 226.08 L232.14 224.9 L237.67 223.7 L248.38 222.49 L255.56 221.28 L265.35 220.07 L274.46 218.89 L284.09 217.68 L287.3 216.47 L294.57 215.26 L302.73 214.05 L307.96 212.88 L319.79 211.67 L327.48 210.46 L335.09 209.25 L336.11 208.07 L338.67 206.86 L341.46 205.65 L345.16 204.44 L352.38 203.24 L357.3 202.06 L365.3 200.85 L374.02 199.64 L378.82 198.43 L383.83 197.22 L390.56 196.04 L396.79 194.83 L402.22 193.63 L409.16 192.42 L416.58 191.24 L419.04 190.03 L422.07 188.82 L422.9 187.61 L424.03 186.4 L426.32 185.22 L430.74 184.02 L435.97 182.81 L442.67 181.6 L449.27 180.39 L458.54 179.21 L468.32 178 L470.63 176.79 L473.34 175.58 L478.7 174.4 L484.86 173.2 L490.35 171.99 L493.19 170.78 L496.29 169.57 L500.03 168.39 L505.95 167.18 L511.31 165.97 L514.94 164.76 L516.43 163.56 L519.5 162.38 L521.95 161.17 L527.86 159.96 L533.08 158.75 L541.4 157.57 L546.82 156.36 L551.9 155.15 L555.7 153.95 L560.56 152.74 L566.23 151.56 L570.61 150.35 L577.16 149.14 L579.66 147.93 L583.46 146.72 L587.41 145.54 L592.14 144.33 L595.67 143.13 L598.54 141.92 L601.26 140.74 L606.54 139.53 L612.09 138.32 L615.47 137.11 L618.31 135.9 L622.89 134.73 L628.15 133.52 L634.08 132.31 L641.09 131.1 L646.93 129.89 L652.59 128.71 L659.05 127.5 L666.26 126.29 L671.76 125.08 L677.46 123.91 L686.29 122.7 L692.56 121.49 L699.01 120.28 L706.23 119.07 L712.77 117.89 L718.31 116.68 L719.27 115.47 L719.56 114.26 L719.93 113.06 L720.62 111.88 L722.11 110.67 L723.24 109.46 L724.96 108.25 L728.83 107.07 L731.94 105.86 L736 104.65 L736 368 L62 368 Z" fill="url(#fill-starhistorydarksvg)"/>
-  <path d="M62 367.97 L65.58 366.76 L66.62 365.55 L71.51 364.37 L71.79 363.16 L72.2 361.96 L72.57 360.75 L72.88 359.57 L73.37 358.36 L74.01 357.15 L74.47 355.94 L74.98 354.73 L75.15 353.55 L75.35 352.35 L75.54 351.14 L75.71 349.93 L75.84 348.72 L75.93 347.54 L76.07 346.33 L76.19 345.12 L76.31 343.91 L76.47 342.74 L76.67 341.53 L76.77 340.32 L76.9 339.11 L77.01 337.9 L77.11 336.72 L77.2 335.51 L77.28 334.3 L77.41 333.09 L77.57 331.89 L77.69 330.71 L77.81 329.5 L77.97 328.29 L78.15 327.08 L78.45 325.9 L78.8 324.69 L79.25 323.48 L79.65 322.27 L80.06 321.07 L80.32 319.89 L80.69 318.68 L80.93 317.47 L81.4 316.26 L82.32 315.05 L82.77 313.87 L83.01 312.67 L83.47 311.46 L84 310.25 L84.73 309.07 L85.04 307.86 L85.24 306.65 L85.37 305.44 L85.48 304.23 L85.57 303.06 L85.73 301.85 L85.88 300.64 L86.01 299.43 L86.14 298.22 L86.3 297.04 L86.49 295.83 L86.68 294.62 L86.92 293.41 L87.15 292.24 L87.57 291.03 L88 289.82 L88.46 288.61 L88.85 287.4 L89.37 286.22 L90.56 285.01 L91.72 283.8 L93.08 282.6 L93.96 281.39 L95.01 280.21 L96.56 279 L98.51 277.79 L99.34 276.58 L99.87 275.4 L100.89 274.19 L101.56 272.99 L102.39 271.78 L103.07 270.57 L104.13 269.39 L106.37 268.18 L107.99 266.97 L109.84 265.76 L111.59 264.55 L112.66 263.38 L114.32 262.17 L116.52 260.96 L120.22 259.75 L123.68 258.57 L126.53 257.36 L131.98 256.15 L137.15 254.94 L139.32 253.73 L139.98 252.56 L142.12 251.35 L144.53 250.14 L147.56 248.93 L148.74 247.72 L149.92 246.54 L150.87 245.33 L152.15 244.12 L153.11 242.92 L153.92
```

**File**: `assets/star-history.svg` (modified, +9/-9)
```diff
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="62" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.58 366.76 L66.62 365.55 L71.51 364.37 L71.79 363.16 L72.2 361.96 L72.57 360.75 L72.88 359.57 L73.37 358.36 L74.01 357.15 L74.47 355.94 L74.98 354.73 L75.15 353.55 L75.35 352.35 L75.54 351.14 L75.71 349.93 L75.84 348.72 L75.93 347.54 L76.07 346.33 L76.19 345.12 L76.31 343.91 L76.47 342.74 L76.67 341.53 L76.77 340.32 L76.9 339.11 L77.01 337.9 L77.11 336.72 L77.2 335.51 L77.28 334.3 L77.41 333.09 L77.57 331.89 L77.69 330.71 L77.81 329.5 L77.97 328.29 L78.15 327.08 L78.45 325.9 L78.8 324.69 L79.25 323.48 L79.65 322.27 L80.06 321.07 L80.32 319.89 L80.69 318.68 L80.93 317.47 L81.4 316.26 L82.32 315.05 L82.77 313.87 L83.01 312.67 L83.47 311.46 L84 310.25 L84.73 309.07 L85.04 307.86 L85.24 306.65 L85.37 305.44 L85.48 304.23 L85.57 303.06 L85.73 301.85 L85.88 300.64 L86.01 299.43 L86.14 298.22 L86.3 297.04 L86.49 295.83 L86.68 294.62 L86.92 293.41 L87.15 292.24 L87.57 291.03 L88 289.82 L88.46 288.61 L88.85 287.4 L89.37 286.22 L90.56 285.01 L91.72 283.8 L93.08 282.6 L93.96 281.39 L95.01 280.21 L96.56 279 L98.51 277.79 L99.34 276.58 L99.87 275.4 L100.89 274.19 L101.56 272.99 L102.39 271.78 L103.07 270.57 L104.13 269.39 L106.37 268.18 L107.99 266.97 L109.84 265.76 L111.59 264.55 L112.66 263.38 L114.32 262.17 L116.52 260.96 L120.22 259.75 L123.68 258.57 L126.53 257.36 L131.98 256.15 L137.15 254.94 L139.32 253.73 L139.98 252.56 L142.12 251.35 L144.53 250.14 L147.56 248.93 L148.74 247.72 L149.92 246.54 L150.87 245.33 L152.15 244.12 L153.11 242.92 L153.92 241.74 L156.66 240.53 L161.55 239.32 L165.21 238.11 L170.25 236.9 L173.9 235.72 L177.18 234.51 L183.97 233.31 L188.71 232.1 L193.89 230.89 L197.72 229.71 L205.57 228.5 L213.88 227.29 L224.46 226.08 L232.14 224.9 L237.67 223.7 L248.38 222.49 L255.56 221.28 L265.35 220.07 L274.46 218.89 L284.09 217.68 L287.3 216.47 L294.57 215.26 L302.73 214.05 L307.96 212.88 L319.79 211.67 L327.48 210.46 L335.09 209.25 L336.11 208.07 L338.67 206.86 L341.46 205.65 L345.16 204.44 L352.38 203.24 L357.3 202.06 L365.3 200.85 L374.02 199.64 L378.82 198.43 L383.83 197.22 L390.56 196.04 L396.79 194.83 L402.22 193.63 L409.16 192.42 L416.58 191.24 L419.04 190.03 L422.07 188.82 L422.9 187.61 L424.03 186.4 L426.32 185.22 L430.74 184.02 L435.97 182.81 L442.67 181.6 L449.27 180.39 L458.54 179.21 L468.32 178 L470.63 176.79 L473.34 175.58 L478.7 174.4 L484.86 173.2 L490.35 171.99 L493.19 170.78 L496.29 169.57 L500.03 168.39 L505.95 167.18 L511.31 165.97 L514.94 164.76 L516.43 163.56 L519.5 162.38 L521.95 161.17 L527.86 159.96 L533.08 158.75 L541.4 157.57 L546.82 156.36 L551.9 155.15 L555.7 153.95 L560.56 152.74 L566.23 151.56 L570.61 150.35 L577.16 149.14 L579.66 147.93 L583.46 146.72 L587.41 145.54 L592.14 144.33 L595.67 143.13 L598.54 141.92 L601.26 140.74 L606.54 139.53 L612.09 138.32 L615.47 137.11 L618.31 135.9 L622.89 134.73 L628.15 133.52 L634.08 132.31 L641.09 131.1 L646.93 129.89 L652.59 128.71 L659.05 127.5 L666.26 126.29 L671.76 125.08 L677.46 123.91 L686.29 122.7 L692.56 121.49 L699.01 120.28 L706.23 119.07 L712.77 117.89 L718.31 116.68 L719.27 115.47 L719.56 114.26 L719.93 113.06 L720.62 111.88 L722.11 110.67 L723.24 109.46 L724.96 108.25 L728.83 107.07 L731.94 105.86 L736 104.65 L736 368 L62 368 Z" fill="url(#fill-starhistorysvg)"/>
-  <path d="M62 367.97 L65.58 366.76 L66.62 365.55 L71.51 364.37 L71.79 363.16 L72.2 361.96 L72.57 360.75 L72.88 359.57 L73.37 358.36 L74.01 357.15 L74.47 355.94 L74.98 354.73 L75.15 353.55 L75.35 352.35 L75.54 351.14 L75.71 349.93 L75.84 348.72 L75.93 347.54 L76.07 346.33 L76.19 345.12 L76.31 343.91 L76.47 342.74 L76.67 341.53 L76.77 340.32 L76.9 339.11 L77.01 337.9 L77.11 336.72 L77.2 335.51 L77.28 334.3 L77.41 333.09 L77.57 331.89 L77.69 330.71 L77.81 329.5 L77.97 328.29 L78.15 327.08 L78.45 325.9 L78.8 324.69 L79.25 323.48 L79.65 322.27 L80.06 321.07 L80.32 319.89 L80.69 318.68 L80.93 317.47 L81.4 316.26 L82.32 315.05 L82.77 313.87 L83.01 312.67 L83.47 311.46 L84 310.25 L84.73 309.07 L85.04 307.86 L85.24 306.65 L85.37 305.44 L85.48 304.23 L85.57 303.06 L85.73 301.85 L85.88 300.64 L86.01 299.43 L86.14 298.22 L86.3 297.04 L86.49 295.83 L86.68 294.62 L86.92 293.41 L87.15 292.24 L87.57 291.03 L88 289.82 L88.46 288.61 L88.85 287.4 L89.37 286.22 L90.56 285.01 L91.72 283.8 L93.08 282.6 L93.96 281.39 L95.01 280.21 L96.56 279 L98.51 277.79 L99.34 276.58 L99.87 275.4 L100.89 274.19 L101.56 272.99 L102.39 271.78 L103.07 270.57 L104.13 269.39 L106.37 268.18 L107.99 266.97 L109.84 265.76 L111.59 264.55 L112.66 263.38 L114.32 262.17 L116.52 260.96 L120.22 259.75 L123.68 258.57 L126.53 257.36 L131.98 256.15 L137.15 254.94 L139.32 253.73 L139.98 252.56 L142.12 251.35 L144.53 250.14 L147.56 248.93 L148.74 247.72 L149.92 246.54 L150.87 245.33 L152.15 244.12 L153.11 242.92 L153.92 241
```

---

### Incident Patch 2: `358377cb` (2026-12-13)
**Commit Message**: chore: refresh star history

**File**: `assets/star-history-dark.svg` (modified, +9/-9)
```diff
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#21262d" stroke-width="1"/>
   <text x="52" y="62" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.6 366.76 L66.63 365.58 L71.55 364.37 L71.83 363.16 L72.23 361.99 L72.6 360.78 L72.92 359.57 L73.42 358.39 L74.05 357.18 L74.52 355.97 L75.02 354.79 L75.2 353.59 L75.39 352.38 L75.59 351.2 L75.75 349.99 L75.89 348.78 L75.98 347.6 L76.12 346.39 L76.23 345.18 L76.37 343.98 L76.52 342.8 L76.72 341.59 L76.83 340.38 L76.95 339.2 L77.06 337.99 L77.16 336.78 L77.26 335.61 L77.34 334.4 L77.46 333.19 L77.61 332.01 L77.74 330.8 L77.86 329.59 L78 328.41 L78.2 327.2 L78.51 326 L78.84 324.82 L79.28 323.61 L79.67 322.4 L80.08 321.22 L80.39 320.01 L80.74 318.8 L80.99 317.63 L81.36 316.42 L82.34 315.21 L82.84 314.03 L83.08 312.82 L83.48 311.61 L83.95 310.43 L84.77 309.22 L85.12 308.02 L85.3 306.84 L85.46 305.63 L85.55 304.42 L85.65 303.24 L85.81 302.03 L85.96 300.82 L86.09 299.61 L86.2 298.44 L86.38 297.23 L86.56 296.02 L86.76 294.84 L86.99 293.63 L87.22 292.42 L87.59 291.24 L88.01 290.03 L88.49 288.83 L88.82 287.65 L89.28 286.44 L90.27 285.23 L91.67 284.05 L92.99 282.84 L93.91 281.63 L94.83 280.46 L96.44 279.25 L97.89 278.04 L99.44 276.86 L99.92 275.65 L100.7 274.44 L101.55 273.26 L102.29 272.06 L102.95 270.85 L104.12 269.67 L105.58 268.46 L107.99 267.25 L109.55 266.07 L111.02 264.86 L112.68 263.65 L113.57 262.48 L115.8 261.27 L119.12 260.06 L122.77 258.88 L126.2 257.67 L129.95 256.46 L136.47 255.25 L139.57 254.08 L140.18 252.87 L141.79 251.66 L143.49 250.48 L146.36 249.27 L148.96 248.06 L149.97 246.88 L151.04 245.67 L152.38 244.46 L153.28 243.29 L154 242.08 L155.82 240.87 L160.46 239.69 L164.54 238.48 L168.44 237.27 L173.6 236.1 L176.24 234.89 L182.9 233.68 L187.27 232.5 L193.46 231.29 L196.75 230.08 L202.71 228.9 L211.59 227.69 L221.61 226.49 L230.34 225.31 L236.23 224.1 L245.78 222.89 L254.31 221.71 L263.3 220.5 L272.23 219.29 L281.59 218.12 L287.73 216.91 L291.7 215.7 L301.45 214.49 L308 213.31 L316.48 212.1 L325.48 210.89 L334.54 209.71 L336.77 208.51 L338.42 207.3 L341.79 206.12 L344.73 204.91 L350.59 203.7 L357.18 202.52 L363.39 201.31 L370.85 200.1 L379.75 198.93 L382.56 197.72 L389.28 196.51 L394.44 195.33 L401.65 194.12 L407.75 192.91 L415.9 191.73 L419.6 190.53 L422.57 189.32 L424.07 188.14 L424.9 186.93 L426.12 185.72 L430.27 184.54 L435.15 183.33 L440.82 182.12 L447.3 180.95 L456.08 179.74 L463.81 178.53 L471.77 177.35 L473.05 176.14 L477.37 174.93 L483.95 173.75 L489.05 172.55 L493.63 171.34 L496.85 170.13 L499.97 168.95 L504.98 167.74 L510.93 166.53 L516.54 165.35 L517.31 164.14 L519.91 162.94 L522.18 161.76 L526.17 160.55 L532.05 159.34 L537.73 158.16 L546.58 156.95 L551.03 155.74 L555.16 154.57 L560.35 153.36 L566.19 152.15 L570.34 150.97 L574.96 149.76 L580.53 148.55 L583.66 147.37 L587.41 146.16 L591.58 144.95 L595.41 143.78 L600.24 142.57 L601.53 141.36 L605.91 140.18 L611.17 138.97 L616.66 137.76 L618.88 136.58 L622.94 135.38 L627.02 134.17 L632.55 132.99 L639.45 131.78 L646.53 130.57 L652.36 129.39 L657.61 128.18 L665.48 126.98 L670.98 125.77 L676.49 124.59 L683.98 123.38 L690.55 122.17 L697.08 120.99 L704.02 119.78 L711.34 118.57 L717.81 117.4 L721.45 116.19 L722.15 114.98 L722.42 113.8 L722.85 112.59 L723.71 111.38 L725.11 110.2 L726.22 109 L728.87 107.79 L733.11 106.61 L736 105.4 L736 368 L62 368 Z" fill="url(#fill-starhistorydarksvg)"/>
-  <path d="M62 367.97 L65.6 366.76 L66.63 365.58 L71.55 364.37 L71.83 363.16 L72.23 361.99 L72.6 360.78 L72.92 359.57 L73.42 358.39 L74.05 357.18 L74.52 355.97 L75.02 354.79 L75.2 353.59 L75.39 352.38 L75.59 351.2 L75.75 349.99 L75.89 348.78 L75.98 347.6 L76.12 346.39 L76.23 345.18 L76.37 343.98 L76.52 342.8 L76.72 341.59 L76.83 340.38 L76.95 339.2 L77.06 337.99 L77.16 336.78 L77.26 335.61 L77.34 334.4 L77.46 333.19 L77.61 332.01 L77.74 330.8 L77.86 329.59 L78 328.41 L78.2 327.2 L78.51 326 L78.84 324.82 L79.28 323.61 L79.67 322.4 L80.08 321.22 L80.39 320.01 L80.74 318.8 L80.99 317.63 L81.36 316.42 L82.34 315.21 L82.84 314.03 L83.08 312.82 L83.48 311.61 L83.95 310.43 L84.77 309.22 L85.12 308.02 L85.3 306.84 L85.46 305.63 L85.55 304.42 L85.65 303.24 L85.81 302.03 L85.96 300.82 L86.09 299.61 L86.2 298.44 L86.38 297.23 L86.56 296.02 L86.76 294.84 L86.99 293.63 L87.22 292.42 L87.59 291.24 L88.01 290.03 L88.49 288.83 L88.82 287.65 L89.28 286.44 L90.27 285.23 L91.67 284.05 L92.99 282.84 L93.91 281.63 L94.83 280.46 L96.44 279.25 L97.89 278.04 L99.44 276.86 L99.92 275.65 L100.7 274.44 L101.55 273.26 L102.29 272.06 L102.95 270.85 L104.12 269.67 L105.58 268.46 L107.99 267.25 L109.55 266.07 L111.02 264.86 L112.68 263.65 L113.57 262.48 L115.8 261.27 L119.12 260.06 L122.77 258.88 L126.2 257.67 L129.95 256.46 L136.47 255.25 L139.57 254.08 L140.18 252.87 L141.79 251.66 L143.49 250.48 L146.36 249.27 L148.96 248.06 L149.97 246.88 L151.04 245.67 L152.38 244.46 L153.28 243.29 L154 242.08 L1
```

**File**: `assets/star-history.svg` (modified, +9/-9)
```diff
@@ -23,15 +23,15 @@
   <line x1="62" y1="58" x2="736" y2="58" stroke="#e6eaef" stroke-width="1"/>
   <text x="52" y="62" fill="#59636e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="11" text-anchor="end">10k</text>
 
-  <path d="M62 367.97 L65.6 366.76 L66.63 365.58 L71.55 364.37 L71.83 363.16 L72.23 361.99 L72.6 360.78 L72.92 359.57 L73.42 358.39 L74.05 357.18 L74.52 355.97 L75.02 354.79 L75.2 353.59 L75.39 352.38 L75.59 351.2 L75.75 349.99 L75.89 348.78 L75.98 347.6 L76.12 346.39 L76.23 345.18 L76.37 343.98 L76.52 342.8 L76.72 341.59 L76.83 340.38 L76.95 339.2 L77.06 337.99 L77.16 336.78 L77.26 335.61 L77.34 334.4 L77.46 333.19 L77.61 332.01 L77.74 330.8 L77.86 329.59 L78 328.41 L78.2 327.2 L78.51 326 L78.84 324.82 L79.28 323.61 L79.67 322.4 L80.08 321.22 L80.39 320.01 L80.74 318.8 L80.99 317.63 L81.36 316.42 L82.34 315.21 L82.84 314.03 L83.08 312.82 L83.48 311.61 L83.95 310.43 L84.77 309.22 L85.12 308.02 L85.3 306.84 L85.46 305.63 L85.55 304.42 L85.65 303.24 L85.81 302.03 L85.96 300.82 L86.09 299.61 L86.2 298.44 L86.38 297.23 L86.56 296.02 L86.76 294.84 L86.99 293.63 L87.22 292.42 L87.59 291.24 L88.01 290.03 L88.49 288.83 L88.82 287.65 L89.28 286.44 L90.27 285.23 L91.67 284.05 L92.99 282.84 L93.91 281.63 L94.83 280.46 L96.44 279.25 L97.89 278.04 L99.44 276.86 L99.92 275.65 L100.7 274.44 L101.55 273.26 L102.29 272.06 L102.95 270.85 L104.12 269.67 L105.58 268.46 L107.99 267.25 L109.55 266.07 L111.02 264.86 L112.68 263.65 L113.57 262.48 L115.8 261.27 L119.12 260.06 L122.77 258.88 L126.2 257.67 L129.95 256.46 L136.47 255.25 L139.57 254.08 L140.18 252.87 L141.79 251.66 L143.49 250.48 L146.36 249.27 L148.96 248.06 L149.97 246.88 L151.04 245.67 L152.38 244.46 L153.28 243.29 L154 242.08 L155.82 240.87 L160.46 239.69 L164.54 238.48 L168.44 237.27 L173.6 236.1 L176.24 234.89 L182.9 233.68 L187.27 232.5 L193.46 231.29 L196.75 230.08 L202.71 228.9 L211.59 227.69 L221.61 226.49 L230.34 225.31 L236.23 224.1 L245.78 222.89 L254.31 221.71 L263.3 220.5 L272.23 219.29 L281.59 218.12 L287.73 216.91 L291.7 215.7 L301.45 214.49 L308 213.31 L316.48 212.1 L325.48 210.89 L334.54 209.71 L336.77 208.51 L338.42 207.3 L341.79 206.12 L344.73 204.91 L350.59 203.7 L357.18 202.52 L363.39 201.31 L370.85 200.1 L379.75 198.93 L382.56 197.72 L389.28 196.51 L394.44 195.33 L401.65 194.12 L407.75 192.91 L415.9 191.73 L419.6 190.53 L422.57 189.32 L424.07 188.14 L424.9 186.93 L426.12 185.72 L430.27 184.54 L435.15 183.33 L440.82 182.12 L447.3 180.95 L456.08 179.74 L463.81 178.53 L471.77 177.35 L473.05 176.14 L477.37 174.93 L483.95 173.75 L489.05 172.55 L493.63 171.34 L496.85 170.13 L499.97 168.95 L504.98 167.74 L510.93 166.53 L516.54 165.35 L517.31 164.14 L519.91 162.94 L522.18 161.76 L526.17 160.55 L532.05 159.34 L537.73 158.16 L546.58 156.95 L551.03 155.74 L555.16 154.57 L560.35 153.36 L566.19 152.15 L570.34 150.97 L574.96 149.76 L580.53 148.55 L583.66 147.37 L587.41 146.16 L591.58 144.95 L595.41 143.78 L600.24 142.57 L601.53 141.36 L605.91 140.18 L611.17 138.97 L616.66 137.76 L618.88 136.58 L622.94 135.38 L627.02 134.17 L632.55 132.99 L639.45 131.78 L646.53 130.57 L652.36 129.39 L657.61 128.18 L665.48 126.98 L670.98 125.77 L676.49 124.59 L683.98 123.38 L690.55 122.17 L697.08 120.99 L704.02 119.78 L711.34 118.57 L717.81 117.4 L721.45 116.19 L722.15 114.98 L722.42 113.8 L722.85 112.59 L723.71 111.38 L725.11 110.2 L726.22 109 L728.87 107.79 L733.11 106.61 L736 105.4 L736 368 L62 368 Z" fill="url(#fill-starhistorysvg)"/>
-  <path d="M62 367.97 L65.6 366.76 L66.63 365.58 L71.55 364.37 L71.83 363.16 L72.23 361.99 L72.6 360.78 L72.92 359.57 L73.42 358.39 L74.05 357.18 L74.52 355.97 L75.02 354.79 L75.2 353.59 L75.39 352.38 L75.59 351.2 L75.75 349.99 L75.89 348.78 L75.98 347.6 L76.12 346.39 L76.23 345.18 L76.37 343.98 L76.52 342.8 L76.72 341.59 L76.83 340.38 L76.95 339.2 L77.06 337.99 L77.16 336.78 L77.26 335.61 L77.34 334.4 L77.46 333.19 L77.61 332.01 L77.74 330.8 L77.86 329.59 L78 328.41 L78.2 327.2 L78.51 326 L78.84 324.82 L79.28 323.61 L79.67 322.4 L80.08 321.22 L80.39 320.01 L80.74 318.8 L80.99 317.63 L81.36 316.42 L82.34 315.21 L82.84 314.03 L83.08 312.82 L83.48 311.61 L83.95 310.43 L84.77 309.22 L85.12 308.02 L85.3 306.84 L85.46 305.63 L85.55 304.42 L85.65 303.24 L85.81 302.03 L85.96 300.82 L86.09 299.61 L86.2 298.44 L86.38 297.23 L86.56 296.02 L86.76 294.84 L86.99 293.63 L87.22 292.42 L87.59 291.24 L88.01 290.03 L88.49 288.83 L88.82 287.65 L89.28 286.44 L90.27 285.23 L91.67 284.05 L92.99 282.84 L93.91 281.63 L94.83 280.46 L96.44 279.25 L97.89 278.04 L99.44 276.86 L99.92 275.65 L100.7 274.44 L101.55 273.26 L102.29 272.06 L102.95 270.85 L104.12 269.67 L105.58 268.46 L107.99 267.25 L109.55 266.07 L111.02 264.86 L112.68 263.65 L113.57 262.48 L115.8 261.27 L119.12 260.06 L122.77 258.88 L126.2 257.67 L129.95 256.46 L136.47 255.25 L139.57 254.08 L140.18 252.87 L141.79 251.66 L143.49 250.48 L146.36 249.27 L148.96 248.06 L149.97 246.88 L151.04 245.67 L152.38 244.46 L153.28 243.29 L154 242.08 L155.8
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
