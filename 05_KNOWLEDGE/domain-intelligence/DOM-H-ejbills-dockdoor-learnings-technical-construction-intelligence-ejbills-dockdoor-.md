# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: ejbills-dockdoor-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ejbills-dockdoor-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T04:44:41.642Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ejbills-dockdoor-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ejbills-dockdoor-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T04:44:41.642Z`  
> **Learning ID**: `LEARN-EVO-ejbills-dockdoor-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), F (Design Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ejbills-dockdoor-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ejbills-dockdoor-learnings.md`  
> **Source**: github ([https://github.com/ejbills/DockDoor](https://github.com/ejbills/DockDoor))  
> **Source Version**: `cd8274c3`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T04:44:15.012Z  
> **Learning ID**: `learn-github-ejbills-dockdoor`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): ejbills/DockDoor

> **Canonical Artifact**: `07_PROJECT_LEARNING/ejbills-dockdoor-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ejbills/DockDoor](https://github.com/ejbills/DockDoor))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T04:44:15.006Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ejbills/DockDoor`
- **Description**: Window peeking, alt-tab and other enhancements for macOS
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 6751 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `DockDoor/Extensions/CoreGraphics/CGPoint.swift`
```
import Cocoa

extension CGPoint {
    func screen() -> NSScreen? {
        // Try direct containment first
        if let screen = NSScreen.screens.first(where: { $0.frame.contains(self) }) {
            return screen
        }

        // If that fails, try using the screen's visible frame
        if let screen = NSScreen.screens.first(where: { $0.visibleFrame.contains(self) }) {
            return screen
        }

        // If still no match, find the nearest screen by calculating distance to center
        return NSScreen.screens.min(by: { screen1, screen2 in
            let distance1 = self.distance(to: CGPoint(x: screen1.frame.midX, y: screen1.frame.midY))
            let distance2 = self.distance(to: CGPoint(x: screen2.frame.midX, y: screen2.frame.midY))
            return distance1 < distance2
        }) ?? NSScreen.main
    }

    func distance(to point: CGPoint) -> CGFloat {
        let dx = x - point.x
        let dy = y - point.y
        return sqrt(dx * dx + dy * dy)
    }

    func displace(by point: CGPoint = .init(x: 0.0, y: 0.0)) -> CGPoint {
        CGPoint(x: x + point.x,
                y: y + point.y)
    }

    /// Caps the point to the unit space
    func capped() -> CGPoint {
        CGPoint(x: max(min(x, 1), 0),
                y: max(min(y, 1), 0))
    }
}

```

### Core Architecture Module: `DockDoor/Extensions/CoreGraphics/CGRect.swift`
```
import Cocoa

extension CGRect {
    /// Extends the frame by the given value on all sides.
    /// - Parameter value: The amount to extend the frame.
    /// - Returns: A new `CGRect` extended by the specified value.
    func extended(by value: CGFloat) -> CGRect {
        CGRect(
            x: origin.x - value,
            y: origin.y - value,
            width: size.width + 2 * value,
            height: size.height + 2 * value
        )
    }
}

```

### Core Architecture Module: `DockDoor/Extensions/CoreGraphics/CGSize.swift`
```
import Cocoa

extension CGSize {
    static func + (lhs: CGSize, rhs: CGSize) -> CGSize {
        CGSize(width: lhs.width + rhs.width, height: lhs.height + rhs.height)
    }
}

extension CGSize {
    func scaleToFit(within maxSize: CGSize) -> CGSize {
        let widthRatio = maxSize.width / width
        let heightRatio = maxSize.height / height
        let scale = min(widthRatio, heightRatio)

        return CGSize(
            width: width * scale,
            height: height * scale
        )
    }
}

```

### Core Architecture Module: `DockDoor/Extensions/CoreGraphics/CGWindowID.swift`
```
import Cocoa

extension CGWindowID {
    func cgsTitle() -> String? {
        var value: CFTypeRef?
        let status = CGSCopyWindowProperty(CGSMainConnectionID(), UInt32(self), "kCGSWindowTitle" as CFString, &value)
        guard status == 0, let str = value as? String else { return nil }
        return str
    }

    func cgsLevel() -> Int32 {
        var lvl: Int32 = 0
        _ = CGSGetWindowLevel(CGSMainConnectionID(), UInt32(self), &lvl)
        return lvl
    }

    func cgsSpaces() -> [CGSSpaceID] {
        let arr: CFArray = [NSNumber(value: UInt32(self))] as CFArray
        guard let spaces = CGSCopySpacesForWindows(CGSMainConnectionID(), kCGSAllSpacesMask, arr) as? [NSNumber] else { return [] }
        return spaces.map(\.uint64Value)
    }
}

```

### Core Architecture Module: `DockDoor/Extensions/SwiftUIUtils.swift`
```
import AppKit
import Defaults
import SwiftUI

struct ViewSizeKey: PreferenceKey {
    static var defaultValue: CGSize = .zero
    static func reduce(value: inout CGSize, nextValue: () -> CGSize) {
        value = value + nextValue()
    }
}

func doAfter(_ seconds: Double = 0, action: @escaping () -> Void) {
    DispatchQueue.main.asyncAfter(deadline: .now() + seconds, execute: action)
}

func timer(_ seconds: Double = 0, action: @escaping (Timer) -> Void) -> Timer {
    Timer.scheduledTimer(withTimeInterval: seconds, repeats: false, block: action)
}

// Off when DockDoor animations are off or Reduce Motion is on in System Settings.
var animationsEnabled: Bool {
    Defaults[.showAnimations] && !NSWorkspace.shared.accessibilityDisplayShouldReduceMotion
}

@MainActor
@propertyWrapper
struct AnimationsEnabled: @preconcurrency DynamicProperty {
    @Default(.showAnimations) private var showAnimations
    @Environment(\.accessibilityReduceMotion) private var reduceMotion
    private(set) var wrappedValue = true

    mutating func update() {
        wrappedValue = showAnimations && !reduceMotion
    }
}

/// Runs an animation block respecting the user's showAnimations preference.
/// If animations are disabled, executes the block immediately without animation.
func animateWithUserPreference(
    duration: TimeInterval = 0.2,
    timingFunction: CAMediaTimingFunction = CAMediaTimingFunction(name: .easeInEaseOut),
    changes: @escaping () -> Void,
    completion: (() -> Void)? = nil
) {
    if animationsEnabled {
        NSAnimationContext.runAnimationGroup { context in
            context.duration = duration
            context.timingFunction = timingFunction
            changes()
        } completionHandler: {
            completion?()
        }
    } else {
        changes()
        completion?()
    }
}

func applyAppearanceMode(_ mode: AppAppearanceMode) {
    switch mode {
    case .system:
        NSApp.appearance = nil
    case .light:
        NSApp.appearance = NSAppearance(named: .aqua)
    case .dark:
        NSApp.appearance = NSAppearance(named: .darkAqua)
    }
}

```

### Core Architecture Module: `DockDoor/Utilities/ActiveAppIndicator/ActiveAppIndicatorCoordinator.swift`
```
import Cocoa
import Defaults
import SwiftUI

/// Manages the active app indicator that shows a line next to the currently active app in the dock.
/// Supports bottom, left, and right dock positions.
final class ActiveAppIndicatorCoordinator: ToggleableFeature {
    private struct TrackedDot {
        let pid: pid_t
        let element: AXUIElement
        var frame: CGRect
        let hasWindows: Bool
        let isFrontmost: Bool
    }

    static var shared: ActiveAppIndicatorCoordinator?

    private var indicatorWindow: ActiveAppIndicatorWindow?
    private var positionSettingsObserver: Defaults.Observation?
    private var screenParametersObserver: NSObjectProtocol?
    private var presentationOptionsObservation: NSKeyValueObservation?

    private var dockLayoutObserver: AXObserver?
    private var observedDockList: AXUIElement?
    private var lastDockListFrame: CGRect?

    private var hiddenDockMouseMonitor: Any?
    private var dockListCheckPending = false
    private var dockHidesInCurrentSpace = false

    private var currentActiveApp: NSRunningApplication?
    private var trackedDots: [TrackedDot] = []

    private var delayedUpdateTimer: Timer?
    private let delayedUpdateInterval: TimeInterval = 0.6

    private var layoutTrackingTimer: Timer?
    private var layoutTrackingDeadline: CFTimeInterval = 0
    private static let layoutTrackingDuration: CFTimeInterval = 0.6
    private static let layoutTrackingSettle: CFTimeInterval = 0.15
    private static let layoutTrackingInterval: TimeInterval = 1.0 / 60

    private static let animationDuration: TimeInterval = 0.25

    // Dock state tracking
    private var lastKnownDockPosition: DockPosition
    private var lastKnownDockSize: CGFloat
    private var isDockCurrentlyVisible: Bool = true

    private var showsRunningAppDots: Bool {
        Defaults[.activeAppIndicatorStyle] == .runningAppDots
    }

    init() {
        lastKnownDockPosition = DockUtils.getDockPosition()
        lastKnownDockSize = DockUtils.getDockSize()

        ActiveAppIndicatorCoordinator.shared = self
        setupObservers()
        showIndicator()
    }

    deinit {
        cleanup()
    }

    func stop() {
        cleanup()
        if ActiveAppIndicatorCoordinator.shared === self {
            ActiveAppIndicatorCoordinator.shared = nil
        }
    }

    // MARK: - Setup

    private func setupObservers() {
        // Observe all position-related settings with a single observer
        // Color is handled by @Default in the SwiftUI view automatically
        positionSettingsObserver = Defaults.observe(
            keys: .activeAppIndicatorAutoSize,
            .activeAppIndicatorAutoLength,
            .activeAppIndicatorHeight,
            .activeAppIndicatorOffset,
            .activeAppIndicatorLength,
            .activeAppIndicatorShift,
            .activeAppIndicatorStyle
        ) { [weak self] in
            DispatchQueue.main.async {
                guard let self, let app = self.currentActiveApp else { return }
                self.updateIndicatorPosition(for: app)
            }
        }

        // Observe screen parameter changes (dock position/size changes)
        screenParametersObserver = NotificationCenter.default.addObserver(
            forName: NSApplication.didChangeScreenParametersNotification,
            object: nil,
            queue: .main
        ) { [weak self] _ in
            self?.handleScreenParametersChanged()
        }

        // An app can hide the Dock through its presentation options without a Space change or any Dock AX notification.
        presentationOptionsObservation = NSApp.observe(\.currentSystemPresentationOptions) { [weak self] _, _ in
            DispatchQueue.main.async {
                self?.handleSpaceChanged()
            }
        }

        setupDockLayoutObserver()
    }

    private func setupDockLayoutObserver() {
        guard let dockApp = DockUtils.runningDock else {
            return
        }

        let dockPID = dockApp.processIdentifier
        let dockElement = AXUIElementCreateApplication(dockPID)

        guard let children = try? dockElement.children(),
              let dockList = children.first(where: { (try? $0.role()) == kAXListRole })
        else {
            return
        }

        var observer: AXObserver?
        guard AXObserverCreate(dockPID, { _, _, notification, refcon in
            guard let refcon else { return }
            let coordinator = Unmanaged<ActiveAppIndicatorCoordinator>.fromOpaque(refcon).takeUnretainedValue()
            let itemsChanged = (notification as String) != kAXSelectedChildrenChangedNotification
            DispatchQueue.main.async {
                coordinator.handleDockLayoutChanged(itemsChanged: itemsChanged)
            }
        }, &observer) == .success, let observer else {
            return
        }

        let refcon = Unmanaged.passUnretained(self).toOpaque()
        AXObserverAddNotification(observer, dockList, kAXUIElementDestroyedNotification as CFString, refcon)
        AXObserverAddNotification(observer, dockList, kAXCreatedNotification as CFString, refcon)
        AXObserverAddNotification(observer, dockList, kAXSelectedChildrenChangedNotification as CFString, refcon)

        CFRunLoopAddSource(CFRunLoopGetMain(), AXObserverGetRunLoopSource(observer), .defaultMode)

        dockLayoutObserver = observer
        observedDockList = dockList
    }

    private func handleDockLayoutChanged(itemsChanged: Bool) {
        let listMoved = followDockList()
        if itemsChanged || listMoved {
            trackDockLayout(refreshingDots: itemsChanged)
        }
        if !showsRunningAppDots {
            hideIndicatorIfDockChangedScreens()
            scheduleDelayedUpdate()
        } else if !itemsChanged, !listMoved {
            scheduleDelayedUpdate()
        }
    }

    func handleSpaceChanged() {
        dockHidesInCurrentSpace = false
        trackDockLayout(refreshingDots: false)
        DispatchQueue.main.asyncAfter(deadline: .now() + 0.5) { [weak self] in
            guard let self else { return }
            updateDockVisibilityState(listFrame: currentDockListFrame())
        }
    }

    private func currentDockListFrame() -> CGRect? {
        if let observedDockList, let frame = ActiveAppIndicatorDockDetection.frame(of: observedDockList) {
            return frame
        }
        return ActiveAppIndicatorDockDetection.dockList().flatMap(ActiveAppIndicatorDockDetection.frame(of:))
    }

    @discardableResult
    private func updateDockVisibilityState(listFrame: CGRect?) -> Bool {
        lastDockListFrame = listFrame
        let autoHide = CoreDockGetAutoHideEnabled()
        let isVisible = !autoHide && ActiveAppIndicatorDockDetection.isDockShown(listFrame: listFrame)
        if !autoHide, !isVisible {
            dockHidesInCurrentSpace = true
        }
        updateHiddenDockMouseMonitor(enabled: dockHidesInCurrentSpace && !autoHide)

        guard isVisible != isDockCurrentlyVisible else { return false }
        isDockCurrentlyVisible = isVisible

        if isVisible {
            if let app = currentActiveApp {
                updateIndicatorPosition(for: app, widenFromCenter: true)
            }
        } else {
            animateHideIndicator()
        }
        return true
    }

    @discardableResult
    private func followDockList() -> Bool {
        let listFrame = currentDockListFrame()
        guard listFrame != lastDockListFrame else { return false }
        let visibilityChanged = updateDockVisibilityState(listFrame: listFrame)
        if !visibilityChanged, isDockCurrentlyVisible {
            if showsRunningAppDots {
                repositionTrackedDots()
            } else {
                scheduleDelayedUpdate()
            }
        }
        return true
    }

    private func updateHiddenDockMouseMonitor(enabled: Bool) {
        if enabled, hiddenDockMouseMonitor == nil {
            hiddenDockMouseMonitor = NSEvent.addGlobalMonitorForEvents(matching: [.mouseMoved, .leftMouseDragged]) { [weak self] _ in
                self?.scheduleDockListCheck()
            }
        } else if !enabled, let monitor = hiddenDockMouseMonitor {
            NSEvent.removeMonitor(monitor)
            hiddenDockMouseMonitor = nil
        }
    }

    private func scheduleDockListCheck() {
        guard !dockListCheckPending else { return }
        dockListCheckPending = true
        DispatchQueue.main.asyncAfter(deadline: .now() + 0.05) { [weak self] in
            guard let self else { return }
            dockListCheckPending = false
            if followDockList() {
                trackDockLayout(refreshingDots: false)
            }
        }
    }

    private func trackDockLayout(refreshingDots: Bool = true) {
        layoutTrackingDeadline = max(layoutTrackingDeadline, CACurrentMediaTime() + Self.layoutTrackingDuration)
        if refreshingDots, showsRunningAppDots {
            updateRunningAppDots()
        }
        guard layoutTrackingTimer == nil else { return }
        layoutTrackingTimer = Timer.scheduledTimer(withTimeInterval: Self.layoutTrackingInterval, repeats: true) { [weak self] timer in
            guard let self else {
                timer.invalidate()
                return
            }
            if followDockList() {
                layoutTrackingDeadline = max(layoutTrackingDeadline, CACurrentMediaTime() + Self.layoutTrackingSettle)
            }
            guard CACurrentMediaTime() >= layoutTrackingDeadline else { return }
            timer.invalidate()
            layoutTrackingTimer = nil
            if showsRunningAppDots {
                updateRunningAppDots()
            }
        }
    }

    private func cleanup() {
        if let observer = screenParametersObserver {
            NotificationCenter.default.removeObserver(observer)
        }
        if let observer = dockLayoutObserver, let dockList = observedDockList {
            CFRunLoopRemoveSource(CFRunLoopGetMain(), 
```

### Core Architecture Module: `DockDoor/Utilities/ActiveAppIndicator/ActiveAppIndicatorDockDetection.swift`
```
import Cocoa
import Defaults

struct RunningDockItem {
    let app: NSRunningApplication
    let element: AXUIElement
    let frame: CGRect
    let isResolved: Bool
}

/// Handles dock item detection and indicator positioning calculations.
enum ActiveAppIndicatorDockDetection {
    static func dockList() -> AXUIElement? {
        guard let dockApp = DockUtils.runningDock,
              let children = try? AXUIElementCreateApplication(dockApp.processIdentifier).children()
        else { return nil }
        return children.first { (try? $0.role()) == kAXListRole }
    }

    static func isDockShown(listFrame: CGRect?) -> Bool {
        guard let listFrame else { return false }
        let screens = NSScreen.screens
        guard let index = DockLockerGeometry.screenIndexHoldingDock(
            dockRect: listFrame,
            screenFrames: screens.map(\.cgFrame),
            dockPosition: DockUtils.getDockPosition()
        ) else { return false }
        return screens[index].cgFrame.contains(CGPoint(x: listFrame.midX, y: listFrame.midY))
    }

    /// Finds the dock item frame for a given running application.
    /// - Parameter app: The running application to find in the dock.
    /// - Returns: The frame of the dock item, or nil if not found.
    static func getDockItemFrame(for app: NSRunningApplication) -> CGRect? {
        let shortcutBundleIdentifier = LauncherShortcutResolver.owningShortcutBundleIdentifier(of: app)
        guard let bundleIdentifier = shortcutBundleIdentifier ?? app.bundleIdentifier,
              let dockItems = try? dockList()?.children()
        else {
            return nil
        }

        let appItems = dockItems.filter { (try? $0.subrole()) == "AXApplicationDockItem" }
        let matchingItems = DockObserver.applicationDockItems(from: appItems).filter { $0.bundleIdentifier == bundleIdentifier }
        if matchingItems.count > 1 {
            guard let result = DockObserver.activeInstance?.resolveInstances(of: matchingItems).first(where: {
                $0.status.resolvedApplication?.processIdentifier == app.processIdentifier
            }), let item = result.dockItemElement else { return nil }
            return frame(of: item).map { restingFrame($0, among: appItems) }
        }
        if let item = matchingItems.first {
            return frame(of: item.element).map { restingFrame($0, among: appItems) }
        }
        if shortcutBundleIdentifier == nil, let title = app.localizedName,
           let item = appItems.first(where: { (try? $0.title()) == title })
        {
            return frame(of: item).map { restingFrame($0, among: appItems) }
        }

        return nil
    }

    private static func restingFrame(_ itemFrame: CGRect, among items: [AXUIElement]) -> CGRect {
        let frames = items.compactMap { frame(of: $0) }
        var resting = itemFrame
        switch DockUtils.getDockPosition() {
        case .bottom:
            if let edge = frames.map(\.maxY).max() { resting.origin.y = edge - resting.height }
        case .left:
            if let edge = frames.map(\.minX).min() { resting.origin.x = edge }
        case .right:
            if let edge = frames.map(\.maxX).max() { resting.origin.x = edge - resting.width }
        case .top, .cmdTab, .cli, .unknown:
            break
        }
        return resting
    }

    /// Gets the frame for a dock element from accessibility.
    static func frame(of element: AXUIElement) -> CGRect? {
        guard let position = try? element.position(),
              let size = try? element.size()
        else { return nil }

        return CGRect(origin: position, size: size)
    }

    static func appKitFrame(of element: AXUIElement) -> CGRect? {
        frame(of: element).map(appKitFrame(fromAccessibilityFrame:))
    }

    private static func appKitFrame(fromAccessibilityFrame frame: CGRect) -> CGRect {
        let screen = NSScreen.screenFromQuartzPoint(
            CGPoint(x: frame.midX, y: frame.midY)
        )
        let appKitOrigin = DockObserver.nsPointFromCGPoint(
            CGPoint(x: frame.minX, y: frame.maxY),
            forScreen: screen
        )

        return CGRect(origin: appKitOrigin, size: frame.size)
    }

    /// Calculates indicator height, offset, and length based on dock size and position.
    /// Values derived from testing for dock sizes 36-156.
    /// - Parameters:
    ///   - dockSize: The current dock icon size.
    ///   - dockPosition: The current dock position.
    /// - Returns: A tuple containing the calculated height, offset, and length.
    static func calculateAutoSize(
        dockSize: CGFloat,
        dockPosition: DockPosition
    ) -> (height: CGFloat, offset: CGFloat, length: CGFloat) {
        let size = Int(dockSize)

        let height: CGFloat = size <= 50 ? 3.0 : 4.0

        let dotInset: CGFloat = if #available(macOS 27.0, *) { 5.0 } else { 0.0 }

        let offset: CGFloat =
            switch dockPosition {
            case .bottom:
                (size <= 50 ? 4.0 : 5.0) + dotInset
            case .left:
                (size <= 50 ? -4.0 : -5.0) - dotInset
            case .right:
                -3.0 - dotInset
            default:
                0.0
            }

        let length: CGFloat =
            if dockSize <= 40 {
                floor(dockSize * 0.30)
            } else if dockSize <= 50 {
                floor(dockSize * 0.35)
            } else if dockSize <= 80 {
                floor(dockSize * 0.40)
            } else {
                floor(dockSize * 0.45)
            }

        return (height, offset, length)
    }

    private static func resolveMetrics(
        dockSize: CGFloat,
        dockPosition: DockPosition
    ) -> (thickness: CGFloat, offset: CGFloat, length: CGFloat) {
        let autoSize = calculateAutoSize(
            dockSize: dockSize,
            dockPosition: dockPosition
        )

        let thickness = Defaults[.activeAppIndicatorAutoSize]
            ? autoSize.height : Defaults[.activeAppIndicatorHeight]
        let offset = Defaults[.activeAppIndicatorAutoSize]
            ? autoSize.offset : Defaults[.activeAppIndicatorOffset]
        let length = Defaults[.activeAppIndicatorAutoLength]
            ? autoSize.length : Defaults[.activeAppIndicatorLength]

        return (thickness, offset, length)
    }

    static func dotMetrics(
        dockSize: CGFloat,
        dockPosition: DockPosition
    ) -> (dotSize: CGFloat, thickness: CGFloat, offset: CGFloat) {
        let autoSize = calculateAutoSize(
            dockSize: dockSize,
            dockPosition: dockPosition
        )
        let offset = Defaults[.activeAppIndicatorAutoSize]
            ? autoSize.offset : Defaults[.activeAppIndicatorOffset]
        let dotSize: CGFloat = dockSize <= 50 ? 5.0 : 6.0
        return (dotSize, autoSize.height, offset)
    }

    static func getRunningAppDockItems() -> [RunningDockItem] {
        (DockObserver.activeInstance?.resolvedApplicationDockItems() ?? []).compactMap { result in
            guard result.isRunning == true, let app = result.status.previewOrGestureApplication,
                  let item = result.dockItemElement, let frame = appKitFrame(of: item)
            else { return nil }
            return RunningDockItem(app: app, element: item, frame: frame, isResolved: result.status.resolvedApplication != nil)
        }
    }

    /// Positions the indicator window relative to the dock item.
    /// - Parameters:
    ///   - indicatorWindow: The window to position.
    ///   - dockItemFrame: The frame of the dock item.
    ///   - dockPosition: The current dock position.
    static func positionIndicator(
        _ indicatorWindow: ActiveAppIndicatorWindow,
        relativeTo dockItemFrame: CGRect,
        dockPosition: DockPosition
    ) {
        let appKitDockItemFrame = appKitFrame(fromAccessibilityFrame: dockItemFrame)
        guard let screen = CGPoint(
            x: appKitDockItemFrame.midX,
            y: appKitDockItemFrame.midY
        ).screen() else { return }

        let metrics = resolveMetrics(
            dockSize: DockUtils.getDockSize(on: screen),
            dockPosition: dockPosition
        )

        // Calculate the indicator frame using the positioning module
        guard
            var indicatorFrame =
            ActiveAppIndicatorPositioning.calculateIndicatorFrame(
                for: appKitDockItemFrame,
                dockPosition: dockPosition,
                indicatorThickness: metrics.thickness,
                indicatorOffset: metrics.offset,
                indicatorLength: metrics.length
            )
        else {
            indicatorWindow.orderOut(nil)
            return
        }

        // Apply shift setting for alignment (-2 to +2 pixels)
        indicatorFrame.origin.x += Defaults[.activeAppIndicatorShift]

        indicatorWindow.setFrame(indicatorFrame, display: true)
    }

    /// Calculates the indicator frame without applying it to the window.
    static func calculateIndicatorFrame(
        relativeTo dockItemFrame: CGRect,
        dockPosition: DockPosition
    ) -> CGRect? {
        let appKitDockItemFrame = appKitFrame(fromAccessibilityFrame: dockItemFrame)
        guard let screen = CGPoint(
            x: appKitDockItemFrame.midX,
            y: appKitDockItemFrame.midY
        ).screen() else { return nil }

        let metrics = resolveMetrics(
            dockSize: DockUtils.getDockSize(on: screen),
            dockPosition: dockPosition
        )

        guard
            var indicatorFrame =
            ActiveAppIndicatorPositioning.calculateIndicatorFrame(
                for: appKitDockItemFrame,
                dockPosition: dockPosition,
                indicatorThickness: metrics.thickness,
                indicatorOffset: metrics.offset,
                indicatorLength: metrics.length
            )
        else {
            return nil
        }

        indicatorFrame.origin.x += Defaults[.activeAppIndicatorShift]
   
```

### Core Architecture Module: `DockDoor/Utilities/ActiveAppIndicator/ActiveAppIndicatorPositioning.swift`
```
import Cocoa
import Defaults

/// Handles positioning calculations for the active app indicator across different dock positions.
/// Supports bottom, left, and right dock orientations.
enum ActiveAppIndicatorPositioning {
    /// Supported dock positions for the indicator
    static let supportedPositions: Set<DockPosition> = [.bottom, .left, .right]

    /// Checks if the given dock position is supported
    static func isSupported(_ position: DockPosition) -> Bool {
        supportedPositions.contains(position)
    }

    /// Calculates the indicator frame for the given dock item frame and dock position.
    /// - Parameters:
    ///   - indicatorLength: Explicit length (width for bottom, height for left/right).
    static func calculateIndicatorFrame(
        for dockItemFrame: CGRect,
        dockPosition: DockPosition,
        indicatorThickness: CGFloat,
        indicatorOffset: CGFloat,
        indicatorLength: CGFloat
    ) -> CGRect? {
        switch dockPosition {
        case .bottom:
            calculateBottomIndicatorFrame(
                dockItemFrame: dockItemFrame,
                indicatorThickness: indicatorThickness,
                indicatorOffset: indicatorOffset,
                indicatorLength: indicatorLength
            )
        case .left:
            calculateLeftIndicatorFrame(
                dockItemFrame: dockItemFrame,
                indicatorThickness: indicatorThickness,
                indicatorOffset: indicatorOffset,
                indicatorHeight: indicatorLength
            )
        case .right:
            calculateRightIndicatorFrame(
                dockItemFrame: dockItemFrame,
                indicatorThickness: indicatorThickness,
                indicatorOffset: indicatorOffset,
                indicatorHeight: indicatorLength
            )
        case .top, .cmdTab, .cli, .unknown:
            nil
        }
    }

    // MARK: - Bottom Dock Positioning

    /// Calculates the indicator frame for a bottom-positioned dock.
    /// The indicator appears as a horizontal line below the dock icon.
    private static func calculateBottomIndicatorFrame(
        dockItemFrame: CGRect,
        indicatorThickness: CGFloat,
        indicatorOffset: CGFloat,
        indicatorLength: CGFloat
    ) -> CGRect {
        // Center horizontally below the dock icon
        let x = dockItemFrame.midX - (indicatorLength / 2)

        // Position just below the dock icon
        // Positive offset moves indicator up (adds to Y in AppKit coords), negative moves down
        let y =
            dockItemFrame.minY - indicatorThickness - 2
                + indicatorOffset // 2px base gap

        return CGRect(x: x, y: y, width: indicatorLength, height: indicatorThickness)
    }

    // MARK: - Left Dock Positioning

    /// Calculates the indicator frame for a left-positioned dock.
    /// The indicator appears as a vertical line to the left of the dock icon.
    private static func calculateLeftIndicatorFrame(
        dockItemFrame: CGRect,
        indicatorThickness: CGFloat,
        indicatorOffset: CGFloat,
        indicatorHeight: CGFloat?
    ) -> CGRect {
        // Use explicit height if provided, otherwise 60% of dock icon height
        let height = indicatorHeight ?? (dockItemFrame.height * 0.655)

        // Position to the left of the dock icon
        // Negative offset moves indicator further left (away from dock)
        let x =
            dockItemFrame.origin.x - indicatorThickness - 2 - indicatorOffset // 2px base gap

        // Center vertically relative to the dock item
        let y = dockItemFrame.midY - (height / 2)

        return CGRect(x: x, y: y, width: indicatorThickness, height: height)
    }

    // MARK: - Right Dock Positioning

    /// Calculates the indicator frame for a right-positioned dock.
    /// The indicator appears as a vertical line to the right of the dock icon.
    private static func calculateRightIndicatorFrame(
        dockItemFrame: CGRect,
        indicatorThickness: CGFloat,
        indicatorOffset: CGFloat,
        indicatorHeight: CGFloat?
    ) -> CGRect {
        // Use explicit height if provided, otherwise 60% of dock icon height
        let height = indicatorHeight ?? (dockItemFrame.height * 0.655)

        // Position to the right of the dock icon
        // Positive offset moves indicator further right (away from dock)
        let dockItemRightInScreenCoords =
            dockItemFrame.origin.x + dockItemFrame.width
        let x = dockItemRightInScreenCoords + 2 + indicatorOffset // 2px base gap

        // Center vertically relative to the dock item
        let y = dockItemFrame.midY - (height / 2)

        return CGRect(x: x, y: y, width: indicatorThickness, height: height)
    }
}

```

### Core Architecture Module: `DockDoor/Utilities/ActiveAppIndicator/ActiveAppIndicatorWindow.swift`
```
import Cocoa
import Defaults
import SwiftUI

struct DockAppDot: Identifiable, Equatable {
    let id: pid_t
    let center: CGPoint
    let size: CGFloat
    let hasWindows: Bool
    let isFrontmost: Bool
}

final class ActiveAppIndicatorModel: ObservableObject {
    @Published var dots: [DockAppDot] = []
}

/// A borderless window that displays the indicator line next to the active dock app.
final class ActiveAppIndicatorWindow: NSPanel {
    private var indicatorView: NSHostingView<ActiveAppIndicatorView>?
    private let model = ActiveAppIndicatorModel()

    init() {
        let styleMask: NSWindow.StyleMask = [
            .nonactivatingPanel, .fullSizeContentView, .borderless,
        ]
        super.init(
            contentRect: .zero,
            styleMask: styleMask,
            backing: .buffered,
            defer: false
        )
        setupWindow()
    }

    private func setupWindow() {
        level = .statusBar
        isOpaque = false
        backgroundColor = .clear
        hasShadow = false
        isMovableByWindowBackground = false
        collectionBehavior = [
            .canJoinAllSpaces, .transient, .fullScreenAuxiliary, .ignoresCycle,
        ]
        hidesOnDeactivate = false
        ignoresMouseEvents = true
        animationBehavior = .none

        let view = ActiveAppIndicatorView(model: model)
        let hostingView = NSHostingView(rootView: view)
        contentView = hostingView
        indicatorView = hostingView
    }

    func updateDots(_ dots: [DockAppDot]) {
        guard model.dots != dots else { return }
        model.dots = dots
    }
}

/// The SwiftUI view that draws the indicator line.
struct ActiveAppIndicatorView: View {
    @ObservedObject var model: ActiveAppIndicatorModel
    @Default(.activeAppIndicatorColor) var indicatorColor
    @Default(.activeAppIndicatorStyle) var indicatorStyle
    @Default(.activeAppIndicatorHighlightFrontmost) var highlightFrontmost

    var body: some View {
        switch indicatorStyle {
        case .bar:
            Capsule()
                .fill(indicatorColor)
        case .runningAppDots:
            ZStack(alignment: .topLeading) {
                Color.clear
                ForEach(model.dots) { dot in
                    appDot(dot)
                        .position(dot.center)
                }
            }
        }
    }

    private func appDot(_ dot: DockAppDot) -> some View {
        Circle()
            .fill(dotColor(for: dot))
            .overlay(Circle().strokeBorder(Color.white.opacity(0.25), lineWidth: 0.5))
            .frame(width: dot.size, height: dot.size)
            .animation(.easeInOut(duration: 0.2), value: [dot.isFrontmost, dot.hasWindows])
    }

    private func dotColor(for dot: DockAppDot) -> Color {
        if highlightFrontmost, dot.isFrontmost {
            indicatorColor
        } else if dot.hasWindows {
            highlightFrontmost ? dimmedIndicatorColor : indicatorColor
        } else {
            .black
        }
    }

    private var dimmedIndicatorColor: Color {
        guard let blended = NSColor(indicatorColor).usingColorSpace(.sRGB)?
            .blended(withFraction: 0.45, of: .darkGray)
        else { return indicatorColor }
        return Color(nsColor: blended)
    }
}

```

### Core Architecture Module: `DockDoor/Utilities/DebugLogger.swift`
```
import Defaults
import Foundation
import os.log

/// Debug logger for tracking performance-critical operations
enum DebugLogger {
    private static let log = OSLog(subsystem: Bundle.main.bundleIdentifier ?? "DockDoor", category: "Debug")
    private static let queue = DispatchQueue(label: "DebugLogger", qos: .utility)
    private static let logFileURL: URL = {
        let tempDir = FileManager.default.temporaryDirectory
        return tempDir.appendingPathComponent("DockDoor-Debug.log")
    }()

    private static let timestampFormatter: DateFormatter = {
        let formatter = DateFormatter()
        formatter.locale = Locale(identifier: "en_US_POSIX")
        formatter.timeZone = TimeZone(secondsFromGMT: 0)
        formatter.dateFormat = "yyyy-MM-dd HH:mm:ss.SSS"
        return formatter
    }()

    private static func formattedTimestamp() -> String { timestampFormatter.string(from: Date()) }

    private static func writeToFile(_ line: String) {
        os_log("%{public}@", log: log, type: .debug, line)

        queue.async {
            guard let data = (line + "\n").data(using: .utf8) else { return }

            if FileManager.default.fileExists(atPath: logFileURL.path) {
                if let fileHandle = try? FileHandle(forWritingTo: logFileURL) {
                    fileHandle.seekToEndOfFile()
                    fileHandle.write(data)
                    try? fileHandle.close()
                }
            } else {
                try? data.write(to: logFileURL, options: .atomic)
            }
        }
    }

    /// Log an operation with optional details
    static func log(_ operation: String, details: String? = nil) {
        guard Defaults[.debugMode] else { return }

        var logLine = "[\(formattedTimestamp())] \(operation)"
        if let details {
            logLine += " - \(details)"
        }
        writeToFile(logLine)
    }

    /// Log an operation with measured duration
    static func logWithDuration(_ operation: String, details: String? = nil, duration: TimeInterval) {
        guard Defaults[.debugMode] else { return }

        var logLine = "[\(formattedTimestamp())] \(operation)"
        logLine += String(format: " (%.3fms)", duration * 1000)
        if let details {
            logLine += " - \(details)"
        }
        writeToFile(logLine)
    }

    /// Measure and log the execution time of a block
    @discardableResult
    static func measure<T>(_ operation: String, details: String? = nil, block: () throws -> T) rethrows -> T {
        guard Defaults[.debugMode] else {
            return try block()
        }

        let startTime = Date()
        let result = try block()
        let duration = Date().timeIntervalSince(startTime)

        logWithDuration(operation, details: details, duration: duration)
        return result
    }

    /// Measure and log the execution time of an async block
    @discardableResult
    static func measureAsync<T>(_ operation: String, details: String? = nil, block: () async throws -> T) async rethrows -> T {
        guard Defaults[.debugMode] else {
            return try await block()
        }

        let startTime = Date()
        let result = try await block()
        let duration = Date().timeIntervalSince(startTime)

        logWithDuration(operation, details: details, duration: duration)
        return result
    }

    /// Measure and log only if execution time exceeds threshold (in milliseconds)
    @discardableResult
    static func measureSlow<T>(_ operation: String, thresholdMs: Double = 50, details: @autoclosure () -> String? = nil, block: () throws -> T) rethrows -> T {
        guard Defaults[.debugMode] else {
            return try block()
        }

        let startTime = CFAbsoluteTimeGetCurrent()
        let result = try block()
        let durationMs = (CFAbsoluteTimeGetCurrent() - startTime) * 1000

        if durationMs > thresholdMs {
            logWithDuration(operation, details: details(), duration: durationMs / 1000)
        }
        return result
    }

    /// Measure and log only if async execution time exceeds threshold (in milliseconds)
    @discardableResult
    static func measureSlowAsync<T>(_ operation: String, thresholdMs: Double = 50, details: @autoclosure () -> String? = nil, block: () async throws -> T) async rethrows -> T {
        guard Defaults[.debugMode] else {
            return try await block()
        }

        let startTime = CFAbsoluteTimeGetCurrent()
        let result = try await block()
        let durationMs = (CFAbsoluteTimeGetCurrent() - startTime) * 1000

        if durationMs > thresholdMs {
            logWithDuration(operation, details: details(), duration: durationMs / 1000)
        }
        return result
    }

    /// Export logs to a file and return the URL
    static func exportLogs() -> URL? {
        guard FileManager.default.fileExists(atPath: logFileURL.path) else { return nil }
        return logFileURL
    }

    /// Clear all logs
    static func clearLogs() {
        queue.async {
            try? FileManager.default.removeItem(at: logFileURL)
        }
    }

    /// Get log count
    static func getLogCount() -> Int {
        queue.sync {
            guard FileManager.default.fileExists(atPath: logFileURL.path),
                  let content = try? String(contentsOf: logFileURL, encoding: .utf8)
            else { return 0 }

            return content.components(separatedBy: .newlines).filter { !$0.isEmpty }.count
        }
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1782** (2026-12-23): **Built-in updater fails because dockdoor.kepler.cafe lacks DNS address records**
  *Symptoms*: ## Bug Description  DockDoor's built-in updater fails with the following error:  > Update aborted: An error occurred in retrieving update information.  I initially encountered this with version 1.42.5. Updating to 1.42.7 through Homebrew succeeded, but the built-in updater continues to fail.  ## Steps to Reproduce  1. Open DockDoor Settings → Updates. 2. Check for updates. 3. Observe the error.  ## Investigation  The configured `SUFeedURL` in version 1.42.5 is:  ```text https://dockdoor.kepler.cafe/appcast.xml ```  Accessing this URL directly fails:  ```bash $ curl -v https://dockdoor.kepler.cafe/appcast.xml curl: (6) Could not resolve host: dockdoor.kepler.cafe ```  Querying Cloudflare's public DNS resolver for both IPv4 and IPv6 records:  ```bash dig @1.1.1.1 dockdoor.kepler.cafe A dig @1.1.1.1 dockdoor.kepler.cafe AAAA ```  Both queries return `NOERROR` with `ANSWER: 0` and the `kepler.cafe` SOA record in the authority section.  This suggests that the update hostname is missing its DNS address records. Is this perhaps related to the migration to `dockdoor.net`?  ## Expected Behavior  DockDoor should successfully retrieve update information and report whether a new version is available.  ## Environment  - Hardware: Apple M5 - macOS version: 27.3.1 (26C91). - Affected DockDoor versions: 1.42.5 and 1.42.7 - Date observed: December 22, 2026  ## Workaround  Updating through Homebrew works:  ```bash brew upgrade --cask --greedy dockdoor ```  Thank you for developing and maintain

- **Issue #1780** (2026-12-22): **[BUG] Minimizing window twists preview layout**
  *Symptoms*: ## Bug Description Minimizing an application window messes up the layout in the dock preview. Video attached.  ## Steps to Reproduce 1. Hover over app window 2. Minimize   ## Expected vs Actual Behavior Positions should remain the same instead of going wild :-)   ## Environment - macOS version: 27.3.1 - App version: 1.42.6  ## Screenshots (optional)  https://github.com/user-attachments/assets/d802fd99-e584-41bb-a2c4-8c0a5eb045af  <!-- Please check the box below by replacing [ ] with [x] --> - [X] I have reviewed existing issues to ensure this is not a duplicate 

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

### Incident Patch 1: `e5cedae9` (2026-12-30)
**Commit Message**: fix: retry the Dock hover subscription after it fails (#1788)

**File**: `DockDoor/Utilities/DockObserver.swift` (modified, +2/-5)
```diff
@@ -240,9 +240,6 @@ final class DockObserver {
             if result == .invalidUIElement || result == .cannotComplete {
                 resetAfterDockRebuild()
             }
-        } else if axObserver != nil {
-            // We have an observer but no subscribed element reference - reset to fix state
-            resetAfterDockRebuild()
         }
 
         if let subscribedElement = subscribedDockList,
@@ -350,8 +347,6 @@ final class DockObserver {
             return
         }
 
-        currentDockPID = dockAppPID
-
         guard let children = try? dockAppElement.children(),
               let axList = children.first(where: { element in
                   (try? element.role()) == kAXListRole
@@ -371,6 +366,8 @@ final class DockObserver {
                 CFRunLoopAddSource(CFRunLoopGetCurrent(), AXObserverGetRunLoopSource(axObserver), .commonModes)
             }
             subscribedDockList = axList
+            // Set last: the health check retries setup while this is nil.
+            currentDockPID = dockAppPID
         } catch {
             return
         }
```

---

### Incident Patch 2: `05c13d7e` (2026-12-31)
**Commit Message**: fix: stop returning visitors loading old site CSS and scripts

**File**: `alt-tab-for-mac.html` (modified, +2/-2)
```diff
@@ -20,7 +20,7 @@
     <link rel="preconnect" href="https://fonts.googleapis.com">
     <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
     <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@700;800&display=swap" rel="stylesheet">
-    <link rel="stylesheet" href="/styles.css">
+    <link rel="stylesheet" href="/styles.css?v=2">
     <script type="application/ld+json">
 {
     "@context": "https://schema.org",
@@ -185,7 +185,7 @@ <h3 itemprop="name">How is DockDoor different from AltTab?</h3>
         </div>
     </footer>
 
-    <script src="/scripts.js" type="module"></script>
+    <script src="/scripts.js?v=2" type="module"></script>
 </body>
 
 </html>
```

**File**: `dock-replacement.html` (modified, +2/-2)
```diff
@@ -20,7 +20,7 @@
     <link rel="preconnect" href="https://fonts.googleapis.com">
     <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
     <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@700;800&display=swap" rel="stylesheet">
-    <link rel="stylesheet" href="/styles.css">
+    <link rel="stylesheet" href="/styles.css?v=2">
     <script type="application/ld+json">
 {
     "@context": "https://schema.org",
@@ -206,7 +206,7 @@ <h3 itemprop="name">Is it safe to replace the macOS Dock?</h3>
         </div>
     </footer>
 
-    <script src="/scripts.js" type="module"></script>
+    <script src="/scripts.js?v=2" type="module"></script>
 </body>
 
 </html>
```

**File**: `docs.html` (modified, +2/-2)
```diff
@@ -20,7 +20,7 @@
     <link rel="preconnect" href="https://fonts.googleapis.com">
     <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
     <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@700;800&display=swap" rel="stylesheet">
-    <link rel="stylesheet" href="/styles.css">
+    <link rel="stylesheet" href="/styles.css?v=2">
     <script type="application/ld+json">
 {
     "@context": "https://schema.org",
@@ -302,7 +302,7 @@ <h2>CLI Usage</h2>
         </div>
     </footer>
 
-    <script src="/scripts.js" type="module"></script>
+    <script src="/scripts.js?v=2" type="module"></script>
 </body>
 
 </html>
```

**File**: `donate.html` (modified, +2/-2)
```diff
@@ -20,7 +20,7 @@
     <link rel="preconnect" href="https://fonts.googleapis.com">
     <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
     <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@700;800&display=swap" rel="stylesheet">
-    <link rel="stylesheet" href="/styles.css">
+    <link rel="stylesheet" href="/styles.css?v=2">
     <script type="application/ld+json">
 {
     "@context": "https://schema.org",
@@ -119,7 +119,7 @@ <h1>Support DockDoor</h1>
         </div>
     </footer>
 
-    <script src="/scripts.js" type="module"></script>
+    <script src="/scripts.js?v=2" type="module"></script>
 </body>
 
 </html>
```

**File**: `index.html` (modified, +6/-5)
```diff
@@ -25,13 +25,14 @@
     <link rel="icon" href="/Assets/Assets.xcassets/AppIcon.appiconset/AppIcon-iOS-Default-128x128@1x.png">
     <link rel="apple-touch-icon" href="/Assets/Assets.xcassets/AppIcon.appiconset/AppIcon-iOS-Default-256x256@1x.png">
     <link rel="preload" href="/resources/web/home/zen-maru-gothic-900.woff2" as="font" type="font/woff2" crossorigin>
-    <link rel="stylesheet" href="/styles.css">
-    <link rel="stylesheet" href="/resources/web/home/home.css">
+    <link rel="stylesheet" href="/styles.css?v=2">
+    <link rel="stylesheet" href="/resources/web/home/home.css?v=2">
     <script>
         if (!matchMedia('(prefers-reduced-motion: reduce)').matches && document.createElement('canvas').getContext('webgl2')) {
             document.documentElement.classList.add('magic');
+            addEventListener('DOMContentLoaded', () => { if (!document.documentElement.dataset.tone) document.documentElement.classList.remove('magic'); });
             for (const name of ['three.min', 'opening', 'face', 'sky', 'drift', 'util']) {
-                document.head.append(Object.assign(document.createElement('link'), { rel: 'modulepreload', href: `/resources/web/home/${name}.js` }));
+                document.head.append(Object.assign(document.createElement('link'), { rel: 'modulepreload', href: `/resources/web/home/${name}.js?v=2` }));
             }
         }
     </script>
@@ -679,8 +680,8 @@ <h2 id="sheet-title">Your download has started.</h2>
 
     <div class="toast" id="toast" role="status" aria-live="polite"></div>
 
-    <script src="/scripts.js" type="module"></script>
-    <script src="/resources/web/home/home.js" type="module" onerror="document.documentElement.classList.remove('magic')"></script>
+    <script src="/scripts.js?v=2" type="module"></script>
+    <script src="/resources/web/home/home.js?v=2" type="module"></script>
 </body>
 
 </html>
```

**File**: `permissions.html` (modified, +2/-2)
```diff
@@ -20,7 +20,7 @@
     <link rel="preconnect" href="https://fonts.googleapis.com">
     <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
     <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@700;800&display=swap" rel="stylesheet">
-    <link rel="stylesheet" href="/styles.css">
+    <link rel="stylesheet" href="/styles.css?v=2">
     <script type="application/ld+json">
 {
     "@context": "https://schema.org",
@@ -189,7 +189,7 @@ <h3 itemprop="name">Why can't DockDoor use Choose Apps instead?</h3>
         </div>
     </footer>
 
-    <script src="/scripts.js" type="module"></script>
+    <script src="/scripts.js?v=2" type="module"></script>
 </body>
 
 </html>
```

**File**: `resources/web/home/drift.js` (modified, +1/-1)
```diff
@@ -1,4 +1,4 @@
-import * as T from './three.min.js';
+import * as T from './three.min.js?v=2';
 
 const WINDOW_FRAG = `
 precision highp float;
```

**File**: `resources/web/home/face.js` (modified, +2/-2)
```diff
@@ -1,5 +1,5 @@
-import * as T from './three.min.js';
-import { mix } from './util.js';
+import * as T from './three.min.js?v=2';
+import { mix } from './util.js?v=2';
 
 /* The app icon, modelled from its 1024 px artwork: a frame, and a door with a face. */
 export function buildFace(portalMat) {
```

---

### Incident Patch 3: `49758ef3` (2026-12-31)
**Commit Message**: feat: rebuild the homepage around the app icon door

**File**: `README.md` (modified, +14/-12)
```diff
@@ -26,11 +26,11 @@
 
 **Every window, one hover away.**
 
-Live window previews, Alt+Tab switching and keyboard controls for the Dock you already have.
+Window previews, Alt+Tab switching and keyboard controls for the Dock you already have.
 
 </div>
 
-![DockDoor showing four Chrome windows as live previews above the Dock](resources/web/previews-poster.webp)
+![DockDoor showing four Chrome windows as previews above the Dock](resources/web/previews-poster.webp)
 
 ## Table of Contents
 
@@ -47,7 +47,7 @@ Live window previews, Alt+Tab switching and keyboard controls for the Dock you a
 
 ## About The Project
 
-**DockDoor** brings window previews to the macOS Dock, the way Windows and Linux have had them for years. Hover an app in the Dock to see all of its open windows as live thumbnails, then click one to switch to it, or close, minimize and quit it right from the preview.
+**DockDoor** brings window previews to the macOS Dock, the way Windows and Linux have had them for years. Hover an app in the Dock to see all of its open windows as thumbnails, then click one to switch to it, or close, minimize and quit it right from the preview.
 
 It doesn't replace the Dock. DockDoor is a small native app that runs from the menu bar and adds to the Dock that ships with macOS, in Liquid Glass on macOS 26 and later.
 
@@ -60,7 +60,7 @@ See it in motion at **[dockdoor.net](https://dockdoor.net)**.
 - **[Download DockDoor.dmg](https://github.com/ejbills/DockDoor/releases/latest/download/DockDoor.dmg)**
 - Or with Homebrew: `brew install --cask dockdoor`
 
-Free for macOS 13 Ventura and later, on Apple silicon and Intel. Notarized by Apple, and it keeps itself up to date.
+Free for macOS 13 Ventura and later, on Apple silicon and Intel. Notarized by Apple, and it can check for updates on its own.
 
 Only download DockDoor from [dockdoor.net](https://dockdoor.net) or this repository's [releases](https://github.com/ejbills/DockDoor/releases).
 
@@ -76,22 +76,22 @@ Hover any app in the Dock to see its windows, including ones on other desktops,
 
 ### Alt+Tab for every window
 
-Hold <kbd>⌥</kbd> and press <kbd>Tab</kbd> to see every open window, not just every app. Press <kbd>Tab</kbd> to move through them and release to switch. Type to search, or change the shortcut in Settings.
+Hold <kbd>⌥</kbd> and press <kbd>Tab</kbd> to see every open window, not just every app. Press <kbd>Tab</kbd> to move through them and release to switch. You can turn on search and change the shortcut in Settings.
 
 ![The window switcher showing four windows](resources/web/switcher.webp)
 
 ### Command-Tab, with windows
 
-While you hold <kbd>⌘</kbd> and <kbd>Tab</kbd>, DockDoor shows the highlighted app's windows above the built-in app switcher, so you can pick a specific window.
+While you hold <kbd>⌘</kbd> and <kbd>Tab</kbd>, DockDoor shows the highlighted app's windows above the built-in app switcher, so you can pick a specific window. Turn it on in Settings › Cmd+Tab.
 
 ![Command-Tab with window previews above it](resources/web/cmd-tab.webp)
 
 ### Folders, widgets and more
 
 <table>
   <tr>
-    <td width="50%"><img src="resources/web/folder-pop.webp" alt="A Dock folder opened as a sortable list of files"><br><b>Folder Pop</b><br>Hover a folder in the Dock to see, sort and open what's inside.</td>
-    <td width="50%"><img src="resources/web/music-widget-poster.webp" alt="A music player shown when hovering an app that's playing audio"><br><b>Music controls</b><br>Hover an app that's playing audio for a player instead of thumbnails, with synced lyrics for Spotify and Apple Music.</td>
+    <td width="50%"><img src="resources/web/folder-pop.webp" alt="A Dock folder opened as a sortable list of files"><br><b>Folder Pop</b><br>Hover a folder in the Dock to see, sort and open what's inside. Turn it on in Settings › Widgets.</td>
+    <td width="50%"><img src="resources/web/music-widget-poster.webp" alt="A music player shown when hovering an app that's playing audio"><br><b>Music controls</b><br>Hover an app that's playing audio for player controls. On macOS 15 and later, pin the player to your desktop, where it can show lyrics too.</td>
   </tr>
   <tr>
     <td width="50%"><img src="resources/web/compact-list.webp" alt="Four windows shown as a compact list of titles"><br><b>Compact list</b><br>Show an app's windows as a list of titles, all the time or once it has a lot of them.</td>
@@ -101,9 +101,9 @@ While you hold <kbd>⌘</kbd> and <kbd>Tab</kbd>, DockDoor shows the highlighted
 
 Plus:
 
-- **Gestures:** swipe two fingers on a preview to minimize or maximize a window, scroll on a Dock icon to show or hide an app, or shake a preview to minimize everything else.
+- **Gestures:** swipe two fingers on a preview to minimize or maximize a window. You can also turn on scrolling a Dock icon to show or hide its app, and shaking a preview to minimize everything else.
 - **Quick quit:** hold <kbd>⌘</kbd> and right-click a Dock icon to quit the app, o
```

**File**: `alt-tab-for-mac.html` (modified, +49/-75)
```diff
@@ -5,11 +5,11 @@
     <meta charset="UTF-8">
     <meta name="viewport" content="width=device-width, initial-scale=1">
     <title>Alt+Tab for Mac: Switch Windows, Not Just Apps, with DockDoor</title>
-    <meta name="description" content="Command-Tab on a Mac switches apps, not windows. DockDoor adds a free Windows-style Alt+Tab to macOS: hold Option and press Tab to see every open window with a live preview.">
+    <meta name="description" content="Command-Tab on a Mac switches apps, not windows. DockDoor adds a free Windows-style Alt+Tab to macOS: hold Option and press Tab to see every open window with a preview.">
     <meta name="theme-color" content="#F4F5F7">
     <meta property="og:site_name" content="DockDoor">
     <meta property="og:title" content="Alt+Tab for Mac: Switch Windows, Not Just Apps, with DockDoor">
-    <meta property="og:description" content="Command-Tab on a Mac switches apps, not windows. DockDoor adds a free Windows-style Alt+Tab to macOS: hold Option and press Tab to see every open window with a live preview.">
+    <meta property="og:description" content="Command-Tab on a Mac switches apps, not windows. DockDoor adds a free Windows-style Alt+Tab to macOS: hold Option and press Tab to see every open window with a preview.">
     <meta property="og:type" content="website">
     <meta property="og:url" content="https://dockdoor.net/alt-tab-for-mac">
     <meta property="og:image" content="https://dockdoor.net/resources/web/og.jpg">
@@ -20,7 +20,7 @@
     <link rel="preconnect" href="https://fonts.googleapis.com">
     <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
     <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@700;800&display=swap" rel="stylesheet">
-    <link rel="stylesheet" href="styles.css">
+    <link rel="stylesheet" href="/styles.css">
     <script type="application/ld+json">
 {
     "@context": "https://schema.org",
@@ -39,65 +39,17 @@
             "item": "https://dockdoor.net/alt-tab-for-mac"
         }
     ]
-}
-    </script>
-    <script type="application/ld+json">
-{
-    "@context": "https://schema.org",
-    "@type": "FAQPage",
-    "mainEntity": [
-        {
-            "@type": "Question",
-            "name": "Is there an Alt+Tab on Mac?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "Not built in. Command-Tab on a Mac switches between apps, not windows, and Command-` cycles the windows of the app in front. DockDoor adds a Windows-style Alt+Tab: hold Option and press Tab to see every open window, each with a live preview."
-            }
-        },
-        {
-            "@type": "Question",
-            "name": "How do I switch between windows of the same app on a Mac?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "Without extra software, press Command-` to cycle the front app's windows. With DockDoor, hold Option and press Tab to pick from every window of every app, or hover the app's icon in the Dock to see just that app's windows."
-            }
-        },
-        {
-            "@type": "Question",
-            "name": "Is DockDoor's Alt+Tab free?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "Yes. DockDoor is free and open source under GPL-3.0, with every feature included and no trial, subscription or paywall."
-            }
-        },
-        {
-            "@type": "Question",
-            "name": "Can I use the Alt key, or Command-Tab, instead of Option-Tab?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "Option is the Mac's Alt key, so Option-Tab is Alt+Tab. You can change the shortcut in Settings › Keybinds. DockDoor can also show the highlighted app's windows above the built-in Command-Tab switcher, in Settings › Cmd+Tab."
-            }
-        },
-        {
-            "@type": "Question",
-            "name": "How is DockDoor different from AltTab?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "AltTab is a free, open source window switcher. DockDoor has a window switcher too, and also shows live window previews when you hover an app in the Dock, so one app covers both."
-            }
-        }
-    ]
 }
     </script>
 </head>
 
