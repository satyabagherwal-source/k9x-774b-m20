# Domain I — Content & Information Intelligence: Content & Information Intelligence: mrkai77-loop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mrkai77-loop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T19:58:39.551Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mrkai77-loop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mrkai77-loop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T19:58:39.551Z`  
> **Learning ID**: `LEARN-EVO-mrkai77-loop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), C (Market & Business Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mrkai77-loop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mrkai77-loop-learnings.md`  
> **Source**: github ([https://github.com/mrkai77/Loop](https://github.com/mrkai77/Loop))  
> **Source Version**: `7f514407`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T19:58:21.120Z  
> **Learning ID**: `learn-github-mrkai77-loop`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): mrkai77/Loop

> **Canonical Artifact**: `07_PROJECT_LEARNING/mrkai77-loop-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/mrkai77/Loop](https://github.com/mrkai77/Loop))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-17T19:58:21.114Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `mrkai77/Loop`
- **Description**: Window management made elegant.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 12139 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Loop/Accent Color/AccentColorController.swift`
```
//
//  AccentColorController.swift
//  Loop
//
//  Created by Kai Azim on 2025-09-06.
//

import Defaults
import Scribe
import SwiftUI

/// In charge of processing and storing an up-to-date version of the user's accent color(s), according to their settings.
/// Automatically refreshes when the user updates the following preferences: `accentColorMode`, `customAccentColor`, `useGradient` and `gradientColor`.
@Loggable
@MainActor
final class AccentColorController: ObservableObject {
    static let shared = AccentColorController()

    @Published var color1: Color = Defaults[.lastUsedAccentColor1]
    @Published var color2: Color = Defaults[.lastUsedAccentColor2]

    private let wallpaperProcessor = WallpaperProcessor()
    private var observationTask: Task<(), Never>?

    private init() {
        self.observationTask = Task { [weak self] in
            let updates = Defaults.updates(
                .accentColorMode,
                .customAccentColor,
                .useGradient,
                .gradientColor
            )

            for await _ in updates {
                guard
                    !Task.isCancelled,
                    let self
                else {
                    break
                }
                await refresh()
            }
        }
    }

    deinit {
        observationTask?.cancel()
    }

    func refresh(ignoreThrottle: Bool = false) async {
        switch Defaults[.accentColorMode] {
        case .system:
            log.info("Refreshing accent color based on system accent setting")
            color1 = Color.accentColor
            color2 = Defaults[.useGradient] ? Color(nsColor: NSColor.controlAccentColor.blended(withFraction: 0.5, of: .black)!) : Color.accentColor
        case .wallpaper:
            log.info("Refreshing accent color based on wallpaper analysis")
            let colors = await wallpaperProcessor.fetchLatest(ignoreThrottle: ignoreThrottle)
            color1 = colors.primary
            color2 = Defaults[.useGradient] ? colors.secondary : colors.primary
        case .custom:
            log.info("Refreshing accent color based on custom selection")
            color1 = Defaults[.customAccentColor]
            color2 = Defaults[.useGradient] ? Defaults[.gradientColor] : Defaults[.customAccentColor]
        }

        Defaults[.lastUsedAccentColor1] = color1
        Defaults[.lastUsedAccentColor2] = color2
    }
}

extension Color {
    static var systemGray: Color {
        Color(nsColor: NSColor.systemGray.blended(withFraction: 0.2, of: .black)!)
    }
}

```

### Core Architecture Module: `Loop/Accent Color/AccentColorOption.swift`
```
//
//  AccentColorOption.swift
//  Loop
//
//  Created by Kai Azim on 2025-09-07.
//

import Defaults
import SwiftUI

enum AccentColorOption: Int, Codable, Defaults.Serializable, CaseIterable {
    case system
    case wallpaper
    case custom

    var image: Image {
        switch self {
        case .system: Image(systemName: "apple.logo")
        case .wallpaper: Image(systemName: "photo")
        case .custom: Image(systemName: "eyedropper.halffull")
        }
    }

    var text: String {
        switch self {
        case .system: String(localized: "System", comment: "Accent color option")
        case .wallpaper: String(localized: "Wallpaper", comment: "Accent color option")
        case .custom: String(localized: "Custom", comment: "Accent color option")
        }
    }
}

```

### Core Architecture Module: `Loop/Accent Color/WallpaperImageFetcher.swift`
```
//
//  WallpaperImageFetcher.swift
//  Loop
//
//  Created by Kai Azim on 2025-07-26.
//

import SwiftUI

final class WallpaperImageFetcher {
    /// Bundle identifier for the wallpaper window process
    /// On macOS 27 and later, the wallpaper window is not owned by the dock but rather the window manager.
    private static let wallpaperOwnerBundleIDs: Set<String> = [
        "com.apple.dock",
        "com.apple.WindowManager"
    ]

    /// Takes a screenshot of the main display.
    /// - Returns: An NSImage of the screenshot or nil if the operation fails.
    ///
    /// This method attempts to capture the desktop wallpaper using three approaches:
    /// 1. First, it tries to find and capture the system wallpaper window directly that matches our screen dimensions
    /// 2. If that fails, it tries to capture any system wallpaper window  (even if not on our exact screen)
    /// 3. As a last resort, it falls back to capturing the entire screen
    ///
    /// The direct wallpaper capture is preferred as it gets only the wallpaper without desktop icons,
    /// but requires accessibility permissions (this is accepted required for Loop, so it's fine).
    /// The fallback ensures we still get colors even if permissions aren't granted.
    @concurrent
    func takeScreenshot() async throws -> NSImage? {
        let screen = NSScreen.screenWithMouse ?? NSScreen.main ?? NSScreen.screens[0]
        let screenFrame = screen.displayBounds

        // First try to get the wallpaper window from the system that matches our screen dimensions
        if let wallpaperImage = try? await captureSystemWallpaper(screenFrame: screenFrame, matchFrame: true) {
            return wallpaperImage
        }

        // Second fallback: try to get any wallpaper window, regardless of screen dimensions
        if let anyWallpaperImage = try? await captureSystemWallpaper(screenFrame: screenFrame, matchFrame: false) {
            return anyWallpaperImage
        }

        // Final fallback: capture the full screen if we couldn't get any wallpaper window
        if let fallbackImage = try? await captureFullScreen() {
            return fallbackImage
        }

        throw WallpaperProcessorError.screenshotFailed
    }

    /// Attempts to capture the wallpaper window from the Dock or WindowManager.
    /// - Parameters:
    ///   - screenFrame: The frame of the screen to capture.
    ///   - matchFrame: Whether to match the exact screen frame dimensions or get any wallpaper window.
    /// - Returns: An NSImage of the wallpaper or nil if the operation fails.
    ///
    /// This approach uses window capturing APIs to specifically target the systems wallpaper window.
    /// It requires appropriate permissions, but provides the cleanest capture of just the wallpaper.
    /// The method identifies the wallpaper window by filtering window properties from the Dock/WindowManager process.
    private func captureSystemWallpaper(screenFrame: CGRect, matchFrame: Bool) async throws -> NSImage? {
        // Get all windows and filter for the wallpaper windows
        let windows = CGWindowListCopyWindowInfo(.optionAll, kCGNullWindowID) as! [[CFString: Any]]
        var wallpaperWindows = windows
            .filter { window in
                guard let pid = window[kCGWindowOwnerPID] as? pid_t,
                      let bundleIdentifier = NSRunningApplication(processIdentifier: pid)?.bundleIdentifier
                else {
                    return false
                }
                return Self.wallpaperOwnerBundleIDs.contains(bundleIdentifier)
            }
            .filter { ($0[kCGWindowName] as? String ?? "").contains("Wallpaper") }
            .filter { $0[kCGWindowIsOnscreen] as? Int == 1 }
            .filter { ($0[kCGWindowLayer] as? Int ?? 0) <= CGWindowLevelForKey(.desktopWindow) }

        // Apply additional frame filtering only if matchFrame is true
        if matchFrame {
            wallpaperWindows = wallpaperWindows.filter { window in
                if let bounds = window[kCGWindowBounds] as? [String: CGFloat],
                   bounds["X"] == screenFrame.origin.x,
                   bounds["Y"] == screenFrame.origin.y,
                   bounds["Width"] == screenFrame.width,
                   bounds["Height"] == screenFrame.height {
                    true
                } else {
                    false
                }
            }
        }

        let windowIDs = wallpaperWindows.map { $0[kCGWindowNumber] as! CGWindowID }

        guard !windowIDs.isEmpty else {
            throw WallpaperProcessorError.noWallpaperWindowsFound
        }

        // Use the SkyLight API to capture high-quality images of the windows
        // This approach provides better results than the public APIs for this specific use case
        guard let image = SkyLightToolBelt.captureWindowList(windowIDs: windowIDs).first else {
            throw WallpaperProcessorError.wallpaperWindowCaptureFailed
        }

        return NSImage(cgImage: image, size: NSSize.zero)
    }

    /// Fallback method to capture the entire screen.
    /// This may include desktop icons and menubar, but it's better than nothing.
    /// - Returns: An NSImage of the screen or nil if the operation fails.
    ///
    /// This method uses the public CGWindowListCreateImage API to capture what's visible on screen.
    /// While this will include desktop icons and potentially other UI elements, it's a reliable
    /// fallback when we can't access the wallpaper window directly, and still provides
    /// useful color information in most cases.
    private func captureFullScreen() async throws -> NSImage? {
        let screen = NSScreen.screenWithMouse ?? NSScreen.main ?? NSScreen.screens[0]
        let rect = screen.frame

        guard let cgImage = CGWindowListCreateImage(
            rect,
            .optionOnScreenBelowWindow,
            kCGNullWindowID,
            [.shouldBeOpaque, .bestResolution]
        ) else {
            throw WallpaperProcessorError.screenshotFailed
        }

        return NSImage(cgImage: cgImage, size: NSSize.zero)
    }
}

```

### Core Architecture Module: `Loop/Accent Color/WallpaperProcessor.swift`
```
//
//  WallpaperProcessor.swift
//  Loop
//
//  Created by Kami on 27/06/2024.
//

import AppKit
import Defaults
import Scribe
import SwiftUI

// MARK: - Wallpaper processor errors

/// Represents errors that can occur during wallpaper processing.
enum WallpaperProcessorError: LocalizedError {
    case screenshotFailed
    case dominantColorsCalculationFailed
    case noWallpaperWindowsFound
    case wallpaperWindowCaptureFailed
    case imageResizeFailed
    case bitmapCreationFailed

    var errorDescription: String? {
        switch self {
        case .screenshotFailed:
            "Screenshot failed."
        case .dominantColorsCalculationFailed:
            "Failed to calculate dominant colors."
        case .noWallpaperWindowsFound:
            "No wallpaper windows found"
        case .wallpaperWindowCaptureFailed:
            "Failed to capture wallpaper window"
        case .imageResizeFailed:
            "Could not resize image."
        case .bitmapCreationFailed:
            "Failed to create bitmap image"
        }
    }
}

// MARK: - Wallpaper public function

/// Processes desktop wallpapers to extract colors for theming Loop.
/// This class provides methods to capture the current desktop wallpaper and extract
/// vibrant, visually appealing colors that can be used as accent colors in the UI.
@Loggable
final class WallpaperProcessor {
    private var lastProcessedDate: Date = .distantPast
    private var lastResult: (primary: Color, secondary: Color) = (.black, .black)

    /// Fetches the latest wallpaper colors, respecting a throttle period.
    /// This helps prevent excessive processing if called frequently, when the wallpaper is most likely unchanged.
    /// - Parameter ignoreThrottle: If true, the method will ignore the throttle and fetch colors immediately. This is useful when called from settings or manual triggers.
    func fetchLatest(ignoreThrottle: Bool = false) async -> (primary: Color, secondary: Color) {
        // Only proceed if the caller has chosen to ignore the throttle, or over 5 seconds have passed since the last refresh
        guard ignoreThrottle || lastProcessedDate.distance(to: .now) > 5.0 else {
            return lastResult
        }
        lastProcessedDate = .now

        // If we succeed in obtaining new colors, then return them
        if let newColors = await fetchLatestWallpaperColors() {
            lastResult = newColors
            return newColors
        }

        // If we didn't succeed, simply return the last set of valid colors
        return lastResult
    }

    /// Fetches the latest wallpaper colors and updates the app's theme settings.
    ///
    /// This method:
    /// 1. Captures the current wallpaper image
    /// 2. Processes it to extract dominant colors
    /// 3. Updates the app's accent color settings with the extracted colors
    ///
    /// The first (most vibrant) color is used as the primary accent color, while
    /// the second color is used as a gradient/secondary color. This provides
    /// a cohesive theme that matches the user's desktop environment.
    ///
    /// Note that you shouldn't call this method directly, but rather, call ``AccentColorController.refresh``.
    @concurrent
    private func fetchLatestWallpaperColors() async -> (primary: Color, secondary: Color)? {
        do {
            // Attempt to process the current wallpaper to get the dominant colors.
            let dominantColors = try await processCurrentWallpaper()

            // Sort the first two colors by their brightness
            // Using brightness sorting ensures that the brighter color is used as the primary accent,
            // which typically works better for UI elements that need good contrast
            let colors = dominantColors.prefix(2).sorted(by: { $0.brightness > $1.brightness })

            // Use the first dominant color or clear if none.
            let primaryColor = Color(colors.first ?? .clear)

            // Use the second dominant color if possible, otherwise return the primary color.
            let secondaryColor = colors.count > 1 ? Color(colors[1]) : primaryColor

            log.success("Successfully calculated dominant colors from wallpaper")

            return (primaryColor, secondaryColor)
        } catch {
            // If an error occurs, print the error description.
            log.error("Failed to fetch wallpaper colors: \(error.localizedDescription)")
            return nil
        }
    }

    /// Processes the current wallpaper and returns the dominant colors.
    /// - Throws: A WallpaperProcessorError if the screenshot fails or dominant colors cannot be calculated.
    /// - Returns: An array of NSColor representing the dominant colors.
    ///
    /// This method coordinates the wallpaper capture and color analysis process.
    /// It first attempts to capture a screenshot of the desktop wallpaper, then
    /// passes that image to the color analysis algorithm to extract vibrant,
    /// visually distinct colors suitable for UI accents.
    private func processCurrentWallpaper() async throws -> [NSColor] {
        let wallpaperImageFetcher = WallpaperImageFetcher()

        // Take a screenshot of the main display.
        guard let screenshot = try await wallpaperImageFetcher.takeScreenshot() else {
            // If taking a screenshot fails, throw an error.
            throw WallpaperProcessorError.screenshotFailed
        }

        // Calculate the dominant colors from the screenshot.
        let dominantColors = await screenshot.calculateDominantColors()

        // Ensure that dominant colors are calculated and the array is not empty.
        guard let colors = dominantColors, !colors.isEmpty else {
            // If no colors are found, throw an error.
            throw WallpaperProcessorError.dominantColorsCalculationFailed
        }

        return colors
    }
}

// MARK: - NSImage extensions

///
/// This implementation provides an advanced color extraction algorithm that:
/// - Efficiently processes desktop wallpaper images to extract vibrant colors
/// - Prioritizes visually appealing accent colors over technically dominant ones
/// - Uses a multi-step fallback approach to ensure it works across different permission scenarios
/// - Incorporates intelligent filtering to avoid colors that would make poor UI accents
///
/// The algorithm is optimized for performance while maintaining high-quality color results.
/// The real beans here (I don't like beans)
extension NSImage {
    /// Calculates the dominant colors of the image asynchronously.
    /// - Returns: An array of NSColor representing the dominant colors, or nil if an error occurs.
    /// Optimized to return only the top 2 most vibrant and visually distinct colors.
    ///
    /// This method prioritizes colors with high saturation and medium brightness to find
    /// visually appealing accent colors suitable for UI themes. The algorithm:
    /// 1. Resizes the image to improve performance
    /// 2. Samples pixels (skipping every other pixel to improve speed)
    /// 3. Uses a quantization technique to group similar colors
    /// 4. Scores colors based on both frequency and visual quality (saturation and balanced brightness)
    /// 5. Ensures the returned colors are visually distinct from each other
    ///
    /// The scoring system is designed to favor vibrant colors over dull ones, even if the
    /// dull colors appear more frequently in the image. This approach works well for extracting
    /// accent colors from wallpapers, which often have subtle variation in dominant colors.
    func calculateDominantColors() async -> [NSColor]? {
        // Resize the image to a smaller size to improve performance
        let aspectRatio = size.width / size.height
        let resizedImage = resized(to: NSSize(width: 100 * aspectRatio, height: 100))

        guard
            let resizedCGImage = resizedImage?.cgImage(forProposedRect: nil, context: nil, hints: nil),
            let dataProvider = resizedCGImage.dataProvider,
            let data = CFDataGetBytePtr(dataProvider.data)
        else {
            Log.error("Error: \(WallpaperProcessorError.imageResizeFailed)", category: WallpaperProcessor.logCategory)
            return nil
        }

        let bytesPerPixel = resizedCGImage.bitsPerPixel / 8
        let bytesPerRow = resizedCGImage.bytesPerRow
        let width = resizedCGImage.width
        let height = resizedCGImage.height

        // Use a lower quantization level to better group similar colors
        // The value of 32 provides enough color differentiation while still grouping similar shades
        let quantizationLevel = 32.0

        // Use a dictionary to count color occurrences
        // We use integer keys for better performance compared to using NSColor as keys
        var colorCounts = [Int: Int]() // [ColorKey: Count]
        var colorMap = [Int: NSColor]() // [ColorKey: ActualColor]

        // Sample every 2nd pixel for better performance
        // This significantly speeds up processing with minimal impact on accuracy
        for y in stride(from: 0, to: height, by: 2) {
            for x in stride(from: 0, to: width, by: 2) {
                let pixelData = Int(y * bytesPerRow + x * bytesPerPixel)

                let red = CGFloat(data[pixelData]) / 255.0
                let green = CGFloat(data[pixelData + 1]) / 255.0
                let blue = CGFloat(data[pixelData + 2]) / 255.0
                let alpha = (bytesPerPixel == 4) ? CGFloat(data[pixelData + 3]) / 255.0 : 1.0

                // Skip fully transparent pixels
                if alpha < 0.1 { continue }

                // Simple quantization - this maps similar colors to the same key
                // Converting to integers reduces memory usage and improves comparison speed
                let quantizedRed = Int(round(red * quantizationLevel))
                let quantizedGreen = Int(round(green * quantizationLevel))
               
```

### Core Architecture Module: `Loop/App/AppDelegate+UNNotifications.swift`
```
//
//  AppDelegate+UNNotifications.swift
//  Loop
//
//  Created by Kai Azim on 2024-06-03.
//

import Scribe
import SwiftUI
import UserNotifications

extension AppDelegate: UNUserNotificationCenterDelegate {
    func userNotificationCenter(
        _: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse,
        withCompletionHandler completionHandler: @escaping () -> ()
    ) {
        if response.actionIdentifier == "setIconAction",
           let icon = response.notification.request.content.userInfo["icon"] as? String {
            IconManager.setAppIcon(to: icon)
        }

        completionHandler()
    }

    /// Implementation is necessary to show notifications even when the app has focus!
    func userNotificationCenter(
        _: UNUserNotificationCenter,
        willPresent _: UNNotification,
        withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> ()
    ) {
        completionHandler([.banner])
    }

    static func requestNotificationAuthorization() {
        UNUserNotificationCenter.current().requestAuthorization(
            options: [.alert]
        ) { accepted, error in
            if !accepted {
                log.warn("Notification access denied.")
            }

            if let error {
                log.error("Failed to request notification authorization: \(error.localizedDescription)")
            }
        }
    }

    private static func registerNotificationCategories() {
        let setIconAction = UNNotificationAction(
            identifier: "setIconAction",
            title: String(localized: "Use This Icon", comment: "Notification action button that sets the newly unlocked icon as Loop's icon"),
            options: .destructive
        )
        let notificationCategory = UNNotificationCategory(
            identifier: "icon_unlocked",
            actions: [setIconAction],
            intentIdentifiers: []
        )
        UNUserNotificationCenter.current().setNotificationCategories([notificationCategory])
    }

    static func areNotificationsEnabled() -> Bool {
        let group = DispatchGroup()
        group.enter()

        var notificationsEnabled = false

        UNUserNotificationCenter.current().getNotificationSettings { notificationSettings in
            notificationsEnabled = notificationSettings.authorizationStatus != UNAuthorizationStatus.denied
            group.leave()
        }

        group.wait()
        return notificationsEnabled
    }

    static func sendNotification(_ content: UNMutableNotificationContent) {
        let uuidString = UUID().uuidString
        let request = UNNotificationRequest(
            identifier: uuidString,
            content: content,
            trigger: nil
        )

        requestNotificationAuthorization()
        registerNotificationCategories()

        UNUserNotificationCenter.current().add(request)
    }

    static func sendNotification(_ title: String, _ body: String) {
        let content = UNMutableNotificationContent()

        content.title = title
        content.body = body
        content.categoryIdentifier = UUID().uuidString

        AppDelegate.sendNotification(content)
    }
}

```

### Core Architecture Module: `Loop/App/AppDelegate.swift`
```
//
//  AppDelegate.swift
//  Loop
//
//  Created by Kai Azim on 2023-10-05.
//

import Darwin
import Defaults
import Scribe
import SwiftUI
import UserNotifications

@Loggable
final class AppDelegate: NSObject, NSApplicationDelegate {
    private static let terminateNotificationName = Notification.Name("com.MrKai77.Loop.terminate")
    private var terminateObserver: Any?

    /// Launched from Finder, the Dock or `open`, rather than at login or to open a `loop://` URL, which has no open-application event
    private var launchedByUser: Bool {
        guard let event = NSAppleEventManager.shared().currentAppleEvent, event.eventID == kAEOpenApplication else {
            return false
        }

        return event.paramDescriptor(forKeyword: keyAEPropData)?.enumCodeValue != keyAELaunchedAsLogInItem
    }

    func applicationDidFinishLaunching(_: Notification) {
        configureLogging()
        DefaultsiCloudSyncRegistrar.register()

        // Register before broadcasting so other instances can receive the signal
        registerTerminateObserver()

        let dataPatcherTask = Task { @MainActor in
            await Defaults.iCloud.waitForSyncCompletion()
            DataPatcher.run()
        }

        // Show settings window only if launched by the user AND startHidden is disabled
        if launchedByUser, !Defaults[.startHidden] {
            SettingsWindowManager.shared.show()
        } else {
            // Closing also hides the dock icon if needed.
            SettingsWindowManager.shared.close()
        }

        IconManager.refreshCurrentAppIcon()
        LaunchAtLoginManager.shared.start()

        UNUserNotificationCenter.current().delegate = self
        AppDelegate.requestNotificationAuthorization()

        // Register for URL handling
        NSAppleEventManager.shared().setEventHandler(
            self,
            andSelector: #selector(handleGetURLEvent(_:withReplyEvent:)),
            forEventClass: AEEventClass(kInternetEventClass),
            andEventID: AEEventID(kAEGetURL)
        )

        // Wait for other instances to fully exit before installing event taps to prevent conflicts
        Task { @MainActor in
            await dataPatcherTask.value

            let stalePIDs = broadcastTerminateToOtherInstances()
            await waitForInstancesToExit(pids: stalePIDs, timeout: .seconds(3))
            LoopManager.shared.start()
            // After older instances exit, as they remove their socket file while quitting
            LoopSocketManager.shared.start()
            WindowDragManager.shared.addObservers()
            StashManager.shared.start()
            AccessibilityManager.requestAccess()

            // Wait for the app to settle before showing the update window
            try? await Task.sleep(for: .seconds(5))
            await Updater.shared.fetchLatestInfo()
            await Updater.shared.showUpdateWindowIfEligible()
        }
    }

    /// Subscribes to the terminate notification so this instance shuts down when a newer Loop instance launches.
    private func registerTerminateObserver() {
        terminateObserver = DistributedNotificationCenter.default().addObserver(
            forName: Self.terminateNotificationName,
            object: nil,
            queue: .main
        ) { [weak self] notification in
            guard let self else { return }

            // Ignore our own broadcast (for obvious reasons)
            if let senderPID = notification.userInfo?["pid"] as? Int,
               senderPID == Int(ProcessInfo.processInfo.processIdentifier) {
                return
            }

            log.info("Received terminate broadcast from newer Loop instance, shutting down")
            NSApp.terminate(nil)
        }
    }

    /// Sends the terminate notification to any other running Loop instances, and returns their PIDs.
    @discardableResult
    private func broadcastTerminateToOtherInstances() -> [pid_t] {
        let currentPID = ProcessInfo.processInfo.processIdentifier
        let bundleId = Bundle.main.bundleIdentifier ?? "com.MrKai77.Loop"

        let otherInstances = NSWorkspace.shared.runningApplications.filter {
            $0.bundleIdentifier == bundleId && $0.processIdentifier != currentPID
        }

        guard !otherInstances.isEmpty else {
            log.info("No other Loop instances found")
            return []
        }

        log.info("Found \(otherInstances.count) other Loop instance(s), broadcasting terminate notification")

        DistributedNotificationCenter.default().post(
            name: Self.terminateNotificationName,
            object: nil,
            userInfo: ["pid": Int(currentPID)]
        )

        return otherInstances.map(\.processIdentifier)
    }

    /// Waits until all provided PIDs have exited, or until the timeout is reached.
    private func waitForInstancesToExit(pids: [pid_t], timeout: Duration) async {
        guard !pids.isEmpty else { return }

        let deadline = ContinuousClock.now + timeout

        while ContinuousClock.now < deadline {
            let allGone = pids.allSatisfy { NSRunningApplication(processIdentifier: $0) == nil }
            if allGone {
                log.info("All prior Loop instances have exited")
                return
            }
            try? await Task.sleep(for: .milliseconds(100))
        }

        let surviving = pids.filter { NSRunningApplication(processIdentifier: $0) != nil }
        if !surviving.isEmpty {
            log.warn("Timed out waiting for prior Loop instances to exit, force killing \(surviving.count) instance(s)")
            for pid in surviving {
                kill(pid, SIGKILL)
            }
        }
    }

    /// Applies baseline logging configuration for Scribe.
    private func configureLogging() {
        LogManager.shared.configuration.includeFileAndLineNumber = false
    }

    @objc func handleGetURLEvent(_ event: NSAppleEventDescriptor, withReplyEvent _: NSAppleEventDescriptor) {
        guard let urlString = event.paramDescriptor(forKeyword: keyDirectObject)?.stringValue,
              let url = URL(string: urlString) else {
            log.info("Failed to get URL from event")
            return
        }

        processIncomingURL(url)
    }

    func applicationShouldTerminateAfterLastWindowClosed(_: NSApplication) -> Bool {
        SettingsWindowManager.shared.close()
        return false
    }

    func applicationShouldHandleReopen(_: NSApplication, hasVisibleWindows _: Bool) -> Bool {
        SettingsWindowManager.shared.show()
        return true
    }

    func applicationShouldTerminate(_: NSApplication) -> NSApplication.TerminateReply {
        // LoopManager and WindowDragManager are explicitly shut down so that their
        // event monitors are stopped immediately (in case they are active)
        LoopManager.shared.shutdown()
        WindowDragManager.shared.shutdown()
        StashManager.shared.shutdown()
        LoopSocketManager.shared.shutdown()
        return .terminateNow
    }

    func application(_: NSApplication, open urls: [URL]) {
        for url in urls {
            processIncomingURL(url)
        }
    }

    private func processIncomingURL(_ url: URL) {
        log.info("Received URL: \(url)")

        Task { @MainActor in
            // macOS gives Loop a Dock icon before handing it a URL, as Loop isn't an `LSUIElement` app
            SettingsWindowManager.shared.hideDockIconIfUnused()

            switch AutomationRequest.parse(url) {
            case let .success(request):
                let response = await AutomationQueue.shared.run(request)
                URLSchemePresenter.present(response, for: request)
            case let .failure(error):
                URLSchemePresenter.present(LoopAutomationResponse(error: error), for: nil)
            }
        }
    }
}

