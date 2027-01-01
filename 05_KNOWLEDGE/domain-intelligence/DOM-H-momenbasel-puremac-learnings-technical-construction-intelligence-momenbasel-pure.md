# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: momenbasel-puremac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel-puremac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T08:16:08.741Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-momenbasel-puremac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel-puremac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T08:16:08.741Z`  
> **Learning ID**: `LEARN-EVO-momenbasel-puremac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from momenbasel-puremac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/momenbasel-puremac-learnings.md`  
> **Source**: github ([https://github.com/momenbasel/PureMac](https://github.com/momenbasel/PureMac))  
> **Source Version**: `fb8fbc4e`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2027-01-01T08:15:16.677Z  
> **Learning ID**: `learn-github-momenbasel-puremac`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): momenbasel/PureMac

---

## 1. Executive Forensic Architecture & System Mechanics

`PureMac` is a native macOS system utility and maintenance framework engineered in Swift and SwiftUI. Unlike high-level script-based cleaners or wrapper apps that invoke unverified shell scripts (`rm -rf`), PureMac directly interfaces with low-level POSIX and Darwin system primitives (`lstat`, `getattrlist`, `listxattr`, `copyfile`, `APFS clone identification`) to inspect, measure, thin, and reclaim storage allocations across the root and user filesystems.

```
                                  [ User Interface (SwiftUI) / CLI Interface ]
                                                       │
                                                       ▼
                                            [ ScanEngine / CLI Handler ]
                                                       │
               ┌───────────────────────────────┬───────┴───────────────────────────────┬──────────────────────────────┐
               ▼                               ▼                                       ▼                              ▼
      [ AppPathFinder ]               [ DevToolCaches ]                      [ FileSizeCalculator ]        [ SimulatorRuntimeSupport ]
    (Orphan & Bundle scan)          (Root matching & env)                  (stat/lstat/getattrlist)         (simctl json / xcrun guard)
               │                               │                                       │                              │
               └───────────────────────────────┼───────────────────────────────────────┼──────────────────────────────┘
                                               ▼
                                      [ Safety Interceptors ]
                 ┌─────────────────────────────┼─────────────────────────────┐
                 ▼                             ▼                             ▼
       [ ProviderPaths ]            [ OrphanSafetyPolicy ]          [ FileProtection ]
    (iCloud/CloudStorage denylist) (Volatile whitelist check)      (SIP / Rootless / Immutable)
                                               │
                                               ▼
                                    [ CleaningEngine (Actor) ]
                                               │
               ┌───────────────────────────────┼───────────────────────────────┐
               ▼                               ▼                               ▼
       [ BinaryThinner ]            [ External Tool Invoker ]       [ Tracked Trash / Unlink ]
    (lipo / staged ad-hoc sign)       (uv / go / gradle lock)        (Checked identity & locks)
```

### Subsystem Boundaries & Invariant Contracts

1. **Safety Interception Layer (`ProviderPaths`, `OrphanSafetyPolicy`, `FileProtection`)**:
   - `ProviderPaths`: Enforces a hard exclusion boundary around `FileProvider.framework` domain trees (`~/Library/Mobile Documents`, `~/Library/CloudStorage`, `com~apple~*` directory tokens). Direct POSIX `unlink` inside these structures breaks the invariant state between the on-disk directory and the provider daemons (`bird`, `fileproviderd`), causing permanent metadata desynchronization and cascading I/O timeouts.
   - `OrphanSafetyPolicy`: Restricts orphan candidate targeting strictly to volatile data directories (`~/Library/Caches`, `~/Library/Logs`, etc.) using prefix containment with trailing path delimiters, blocking preference plists and system launch agents.
   - `FileProtection`: Traverses Darwin BSD file flags (`SF_RESTRICTED`, `SF_IMMUTABLE`, `UF_IMMUTABLE`) and extended attributes (`com.apple.rootless`) via `lstat` and `listxattr` using `XATTR_NOFOLLOW`. It halts deletion attempts on System Integrity Protection (SIP) locked structures prior to syscall execution.

2. **Accurate Storage Accounting Engine (`FileSizeCalculator`, `FileAllocation`)**:
   - Rejects simplistic `URLResourceValues.totalFileAllocatedSize` (which fails recursion and returns only directory inode sizes of 96–1024 bytes) and raw file sizes (`st_size`).
   - Implements APFS deduplication accounting via `getattrlist(2)` parsing `ATTR_CMNEXT_CLONEID` and `ATTR_CMNEXT_EXT_FLAGS` (`EF_MAY_SHARE_BLOCKS`), coupled with `stat.st_nlink` hard-link identity sets (`dev_t`, `ino_t`). This prevents calculating multiply-referenced or cloned blocks multiple times.
   - Accurately detects `SF_DATALESS` inodes to prevent triggering involuntary cloud hydration/download faults during storage estimation.

3. **Execution & Mutative Engine (`CleaningEngine`, `BinaryThinner`, `DevToolCaches`)**:
   - Encapsulated within a Swift `actor` isolation domain to guarantee serial mutations of disk state per cleaning session.
   - Employs two-phase identity verification (`checkedIdentityResult`): verifies modified timestamps, inode numbers, and sizing before executing mutations to eliminate Time-of-Check to Time-of-Use (TOCTOU) file replacement race conditions.
   - Implements transactional recovery via `TrackedTrashMove` and workspace lifecycle locks (`XcodeBuildMCPDerivedDataSupport`).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. FileProvider Framework Boundary Invariant
**RULE**:
Filesystem cleaning or traversal engines MUST NOT delete, unlink, move, or rename paths located inside Apple `FileProvider.framework` managed domains (`~/Library/Mobile Documents`, `~/Library/CloudStorage`, or any path component containing `com~apple~`) using standard POSIX filesystem calls (`unlink`, `remove`, `rmdir`). All path resolutions MUST resolve symlinks across all representations of `$HOME` prior to evaluation.

**WHY**:
Cloud sync daemons (`bird`, `cloudd`, `fileproviderd`) maintain an SQLite database tracking the synchronized inode state, content ETags, and metadata snapshots. Standard POSIX `unlink` bypasses the FileProvider VFS plugin hooks. This breaks file provider consistency assertions (e.g., `is_on_disk_but_not_in_FS_Snapshot`), triggering continuous reconciliation loops in `fileproviderd` and degrading Finder file copies from microsecond operations to 10–30 second timeouts per file.

**WHEN TO APPLY**:
Any application, cleanup agent, CLI tool, or daemon running on macOS that inspects or mutates user directories (`~/Library`, `~/Documents`, `~/Desktop`, or temporary caches).

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import Foundation

public enum CloudProviderGuard {
    /// Resolves canonical and symlinked forms of home directory to evaluate
    /// against provider-owned paths.
    public static func isProviderManaged(
        path: String,
        home: URL = FileManager.default.homeDirectoryForCurrentUser
    ) -> Bool {
        let rawStandardized = (path as NSString).standardizingPath
        let resolvedPath = URL(fileURLWithPath: path).resolvingSymlinksInPath().path

        // Check for cloud provider domain markers anywhere in candidate path
        if rawStandardized.contains("com~apple~") || resolvedPath.contains("com~apple~") {
            return true
        }

        // Canonical forms of home to catch aliased paths
        let homeResolved = home.resolvingSymlinksInPath()
        let homeVariants = Set([
            home.standardizedFileURL.path,
            homeResolved.path,
            homeResolved.standardizedFileURL.path
        ])

        let relativeDenyList = [
            "/Library/Mobile Documents",
            "/Library/CloudStorage",
            "/Library/Application Support/FileProvider",
            "/Library/Application Support/CloudDocs",
            "/Library/Daemon Containers",
            "/Library/Caches/CloudKit",
            "/Library/Caches/com.apple.bird",
            "/Library/Caches/com.apple.cloudkit",
            "/Library/Caches/com.apple.cloudd",
            "/Library/Caches/com.apple.FileProvider"
        ]

        for baseHome in homeVariants {
            for restrictedRel in relativeDenyList {
                let restrictedAbsolute = baseHome + restrictedRel
                for candidate in [rawStandardized, resolvedPath] {
                    if candidate == restrictedAbsolute || candidate.hasPrefix(restrictedAbsolute + "/") {
                        return true
                    }
                }
            }
        }

        return false
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// CRITICAL DEFECT: Using naive string prefix matching against non-canonical home path.
// If Desktop sync is enabled, ~/Desktop is a symlink to ~/Library/Mobile Documents/com~apple~CloudDocs/Desktop.
// This naive check deletes live iCloud files directly through POSIX, corrupting cloud metadata.
func unsafeDeleteCache(at path: String) throws {
    if !path.contains("Mobile Documents") { // BYPASSES SYMLINKS & CloudStorage!
        try FileManager.default.removeItem(atPath: path)
    }
}
```

**VERIFICATION METHOD**:
Verify using an automated XCTest asserting that symlinked and raw paths resolve as provider-owned:
```swift
func testProviderPathInterception() {
    let home = FileManager.default.homeDirectoryForCurrentUser.path
    let fakeCloudPath = "\(home)/Library/Mobile Documents/com~apple~CloudDocs/test_file.dat"
    XCTAssertTrue(CloudProviderGuard.isProviderManaged(path: fakeCloudPath))
    
    let cachePath = "\(home)/Library/Caches/com.apple.bird/db"
    XCTAssertTrue(CloudProviderGuard.isProviderManaged(path: cachePath))
}
```

---

### 2. APFS Clone & Deduplication Aware Size Calculation
**RULE**:
Filesystem size calculations and dry-run deletion assessments on APFS filesystems MUST account for hard-links (`st_nlink > 1`) AND copy-on-write clones (`getattrlist` `EF_MAY_SHARE_BLOCKS`) while filtering out dataless fault files (`SF_DATALESS`). Tools MUST NOT calculate reclaimable space via simple summation of `st_size` or non-recursive directory `stat.st_blocks`.

**WHY**:
1. APFS employs block-level Copy-on-Write (CoW). Two 10GB files sharing 9.9GB of cloned extents will appear as 20GB if measured via `st_size` or individual `st_blocks`. Deleting one file reclaims only 100MB, reporting inaccurate metrics to users and automated orchestrators.
2. Inodes bearing `SF_DATALESS` flag reside in cloud/remote tiers; reading their attributes or contents can trigger hydration over the network, causing unexpected disk exhaustion and network latency spikes.

**WHEN TO APPLY**:
Storage calculators, file-tree scanners, disk visualizers, and uninstallation engines running on APFS (macOS 10.13+ or iOS 11+).

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import Darwin
import Foundation

public struct APFSMeter {
    public struct FileIdentity: Hashable {
        let device: dev_t
        let inode: UInt64
    }

    public final class SpaceLedger {
        private var seenHardLinks: Set<FileIdentity> = []
        private var seenCloneGroups: Set<UInt64> = []

        public init() {}

        public func calculateReclaimableBytes(path: UnsafePointer<CChar>) -> Int64 {
            var info = stat()
            guard lstat(path, &info) == 0 else { return 0 }

            // Guard against remote/cloud dataless files
            if (info.st_flags & UInt32(SF_DATALESS)) != 0 {
                return 0
            }

            guard (info.st_mode & S_IFMT) == S_IFREG else {
                return 0
            }

            let physicalAllocatedBytes = max(0, Int64(info.st_blocks)) * 512

            // Hard link deduplication
            if info.st_nlink > 1 {
                let id = FileIdentity(device: info.st_dev, inode: info.st_ino)
                if !seenHardLinks.insert(id).inserted {
                    return 0 // Blocks already accounted for in prior link
                }
            }

            // APFS Clone Extents check
            if physicalAllocatedBytes > 0, let cloneInfo = fetchCloneInfo(path: path) {
                if !seenCloneGroups.insert(cloneInfo.cloneID).inserted {
                    // Shared extent already counted; only count unique delta blocks
                    return max(0, physicalAllocatedBytes - cloneInfo.sharedBytes)
                }
            }

            return physicalAllocatedBytes
        }

        private func fetchCloneInfo(path: UnsafePointer<CChar>) -> (cloneID: UInt64, sharedBytes: Int64)? {
            var attributes = attrlist()
            attributes.bitmapcount = UInt16(ATTR_BIT_MAP_COUNT)
            attributes.fileattr = attrgroup_t(ATTR_FILE_DATAALLOCSIZE)
            attributes.forkattr = attrgroup_t(ATTR_CMNEXT_CLONEID | ATTR_CMNEXT_EXT_FLAGS)

            return withUnsafeTemporaryAllocation(of: UInt32.self, capacity: 7) { storage in
                let buffer = UnsafeMutableRawBufferPointer(storage)
                let status = getattrlist(
                    path,
                    &attributes,
                    buffer.baseAddress,
                    buffer.count,
                    UInt32(FSOPT_NOFOLLOW | FSOPT_ATTR_CMN_EXTENDED)
                )
                guard status == 0, storage[0] == UInt32(buffer.count) else { return nil }

                let dataBytes = buffer.loadUnaligned(fromByteOffset: 4, as: Int64.self)
                let cloneID = buffer.loadUnaligned(fromByteOffset: 12, as: UInt64.self)
                let flags = buffer.loadUnaligned(fromByteOffset: 20, as: UInt64.self)

                guard dataBytes > 0, cloneID != 0, (flags & UInt64(EF_MAY_SHARE_BLOCKS)) != 0 else {
                    return nil
                }
                return (cloneID, dataBytes)
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// CRITICAL DEFECT: Using URLResourceValues totalFileAllocatedSize or st_size.
// 1. Returns only inode size (~96 bytes) for directory paths.
// 2. Multi-counts APFS cloned blocks by orders of magnitude.
func computeDirectorySizeUnsafe(url: URL) -> Int64 {
    let values = try? url.resourceValues(forKeys: [.totalFileAllocatedSizeKey])
    return Int64(values?.totalFileAllocatedSize ?? 0) // FAILS TO RECURSE & IGNORES CLONES
}
```

**VERIFICATION METHOD**:
Execute an APFS clone test via `clonefile(2)` in a temporary directory, and confirm the ledger returns zero additional reclaimable bytes for identical clones:
```swift
func testAPFSCloneDeduplication() throws {
    let tempDir = FileManager.default.temporaryDirectory.appendingPathComponent(UUID().uuidString)
    try FileManager.default.createDirectory(at: tempDir, withIntermediateDirectories: true)
    defer { try? FileManager.default.removeItem(at: tempDir) }

    let fileA = tempDir.appendingPathComponent("fileA.bin")
    let fileB = tempDir.appendingPathComponent("fileB.bin")
    let data = Data(repeating: 0xAA, count: 1024 * 1024 * 10) // 10MB
    try data.write(to: fileA)

    // Create an APFS clone
    XCTAssertEqual(clonefile(fileA.path, fileB.path, 0), 0)

    let ledger = APFSMeter.SpaceLedger()
    let sizeA = fileA.path.withCString { ledger.calculateReclaimableBytes(path: $0) }
    let sizeB = fileB.path.withCString { ledger.calculateReclaimableBytes(path: $0) }

    XCTAssertGreaterThan(sizeA, 0)
    XCTAssertEqual(sizeB, 0, "Cloned file extents must not double-count reclaimable storage")
}
```

---

### 3. Subprocess Binary Pre-Flight & Shim Interception Rule
**RULE**:
Before invoking command-line tools that act as dynamic system shims (such as `/usr/bin/xcrun`), the calling process MUST explicitly verify developer tool availability via `xcode-select -p` (or checking receipt states). A program MUST NOT execute `/usr/bin/xcrun` directly without an availability pre-flight.

**WHY**:
`/usr/bin/xcrun` is an OS-level trampoline shim present on all default macOS installations even when Xcode and the Command Line Tools are absent. When invoked without developer directories configured, `/usr/bin/xcrun` intercepts execution, spawns an out-of-process GUI dialog via `CoreServices` prompting the user to install developer tools, blocks standard streams, and halts headless automation or CLI processes indefinitely.

**WHEN TO APPLY**:
Any automated agent, backend runner, CLI executable, or GUI utility dynamically checking developer environments (`simctl`, `clang`, `git`, `swift`, `lipo`) on Darwin systems.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import Foundation

public enum ToolShimPreflight {
    private static let xcodeSelectPath = "/usr/bin/xcode-select"

    /// Checks if a valid Developer Directory exists before invoking xcrun shim
    public static func isDeveloperEnvironmentConfigured() -> Bool {
        let task = Process()
        task.executableURL = URL(fileURLWithPath: xcodeSelectPath)
        task.arguments = ["-p"]
        task.standardOutput = Pipe()
        task.standardError = Pipe()

        do {
            try task.run()
            task.waitUntilExit()
            return task.terminationStatus == 0
        } catch {
            return false
        }
    }

    public static func safeXcrunExec(arguments: [String]) -> (status: Int32, stdout: String, stderr: String)? {
        guard isDeveloperEnvironmentConfigured() else {
            // Abort early without triggering the system prompt dialog
            return nil
        }

        let task = Process()
        task.executableURL = URL(fileURLWithPath: "/usr/bin/xcrun")
        task.arguments = arguments
        let outPipe = Pipe()
        let errPipe = Pipe()
        task.standardOutput = outPipe
        task.standardError = errPipe

        do {
            try task.run()
            let outData = outPipe.fileHandleForReading.readDataToEndOfFile()
            let errData = errPipe.fileHandleForReading.readDataToEndOfFile()
            task.waitUntilExit()
            return (
                task.terminationStatus,
                String(data: outData, encoding: .utf8) ?? "",
                String(data: errData, encoding: .utf8) ?? ""
            )
        } catch {
            return (-1, "", error.localizedDescription)
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// CRITICAL DEFECT: Calling xcrun blindly triggers OS alert dialog when CLT is missing.
// This freezes headless execution loops or pops unwanted modal dialogs on user machines.
func listSimulatorsUnsafe() -> String {
    let task = Process()
    task.executableURL = URL(fileURLWithPath: "/usr/bin/xcrun")
    task.arguments = ["simctl", "list"]
    try? task.run() // TRIGGERS INSTALLATION DIALOG
    task.waitUntilExit()
    return ""
}
```

**VERIFICATION METHOD**:
Execute an integration test with an invalid developer path or mock `xcode-select` returning non-zero, ensuring `xcrun` is never spawned.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: iCloud Drive File Provider Metadata Desynchronization & Finder Freezes (BUG-PUREMAC-01)
- **Context**: `PureMac/Logic/Utilities/ProviderPaths.swift` & `PureMac/Services/CleaningEngine.swift` (Triggered via Issue #142).
- **What Was Expected**: Cleaning engine removes stale application caches without affecting cloud synchronization engines or slowing standard Finder local operations.
- **What Actually Happened**: After standard cleanup, local copy operations from iCloud Drive to local directories degraded from instantaneous memory copies to 9–23 seconds per small directory. Apple’s `fileproviderctl check` reported hundreds of broken sync invariants (e.g., `is_on_disk_but_not_in_FS_Snapshot`).
- **Evidence in Repo**: Issue #142; commits adding `ProviderPaths.swift` with explicit hard denylists (`~/Library/Mobile Documents`, `~/Library/CloudStorage`, `~/Library/Caches/CloudKit`, `~/Library/Caches/com.apple.bird`, `~/Library/Application Support/FileProvider`).
- **Root Cause**: The scanner treated all paths in `~/Library/Caches` as disposable junk. When it wiped `com.apple.bird` and `com.apple.FileProvider` caches, or unlinked files within synced desktop/document containers via standard `unlink(2)`, `fileproviderd` lost track of live inodes. Finder operations were forced into synchronous cloud reconciliation routines on every read.
- **Remediation Code Diff**:
```swift
// - Unfiltered deletion across entire ~/Library/Caches
// + Explicit provider domain and root checks across both raw and resolved symlink paths:
public static func isProviderOwned(
    _ path: String,
    homeDirectory: URL = FileManager.default.homeDirectoryForCurrentUser
) -> Bool {
    let roots = deniedRoots(homeDirectory: homeDirectory)
    let candidates = [
        (path as NSString).standardizingPath,
        URL(fileURLWithPath: path).resolvingSymlinksInPath().path,
    ]
    for candidate in candidates {
        if candidate.contains("com~apple~") { return true }
        for root in roots where candidate == root || candidate.hasPrefix(root + "/") {
            return true
        }
    }
    return false
}
```
- **Lesson**: Modern operating system file synchronization frameworks maintain state machines outside the raw filesystem. Any directory tied to dynamic virtual filesystems (`FileProvider`, `FUSE`) must be treated as kernel-adjacent state, not generic disk cache.

---

### Incident 2: Application Corruption via Code Signature Invalidation during Cache / Binary Cleanup (BUG-PUREMAC-02)
- **Context**: `PureMac/Services/BinaryThinner.swift` & `PureMac/Services/CleaningEngine.swift` (Triggered via Issue #144).
- **What Was Expected**: Cleaning universal binaries and stripping language files (`.lproj`) reduces app size without compromising binary execution or Gatekeeper checks.
- **What Actually Happened**: Apps like Cursor, GitKraken, Figma, Keka, and Ableton Live 12 failed to launch post-cleanup with crash dialogs or permission errors, requiring complete reinstallation.
- **Evidence in Repo**: Issue #144; patch refactoring `BinaryThinner` to decouple plain file unlinking from sealed bundle resources and enforcing `CodeResources` re-signing.
- **Root Cause**: Unlinking localized strings folders (`.lproj`) or running naive `lipo -remove` on Mach-O files directly inside signed `.app` bundles invalidates `_CodeSignature/CodeResources`. When the app next launches, macOS Gatekeeper / AMFI (Apple Mobile File Integrity) detects seal tampering and issues a `SIGKILL` (code 1) or permanent launch prohibition.
- **Remediation Code Diff**:
```swift
// - Plain fileManager.removeItem(at: bundleSubdirectory)
// + Isolated processing via BinaryThinner with staged signing and atomic rollback:
if item.category == .languageFiles {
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
```
- **Lesson**: Application bundles on macOS are cryptographic sealed units. Files inside `.app` cannot be unlinked via POSIX without invalidating the cryptographic bundle seal; any resource thinning requires ad-hoc or signature recreation via `/usr/bin/codesign`.

---

### Incident 3: TOCTOU Symlink Arbitrary File Deletion Vector in Developer Tool Caches (BUG-PUREMAC-03)
- **Context**: `PureMac/Logic/Utilities/DevToolCaches.swift`.
- **What Was Expected**: Developer cache cleaning (`uv`, `pip`, `gradle`, `cargo`) only unlinks exact designated tool cache paths.
- **What Actually Happened**: If a user directory or cache path contained a symbolic link pointing to an arbitrary location (e.g., `/Users/user/.gradle/caches -> /etc` or `~/Documents`), an unprivileged process or adversary could swap paths during traversal, causing arbitrary directory wiping.
- **Evidence in Repo**: `DevToolCaches.hasSymlinkBelowHome`, `DevToolCacheEnvironment.beforeUnlinkRecheck`, `lstat` verification with `S_IFLNK`.
- **Root Cause**: The unlinking routine performed a high-level string check against allowed paths, but between validation and deletion, the directory hierarchy could be substituted with a symlink.
- **Remediation Code Diff**:
```swift
// - fileManager.removeItem(atPath: targetPath)
// + Iterative bottom-up lstat verification ensuring no component is a symlink:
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
```
- **Lesson**: Filesystem operations must enforce strict path canonicalization and iterative `lstat` checks along the entire ancestor tree down to the sandbox root to defend against symlink redirection exploits.

---

### Incident 4: Subprocess Hang and CoreServices Dialog Spawn from Missing Developer Tools (BUG-PUREMAC-04)
- **Context**: `PureMac/Logic/Utilities/SimulatorRuntimeSupport.swift`.
- **What Was Expected**: Scanning simulator runtimes gracefully skips when developer command-line tools are absent.
- **What Actually Happened**: Calling `xcrun simctl runtime list -j` on a Mac without command-line tools caused the process to hang or spawned a modal GUI dialog asking the user to install command-line tools.
- **Evidence in Repo**: `SimulatorRuntimeSupport.isXcrunAvailable`, `statusRunner(xcodeSelectPath, ["-p"]) == 0`.
- **Root Cause**: `/usr/bin/xcrun` is a core OS trampoline, not the real binary. In the absence of CLT or Xcode, execution triggers `/System/Library/CoreServices/Install Command Line Developer Tools.app`.
- **Remediation Code Diff**:
```swift
// - let task = Process.launchedProcess(launchPath: "/usr/bin/xcrun", arguments: [...])
// + Pre-flight verification with xcode-select -p:
static func isXcrunAvailable(
    statusRunner: (_ executablePath: String, _ arguments: [String]) -> Int32 = runStatus
) -> Bool {
    statusRunner(xcodeSelectPath, ["-p"]) == 0
}

static func runXcrun(...) -> (status: Int32, stdout: String, stderr: String) {
    guard availabilityCheck() else {
        Logger.shared.log("No active developer directory reported by xcode-select", level: .warning)
        return (-1, "", missingXcrunMessage)
    }
    // Proceed with process execution...
}
```
- **Lesson**: Platform shims must never be executed raw; their active registration state must be checked via authoritative discovery utilities.

---

### Incident 5: SIP and Immutable Flag Deletion Failure Crashes (BUG-PUREMAC-05)
- **Context**: `PureMac/Logic/Utilities/FileProtection.swift`.
- **What Was Expected**: Cleanable items identified by the scanner are removed without throwing unhandled POSIX errors or prompting users for non-existent admin rights.
- **What Actually Happened**: Files in system caches protected by `SF_RESTRICTED` or `com.apple.rootless` generated unhandled errors during `removeItem`, causing the engine to report cleanup failures and prompt the user to elevate to root (which still failed).
- **Evidence in Repo**: `FileProtection.swift`, explicit inspection of `0x00080000` (`SF_RESTRICTED`), `listxattr` checks for `com.apple.rootless`.
- **Root Cause**: Root permissions (`uid 0`) cannot delete files protected by System Integrity Protection (SIP) or file flags (`UF_IMMUTABLE`).
- **Remediation Code Diff**:
```swift
// - try fileManager.removeItem(at: path) // Failed with EPERM even under root
// + Pre-flight filtering in ScanEngine and CleaningEngine:
let protectedFlags: UInt32 = 0x0008_0000 | UInt32(SF_IMMUTABLE) | UInt32(UF_IMMUTABLE)
if sb.st_flags & protectedFlags != 0 {
    return true
}

let bufSize = listxattr(path, nil, 0, XATTR_NOFOLLOW)
if bufSize > 0 {
    var buffer = [CChar](repeating: 0, count: bufSize)
    let read = listxattr(path, &buffer, bufSize, XATTR_NOFOLLOW)
    if read > 0 {
        let names = Data(bytes: &buffer, count: read)
            .split(separator: 0)
            .compactMap { String(data: $0, encoding: .utf8) }
        if names.contains("com.apple.rootless") { return true }
    }
}
```
- **Lesson**: Do not rely on error-catching (`catch EPERM`) after the fact; filter out SIP-protected and immutable paths prior to mutating storage.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Path Trailing-Slash Guard**: String prefix matching without path delimiters produces false positives on sibling directory names (e.g., `/Users/test/Library/Caches2` matches `/Users/test/Library/Caches`).
  ```swift
  // DEFECT:
  candidate.hasPrefix("/Library/Caches") // Matches /Library/CachesEvil
  // INVARIANT:
  let safePrefix = root.hasSuffix("/") ? root : root + "/"
  candidate.hasPrefix(safePrefix)
  ```
- **BSD Flag Type Width**: Darwin flags (`st_flags`) are 32-bit unsigned integers (`UInt32`). When bitmasking with C constants, direct integer literals must match width explicitly:
  ```swift
  // SF_RESTRICTED is 0x00080000. Cast to UInt32:
  let protectedFlags: UInt32 = 0x0008_0000 | UInt32(SF_IMMUTABLE) | UInt32(UF_IMMUTABLE)
  guard (sb.st_flags & protectedFlags) == 0 else { return false }
  ```
- **C-String Zero-Copy Lifetime Safety**: Calling `withCString` or `withUnsafeFileSystemRepresentation` is required when interfacing with POSIX Darwin APIs. Passing pointers out of the scope block causes undefined behavior.
  ```swift
  // CORRECT INVARIANT:
  url.withUnsafeFileSystemRepresentation { pointer in
      guard let ptr = pointer else { return nil }
      return FileAllocation(atPath: ptr)
  }
  ```

### 2. Infinite Loop & Recursion Guards
- **Symlink Traversal Loops**: Directory iteration using `FileManager.enumerator` can enter cycles if traversing directory symlinks.
  ```swift
  // INVARIANT:
  // Must avoid following symlinks during recursive scanning:
  let enumerator = fileManager.enumerator(
      at: url,
      includingPropertiesForKeys: [],
      options: [.skipsPackageDescendants, .skipsHiddenFiles], // NO follow symlinks
      errorHandler: { _, _ in false }
  )
  ```
- **Cancellation Checks Inside Deep Directory Traversals**: Directory enumerators traversing 500,000+ files freeze UI tasks if cancellation is not checked on each iteration.
  ```swift
  // INVARIANT:
  for case let fileURL as URL in enumerator {
      if Task.isCancelled { break }
      // Process file...
  }
  ```

### 3. UI & UX Micro-Mechanics
- **MainActor Bounded Log Buffering**:
  Direct continuous appending to SwiftUI `@Published` arrays under high disk I/O causes microtask starvation and drops frames.
  ```swift
  // INVARIANT in PureMac/Logic/Utilities/Logger.swift:
  @MainActor
  private func append(_ entry: LogEntry) {
      entries.append(entry)
      if entries.count > Self.maxEntries {
          

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