-<body class="page-alt-tab">
+<body class="page">
     <a class="skip" href="#main">Skip to content</a>
 
     <header class="nav-wrap">
-        <nav class="nav glass" aria-label="Main">
-            <a href="/" class="nav-brand" aria-label="DockDoor home">
-                <img src="/resources/web/icon-128.webp" alt="" width="28" height="28">
+        <nav class="nav" aria-label="Main">
+            <a href="/#top" class="nav-brand" aria-label="DockDoor home">
+                <img src="/resources/web/icon-128.webp" alt="" width="30" height="30">
                 <span>DockDoor</span>
             </a>
             <ul 
```

**File**: `dock-replacement.html` (modified, +45/-71)
```diff
@@ -20,7 +20,7 @@
     <link rel="preconnect" href="https://fonts.googleapis.com">
     <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
     <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@700;800&display=swap" rel="stylesheet">
-    <link rel="stylesheet" href="styles.css">
+    <link rel="stylesheet" href="/styles.css">
     <script type="application/ld+json">
 {
     "@context": "https://schema.org",
@@ -39,65 +39,17 @@
             "item": "https://dockdoor.net/dock-replacement"
         }
     ]
-}
-    </script>
-    <script type="application/ld+json">
-{
-    "@context": "https://schema.org",
-    "@type": "FAQPage",
-    "mainEntity": [
-        {
-            "@type": "Question",
-            "name": "Is DockDoor a Dock replacement?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "No. DockDoor is a free add-on for the Dock Apple gives you: it adds live window previews and an Alt+Tab window switcher and leaves the rest of the Dock alone. DockDoor Pro, a separate app from the same developer, is the Dock replacement."
-            }
-        },
-        {
-            "@type": "Question",
-            "name": "What is the best Dock replacement for Mac?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "It depends on what you want changed. DockDoor Pro replaces the Dock with one that has live window previews, a window switcher, a Dock on every display, widgets, a file tray and profiles, for $20 once. uBar is built around a Windows-style taskbar of titled window buttons. If previews are all you're missing, the free DockDoor is enough and nothing needs replacing."
-            }
-        },
-        {
-            "@type": "Question",
-            "name": "Is there a free Dock replacement for Mac?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "The free options add to Apple's Dock rather than replace it. DockDoor is free and open source. Full replacements are paid apps; DockDoor Pro has a 48-hour free trial with every feature and no account or card."
-            }
-        },
-        {
-            "@type": "Question",
-            "name": "Do I need both DockDoor and DockDoor Pro?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "No. They're separate apps and neither needs the other. If DockDoor Pro is replacing your Dock, it has its own window previews and switcher."
-            }
-        },
-        {
-            "@type": "Question",
-            "name": "Is it safe to replace the macOS Dock?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "Yes. A Dock replacement is an ordinary app that draws its own Dock and hides Apple's. It doesn't modify system files or need System Integrity Protection turned off, and quitting it brings Apple's Dock back."
-            }
-        }
-    ]
 }
     </script>
 </head>
 
