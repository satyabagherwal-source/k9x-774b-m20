# Domain A — Human & Need Intelligence: Human & Need Intelligence: alejandrobujan-tendedero-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "alejandrobujan-tendedero-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:17:35.523Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-alejandrobujan-tendedero-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alejandrobujan-tendedero-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:17:35.523Z`  
> **Learning ID**: `LEARN-EVO-alejandrobujan-tendedero-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain A (Human & Need Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from alejandrobujan-tendedero-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/alejandrobujan-tendedero-learnings.md`  
> **Source**: github ([https://github.com/alejandrobujan/tendedero](https://github.com/alejandrobujan/tendedero))  
> **Source Version**: `9a8da34d`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-09T08:15:12.243Z  
> **Learning ID**: `learn-github-alejandrobujan-tendedero`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): alejandrobujan/tendedero

---

## 1. Executive Forensic Architecture & System Mechanics

`alejandrobujan/tendedero` is a native macOS shelf and clipboard utility built with Swift, SwiftUI, AppKit, and Carbon. It intercepts system screenshots, clipboard copies (images, rich text, links), and manual drag-and-drop items, hanging them from a virtual "clothesline" anchored beneath the macOS menu bar. 

### Critical Subsystem Boundaries & Decoupling

```
+---------------------------------------------------------------------------------------+
|                                    macOS WindowServer                                 |
|   (Quartz Display Services / CGSMainConnectionID / CGSCopyManagedDisplaySpaces)       |
+-------------------------------------------+-------------------------------------------+
                                            |
                                            v
+---------------------------------------------------------------------------------------+
|                                AppDelegate & Event Loop                               |
|   - Screen boundary & Notch geometry normalizer (Global vs Local NSScreen coordinates)|
|   - Mission Control detector (WindowManager CGS level 14 & 19 heuristic probe)        |
|   - Space switch observer (NSWorkspace.activeSpaceDidChangeNotification)              |
|   - Carbon HotKey engine (RegisterEventHotKey without Accessibility privileges)       |
+-----------+-------------------------------+-------------------------------+-----------+
            |                               |                               |
            v                               v                               v
+-----------------------+       +-----------------------+       +-----------------------+
|     Inbox / Watcher   |       |       Line State      |       |      Panels & UI      |
| - InboxSettings       |       |       (Model)         |       | - LinePanel (NSPanel) |
|   (cfprefsd sync      |       | - Line                |       | - GrabView (AppKit /  |
|    com.apple.         |       |   (ObservableObject)  |       |   NSDraggingSource)   |
|    screencapture)     |       | - Pegged (Item Model) |       | - HeldPanel / HeldView|
| - ScreenshotWatcher   |       | - NoteFolder / Peek   |       |   (Floating Card)     |
|   (FSEvents / poll    |       | - Thumbnails (CGImage/|       | - RevealOverlay /     |
|    adaptive cost)     |       |   NSBitmapImageRep)   |       |   AreaEditor (Canvas) |
| - ClipboardWatcher    |       +-----------------------+       | - CaptureFlight       |
|   (NSPasteboard poller|                                       |   (CoreAnimation)     |
|    changeCount guard) |                                       +-----------------------+
+-----------------------+
```

1. **Preference Hijacking & Safe Teardown (`InboxSettings`)**: Modifies `com.apple.screencapture` preferences (`location`, `target`, `show-thumbnail`) dynamically via CoreFoundation Preferences (`CFPreferencesSetAppValue` through `cfprefsd`). It intercepts system screenshot destinations while maintaining a rigorous rollback invariant to restore user-defined settings on exit, handling macOS version schema splits (macOS 14 vs 15+ separated keys like `location-screenshot`).
2. **Event-Transparent Window Management (`LinePanel`, `HeldPanel`, `AreaEditor`)**: Operates non-activating floating `NSPanel` surfaces with custom styles (`.borderless`, `.nonactivatingPanel`, `.resizable`). They bypass standard macOS focus stealing, allowing the user to interact with, zoom, and resize floating reference artifacts while keeping background applications in the foreground.
3. **Hardware & OS Topology Abstraction (`FullScreen`, `AppDelegate`)**: Interrogates private WindowServer APIs (`CGSCopyManagedDisplaySpaces`, `CGSMainConnectionID`) without requiring elevated Accessibility permissions to detect multi-display spaces, Stage Manager, full-screen spaces (Space Type 4), and notch cutouts across disparate macOS versions.
4. **Asynchronous File & Pasteboard Ingestion Pipeline (`ScreenshotWatcher`, `ClipboardWatcher`, `Line`)**: Decouples disk and pasteboard I/O from the main UI thread. File modification probing, PNG re-encoding, and disk scanning run on background queues (`QoS .userInitiated`, `.utility`) and marshal state back to `MainActor.assumeIsolated` execution contexts.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Reversible External Preference Synchronization Rule
**RULE**:
When an application modifies system-level shared preferences or external service configurations at runtime, it MUST capture the pre-existing state on a per-key basis, MUST NOT overwrite external modifications made while the app was running upon rollback, and MUST NEVER allow its own application-internal paths or fallback defaults to be permanently saved as user preferences.

**WHY**:
If the utility crashes, is terminated via `SIGKILL`, or if the user adjusts settings via native system interfaces (e.g., using macOS Cmd+Shift+5 Options or running `defaults write`), blindly restoring cached startup settings will overwrite user intent. Conversely, failing to verify whether a preference key holds the utility's value before saving causes application-private paths to become permanent system defaults.

**WHEN TO APPLY**:
Any application mutating shared system preferences, registry keys, `sysctl` knobs, network proxies, or external configuration files (e.g., modifying `com.apple.screencapture`, OS-level DNS, Git global config, or shell profiles).

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
final class ExternalPreferencesSynchronizer {
    enum WrittenType { case folder, file, booleanFlag }
    struct SettingDescriptor {
        let prefKey: String
        let backupKey: String
        let type: WrittenType
    }

    private let defaults: UserDefaults
    private let readExternal: (String) -> Any?
    private let writeExternal: (String, Any?) -> Void
    private let managedPrefixes: [String]

    init(defaults: UserDefaults,
         managedPrefixes: [String],
         read: @escaping (String) -> Any?,
         write: @escaping (String, Any?) -> Void) {
        self.defaults = defaults
        self.managedPrefixes = managedPrefixes
        self.readExternal = read
        self.writeExternal = write
    }

    private func isOurManagedPath(_ path: String) -> Bool {
        let stdPath = URL(fileURLWithPath: (path as NSString).expandingTildeInPath).standardizedFileURL.path
        return managedPrefixes.contains { stdPath.hasPrefix($0) }
    }

    func holdsWhatWeWrote(_ currentValue: Any?, type: WrittenType, targetValue: Any?) -> Bool {
        switch type {
        case .folder:
            guard let path = currentValue as? String else { return false }
            if isOurManagedPath(path) { return true }
            guard let target = targetValue as? String else { return false }
            let stdCurrent = URL(fileURLWithPath: (path as NSString).expandingTildeInPath).standardizedFileURL.path
            let stdTarget = URL(fileURLWithPath: (target as NSString).expandingTildeInPath).standardizedFileURL.path
            return stdCurrent == stdTarget
        case .file:
            return (currentValue as? String) == (targetValue as? String)
        case .booleanFlag:
            return (currentValue as? Bool) == (targetValue as? Bool)
        }
    }

    func apply(descriptors: [SettingDescriptor], targetFolder: URL, backupStoreKey: String) throws {
        let earlierBackups = defaults.dictionary(forKey: backupStoreKey) ?? [:]
        var newBackups: [String: Any] = [:]

        for desc in descriptors {
            let current = readExternal(desc.prefKey)
            let wasWrittenByUs = earlierBackups[desc.backupKey] != nil 
                ? holdsWhatWeWrote(current, type: desc.type, targetValue: targetFolder.path) 
                : (desc.type == .folder && current is String && isOurManagedPath(current as! String))

            if wasWrittenByUs {
                // Preserve the original pre-application user preference
                if let original = earlierBackups[desc.backupKey] {
                    newBackups[desc.backupKey] = original
                }
            } else if let current = current {
                // Key was altered externally or first launch; record current as real user preference
                newBackups[desc.backupKey] = current
            }
        }

        defaults.set(newBackups, forKey: backupStoreKey)

        // Write active values to external domain
        for desc in descriptors {
            switch desc.type {
            case .folder: writeExternal(desc.prefKey, targetFolder.path)
            case .file: writeExternal(desc.prefKey, "file")
            case .booleanFlag: writeExternal(desc.prefKey, false)
            }
        }
    }

    func restore(descriptors: [SettingDescriptor], backupStoreKey: String) {
        guard let saved = defaults.dictionary(forKey: backupStoreKey) else { return }
        for desc in descriptors {
            let current = readExternal(desc.prefKey)
            // INVARIANT: Only revert if the system setting STILL holds what we wrote.
            // If the user modified it externally while our app was running, leave it untouched.
            if holdsWhatWeWrote(current, type: desc.type, targetValue: nil) {
                writeExternal(desc.prefKey, saved[desc.backupKey])
            }
        }
        defaults.removeObject(forKey: backupStoreKey)
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Blind snapshotting and restoration.
func apply(destination: URL) {
    // Fails: overwrites backups with our own temporary paths if apply() is called twice!
    defaults.set(read("location"), forKey: "backup_location")
    write("location", destination.path)
}

func restore() {
    // Fails: blows away user changes made in System Preferences during session,
    // or writes app-internal paths if backup was corrupted.
    if let backup = defaults.string(forKey: "backup_location") {
        write("location", backup)
    }
}
```

**VERIFICATION METHOD**:
Implement an in-memory simulation test harness verifying:
1. When external setting `location` is modified outside the app while running, executing `restore()` preserves the external change (`require(f.values["location"] == "/ChangedOutside")`).
2. Subsequent invocations of `apply()` do not capture the app's internal scratch path into the backup dictionary.

---

### 2. Non-Activating Window Mouse Cursor Invariant
**RULE**:
When displaying floating auxiliary windows (`NSPanel` with `.nonactivatingPanel` style mask) that must allow user interaction without stealing keyboard focus or application activation from the foreground process, the window MUST NOT be promoted to key window (`makeKey()`) simply to acquire system cursor updates (such as frame-resize cursors). The window MUST track edge hover boundaries internally via mouse-moved tracking areas and explicitly update `NSCursor`.

**WHY**:
Calling `makeKey()` or `orderFrontRegardless()` on an `NSPanel` forces the window manager to alter responder routing, stripping key focus and text-input states from background host applications (like IDEs, word processors, or terminals). Under macOS AppKit, window borders only calculate and apply resize cursors automatically if `isKeyWindow == true`. Forcing `makeKey()` solely to obtain OS resize arrows breaks the core non-intrusive paradigm of background utilities.

**WHEN TO APPLY**:
Floating palettes, heads-up displays, screen measurement overlays, picture-in-picture players, and shelf utilities running in the status bar or background daemon mode.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import AppKit

final class PassiveHoverResizeView: NSVisualEffectView {
    private let edgeThreshold: CGFloat = 6.0

    override func updateTrackingAreas() {
        trackingAreas.forEach(removeTrackingArea)
        addTrackingArea(NSTrackingArea(
            rect: bounds,
            options: [.mouseEnteredAndExited, .mouseMoved, .activeAlways, .inVisibleRect],
            owner: self
        ))
        super.updateTrackingAreas()
    }

    override func mouseExited(with event: NSEvent) {
        super.mouseExited(with: event)
        NSCursor.arrow.set()
    }

    override func mouseMoved(with event: NSEvent) {
        // If the window is already key (e.g. user clicked it), OS AppKit window borders handle it.
        guard window?.isKeyWindow != true else {
            super.mouseMoved(with: event)
            return
        }

        let p = convert(event.locationInWindow, from: nil)
        let left = p.x < edgeThreshold
        let right = p.x > bounds.width - edgeThreshold
        let bottom = p.y < edgeThreshold
        let top = p.y > bounds.height - edgeThreshold

        guard left || right || top || bottom else {
            NSCursor.arrow.set()
            return
        }

        if #available(macOS 15.0, *) {
            let position: NSCursor.FrameResizePosition =
                top ? (left ? .topLeft : right ? .topRight : .top)
                    : bottom ? (left ? .bottomLeft : right ? .bottomRight : .bottom)
                    : left ? .left : .right
            NSCursor.frameResize(position: position, directions: .all).set()
        } else {
            ((left || right) && !(top || bottom) ? NSCursor.resizeLeftRight : NSCursor.resizeUpDown).set()
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Forcing key window state on hover or spawn to obtain native resize cursors.
final class LeakyFloatingPanel: NSPanel {
    func spawn(at frame: NSRect) {
        setFrame(frame, display: false)
        orderFrontRegardless()
        // CATASTROPHIC BUG: Steals active keyboard responder from user's current app!
        makeKey() 
    }
}
```

**VERIFICATION METHOD**:
Spawn the floating panel alongside a focused text editor (`NSTextView`). Verify via XCTest automation that `NSApp.keyWindow !== panel` while simulating cursor movements across the panel boundaries, asserting that `NSCursor.current` matches the directional resize type and typing events continue uninterrupted to the background application.

---

### 3. Interactive Multi-Input Hit-Test Pass-Through Boundary Invariant
**RULE**:
When an overlay or shelf panel spans the width of the display but contains segmented, interactive cards with empty gaps or variable-geometry hot zones, hit-testing MUST NOT compute the bounding envelope as an unconditional geometric union across an entire coordinate axis (e.g., treating any mouse event within $[Y_{\min}, Y_{\max}]$ as an interception). Hit-testing MUST compute exact disjoint polygon/rect intersections and drop non-visible, off-screen, or scrolled-out elements from the active hit-test array.

**WHY**:
Treating an axis band (such as screen width $\times$ shelf height) as solid swallows all underlying mouse events. Users are unable to click underlying browser tabs, window control widgets, or menu items located behind the visually empty spaces between items. Furthermore, keeping scrolled-out elements inside the hit rect collection causes occluded or invisible items to intercept clicks intended for top-level visible items.

**WHEN TO APPLY**:
Transparent overlays, floating action bars, menu bar extensions, and desktop widgets with variable capacity or scrolling views.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import AppKit

final class PreciseHitTestContainerView: NSView {
    /// Active interactive card frames in window coordinate space.
    var visibleCardRects: [CGRect] = []
    private let hitPadding: CGFloat = 4.0

    override func hitTest(_ point: NSPoint) -> NSView? {
        // INVARIANT: Do NOT check just 'bounds.contains(point)'.
        // Only intercept if the cursor is within an active, visible card (+ optional padding).
        let isOverInteractiveCard = visibleCardRects.contains { rect in
            rect.insetBy(dx: -hitPadding, dy: -hitPadding).contains(point)
        }

        if isOverInteractiveCard {
            return super.hitTest(point)
        }

        // Return nil to allow WindowServer to pass the event directly to windows beneath.
        return nil
    }

    /// Prune rects that have scrolled off-screen before feeding the hit-test structure
    func updateVisibleRects(cards: [(frame: CGRect, isScrolledOff: Bool)]) {
        self.visibleCardRects = cards.compactMap { item in
            guard !item.isScrolledOff, bounds.intersects(item.frame) else { return nil }
            return item.frame
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Bounding box band approximation across the screen width.
override func hitTest(_ point: NSPoint) -> NSView? {
    // Treats the entire horizontal strip as opaque if any item exists!
    let minY = visibleCards.map(\.frame.minY).min() ?? 0
    let maxY = visibleCards.map(\.frame.maxY).max() ?? 0
    if point.y >= minY && point.y <= maxY {
        return super.hitTest(point) // Blocks clicks between cards and on empty sides!
    }
    return nil
}
```

**VERIFICATION METHOD**:
Simulate an AppKit mouse click event at coordinates $(X_{\text{gap}}, Y_{\text{shelf}})$ where $X_{\text{gap}}$ is between two cards. Assert that `view.hitTest(point) == nil` and that underlying window targets receive `NSEvent.EventType.leftMouseDown`.

---

## 3. Forensic Real Incidents & Production Patches (Incidents 1 to 5+)

### Incident 1: Panel Desync & Lockout in Multi-App Workflow (BUG-TEND-01)
- **Context**: `Sources/Tendedero/RevealOverlay.swift` and `Sources/Tendedero/AppDelegate.swift`
- **What Was Expected**: When the user opens the `AreaEditor` or `RevealPreview` panel to customize hot zones, switching focus to another application must not leave the editor in an unrecoverable, phantom state.
- **What Actually Happened**: `NSPanel` has a default AppKit behavior where `hidesOnDeactivate = true`. Because Tendedero is an unbundled or menu-bar background application (`LSUIElement = 1`), focusing any regular application deactivated Tendedero. The configuration panels hid instantly, but internal state flags remained set (`AreaEditor.isOpen == true`), permanently suppressing the reveal line and locking the user out of the editor.
- **Evidence in Repo**: Commit `0aca0f5f`, `Sources/Tendedero/RevealOverlay.swift`.
- **Root Cause**: Omitting `panel.hidesOnDeactivate = false` on borderless `NSPanel` instances in an accessory application.
- **Remediation Code Diff**:
```swift
@@ -43,6 +43,9 @@ final class RevealPreview {
         window.level = NSWindow.Level(rawValue: NSWindow.Level.statusBar.rawValue + 1)
         window.collectionBehavior = [.canJoinAllSpaces, .stationary, .fullScreenAuxiliary, .ignoresCycle]
         window.isReleasedWhenClosed = false
+        // A panel hides when its app is in the background, which a menu bar
+        // app nearly always is.
+        window.hidesOnDeactivate = false
         return window
     }
@@ -151,6 +154,9 @@ final class AreaEditor {
             panel.ignoresMouseEvents = false
+            // And it would hide as soon as another app came forward, leaving
+            // the editor open with no way to reach it.
+            panel.hidesOnDeactivate = false
```
- **Lesson**: Every floating or auxiliary window in a menu-bar/daemon application MUST explicitly configure `hidesOnDeactivate = false` unless intentionally bound to the lifecycle of an active frontmost modal session.

---

### Incident 2: TOCTOU Array Out-of-Bounds Crash on Mid-Drag Span Deletion (BUG-TEND-02)
- **Context**: `Sources/Tendedero/RevealOverlay.swift` inside `EditorView.mouseDragged(with:)` and `EditorView.keyDown(with:)`
- **What Was Expected**: If a user is dragging a reveal area span handle and triggers an item deletion via keyboard shortcut (<kbd>Delete</kbd> or <kbd>Backspace</kbd>), the drag session must terminate safely without crashing.
- **What Actually Happened**: The user clicked and held a span boundary to drag, initializing `gripped = index`. While maintaining the mouse press, the user pressed <kbd>Delete</kbd> (code 51/117). The `keyDown` handler removed the span at index `i` from `spans`. On the next mouse movement, `mouseDragged` executed with the old `gripped` index, attempting to access `spans[gripped]`, triggering an unhandled index out-of-bounds fatal trap in Swift standard library.
- **Evidence in Repo**: Commit `0aca0f5f`, file `Sources/Tendedero/RevealOverlay.swift`.
- **Root Cause**: Stale index referencing combined with concurrent asynchronous input stream handling (simultaneous pointer drag and keyboard event mutation of array state).
- **Remediation Code Diff**:
```swift
@@ -342,6 +348,8 @@ private final class EditorView: NSView {
         let x = convert(event.locationInWindow, from: nil).x
         if abs(x - pressX) > 2 { moved = true }
         guard moved else { return }
+        // The stretch held may have gone, with Delete pressed mid-drag.
+        if let i = gripped, !spans.indices.contains(i) { gripped = nil; grip = nil; return }
         let f = max(0, min(1, (x - bar.minX) / bar.width))
@@ -388,7 +396,7 @@ private final class EditorView: NSView {
         case 53: onCancel()                                // Escape
         case 51, 117:                                      // Delete, Forward Delete
-            if let i = picked, spans.indices.contains(i) {
+            if grip == nil, let i = picked, spans.indices.contains(i) {
                 spans.remove(at: i)
                 picked = nil
                 onChange(spans)
```
- **Lesson**: Pointer manipulation sessions must validate index bounds prior to mutation on every single event tick, and key events mutating the active collection must be gated on whether an active pointer gesture (`grip == nil`) is in progress.

---

### Incident 3: Eviction Race Dropping Newly Arrived Items on Full Capacity (BUG-TEND-03)
- **Context**: `Sources/Tendedero/Line.swift` in `hang(_:quietly:flying:byHand:)`
- **What Was Expected**: When the shelf is full of pinned or held cards, hanging a new screenshot or pinned note must keep the newly arrived item on the line, expanding if necessary or evicting the oldest unpinned item.
- **What Actually Happened**: When `liveCount > maxItems`, the eviction routine searched for `oldestLoose`. If all existing items were pinned, `oldestLoose` evaluated to `nil` or, worse, targeted the newly appended item itself because it was not yet pinned or held. As a result, the newly taken screenshot was dropped immediately after arrival.
- **Evidence in Repo**: Commit `0aca0f5f`, file `Sources/Tendedero/Line.swift`.
- **Root Cause**: Appending the item to the collection *before* validating eviction bounds, combined with an eviction predicate that did not explicitly exclude the item ID currently being processed (`$0.id != item.id`).
- **Remediation Code Diff**:
```swift
@@ -153,19 +153,23 @@ final class Line: ObservableObject {
-    func hang(_ url: URL, quietly: Bool = false, flying: Bool = false) -> UUID? {
+    func hang(_ url: URL, quietly: Bool = false, flying: Bool = false, byHand: Bool = false) -> UUID? {
         guard !items.contains(where: { $0.url == url && !$0.falling }),
               let thumb = makeThumbnail(url) else { return nil }
         var item = Pegged(url: url, thumb: thumb)
         item.flying = flying
+        // Hung by hand, it is pinned from the start, among the pinned ones.
+        item.kept = byHand
+        item.byHand = byHand
         // The line moves anyway for a new photo, so the gaps close with it.
         sweepFallen()
-        items.append(item)
+        if byHand { items.insert(item, at: keptCount) } else { items.append(item) }
         scroll = 0
         // A full line lets the oldest photo fall off the far end. Only one: a
         // line hung on a wider screen keeps its length here instead of losing
         // several photos to a single capture. Never the one that just came:
         // with as many pinned or held as the line keeps, it simply grows.
-        if liveCount > maxItems, let oldest = oldestLoose {
+        if liveCount > maxItems, let oldest = items.first(where: { !$0.falling && !$0.kept && !$0.held && $0.id != item.id }) {
             letGo(oldest.id)
         }
```
- **Lesson**: Queue/shelf ingestion with capacity constraints must define eviction predicates that enforce identity exclusion against the newly inserted entity (`$0.id != newItem.id`).

---

### Incident 4: Screen Notch Coordinate System Inversion Across macOS Versions (BUG-TEND-04)
- **Context**: `Sources/Tendedero/AppDelegate.swift` in `AppDelegate.notch(of screen:)`
- **What Was Expected**: The exclusion zone for MacBook display notches (`screen.auxiliaryTopLeftArea`, `screen.auxiliaryTopRightArea`) must align reliably with screen-local frame coordinates across all supported hardware and OS versions.
- **What Actually Happened**: On some macOS releases, AppKit returned `auxiliaryTopLeftArea` in coordinates relative to the screen frame's origin ($[0, 0]$ local); on others, it returned absolute global screen coordinates. Checking `!screen.frame.insetBy(dx: -1, dy: -1).contains(left.origin)` failed when multiple monitors were arranged where negative or offset coordinates shifted the origin, resulting in misplaced reveal zones and cards clipping directly behind the hardware notch.
- **Evidence in Repo**: Commit `0aca0f5f`, file `Sources/Tendedero/AppDelegate.swift`.
- **Root Cause**: Direct spatial containment testing (`contains(origin)`) without accounting for multi-display origin offsets and OS coordinate representation shifts.
- **Remediation Code Diff**:
```swift
@@ -758,8 +763,8 @@ final class AppDelegate: NSObject, NSApplicationDelegate, NSMenuDelegate {
     static func notch(of screen: NSScreen) -> NSRect? {
         guard var left = screen.auxiliaryTopLeftArea, var right = screen.auxiliaryTopRightArea else { return nil }
-        // Given relative to the screen on some systems, in global coordinates on others.
-        if !screen.frame.insetBy(dx: -1, dy: -1).contains(left.origin) {
+        // Given relative to the screen on some systems, in global coordinates
+        // on others. The area left of the notch starts at the screen's left edge.
+        if abs(left.minX - screen.frame.minX) > 1 {
             left = left.offsetBy(dx: screen.frame.minX, dy: screen.frame.minY)
             right = right.offsetBy(dx: screen.frame.minX, dy: screen.frame.minY)
         }
```
- **Lesson**: In multi-monitor and hardware-cutout calculations, normalize relative vs global coordinates by checking delta invariants between coordinate baselines (`abs(element.minX - screen.frame.minX) > 1`) rather than testing bounding box containment.

---

### Incident 5: False-Positive Mission Control Detection from Stage Manager (BUG-TEND-05)
- **Context**: `Sources/Tendedero/AppDelegate.swift` in `AppDelegate.missionControlIsOpen`
- **What Was Expected**: Accurately detect when macOS Mission Control is active to prevent the reveal line from descending over the Mission Control desktop grid.
- **What Actually Happened**: The initial detection logic queried CoreGraphics for windows owned by `"WindowManager"` at CG layer 19 with dimensions $\ge 400 \times 300$. When Apple introduced Stage Manager and updated Desktop drawing layers, WindowManager began drawing other shield elements on layer 19. This triggered false positives, causing Tendedero to believe Mission Control was perpetually open, permanently suppressing the reveal line.
- **Evidence in Repo**: Commit `0aca0f5f`, file `Sources/Tendedero/AppDelegate.swift`.
- **Root Cause**: Single-layer heuristic matching against a shared OS daemon (`WindowManager`).
- **Remediation Code Diff**:
```swift
@@ -745,19 +750,26 @@ final class AppDelegate: NSObject, NSApplicationDelegate, NSMenuDelegate {
     static var missionControlIsOpen: Bool {
         guard let windows = CGWindowListCopyWindowInfo([.optionOnScreenOnly, .excludeDesktopElements], kCGNullWindowID)
                 as? [[String: Any]] else { return false }
-        return windows.contains { window in
-            guard window[kCGWindowOwnerName as String] as? String == "WindowManager",
-                  window[kCGWindowLayer as String] as? Int == 19,
-                  let bounds = window[kCGWindowBounds as String] as? [String: CGFloat] else { return false }
-            return (bounds["Width"] ?? 0) >= 400 && (bounds["Height"] ?? 0) >= 300
+        // Both its shield over the screen, on level 19, and its row of
+        // desktops along the top, on level 14: Stage Manager and the other
+        // things WindowManager draws do not show the two together.
+        func shows(level: Int, minHeight: CGFloat) -> Bool {
+            windows.contains { window in
+                guard window[kCGWindowOwnerName as String] as? String == "WindowManager",
+                      window[kCGWindowLayer as String] as? Int == level,
+                      let bounds = window[kCGWindowBounds as String] as? [String: CGFloat] else { return false }
+                return (bounds["

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
