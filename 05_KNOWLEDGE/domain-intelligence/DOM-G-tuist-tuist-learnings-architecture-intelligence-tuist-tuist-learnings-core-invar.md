# Domain G — Architecture Intelligence: Architecture Intelligence: tuist-tuist-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tuist-tuist-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T20:13:58.299Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tuist-tuist-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist-tuist-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T20:13:58.299Z`  
> **Learning ID**: `LEARN-EVO-tuist-tuist-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tuist-tuist-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tuist-tuist-learnings.md`  
> **Source**: github ([https://github.com/tuist/tuist](https://github.com/tuist/tuist))  
> **Source Version**: `34f194c6`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-29T20:13:52.546Z  
> **Learning ID**: `learn-github-tuist-tuist`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): tuist/tuist

> **Canonical Artifact**: `07_PROJECT_LEARNING/tuist-tuist-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/tuist/tuist](https://github.com/tuist/tuist))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-29T20:13:52.543Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tuist/tuist`
- **Description**: Tuist builds infrastructure for faster, more reliable build and test workflows across developers, CI, and coding agents. Shared cache, tests, and insights that sit alongside your existing CI.
- **Primary Language / Ecosystem**: Elixir
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 5870 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `android/app/src/main/java/dev/tuist/app/data/model/AuthState.kt`
```
package dev.tuist.app.data.model

sealed interface AuthState {
    data class LoggedIn(val account: Account) : AuthState
    data object LoggedOut : AuthState
    data object Authenticating : AuthState
}

```

### Core Architecture Module: `app/Sources/TuistAuthentication/AuthenticationState.swift`
```
import Foundation
import TuistAppStorage

public struct Account: Equatable, Codable {
    public let email: String
    public let handle: String

    public init(email: String, handle: String) {
        self.email = email
        self.handle = handle
    }
}

public enum AuthenticationState: Equatable {
    /// `server` is the self-hosted server the session belongs to, or `nil` for Tuist-hosted.
    case loggedIn(account: Account, server: AppServerConfiguration? = nil)
    case loggedOut
}

/// Tuist-hosted sessions keep the format older app versions read. Self-hosted sessions use a key
/// those versions don't recognize, so after a downgrade they fall back to logged out instead of
/// treating the session as Tuist-hosted.
extension AuthenticationState: Codable {
    private enum CodingKeys: String, CodingKey {
        case loggedIn
        case loggedInSelfHosted
        case loggedOut
    }

    private struct Session: Codable {
        let account: Account
        let server: AppServerConfiguration?
    }

    public init(from decoder: Decoder) throws {
        let container = try decoder.container(keyedBy: CodingKeys.self)
        if let session = try container.decodeIfPresent(Session.self, forKey: .loggedInSelfHosted) {
            self = .loggedIn(account: session.account, server: session.server)
        } else if let session = try container.decodeIfPresent(Session.self, forKey: .loggedIn) {
            self = .loggedIn(account: session.account)
        } else if container.contains(.loggedOut) {
            self = .loggedOut
        } else {
            throw DecodingError.dataCorrupted(
                DecodingError.Context(codingPath: decoder.codingPath, debugDescription: "Unknown authentication state")
            )
        }
    }

    public func encode(to encoder: Encoder) throws {
        var container = encoder.container(keyedBy: CodingKeys.self)
        switch self {
        case let .loggedIn(account, nil):
            try container.encode(Session(account: account, server: nil), forKey: .loggedIn)
        case let .loggedIn(account, server):
            try container.encode(Session(account: account, server: server), forKey: .loggedInSelfHosted)
        case .loggedOut:
            try container.encode([String: String](), forKey: .loggedOut)
        }
    }
}

public struct AuthenticationStateKey: AppStorageKey {
    public static let key = "authenticationState"
    public static let defaultValue: AuthenticationState = .loggedOut
}

```

### Core Architecture Module: `app/Sources/TuistMenuBar/Utilities/ErrorHandling.swift`
```
import AppKit
import Foundation
import OpenAPIRuntime
import TuistAuthentication
import TuistHTTP
import TuistLogging
import TuistServer
import TuistSupport

final class ErrorHandling: ObservableObject, Sendable {
    func handle(error: Error) {
        let handle = handle
        DispatchQueue.main.async {
            let alert = NSAlert()
            if let error = error as? FatalError {
                alert.messageText = error.description
            } else if error is ClientAuthenticationError {
                // When we fail to authenticate, we sign out the user and force them to sign in again.
                Task {
                    try await ServerCredentialsStore.current.delete(serverURL: AppServerEnvironmentService().url())
                }
                return
            } else if let error = error as? ClientError {
                handle(error.underlyingError)
                return
            } else {
                alert.messageText = error.localizedDescription
            }
            alert.alertStyle = .warning
            alert.runModal()
        }
    }
}

extension ErrorHandling {
    func fireAndHandleError(_ action: @escaping () async throws -> Void) {
        Task {
            do {
                try await action()
            } catch {
                handle(error: error)
            }
        }
    }
}

```

### Core Architecture Module: `app/Sources/TuistMenuBar/Utilities/ErrorViewHandling.swift`
```
import Foundation
import SwiftUI

protocol ErrorViewHandling: View {
    var errorHandling: ErrorHandling { get }
}

extension ErrorViewHandling {
    func tryWithErrorHandler(_ operation: @escaping () async throws -> Void) {
        Task {
            do {
                try await operation()
            } catch {
                errorHandling.handle(error: error)
            }
        }
    }

    func tryWithErrorErrorHandler(_ operation: @escaping () throws -> Void) {
        do {
            try operation()
        } catch {
            errorHandling.handle(error: error)
        }
    }
}

```

### Core Architecture Module: `app/Sources/TuistMenuBar/Utilities/StatusReporter/TaskProgress.swift`
```
import Foundation

/// The progress of a running task.
enum TaskProgress: Equatable {
    /// The task does not report progress.
    case indeterminate
    /// The task has measurable progress.
    case determinate(totalUnitCount: Double, pendingUnitCount: Double)
}

```

### Core Architecture Module: `app/Sources/TuistMenuBar/Utilities/StatusReporter/TaskState.swift`
```
import Foundation

/// The state of a running task.
enum TaskState: Equatable {
    /// The task is preparing to run.
    case preparing
    /// The task is currently running.
    case running(message: String, progress: TaskProgress = .indeterminate)
    /// The task is fully complete and will not perform any further operations.
    case done(message: String?)
}

```

### Core Architecture Module: `app/Sources/TuistMenuBar/Utilities/StatusReporter/TaskStatus.swift`
```
import Foundation

/// The status of one running task.
///
/// A `TaskStatus` can be updated over time in the context of the task it
/// represents to notify subscribers that the status of the task has changed.
///
/// You must tell the application about the task status for it to be reported in the
/// UI. To do this, the task must be registered in the application's task status
/// reporter using ``TaskStatusReporter/register(taskStatus:)``.
final class TaskStatus: Identifiable, ObservableObject {
    typealias ID = String

    let id: ID
    let displayName: String

    @Published private(set) var state: TaskState

    init(displayName: String, initialState state: TaskState) {
        id = UUID().uuidString
        self.displayName = displayName
        self.state = state
    }

    /// Updates the state of the task.
    /// - Parameter state: The new state of the task.
    @MainActor func update(state: TaskState) {
        self.state = state
    }

    /// Convenience for setting the state of the task to ``TaskState/done``.
    @MainActor func markAsDone(
        message: String? = nil
    ) {
        update(state: .done(message: message))
    }
}

// MARK: - Hashable

extension TaskStatus: Hashable {
    static func == (lhs: TaskStatus, rhs: TaskStatus) -> Bool {
        lhs.id == rhs.id
    }

    func hash(into hasher: inout Hasher) {
        hasher.combine(id)
    }
}

```

### Core Architecture Module: `app/Sources/TuistMenuBar/Utilities/StatusReporter/TaskStatusReporter.swift`
```
import AppKit
import Collections
import Combine
import Mockable

@Mockable
protocol TaskStatusReporting: ObservableObject {
    @MainActor func add(status: TaskStatus)
}

/// Manages task statuses and publishes changes to them.
final class TaskStatusReporter: TaskStatusReporting {
    private var cancellables: Set<AnyCancellable> = []

    /// A set of the statuses of all currently active tasks.
    @Published private(set) var statuses: OrderedSet<TaskStatus> = [] {
        didSet {
            updateSubscriptions()
        }
    }

    /// Adds a task status.
    ///
    /// When a task reaches a ``TaskState/done`` state, the status is
    /// automatically removed from the list of tasks after a short delay.
    /// - Parameter status: The task status to add.
    @MainActor func add(status: TaskStatus) {
        var cancellable: AnyCancellable?
        cancellable = status.$state
            .sink { taskState in
                _ = cancellable

                switch taskState {
                case .done:
                    cancellable = nil
                case .preparing, .running:
                    break
                }
            }

        statuses = statuses.filter {
            switch $0.state {
            case .done:
                return false
            case .preparing, .running:
                return true
            }
        }
        statuses.append(status)
    }

    /// Removes a task status.
    /// - Parameters:
    ///   - status: The task status to remove.
    ///   - withDelay: Whether to delay removal by a few seconds.
    @MainActor func remove(status: TaskStatus, withDelay: Bool = false) {
        Task {
            if withDelay {
                try await Task.sleep(for: .seconds(2))
            }

            statuses.remove(status)
        }
    }

    private func updateSubscriptions() {
        let newCancellables = statuses.map { taskStatus in
            taskStatus.objectWillChange.sink { [weak self] in
                self?.objectWillChange.send()
            }
        }

        cancellables = Set(newCancellables)
    }
}

```

### Core Architecture Module: `app/Sources/TuistMenuBar/Views/AppPreviews/AppPreviewsEmptyStateView.swift`
```
import SwiftUI

struct AppPreviewsEmptyStateView: View {
    var body: some View {
        VStack(alignment: .center, spacing: 4) {
            Text("No Previews")

            Text("Install latest previews with one click.")
                .font(.caption2)
                .opacity(0.8)
                .foregroundColor(.secondary)
        }
        .padding(.bottom, 4)
        .frame(minWidth: 0, maxWidth: .infinity)
        .multilineTextAlignment(.center)
    }
}

```

### Core Architecture Module: `app/Sources/TuistPreviews/PreviewsView/PreviewsEmptyStateView.swift`
```
import SwiftUI
import TuistNoora

struct PreviewsEmptyStateView: View {
    let title: LocalizedStringKey
    let subtitle: LocalizedStringKey

    var body: some View {
        VStack(spacing: Noora.Spacing.spacing6) {
            Image("iPhoneMockup")
                .resizable()
                .aspectRatio(contentMode: .fit)
                .frame(width: 120, height: 240)
                .shadow(color: Color.black.opacity(0.09), radius: 4.28, x: 0, y: 3.67)
                .shadow(color: Color.black.opacity(0.08), radius: 8.56, x: 0, y: 17.11)
                .shadow(color: Color.black.opacity(0.05), radius: 11.0, x: 0, y: 37.89)
                .shadow(color: Color.black.opacity(0.01), radius: 13.45, x: 0, y: 66.0)
                .padding(.top, Noora.Spacing.spacing8)

            Text(title)
                .font(.title3.weight(.medium))
                .foregroundColor(Noora.Colors.surfaceLabelSecondary)
                .multilineTextAlignment(.center)

            Text(subtitle)
                .font(.subheadline)
                .foregroundColor(Noora.Colors.surfaceLabelSecondary)
                .multilineTextAlignment(.center)
        }
        .frame(maxWidth: .infinity)
        .padding(.vertical, Noora.Spacing.spacing8)
        .padding(.horizontal, Noora.Spacing.spacing7)
        .listRowSeparator(.hidden)
        .listRowInsets(EdgeInsets())
        .listRowBackground(Noora.Colors.surfaceBackgroundPrimary)
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #15838** (2026-11-29): **Cached SwiftPM framework with symlinked public headers gets duplicate headers: "duplicate interface definition" (TOCropViewController, 4.215.0+)**
  *Symptoms*: ### What happened  A cached `TOCropViewController` framework fails to build its Clang module in every consumer:  ``` TOCropViewController.framework/PrivateHeaders/TuistHeaders/./Views/TOCropToolbar.h:33:1: error: duplicate interface definition for class 'TOCropToolbar' TOCropViewController.framework/PrivateHeaders/TuistHeaders/include/TOCropViewConstants.h:28:28: error: redefinition of 'TOCropViewCroppingStyle' ... error: failed to emit precompiled module '.../TOCropViewController-XXXX.pcm' for module map '.../TOCropViewController.framework/Modules/module.modulemap' ```  Reproduced with 4.218.5; 4.211.0 builds the same project fine. The exporter below exists since 4.215.0 (#14896), so 4.215–4.217 are likely affected too (not checked).  ### Why  [TOCropViewController 2.7.4](https://github.com/TimOliver/TOCropViewController/tree/2.7.4/Objective-C/TOCropViewController) has `publicHeadersPath: "include"`, and every file in `include/` is a **symlink** to the real header one level up (`include/TOCropToolbar.h -> ../Views/TOCropToolbar.h`). Its own `include/module.modulemap` is:  ``` module TOCropViewController {     umbrella ".."     export * } ```  So the umbrella directory contains each header twice: the real file and the symlink. Without the cache Clang sees both paths as one file (same inode) and imports it once.  `SwiftPackageHeadersExporter` copies every header into `PrivateHeaders/TuistHeaders/` by reading its bytes, which follows the symlinks ("Reading bytes follows package

- **Issue #15834** (2026-11-27): **chore(cli): update Tuist CLI to 4.220.0-canary.35**
  *Symptoms*: Bumps the `tuist` dev-tooling pin in `mise.toml` and `luft/mise.toml` to `4.220.0-canary.35` (latest release, including canary prereleases) with `mise.lock` regenerated in the same commit so CI's `MISE_LOCKED=1` install resolves, and the sandbox image's Tuist CLI to the same release.  Opened by the `update-tuist-cli` workflow.
  **Post-Mortem & Fix Analysis**:
  > ### 🛠️ Tuist Run Report 🛠️  #### Tests 🧪  | Scheme | Status | Module cache hit rate | Xcode cache hit rate | Ran test modules | Commit | |:-:|:-:|:-:|:-:|:-:|:-:| | [TuistAcceptanceTests](https://tuist.dev/tuist/tuist/tests/test-runs/01a21c49-d762-7b0f-972f-7cab127a2a95) | ✅ | - | - | 0/6 | [fdf46fcc2](https://github.com/tuist/tuist/commit/fdf46fcc2aa9efcc66f76e96595d66ac02135f1f) | | [TuistApp](https://tuist.dev/tuist/tuist/tests/test-runs/01a21c49-064c-7267-b2f8-d4fe06f6cde9) | ✅ | - | - | 0/1 | [fdf46fcc2](https://github.com/tuist/tuist/commit/fdf46fcc2aa9efcc66f76e96595d66ac02135f1f) | | [TuistAppSnapshots](https://tuist.dev/tuist/tuist/tests/test-runs/01a21c49-4ac0-794b-a18a-ced5c181be33) | ✅ | - | - | 0/1 | [fdf46fcc2](https://github.com/tuist/tuist/commit/fdf46fcc2aa9efcc66f76e96595d66ac02135f1f) | | [TuistUnitTests](https://tuist.dev/tuist/tuist/tests/test-runs/13337aff-f662-4022-b0e3-8e6bc696923f) | ✅ | 100 % | 95 % | 11/50 | [fdf46fcc2](https://github.com/tuist/tuist/commi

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

### Incident Patch 1: `33b55f53` (2026-11-29)
**Commit Message**: fix(infra): stop Kata guests waiting on flushes the host discards

With block_device_cache_noflush QEMU drops every flush the guest sends, but
virtio-blk still advertises a volatile write cache, so ext4 follows each fsync
with a flush round trip and a separate pre-commit write: 2.15 writes and 1.15
flushes per fsync at about 9 us each. Kata 4.4 has no setting for the device's
write-cache property, so the provider installs a wrapper that starts QEMU with
-global virtio-blk-device.write-cache=off and names it as the hypervisor in
50-tuist-block-rootfs.toml.

On staging fw2x7 (direct=false, noflush) 4k write+fsync on the work directory
went from 44-46k to 73-76k per second, with 1.18 writes and no flushes per
fsync, the rootfs the same, and buffered sequential writes not slower.
Durability is unchanged: QEMU's write-through emulation flushes the host after
each write, which noflush makes a no-op, so a completed write is still lost
only on a host crash.

The wrapper is written before the drop-in that names it. Revision 3 makes
stamped boxes probe again; the probe flags a missing or different wrapper like
a stale drop-in, and both are rewritten in place without a drain.

Co-authored-by:

**File**: `infra/cluster-api-provider-tuist/AGENTS.md` (modified, +6/-1)
```diff
@@ -2626,7 +2626,12 @@ was an fsync of `/data`'s md RAID1 and apt installs ran about 12 s slower than
 over virtio-fs) and open the thin devices through the host page cache
 (`block_device_cache_direct = false`): with O_DIRECT the job's work directory
 and `/tmp`, which live in this rootfs, wrote back straight to md4, and