-<body class="page-dock-replacement">
+<body class="page">
     <a class="skip" href="#main">Skip to content</a>
 
     <header class="nav-wrap">
-        <nav class="nav glass" aria-label="Main">
-            <a href="/" class="nav-brand" aria-label="DockDoor home">
-                <img src="/resources/web/icon-128.webp" alt="" width="28" height="28">
+        <nav class="nav" aria-label="Main">
+            <a href="/#top" class="nav-brand" aria-label="DockDoor home">
+                <img src="/resources/web/icon-128.webp" alt="" width="30" height="30">
                 <span>DockDoor</span>
             </a>
             <ul class="nav-links" id="nav-links">
@@ -127,18 +79,18 @@ <h1>Do you need a Dock replacement for your Mac?</h1>
 
         <section class="docs-section" id="short-answer">
             <h2>The short answer</h2>
-            <p>If the only thing you miss is seeing an app's open windows, you don't need to replace the Dock. <a href="/">DockDoor</a> adds live window previews and Alt+Tab to the built-in Dock, and it's free and open source.</p>
-            <p>If you want to change the Dock itself, you want a Dock replacement: an app that draws its own Dock and hides Apple's. That's <a href="https://pro.dockdoor.net">DockDoor Pro</a>, a separate app from the same developer.</p>
+            <p>If the only thing you miss is seeing an app's open windows, you don't need to replace the Dock. <a href="/">DockDoor</a> adds window previews and Alt+Tab to the built-in Dock, and it's free and open source.</p>
+            <p>If you want to change the Dock itself, you want a Dock replacement: an app that draws its own Dock and hides Apple's. That's <a href="https://pro.dockdoor.net">DockDoor Pro</a>, a separate app from the same studio.</p>
         </section>
 
         <section class="docs-section" id="add-on">
             <h2>A Dock add-on: DockDoor</h2>
             <p>DockDoor leaves Apple's Dock where it is and