```

### Core Architecture Module: `Loop/App/DataPatcher.swift`
```
//
//  DataPatcher.swift
//  Loop
//
//  Created by Kai Azim on 2025-09-07.
//

import AppKit
import Defaults
import Scribe

@Loggable(style: .static)
enum DataPatcher {
    static func run() {
        let initialPatches: Patches = Defaults[.patchesApplied]

        runPatchIfNeeded(patch: .changeToAccentColorMode, initialPatches: initialPatches) {
            // Migrate to accent color mode
            // We need to migrate `useSystemAccentColor` and `processWallpaper` over to `accentColorMode`
            let useSystemAccentColor: Bool = Defaults[.useSystemAccentColor]
            let processWallpaper: Bool = Defaults[.processWallpaper]

            if useSystemAccentColor {
                Defaults[.accentColorMode] = .system
            } else if processWallpaper {
                Defaults[.accentColorMode] = .wallpaper
            } else {
                Defaults[.accentColorMode] = .custom
            }

            Defaults.reset(.useSystemAccentColor)
            Defaults.reset(.processWallpaper)
        }

        runPatchIfNeeded(patch: .removeRevealedStashedWindows, initialPatches: initialPatches) {
            Defaults.reset(.stashManagerRevealedWindows)
        }

        runPatchIfNeeded(patch: .changeTohideOnNoSelection, initialPatches: initialPatches) {
            Defaults[.hideOnNoSelection] = Defaults[.hideUntilDirectionIsChosen]
            Defaults.reset(.hideUntilDirectionIsChosen)
        }

        runPatchIfNeeded(patch: .splitRadialMenuPresentationPolicies, initialPatches: initialPatches) {
            let hideOnNoSelection = Defaults[.hideOnNoSelection] || Defaults[.hideUntilDirectionIsChosen]
            Defaults[.hideOnNoSelectionForKeybinds] = hideOnNoSelection
            Defaults[.hideOnNoSelectionForGestures] = hideOnNoSelection
            Defaults.reset(.hideOnNoSelection)
            Defaults.reset(.hideUntilDirectionIsChosen)
        }

        runPatchIfNeeded(patch: .keepCustomizedPreviewBackground, initialPatches: initialPatches) {
            // Users who changed the blur or accent opacity keep the custom background
            let blurKey = Defaults.Keys.previewBackgroundEnableBlur
            let accentKey = Defaults.Keys.previewBackgroundAccentOpacity
            let customizedBlur = UserDefaults.standard.object(forKey: blurKey.name) != nil
                && Defaults[blurKey] != blurKey.defaultValue
            let customizedAccent = UserDefaults.standard.object(forKey: accentKey.name) != nil
                && Defaults[accentKey] != accentKey.defaultValue

            if customizedBlur || customizedAccent {
                Defaults[.previewBackgroundStyle] = .custom
            }
        }
    }

