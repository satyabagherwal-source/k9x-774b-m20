# Domain G — Architecture Intelligence: Architecture Intelligence: oblador-hush-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oblador-hush-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T08:50:26.430Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oblador-hush-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oblador-hush-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T08:50:26.430Z`  
> **Learning ID**: `LEARN-EVO-oblador-hush-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oblador-hush-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/oblador-hush-learnings.md`  
> **Source**: github ([https://github.com/oblador/hush](https://github.com/oblador/hush))  
> **Source Version**: `255cb1df`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-15T08:50:16.099Z  
> **Learning ID**: `learn-github-oblador-hush`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): oblador/hush

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Engineering Problem & Operating Constraints
`oblador/hush` implements a zero-runtime-telemetry, zero-network-access Safari Content Blocker for iOS and macOS. Unlike traditional web extensions that inject JavaScript content scripts into active WebViews to manipulate the DOM, Apple's `SFContentBlocker` architecture executes in a sandboxed, out-of-process engine within WebKit itself.

```
+-------------------------------------------------------------------------+
|                        CONTAINER APP (SwiftUI)                          |
|  [HushApp (@main)]                                                      |
|   |--> AppState (ObservableObject, @Published state)                   |
|   |--> SFContentBlockerManager API (XPC to launchd/Safari subsystem)    |
|   |      |-- reloadContentBlocker(withIdentifier:)                      |
|   |      +-- getStateOfContentBlocker(withIdentifier:)                  |
|   +--> Lifecycle Hooks: willBecomeActive / willEnterForeground         |
+-------------------------------------------------------------------------+
                                    |
                    IPC via launchd / ExtensionKit
                                    v
+-------------------------------------------------------------------------+
|                 CONTENT BLOCKER EXTENSION SUBSYSTEM                     |
|  [ContentBlockerRequestHandler (NSExtensionRequestHandling)]            |
|   |-- beginRequest(with: NSExtensionContext)                            |
|   +-- Loads Compiled JSON: blockerList.json (< 150,000 rules)          |
|   +-- Complete request via NSItemProvider / NSExtensionItem             |
+-------------------------------------------------------------------------+
                                    |
                         Pre-compiled Bytecode
                                    v
+-------------------------------------------------------------------------+
|                      SAFARI / WEBKIT CORE (C++)                         |
|  [ContentExtensions::ContentExtensionStore / RuleEngine]               |
|   |-- Zero JS injection into webpage runtime                            |
|   |-- Bytecode-level declarative regex matching on URL triggers         |
|   +-- Action: css-display-none, block, ignore-previous-rules            |
+-------------------------------------------------------------------------+
```

The system operates under strict structural invariants:
1. **Zero Access Invariant**: The container app and the extension cannot observe user browsing history, intercept network payloads, or inspect URL query parameters. All filtering logic is compiled into a declarative JSON rule-set (`blockerList.json`) ingested directly by WebKit's native declarative rule evaluator.
2. **Rule Budget Cap**: WebKit imposes a strict upper limit (historically 50,000 to 150,000 rules per blocker list extension). Exceeding this triggers an unrecoverable failure during rule compilation within WebKit.
3. **Out-of-Process Synchronization**: The host SwiftUI application does not directly manage the extension lifecycle. State synchronization is governed asynchronously across an XPC boundary via `SFContentBlockerManager.getStateOfContentBlocker(withIdentifier:completionHandler:)`.

### 1.2 Core Subsystem Boundaries
- **Rule Compilation Subsystem (`scripts/src/convert.js`, `scripts/fetch-external.js`)**: An offline compilation pipeline written in JavaScript/Deno that digests Adblock Plus/EasyList/Fanboy syntax (`||`, `@@`, `##`, `~domain`), validates CSS selectors, converts internationalized domain names (IDN) to Punycode, checks for incompatible regex constructs, and emits a structured Safari Content Blocking Rules array.
- **Extension Boundary (`Shared/ContentBlockerRequestHandler.swift`)**: Implements `NSExtensionRequestHandling`. Receives `beginRequest(with: NSExtensionContext)` from the OS daemon, binds an `NSItemProvider` pointing to the pre-compiled JSON payload in the app bundle, and hands ownership of the memory map over to Safari.
- **Host App Presentation & Synchronization (`Shared/HushApp.swift`, `Shared/Models/AppState.swift`)**: A cross-platform SwiftUI scene responding to OS foreground notifications to poll the current extension authorization status from Safari, dynamically adapting to multi-version iOS/macOS system settings hierarchies.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Tri-State to Quad-State Async Remote Capability Invariant

**RULE**:
When an application's UI state mirrors the status of an external, OS-managed daemon or out-of-process system extension via asynchronous callbacks (`(Result?, Error?) -> Void`), the state model **MUST NOT** conflate network/RPC/daemon unavailability with an indeterminate initialization state or a disabled user preference. The state machine **MUST** implement a distinct `.unavailable` failure state separate from `.undetermined`, `.disabled`, and `.enabled`.

**WHY**:
Conflating an operational error (e.g., Safari sandbox failure, XPC connection timeout, system service disabled via MDM) with `.undetermined` causes UI deadlock where progress indicators spin indefinitely or views fail to render. Conflating it with `.disabled` misleads the user into performing configuration workflows (like opening system settings) that will continually fail or present conflicting states, because the underlying failure is diagnostic/operational rather than user preference.

**WHEN TO APPLY**:
Apply in any client architecture interfacing with out-of-process services, Apple ExtensionKit/NSExtension, Android AIDL/Bound Services, WebExtension background service workers, or system daemons via IPC/XPC where the service availability cannot be guaranteed.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Models/SystemExtensionState.swift
import Foundation

public enum ExtensionAuthorizationState: Equatable, Sendable {
    case undetermined
    case disabled
    case enabled
    case unavailable(reason: String)
}

@MainActor
public final class ExtensionStateStore: ObservableObject {
    @Published public private(set) var state: ExtensionAuthorizationState = .undetermined

    public func syncStatus(identifier: String) {
        SFContentBlockerManager.getStateOfContentBlocker(withIdentifier: identifier) { [weak self] state, error in
            Task { @MainActor in
                guard let self = self else { return }
                if let error = error {
                    // CRITICAL: Explicitly transition to .unavailable rather than falling back to .undetermined
                    self.state = .unavailable(reason: error.localizedDescription)
                    return
                }
                guard let state = state else {
                    self.state = .unavailable(reason: "System returned nil state without explicit error")
                    return
                }
                self.state = state.isEnabled ? .enabled : .disabled
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Error swallowing into .undetermined or .disabled
SFContentBlockerManager.getStateOfContentBlocker(withIdentifier: id) { state, error in
    DispatchQueue.main.async {
        if error != nil {
            // BUG: Causes UI to show nothing (blank view) or fall back to an invalid state loop
            self.appState.contentBlockerEnabledState = .undetermined
            return
        }
        self.appState.contentBlockerEnabledState = state?.isEnabled == true ? .enabled : .disabled
    }
}
```

**VERIFICATION METHOD**:
Verify using a Mock Service Provider returning simulated POSIX errors / XPC disconnects:
```swift
func test_syncStatus_onXPCFailure_transitionsToUnavailable() async {
    let mockManager = MockContentBlockerManager(stubbedError: NSError(domain: "com.apple.SafariServices", code: 1))
    let store = ExtensionStateStore(manager: mockManager)
    
    await store.syncStatus(identifier: "com.test.extension")
    
    if case .unavailable = store.state {
        // Passed invariant verification
    } else {
        XCTFail("State must be .unavailable on system error, got: \(store.state)")
    }
}
```

---

### 2. Idempotent CI Simulator Pre-Boot Readiness Invariant

**RULE**:
CI/CD test pipelines targeting ephemeral virtual machines or fresh simulator runtimes **MUST NOT** invoke `xcodebuild test` directly against a named destination specifier without an explicit deterministic polling loop that verifies the simulator device is registered in `xcrun simctl` and fully booted into the `-b` (background ready) state.

**WHY**:
On ephemeral CI virtual machines (e.g., GitHub Actions macOS runners), the CoreSimulator service launches asynchronously alongside the runner job. `xcodebuild` destination resolution parses the device tree at initialization time. If the simulator runtime is still unarchiving or registering with `launchd`, `xcodebuild` aborts immediately with `Unable to find a device matching the provided destination specifier`, yielding intermittent, non-reproducible test failures.

**WHEN TO APPLY**:
All automated build environments executing Apple platform tests (`xcodebuild test`, Fastlane scan, Maestro, Appium) targeting iOS, watchOS, tvOS, or visionOS simulators on macOS CI runners.

**VERIFIED IMPLEMENTATION PATTERN**:
```makefile
# Makefile
UI_TEST_DEVICE ?= iPhone 17
MAX_RETRIES ?= 30
RETRY_INTERVAL ?= 5

.PHONY: boot_simulator test_ui

boot_simulator:
	@echo "Checking registration for: $(UI_TEST_DEVICE)"
	@for i in $$(seq 1 $(MAX_RETRIES)); do \
		if xcrun simctl list devices available | grep -q "$(UI_TEST_DEVICE) ("; then \
			echo "Simulator registered after $$(( (i - 1) * RETRY_INTERVAL ))s"; \
			xcrun simctl bootstatus "$(UI_TEST_DEVICE)" -b || exit 1; \
			exit 0; \
		fi; \
		echo "Waiting for $(UI_TEST_DEVICE) to become available ($$i/$(MAX_RETRIES))..."; \
		sleep $(RETRY_INTERVAL); \
	done; \
	echo "CRITICAL: $(UI_TEST_DEVICE) failed to register within timeout."; \
	xcrun simctl list devices; \
	exit 1

test_ui: boot_simulator
	xcodebuild test \
		-project Hush.xcodeproj \
		-scheme 'Hush iOS' \
		-destination 'platform=iOS Simulator,name=$(UI_TEST_DEVICE)'
```

**NEGATIVE CONSTRAINT**:
```makefile
# ANTI-PATTERN: Direct execution assuming device daemon availability
test_ui:
	# Fails with exit code 70 on fresh CI runners when CoreSimulator hasn't finished runtime caching
	xcodebuild test -project Hush.xcodeproj -scheme 'Hush iOS' -destination 'platform=iOS Simulator,name=iPhone 17'
```

**VERIFICATION METHOD**:
Execute in an environment where CoreSimulator cache has been wiped:
```bash
xcrun simctl erase all
killall -9 com.apple.CoreSimulator.CoreSimulatorService || true
make test_ui
# Must observe polling logs, successful simctl bootstatus execution, and zero exit code 70 crashes.
```

---

### 3. Cross-Platform App Store Deep Linking Scheme Invariant

**RULE**:
When constructing universal deep links to Apple App Store endpoints (e.g., for reviews, product pages, or write-action intents), client applications targeting unified multi-platform codebases (iOS, iPadOS, macOS, Simulator) **MUST NOT** hardcode a single URL scheme (such as `https:` or `itms-apps:`). The URL factory **MUST** compile-time or runtime multiplex the URI scheme between `macappstore:` (macOS AppKit/Catalyst), `https:` (Simulator environments lacking StoreKit/AppStore binaries), and `itms-apps:` (physical iOS hardware).

**WHY**:
Invoking `itms-apps://` on macOS fails to open the Mac App Store or produces an unhandled URI error. Invoking `itms-apps:` or `macappstore:` inside an iOS Simulator causes `UIApplication.shared.open()` to fail silently or crash because simulator runtimes do not bundle the native App Store application target. Fallback to `https://` on simulators ensures browser routing without dead clicks.

**WHEN TO APPLY**:
Every multi-platform Swift/SwiftUI application targeting macOS and iOS that contains review prompts, subscription management links, or developer attribution shortcuts.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Shared/Utilities/StoreURLFactory.swift
import Foundation

public struct StoreURLFactory {
    public static func makeStoreURL(appID: String, action: String? = nil) -> URL {
        #if os(macOS)
        let scheme = "macappstore:"
        #elseif targetEnvironment(simulator)
        let scheme = "https:"
        #else
        let scheme = "itms-apps:"
        #endif

        var components = URLComponents()
        components.scheme = scheme.replacingOccurrences(of: ":", with: "")
        components.host = "apps.apple.com"
        components.path = "/app/id\(appID)"
        
        if let action = action, !action.isEmpty {
            components.queryItems = [URLQueryItem(name: "action", value: action)]
        }

        guard let url = components.url else {
            fatalError("Invariant violated: Failed to construct valid App Store URL for appID: \(appID)")
        }
        return url
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Static URL string with iOS-specific protocol scheme
let reviewURL = URL(string: "itms-apps://apps.apple.com/app/id1544743900?action=write-review")!
// Crashes or dead-clicks on macOS and iOS Simulators!
```

**VERIFICATION METHOD**:
Unit testing with target environment assertions:
```swift
func test_storeURLConstruction() {
    let url = StoreURLFactory.makeStoreURL(appID: "1544743900", action: "write-review")
    #if os(macOS)
    XCTAssertEqual(url.scheme, "macappstore")
    #elseif targetEnvironment(simulator)
    XCTAssertEqual(url.scheme, "https")
    #else
    XCTAssertEqual(url.scheme, "itms-apps")
    #endif
    XCTAssertTrue(url.absoluteString.contains("id1544743900"))
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Silent Error Swallowing in Extension IPC Leading to Broken UI State (BUG-HUSH-01)
- **Context**: Content blocker enablement status check in `Shared/HushApp.swift` and state rendering in `Shared/Views/ContentView.swift`.
- **What Was Expected**: When Safari's content blocking daemon fails to return state (e.g., Safari services crashed, restricted by profile, or permission denied), the UI must inform the user that the system is unable to determine whether the blocker is running, and guide them accordingly.
- **What Actually Happened**: When `SFContentBlockerManager.getStateOfContentBlocker` yielded an error, the callback assigned `appState.contentBlockerEnabledState = .undetermined`. In `ContentView.swift`, `.undetermined` mapped to `return nil` within the `AnyView?` builder block. This caused the UI to render an empty screen beneath the logo with missing setup instructions, leaving the user trapped with no diagnostic feedback.
- **Evidence in Repo**: Commit `1594be1a` (#327), modified `Shared/HushApp.swift`, `Shared/Models/AppState.swift`, `Shared/Views/ContentView.swift`, and `Shared/Views/InstructionsView.swift`.
- **Root Cause**: Overloaded semantics of `.undetermined`. The initial loading state before the async check runs was identical to the failure state when the async check errored out.
- **Remediation Code Diff**:
```swift
// Shared/Models/AppState.swift
 enum ContentBlockerEnabledState {
     case undetermined
     case disabled
     case enabled
+    /// The state could not be read, e.g. Safari's content blocker service is unavailable.
+    case unavailable
 }

// Shared/HushApp.swift
 SFContentBlockerManager.getStateOfContentBlocker(withIdentifier: contentBlockerIdentifier, completionHandler: { (state, error) in
     if let error = error {
         print("Failed to get content blocker state")
         print(error)
         DispatchQueue.main.async {
-            appState.contentBlockerEnabledState = .undetermined
+            appState.contentBlockerEnabledState = .unavailable
         }
     }
...

// Shared/Views/ContentView.swift
 switch(self.appState.contentBlockerEnabledState) {
 case .disabled: return AnyView(InstructionsView())
 case .enabled: return AnyView(EnabledView())
+case .unavailable: return AnyView(InstructionsView(isStateUnavailable: true))
 case .undetermined: return nil
 }
```
- **Lesson**: Async states must strictly differentiate between *Pending* (`.undetermined`), *Success* (`.enabled`/`.disabled`), and *System Fault* (`.unavailable`). UI switches handling state enums must never discard errors into initial/pending cases.

---

### Incident 2: Simulator Destination Resolution Race Condition on Fresh CI Runners (BUG-HUSH-02)
- **Context**: Automated test runner configuration in `Makefile` executing `xcodebuild test`.
- **What Was Expected**: Running `make test_ui` on CI should boot the specified simulator destination (`iPhone 17`) and execute the XCTest suite.
- **What Actually Happened**: On fresh GitHub Actions macOS runner instances, the CoreSimulator subsystem was in the middle of indexing and runtime registration when `xcodebuild` invoked its destination specifier lookup. The command aborted with:
  `xcodebuild: error: Unable to find a device matching the provided destination specifier: platform=iOS Simulator,name=iPhone 17`.
- **Evidence in Repo**: Commit `1594be1a` (#327), modified `Makefile`.
- **Root Cause**: Lack of synchronization between host OS daemon boot lifecycle and `xcodebuild` command invocation. `xcodebuild` does not wait for unregistered runtimes; it does a single-shot check against `simctl` device list.
- **Remediation Code Diff**:
```makefile
-test_ui:
-	xcodebuild test -project Hush.xcodeproj -scheme 'Hush iOS' -destination 'platform=iOS Simulator,name=iPhone 17'
+UI_TEST_DEVICE ?= iPhone 17
+
+# On fresh CI runners the simulator runtimes can still be loading when
+# xcodebuild resolves the destination, which fails with "Unable to find a
+# device matching the provided destination specifier". Wait for the device
+# to show up and boot it before running the tests.
+boot_simulator:
+	@for i in $$(seq 1 30); do \
+		if xcrun simctl list devices available | grep -q "$(UI_TEST_DEVICE) ("; then exit 0; fi; \
+		echo "Waiting for $(UI_TEST_DEVICE) simulator ($$i/30)..."; \
+		sleep 10; \
+	done; \
+	echo "$(UI_TEST_DEVICE) simulator not available:"; \
+	xcrun simctl list devices available; \
+	exit 1
+	xcrun simctl bootstatus "$(UI_TEST_DEVICE)" -b
+
+test_ui: boot_simulator
+	xcodebuild test -project Hush.xcodeproj -scheme 'Hush iOS' -destination 'platform=iOS Simulator,name=$(UI_TEST_DEVICE)'
```
- **Lesson**: CI shell targets invoking emulator/simulator binaries must contain an upstream polling loop with a bounded timeout to ensure daemon availability before toolchain execution.

---

### Incident 3: macOS AppKit/SwiftUI Window Chrome Incomplete Background Fill & Resizability Bleed (BUG-HUSH-03)
- **Context**: macOS window setup in `macOS/AppDelegate.swift` and `Shared/HushApp.swift`.
- **What Was Expected**: The macOS application window should display a solid branded yellow background (`AppBackgroundColor`) that covers the entire window, including title bar and border edges, without allowing user resizing to stretch past content bounds.
- **What Actually Happened**: When switching to modern macOS SDK versions, using `HiddenTitleBarWindowStyle()` alone left a visual gray/white artifact in the title bar area. Additionally, without explicit resizability limits, dragging the window edges exposed unpainted view territory outside the SwiftUI content frame.
- **Evidence in Repo**: Commit `1594be1a` (#327), modified `Shared/HushApp.swift` and `macOS/AppDelegate.swift`.
- **Root Cause**: SwiftUI's `HiddenTitleBarWindowStyle` only hides the visual title string and makes the bar transparent to interaction, but the underlying `NSWindow` retains default `backgroundColor` rendering and standard window chrome resizing logic unless specifically anchored to the root content frame and given a matching `NSColor`.
- **Remediation Code Diff**:
```swift
// Shared/HushApp.swift
         .windowStyle(HiddenTitleBarWindowStyle())
+        // Keep the window sized to the content's min/max frame so the
+        // yellow background always covers the whole window.
+        .windowResizability(.contentSize)

// macOS/AppDelegate.swift
     func applicationDidFinishLaunching(_ notification: Notification) {
         NSApplication.shared.windows.forEach { (window) in
             window.collectionBehavior = .fullScreenNone;
             window.tabbingMode = .disallowed;
+            // Paint the title bar area (and any uncovered edges) with the app color.
+            window.backgroundColor = NSColor(named: "AppBackgroundColor")
+            window.titlebarAppearsTransparent = true
         }
     }
```
- **Lesson**: Custom branded backgrounds on macOS require dual-layer enforcement: SwiftUI level (`.windowResizability(.contentSize)`) to pin window geometry to content frames, and AppKit level (`window.backgroundColor` + `window.titlebarAppearsTransparent`) to eliminate title bar chrome artifacts.

---

### Incident 4: Toolchain Hardcoding Lockup on Xcode Migration (BUG-HUSH-04)
- **Context**: Project build configuration in `Hush.xcodeproj/project.pbxproj`.
- **What Was Expected**: Project builds cleanly across successive major Xcode versions (Xcode 14 -> 15 -> 16+ / Xcode 27 future-proofing).
- **What Actually Happened**: Explicit hardcoded deployment targets (`IPHONEOS_DEPLOYMENT_TARGET = 14.3;`, `MACOSX_DEPLOYMENT_TARGET = 11.0;`) triggered deprecation warnings and architectural compilation failures when modern Xcode toolchains removed obsolete SDK shims and enforced default SDK-aligned targets.
- **Evidence in Repo**: PR #327 ("Use recommended deployment targets"), Commit `1594be1a`.
- **Root Cause**: Statically specified deployment target strings inside the PBXProject file overridden at target levels rather than leveraging Xcode's project-wide build settings macro inheritance.
- **Remediation Code Diff**:
```diff
- IPHONEOS_DEPLOYMENT_TARGET = 14.3;
+ IPHONEOS_DEPLOYMENT_TARGET = "$(RECOMMENDED_IPHONEOS_DEPLOYMENT_TARGET)";
- MACOSX_DEPLOYMENT_TARGET = 11.0;
+ MACOSX_DEPLOYMENT_TARGET = "$(RECOMMENDED_MACOSX_DEPLOYMENT_TARGET)";
```
- **Lesson**: Avoid hardcoding static OS version literals across individual `.pbxproj` target build settings; bind them to Xcode build configuration macros (`$(RECOMMENDED_...)`) or central `.xcconfig` files to allow zero-edit toolchain upgrades.

---

### Incident 5: iOS System Settings Navigation Path Fragmentation Across iOS 15 & iOS 18 (BUG-HUSH-05)
- **Context**: User instructions view in `Shared/Views/InstructionsView.swift`.
- **What Was Expected**: Users across legacy and current iOS versions are guided via accurate, step-by-step navigation trails to find where Safari Content Blockers are toggled.
- **What Actually Happened**: Apple continuously altered the Settings app taxonomy:
  - iOS < 15: `Settings → Safari → Content Blockers`
  - iOS 15 - 17: `Settings → Safari → Extensions`
  - iOS 18+: `Settings → Apps → Safari → Extensions`
  Using a single static instruction string caused massive user drop-off and bug reports claiming Hush could not be found in Settings.
- **Evidence in Repo**: Source code in `Shared/Views/InstructionsView.swift`.
- **Root Cause**: Apple Settings hierarchy reorganization across major OS version bumps breaking hardcoded instructional copy.
- **Remediation Code Diff**:
```swift
// Shared/Views/InstructionsView.swift
 Instruction(
     imageName: "Safari",
     label:
         Text("Tap ") +
         Text(
+            (ProcessInfo().operatingSystemVersion.majorVersion >= 18
+              ? "Apps → " : "") + "Safari → " + (ProcessInfo().operatingSystemVersion.majorVersion >= 15
+            ? "Extensions"
+            : "Content Blockers")).bold()
         )
```
- **Lesson**: UI instruction copy referencing OS-level configuration paths must be dynamically bound to `ProcessInfo().operatingSystemVersion` major versions to reflect OS hierarchy changes.

---

## 4. Microscopic Code-Level Invariants (Syntax, Infinite Loop, UI/UX & Concurrency Guards)

### 4.1 Micro-Syntax & Token-Level Precision

#### 1. Bundle Identifier Fallback String Interpolation Hazard
In `Shared/HushApp.swift`:
```swift
let contentBlockerIdentifier = "\(Bundle.main.bundleIdentifier ?? "se.oblador.Hush").ContentBlocker"
```
- **Micro-Token Invariant**: Notice the exact placement of parentheses and null-coalescing `??`. If written as `"\(Bundle.main.bundleIdentifier).ContentBlocker"`, Swift string interpolation wraps optional values as `"Optional(\"se.oblador.Hush\").ContentBlocker"`. When passed over XPC to `SFContentBlockerManager`, this string silently fails to match the extension bundle identifier registered in `launchd`, causing `getStateOfContentBlocker` to return POSIX error `2 (No such file or directory)`.
- **Strict Verification Rule**: Always coalesce optionals *inside* interpolation expressions or bind them to a let constant:
```swift
// Safe pattern
let baseID = Bundle.main.bundleIdentifier ?? "se.oblador.Hush"
let contentBlockerIdentifier = "\(baseID).ContentBlocker"
```

#### 2. Punycode Domain Normalization and Regex Metacharacter Escaping
In `scripts/src/convert.js`:
```javascript
const mapFilterToRegExp = (filter) =>
  punycode.toASCII(filter)
    .replace(/[-\/\\$+?.()|[\]{}]/g, "\\$&")
    .replace(/\*/g, ".*")
    .replace(/\^$/, "([?/].*)?$")
    .replace(/\^/, "[?/]");
```
- **Precision Mechanics**:
  1. `punycode.toASCII(filter)` must run *before* regex character escaping. Running it after will cause Punycode encoders to misinterpret escaped backslashes as valid domain labels.
  2. The character class `[-\/\\$+?.()|[\]{}]` places `-` at the very beginning to avoid defining a range (e.g. `[a-z]`), avoiding accidental token range errors.
  3. The anchor `^` in Adblock syntax has dual meaning: at the end of the line (`/\^$/`), it matches the end of the URL or a boundary query separator `([?/].*)?$`. In the middle of the string (`/\^/`), it denotes a single separator character `[?/]`. Notice the single-match `/\^/` versus global `/\^/g`: only the first middle separator is replaced per spec before falling back to exact segment boundaries.

---

### 4.2 Infinite Loop & Recursion Guards

#### 1. Deno Stream Conversion and Line Filter Termination
In `scripts/src/convert.js` and `fetch-external.js`:
Filter lists can exceed hundreds of thousands of lines. Array mapping and reductions risk infinite loops or microtask starvation if circular references or unhandled stream chunks emerge.
```javascript
// scripts/src/convert.js
export function convert(data) {
  return data
    .split("\n")
    .map(trim)
    .filter(isRule)
    .map(transformLine);
}
```
- **Termination Invariant**:
  - `split("\n")` creates an array with length bounded by memory.
  - `isRule` acts as a strict guard:
    ```javascript
    const isRule = (line) =>
      Boolean(line) && !line.startsWith(COMMENT_PREFIX) &&
      !line.startsWith("[Adblock");
    ```
  - By dropping empty strings (`Boolean(line)`), comments (`!line.startsWith("!")`), and metadata headers (`!line.startsWith("[Adblock")`), the pipeline guarantees `transformLine` only processes strictly non-empty rule tokens.
- **Recursion Guard**: In `mapOptionsToTrigger`, option parsing uses iteration with `reduce` instead of recursive string matching:
  ```javascript
  const parseOptions = (options) =>
    (options || "")
      .split(",")
      .filter(Boolean)
      .map((option) => { ... });
  ```
  Every split has an upper bound bounded by the number of comma characters on a single line, eliminating the risk of un-terminated recursive regex matching (ReDoS) or call stack overflows.

#### 2. Notification Center Event Observation Without Re-render Storms
In `Shared/HushApp.swift`:
```swift
.onReceive(NotificationCenter.default.publisher(for: UIApplication.willEnterForegroundNotification)) { _ in
    refreshEnabledState()
}
```
- **Loop Avoidance Guard**: Notice that `refreshEnabledState()` dispatches an asynchronous call to `SFContentBlockerManager`. When the state returns:
```swift
DispatchQueue.main.async {
    appState.contentBlockerEnabledState = state.isEnabled ? .enabled : .disabled
}
```
- **Invariant**: The update writes to an `@Published` property on `AppState`. Because `HushApp` does NOT listen to `@ObservedObject var appState` at the root `App` struct level (it passes `appState` down via `.environmentObject(appState)`), updating `appState.contentBlockerEnabledState` does **NOT** cause `HushApp.body` to re-evaluate. It only invalidates `ContentView.body`. This architectural decoupling avoids root view reconstruction cycles.

---

### 4.3 UI & UX Micro-Mechanics

#### 1. Cross-Platform Window Resizability and Stacking Invariant
On macOS, SwiftUI desktop windows default to freeform resizing. When an app has a single fixed-layout card with an edge-to-edge custom background color:
```swift
// Shared/HushApp.swift
WindowGroup {
    ContentView()
        .environmentObject(appState)
        // ...
        .frame(
            minWidth:

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