```

**File**: `docs.html` (modified, +15/-13)
```diff
@@ -20,7 +20,7 @@
     <link rel="preconnect" href="https://fonts.googleapis.com">
     <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
     <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@700;800&display=swap" rel="stylesheet">
-    <link rel="stylesheet" href="styles.css">
+    <link rel="stylesheet" href="/styles.css">
     <script type="application/ld+json">
 {
     "@context": "https://schema.org",
@@ -43,13 +43,13 @@
     </script>
 </head>
 
-<body class="page-docs">
+<body class="page">
     <a class="skip" href="#main">Skip to content</a>
 
     <header class="nav-wrap">
-        <nav class="nav glass" aria-label="Main">
-            <a href="/" class="nav-brand" aria-label="DockDoor home">
-                <img src="/resources/web/icon-128.webp" alt="" width="28" height="28">
+        <nav class="nav" aria-label="Main">
+            <a href="/#top" class="nav-brand" aria-label="DockDoor home">
+                <img src="/resources/web/icon-128.webp" alt="" width="30" height="30">
                 <span>DockDoor</span>
             </a>
             <ul class="nav-links" id="nav-links">
@@ -78,8 +78,8 @@ <h1>DockDoor documentation</h1>
     <!-- Content -->
     <div class="docs-content">
 
-        <nav class="docs-toc">
-            <h3>On this page</h3>
+        <nav class="docs-toc" aria-label="On this page">
+            <h2>On this page</h2>
             <ul>
                 <li><a href="#quickstart">Quick Start</a></li>
                 <li><a href="#commands">Command Reference</a></li>
@@ -123,14 +123,14 @@ <h3>Preview Commands</h3>
             <ul>
                 <li><code>at "x,y"</code> &mdash; position the preview at specific coordinates</li>
                 <li><code>dock frame "x,y,w,h"</code> &mdash; position relative to a dock icon rect</li>
-                <li><code>with delay true</code> &mdash; use the configured hover delay</li>
+                <li><code>with delay true</code> &mdash; use the configured hover delay, which only applies together with <code>dock frame</code></li>
             </ul>
 
 <pre>-- Show Safari preview at a specific position
 tell application "DockDoor" to show preview "Safari" at "500,400"
 
 -- Show by bundle ID with hover delay
-tell application "DockDoor" to show preview "com.apple.Safari" by "bundle" with delay true</pre>
+tell application "DockDoor" to show preview "com.apple.Safari" by "bundle" dock frame "600,1000,64,64" with delay true</pre>
         </section>
 
         <!-- Window Actions -->
@@ -179,7 +179,7 @@ <h2>Querying Windows & Apps</h2>
                     <tr><th>Command</th><th>Description</th></tr>
                 </thead>
                 <tbody>
-                    <tr><td><code>list apps</code></td><td>All running apps with window counts</td></tr>
+                    <tr><td><code>list apps</code></td><td>Running apps that have windows, with window counts</td></tr>
                     <tr><td><code>list windows</code></td><td>All windows across all apps</td></tr>
                     <tr><td><code>list windows "Safari"</code></td><td>Windows for a specific app</td></tr>
                     <tr><td><code>get active window</code></td><td>Info about the frontmost window</td></tr>
@@ -271,7 +271,7 @@ <h2>CLI Usage</h2>
         <div class="wrap footer-grid">
             <div class="footer-brand">
                 <p class="footer-name"><img src="/resources/web/icon-128.webp" alt="" width="32" height="32"> DockDoor</p>
-                <p>Free and open source under GPL-3.0.<br>Made by <a href="https://github.com/ejbills">Ethan Bills</a> and contributors.</p>
+                <p>Free and open source under GPL-3.0.<br>Made by <a href="https://kepler.cafe">kepler.cafe</a> and contributors.</p>
             </div>
             <nav class="footer-cols" aria-label="Footer">
                 <div>
@@ -292,15 +292,17 @@ <h2>CLI Usage</h2>
                     <a href="/works-with">Works with DockDoor</a>
                 </div>
                 <div>
-                    <p class="footer-h">Same developer</p>
+                    <p class="footer-h">More from kepler.cafe</p>
                     <a href="https://pro.dockdoor.net">DockDoor Pro</a>
                     <a href="/dock-replacement">Dock replacement for Mac</a>
+                    <a href="https://lookielooapp.org">LookieLoo</a>
+                    <a href="https://kepler.cafe/#contact">Contact us</a>
                 </div>
             </nav>
         </div>
     </footer>
 
-    <script src="scripts.js" defer></script>
+    <script src="/scripts.js" type="module"></script>
 </body>
 
 </html>
```

**File**: `donate.html` (modified, +17/-15)
```diff
@@ -20,7 +20,7 @@
     <link rel="preconnect" href="https://fonts.googleapis.com">
     <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
     <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@700;800&display=swap" rel="stylesheet">
-    <link rel="stylesheet" href="styles.css">
+    <link rel="stylesheet" href="/styles.css">
     <script type="application/ld+json">
 {
     "@context": "https://schema.org",
@@ -43,17 +43,17 @@
     </script>
 </head>
 
-<body class="page-donate">
+<body class="page">
     <svg class="sprite" aria-hidden="true" focusable="false">
         <symbol id="i-heart" viewBox="0 0 16 16"><path fill="currentColor" d="M8 14.2S1.5 10.3 1.5 5.9A3.4 3.4 0 0 1 8 4.3a3.4 3.4 0 0 1 6.5 1.6c0 4.4-6.5 8.3-6.5 8.3z"/></symbol>
     </svg>
 
     <a class="skip" href="#main">Skip to content</a>
 
     <header class="nav-wrap">
-        <nav class="nav glass" aria-label="Main">
-            <a href="/" class="nav-brand" aria-label="DockDoor home">
-                <img src="/resources/web/icon-128.webp" alt="" width="28" height="28">
+        <nav class="nav" aria-label="Main">
+            <a href="/#top" class="nav-brand" aria-label="DockDoor home">
+                <img src="/resources/web/icon-128.webp" alt="" width="30" height="30">
                 <span>DockDoor</span>
             </a>
             <ul class="nav-links" id="nav-links">
@@ -71,24 +71,24 @@
         </nav>
     </header>
 
-    <main id="main" class="donate">
-        <div class="wrap donate-inner">
-            <span class="app-icon"><img class="download-icon" src="/resources/web/icon-320.webp" alt="DockDoor app icon" width="160" height="160"></span>
+    <main id="main">
+        <div class="wrap donate">
+            <img src="/resources/web/icon-320.webp" alt="DockDoor app icon" width="150" height="150">
             <h1>Support DockDoor</h1>
-            <p class="donate-lead">DockDoor is an independent, open-source project with no investors and no ads. Donations pay for the time it takes to keep it free, private and working on every new macOS.</p>
-            <div class="donate-actions">
+            <p class="donate-lead">DockDoor is an independent, open-source project with no investors and no third-party ads. Donations pay for the time it takes to keep it free, private and working on every new macOS.</p>
+            <div class="actions actions-center">
                 <a href="https://github.com/sponsors/ejbills" class="btn btn-ink btn-lg" target="_blank" rel="noopener noreferrer"><svg width="18" height="18" aria-hidden="true"><use href="#i-heart"/></svg> Sponsor on GitHub</a>
-                <a href="https://www.buymeacoffee.com/keplercafe" class="btn btn-quiet btn-lg" target="_blank" rel="noopener noreferrer">Buy me a coffee</a>
+                <a href="https://www.buymeacoffee.com/keplercafe" class="btn btn-soft btn-lg" target="_blank" rel="noopener noreferrer">Buy me a coffee</a>
             </div>
-            <p class="donate-note">Want more than previews? Buying <a href="https://pro.dockdoor.net">DockDoor Pro</a> also funds DockDoor Free.</p>
+            <p class="donate-note">Want more than previews? Buying <a href="https://pro.dockdoor.net" class="text-link">DockDoor Pro</a> also funds DockDoor Free.</p>
         </div>
     </main>
 
     <footer class="footer">
         <div class="wrap footer-grid">
             <div class="footer-brand">
                 <p class="footer-name"><img src="/resources/web/icon-128.webp" alt="" width="32" height="32"> DockDoor</p>
-                <p>Free and open source under GPL-3.0.<br>Made by <a href="https://github.com/ejbills">Ethan Bills</a> and contributors.</p>
+                <p>Free and open source under GPL-3.0.<br>Made by <a href="https://kepler.cafe">kepler.cafe</a> and contributors.</p>
             </div>
             <nav class="footer-cols" aria-label="Footer">
                 <div>
@@ -109,15 +109,17 @@ <h1>Support DockDoor</h1>
                     <a href="/works-with">Works with DockDoor</a>
                 </div>
                 <div>
-                    <p class="footer-h">Same developer</p>
+                    <p class="footer-h">More from kepler.cafe</p>
                     <a href="https://pro.dockdoor.net">DockDoor Pro</a>
                     <a href="/dock-replacement">Dock replacement for Mac</a>
+                    <a href="https://lookielooapp.org">LookieLoo</a>
+                    <a href="https://kepler.cafe/#contact">Contact us</a>
                 </div>
             </nav>
         </div>
     </footer>
 
-    <script src="scripts.js" defer></script>
+    <script src="/scripts.js" type="module"></script>
 </body>
 
 </html>
```

**File**: `llms.txt` (modified, +4/-3)
```diff
@@ -1,6 +1,6 @@
 # DockDoor
 
-> DockDoor is a free, open source Mac app that adds live window previews and a Windows-style Alt+Tab window switcher to the built-in macOS Dock. It is an add-on for Apple's Dock, not a Dock replacement. DockDoor Pro (https://pro.dockdoor.net) is a separate paid app from the same developer that replaces the Dock.
+> DockDoor is a free, open source Mac app that adds window previews and a Windows-style Alt+Tab window switcher to the built-in macOS Dock. It is an add-on for Apple's Dock, not a Dock replacement. DockDoor Pro (https://pro.dockdoor.net) is a separate paid app from the same studio that replaces the Dock.
 
 ## Quick Facts
 
@@ -10,6 +10,7 @@
 - Install: https://dockdoor.net, https://github.com/ejbills/DockDoor/releases, or `brew install --cask dockdoor`
 - Permissions: Accessibility and Screen Recording, which macOS requires to find windows and draw their previews. On macOS 27.3 and later, Accessibility for apps like DockDoor is granted under System & App Protection Override: https://dockdoor.net/permissions
 - Developer: Ethan Bills (https://github.com/ejbills) and contributors
+- Studio: kepler.cafe, Ethan and Camie Bills (https://kepler.cafe). Contact: https://kepler.cafe/#contact
 - Source: https://github.com/ejbills/DockDoor
 - Docs, AppleScript and CLI: https://dockdoor.net/docs
 - Alt+Tab for Mac (Option-Tab window switcher): https://dockdoor.net/alt-tab-for-mac
@@ -19,7 +20,7 @@
 
 They are separate apps, and neither needs the other.
 
-- DockDoor (free) keeps Apple's Dock and adds window previews, Alt+Tab, window controls on previews and trackpad gestures.
+- DockDoor (free) keeps Apple's Dock and adds window previews, Alt+Tab, window controls on previews and optional trackpad gestures.
 - DockDoor Pro ($20 once for three Macs, 48-hour free trial, macOS 14.6 or later) is a Dock replacement for Mac. It draws its own Dock and hides Apple's, with a Dock on every display, live window previews, a window switcher, a floating or full-width taskbar style, nearly 50 widgets, a file tray and profiles. https://pro.dockdoor.net
 - Which one to pick: https://dockdoor.net/dock-replacement
 - Every Dock replacement app for Mac, compared: https://pro.dockdoor.net/dock-replacement-for-mac/
@@ -33,7 +34,7 @@ Q: Is DockDoor a HyperDock alternative?
 A: Yes. It adds the same hover previews to the Dock and is actively updated.
 
 Q: Why does macOS 27.3 say DockDoor can read my email and see hidden photos?
-A: macOS 27.3 shows the same warnings for every app in System & App Protection Override, which is the only setting that gives the Accessibility access DockDoor uses. DockDoor only uses it to find the Dock icon under the pointer, list and arrange windows, and watch for its own shortcuts. https://dockdoor.net/permissions
+A: macOS 27.3 shows the same warnings for every app in System & App Protection Override, which is the only setting that gives the Accessibility access DockDoor uses. DockDoor only uses it to find the Dock icon under the pointer, list, arrange and close windows, and respond to its own shortcuts, clicks and gestures. https://dockdoor.net/permissions
 
 Q: Where is it safe to download?
 A: Only dockdoor.net, github.com/ejbills/DockDoor or Homebrew for DockDoor, and pro.dockdoor.net for DockDoor Pro. There is no legitimate free copy of DockDoor Pro beyond its 48-hour trial.
```

**File**: `permissions.html` (modified, +30/-48)
```diff
@@ -20,7 +20,7 @@
     <link rel="preconnect" href="https://fonts.googleapis.com">
     <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
     <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@700;800&display=swap" rel="stylesheet">
-    <link rel="stylesheet" href="styles.css">
+    <link rel="stylesheet" href="/styles.css">
     <script type="application/ld+json">
 {
     "@context": "https://schema.org",
@@ -39,49 +39,17 @@
             "item": "https://dockdoor.net/permissions"
         }
     ]
-}
-    </script>
-    <script type="application/ld+json">
-{
-    "@context": "https://schema.org",
-    "@type": "FAQPage",
-    "mainEntity": [
-        {
-            "@type": "Question",
-            "name": "Why does macOS say DockDoor can read my email and see my hidden photos?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "On macOS 27.3 and later, the only setting that lets DockDoor see and switch your windows is System & App Protection Override, and macOS shows the same warnings for every app added there. DockDoor only uses it to find the Dock icon you point at, list and arrange windows, and watch for its own shortcuts. It doesn't read your email, photos or browsing history, and nothing leaves your Mac."
-            }
-        },
-        {
-            "@type": "Question",
-            "name": "Do I need to do anything after updating to macOS 27.3?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "No. Apple says all app permissions granted before the update remain in effect. You only go through the new setup on a fresh install, or if you remove DockDoor from the list."
-            }
-        },
-        {
-            "@type": "Question",
-            "name": "Why can't DockDoor use Choose Apps instead?",
-            "acceptedAnswer": {
-                "@type": "Answer",
-                "text": "Choose Apps limits an app to the apps you pick. DockDoor works with the Dock and every app you hover or switch to, and its shortcuts have to work in whichever app is in front. With Choose Apps, the switcher only responds in the apps on your list."
-            }
-        }
-    ]
 }
     </script>
 </head>
 