    private static func runPatchIfNeeded(patch: Patches, initialPatches: Patches, with callback: () -> ()) {
        if !initialPatches.contains(patch) {
            callback()

            Defaults[.patchesApplied].formUnion(patch)
            log.info("Ran patch \(patch)")
        }
    }

    struct Patches: OptionSet, Defaults.Serializable {
        let rawValue: Int

        /// Changed accent color configuration from multiple bools to an enum
        static let changeToAccentColorMode = Self(rawValue: 1 << 0)

        /// Revealed statshed windows are no longer persisted across Loop lifecycles
        static let removeRevealedStashedWindows = Self(rawValue: 1 << 1)

        /// Key was renamed from `hideUntilDirectionIsChosen` to `hideOnNoSelection` with slightly different behavior
        static let changeTohideOnNoSelection = Self(rawValue: 1 << 2)

        /// Split the global no-selection setting into trigger-specific presentation policies.
        static let splitRadialMenuPresentationPolicies = Self(rawValue: 1 << 3)

        /// The preview background now defaults to the system style, so users who customized it keep the custom style.
        static let keepCustomizedPreviewBackground = Self(rawValue: 1 << 4)
    }
}

// MARK: - Migrated keys (private)

// swiftformat:disable docComments
private extension Defaults.Keys {
    // StashManager
    static let stashManagerRevealedWindows = Key<Set<CGWindowID>>("stashManagerRevealed", default: Set<CGWindowID>())

    // AccentColorController
    static let useSystemAccentColor = Key<Bool>("useSystemAccentColor", default: true)
    static let processWallpaper = Key<Bool>("processWallpaper", default: false)

    // IndicatorService
    static let hideOnNoSelection = Key<Bool>("hideOnNoSelection", default: false)
    static let hideUntilDirectionIsChosen = Key<Bool>("hideUntilDirectionIsChosen", default: false)
}

```

### Core Architecture Module: `Loop/App/LaunchAtLoginManager.swift`
```
//
//  LaunchAtLoginManager.swift
//  Loop
//
//  Created by Kai Azim on 2026-01-21.
//

import Defaults
import Scribe
import ServiceManagement

@Loggable
@MainActor
final class LaunchAtLoginManager {
    static let shared = LaunchAtLoginManager()

    private var observationTask: Task<(), Never>?

    private init() {
        self.observationTask = Task { [weak self] in
            for await launchAtLogin in Defaults.updates(.launchAtLogin, initial: false) {
                guard !Task.isCancelled, let self else { break }
                await setLaunchAtLogin(launchAtLogin)
            }
        }
    }

    deinit {
        observationTask?.cancel()
    }

    func start() {
        Task {
            await setLaunchAtLogin(Defaults[.launchAtLogin])
        }
    }

    private func setLaunchAtLogin(_ enabled: Bool) async {
        let currentlyEnabled = SMAppService.mainApp.status == .enabled
        guard enabled != currentlyEnabled else {
            return
        }

        do {
            if enabled {
                try SMAppService.mainApp.register()
                log.info("Registered login item")
            } else {
                try await SMAppService.mainApp.unregister()
                log.info("Unregistered login item")
            }
        } catch {
            log.error("Failed to \(enabled ? "register" : "unregister") login item: \(error.localizedDescription)")
        }
    }
}

```

### Core Architecture Module: `Loop/App/LoopApp.swift`
```
//
//  LoopApp.swift
//  Loop
//
//  Created by Kai Azim on 2023-01-23.
//

import Defaults
import SwiftUI

@main
struct LoopApp: App {
    @NSApplicationDelegateAdaptor(AppDelegate.self) var appDelegate
    @ObservedObject private var updater = Updater.shared
    @Default(.hideMenuBarIcon) var hideMenuBarIcon

    var body: some Scene {
        MenuBarExtra(Bundle.main.appName, image: "menubarIcon", isInserted: Binding.constant(!hideMenuBarIcon)) {
            Button {
                if let url = URL(string: "https://github.com/sponsors/MrKai77") {
                    NSWorkspace.shared.open(url)
                }
            } label: {
                Label("Donate", systemImage: "heart")
            }

            Divider()

            Text(
                "Version \(VersionDisplay.current.fullDisplay)",
                comment: "Format: Version [version, e.g. 1.3.0] ([build number, e.g. 1500])"
            )
            .font(.system(size: 11, weight: .semibold))

            Button {
                Task {
                    await updater.fetchLatestInfo()
                    await updater.showUpdateWindowIfEligible()
                }
            } label: {
                if updater.updateState == .available {
                    Text(
                        "Update…",
                        comment: "Button to update app in menubar dropdown menu"
                    )
                } else {
                    Text(
                        "Check for Updates…",
                        comment: "Button to check for updates in menubar dropdown menu"
                    )
                }
            }

            Button("Settings…") {
                SettingsWindowManager.shared.show()
            }
            .keyboardShortcut(",", modifiers: .command)

            Divider()

            Button("Quit \(Bundle.main.appName)") {
                NSApp.terminate(nil)
            }
            .keyboardShortcut("q", modifiers: .command)
        }
        .menuBarExtraStyle(.menu)
    }
}