-concurrent GitHub Actions cache saves saturated it. runc Pods keep
+concurrent GitHub Actions cache saves saturated it. The drop-in names
+`/opt/kata/bin/qemu-system-x86_64-tuist` as the hypervisor, a wrapper that
+starts QEMU with `-global virtio-blk-device.write-cache=off`, so the guest stops
+sending flushes `noflush` discards anyway (fsync 44k to 75k per second). Write
+the wrapper before the drop-in, and never keep it without `noflush`: without it
+write-through flushes the host after every write. runc Pods keep
 overlayfs. A fresh join sets it up; on the Ready path
 `kata_block_rootfs_inplace.go` converts a box that joined without it, with no
 reinstall. It probes the box first (pool active, handler snapshotter, drop-in,
```

**File**: `infra/cluster-api-provider-tuist/controllers/linux/kata_block_rootfs.go` (modified, +38/-2)
```diff
@@ -29,8 +29,31 @@ const (
 	kataDevmapperScript       = "/usr/local/sbin/tuist-kata-devmapper"
 	kataDevmapperUnitPath     = "/etc/systemd/system/tuist-kata-devmapper.service"
 	kataBlockRootfsDropInPath = "/opt/kata/share/defaults/kata-containers/config.d/50-tuist-block-rootfs.toml"
+	kataQemuPath              = "/opt/kata/bin/qemu-system-x86_64"
+	kataQemuWrapperPath       = "/opt/kata/bin/qemu-system-x86_64-tuist"
 )
 
+// With noflush QEMU discards every flush the guest sends, yet the guest still
+// waits for each one: virtio-blk advertises a volatile write cache, so ext4
+// follows every fsync's data and journal writes with a flush, about 2.15 writes
+// and 1.15 flushes per fsync at roughly 9 µs a round trip. Telling the guest
+// the disk has no write cache (write-cache=off) drops the flushes and ext4's
+// separate pre-commit write: on staging fw2x7 4k write+fsync on the work
+// directory went from 44k-46k to 73k-76k per second (1.18 writes and no
+// flushes per fsync), with the rootfs the same, and buffered sequential writes
+// did not slow down. It costs nothing in durability only because of noflush:
+// QEMU emulates write-through by flushing the host after every write, which
+// noflush turns into a no-op. Never ship it without noflush.
+//
+// Kata 4.4's blockdev-add sets only cache.direct and cache.no-flush and its
+// device_add no write-cache, so the property is set for every virtio-blk device
+// QEMU creates, hot-plugged rootfs disks included, by a wrapper the drop-in
+// names as the hypervisor. It must exist before the drop-in points at it.
+const kataQemuWrapper = `#!/bin/sh
+# Written by cluster-api-provider-tuist; see 50-tuist-block-rootfs.toml.
+exec ` + kataQemuPath + ` -global virtio-blk-device.write-cache=off "$@"
+`
+
 // Kata 3.30's stock qemu configuration sets disable_block_device_use = true,
 // which makes the shim share even a block-backed rootfs over virtiofs, and
 // block_device_driver = "virtio-scsi". virtio-blk is what the staging
@@ -63,6 +86,8 @@ block_device_driver = "virtio-blk"
 block_device_cache_set = true
 block_device_cache_direct = false
 block_device_cache_noflush = true
+path = "` + kataQemuWrapperPath + `"
+valid_hypervisor_paths = ["` + kataQemuPath + `", "` + kataQemuWrapperPath + `"]
 `
 
 // The pool takes a quarter of /data's free space at first boot, at most 400
@@ -183,15 +208,26 @@ sed -i "$(cat <<'TUIST_KATA_DEVMAPPER_SED'
 TUIST_KATA_DEVMAPPER_SED
 )" /etc/containerd/config.toml
 grep -q "^[[:space:]]*pool_name = '%[6]s'" /etc/containerd/config.toml || { echo "tuist: could not configure containerd's devmapper snapshotter" >&2; exit 1; }
-install -d %[8]s
+%[11]sinstall -d %[8]s
 cat > %[9]s <<'TUIST_KATA_BLOCK_ROOTFS_DROPIN'
 %[10]sTUIST_KATA_BLOCK_ROOTFS_DROPIN
 TUIST_KATA_BLOCK_ROOTFS
 `, sudo, kataDevmapperScript, kataDevmapperSetupScript, kataDevmapperUnitPath, kataDevmapperUnit,
 		kataDevmapperPool, kataDevmapperContainerdConfig,
-		"/opt/kata/share/defaults/kata-containers/config.d", kataBlockRootfsDropInPath, kataBlockRootfsDropIn)
+		"/opt/kata/share/defaults/kata-containers/config.d", kataBlockRootfsDropInPath, kataBlockRootfsDropIn,
+		kataQemuWrapperInstall)
 }
 