-<body class="page-permissions">
+<body class="page">
     <a class="skip" href="#main">Skip to content</a>
 
     <header class="nav-wrap">
-        <nav class="nav glass" aria-label="Main">
-            <a href="/" class="nav-brand" aria-label="DockDoor home">
-                <img src="/resources/web/icon-128.webp" alt="" width="28" height="28">
+        <nav class="nav" aria-label="Main">
+            <a href="/#top" class="nav-brand" aria-label="DockDoor home">
+                <img src="/resources/web/icon-128.webp" alt="" width="30" height="30">
                 <span>DockDoor</span>
             </a>
             <ul class="nav-links" id="nav-links">
@@ -129,7 +97,7 @@ <h2>What DockDoor uses it for</h2>
                 <li>Bring a window to the front, or minimize, close or move it when you ask</li>
                 <li>Watch for its own shortcuts, like Option-Tab, and trackpad swipes. Every other key passes straight through.</li>
             </ul>
-            <p>The warnings macOS shows describe what any app with this access could do, like reading your email and messages, viewing hidden photos, browsing websites as you and seeing everything you type. They're the same for every app. DockDoor does none of it. It has no servers, no analytics and nothing leaves your Mac, and the <a href="https://github.com/ejbills/DockDoor" class="text-link">source code</a> is open for anyone to check.</p>
+            <p>The warnings macOS shows describe what any app with this access could do, like reading your email and messages, viewing hidden photos, browsing websites as you and seeing everything you type. They're the same for every app. DockDoor does none of it. It has no analytics, and pictures of your windows stay on your Mac. It only goes online to check for updates, load the DockDoor Pro icon in Settings, and look up lyrics or album art for its music controls. The <a href="https://github.com/ejbills/DockDoor" class="text-link">source code</a> is open for anyone to check.</p>
             <p>Window previews use a separate permission, Screen &amp; System Audio Recording. Without it, DockDoor shows window titles in a list instead of pictures.</p>
         </section>
 