```

### Core Architecture Module: `Loop/Automation/AutomationQueue.swift`
```
//
//  AutomationQueue.swift
//  Loop
//
//  Created by Kami on 06/03/2025.
//

import Foundation
import os
import Scribe

/// Runs automation commands from the URL scheme and `loop-cli` one at a time, in the order they arrive,
/// so two of them can't pick the same next cycle step
@Loggable
@MainActor
final class AutomationQueue {
    typealias Perform = @MainActor (AutomationRequest) async -> LoopAutomationResponse

    static let shared = AutomationQueue { request in
        await AutomationRunner().response(for: request)
    }

    private let perform: Perform
    private var lastCommand: Task<(), Never>?

    init(perform: @escaping Perform) {
        self.perform = perform
    }

    /// Time spent waiting for earlier commands counts, so a caller never waits past `deadline`.
    /// A command whose caller already gave up is skipped instead of running late.
    func run(
        _ request: AutomationRequest,
        deadline: ContinuousClock.Instant = .now + LoopAutomationJSON.commandTimeout
    ) async -> LoopAutomationResponse {
        let previousCommand = lastCommand
        let command = Task { @MainActor in
            await previousCommand?.value

            guard ContinuousClock.now < deadline else {
                self.log.warn("Skipped \(request.title), as it timed out before it started")
                return LoopAutomationResponse.failure(.timeout, message: "Command timed out before it started, so it didn’t run")
            }

            return await self.perform(request)
        }
        lastCommand = Task { _ = await command.value }

        let response = await Self.value(of: command, before: deadline)
        return response ?? .failure(.timeout, message: "Command timed out, so the action may still complete")
    }

    /// `nil` if `task` doesn't finish in time. It isn't cancelled, as cancelling could stop a resize partway through.
    private static func value<T: Sendable>(of task: Task<T, Never>, before deadline: ContinuousClock.Instant) async -> T? {
        await withCheckedContinuation { continuation in
            let race = TimeoutRace(continuation)

            let timer = Task {
                try? await Task.sleep(until: deadline, clock: .continuous)
                race.finish(with: nil)
            }

            Task {
                await race.finish(with: task.value)
                timer.cancel()
            }
        }
    }
}

private final class TimeoutRace<T: Sendable>: Sendable {
    private let continuation: OSAllocatedUnfairLock<CheckedContinuation<T?, Never>?>

    init(_ continuation: CheckedContinuation<T?, Never>) {
        self.continuation = OSAllocatedUnfairLock(initialState: continuation)
    }