+// kataQemuWrapperInstall writes the wrapper the drop-in names, replacing it in
+// one rename so a sandbox starting meanwhile never runs a half-written file.
+// Every script that writes the drop-in runs it first.
+var kataQemuWrapperInstall = fmt.Sprintf(`install -d "$(dirname %[1]s)"
+cat > %[1]s.new <<'TUIST_KATA_QEMU_WRAPPER'
+%[2]sTUIST_KATA_QEMU_WRAPPER
+chmod 0755 %[1]s.new
+mv %[1]s.new %[1]s
+`, kataQemuWrapperPath, kataQemuWrapper)
+
 // kataHandlerSnapshotter is the line kataSetup adds to the kata-qemu handler
 // block so CRI creates that handler's containers on devmapper.
 func kataHandlerSnapshotter(blockRootfs bool) string {
```

**File**: `infra/cluster-api-provider-tuist/controllers/linux/kata_block_rootfs_inplace.go` (modified, +13/-8)
```diff
@@ -34,9 +34,10 @@ import (
 const (
 	// kataBlockRootfsAnnotation records the conversion revision a Node carries.
 	kataBlockRootfsAnnotation = "tuist.dev/kata-block-rootfs"
-	// kataBlockRootfsRevision is bumped deliberately, only when a box that has
-	// the pool must be drained again to pick up a change.
-	kataBlockRootfsRevision = "2"
+	// kataBlockRootfsRevision is bumped deliberately, when stamped boxes must be
+	// probed again to pick up a change. A changed drop-in or QEMU wrapper is
+	// rewritten in place; only a box without the pool is drained.
+	kataBlockRootfsRevision = "3"
 	// kataBlockRootfsConvertingAnnotation holds a rollout slot while a box
 	// drains and converts. Its value says whether the Node was already cordoned
 	// by someone else, in which case it stays cordoned afterwards.
@@ -94,26 +95,30 @@ pending() { echo "tuist: $1" >&2; exit %[2]d; }
 dmsetup status %[3]s 2>/dev/null | grep -q thin-pool || pending "the devmapper pool is not active"
 sed -n "/^%[4]s$/,/^%[5]s$/p" /etc/containerd/config.toml | grep -qx 'snapshotter = "devmapper"' || pending "the kata-qemu handler does not use devmapper"
 %[8]s || pending "containerd has not loaded the devmapper snapshotter"
+[ -x %[10]s ] && diff -q - %[10]s > /dev/null 2>&1 <<'TUIST_KATA_QEMU_WRAPPER' || { echo "tuist: the Kata QEMU wrapper is missing or differs" >&2; exit %[9]d; }
+%[11]sTUIST_KATA_QEMU_WRAPPER
 diff -q - %[6]s > /dev/null 2>&1 <<'TUIST_KATA_BLOCK_ROOTFS_DROPIN' || { echo "tuist: the Kata block rootfs drop-in is missing or differs" >&2; exit %[9]d; }
 %[7]sTUIST_KATA_BLOCK_ROOTFS_DROPIN
 TUIST_KATA_BLOCK_ROOTFS_PROBE
 `, sudo, kataBlockRootfsPendingExit, kataDevmapperPool, kataQemuHandlerTable, kataQemuOptionsTable,
-		kataBlockRootfsDropInPath, kataBlockRootfsDropIn, kataDevmapperLoaded, kataBlockRootfsDropInExit)
+		kataBlockRootfsDropInPath, kataBlockRootfsDropIn, kataDevmapperLoaded, kataBlockRootfsDropInExit,
+		kataQemuWrapperPath, kataQemuWrapper)
 }
 
-// renderKataBlockRootfsDropInScript replaces the drop-in on a converted box.
-// Sandboxes already running keep the settings they started with.
+// renderKataBlockRootfsDropInScript replaces the QEMU wrapper and then the
+// drop-in that names it on a converted box. Sandboxes already running keep the
+// settings they started with.
 func renderKataBlockRootfsDropInScript(opts linuxCloudInitOptions) string {
 	sudo, _ := escalation(opts.BootstrapUser)
 	return fmt.Sprintf(`#!/usr/bin/env bash
 set -euo pipefail
 %[1]sbash -s <<'TUIST_KATA_BLOCK_ROOTFS_REFRESH'
 set -euo pipefail
-cat > %[2]s.new <<'TUIST_KATA_BLOCK_ROOTFS_DROPIN'
+%[4]scat > %[2]s.new <<'TUIST_KATA_BLOCK_ROOTFS_DROPIN'
 %[3]sTUIST_KATA_BLOCK_ROOTFS_DROPIN
 mv %[2]s.new %[2]s
 TUIST_KATA_BLOCK_ROOTFS_REFRESH
-`, sudo, kataBlockRootfsDropInPath, kataBlockRootfsDropIn)
+`, sudo, kataBlockRootfsDropInPath, kataBlockRootfsDropIn, kataQemuWrapperInstall)
 }
 
 // renderKataBlockRootfsConvertScript converts a drained box. Everything before
```

**File**: `infra/cluster-api-provider-tuist/controllers/linux/kata_block_rootfs_inplace_test.go` (modified, +51/-20)
```diff
@@ -7,6 +7,7 @@ import (
 	"os"
 	"os/exec"
 	"path/filepath"
+	"regexp"
 	"strings"
 	"testing"
 
@@ -313,40 +314,70 @@ func TestKataBlockRootfsRewritesAStaleDropInWithoutDraining(t *testing.T) {
 	}
 }
 
-// The probe tells an old drop-in apart from a box that still needs converting,
-// and the refresh script writes exactly the current drop-in.
+// The probe tells a box converted under an older revision (the drop-in
+// without the QEMU wrapper, and no wrapper) apart from one that still needs
+// converting; the refresh script writes the wrapper and exactly the current
+// drop-in, and the wrapper starts QEMU with the guest's write cache off.
 func TestKataBlockRootfsProbeFlagsAStaleDropIn(t *testing.T) {
 	dir := t.TempDir()
-	path := filepath.Join(dir, "50-tuist-block-rootfs.toml")
-	stale := strings.Replace(kataBlockRootfsDropIn, "block_device_cache_direct = false", "block_device_cache_direct = true", 1)
-	if stale == kataBlockRootfsDropIn {
-		t.Fatal("the drop-in no longer sets block_device_cache_direct = false")
-	}
-	if err := os.WriteFile(path, []byte(stale), 0o644); err != nil {
+	dropIn := filepath.Join(dir, "50-tuist-block-rootfs.toml")
+	wrapper := filepath.Join(dir, "qemu-wrapper")
+	qemu := filepath.Join(dir, "qemu")
+	// The wrapper's path contains QEMU's, so it is rewritten first.
+	local := func(s string) string {
+		s = strings.ReplaceAll(s, kataQemuWrapperPath, wrapper)
+		s = strings.ReplaceAll(s, kataQemuPath, qemu)
+		return strings.ReplaceAll(s, kataBlockRootfsDropInPath, dropIn)
+	}
+	revision2 := regexp.MustCompile(`(?m)^(path|valid_hypervisor_paths) = .*\n`).ReplaceAllString(kataBlockRootfsDropIn, "")
+	if revision2 == kataBlockRootfsDropIn {
+		t.Fatal("the drop-in no longer names the QEMU wrapper")
+	}
+	if err := os.WriteFile(dropIn, []byte(local(revision2)), 0o644); err != nil {
 		t.Fatal(err)
 	}
-	// Only the drop-in check, as the probe runs it once the box is converted.
+	// Only the wrapper and drop-in checks, as the probe runs them once the box
+	// is converted.
 	probe := renderKataBlockRootfsProbeScript(linuxCloudInitOptions{})
-	start := strings.Index(probe, "diff -q - ")
+	start := strings.Index(probe, "[ -x ")
 	end := strings.Index(probe, "TUIST_KATA_BLOCK_ROOTFS_DROPIN\nTUIST_KATA_BLOCK_ROOTFS_PROBE")
 	if start < 0 || end < 0 {
-		t.Fatalf("probe has no drop-in check:\n%s", probe)
+		t.Fatalf("probe has no wrapper or drop-in check:\n%s", probe)
+	}
+	check := local(probe[start : end+len("TUIST_KATA_BLOCK_ROOTFS_DROPIN")])
+	wantStale := func(what string) {
+		t.Helper()
+		err := exec.Command("bash", "-c", check).Run()
+		var exitErr *exec.ExitError
+		if !errors.As(err, &exitErr) || exitErr.ExitCode() != kataBlockRootfsDropInExit {
+			t.Fatalf("%s: err=%v, want exit %d", what, err, kataBlockRootfsDropInExit)
+		}
 	}
-	check := strings.ReplaceAll(probe[start:end+len("TUIST_KATA_BLOCK_ROOTFS_DROPIN")], kataBlockRootfsDropInPath, path)
-	err := exec.Command("bash", "-c", check).Run()
-	var exitErr *exec.ExitError
-	if !errors.As(err, &exitErr) || exitErr.ExitCode() != kataBlockRootfsDropInExit {
-		t.Fatalf("stale drop-in: err=%v, want exit %d", err, kataBlockRootfsDropInExit)
+	wantStale("revision 2 box")
+	// A current drop-in without its wrapper would fail every new sandbox.
+	if err := os.WriteFile(dropIn, []byte(local(kataBlockRootfsDropIn)), 0o644); err != nil {
+		t.Fatal(err)
 	}
+	wantStale("drop-in without the wrapper")
 
-	refresh := strings.ReplaceAll(renderKataBlockRootfsDropInScript(linuxCloudInitOptions{}), kataBlockRootfsDropInPath, path)
-	if out, err := exec.Command("bash", "-c", refresh).CombinedOutput(); err != nil {
+	if out, err := exec.Command("bash", "-c", local(renderKataBlockRootfsDropInScript(linuxCloudInitOptions{}))).CombinedOutput(); err != nil {
 		t.Fatalf("refresh: %v\n%s", err, out)
 	}
-	if got, _ := os.ReadFile(path); string(got) != kataBlockRootfsDropIn {
+	if got, _ := os.ReadFile(dropIn); string(got) != local(kataBlockRootfsDropIn) {
 		t.Fatalf("refresh wrote:\n%s", got)
 	}
 	if err := exec.Command("bash", "-c", check).Run(); err != nil {
-		t.Fatalf("current drop-in: %v", err)
+		t.Fatalf("current drop-in and wrapper: %v", err)
+	}
+
+	if err := os.WriteFile(qemu, []byte("#!/bin/sh\nprintf '%s\\n' \"$@\"\n"), 0o755); err != nil {
+		t.Fatal(err)
+	}
+	out, err := exec.Command(wrapper, "-name", "sandbox-a b").Output()
+	if err != nil {
+		t.Fatalf("run the wrapper: %v", err)
+	}
+	if got, want := string(out), "-global\nvirtio-blk-device.write-cache=off\n-name\nsandbox-a b\n"; got != want {
+		t.Fatalf("the wrapper ran QEMU with:\n%s\nwant:\n%s", got, want)
 	}
 }
```

---

### Incident Patch 2: `ba9a5e15` (2026-11-29)
**Commit Message**: fix(server): keep a restore's archive when its own node reports it running first

A warm restore's node can report the sandbox running before the server
records the create answer, for example when the server replica waiting on
that answer shuts down. The report adopted the creating row as running
without `loading_since`, so the minute archive cleanup deleted the archive
while the guest still fetched lazy disk chunks from it. The next chunk
read got a 404, the VM was killed, and the sandbox's only copy was lost
(production, 2026-11-28).

bc704f7 only covered running reports from another node and 8ec91a6 only
the create path. A report that makes a creating restore running now
merges `Archives.memory_loading_attrs/1` into the same update, as
`mark_created/4` does, so the archive stays until `memory_loaded`.

Amp-Thread-ID: https://ampcode.com/threads/T-01a22659-1296-763b-b9e3-4d8e25711b18
Co-authored-by: Marek Fort <[REDACTED_EMAIL]>

**File**: `server/lib/tuist/sandboxes.ex` (modified, +12/-0)
```diff
@@ -2622,6 +2622,7 @@ defmodule Tuist.Sandboxes do
       |> maybe_put(:template_tag, reported["template_tag"])
       |> maybe_put_state(reported["state"])
       |> keep_in_flight_state(sandbox, reported["state"])
+      |> keep_restore_archive(sandbox)
       |> put_reported_pause(sandbox)
       |> put_guest_activity(sandbox, reported)
 
@@ -2853,6 +2854,17 @@ defmodule Tuist.Sandboxes do
 
   defp keep_in_flight_state(attrs, _sandbox, _reported_state), do: attrs
 
+  # A restore's node can report it running before the server records the
+  # create answer, such as when the replica waiting on that answer shuts
+  # down. Adopting the report keeps the archive as `mark_created/4` would:
+  # a warm restore still reads its memory and lazy disks from it until
+  # `memory_loaded`. Without this, `Archives.run/0` deleted it under a
+  # resumed sandbox (production, 2026-11-28).
+  defp keep_restore_archive(%{state: :running} = attrs, %Sandbox{state: :creating, archived_at: %DateTime{}} = sandbox),
+    do: Map.merge(attrs, Archives.memory_loading_attrs(sandbox))
+
+  defp keep_restore_archive(attrs, _sandbox), do: attrs
+
   defp stuck?(%Sandbox{updated_at: updated_at}) do
     DateTime.diff(now(), updated_at, :second) > @stuck_after_seconds
   end
```

**File**: `server/lib/tuist/sandboxes/AGENTS.md` (modified, +4/-1)
```diff
@@ -590,7 +590,10 @@ See [the rollout and recovery contract](../../../../infra/sandbox-image/remote-e
   becomes `running` and `loading_since` in one transaction: `run/0` deletes
   the archive of any running row without it, and in production
   (2026-11-25) one between two separate updates deleted a lazy-disk
-  restore's only copy. `archived` rows are outside every
+  restore's only copy. A node report that makes a `creating` restore
+  `running` before its create answer arrives sets `loading_since` in the
+  same update, for the same reason (production, 2026-11-28, a create
+  answer lost to a web pod's shutdown). `archived` rows are outside every
   node reservation and the CPU and memory quota. Each store's archive budget counts Orb
   and disk snapshot archives across all accounts, including restored objects
   awaiting deletion, leaving room for shard artifacts; uploads can cross it.
```

**File**: `server/test/tuist/sandboxes_test.exs` (modified, +23/-0)
```diff
@@ -1242,6 +1242,29 @@ defmodule Tuist.SandboxesTest do
       assert events(retry) == []
     end
 
+    test "keeps the archive of a restore its own node reports running before the create answer" do
+      # Production, 2026-11-28: the replica waiting on the create shut down,
+      # the node's report made the row running, and the archive was deleted
+      # while the resumed sandbox still read its disks from it.
+      restore =
+        sandbox_fixture(
+          state: :creating,
+          node_name: "node-a",
+          archived_at: DateTime.utc_now(),
+          archive_key: "sandbox-archives/x.sbxa",
+          archive_memory: %{"lazy_disks" => true}
+        )
+
+      Sandboxes.reconcile_node_report("node-a", %{"sandboxes" => [%{"id" => restore.id, "state" => "running"}]})
+
+      assert %Sandbox{
+               state: :running,
+               node_name: "node-a",
+               archive_key: "sandbox-archives/x.sbxa",
+               archive_memory: %{"lazy_disks" => true, "loading_since" => _}
+             } = Repo.reload!(restore)
+    end
+
     test "errors a creating sandbox the node never got once it has been stuck, and leaves a fresh one alone" do
       stuck = [state: :creating, node_name: "node-a"] |> sandbox_fixture() |> backdate(600)
       fresh = sandbox_fixture(state: :creating, node_name: "node-a")
```

---

### Incident Patch 3: `95eb58b5` (2026-11-29)
**Commit Message**: fix(infra): don't hold runner pools on hosts whose golden budget leaves them out

A rack host stages only the top lines of its fleet's golden budget, so a host
whose budget leaves a pool's line out never stages its next image. The staging
gate still counted it as serving the pool: on 2026-11-29 it held Xcode 26.0.1
(stacked) on its 0.70 image behind larch-runner-a03, and the release's announce
job waited past its timeout. With the budget lowered to 6, more lines are left
out of each host.

The gate now ranks each Node's catalog lines as tart-kubelet's rankImageLines
does, Xcode bundle pools included, and leaves out of a pool's serving hosts the
Nodes whose budget excludes the pool's next image. A pool whose serving hosts
all leave it out moves, and those hosts pull it on their first Pod.

Amp-Thread-ID: https://ampcode.com/threads/T-01a21d77-0570-7655-b056-789b9c2fca8b
Co-authored-by: Marek Fort <[REDACTED_EMAIL]>

**File**: `.github/scripts/runner-image-staging-gate.sh` (modified, +77/-3)
```diff
@@ -30,6 +30,16 @@
 # announces it itself into the pool's namespace and holds the pool, so the
 # hosts stage it and a later deploy moves the pool within the hour.
 #
+# A fleet with a golden budget (`tuist.dev/runner-golden-budgets`,
+# infra/tart-kubelet/internal/podagent/budget.go) stages on each host only the
+# top `budget` image lines of its catalog pools, so a host whose budget leaves
+# a pool's line out never stages its next image, and pulls it on its first Pod
+# instead. Such a host does not count as serving the pool here: on 2026-11-29
+# the gate held Xcode 26.0.1 on its 0.70 image, and the release's announce job
+# waited past its timeout, on larch-runner-a03, whose budget of 7 left that
+# line out. `budget_excluded` ranks the lines as tart-kubelet does; keep the
+# two in step.
+#
 # Usage: runner-image-staging-gate.sh <digests-json> <stacked-digests-json>
 #   Both map an Xcode version to a manifest digest, as the deploy passes them
 #   to `runnersFleet.runnerImageDigests` and
@@ -48,6 +58,7 @@ now="${NOW:-$(date -u +%s)}"
 pools="$(kubectl --request-timeout=30s get runnerpools.tuist.dev --all-namespaces -l tuist.dev/runner-image-variant -o json)"
 nodes="$(kubectl --request-timeout=30s get nodes -o json)"
 announcements="$(kubectl --request-timeout=30s get configmaps --all-namespaces -l tuist.dev/upcoming-runner-images=true -o json)"
+budgets="$(kubectl --request-timeout=30s get configmaps --all-namespaces -l tuist.dev/runner-golden-budgets=true -o json)"
 
 golden_label() {
   local sum
@@ -59,6 +70,62 @@ golden_label() {
   echo "tuist.dev/golden-${sum:0:16}"
 }
 
+# Prints {"<node>": ["<image>", …]}: for each Node in a fleet with a golden
+# budget, the next images of the catalog lines its budget leaves out. As
+# tart-kubelet's rankImageLines: the fleet's macOS catalog pools (an Xcode or
+# Xcode bundle label) are grouped by the image they move to next (the
+# announcement's `<line>.<variant>` entry in the pool's namespace, else their
+# current image), and ranked by sandbox template, then warm floor, then days
+# since the pools' last demand, then whether the Node holds that golden, then
+# replicas, then image. The Node keeps the top `budget` lines.
+budget_excluded() {
+  local all_pools labels image
+  all_pools="$(kubectl --request-timeout=30s get runnerpools.tuist.dev --all-namespaces -o json)"
+  labels='{}'
+  while read -r image; do
+    [ -n "$image" ] || continue
+    labels="$(jq -c --arg image "$image" --arg label "$(golden_label "$image")" '. + {($image): $label}' <<< "$labels")"
+  done < <(jq -r --argjson ann "$announcements" '[.items[].spec.image] + [$ann.items[].data // {} | .[]] | unique[]' <<< "$all_pools")
+  # The pools and Nodes go in on stdin: as arguments they can exceed ARG_MAX.
+  printf '%s\n%s\n' "$all_pools" "$nodes" | jq -nc --argjson ann "$announcements" --argjson budgets "$budgets" \
+    --argjson labels "$labels" --argjson now "$now" '
+    input as $pools | input as $nodes
+    | def repo: sub("[@:][^/]*$"; "");
+    def days: if . == null then 4611686018427387903
+      else ($now - (sub("\\.[0-9]+"; "") | fromdateiso8601)) / 86400 | if . < 0 then ceil else floor end end;
+    ([$budgets.items[].data // {} | to_entries[] | select(.value | test("^[0-9]+$"))]
+      | reduce .[] as $e ({}; if has($e.key) then . else . + {($e.key): ($e.value | tonumber)} end)) as $budget
+    | ([$ann.items[] | {ns: .metadata.namespace, data: (.data // {})}]
+      | reduce .[] as $a ({}; .[$a.ns] += $a.data)) as $upcoming
+    | [$pools.items[]
+      | (.metadata.labels // {}) as $l
+      | ($l["tuist.dev/xcode-version"] // $l["tuist.dev/xcode-bundle"] // "") as $line
+      | select($line != "" and (.spec.image // "") != "" and ((.spec.os // "") | . == "" or . == "darwin"))
+      | (($upcoming[.metadata.namespace] // {})[$line + "." + ($l["tuist.dev/runner-image-variant"] // "")] // "") as $u
+      | {fleet: .spec.fleetSelector,
+         next: (if ($l["tuist.dev/runner-image-variant"] // "") != "" and $u != "" and $u != .spec.image
+                  and ($u | repo) == (.spec.image | repo) then $u else .spec.image end),
+         sandbox: ($l["tuist.dev/macos-sandbox-template"] == "true"),
+         floor: (if .spec.autoscaling.enabled == true then (.spec.autoscaling.minWarmPoolFloor // 0) else 0 end),
+         replicas: (.spec.replicas // 0),
+         demand: .status.lastDemandAt}] as $catalog
+    | [$nodes.items[]
+      | .metadata.name as $node
+      | (.metadata.labels // {}) as $held
+      | (.metadata.labels["tuist.dev/fleet"] // "") as $fleet
+      | select($budget | has($fleet))
+      | [$catalog[] | select(.fleet == $fleet)]
+      | group_by(.next)
+      | map({next: .[0].next, sandbox: any(.[]; .sandbox), floor: (map(.floor) | add),
+             replicas: (map(.replicas) | add), age: (map(.demand | select(. != null)) | max | days),
+             held: ($held[$labels[.[0].next]] != null)})
+      | sort_by([(if .sandbox then 0 else 1 end), (
```

**File**: `.github/scripts/runner-image-staging-gate.test.sh` (modified, +68/-0)
```diff
@@ -32,6 +32,7 @@ cat > "$scratch/kubectl" <<BASH
 case " \$* " in
   *" get runnerpools.tuist.dev "*) cat "$scratch/pools.json" ;;
   *" get nodes "*) cat "$scratch/nodes.json" ;;
+  *" get configmaps "*"runner-golden-budgets"*) cat "$scratch/budgets.json" ;;
   *" get configmaps "*) cat "$scratch/announcements.json" ;;
   *" patch configmap tuist-upcoming-runner-images "*)
     ns="\$(sed -n 's/.*--namespace \\([^ ]*\\).*/\\1/p' <<< "\$*")"
@@ -112,6 +113,7 @@ expect_no_writes() {
   fi
 }
 
+echo '{"items": []}' > "$scratch/budgets.json"
 announce wait "$announced_at"
 
 hosts "b03:True:false:$repo@$old,$repo@$new" "b04:True:false:$repo@$old" "b05:True:false:$repo@$old_stacked"
@@ -166,6 +168,72 @@ expect "$old" "$old_stacked" "no announcement of the new images"
 expect_write create - "26.6.standalone" "$repo@$new" "$((announced_epoch + 600))"
 expect_write patch tuist-runners "26.6.stacked" "$repo@$new_stacked" "$((announced_epoch + 600))"
 
+# A host whose golden budget leaves a pool's line out never stages its next
+# image (2026-11-29: larch-runner-a03 held 26.0.1 on its 0.70 image all night
+# past the release's timeout), so it does not count as serving the pool. The
+# budget ranks lines by warm floor first, and bundle pools are lines too.
+fleet=tuist-tuist-rack-fleet
+bundle_old="sha256:$(printf 'e%.0s' {1..64})"
+bundle_new="sha256:$(printf 'f%.0s' {1..64})"
+other="sha256:$(printf '1%.0s' {1..64})"
+cat > "$scratch/pools.json" <<JSON
+{"items": [
+  {"metadata": {"namespace": "tuist-runners", "labels": {"tuist.dev/xcode-version": "26.6", "tuist.dev/runner-image-variant": "stacked"}},
+   "spec": {"os": "darwin", "fleetSelector": "$fleet", "image": "$repo@$old_stacked", "replicas": 1, "autoscaling": {"enabled": true, "minWarmPoolFloor": 0}}},
+  {"metadata": {"namespace": "tuist-runners", "labels": {"tuist.dev/xcode-bundle": "bundle-27", "tuist.dev/runner-image-variant": "stacked"}},
+   "spec": {"os": "darwin", "fleetSelector": "$fleet", "image": "$repo@$bundle_old", "replicas": 1, "autoscaling": {"enabled": true, "minWarmPoolFloor": 0}}},
+  {"metadata": {"namespace": "tuist-runners", "labels": {"tuist.dev/xcode-version": "27.2", "tuist.dev/runner-image-variant": "stacked"}},
+   "spec": {"os": "darwin", "fleetSelector": "$fleet", "image": "$repo@$other", "replicas": 2, "autoscaling": {"enabled": true, "minWarmPoolFloor": 1}}}
+]}
+JSON
+jq -cn --arg s "$repo@$new_stacked" --arg b "$repo@$bundle_new" --arg at "$announced_at" '{items: [{
+  metadata: {namespace: "tuist-runners", name: "tuist-upcoming-runner-images",
+    annotations: {"tuist.dev/runner-image-staging": "wait", "tuist.dev/runner-image-announced-at": $at}},
+  data: {"26.6.stacked": $s, "bundle-27.stacked": $b}}]}' > "$scratch/announcements.json"
+# $1 budget; each further argument is "<name>:<image>,<image>…" on the fleet.
+budget_hosts() {
+  local items=() name images labels image
+  jq -cn --arg fleet "$fleet" --arg budget "$1" \
+    '{items: [{metadata: {namespace: "tuist-runners"}, data: {($fleet): $budget}}]}' > "$scratch/budgets.json"
+  shift
+  for host in "$@"; do
+    IFS=: read -r name images <<< "$host"
+    labels="$(jq -cn --arg fleet "$fleet" '{"tuist.dev/fleet": $fleet}')"
+    for image in ${images//,/ }; do
+      labels="$(jq -c --arg key "$(golden "$image")" '. + {($key): "true"}' <<< "$labels")"
+    done
+    items+=("$(jq -cn --arg name "$name" --argjson labels "$labels" \
+      '{metadata: {name: $name, labels: $labels}, spec: {}, status: {conditions: [{type: "Ready", status: "True"}]}}')")
+  done
+  jq -cn '{items: $ARGS.positional | map(fromjson)}' --args "${items[@]}" > "$scratch/nodes.json"
+}
+# $1 expected 26.6 stacked digest, $2 expected bundle digest, $3 description.
+expect_budget() {
+  local actual want
+  actual="$(PATH="$scratch:$PATH" NOW=$((announced_epoch + 600)) bash "$SCRIPT" \
+    '{}' "{\"26.6\": \"$new_stacked\", \"bundle-27\": \"$bundle_new\"}" 2>/dev/null)"
+  want="$(jq -cn --arg s "$1" --arg b "$2" '{digests: {}, stacked: {"26.6": $s, "bundle-27": $b}}')"
+  if [ "$actual" != "$want" ]; then
+    echo "Expected $want for $3, got $actual." >&2
+    exit 1
+  fi
+}
+
+# Budget 1 keeps only 27.2, the line with a warm floor: neither host stages
+# 26.6 or the bundle, so neither holds those pools back.
+budget_hosts 1 "a03:$repo@$old_stacked,$repo@$bundle_old,$repo@$other" "a02:$repo@$old_stacked,$repo@$bundle_old,$repo@$other"
+expect_budget "$new_stacked" "$bundle_new" "hosts whose budget leaves both lines out"
+
+# Budget 3 keeps every line, so the hosts are waited on as before.
+budget_hosts 3 "a03:$repo@$old_stacked,$repo@$bundle_old,$repo@$other" "a02:$repo@$old_stacked,$repo@$bundle_old,$repo@$other"
+expect_budget "$old_stacked" "$bundle_old" "hosts whose budget keeps both lines"
+
+# Budget 2 keeps 27.2, then the line the host holds the next golden of: a02
+# holds the new bundle, so it keeps the bundle and leaves 26.6 out; a03 holds
+# neither and keeps 26.6 (same day, sa
```

**File**: `infra/tart-kubelet/AGENTS.md` (modified, +3/-1)
```diff
@@ -125,7 +125,9 @@ workflow code runs in the guest. Never expose host credentials or masters.
   on its current image until every Ready, schedulable Node holding the
   current image's golden label also
   holds the new one (`.github/scripts/runner-image-staging-gate.sh`, run by
-  `server-deployment.yml` before the chart upgrade), and `announce` waits for
+  `server-deployment.yml` before the chart upgrade); a Node whose golden budget
+  leaves the pool's line out never stages it and is not waited on (the gate
+  ranks lines as `rankImageLines` does), and `announce` waits for
   the same before it dispatches the release's deploy. An hour after an image
   was first announced (`tuist.dev/runner-image-announced-at-by-image`, per
   key, falling back to `tuist.dev/runner-image-announced-at`) the deploy moves
```

**File**: `infra/tart-kubelet/internal/podagent/budget.go` (modified, +3/-0)
```diff
@@ -97,6 +97,9 @@ type imageLine struct {
 // rankImageLines returns the image lines of fleet's catalog pools, best
 // first: sandbox templates, then warm floors, then the most recent demand by demandBucket, then the
 // lines this host holds, then current demand, then name.
+// The deploy's staging gate (.github/scripts/runner-image-staging-gate.sh,
+// budget_excluded) ranks the same way to tell which hosts will never stage a
+// line; change both together.
 func rankImageLines(pools []runnerPoolSpec, upcoming upcomingImages, fleet string, held map[string]struct{}, now time.Time) []imageLine {
 	byNext := map[string]*imageLine{}
 	for _, pool := range pools {
```

#### Recent Merged Pull Requests:
- **PR #15834** (2026-11-27): chore(cli): update Tuist CLI to 4.220.0-canary.35 (@tuist-automation[bot])
- **PR #15833** (2026-11-26): chore(cli): update Tuist CLI to 4.220.0-canary.34 (@tuist-automation[bot])
- **PR #15832** (2026-11-26): fix(cli): handle compound canImport conditions in dependency inspection (@musiienko)
- **PR #15831** (2026-11-26): chore(cli): update Tuist CLI to 4.220.0-canary.31 (@tuist-automation[bot])
- **PR #15830** (closed): chore(cli): update Tuist CLI to 4.220.0-canary.26 (@tuist-automation[bot])
- **PR #15829** (closed): chore(deps): bump i18next to 26.3.4 [security] (@pepicrft)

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

## X. infra): stop Kata guests waiting on flushes the host discards

**RULE**:
When implementing operations in `infra/cluster-api-provider-tuist/AGENTS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tuist/tuist. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `33b55f53`: infra): stop Kata guests waiting on flushes the host discards. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Elixir data structures, boundary deserialization, API parsing, or resource lifecycles matching `infra/cluster-api-provider-tuist/AGENTS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```elixir
// Verified production-grade fix pattern:
concurrent GitHub Actions cache saves saturated it. The drop-in names
`/opt/kata/bin/qemu-system-x86_64-tuist` as the hypervisor, a wrapper that
starts QEMU with `-global virtio-blk-device.write-cache=off`, so the guest stops
sending flushes `noflush` discards anyway (fsync 44k to 75k per second). Write
the wrapper before the drop-in, and never keep it without `noflush`: without it
write-through flushes the host after every write. runc Pods keep
```

**NEGATIVE CONSTRAINT**:
```elixir
// Induced defect failure mode:
concurrent GitHub Actions cache saves saturated it. runc Pods keep
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `33b55f53` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