@@ -161,14 +129,26 @@ <h2>Tell Apple</h2>
             <p><a href="https://www.apple.com/feedback/macos/" class="btn btn-ink">Send feedback to Apple</a></p>
         </section>
 
-        <section class="docs-section" id="questions">
+        <section class="docs-section" id="questions" itemscope itemtype="https://schema.org/FAQPage">
             <h2>Questions</h2>
-            <h3>Why does macOS say DockDoor can read my email and see my hidden photos?</h3>
-            <p>On macOS 27.3 and later, the only settin
```

**File**: `resources/web/home/drift.js` (added, +121/-0)
```diff
@@ -0,0 +1,121 @@
+import * as T from './three.min.js';
+
+const WINDOW_FRAG = `
+precision highp float;
+uniform sampler2D uTex;uniform vec4 uCell;uniform vec2 uSize;uniform float uAlpha,uDim,uFx,uRadius;
+varying vec2 vP;
+float box(vec2 p,vec2 b,float r){vec2 q=abs(p)-b+r;return length(max(q,0.))+min(max(q.x,q.y),0.)-r;}
+void main(){
+  vec2 b=uSize*.5;
+  float d=box(vP,b,uRadius);
+  float aa=max(fwidth(d),1e-4);
+  float a=1.-smoothstep(-aa,aa*.2,d);
+  vec2 t=clamp(vP/uSize+.5,.003,.997);
+  vec3 c=texture2D(uTex,uCell.xy+t*uCell.zw).rgb;
+  c=mix(vec3(.149,.141,.243),c,uDim);
+  float rim=smoothstep(-.016,-.002,d)*(.30+.70*smoothstep(-.5,.5,dot(normalize(vP+1e-4),vec2(-.5,.85))));
+  c=mix(c,vec3(.80,.84,1.),rim*.75*uFx);
+  float sh=exp(-max(d,0.)*9.)*.42*uFx*(1.-a);
+  float al=a+sh;
+  gl_FragColor=vec4(c*a/max(al,1e-4),al*uAlpha);
+}`;
+
+/* Six real window captures. The first four end up on the thumbnails in previews-poster.webp. */
+export async function buildWindows() {
+    const tex = await new T.TextureLoader().loadAsync('/resources/web/home/windows.webp');
+    tex.minFilter = T.LinearMipmapLinearFilter;
+    tex.anisotropy = 8;
+    const layout = [
+        { cell: 0, home: 0, aspect: 1.572, x: -0.66, y: 0.5, d: 7, w: 0.31, r: [0.1, 0.5, 0.05], delay: 0 },
+        { cell: 1, home: 1, aspect: 1.572, x: 0.6, y: 0.56, d: 6, w: 0.3, r: [0.12, -0.46, -0.05], delay: 0.08 },
+        { cell: 2, home: 2, aspect: 1.572, x: -0.56, y: -0.52, d: 5.4, w: 0.32, r: [-0.14, 0.38, -0.04], delay: 0.16 },
+        { cell: 3, home: 3, aspect: 1.572, x: 0.64, y: -0.46, d: 6.6, w: 0.3, r: [-0.1, -0.42, 0.06], delay: 0.24 },
+        { cell: 4, home: -1, aspect: 1.503, x: -0.04, y: 0.86, d: 10, w: 0.25, r: [0.3, 0.08, 0.03], delay: 0 },
+        { cell: 5, home: -1, aspect: 1.836, x: 0.05, y: -0.88, d: 9, w: 0.27, r: [-0.32, -0.1, -0.03], delay: 0 },
+    ];
+    return layout.map((w) => {
+        const h = 1 / w.aspect;
+        const uniforms = {
+            uTex: { value: tex },
+            uCell: { value: [(w.cell % 3) / 3, w.cell < 3 ? 0.5 : 0, 1 / 3, 0.5] },
+            uSize: { value: new T.Vector2(1, h) },
+            uAlpha: { value: 1 },
+            uDim: { value: 1 },
+            uFx: { value: 1 },
+            uRadius: { value: w.home >= 0 ? 0.052 : 0.036 },
+        };
+        const mesh = new T.Mesh(new T.PlaneGeometry(1.5, h + 0.5), new T.ShaderMaterial({
+            vertexShader: 'varying vec2 vP;void main(){vP=position.xy;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}',
+            fragmentShader: WINDOW_FRAG,
+            uniforms,
+            transparent: true,
+            depthWrite: false,
+            stencilWrite: true,
+            stencilRef: 1,
+            stencilFunc: T.EqualStencilFunc,
+        }));
+        mesh.renderOrder = 3;
+        mesh.visible = false;
+        return { ...w, mesh, uniforms };
+    });
+}
+
+export function buildDust() {
+    const N = 340;
+    const pts = new Float32Array(N * 3);
+    const seg = new Float32Array(N * 6);
+    const end = new Float32Array(N * 2);
+    const seed = new Float32Array(N);
+    const seed2 = new Float32Array(N * 2);
+    for (let i = 0; i < N; i++) {
+        const a = Math.random() * Math.PI * 2;
+        const r = 0.35 + Math.random() ** 0.7 * 5.5;
+        const xyz = [Math.cos(a) * r, Math.sin(a) * r * 0.75, 1 - Math.random() * 19];
+        pts.set(xyz, i * 3);
+        seg.set(xyz, i * 6);
+        seg.set(xyz, i * 6 + 3);
+        end[i * 2 + 1] = 1;
+        seed[i] = seed2[i * 2] = seed2[i * 2 + 1] = Math.random();
+    }
+    const u = { uTime: { value: 0 }, uAlpha: { value: 1 }, uTrail: { value: 0 }, uPx: { value: 1 } };
+    const common = { uniforms: u, transparent: true, depthWrite: false, blending: T.AdditiveBlending, stencilWrite: true, stencilRef: 1, stencilFunc: T.EqualStencilFunc };
+
+    const pg = new T.BufferGeometry();
+    pg.setAttribute('position', new T.BufferAttribute(pts, 3));
+    pg.setAttribute('aSeed', new T.BufferAttribute(seed, 1));
+    const points = new T.Points(pg, new T.ShaderMaterial({
+        ...common,
+        vertexShader: `attribute float aSeed;uniform float uTime,uPx;varying float vA;
+          void main(){vec3 q=position;q.x+=sin(uTime*.16+aSeed*40.)*.12;q.y+=sin(uTime*.13+aSeed*70.)*.14;
+          vec4 m=modelViewMatrix*vec4(q,1.);gl_Position=projectionMatrix*m;
+          float z=-m.z;gl_PointSize=min(uPx*(9.+16.*aSeed)/max(z,.6),uPx*9.);
+          vA=(.35+.65*sin(uTime*(.5+aSeed)+aSeed*50.)*.5+.32)*smoothstep(.3,1.6,z)*smoothstep(20.,10.,z);}`,
+        fragmentShader: `uniform float uAlpha;varying float vA;
+          void main(){float r=length(gl_PointCoord-.5);gl_FragColor=vec4(.74,.78,1.,smoothstep(.5,.05,r)*vA*uAlpha*.7);}`,
+    }));
+    const lg = new T.BufferGeometry();
+    lg.setAttribute('position', new T.BufferAttribute(seg, 3));
+    lg.setAttribute('aEnd', new T.BufferAttribute(end, 1));
+    lg.setAttribute('aSeed', new T.B
```

#### Recent Merged Pull Requests:
- **PR #1789** (closed): chore: sync macOS app localizations with Crowdin (@ejbills)
- **PR #1788** (2026-12-30): fix: retry the Dock hover subscription after it fails (@PrinceJunkie)
- **PR #1784** (closed): feat: add option to minimize active window on preview click (@AdamSuperTramp)
- **PR #1776** (2026-12-22): chore: sync macOS app localizations with Crowdin (@ejbills)
- **PR #1774** (2026-12-19): chore: sync macOS app localizations with Crowdin (@ejbills)
- **PR #1743** (2026-12-19): fix: validate cursor over dock item before showing folder preview (@mirackabak)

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

## X. retry the Dock hover subscription after it fails

**RULE**:
When implementing operations in `DockDoor/Utilities/DockObserver.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ejbills/DockDoor. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e5cedae9`: retry the Dock hover subscription after it fails. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `DockDoor/Utilities/DockObserver.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
            // Set last: the health check retries setup while this is nil.
            currentDockPID = dockAppPID
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        } else if axObserver != nil {
            // We have an observer but no subscribed element reference - reset to fix state
            resetAfterDockRebuild()
        currentDockPID = dockAppPID

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e5cedae9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