    /// Takes the continuation under the lock and resumes it after, so resuming never runs while the lock is held
    func finish(with value: T?) {
        let continuation = continuation.withLock { state in
            defer { state = nil }
            return state
        }

        continuation?.resume(returning: value)
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1211** (2026-11-17): **🐞 Fix window focus within frontmost app + gesture rebuild fixes**
  *Symptoms*: This PR contains two unrelated bug fixes. They're both relatively small, so they're bundled together!  1. Gestures stop responding after editing them  Changing the gesture list rebuilt the recognizers by stopping the gesture monitor first. Stopping the monitor also finishes the contact streams of the recognizers the rebuild keeps, so Loop stopped listening for gestures until it was restarted. This was a timing issue introduced in #1185. With this PR, the monitor keeps running through a rebuild and is only stopped when no recognizers are left, restoring the pre-#1185 behavior for this part.  2. Focusing a window of an app that's already frontmost  Focusing a window whose app is already frontmost didn't always make it key. For example, after clicking a Finder window, Loop couldn't focus Finder's Quick Look panel again. With the macOS window manager integration, this meant the Finder window got tiled instead of Quick Look, since macOS acts on the key window.  `makeFrontProcess` and `makeKeyWindow` alone weren't enough here, so `focus()` now hands activation over first: it deactivates the app's current key window, waits 40ms, and activates the target, before the usual focus steps. This is adapted from yabai's [`window_manager_focus_window_without_raise`](https://github.com/koekeishiya/yabai/blob/b2dc8b4c892d74738a6e865d73048ed2dc3c9ed1/src/window_manager.c#L1293-L1322), which solves this exact problem! It only runs when moving focus between two windows of the frontmost app, so fo

- **Issue #1210** (2026-11-17): **🐞 Quick Look window cannot be moved/resized with Loop after interacting with the underlying window**
  *Symptoms*: ### Bug Description  When invoking Quick Look, Loop is initially able to move and resize the Quick Look preview window normally while hovering over it.   However, as soon as I interact with the underlying Finder window, Loop stops recognizing the Quick Look window under the cursor. Even though the Quick Look panel remains floating on top of other windows, triggering Loop only moves/resizes the underlying window behind it.  ### Affected Scope  Other  ### Steps to Reproduce  1. Open Finder 2. Press `Spacebar` to open the Quick Look preview. 3. Hover the cursor over the Quick Look window and trigger Loop. **Result:** The Quick Look window moves/resizes as expected. 4. Click on the Finder window behind it, while keeping Quick Look open on top. 5. Move the cursor back over the floating Quick Look window and trigger Loop again. **Result:** Loop ignores the Quick Look window and moves/resizes the underlying window instead.  ### Reproducibility  Always  ### Expected vs Actual Behavior  Loop should continue to detect and manage the Quick Look window whenever the cursor is hovering over it (or when it's the topmost window under the cursor), regardless of whether focus was temporarily shifted to an underlying application.  ### Screen Recordings / Screenshots  https://github.com/user-attachments/assets/75848c71-6e55-4949-8b9c-8c681dac57f9  ### Severity  Blocker (cannot proceed)  ### macOS Version  27.3 (Beta)  ### Loop Version  Version 🧪 1.4.3 (1791)  ### Did You Try the Development Bui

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

### Incident Patch 1: `7f514407` (2026-12-17)
**Commit Message**: ✨ Add Close Window action, separate keypad Enter from Return, fix modifier-only mouse buttons (#1225)

**File**: `Loop/Core/Observers/KeybindTrigger.swift` (modified, +7/-2)
```diff
@@ -55,7 +55,11 @@ final class KeybindTrigger {
         var keys: Set<CGKeyCode> { Set(keysByCode.values) }
 
         mutating func press(_ code: CGKeyCode, as key: CGKeyCode, isRepeat: Bool) {
-            guard keysByCode[code] == nil, !isRepeat || matchingCode(for: code) == nil else { return }
+            // Its modifier flags still reach the resolver, so pressing it alone matches the trigger key
+            guard code != .kVK_Placeholder,
+                  keysByCode[code] == nil,
+                  !isRepeat || matchingCode(for: code) == nil
+            else { return }
             keysByCode[code] = key
         }
 
@@ -194,7 +198,8 @@ final class KeybindTrigger {
             && filteredFlags.keyCodes.isStrictSubset(of: effectiveEventFlags.keyCodes)
 
         let isLoopOpen = checkIfLoopOpen()
-        let isARepeat = event.getIntegerValueField(.keyboardEventAutorepeat) == 1
+        // The placeholder key is marked as a repeat, but each one is a new press (and can be double-clicked)
+        let isARepeat = rawKeyCode != .kVK_Placeholder && event.getIntegerValueField(.keyboardEventAutorepeat) == 1
         effectiveEventFlags = filteredFlags
 
         if event.type == .keyUp {
```

**File**: `Loop/Extensions/CGKeyCode+Extensions.swift` (modified, +3/-4)
```diff
@@ -137,6 +137,9 @@ extension CGKeyCode {
 
     static let kVK_Globe_Emoji: CGKeyCode = 0xB3
 
+    /// Not a physical key. Tools like Logi Options+ send it with modifier flags to press modifiers alone, with no `flagsChanged` event
+    static let kVK_Placeholder: CGKeyCode = 0xFFFF
+
     /// ISO keyboards only
     static let kVK_ISO_Section: CGKeyCode = 0x0A
 
@@ -155,10 +158,6 @@ extension CGKeyCode {
     /// This function attempts to try and restore the "original" key.
     /// - Parameter isFnPressed: whether Fn is physically held, as tracked by ``FnKeyState``.
     func baseKey(isFnPressed: Bool) -> CGKeyCode {
-        if self == .kVK_ANSI_KeypadEnter {
-            return .kVK_Return
-        }
-
         if isFnPressed {
             switch self {
             case .kVK_Home: return .kVK_LeftArrow
```

**File**: `Loop/Localizable.xcstrings` (modified, +114/-25)
```diff
@@ -2633,7 +2633,7 @@
         "nl-BE" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Bijna maximaliseren"
+            "value" : "Maximaliseer bijna"
           }
         },
         "pl" : {
@@ -6127,6 +6127,95 @@
         }
       }
     },
+    "Close Window" : {
+      "comment" : "Window action",
+      "localizations" : {
+        "ar" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "إغلاق النافذة"
+          }
+        },
+        "de" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Fenster schließen"
+          }
+        },
+        "en" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Close Window"
+          }
+        },
+        "es" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Cerrar ventana"
+          }
+        },
+        "fr" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Fermer la fenêtre"
+          }
+        },
+        "it" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Chiudi finestra"
+          }
+        },
+        "ja" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "ウインドウを閉じる"
+          }
+        },
+        "ko" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "윈도우 닫기"
+          }
+        },
+        "nl-BE" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Sluit venster"
+          }
+        },
+        "pl" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Zamknij okno"
+          }
+        },
+        "pt-BR" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Fechar Janela"
+          }
+        },
+        "ru" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "Закрыть окно"
+          }
+        },
+        "zh-Hans" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "关闭窗口"
+          }
+        },
+        "zh-Hant" : {
+          "stringUnit" : {
+            "state" : "translated",
+            "value" : "關閉視窗"
+          }
+        }
+      }
+    },
     "Color" : {
       "comment" : "Section header shown in settings",
       "localizations" : {
@@ -9818,7 +9907,7 @@
         "nl-BE" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Beschikbare ruimte opvullen"
+            "value" : "Vul beschikbare ruimte"
           }
         },
         "pl" : {
@@ -10441,7 +10530,7 @@
         "nl-BE" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Focussen op volgende in vensterstapel"
+            "value" : "Focus op volgende in vensterstapel"
           }
         },
         "pl" : {
@@ -11686,7 +11775,7 @@
         "nl-BE" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Bodem laten groeien"
+            "value" : "Groei onder"
           }
         },
         "pl" : {
@@ -11864,7 +11953,7 @@
         "nl-BE" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Links groeien"
+            "value" : "Groei links"
           }
         },
         "pl" : {
@@ -11953,7 +12042,7 @@
         "nl-BE" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Rechts groeien"
+            "value" : "Groei rechts"
           }
         },
         "pl" : {
@@ -12042,7 +12131,7 @@
         "nl-BE" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Boven groeien"
+            "value" : "Groei boven"
           }
         },
         "pl" : {
@@ -12485,7 +12574,7 @@
         "nl-BE" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Verstoppen"
+            "value" : "Verberg"
           }
         },
         "pl" : {
@@ -21876,7 +21965,7 @@
         "nl-BE" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Hoogte maximaliseren"
+            "value" : "Maximaliseer hoogte"
           }
         },
         "pl" : {
@@ -21965,7 +22054,7 @@
         "nl-BE" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Breedte maximaliseren"
+            "value" : "Maximaliseer breedte"
           }
         },
         "pl" : {
@@ -22182,8 +22271,8 @@
       "localizations" : {
         "ar" : {
           "stringUnit" : {
-            "state" : "needs_review",
-            "value" : "Minimize Others"
+            "state" : "translated",
+            "value" : "تصغير النوافذ الأخرى"
           }
         },
     
```

**File**: `Loop/Settings Window/Settings/Keybinds/Keybind Recorder/Keycorder.swift` (modified, +4/-0)
```diff
@@ -120,6 +120,10 @@ struct Keycorder: View {
                 return event
             }
 
+            if event.keyCode == .kVK_Placeholder {
+                return nil
+            }
+
             // Handle regular key presses first
             if event.type == .keyDown, !event.isARepeat {
                 if event.keyCode == .kVK_Escape {
```

**File**: `Loop/Stashing/StashManager.swift` (modified, +5/-0)
```diff
@@ -86,6 +86,11 @@ final class StashManager {
         }
     }
 
+    /// Every window Loop has stashed, whether it's peeking or revealed
+    var stashedWindowIDs: Set<CGWindowID> {
+        Set(store.stashed.keys)
+    }
+
     func onWindowManipulated(_ id: CGWindowID) {
         unmanage(windowID: id)
     }
```

**File**: `Loop/Window Management/Window Action/WindowAction+Image.swift` (modified, +2/-0)
```diff
@@ -84,6 +84,8 @@ extension WindowAction {
             .systemImage("backward.end.fill")
         case .hide:
             .systemImage("eye.slash")
+        case .close:
+            .systemImage("xmark")
         case .fullscreen:
             .systemImage("arrow.up.left.and.arrow.down.right")
         case .minimize, .minimizeOthers:
```

**File**: `Loop/Window Management/Window Action/WindowDirection+LocalizedString.swift` (modified, +2/-0)
```diff
@@ -39,6 +39,8 @@ extension WindowDirection {
             String(localized: "Initial Frame", comment: "Window action")
         case .hide:
             String(localized: "Hide", comment: "Window action")
+        case .close:
+            String(localized: "Close Window", comment: "Window action")
         case .minimize:
             String(localized: "Minimize", comment: "Window action")
         case .minimizeOthers:
```

**File**: `Loop/Window Management/Window Action/WindowDirection.swift` (modified, +5/-5)
```diff
@@ -20,7 +20,7 @@ enum WindowDirection: String, CaseIterable, Identifiable, Codable {
     // General Actions
     case maximize = "Maximize", almostMaximize = "AlmostMaximize", fullscreen = "Fullscreen"
     case maximizeHeight = "MaximizeHeight", maximizeWidth = "MaximizeWidth", fillAvailableSpace = "FillAvailableSpace"
-    case undo = "Undo", initialFrame = "InitialFrame", hide = "Hide", minimize = "Minimize", minimizeOthers = "MinimizeOthers"
+    case undo = "Undo", initialFrame = "InitialFrame", hide = "Hide", close = "Close", minimize = "Minimize", minimizeOthers = "MinimizeOthers"
     case macOSCenter = "MacOSCenter", center = "Center"
 
     // Halves
@@ -79,7 +79,7 @@ enum WindowDirection: String, CaseIterable, Identifiable, Codable {
     case custom = "Custom", cycle = "Cycle"
 
     // These are used in the menubar resize submenu & keybind configuration
-    static var general: [WindowDirection] { [.fullscreen, .maximize, .almostMaximize, .maximizeHeight, .maximizeWidth, .fillAvailableSpace, .center, .macOSCenter, .minimize, .minimizeOthers, .hide] }
+    static var general: [WindowDirection] { [.fullscreen, .maximize, .almostMaximize, .maximizeHeight, .maximizeWidth, .fillAvailableSpace, .center, .macOSCenter, .minimize, .minimizeOthers, .hide, .close] }
     static var halves: [WindowDirection] { [.topHalf, .verticalCenterHalf, .bottomHalf, .leftHalf, .horizontalCenterHalf, .rightHalf] }
     static var quarters: [WindowDirection] { [.topLeftQuarter, .topRightQuarter, .bottomLeftQuarter, .bottomRightQuarter] }
     static var horizontalThirds: [WindowDirection] { [.rightThird, .rightTwoThirds, .horizontalCenterThird, .leftTwoThirds, .leftThird] }
@@ -151,16 +151,16 @@ enum WindowDirection: String, CaseIterable, Identifiable, Codable {
     }
 
     /// Whether this direction resolves to a concrete target frame. False for no-op,
-    /// minimize/hide/minimizeOthers, cycle, and focus/space/screen-switching actions —
+    /// minimize/hide/close/minimizeOthers, cycle, and focus/space/screen-switching actions —
     /// none of which produce a frame. Shared by `WindowFrameResolver.getFrame` and
     /// `ResizeContext.recomputeTargetFrame` so the two "no-frame" lists can't drift apart.
     var hasTargetFrame: Bool {
-        let noFrameActions: [WindowDirection] = [.noAction, .noSelection, .cycle, .minimize, .minimizeOthers, .hide]
+        let noFrameActions: [WindowDirection] = [.noAction, .noSelection, .cycle, .minimize, .minimizeOthers, .hide, .close]
         return !(noFrameActions.contains(self) || willFocusWindow || willChangeSpace || willChangeScreen)
     }
 
     var hasRadialMenuAngle: Bool {
-        let noAngleActions: [WindowDirection] = [.noAction, .noSelection, .minimize, .minimizeOthers, .hide, .initialFrame, .undo, .cycle]
+        let noAngleActions: [WindowDirection] = [.noAction, .noSelection, .minimize, .minimizeOthers, .hide, .close, .initialFrame, .undo, .cycle]
         return !(noAngleActions.contains(self) || shouldFillRadialMenu || willChangeScreen || willChangeSpace || willAdjustSize || willShrink || willGrow || willMove || willFocusWindow)
     }
 
```

---

### Incident Patch 2: `b9c43efc` (2026-12-16)
**Commit Message**: 🐞 Mirror the permission guide for RTL System Settings

**File**: `Loop/Permission Guide/PermissionGuideInput.swift` (modified, +3/-3)
```diff
@@ -111,11 +111,11 @@ struct PermissionReviewTracker {
         firstOKClick = nil
     }
 
-    mutating func register(_ event: GlobalInputPoller.Event, sheet: CGRect) {
+    mutating func register(_ event: GlobalInputPoller.Event, in detection: PermissionGuideDetection) {
         guard
             event.kind == .click,
-            sheet.contains(event.location),
-            SystemSettingsWindowReader.isInOKColumn(event.location, sheet: sheet)
+            detection.anchor.contains(event.location),
+            SystemSettingsWindowReader.isInOKColumn(event.location, sheet: detection.anchor, isRTL: detection.isRTL)
         else {
             return
         }
```

**File**: `Loop/Permission Guide/PermissionGuideManager.swift` (modified, +3/-1)
```diff
@@ -79,6 +79,8 @@ final class PermissionGuideManager {
             return
         }
 
+        detection.isRTL = snapshot.isRTL
+
         // The + menu isn't a window, so it's only known through menu tracking
         if detection.step == .add, menuTrackingObserver.isTracking, menuTrackingObserver.frontmostPID == snapshot.pid {
             detection.step = .chooseFromMenu
@@ -87,7 +89,7 @@ final class PermissionGuideManager {
         var reviewPhase: PermissionReviewTracker.Phase?
         if detection.step == .review {
             for event in events {
-                reviewTracker.register(event, sheet: detection.anchor)
+                reviewTracker.register(event, in: detection)
             }
             reviewPhase = reviewTracker.phase(for: detection, now: now)
         } else {
```

**File**: `Loop/Permission Guide/PermissionGuideStep.swift` (modified, +1/-0)
```diff
@@ -32,6 +32,7 @@ struct PermissionGuideDetection: Equatable {
     var anchor: CGRect
     var anchorID: CGWindowID
     var mainWindow: CGRect
+    var isRTL = false
 }
 
 /// What the guide shows: the detected step, and which half of the review sheet the user is on.
```

**File**: `Loop/Permission Guide/PermissionHintController.swift` (modified, +42/-34)
```diff
@@ -41,7 +41,12 @@ final class PermissionHintController {
         let size = measuringView.fittingSize
 
         let bounds = screen.displayBounds
-        let origin = PermissionHintLayout.origin(for: PermissionHintLayout.placement(for: stage), card: size, in: bounds)
+        let origin = PermissionHintLayout.origin(
+            for: PermissionHintLayout.placement(for: stage),
+            card: size,
+            in: bounds,
+            isRTL: stage.detection.isRTL
+        )
         let frame = CGRect(origin: origin, size: size).offsetBy(dx: -bounds.minX, dy: -bounds.minY)
 
         viewModel.show(.init(card: card, key: stage.hintKey, frame: frame), animated: !isOpening)
@@ -93,10 +98,6 @@ final class PermissionHintViewModel: ObservableObject {
         var key: String
         /// In the overlay's coordinates.
         var frame: CGRect
-
-        static func == (lhs: Hint, rhs: Hint) -> Bool {
-            lhs.key == rhs.key && lhs.frame == rhs.frame
-        }
     }
 
     @Published private(set) var hint: Hint?
@@ -117,17 +118,18 @@ final class PermissionHintViewModel: ObservableObject {
 }
 
 /// Places hint cards beside System Settings' windows and sheets, in Quartz coordinates.
-/// A card that doesn't fit falls back to the opposite side on the same axis, never above or below instead.
+/// Leading and trailing follow System Settings' layout direction, since its buttons move with it. A card that
+/// doesn't fit falls back to the opposite side on the same axis, never above or below instead.
 enum PermissionHintLayout {
-    enum Placement {
+    enum Placement: Equatable {
         /// Centered under the rect.
         case below(CGRect)
         /// Under the rect, with leading edges aligned.
         case belowLeading(CGRect)
-        /// Left of the rect, with bottom edges aligned.
-        case leftAlignedBottom(CGRect)
-        /// Right of the rect.
-        case beside(CGRect, alignBottom: Bool)
+        /// Outside the rect's leading edge, with bottom edges aligned.
+        case leadingAlignedBottom(CGRect)
+        /// Outside the rect's trailing edge, with top edges aligned.
+        case trailing(CGRect)
     }
 
     static let margin: CGFloat = 12
@@ -143,35 +145,52 @@ enum PermissionHintLayout {
         case .add, .chooseFromMenu:
             // Centered on the content pane, where the list and its + button are
             let width = min(500, mainWindow.width)
-            return .below(CGRect(x: mainWindow.maxX - width, y: mainWindow.minY, width: width, height: mainWindow.height))
+            let x = stage.detection.isRTL ? mainWindow.minX : mainWindow.maxX - width
+            return .below(CGRect(x: x, y: mainWindow.minY, width: width, height: mainWindow.height))
         case .selectApp:
             return .below(mainWindow)
         case .override:
-            // Under the Override System Protections button, at the sheet's bottom left
+            // Under the Override System Protections button, at the sheet's bottom leading corner
             return .belowLeading(anchor)
         case .review where stage.isAllowPhase:
-            // Beside the Allow button, at the sheet's bottom left
-            return .leftAlignedBottom(anchor)
+            // Beside the Allow button, at the sheet's bottom leading corner
+            return .leadingAlignedBottom(anchor)
         case .review:
             let list = SystemSettingsWindowReader.reviewPermissionList(in: anchor)
-            return .beside(CGRect(x: anchor.minX, y: list.minY + 48, width: anchor.width, height: list.height), alignBottom: false)
+            return .trailing(CGRect(x: anchor.minX, y: list.minY + 48, width: anchor.width, height: list.height))
         case .authenticate, .chooseApps:
-            return .beside(anchor, alignBottom: false)
+            return .trailing(anchor)
         }
     }
 
     /// The card's origin, kept within `bounds`.
-    static func origin(for placement: Placement, card: CGSize, in bounds: CGRect) -> CGPoint {
+    static func origin(for placement: Placement, card: CGSize, in bounds: CGRect, isRTL: Bool = false) -> CGPoint {
         func clamped(_ point: CGPoint) -> CGPoint {
             CGPoint(
                 x: min(max(point.x, bounds.minX + margin), max(bounds.minX + margin, bounds.maxX - card.width - margin)),
                 y: min(max(point.y, bounds.minY + margin), max(bounds.minY + margin, bounds.maxY - card.height - margin))
             )
         }
 
+        /// Beside the rect on one side, or the other side if it doesn't fit.
+        func beside(_ rect: CGRect, y: CGFloat, preferringLeft: Bool) -> CGPoint {
+            let left = rect.minX - gap - card.width
+            let right = rect.maxX + gap
+            let fitsLeft = left >= bounds.minX + margin
+            let fitsRight = right + card.width <= bounds.maxX - margin
+
+            if preferringLeft {
+                return clamped(CGPoint(x: fitsLeft || !fitsRight ? left : right, y: y))
+    
```

**File**: `Loop/Permission Guide/PermissionHintThumbnails.swift` (modified, +5/-3)
```diff
@@ -7,8 +7,9 @@
 
 import SwiftUI
 
-/// A 1:1 crop of the bottom-left corner of System Settings' app list, so the user knows what to look for
-/// wherever the list ends. The + pulses to draw the eye.
+/// A 1:1 crop of the bottom leading corner of System Settings' app list, so the user knows what to look for
+/// wherever the list ends. The + pulses to draw the eye. Every shape in it is symmetric, so it's mirrored
+/// as a whole in RTL layouts.
 struct PermissionHintListThumbnail: View {
     private let size = PermissionHintCard.thumbnailSize
     private let rowInset: CGFloat = 7
@@ -51,6 +52,7 @@ struct PermissionHintListThumbnail: View {
                 .offset(x: 28.5, y: 34)
         }
         .frame(width: size.width, height: size.height, alignment: .topLeading)
+        .flipsForRightToLeftLayoutDirection(true)
         .background(.white.opacity(0.07))
         .clipShape(shape)
         .overlay(shape.strokeBorder(.white.opacity(0.12), lineWidth: 0.5))
@@ -96,7 +98,7 @@ struct PermissionHintAppRowThumbnail: View {
                     .resizable()
                     .frame(width: 14, height: 14)
                 Text(Bundle.main.appName)
-                    .font(.system(size: 11, weight: .semibold))
+                    .font(.subheadline.weight(.semibold))
                     .lineLimit(1)
                     .foregroundStyle(.white)
                 Spacer(minLength: 0)
```

**File**: `Loop/Permission Guide/PermissionHintView.swift` (modified, +43/-25)
```diff
@@ -50,17 +50,24 @@ struct PermissionHintView: View {
 }
 
 /// A hint for the current step: a title, a subtitle, and optionally a thumbnail of what to look for.
-struct PermissionHintCard: View {
+struct PermissionHintCard: View, Equatable {
+    enum Thumbnail {
+        case list
+        case appRow
+    }
+
     static let padding: CGFloat = 12
     static let thumbnailSize = CGSize(width: 80, height: 56)
     static let thumbnailCornerRadius: CGFloat = 12
     /// How far `PermissionHintShadow` reaches past a card.
     static let shadowReach: CGFloat = 40
 
-    var title: String
-    var subtitle: String?
+    var title: LocalizedStringResource
+    var subtitle: LocalizedStringResource?
     var width: CGFloat
-    var thumbnail: AnyView?
+    var thumbnail: Thumbnail?
+    /// System Settings' layout direction, which thumbnails mirror. The text follows Loop's.
+    var settingsLayoutDirection: LayoutDirection = .leftToRight
 
     /// Concentric with the thumbnail when there is one.
     var cornerRadius: CGFloat {
@@ -69,18 +76,25 @@ struct PermissionHintCard: View {
 
     var body: some View {
         HStack(alignment: .top, spacing: 12) {
-            if let thumbnail {
-                thumbnail
+            switch thumbnail {
+            case .list:
+                PermissionHintListThumbnail()
+                    .environment(\.layoutDirection, settingsLayoutDirection)
+            case .appRow:
+                PermissionHintAppRowThumbnail()
+                    .environment(\.layoutDirection, settingsLayoutDirection)
+            case nil:
+                EmptyView()
             }
 
             VStack(alignment: .leading, spacing: 4) {
                 Text(title)
-                    .font(.system(size: 14, weight: .semibold))
+                    .font(.headline)
                     .fixedSize(horizontal: false, vertical: true)
 
                 if let subtitle {
                     Text(subtitle)
-                        .font(.system(size: 12))
+                        .font(.callout)
                         .foregroundStyle(.secondary)
                         .fixedSize(horizontal: false, vertical: true)
                 }
@@ -125,53 +139,57 @@ extension PermissionGuideStage {
     /// The hint card for this stage, if it has one.
     var hintCard: PermissionHintCard? {
         let app = Bundle.main.appName
+        let layoutDirection: LayoutDirection = detection.isRTL ? .rightToLeft : .leftToRight
 
         switch step {
         case .add:
             return PermissionHintCard(
-                title: String(localized: "Permission Guide: Add Title", defaultValue: "Click the Add button (+) below the list", comment: "Permission guide hint shown under System Settings, telling the user to click the + button below the app list"),
-                subtitle: String(localized: "Permission Guide: Add Subtitle", defaultValue: "Then choose \(app) from the menu.", comment: "Permission guide hint under the title telling the user to click +"),
+                title: LocalizedStringResource("Permission Guide: Add Title", defaultValue: "Click the Add button (+) below the list", comment: "Permission guide hint shown under System Settings, telling the user to click the + button below the app list"),
+                subtitle: LocalizedStringResource("Permission Guide: Add Subtitle", defaultValue: "Then choose \(app) from the menu.", comment: "Permission guide hint under the title telling the user to click +"),
                 width: 420,
-                thumbnail: AnyView(PermissionHintListThumbnail())
+                thumbnail: .list,
+                settingsLayoutDirection: layoutDirection
             )
         case .chooseFromMenu:
             return PermissionHintCard(
-                title: String(localized: "Permission Guide: Choose From Menu Title", defaultValue: "Choose \(app)", comment: "Permission guide hint shown while System Settings' + menu is open"),
-                subtitle: String(localized: "Permission Guide: Choose From Menu Subtitle", defaultValue: "Under Recently Requested", comment: "Permission guide hint: where the app is in System Settings' + menu"),
+                title: LocalizedStringResource("Permission Guide: Choose From Menu Title", defaultValue: "Choose \(app)", comment: "Permission guide hint shown while System Settings' + menu is open"),
+                subtitle: LocalizedStringResource("Permission Guide: Choose From Menu Subtitle", defaultValue: "Under Recently Requested", comment: "Permission guide hint: where the app is in System Settings' + menu"),
                 width: 420,
-                thumbnail: AnyView(PermissionHintAppRowThumbnail())
+                thumbnail: .appRow,
+                settingsLayoutDirection: layoutDirection
             )
         case .selectApp:
             return PermissionHintCard(
-                title: String(localized: "Permission Guide: Select App Title", defaultValue: "Choose \(app), then clic
```

**File**: `Loop/Permission Guide/SystemSettingsWindowReader.swift` (modified, +21/-3)
```diff
@@ -19,6 +19,8 @@ enum SystemSettingsWindowReader {
     struct Snapshot: Equatable {
         var pid: pid_t
         var isFrontmost: Bool
+        /// Whether System Settings is mirrored, which moves its buttons and the + below the list to the other side.
+        var isRTL: Bool
         var windows: [Window]
     }
 
@@ -53,9 +55,24 @@ enum SystemSettingsWindowReader {
         return Snapshot(
             pid: pid,
             isFrontmost: NSWorkspace.shared.frontmostApplication?.processIdentifier == pid,
+            isRTL: isRTL(app),
             windows: windows
         )
     }
+
+    /// System Settings follows its own language, which can differ from Loop's.
+    private static func isRTL(_ app: NSRunningApplication) -> Bool {
+        guard
+            let url = app.bundleURL,
+            let bundle = Bundle(url: url),
+            let languages = CFPreferencesCopyAppValue("AppleLanguages" as CFString, bundleIdentifier as CFString) as? [String],
+            let language = Bundle.preferredLocalizations(from: bundle.localizations, forPreferences: languages).first
+        else {
+            return false
+        }
+
+        return Locale.Language(identifier: language).characterDirection == .rightToLeft
+    }
 }
 
 // MARK: - Sheet landmarks
@@ -73,9 +90,10 @@ extension SystemSettingsWindowReader {
         )
     }
 
-    /// Whether a point is on the review sheet's column of OK and Undo buttons.
-    static func isInOKColumn(_ point: CGPoint, sheet: CGRect) -> Bool {
-        abs(point.x - (sheet.maxX - 57)) <= 40
+    /// Whether a point is on the review sheet's column of OK and Undo buttons, at its trailing edge.
+    static func isInOKColumn(_ point: CGPoint, sheet: CGRect, isRTL: Bool) -> Bool {
+        let columnX = isRTL ? sheet.minX + 57 : sheet.maxX - 57
+        return abs(point.x - columnX) <= 40
             && point.y > sheet.minY + 150
             && point.y < sheet.maxY - 70
     }
```

**File**: `LoopTests/PermissionGuideTests.swift` (modified, +27/-4)
```diff
@@ -78,7 +78,7 @@ struct PermissionReviewTrackerTests {
         #expect(tracker.phase(for: review, now: start) == .confirmPermissions)
 
         for row in 0 ..< 5 {
-            tracker.register(okClick(row: row, at: start), sheet: review.anchor)
+            tracker.register(okClick(row: row, at: start), in: review)
         }
         #expect(tracker.phase(for: review, now: start) == .allow)
     }
@@ -87,7 +87,7 @@ struct PermissionReviewTrackerTests {
         var tracker = PermissionReviewTracker()
         let start = Date()
         _ = tracker.phase(for: review, now: start)
-        tracker.register(okClick(row: 0, at: start), sheet: review.anchor)
+        tracker.register(okClick(row: 0, at: start), in: review)
         #expect(tracker.phase(for: review, now: start.addingTimeInterval(7.9)) == .confirmPermissions)
         #expect(tracker.phase(for: review, now: start.addingTimeInterval(8)) == .allow)
     }
@@ -99,11 +99,22 @@ struct PermissionReviewTrackerTests {
         #expect(tracker.phase(for: review, now: start.addingTimeInterval(60)) == .confirmPermissions)
     }
 
+    @Test func okColumnIsOnTheLeadingSideWhenSettingsIsRTL() {
+        var mirrored = review
+        mirrored.isRTL = true
+        var tracker = PermissionReviewTracker()
+        let start = Date()
+        _ = tracker.phase(for: mirrored, now: start)
+        tracker.register(GlobalInputPoller.Event(kind: .click, location: CGPoint(x: mirrored.anchor.minX + 57, y: mirrored.anchor.minY + 250), date: start), in: mirrored)
+        tracker.register(okClick(row: 1, at: start), in: mirrored)
+        #expect(tracker.okClicks == 1)
+    }
+
     @Test func clicksOutsideTheOKColumnDontCount() {
         var tracker = PermissionReviewTracker()
         let start = Date()
         _ = tracker.phase(for: review, now: start)
-        tracker.register(GlobalInputPoller.Event(kind: .click, location: CGPoint(x: review.anchor.minX + 100, y: review.anchor.minY + 250), date: start), sheet: review.anchor)
+        tracker.register(GlobalInputPoller.Event(kind: .click, location: CGPoint(x: review.anchor.minX + 100, y: review.anchor.minY + 250), date: start), in: review)
         #expect(tracker.okClicks == 0)
     }
 }
@@ -114,11 +125,23 @@ struct PermissionHintLayoutTests {
 
     @Test func cardBesideTheAllowButtonFallsBackToTheOtherSide() {
         let sheet = CGRect(x: 40, y: 150, width: 540, height: 712)
-        let origin = PermissionHintLayout.origin(for: .leftAlignedBottom(sheet), card: card, in: bounds)
+        let origin = PermissionHintLayout.origin(for: .leadingAlignedBottom(sheet), card: card, in: bounds)
         #expect(origin.x == sheet.maxX + PermissionHintLayout.gap)
         #expect(origin.y == sheet.maxY - card.height)
     }
 
+    @Test func cardBesideTheAllowButtonPrefersTheRightWhenRTL() {
+        let sheet = CGRect(x: 400, y: 150, width: 540, height: 712)
+        let origin = PermissionHintLayout.origin(for: .leadingAlignedBottom(sheet), card: card, in: bounds, isRTL: true)
+        #expect(origin.x == sheet.maxX + PermissionHintLayout.gap)
+    }
+
+    @Test func cardUnderTheOverrideButtonAlignsToTheTrailingEdgeWhenRTL() {
+        let sheet = CGRect(x: 400, y: 150, width: 540, height: 338)
+        let origin = PermissionHintLayout.origin(for: .belowLeading(sheet), card: card, in: bounds, isRTL: true)
+        #expect(origin.x == sheet.maxX - card.width)
+    }
+
     @Test func cardUnderAWindowOverlapsItBeforeFlippingAbove() {
         let window = CGRect(x: 400, y: 200, width: 740, height: 681)
         let origin = PermissionHintLayout.origin(for: .below(window), card: card, in: bounds)
```

---

### Incident Patch 3: `3499188c` (2026-12-16)
**Commit Message**: ✨ Guide users through System & App Protection Override on macOS 27.3

**File**: `Loop/Icon/Icon.swift` (modified, +1/-1)
```diff
@@ -89,7 +89,7 @@ extension Icon {
         unlockMessage: String(
             localized: "Icon Unlock Message: Holo",
             defaultValue: """
-            You've already looped 25 times! As a reward, here's new icon: \(.init(localized: .init("Icon Name: Holo", defaultValue: "Holo"))). Continue to loop more to unlock new icons!
+            You’ve already looped 25 times! As a reward, here’s new icon: \(.init(localized: .init("Icon Name: Holo", defaultValue: "Holo"))). Continue to loop more to unlock new icons!
             """,
             comment: "Message that is shown when a new icon is unlocked"
         )
```

**File**: `Loop/Icon/IconManager.swift` (modified, +1/-1)
```diff
@@ -83,7 +83,7 @@ enum IconManager {
             } else {
                 content.body = String(
                     localized: "Icon Unlock Message",
-                    defaultValue: "You've unlocked a new icon: \(icon.name)!",
+                    defaultValue: "You’ve unlocked a new icon: \(icon.name)!",
                     comment: "Default message shown when a new icon is unlocked"
                 )
             }
```

**File**: `Loop/Migration/Migrator.swift` (modified, +1/-1)
```diff
@@ -155,7 +155,7 @@ enum Migrator {
                     comment: "Title for an alert shown when the user tries to export keybinds but none exist."
                 ),
                 informativeText: String(
-                    localized: "You can't export something that doesn't exist!",
+                    localized: "You can’t export something that doesn’t exist!",
                     comment: "Description for an alert shown when the user tries to export keybinds but none exist."
                 )
             )
```

**File**: `Loop/Permission Guide/PermissionGuideInput.swift` (added, +143/-0)
```diff
@@ -0,0 +1,143 @@
+//
+//  PermissionGuideInput.swift
+//  Loop
+//
+//  Created by Kai Azim on 2026-12-15.
+//
+
+import AppKit
+
+/// Notices clicks and scrolls anywhere, without an event tap or any permission.
+/// It compares the session's event counters between polls, so a click is placed wherever the cursor is at the
+/// next poll.
+struct GlobalInputPoller {
+    struct Event: Equatable {
+        enum Kind {
+            case click
+            case scroll
+        }
+
+        var kind: Kind
+        /// In Quartz coordinates.
+        var location: CGPoint
+        var date: Date
+    }
+
+    private var lastClickCount = Self.count(.leftMouseDown)
+    private var lastScrollCount = Self.count(.scrollWheel)
+
+    mutating func poll(now: Date = .now) -> [Event] {
+        let clickCount = Self.count(.leftMouseDown)
+        let scrollCount = Self.count(.scrollWheel)
+        defer {
+            lastClickCount = clickCount
+            lastScrollCount = scrollCount
+        }
+
+        let location = CGEvent(source: nil)?.location ?? .zero
+        var events: [Event] = []
+
+        let newClicks = clickCount &- lastClickCount
+        if newClicks > 0, newClicks < 50 {
+            events += Array(repeating: Event(kind: .click, location: location, date: now), count: Int(newClicks))
+        }
+
+        if scrollCount != lastScrollCount {
+            events.append(Event(kind: .scroll, location: location, date: now))
+        }
+
+        return events
+    }
+
+    private static func count(_ type: CGEventType) -> UInt32 {
+        CGEventSource.counterForEventType(.combinedSessionState, eventType: type)
+    }
+}
+
+/// Notices when any app opens a menu, through HIToolbox's distributed notifications, which need no permission.
+/// Once Loop has requested access, System Settings' + button opens a menu, and menus aren't windows.
+@MainActor
+final class MenuTrackingObserver {
+    private(set) var isTracking = false
+    /// The app that was frontmost when tracking began.
+    private(set) var frontmostPID: pid_t?
+
+    private nonisolated(unsafe) var observers: [NSObjectProtocol] = []
+
+    init() {
+        let center = DistributedNotificationCenter.default()
+        let notifications: [(String, Bool)] = [
+            ("com.apple.HIToolbox.beginMenuTrackingNotification", true),
+            ("com.apple.HIToolbox.endMenuTrackingNotification", false)
+        ]
+
+        for (name, isTracking) in notifications {
+            observers.append(center.addObserver(forName: .init(name), object: nil, queue: .main) { [weak self] _ in
+                MainActor.assumeIsolated {
+                    self?.isTracking = isTracking
+                    self?.frontmostPID = isTracking ? NSWorkspace.shared.frontmostApplication?.processIdentifier : nil
+                }
+            })
+        }
+    }
+
+    deinit {
+        for observer in observers {
+            DistributedNotificationCenter.default().removeObserver(observer)
+        }
+    }
+}
+
+/// Tells the two halves of the review sheet apart, since its frame doesn't change as the user clicks OK.
+///
+/// It counts clicks on the column of OK buttons, and moves on `allowDelay` after the first one in case some
+/// were missed. Undo buttons sit in the same column, so the count can't be shown as confirmation.
+struct PermissionReviewTracker {
+    enum Phase {
+        case confirmPermissions
+        case allow
+    }
+
+    var permissionCount = 5
+    var allowDelay: TimeInterval = 8
+
+    private(set) var okClicks = 0
+    private var sheetID: CGWindowID?
+    private var firstOKClick: Date?
+
+    mutating func reset() {
+        sheetID = nil
+        okClicks = 0
+        firstOKClick = nil
+    }
+
+    mutating func register(_ event: GlobalInputPoller.Event, sheet: CGRect) {
+        guard
+            event.kind == .click,
+            sheet.contains(event.location),
+            SystemSettingsWindowReader.isInOKColumn(event.location, sheet: sheet)
+        else {
+            return
+        }
+
+        okClicks += 1
+        firstOKClick = firstOKClick ?? event.date
+    }
+
+    mutating func phase(for detection: PermissionGuideDetection, now: Date) -> Phase {
+        if detection.anchorID != sheetID {
+            reset()
+            sheetID = detection.anchorID
+        }
+
+        if okClicks >= permissionCount {
+            return .allow
+        }
+
+        if let firstOKClick, now.timeIntervalSince(firstOKClick) >= allowDelay {
+            return .allow
+        }
+
+        return .confirmPermissions
+    }
+}
```

**File**: `Loop/Permission Guide/PermissionGuideManager.swift` (added, +110/-0)
```diff
@@ -0,0 +1,110 @@
+//
+//  PermissionGuideManager.swift
+//  Loop
+//
+//  Created by Kai Azim on 2026-12-15.
+//
+
+import Scribe
+import SwiftUI
+
+/// Walks the user through granting System & App Protection Override, which macOS 27.3 split into several
+/// steps in System Settings.
+///
+/// It needs no permission itself: it works out the current step from System Settings' window frames and
+/// shows a hint card beside the right part of the window. The guide ends at the Touch ID / password prompt,
+/// or as soon as access is granted, and leaves System Settings open either way.
+@available(macOS 26.0, *)
+@Loggable
+@MainActor
+final class PermissionGuideManager {
+    static let shared = PermissionGuideManager()
+
+    private(set) var isRunning = false
+
+    private let hintController = PermissionHintController()
+    private let menuTrackingObserver = MenuTrackingObserver()
+    private var stepDetector = PermissionGuideStepDetector()
+    private var reviewTracker = PermissionReviewTracker()
+    private var inputPoller = GlobalInputPoller()
+    private var pollingTask: Task<(), Never>?
+
+    private init() {}
+
+    func start() {
+        guard !AXIsProcessTrusted(), !isRunning else { return }
+
+        log.info("Starting the permission guide")
+        stepDetector.reset()
+        reviewTracker.reset()
+        inputPoller = GlobalInputPoller()
+        isRunning = true
+
+        NSWorkspace.shared.open(SystemSettingsWindowReader.protectionOverridePaneURL)
+
+        pollingTask = Task { [weak self] in
+            while !Task.isCancelled, let self, self.isRunning {
+                self.update()
+                try? await Task.sleep(for: .milliseconds(50))
+            }
+        }
+    }
+
+    func stop() {
+        guard isRunning else { return }
+
+        log.info("Stopping the permission guide")
+        isRunning = false
+        pollingTask?.cancel()
+        pollingTask = nil
+        hintController.close()
+    }
+
+    private func update() {
+        if AXIsProcessTrusted() {
+            log.info("Access was granted")
+            stop()
+            return
+        }
+
+        let now = Date.now
+        let snapshot = SystemSettingsWindowReader.snapshot()
+        let events = inputPoller.poll(now: now)
+
+        guard
+            let snapshot,
+            var detection = stepDetector.detect(snapshot.windows)
+        else {
+            hintController.close()
+            return
+        }
+
+        // The + menu isn't a window, so it's only known through menu tracking
+        if detection.step == .add, menuTrackingObserver.isTracking, menuTrackingObserver.frontmostPID == snapshot.pid {
+            detection.step = .chooseFromMenu
+        }
+
+        var reviewPhase: PermissionReviewTracker.Phase?
+        if detection.step == .review {
+            for event in events {
+                reviewTracker.register(event, sheet: detection.anchor)
+            }
+            reviewPhase = reviewTracker.phase(for: detection, now: now)
+        } else {
+            reviewTracker.reset()
+        }
+
+        if detection.step == .authenticate {
+            log.info("Reached the authentication prompt, ending the permission guide")
+            stop()
+            return
+        }
+
+        guard snapshot.isFrontmost else {
+            hintController.close()
+            return
+        }
+
+        hintController.open(stage: PermissionGuideStage(detection: detection, reviewPhase: reviewPhase))
+    }
+}
```

**File**: `Loop/Permission Guide/PermissionGuideStep.swift` (added, +49/-0)
```diff
@@ -0,0 +1,49 @@
+//
+//  PermissionGuideStep.swift
+//  Loop
+//
+//  Created by Kai Azim on 2026-12-15.
+//
+
+import CoreGraphics
+
+/// A step of granting System & App Protection Override in System Settings, on macOS 27.3 and later.
+enum PermissionGuideStep: String {
+    /// The pane is showing, and the user needs to click + below the list.
+    case add
+    /// The + menu is open. It isn't a window, so this comes from `MenuTrackingObserver`.
+    case chooseFromMenu
+    /// The app picker is open.
+    case selectApp
+    /// The sheet offering Override System Protections or Choose Apps.
+    case override
+    /// The sheet listing every permission, each with an OK button.
+    case review
+    /// The Touch ID / password prompt, where the guide ends.
+    case authenticate
+    /// The app list reached through Choose Apps, which can't grant what Loop needs.
+    case chooseApps
+}
+
+/// The step `PermissionGuideStepDetector` found, and the windows it's about, in Quartz coordinates.
+struct PermissionGuideDetection: Equatable {
+    var step: PermissionGuideStep
+    /// The main window, the app picker, or a sheet, depending on the step.
+    var anchor: CGRect
+    var anchorID: CGWindowID
+    var mainWindow: CGRect
+}
+
+/// What the guide shows: the detected step, and which half of the review sheet the user is on.
+struct PermissionGuideStage: Equatable {
+    var detection: PermissionGuideDetection
+    var reviewPhase: PermissionReviewTracker.Phase?
+
+    var step: PermissionGuideStep {
+        detection.step
+    }
+
+    var isAllowPhase: Bool {
+        step == .review && reviewPhase == .allow
+    }
+}
```

**File**: `Loop/Permission Guide/PermissionGuideStepDetector.swift` (added, +106/-0)
```diff
@@ -0,0 +1,106 @@
+//
+//  PermissionGuideStepDetector.swift
+//  Loop
+//
+//  Created by Kai Azim on 2026-12-15.
+//
+
+import CoreGraphics
+
+/// Works out the current step from System Settings' window frames.
+///
+/// Sheets are separate windows centered on the main window, and each step's sheet has its own size.
+/// The thresholds were checked against window frames recorded on macOS 27.3.
+struct PermissionGuideStepDetector {
+    struct Thresholds {
+        var layers: Set<Int> = [0, 8]
+        /// Shorter windows, like tooltips, are ignored.
+        var minimumHeight: CGFloat = 100
+        var centerTolerance: CGFloat = 8
+        /// Centered sheets narrower than this are the authentication prompt.
+        var authenticateMaxWidth: CGFloat = 400
+        /// Once a sheet has been seen, a centered sheet up to this size is the Choose Apps list.
+        var chooseAppsMaxSize = CGSize(width: 500, height: 300)
+        /// The override sheet turns into the review sheet by growing at least this much, or this tall.
+        var reviewGrowth: CGFloat = 1.4
+        var reviewMinimumHeight: CGFloat = 600
+    }
+
+    var thresholds = Thresholds()
+    private var mainWindowID: CGWindowID?
+    private var sawSheet = false
+    private var firstSheetHeights: [CGWindowID: CGFloat] = [:]
+
+    mutating func reset() {
+        mainWindowID = nil
+        sawSheet = false
+        firstSheetHeights = [:]
+    }
+
+    mutating func detect(_ windows: [SystemSettingsWindowReader.Window]) -> PermissionGuideDetection? {
+        let candidates = windows.filter {
+            thresholds.layers.contains($0.layer) && $0.frame.height >= thresholds.minimumHeight
+        }
+
+        // Remember the main window, since a sheet can be larger than it
+        guard let mainWindow = candidates.first(where: { $0.id == mainWindowID })
+            ?? candidates.max(by: { $0.frame.size.area < $1.frame.size.area })
+        else {
+            return nil
+        }
+        mainWindowID = mainWindow.id
+
+        var otherWindow: SystemSettingsWindowReader.Window?
+        var largeSheet: SystemSettingsWindowReader.Window?
+        var narrowSheet: SystemSettingsWindowReader.Window?
+        var smallSheet: SystemSettingsWindowReader.Window?
+
+        for window in candidates where window.id != mainWindow.id {
+            let isCentered = abs(window.frame.midX - mainWindow.frame.midX) <= thresholds.centerTolerance
+                && window.frame.minY >= mainWindow.frame.minY
+
+            if !isCentered {
+                otherWindow = otherWindow ?? window
+            } else if window.frame.width < thresholds.authenticateMaxWidth {
+                narrowSheet = narrowSheet ?? window
+            } else if sawSheet,
+                      window.frame.width <= thresholds.chooseAppsMaxSize.width,
+                      window.frame.height <= thresholds.chooseAppsMaxSize.height {
+                smallSheet = smallSheet ?? window
+            } else {
+                largeSheet = largeSheet ?? window
+            }
+        }
+
+        if let largeSheet {
+            sawSheet = true
+            firstSheetHeights[largeSheet.id] = firstSheetHeights[largeSheet.id] ?? largeSheet.frame.height
+        }
+
+        func detection(_ step: PermissionGuideStep, _ window: SystemSettingsWindowReader.Window) -> PermissionGuideDetection {
+            PermissionGuideDetection(step: step, anchor: window.frame, anchorID: window.id, mainWindow: mainWindow.frame)
+        }
+
+        if let narrowSheet {
+            return detection(.authenticate, narrowSheet)
+        }
+
+        if let smallSheet {
+            return detection(.chooseApps, smallSheet)
+        }
+
+        if let largeSheet {
+            let height = largeSheet.frame.height
+            let firstHeight = firstSheetHeights[largeSheet.id] ?? height
+            let isReview = height >= thresholds.reviewMinimumHeight || height >= firstHeight * thresholds.reviewGrowth
+            return detection(isReview ? .review : .override, largeSheet)
+        }
+
+        if let otherWindow {
+            return detection(sawSheet ? .chooseApps : .selectApp, otherWindow)
+        }
+
+        sawSheet = false
+        return detection(.add, mainWindow)
+    }
+}
```

**File**: `Loop/Permission Guide/PermissionHintController.swift` (added, +209/-0)
```diff
@@ -0,0 +1,209 @@
+//
+//  PermissionHintController.swift
+//  Loop
+//
+//  Created by Kai Azim on 2026-12-15.
+//
+
+import Scribe
+import SwiftUI
+
+/// Shows the hint card on a click-through panel covering System Settings' screen.
+@available(macOS 26.0, *)
+@Loggable
+@MainActor
+final class PermissionHintController {
+    private let viewModel = PermissionHintViewModel()
+    private var controller: NSWindowController?
+    private let measuringView = NSHostingView(rootView: PermissionHintCard(title: "", width: 0))
+
+    init() {
+        measuringView.sizingOptions = [.intrinsicContentSize]
+    }
+
+    func open(stage: PermissionGuideStage) {
+        guard
+            let card = stage.hintCard,
+            let screen = PermissionHintLayout.screen(containing: stage.detection.mainWindow)
+        else {
+            close()
+            return
+        }
+
+        let isOpening = controller == nil
+        let panel = controller?.window ?? makePanel()
+        if panel.frame != screen.frame {
+            panel.setFrame(screen.frame, display: true)
+        }
+
+        measuringView.rootView = card
+        measuringView.layoutSubtreeIfNeeded()
+        let size = measuringView.fittingSize
+
+        let bounds = screen.displayBounds
+        let origin = PermissionHintLayout.origin(for: PermissionHintLayout.placement(for: stage), card: size, in: bounds)
+        let frame = CGRect(origin: origin, size: size).offsetBy(dx: -bounds.minX, dy: -bounds.minY)
+
+        viewModel.show(.init(card: card, key: stage.hintKey, frame: frame), animated: !isOpening)
+
+        if isOpening {
+            panel.orderFrontRegardless()
+            log.ui("Initialized controller")
+        }
+    }
+
+    func close() {
+        guard controller != nil else { return }
+        viewModel.hide()
+        controller?.window?.orderOut(nil)
+        controller?.close()
+        controller = nil
+        log.ui("Controller closed")
+    }
+
+    private func makePanel() -> NSWindow {
+        let panel = ActivePanel(
+            contentRect: .zero,
+            styleMask: [.borderless, .nonactivatingPanel],
+            backing: .buffered,
+            defer: true
+        )
+        controller = .init(window: panel)
+
+        panel.ignoresMouseEvents = true
+        panel.collectionBehavior = [.canJoinAllSpaces, .fullScreenAuxiliary]
+        panel.hasShadow = false
+        panel.backgroundColor = .clear
+        panel.level = .popUpMenu
+
+        let hostingView = NSHostingView(rootView: PermissionHintView(viewModel: viewModel))
+        hostingView.sizingOptions = []
+        hostingView.safeAreaRegions = []
+        panel.contentView = hostingView
+
+        return panel
+    }
+}
+
+@MainActor
+final class PermissionHintViewModel: ObservableObject {
+    struct Hint: Equatable {
+        var card: PermissionHintCard
+        /// Changes to this crossfade the card's contents.
+        var key: String
+        /// In the overlay's coordinates.
+        var frame: CGRect
+
+        static func == (lhs: Hint, rhs: Hint) -> Bool {
+            lhs.key == rhs.key && lhs.frame == rhs.frame
+        }
+    }
+
+    @Published private(set) var hint: Hint?
+
+    func show(_ hint: Hint, animated: Bool) {
+        guard self.hint != hint else { return }
+
+        var transaction = Transaction()
+        transaction.disablesAnimations = !animated
+        withTransaction(transaction) {
+            self.hint = hint
+        }
+    }
+
+    func hide() {
+        hint = nil
+    }
+}
+
+/// Places hint cards beside System Settings' windows and sheets, in Quartz coordinates.
+/// A card that doesn't fit falls back to the opposite side on the same axis, never above or below instead.
+enum PermissionHintLayout {
+    enum Placement {
+        /// Centered under the rect.
+        case below(CGRect)
+        /// Under the rect, with leading edges aligned.
+        case belowLeading(CGRect)
+        /// Left of the rect, with bottom edges aligned.
+        case leftAlignedBottom(CGRect)
+        /// Right of the rect.
+        case beside(CGRect, alignBottom: Bool)
+    }
+
+    static let margin: CGFloat = 12
+    static let gap: CGFloat = 16
+    /// How far a card under a window can slide up over it before flipping above it.
+    static let maxOverlap: CGFloat = 24
+
+    static func placement(for stage: PermissionGuideStage) -> Placement {
+        let anchor = stage.detection.anchor
+        let mainWindow = stage.detection.mainWindow
+
+        switch stage.step {
+        case .add, .chooseFromMenu:
+            // Centered on the content pane, where the list and its + button are
+            let width = min(500, mainWindow.width)
+            return .below(CGRect(x: mainWindow.maxX - width, y: mainWindow.minY, width: width, height: mainWindow.height))
+        case .selectApp:
+            return .below(mainWindow)
+        case .override:
+            // Under the Override System Protections button, at the sheet's b
```

#### Recent Merged Pull Requests:
- **PR #1225** (2026-12-17): ✨ Add Close Window action, separate keypad Enter from Return, fix modifier-only mouse buttons (@mrkai77)
- **PR #1224** (2026-12-16): 💄 Show settings values in points, with consistent units and formats (@mrkai77)
- **PR #1221** (2026-12-16): 🌐 Update translations from Crowdin (@github-actions[bot])
- **PR #1219** (closed): Add mapping for bottomLeft direction in RectangleTranslationLayer (@jiawen)
- **PR #1218** (2026-12-16): ✨ Link keybinds, gestures and radial menu actions to each other (@mrkai77)
- **PR #1216** (2026-11-26): ♻️ Split automation into request, queue, runner and presenter (@mrkai77)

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

## X. ✨ Add Close Window action, separate keypad Enter from Return, fix modifier-only 

**RULE**:
When implementing operations in `Loop/Core/Observers/KeybindTrigger.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in mrkai77/Loop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7f514407`: ✨ Add Close Window action, separate keypad Enter from Return, fix modifier-only mouse buttons. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Loop/Core/Observers/KeybindTrigger.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
            // Its modifier flags still reach the resolver, so pressing it alone matches the trigger key
            guard code != .kVK_Placeholder,
                  keysByCode[code] == nil,
                  !isRepeat || matchingCode(for: code) == nil
            else { return }
        // The placeholder key is marked as a repeat, but each one is a new press (and can be double-clicked)
        let isARepeat = rawKeyCode != .kVK_Placeholder && event.getIntegerValueField(.keyboardEventAutorepeat) == 1
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
            guard keysByCode[code] == nil, !isRepeat || matchingCode(for: code) == nil else { return }
        let isARepeat = event.getIntegerValueField(.keyboardEventAutorepeat) == 1
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7f514407` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
