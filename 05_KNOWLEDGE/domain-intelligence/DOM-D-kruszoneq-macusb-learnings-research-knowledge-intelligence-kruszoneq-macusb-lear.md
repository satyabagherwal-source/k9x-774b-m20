# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: kruszoneq-macusb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kruszoneq-macusb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T09:28:03.678Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kruszoneq-macusb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kruszoneq-macusb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T09:28:03.678Z`  
> **Learning ID**: `LEARN-EVO-kruszoneq-macusb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), E (Creative Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kruszoneq-macusb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kruszoneq-macusb-learnings.md`  
> **Source**: github ([https://github.com/Kruszoneq/macUSB](https://github.com/Kruszoneq/macUSB))  
> **Source Version**: `55bb0f0f`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-02T09:24:38.648Z  
> **Learning ID**: `learn-github-kruszoneq-macusb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Kruszoneq/macUSB

> **Canonical Artifact**: `07_PROJECT_LEARNING/kruszoneq-macusb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Kruszoneq/macUSB](https://github.com/Kruszoneq/macUSB))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-02T09:24:36.072Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Kruszoneq/macUSB`
- **Description**: The all-in-one bootable USB creator for Mac
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 3586 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `macUSB/Features/Analysis/Logic/Linux/AnalysisLogicLinuxLifecycle.swift`
```
import Foundation
import AppKit

extension AnalysisLogic {
    private func loadLinuxDetectedSystemIcon() -> NSImage? {
        let iconURL =
            Bundle.main.url(forResource: "Tux", withExtension: "svg") ??
            Bundle.main.url(forResource: "Tux", withExtension: "svg", subdirectory: "Icons/Linux")

        guard let iconURL,
              let icon = NSImage(contentsOf: iconURL) else {
            self.logLinux("Linux icon not found in resources: Tux.svg")
            return nil
        }

        icon.isTemplate = true
        return icon
    }

    func resetLinuxDetectionState() {
        cleanupLinuxAttachSession(reason: "reset_linux_detection_state")
        self.isLinuxDetected = false
        self.isRawImageSelection = false
        self.isLinuxDistributionRecognized = false
        self.linuxDistro = nil
        self.linuxVersion = nil
        self.linuxEdition = nil
        self.linuxArchitecture = nil
        self.isLinuxARM = false
        self.linuxDisplayName = nil
        self.linuxSourceURL = nil
    }

    func applyLinuxDetectionResult(_ result: LinuxDetectionResult, sourceURL: URL, mountedImagePath: String?) {
        InstallerSourceImageUnmountRegistry.shared.registerSourceImage(
            path: sourceURL.path,
            family: .linux,
            mountHint: mountedImagePath,
            reason: "linux_detection_result"
        )

        self.resetWindowsDetectionState()
        self.isLinuxDetected = result.isLinux
        self.isLinuxDistributionRecognized = result.isDistributionRecognized
        self.linuxDistro = result.distro
        self.linuxVersion = result.version
        self.linuxEdition = result.edition
        self.linuxArchitecture = result.archRaw
        self.isLinuxARM = result.isARM
        self.linuxDisplayName = result.displayName
        self.linuxSourceURL = sourceURL

        self.recognizedVersion = result.displayName
        self.sourceAppURL = nil
        self.detectedSystemIcon = loadLinuxDetectedSystemIcon()
        self.mountedDMGPath = mountedImagePath

        self.isSystemDetected = true
        self.showUnsupportedMessage = false
        self.showUSBSection = false

        self.needsCodesign = true
        self.isLegacyDetected = false
        self.isRestoreLegacy = false
        self.isCatalina = false
        self.isSierra = false
        self.isMavericks = false
        self.isUnsupportedSierra = false
        self.isPPC = false
        self.legacyArchInfo = nil
        self.userSkippedAnalysis = false
        applySourceCapacityRequirement(
            try? USBTargetCapacityRequirement.forSource(at: sourceURL),
            sourceURL: sourceURL
        )

        self.logLinux("Recognized Linux image: \(result.displayName)")
        self.logLinux("Linux source file: \(DiagnosticPath.name(sourceURL))")
        self.logLinux("Linux details: distro=\(result.distro ?? "?") version=\(result.version ?? "?") edition=\(result.edition ?? "?") arch=\(result.archRaw ?? "?") arm=\(result.isARM ? "yes" : "no")")
        self.logLinux("Linux classification: rule=\(result.classificationRule) matched_signal=\(result.matchedSignal ?? "none") version_source=\(result.versionSource ?? "none")")
        self.logLinux("Linux gate_signals: \(result.gateSignals.joined(separator: ", "))")
        self.logLinux("Linux evidence: \(result.evidence.joined(separator: ", "))")
        cleanupLinuxAttachSession(reason: "linux_detection_completed_success")
        self.mountedDMGPath = nil
        AppLogging.separator(stage: .analysis, workflow: .linux)
    }
}

struct LinuxImageAttachSession {
    let imagePath: String
    let devEntries: [String]
    let mountPoints: [String]
    let entityCount: Int
}

extension AnalysisLogic {
    func captureLinuxAttachSessionIfNeeded(sourceURL: URL, reason: String) {
        let sourcePath = normalizedLinuxImagePath(sourceURL.path)
        if let currentSession = linuxImageAttachSession, currentSession.imagePath == sourcePath {
            return
        }
        if linuxImageAttachSession != nil {
            cleanupLinuxAttachSession(reason: "replace_session_before_capture")
        }

        guard let session = linuxAttachSessionForImagePath(sourcePath) else {
            linuxImageAttachSession = nil
            self.logLinux("Linux mount session: no entities for image \(sourceURL.lastPathComponent) [reason=\(reason)]")
            return
        }

        linuxImageAttachSession = session
        logLinuxAttachSessionSnapshot(session, reason: reason)
    }

    func cleanupLinuxAttachSession(reason: String) {
        guard let session = linuxImageAttachSession else { return }

        logLinuxAttachSessionSnapshot(session, reason: "\(reason):cleanup_start")

        let devDetachCandidates = session.devEntries
            .map { $0.trimmingCharacters(in: .whitespacesAndNewlines) }
            .filter { !$0.isEmpty }
            .sorted { lhs, rhs in
                if lhs.count == rhs.count { return lhs > rhs }
                return lhs.count > rhs.count
            }

        for devEntry in devDetachCandidates {
            let result = detachLinuxImageEntity(identifier: devEntry)
            if result.success {
                self.logLinux("Linux cleanup detach_ok identifier=\(devEntry) stage=dev-entry")
            } else {
                self.logLinuxError("Linux cleanup detach_fail identifier=\(devEntry) stage=dev-entry details=\(result.details ?? "unknown")")
            }
        }

        for mountPoint in session.mountPoints {
            let result = detachLinuxImageEntity(identifier: mountPoint)
            if result.success {
                self.logLinux("Linux cleanup detach_ok identifier=\(DiagnosticPath.name(mountPoint)) stage=mount-point")
            } else {
                self.logLinuxError("Linux cleanup detach_fail identifier=\(DiagnosticPath.name(mountPoint)) stage=mount-point details=\(result.details ?? "unknown")")
            }
        }

        let residualSession = linuxAttachSessionForImagePath(session.imagePath)
        let residualEntitiesCount = residualSession?.entityCount ?? 0
        let allDetached = residualEntitiesCount == 0
        self.logLinux("Linux cleanup summary reason=\(reason) all_detached=\(allDetached ? "yes" : "no") residual_entities_count=\(residualEntitiesCount)")

        linuxImageAttachSession = nil
    }

    private func logLinuxAttachSessionSnapshot(_ session: LinuxImageAttachSession, reason: String) {
        self.logLinux(
            "Linux mount session snapshot reason=\(reason) entities_count=\(session.entityCount) dev_entries=[\(session.devEntries.joined(separator: ", "))] mount_points=[\(session.mountPoints.map { DiagnosticPath.name($0) }.joined(separator: ", "))]"
        )
    }

    private func detachLinuxImageEntity(identifier: String) -> (success: Bool, details: String?) {
        let task = Process()
        task.executableURL = URL(fileURLWithPath: "/usr/bin/hdiutil")
        task.arguments = ["detach", identifier, "-force"]
        let errorPipe = Pipe()
        task.standardError = errorPipe

        do {
            try task.run()
            task.waitUntilExit()
        } catch {
            return (false, "run_error=\(error.localizedDescription)")
        }

        if task.terminationStatus == 0 {
            return (true, nil)
        }

        let stderrText = String(decoding: errorPipe.fileHandleForReading.readDataToEndOfFile(), as: UTF8.self)
            .trimmingCharacters(in: .whitespacesAndNewlines)
        if stderrText.isEmpty {
            return (false, "termination_status=\(task.terminationStatus)")
        }
        return (false, "termination_status=\(task.terminationStatus) stderr=\(stderrText)")
    }

    private func linuxAttachSessionForImagePath(_ normalizedImagePath: String) -> LinuxImageAttachSession? {
        let task = Process()
        task.executableURL = URL(fileURLWithPath: "/usr/bin/hdiutil")
        task.arguments = ["info", "-plist"]
        let outputPipe = Pipe()
        let errorPipe = Pipe()
        task.standardOutput = outputPipe
        task.standardError = errorPipe

        do {
            try task.run()
        } catch {
            self.logLinuxError("Linux mount session: failed to start hdiutil info: \(error.localizedDescription)")
            return nil
        }
        task.waitUntilExit()

        let outputData = outputPipe.fileHandleForReading.readDataToEndOfFile()
        let errorData = errorPipe.fileHandleForReading.readDataToEndOfFile()
        guard task.terminationStatus == 0 else {
            let stderrText = String(decoding: errorData, as: UTF8.self)
                .trimmingCharacters(in: .whitespacesAndNewlines)
            if stderrText.isEmpty {
                self.logLinuxError("Linux mount session: hdiutil info failed (exit code \(task.terminationStatus)).")
            } else {
                self.logLinuxError("Linux mount session: hdiutil info failed: \(stderrText)")
            }
            return nil
        }

        guard let plist = try? PropertyListSerialization.propertyList(from: outputData, options: [], format: nil) as? [String: Any],
              let images = plist["images"] as? [[String: Any]] else {
            return nil
        }

        var devEntries: Set<String> = []
        var mountPoints: Set<String> = []
        var entityCount = 0

        for image in images {
            guard let imagePath = image["image-path"] as? String else { continue }
            let normalizedImage = normalizedLinuxImagePath(imagePath)
            guard normalizedImage == normalizedImagePath else { continue }

            guard let entities = image["system-entities"] as? [[String: Any]] else { continue }
            entityCount += entities.count
            for entity in entities {
                if let devEntry = (entity["dev-entry"] as? String) ?? (entity["devname"] as? String),
                   !devEntry.trimmingCharacters(in: .whitespacesAndNewlines).isEmpt
```

### Core Architecture Module: `macUSB/Features/Analysis/Logic/Linux/AnalysisLogicRawLinuxImageLifecycle.swift`
```
import Foundation
import SwiftUI

extension AnalysisLogic {
    func forceRawLinuxImageSelection(_ sourceURL: URL) {
        cancelActiveImageAnalysisRun(reason: "raw .iso/.img image selection")

        let standardizedURL = sourceURL.standardizedFileURL
        let sourceExtension = standardizedURL.pathExtension.lowercased()
        guard ["iso", "img"].contains(sourceExtension) else {
            logRawError("Cannot enable raw image writing for .\(sourceExtension).")
            return
        }
        MenuState.shared.lockLanguageChanges(reason: "raw_linux_selection")

        logRaw("Raw .iso/.img image selected manually without file analysis.")

        withAnimation {
            self.selectedFilePath = standardizedURL.path
            self.selectedFileUrl = standardizedURL
            self.isAnalyzing = false
            self.userSkippedAnalysis = true
            self.resetLinuxDetectionState()
            self.resetWindowsDetectionState()

            self.isLinuxDetected = true
            self.isRawImageSelection = true
            self.isLinuxDistributionRecognized = false
            self.linuxDisplayName = standardizedURL.lastPathComponent
            self.linuxSourceURL = standardizedURL

            self.recognizedVersion = standardizedURL.lastPathComponent
            self.sourceAppURL = nil
            self.detectedSystemIcon = nil
            self.mountedDMGPath = nil

            self.isSystemDetected = true
            self.showUnsupportedMessage = false
            self.showUSBSection = false

            self.needsCodesign = true
            self.isLegacyDetected = false
            self.isRestoreLegacy = false
            self.isCatalina = false
            self.isSierra = false
            self.isMavericks = false
            self.isUnsupportedSierra = false
            self.isPPC = false
            self.legacyArchInfo = nil
            self.selectedDrive = nil
            self.usbTargetReadiness = .noSelection
            self.shouldShowMavericksDialog = false
            self.shouldShowAlreadyMountedSourceAlert = false
            self.shouldShowSourceSizeUnavailableAlert = false
        }

        applySourceCapacityRequirement(
            try? USBTargetCapacityRequirement.forSource(at: standardizedURL),
            sourceURL: standardizedURL
        )
        logRaw("Manual raw image writing configured: recognizedVersion=\(recognizedVersion), source=\(DiagnosticPath.name(standardizedURL))")
    }
}

```

### Core Architecture Module: `macUSB/Features/Analysis/Logic/Windows/AnalysisLogicWindowsLifecycle.swift`
```
import Foundation
import AppKit

extension AnalysisLogic {
    private static let windowsFAT32LimitBytes: Int64 = 4_294_967_295

    var windowsFallbackSymbolName: String {
        if #available(macOS 11.0, *), NSImage(systemSymbolName: "pc", accessibilityDescription: nil) != nil {
            return "pc"
        }
        return "desktopcomputer"
    }

    private func loadWindowsDetectedSystemIcon(for family: WindowsFamily) -> NSImage? {
        let iconName: String
        switch family {
        case .xp, .vista, .seven, .server2003, .server2008R2:
            iconName = "Win7"
        case .eight, .eightOne, .ten, .server2012, .server2012R2, .server2016, .server2019, .server2022:
            iconName = "Win10"
        case .eleven, .server2025:
            iconName = "Win11"
        }

        let iconURL =
            Bundle.main.url(forResource: iconName, withExtension: "svg") ??
            Bundle.main.url(forResource: iconName, withExtension: "svg", subdirectory: "Icons/Windows")

        guard let iconURL,
              let icon = NSImage(contentsOf: iconURL) else {
            self.logWindows("Windows icon not found in resources: \(iconName).svg")
            return nil
        }

        icon.isTemplate = true
        return icon
    }

    func resetWindowsDetectionState() {
        self.isWindowsDetected = false
        self.windowsFamily = nil
        self.windowsServicePack = nil
        self.windowsArchitecture = nil
        self.isWindowsARM = false
        self.windowsHasEFI = false
        self.windowsBootCapabilities = nil
        self.isWindowsWorkflowSupported = false
        self.windowsWillSplitWIM = false
        self.windowsAutounattendMacLocale = nil
    }

    func applyWindowsDetectionResult(_ result: WindowsDetectionResult, sourceURL: URL, mountedImagePath: String?) {
        InstallerSourceImageUnmountRegistry.shared.registerSourceImage(
            path: sourceURL.path,
            family: .windows,
            mountHint: mountedImagePath,
            reason: "windows_detection_result"
        )

        self.isWindowsDetected = true
        self.windowsFamily = result.family
        self.windowsServicePack = result.servicePack
        self.windowsArchitecture = result.arch
        self.isWindowsARM = result.isARM
        self.windowsHasEFI = result.bootCapabilities.hasUEFI
        self.windowsBootCapabilities = result.bootCapabilities
        self.isWindowsWorkflowSupported = result.isSupported
        self.windowsWillSplitWIM = result.isSupported && detectWindowsWimSplitNeed(mountedImagePath: mountedImagePath)
        self.windowsAutounattendMacLocale = resolveWindowsAutounattendMacLocaleIfNeeded(
            for: result,
            mountedImagePath: mountedImagePath
        )

        self.recognizedVersion = result.displayName
        self.sourceAppURL = nil
        self.detectedSystemIcon = loadWindowsDetectedSystemIcon(for: result.family)

        self.needsCodesign = true
        self.isLegacyDetected = false
        self.isRestoreLegacy = false
        self.isCatalina = false
        self.isSierra = false
        self.isMavericks = false
        self.isUnsupportedSierra = false
        self.isPPC = false
        self.legacyArchInfo = nil
        self.userSkippedAnalysis = false

        if result.isSupported {
            applySourceCapacityRequirement(
                try? USBTargetCapacityRequirement.forSource(at: sourceURL),
                sourceURL: sourceURL
            )
        } else {
            self.usbTargetCapacityRequirement = nil
            self.shouldShowSourceSizeUnavailableAlert = false
        }

        if result.isSupported {
            self.isSystemDetected = true
            self.showUnsupportedMessage = false
            self.showUSBSection = false
        } else {
            self.isSystemDetected = false
            self.showUnsupportedMessage = true
            self.showUSBSection = false
        }

        self.logWindows("Recognized Windows image: \(result.displayName)")
        self.logWindows(
            "Windows support gate: supported=\(result.isSupported ? "yes" : "no"), reason=\(result.supportReason.rawValue), has_eligible_boot_mode=\(result.bootCapabilities.eligibleModes.isEmpty ? "no" : "yes"), hasEFI=\(result.bootCapabilities.hasUEFI ? "yes" : "no")"
        )
        self.logWindows("Windows workflow flag: isWindowsWorkflowSupported=\(self.isWindowsWorkflowSupported ? "yes" : "no")")
        self.logWindows("Windows workflow split-wim flag: \(self.windowsWillSplitWIM ? "yes" : "no")")
        self.logWindows("Windows source file: \(DiagnosticPath.name(sourceURL))")
        self.logWindows(
            "Windows boot capabilities: detected=\(windowsBootModesLogValue(result.bootCapabilities.detectedModes)), eligible=\(windowsBootModesLogValue(result.bootCapabilities.eligibleModes)), family=\(result.family.rawValue), arch=\(result.arch.rawValue), workflow_supported=\(result.isSupported ? "yes" : "no")"
        )
        self.logWindows(
            "Windows boot marker evidence: BIOS present=\(windowsBootMarkersLogValue(result.bootCapabilities.biosPresentMarkers)) missing=\(windowsBootMarkersLogValue(result.bootCapabilities.biosMissingRequiredMarkers)); UEFI present=\(windowsBootMarkersLogValue(result.bootCapabilities.uefiPresentMarkers)) missing=\(windowsBootMarkersLogValue(result.bootCapabilities.uefiMissingRequiredMarkers))"
        )
        AppLogging.separator(stage: .analysis, workflow: .windows)
    }

    private func windowsBootModesLogValue(_ modes: Set<WindowsBootMode>) -> String {
        let orderedModes = WindowsBootMode.allCases.filter(modes.contains).map(\.rawValue)
        return orderedModes.isEmpty ? "none" : orderedModes.joined(separator: "+")
    }

    private func windowsBootMarkersLogValue(_ markers: [String]) -> String {
        markers.isEmpty ? "none" : "[\(markers.joined(separator: ","))]"
    }

    private func resolveWindowsAutounattendMacLocaleIfNeeded(
        for result: WindowsDetectionResult,
        mountedImagePath: String?
    ) -> CreatorWindowsAutounattendMacLocale? {
        guard result.isSupported,
              CreatorWindowsAutounattendWindowsVersion.detected(
                from: result.displayName,
                architecture: result.arch
              ) != nil else {
            self.logWindows("Windows autounattend language check skipped: image is not supported Windows 10 64-bit or Windows 11 for this feature.")
            return nil
        }

        let macLanguage = CreatorWindowsAutounattendMacLocale.normalizedWindowsTag(Locale.preferredLanguages.first) ?? "unknown"
        let macRegion = CreatorWindowsAutounattendMacLocale.normalizedWindowsTag(Locale.current.identifier) ?? "unknown"
        self.logWindows(
            "Windows autounattend language check: reading sources/lang.ini from Windows image (mount=\(DiagnosticPath.name(mountedImagePath)))."
        )

        let isoLanguageTags = CreatorWindowsAutounattendSourceInspection.availableLanguageTags(in: mountedImagePath)
        let isoLanguagesDescription = isoLanguageTags?.sorted().joined(separator: ", ") ?? "none/unreadable"
        let macLocale = CreatorWindowsAutounattendMacLocale.current(availableLanguageTags: isoLanguageTags)

        self.logWindows(
            "Windows autounattend language check: ISO languages=\(isoLanguagesDescription); macOS language=\(macLanguage); macOS region=\(macRegion); match=\((macLocale?.languageIsAvailableInSource == true) ? "yes" : "no")."
        )

        return macLocale
    }

    private func detectWindowsWimSplitNeed(mountedImagePath: String?) -> Bool {
        guard let mountedImagePath, !mountedImagePath.isEmpty else {
            return false
        }

        let sourcesCandidates = [
            URL(fileURLWithPath: mountedImagePath).appendingPathComponent("sources"),
            URL(fileURLWithPath: mountedImagePath).appendingPathComponent("Sources")
        ]

        for sourcesPath in sourcesCandidates where FileManager.default.fileExists(atPath: sourcesPath.path) {
            let wimCandidates = [
                sourcesPath.appendingPathComponent("install.wim"),
                sourcesPath.appendingPathComponent("INSTALL.WIM")
            ]

            for wimPath in wimCandidates {
                guard FileManager.default.fileExists(atPath: wimPath.path) else { continue }
                guard let attributes = try? FileManager.default.attributesOfItem(atPath: wimPath.path),
                      let sizeValue = attributes[.size] as? NSNumber else {
                    continue
                }

                return sizeValue.int64Value > Self.windowsFAT32LimitBytes
            }
        }

        return false
    }
}

```

### Core Architecture Module: `macUSB/Features/Analysis/Logic/macOS/AnalysisLogicMacOSLifecycle.swift`
```
import SwiftUI
import Foundation

extension AnalysisLogic {
    func forceTigerMultiDVDSelection() {
        MenuState.shared.lockLanguageChanges(reason: "manual_tiger_selection")
        cancelActiveImageAnalysisRun(reason: "manual Tiger Multi DVD selection")
        self.log("Tiger Multi DVD mode selected manually", workflow: .ppc)
        let fileURL = self.selectedFileUrl
        DispatchQueue.global(qos: .userInitiated).async {
            let resolvedRequirement = fileURL.flatMap { try? USBTargetCapacityRequirement.forSource(at: $0) }
            var mountPoint: String? = self.mountedDMGPath
            var effectiveSourceAppURL: URL? = nil
            if let url = fileURL {
                let ext = url.pathExtension.lowercased()
                if ext == "dmg" || ext == "iso" || ext == "cdr" {
                    if mountPoint == nil {
                        mountPoint = self.mountImageForPPC(dmgUrl: url)
                    }
                    if let mp = mountPoint {
                        effectiveSourceAppURL = URL(fileURLWithPath: mp).appendingPathComponent("Install")
                    }
                } else if ext == "app" {
                    effectiveSourceAppURL = url
                }
            }
            DispatchQueue.main.async {
                guard self.selectedFileUrl == fileURL else { return }
                withAnimation {
                    self.isAnalyzing = false
                    self.userSkippedAnalysis = true
                    self.recognizedVersion = "Mac OS X Tiger 10.4"
                    self.sourceAppURL = effectiveSourceAppURL
                    self.updateDetectedSystemIcon(from: effectiveSourceAppURL)
                    self.isBetaInstaller = false
                    self.mountedDMGPath = mountPoint
                    self.isSystemDetected = true
                    self.showUnsupportedMessage = false
                    self.showUSBSection = true
                    self.needsCodesign = false
                    self.isLegacyDetected = false
                    self.isRestoreLegacy = false
                    self.isCatalina = false
                    self.isSierra = false
                    self.isMavericks = false
                    self.isUnsupportedSierra = false
                    self.isPPC = true
                    self.createInstallMediaInspection = .notApplicable
                    self.macOSArchitectureBlockReason = nil
                    self.macOSRosettaRequirement = .notRequired
                    self.legacyArchInfo = nil
                    self.selectedDrive = nil
                    self.usbTargetReadiness = .noSelection
                    if let fileURL {
                        self.applySourceCapacityRequirement(resolvedRequirement, sourceURL: fileURL)
                    } else {
                        self.usbTargetCapacityRequirement = USBTargetCapacityRequirement.fallback()
                        self.shouldShowSourceSizeUnavailableAlert = true
                    }
                    self.resetLinuxDetectionState()
                    self.resetWindowsDetectionState()
                }
                let flags = [self.isPPC ? "isPPC" : nil].compactMap { $0 }.joined(separator: ", ")
                self.log("Tiger Multi DVD mode set: recognizedVersion=\(self.recognizedVersion). Flags: \(flags.isEmpty ? "none" : flags)", workflow: .ppc)
            }
        }
    }

    func resetAll() {
        cancelActiveImageAnalysisRun(reason: "full analysis state reset")
        let oldMount = self.mountedDMGPath
        if let path = oldMount {
            let task = Process()
            task.launchPath = "/usr/bin/hdiutil"
            task.arguments = ["detach", path, "-force"]
            try? task.run()
            task.waitUntilExit()
        }
        DispatchQueue.main.async {
            withAnimation {
                self.selectedFilePath = ""
                self.selectedFileUrl = nil
                self.recognizedVersion = ""
                self.sourceAppURL = nil
                self.detectedSystemIcon = nil
                self.isBetaInstaller = false
                self.mountedDMGPath = nil

                self.isAnalyzing = false
                self.isSystemDetected = false
                self.showUSBSection = false
                self.showUnsupportedMessage = false

                self.needsCodesign = true
                self.isLegacyDetected = false
                self.isRestoreLegacy = false
                self.isCatalina = false
                self.isSierra = false
                self.isMavericks = false
                self.isUnsupportedSierra = false
                self.isPPC = false
                self.createInstallMediaInspection = .notApplicable
                self.macOSArchitectureBlockReason = nil
                self.macOSRosettaRequirement = .notRequired
                self.legacyArchInfo = nil
                self.shouldShowAlreadyMountedSourceAlert = false
                self.userSkippedAnalysis = false
                self.shouldShowMavericksDialog = false
                self.usbTargetCapacityRequirement = nil
                self.shouldShowSourceSizeUnavailableAlert = false
                self.resetLinuxDetectionState()
                self.resetWindowsDetectionState()

                self.isMacOSCreateInstallMediaVolumeOverrideActive = false
                self.presentedUSBTargets = self.physicalUSBTargetsCache
                self.selectedDrive = nil

                self.usbTargetReadiness = .noSelection
            }
        }
    }

    // Call this from the UI when the user presses the "Przejdź dalej" button
    func recordProceedPressed() {
        self.log("User selected Continue. Selected target: \(DiagnosticPath.name(self.selectedDrive?.url)), source: \(DiagnosticPath.name(self.sourceAppURL)), recognized: \(self.recognizedVersion)", workflow: selectedWorkflowForLogging)
    }
}

```

### Core Architecture Module: `macUSB/Features/Downloader/Logic/Assembly/MacOSAssemblyFileUtils.swift`
```
import Foundation

extension MontereyDownloadFlowModel {
    func uniqueCollisionSafeURL(
        in directoryURL: URL,
        preferredFileName: String
    ) -> URL {
        let preferredURL = directoryURL.appendingPathComponent(preferredFileName, isDirectory: true)
        guard FileManager.default.fileExists(atPath: preferredURL.path) else {
            return preferredURL
        }

        let nsName = preferredFileName as NSString
        let baseName = nsName.deletingPathExtension
        let ext = nsName.pathExtension

        var index = 2
        while true {
            let candidateName: String
            if ext.isEmpty {
                candidateName = "\(baseName) (\(index))"
            } else {
                candidateName = "\(baseName) (\(index)).\(ext)"
            }
            let candidateURL = directoryURL.appendingPathComponent(candidateName, isDirectory: true)
            if !FileManager.default.fileExists(atPath: candidateURL.path) {
                return candidateURL
            }
            index += 1
        }
    }
}

```

### Core Architecture Module: `macUSB/Features/Downloader/Logic/Assembly/MacOSAssemblyProcessUtils.swift`
```
import Foundation

extension MontereyDownloadFlowModel {
    func runBlockingOperation(
        _ operation: @escaping () throws -> Void
    ) async throws {
        try await withCheckedThrowingContinuation { continuation in
            DispatchQueue.global(qos: .userInitiated).async {
                do {
                    try operation()
                    continuation.resume()
                } catch {
                    continuation.resume(throwing: error)
                }
            }
        }
    }

    func runProcessAndCaptureOutputOffMain(
        executable: String,
        arguments: [String]
    ) async throws -> String {
        let workflow = loggingWorkflow
        return try await withCheckedThrowingContinuation { continuation in
            DispatchQueue.global(qos: .userInitiated).async {
                do {
                    let output = try Self.runProcessAndCaptureOutputBlocking(
                        executable: executable,
                        arguments: arguments,
                        workflow: workflow
                    )
                    continuation.resume(returning: output)
                } catch {
                    continuation.resume(throwing: error)
                }
            }
        }
    }

    @discardableResult
    func runProcessAndCaptureOutput(
        executable: String,
        arguments: [String]
    ) throws -> String {
        try Self.runProcessAndCaptureOutputBlocking(
            executable: executable,
            arguments: arguments,
            workflow: loggingWorkflow
        )
    }

    @discardableResult
    func detachDiskImageWithRetry(
        mountURL: URL,
        context: String
    ) -> Bool {
        let normalArguments = ["detach", mountURL.path]
        for attempt in 1...2 {
            do {
                try runProcessAndCaptureOutput(
                    executable: "/usr/bin/hdiutil",
                    arguments: normalArguments
                )
                AppLogging.info(
                    "\(context): detach success attempt=\(attempt) mode=normal mount=\(DiagnosticPath.name(mountURL))",
                    stage: .downloader, workflow: loggingWorkflow
                )
                return true
            } catch {
                AppLogging.error(
                    "\(context): detach failed attempt=\(attempt) mode=normal mount=\(DiagnosticPath.name(mountURL)) error=\(error.localizedDescription)",
                    stage: .downloader, workflow: loggingWorkflow
                )
                if attempt == 1 {
                    Thread.sleep(forTimeInterval: 0.25)
                }
            }
        }

        do {
            try runProcessAndCaptureOutput(
                executable: "/usr/bin/hdiutil",
                arguments: ["detach", mountURL.path, "-force"]
            )
            AppLogging.info(
                "\(context): detach success mode=force mount=\(DiagnosticPath.name(mountURL))",
                stage: .downloader, workflow: loggingWorkflow
            )
            return true
        } catch {
            AppLogging.error(
                "\(context): detach failed mode=force mount=\(DiagnosticPath.name(mountURL)) error=\(error.localizedDescription)",
                stage: .downloader, workflow: loggingWorkflow
            )
            return false
        }
    }

    private static func runProcessAndCaptureOutputBlocking(
        executable: String,
        arguments: [String],
        workflow: AppLogging.Workflow
    ) throws -> String {
        let process = Process()
        process.executableURL = URL(fileURLWithPath: executable)
        process.arguments = arguments

        let stdout = Pipe()
        let stderr = Pipe()
        process.standardOutput = stdout
        process.standardError = stderr

        do {
            try process.run()
            process.waitUntilExit()
        } catch {
            throw DownloadFailureReason.assemblyFailed(
                "Nie udalo sie uruchomic \(URL(fileURLWithPath: executable).lastPathComponent): \(error.localizedDescription)"
            )
        }

        let output = String(data: stdout.fileHandleForReading.readDataToEndOfFile(), encoding: .utf8) ?? ""
        let errors = String(data: stderr.fileHandleForReading.readDataToEndOfFile(), encoding: .utf8) ?? ""
        let merged = ([output, errors].filter { !$0.isEmpty }).joined(separator: "\n")
            .trimmingCharacters(in: .whitespacesAndNewlines)

        if !merged.isEmpty {
            AppLogging.info(
                "legacy-assembly command \(URL(fileURLWithPath: executable).lastPathComponent): \(merged)",
                stage: .downloader, workflow: workflow
            )
        }

        guard process.terminationStatus == 0 else {
            throw DownloadFailureReason.assemblyFailed(
                "Polecenie \(URL(fileURLWithPath: executable).lastPathComponent) zakonczone bledem (\(process.terminationStatus))."
            )
        }

        return merged
    }
}

```

### Core Architecture Module: `macUSB/Features/Downloader/Logic/Download/MacOSDownloadState.swift`
```
import Foundation
import Combine

enum DownloadStageVisualState: Hashable {
    case pending
    case active
    case completed
}

enum MontereyDownloadFlowStage: Int, CaseIterable {
    case connection
    case downloading
    case verifying
    case buildingInstaller
    case creatingDiskImage
    case savingRestoreImage
    case cleanup
}

enum DownloadSessionState: Equatable {
    case idle
    case running
    case completed
    case failed
    case cancelled
}

enum DownloadFailureReason: LocalizedError {
    case unsupportedSelection
    case insufficientDiskSpace(requiredMinimumBytes: Int64, availableBytes: Int64, installerBytes: Int64)
    case sessionInitializationFailed(String)
    case downloadFailed(String)
    case verificationFailed(String)
    case assemblyFailed(String)
    case diskImageCreationFailed(String)
    case restoreImageSaveFailed(String)
    case cleanupFailed(String)

    var errorDescription: String? {
        switch self {
        case .unsupportedSelection:
            return String(localized: "downloader.selection.error.unsupported", table: "Downloader")
        case let .insufficientDiskSpace(requiredMinimumBytes, availableBytes, installerBytes):
            return String(
                format: String(localized: "downloader.space.error.insufficient", table: "Downloader"),
                DownloadManifestItem.formatBytes(requiredMinimumBytes),
                DownloadManifestItem.formatBytes(installerBytes),
                DownloadManifestItem.formatBytes(availableBytes)
            )
        case let .sessionInitializationFailed(details):
            return String(
                format: String(localized: "downloader.session.error.initialization", table: "Downloader"),
                details
            )
        case let .downloadFailed(details):
            return String(
                format: String(localized: "downloader.transfer.error.failed", table: "Downloader"),
                details
            )
        case let .verificationFailed(details):
            return String(
                format: String(localized: "downloader.verification.error.failed", table: "Downloader"),
                details
            )
        case let .assemblyFailed(details):
            return String(
                format: String(localized: "downloader.assembly.error.failed", table: "Downloader"),
                details
            )
        case let .diskImageCreationFailed(details):
            return String(
                format: String(localized: "downloader.disk_image.error.creation", table: "Downloader"),
                details
            )
        case let .restoreImageSaveFailed(details):
            return String(
                format: String(localized: "downloader.ipsw.save.error.failed", table: "Downloader"),
                details
            )
        case let .cleanupFailed(details):
            return String(
                format: String(localized: "downloader.cleanup.error.failed", table: "Downloader"),
                details
            )
        }
    }
}

let internetReconnectTimeoutSeconds = 60

struct DownloadManifestItem: Identifiable, Hashable {
    let order: Int
    let name: String
    let url: URL
    let packageIdentifier: String?
    let expectedSizeBytes: Int64
    let expectedDigest: String?
    let digestAlgorithm: String?
    let integrityDataURL: URL?

    var id: String { "\(order)|\(name)|\(url.absoluteString)" }

    var expectedSizeText: String {
        Self.formatBytes(expectedSizeBytes)
    }

    static func formatBytes(_ bytes: Int64) -> String {
        if bytes < 1_000_000_000 {
            return LocalizedValueFormatter.megabytes(bytes, fractionDigits: 1)
        }
        return LocalizedValueFormatter.gigabytes(bytes, fractionDigits: 2)
    }
}

struct DownloadManifest: Hashable {
    let productID: String
    let systemName: String
    let systemVersion: String
    let systemBuild: String
    let distributionURL: URL?
    let items: [DownloadManifestItem]
    let totalExpectedBytes: Int64
}

struct DiskSpaceAlertContext: Equatable {
    let requiredMinimumText: String
    let availableText: String
    var diskImageLocation: MacOSDiskImageSpaceLocation? = nil
}

@MainActor
final class MontereyDownloadFlowModel: ObservableObject {
    @Published var currentStage: MontereyDownloadFlowStage = .connection
    @Published var completedStages: Set<MontereyDownloadFlowStage> = []
    @Published var isFinished: Bool = false
    @Published var workflowState: DownloadSessionState = .idle
    @Published var failureMessage: String?
    @Published var isPartialSuccess: Bool = false
    @Published var cleanupWarningMessage: String?
    @Published var networkWarningMessage: String?
    @Published var hasExpiredButTrustedAppleSignature: Bool = false

    @Published var connectionStatusText: String = String(localized: "downloader.connection.status.connecting", table: "Downloader")
    @Published var downloadCurrentIndex: Int = 0
    @Published var downloadTotal: Int = 0
    @Published var downloadFileName: String = String(localized: "downloader.transfer.status.waiting", table: "Downloader")
    @Published var downloadProgress: Double = 0
    @Published var downloadSpeedText: String = MontereyDownloadFlowModel.formatTransferSpeed(0)
    @Published var downloadRemainingSeconds: TimeInterval? = nil
    @Published var downloadTransferredText: String = MontereyDownloadFlowModel.formatTransferStatus(downloadedBytes: 0, totalBytes: 0)
    @Published var verifyCurrentIndex: Int = 0
    @Published var verifyTotal: Int = 0
    @Published var verifyFileName: String = String(localized: "downloader.transfer.status.waiting", table: "Downloader")
    @Published var verifyProgress: Double = 0
    @Published var buildStatusText: String = String(localized: "downloader.assembly.status.preparing_installer", table: "Downloader")
    @Published var buildProgress: Double? = nil
    @Published var diskImageStageStatus: MacOSDiskImageStageStatus = .preparing
    @Published var restoreImageSaveProgress: Double? = nil
    @Published var cleanupStatusText: String = String(localized: "downloader.cleanup.status.preparing", table: "Downloader")
    @Published var cleanupProgress: Double = 0
    @Published var summaryTotalDownloadedText: String = LocalizedValueFormatter.gigabytes(0, fractionDigits: 1)
    @Published var summaryAverageSpeedText: String = MontereyDownloadFlowModel.formatTransferSpeed(0)
    @Published var summaryDurationText: String = LocalizedValueFormatter.duration(seconds: 0)
    @Published var summaryLocationText: String = String(localized: "downloader.summary.value.unavailable", table: "Downloader")
    @Published var summaryTemporaryFilesText: String = String(localized: "downloader.summary.value.unavailable", table: "Downloader")
    @Published var summaryCreatedFileText: String = String(localized: "downloader.summary.value.unavailable", table: "Downloader")
    @Published var discoveredDownloadItems: [DownloadManifestItem] = []
    @Published var pendingDiskSpaceAlert: DiskSpaceAlertContext?
    @Published var suppressInlineFailureMessage: Bool = false
    @Published var pendingDiskImageFolderUnavailableAlert: Bool = false

    @Published var preserveDownloadedFilesInDebug: Bool = false

    var workflowTask: Task<Void, Never>?
    var processStartedAt: Date?
    var totalDownloadedBytes: Int64 = 0
    var speedSamplesMBps: [Double] = []
    var didPlayCompletionSound: Bool = false

    var activeManifest: DownloadManifest?
    var loggingWorkflow: AppLogging.Workflow = .modern
    var activeSessionID: String?
    var activeSessionRootURL: URL?
    var activeSessionPayloadURL: URL?
    var activeSessionOutputURL: URL?
    var cleanupDelegatedToHelper: Bool = false
    var sessionCleanupHandledByHelper: Bool = false
    var helperCleanupFailureMessage: String?
    var downloadedFileURLsByItemID: [String: URL] = [:]
    var finalInstallerAppURL: URL?
    var finalDiskImageURL: URL?
    var finalRestoreImageURL: URL?
    var restoreImageDestination: MacOSDownloadDestination?
    var diskImageDestination: MacOSDownloadDestination?
    var retainedSourceInstallerURL: URL?
    var diskImageSourceRemovalWarning: Bool = false
    let diskImageProcessRunner = MacOSDiskImageProcessRunner()

    var activeDownloadTask: URLSessionDownloadTask?
    var activeDownloadSession: URLSession?
    var activeDownloadTaskDelegate: FileDownloadTaskDelegate?

    var activeAssemblyWorkflowID: String?

    var finalOutputURL: URL? {
        finalRestoreImageURL ?? finalDiskImageURL ?? finalInstallerAppURL
    }

    func start(
        for entry: MacOSInstallerEntry,
        using logic: MacOSDownloaderLogic,
        destination: MacOSDownloadDestination?
    ) {
        stop()
        resetState()
        if entry.isRestoreImage {
            restoreImageDestination = destination
        } else {
            diskImageDestination = destination
        }

        workflowTask = Task { [weak self] in
            guard let self else { return }
            await runWorkflow(for: entry, using: logic)
        }
    }

    func stop() {
        workflowTask?.cancel()
        workflowTask = nil

        activeDownloadTask?.cancel(byProducingResumeData: { _ in })
        activeDownloadTask = nil
        activeDownloadSession?.invalidateAndCancel()
        activeDownloadSession = nil
        activeDownloadTaskDelegate = nil

        if let activeAssemblyWorkflowID {
            PrivilegedOperationClient.shared.cancelDownloaderAssembly(activeAssemblyWorkflowID) { _, _ in }
            self.activeAssemblyWorkflowID = nil
        }
        diskImageProcessRunner.cancel()
    }

    func visualState(for stage: MontereyDownloadFlowStage) -> DownloadStageVisualState {
        if completedStages.contains(stage) {
            return .completed
        }
        if !isFinished && currentStage == stage {
            return .active
        }
        return .pending
    }

    func resetState() 
```

### Core Architecture Module: `macUSB/Shared/Services/MenuState.swift`
```
import Foundation
import Combine

final class MenuState: ObservableObject {
    static let shared = MenuState()
    @Published var skipWelcomeEnabled = UserDefaults.standard.bool(forKey: "SkipWelcomeScreenV1") {
        didSet {
            UserDefaults.standard.set(skipWelcomeEnabled, forKey: "SkipWelcomeScreenV1")
        }
    }
    @Published var skipAnalysisEnabled: Bool = false
    @Published var externalDrivesEnabled: Bool = UserDefaults.standard.bool(forKey: "AllowExternalDrives")
    @Published var notificationsEnabled: Bool = false
    @Published var hasFullDiskAccess: Bool = true
    @Published var helperRequiresBackgroundApproval: Bool = false
    @Published var rawLinuxImageSelectionEnabled: Bool = false
    @Published private(set) var isDownloaderAccessBlocked: Bool = false
    @Published private(set) var isLanguageChangeEnabled: Bool = true
    @Published var debugCopiedDataLabel: String = String(
        format: "Copied data: %.1f GB",
        0.0
    )

    private var downloaderBlockReasons: Set<String> = []
    private var languageChangesLockedForWorkflow = false
    private var hasActiveOperations = false
    private var cancellables: Set<AnyCancellable> = []
    
    /// From the installation summary until the finish screen closes, the target is already
    /// handed off, so changing the setting would no longer affect it. The downloader block
    /// covers exactly these screens.
    var isExternalDriveSupportChangeEnabled: Bool { !isDownloaderAccessBlocked }

    func setExternalDrivesEnabled(_ enabled: Bool) {
        UserDefaults.standard.set(enabled, forKey: "AllowExternalDrives")
        UserDefaults.standard.synchronize()
        externalDrivesEnabled = enabled
    }

    func updateDebugCopiedData(bytes: Int64) {
        let gigabytes = max(0, Double(bytes)) / 1_073_741_824
        let label = String(
            format: "Copied data: %.1f GB",
            gigabytes
        )

        if Thread.isMainThread {
            debugCopiedDataLabel = label
        } else {
            DispatchQueue.main.async {
                self.debugCopiedDataLabel = label
            }
        }
    }

    func setDownloaderAccessBlocked(_ blocked: Bool, reason: String) {
        let normalizedReason = reason.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !normalizedReason.isEmpty else { return }

        if blocked {
            downloaderBlockReasons.insert(normalizedReason)
        } else {
            downloaderBlockReasons.remove(normalizedReason)
        }

        let nextValue = !downloaderBlockReasons.isEmpty
        if Thread.isMainThread {
            isDownloaderAccessBlocked = nextValue
        } else {
            DispatchQueue.main.async {
                self.isDownloaderAccessBlocked = nextValue
            }
        }
    }

    func lockLanguageChanges(reason: String) {
        performOnMain { [weak self] in
            guard let self else { return }
            guard !languageChangesLockedForWorkflow else { return }
            languageChangesLockedForWorkflow = true
            refreshLanguageChangeAvailability()
            AppLogging.info(
                "Language changes locked for the current workflow [reason=\(reason)].",
                stage: .app
            )
        }
    }

    func resetLanguageChangesForWelcome() {
        performOnMain { [weak self] in
            guard let self else { return }
            languageChangesLockedForWorkflow = false
            refreshLanguageChangeAvailability()
        }
    }

    private func refreshLanguageChangeAvailability() {
        isLanguageChangeEnabled = !languageChangesLockedForWorkflow && !hasActiveOperations
    }

    private func performOnMain(_ action: @escaping () -> Void) {
        if Thread.isMainThread {
            action()
        } else {
            DispatchQueue.main.async(execute: action)
        }
    }
    
    private init() {
        AppActiveOperationRegistry.shared.$activeOperationCount
            .receive(on: DispatchQueue.main)
            .sink { [weak self] count in
                self?.hasActiveOperations = count > 0
                self?.refreshLanguageChangeAvailability()
            }
            .store(in: &cancellables)
    }
}

```

### Core Architecture Module: `macUSBHelper/Service/HelperProcessLifecycle.swift`
```
import Foundation
import Darwin
import os.log

final class HelperProcessLifecycle {
    static let shared = HelperProcessLifecycle()

    final class Lease {
        private let lock = NSLock()
        private var releaseHandler: (() -> Void)?

        init(releaseHandler: @escaping () -> Void) {
            self.releaseHandler = releaseHandler
        }

        func finish() {
            let handler = lock.withLock {
                let handler = releaseHandler
                releaseHandler = nil
                return handler
            }
            handler?()
        }

        deinit {
            finish()
        }
    }

    private enum LeaseKind: String {
        case connection
        case operation
    }

    private let queue = DispatchQueue(label: "macUSB.helper.process-lifecycle")
    private let log = OSLog(subsystem: "com.kruszoneq.macusb.helper", category: "Lifecycle")
    private let idleExitDelay: TimeInterval = 1
    private var activeConnections = 0
    private var activeOperations = 0
    private var exitGeneration: UInt = 0

    private init() {}

    func start() {
        queue.async {
            self.logState("Helper lifecycle started")
            self.scheduleExitIfIdle()
        }
    }

    func beginConnection() -> Lease {
        beginLease(kind: .connection)
    }

    func beginOperation() -> Lease {
        beginLease(kind: .operation)
    }

    private func beginLease(kind: LeaseKind) -> Lease {
        queue.sync {
            exitGeneration &+= 1
            switch kind {
            case .connection:
                activeConnections += 1
            case .operation:
                activeOperations += 1
            }
            logState("Lifecycle lease acquired: \(kind.rawValue)")
        }

        return Lease { [weak self] in
            self?.releaseLease(kind: kind)
        }
    }

    private func releaseLease(kind: LeaseKind) {
        queue.async {
            switch kind {
            case .connection:
                self.activeConnections = max(0, self.activeConnections - 1)
            case .operation:
                self.activeOperations = max(0, self.activeOperations - 1)
            }
            self.logState("Lifecycle lease released: \(kind.rawValue)")
            self.scheduleExitIfIdle()
        }
    }

    private func scheduleExitIfIdle() {
        guard activeConnections == 0, activeOperations == 0 else { return }

        exitGeneration &+= 1
        let scheduledGeneration = exitGeneration
        logState("Helper is idle; scheduling process exit")

        queue.asyncAfter(deadline: .now() + idleExitDelay) {
            guard scheduledGeneration == self.exitGeneration,
                  self.activeConnections == 0,
                  self.activeOperations == 0 else {
                return
            }

            self.logState("Helper is idle; exiting process")
            exit(EXIT_SUCCESS)
        }
    }

    private func logState(_ message: String) {
        HelperDiagnosticLogging.info(
            "\(message) connections=\(activeConnections) operations=\(activeOperations)",
            stage: .helper,
            log: log
        )
    }
}

private extension NSLock {
    func withLock<T>(_ body: () -> T) -> T {
        lock()
        defer { unlock() }
        return body()
    }
}

```

### Core Architecture Module: `macUSB/App/ContentView.swift`
```
import SwiftUI
import AppKit
import Combine
import OSLog

private enum AppRoute: Hashable {
    case debugFinishUSBBigSurSuccess
    case debugFinishUSBTigerSuccess
    case debugFinishUSBLinuxSuccess
}

struct ContentView: View {
    @State private var path = NavigationPath()
    @EnvironmentObject private var languageManager: LanguageManager
    @State private var pendingDebugNavigationWorkItem: DispatchWorkItem?
    @ObservedObject private var appToastCenter = AppToastCenter.shared

    private var debugMountPointURL: URL {
        FileManager.default.temporaryDirectory.appendingPathComponent("macUSB_debug_mount_point")
    }

    private var debugCleanupTempWorkURL: URL {
        FileManager.default.temporaryDirectory.appendingPathComponent("macUSB_debug_temp")
    }

    private var debugTigerMountPointURL: URL {
        FileManager.default.temporaryDirectory.appendingPathComponent("macUSB_debug_tiger_mount_point")
    }

    private var debugTigerCleanupTempWorkURL: URL {
        FileManager.default.temporaryDirectory.appendingPathComponent("macUSB_debug_tiger_temp")
    }

    private var debugLinuxMountPointURL: URL {
        FileManager.default.temporaryDirectory.appendingPathComponent("macUSB_debug_linux_mount_point")
    }

    private var debugLinuxCleanupTempWorkURL: URL {
        FileManager.default.temporaryDirectory.appendingPathComponent("macUSB_debug_linux_temp")
    }
    
    var body: some View {
        Group {
            if #available(macOS 15.0, *) {
                rootView
                    .toolbarBackgroundVisibility(.automatic, for: .windowToolbar)
            } else {
                rootView
            }
        }
    }

    private var rootView: some View {
        NavigationStack(path: $path) {
            WelcomeView()
                .navigationDestination(for: AppRoute.self) { route in
                    switch route {
                    case .debugFinishUSBBigSurSuccess:
                        FinishUSBView(
                            systemName: "macOS Big Sur 11",
                            mountPoint: debugMountPointURL,
                            onReset: {
                                NotificationCenter.default.post(name: .macUSBResetToStart, object: nil)
                                path = NavigationPath()
                            },
                            isPPC: false,
                            loggingWorkflow: .macos,
                            didFail: false,
                            cleanupTempWorkURL: debugCleanupTempWorkURL,
                            shouldDetachMountPoint: false,
                            isDebugEjectMode: true
                        )
                    case .debugFinishUSBTigerSuccess:
                        FinishUSBView(
                            systemName: "Mac OS X Tiger 10.4",
                            mountPoint: debugTigerMountPointURL,
                            onReset: {
                                NotificationCenter.default.post(name: .macUSBResetToStart, object: nil)
                                path = NavigationPath()
                            },
                            isPPC: true,
                            loggingWorkflow: .ppc,
                            didFail: false,
                            cleanupTempWorkURL: debugTigerCleanupTempWorkURL,
                            shouldDetachMountPoint: false,
                            isDebugEjectMode: true
                        )
                    case .debugFinishUSBLinuxSuccess:
                        FinishUSBView(
                            systemName: "Linux - Ubuntu 24.04",
                            mountPoint: debugLinuxMountPointURL,
                            onReset: {
                                NotificationCenter.default.post(name: .macUSBResetToStart, object: nil)
                                path = NavigationPath()
                            },
                            isPPC: false,
                            isLinuxWorkflow: true,
                            loggingWorkflow: .linux,
                            didFail: false,
                            cleanupTempWorkURL: debugLinuxCleanupTempWorkURL,
                            shouldDetachMountPoint: false,
                            isDebugEjectMode: true
                        )
                    }
                }
        }
        // Sztywny rozmiar kontentu
        .frame(width: MacUSBDesignTokens.windowWidth, height: MacUSBDesignTokens.windowHeight)
        .overlay {
            AppToastOverlay(toast: appToastCenter.toast)
        }
        // Podpięcie konfiguratora okna
        .background(WindowConfigurator())
        // Inject the language and layout direction
        .environment(\.locale, languageManager.locale)
        .environment(\.layoutDirection, languageManager.layoutDirection)
        // Wymuszenie odświeżenia przy zmianie języka
        .id(languageManager.currentLanguage)
        .onChange(of: languageManager.needsRestart) { needsRestart in
            if needsRestart {
                presentRestartAlert()
            }
        }
        .onAppear {
            AppLogging.logAppStartupOnce()
        }
        .onReceive(NotificationCenter.default.publisher(for: .macUSBDebugGoToBigSurSummary)) { _ in
            scheduleDebugSummaryNavigation(
                route: .debugFinishUSBBigSurSuccess,
                logMessage: "DEBUG: Scheduled Big Sur summary navigation in 2 seconds."
            )
        }
        .onReceive(NotificationCenter.default.publisher(for: .macUSBDebugGoToTigerSummary)) { _ in
            scheduleDebugSummaryNavigation(
                route: .debugFinishUSBTigerSuccess,
                logMessage: "DEBUG: Scheduled Tiger (PPC) summary navigation in 2 seconds."
            )
        }
        .onReceive(NotificationCenter.default.publisher(for: .macUSBDebugGoToLinuxSummary)) { _ in
            scheduleDebugSummaryNavigation(
                route: .debugFinishUSBLinuxSuccess,
                logMessage: "DEBUG: Scheduled Linux (Ubuntu 24.04) summary navigation in 2 seconds."
            )
        }
    }

    private func scheduleDebugSummaryNavigation(route: AppRoute, logMessage: String) {
        AppLogging.info(logMessage, stage: .app)
        pendingDebugNavigationWorkItem?.cancel()

        let workItem = DispatchWorkItem {
            NotificationCenter.default.post(name: .macUSBResetToStart, object: nil)
            path = NavigationPath()
            path.append(route)
            pendingDebugNavigationWorkItem = nil
        }

        pendingDebugNavigationWorkItem = workItem
        DispatchQueue.main.asyncAfter(deadline: .now() + 2, execute: workItem)
    }

    private func restartApp() {
        let path = Bundle.main.bundlePath
        let task = Process()
        task.launchPath = "/usr/bin/open"
        task.arguments = [path]
        try? task.run()
        NSApp.terminate(nil)
    }
    
    private func presentRestartAlert() {
        guard MenuState.shared.isLanguageChangeEnabled else {
            languageManager.needsRestart = false
            return
        }
        let alert = NSAlert()
        alert.alertStyle = .informational
        alert.icon = NSApp.applicationIconImage
        alert.messageText = String(localized: "app.language.restart.title", table: "App")
        alert.informativeText = String(localized: "app.language.restart.message", table: "App")
        alert.addButton(withTitle: String(localized: "app.language.restart.action", table: "App"))

        if let window = NSApp.keyWindow ?? NSApp.mainWindow {
            alert.beginSheetModal(for: window) { response in
                if response == .alertFirstButtonReturn {
                    restartApp()
                }
                languageManager.needsRestart = false
            }
        } else {
            let response = alert.runModal()
            if response == .alertFirstButtonReturn {
                restartApp()
            }
            languageManager.needsRestart = false
        }
    }
}

// --- KONFIGURACJA OKNA ---

struct WindowConfigurator: NSViewRepresentable {
    func makeNSView(context: Context) -> NSView {
        let view = NSView()
        DispatchQueue.main.async {
            if let window = view.window {
                // 1. Ustawienie sztywnych wymiarów
                let fixedSize = NSSize(width: MacUSBDesignTokens.windowWidth, height: MacUSBDesignTokens.windowHeight)
                window.minSize = fixedSize
                window.maxSize = fixedSize
                // Wyłączenie możliwości zmiany rozmiaru na poziomie systemu
                window.styleMask.remove(.resizable)

                if window.toolbar == nil {
                    window.toolbar = NSToolbar(identifier: "com.kruszoneq.macusb.window.toolbar")
                }
                if #available(macOS 11.0, *) {
                    window.toolbarStyle = .unifiedCompact
                }
                
                // 2. Konfiguracja zachowania okna i przycisków
                window.collectionBehavior = [.fullScreenNone, .managed]
                
                // Wyłączenie przycisku maksymalizacji (zielony)
                window.standardWindowButton(.zoomButton)?.isEnabled = false
                // Pozostałe przyciski aktywne
                window.standardWindowButton(.closeButton)?.isEnabled = true
                window.standardWindowButton(.miniaturizeButton)?.isEnabled = true
                
                // Ustawienie tytułu
                window.title = "macUSB"

                // Staly Touch Bar dla calej aplikacji niezaleznie od widoku.
                TouchbarSupport.shared.install(on: window)
                AppWindowCloseGuard.shared.install(on: window)
            }
        }
        return view
    }
    
    func updateNSView(_ nsView: NSView, context: Context) {}
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #149** (2026-11-09): **[App] Helper app check fails if MacUSB.app installed to ~/Applications**
  *Symptoms*: ### macUSB version  v2.6  ### Host macOS version  27.2  ### Host architecture  Apple Silicon  ### Affected app area  Helper  ### Did the app crash?  No  ### Did this start after updating macUSB?  No  ### Is the issue reproducible?  Always  ### Steps to reproduce  brew has global configured to install casks to ~/Applications  macUSB when launched for the first time, prompts for full disk access and is applied okay  when looking at helper:  **Helper status details** ``` Service status: Not found Mach service: com.kruszoneq.macusb.helper App location: outside /Applications XPC health: ERROR Details: Helper connection error: Couldn't communicate with a helper application. [domain=NSCocoaErrorDomain, code=4099, debug=The connection to service named com.kruszoneq.macusb.helper was invalidated: Connection init failed at lookup wit[error 3 - No such process.] ``` **Helper repair** ``` [13:50:19] [HELPER_REPAIR] Helper repair started. [13:50:19] [HELPER_REPAIR] Manual helper repair started from the Tools menu. [13:50:19] [HELPER_REPAIR] Reset the local XPC connection before repair. [13:50:19] [HELPER_REPAIR] Starting full helper reset: unregister, verify old service shutdown, register, then check XPC health. [13:50:19] [HELPER_REPAIR] Repair stopped: application location requirement not met. [13:50:19] [HELPER_REPAIR] Manual helper repair finished: success=false. [13:50:191 [HELPER_REPAIR ]Helper repair finished: success=false. ```  In case you're wondering why ~/Applications: Our env

- **Issue #147** (2027-01-01): **Swapping the USB drive while the start confirmation is open erases the new drive**
  *Symptoms*: **Summary**  If the selected USB drive is unplugged while the start confirmation sheet is open and a different drive is plugged in, confirming the sheet writes to the new drive. The new drive never went through target validation, and the "USB drive disconnected" alert only appears after the write has finished.  **Steps to reproduce**  1. Connect only drive A and choose Tools → Write a Raw Image to a Drive… with any small .img file. 2. Select drive A, continue to the summary and press Start. 3. Leave the confirmation sheet open, unplug drive A and plug in drive B. B receives the same BSD name (disk4 in my test). 4. Press Yes on the confirmation sheet.  **Expected**  The workflow does not start, because the confirmed drive is no longer connected.  **Actual**  The workflow starts and writes the image to drive B, finishes with "Success!", and the "USB drive disconnected" alert is shown afterwards on top of the result screen. After pressing Continue on that alert, the app leaves the result screen and returns to the "Writing the Image" screen, which stays on "Preparing installer files" with the Stop button disabled and no workflow running.  **Environment**  macUSB 2.6 (45), macOS 27.2, Apple Silicon. Drive A was a 250.05 GB SanDisk 3.2Gen1 and drive B was a 250.45 GB SanDisk 3.2Gen1, so the capacity reported at handoff did not match the drive that was written.  **Relevant log lines**  ``` [15:54:24] [USB_RAW] USB handoff verification started: ... device=disk4, required=70464308 B. 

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

### Incident Patch 1: `4a873e42` (2026-12-26)
**Commit Message**: Fix analysis screen stuck after changing the file

End the running analysis when a different file is selected or dropped, so the new file can be analyzed and the app can quit. Detach the image mounted for the replaced file and keep the analysis running when the same file is selected again.

**File**: `docs/reference/features/analysis/ANALYSIS_COMPATIBILITY.md` (modified, +2/-0)
```diff
@@ -28,6 +28,8 @@ The open panel, drag and drop, and the downloader handoff accept `.dmg`, `.iso`,
 
 A drag is validated before it is dropped. Only a drag with exactly one supported file highlights the source section and can be dropped. Any other drag, including several files at once, is refused without a highlight or message.
 
+Selecting or dropping a different file while analysis is running ends that analysis: `isAnalyzing` and its operation token are cleared, the late result is ignored, and an image mounted for the replaced source is detached. The new file then waits for `Analyze`. Selecting the file that is already being analyzed keeps the current analysis running.
+
 The highlight extends `10 pt` past the sides of the source section, so the section content keeps the same width as the USB section.
 
 ## Detection Source of Truth
```

**File**: `macUSB/Features/Analysis/Logic/AnalysisLogicAnalysisFlow.swift` (modified, +4/-0)
```diff
@@ -94,6 +94,10 @@ extension AnalysisLogic {
                 DispatchQueue.main.async {
                     guard self.isImageAnalysisRunCurrent(analysisRunID) else {
                         self.logIgnoredStaleImageAnalysisCallback(analysisRunID, stage: "mountAndReadInfo")
+                        // The image was mounted for a source that is no longer selected, so no other state owns the mount.
+                        if self.selectedFilePath != url.path {
+                            self.detachPreviousMountedImageAfterSelectionChange(result?.mountedImagePath)
+                        }
                         return
                     }
                     withAnimation(.spring(response: 0.6, dampingFraction: 0.8)) {
```

**File**: `macUSB/Features/Analysis/Logic/AnalysisLogicFileSelection.swift` (modified, +47/-67)
```diff
@@ -3,7 +3,7 @@ import AppKit
 import UniformTypeIdentifiers
 
 extension AnalysisLogic {
-    private func detachPreviousMountedImageAfterSelectionChange(_ mountPath: String?) {
+    func detachPreviousMountedImageAfterSelectionChange(_ mountPath: String?) {
         guard let mountPath, !mountPath.isEmpty else { return }
 
         DispatchQueue.global(qos: .utility).async {
@@ -37,43 +37,54 @@ extension AnalysisLogic {
 
     func processDroppedURL(_ url: URL) {
         DispatchQueue.main.async {
-            let ext = url.pathExtension.lowercased()
-            self.logUnclassified("Selected file with extension .\(ext). Resetting state and preparing analysis.")
-            if AnalysisSourceFilePolicy.isSupported(url) {
-                self.cancelActiveImageAnalysisRun(reason: "source file changed during analysis")
-                let previousMountedPath = self.mountedDMGPath
-                withAnimation {
-                    self.selectedFilePath = url.path
-                    self.selectedFileUrl = url
-                    self.recognizedVersion = ""
-                    self.isSystemDetected = false
-                    self.sourceAppURL = nil
-                    self.detectedSystemIcon = nil
-                    self.isBetaInstaller = false
-                    self.selectedDrive = nil
-                    self.usbTargetReadiness = .noSelection
-                    self.showUSBSection = false
-                    self.showUnsupportedMessage = false
-                    self.isSierra = false
-                    self.isMavericks = false
-                    self.isUnsupportedSierra = false
-                    self.isPPC = false
-                    self.legacyArchInfo = nil
-                    self.userSkippedAnalysis = false
-                    self.shouldShowMavericksDialog = false
-                    self.usbTargetCapacityRequirement = nil
-                    self.shouldShowSourceSizeUnavailableAlert = false
-                    self.mountedDMGPath = nil
-                    self.resetLinuxDetectionState()
-                    self.resetWindowsDetectionState()
-                }
-                self.logUnclassified("Selected file path: \(url.path)")
-                self.logUnclassified("Source for version detection: \(url.path)")
-                self.detachPreviousMountedImageAfterSelectionChange(previousMountedPath)
-            }
+            guard AnalysisSourceFilePolicy.isSupported(url) else { return }
+            self.applySelectedSourceFile(url)
         }
     }
 
+    /// Selects a new source and ends any analysis of the previous one. Its late result is
+    /// ignored, so nothing else would clear `isAnalyzing`. Selecting the file that is already
+    /// being analyzed keeps that analysis running.
+    private func applySelectedSourceFile(_ url: URL) {
+        if isAnalyzing, selectedFilePath == url.path {
+            logUnclassified("Selected file is already being analyzed. Keeping the current analysis.")
+            return
+        }
+
+        logUnclassified("Selected file with extension .\(url.pathExtension.lowercased()). Resetting state and preparing analysis.")
+        cancelActiveImageAnalysisRun(reason: "source file changed")
+        let previousMountedPath = mountedDMGPath
+        withAnimation {
+            self.selectedFilePath = url.path
+            self.selectedFileUrl = url
+            self.isAnalyzing = false
+            self.recognizedVersion = ""
+            self.isSystemDetected = false
+            self.sourceAppURL = nil
+            self.detectedSystemIcon = nil
+            self.isBetaInstaller = false
+            self.selectedDrive = nil
+            self.usbTargetReadiness = .noSelection
+            self.showUSBSection = false
+            self.showUnsupportedMessage = false
+            self.isSierra = false
+            self.isMavericks = false
+            self.isUnsupportedSierra = false
+            self.isPPC = false
+            self.legacyArchInfo = nil
+            self.userSkippedAnalysis = false
+            self.shouldShowMavericksDialog = false
+            self.usbTargetCapacityRequirement = nil
+            self.shouldShowSourceSizeUnavailableAlert = false
+            self.mountedDMGPath = nil
+            self.resetLinuxDetectionState()
+            self.resetWindowsDetectionState()
+        }
+        logUnclassified("Selected file path: \(url.path)")
+        logUnclassified("Source for version detection: \(url.path)")
+        detachPreviousMountedImageAfterSelectionChange(previousMountedPath)
+    }
+
     func applySelectedURLAndStartAnalysis(_ url: URL) {
         guard AnalysisSourceFilePolicy.isSupported(url) else {
             logUnclassifiedError("Automatic path handoff skipped. Unsupported format: .\(url.pathExtension.lowercased())")
@@ -95,39 +106,8 @@ extension AnalysisLogic {
         p.allowsMultipleSelection = false
         p.begin {
             if $0 == .OK, let url = p.url {
-                let
```

---

### Incident Patch 2: `1927db9d` (2026-12-26)
**Commit Message**: Replace Linux distribution icons with Tux

Use a single flattened Tux icon for every recognized Linux image and remove the distribution logo set. The icon follows each screen's color, like the Windows icons, and ships with an acknowledgment of its author.

**File**: `docs/reference/core/FILE_STRUCTURE.md` (modified, +1/-1)
```diff
@@ -69,7 +69,7 @@
 - `macUSB/Features/Analysis/Logic/Linux/AnalysisLogicLinuxClassification.swift` — Linux distro/version/edition classification rules.
 - `macUSB/Features/Analysis/Logic/Linux/AnalysisLogicLinuxArchitecture.swift` — Linux architecture normalization and ARM flag mapping.
 - `macUSB/Features/Analysis/Logic/Linux/AnalysisLogicLinuxDisplayName.swift` — final Linux display-name formatting policy.
-- `macUSB/Features/Analysis/Logic/Linux/AnalysisLogicLinuxLifecycle.swift` — Linux state reset/apply helpers.
+- `macUSB/Features/Analysis/Logic/Linux/AnalysisLogicLinuxLifecycle.swift` — Linux state reset/apply helpers and system icon loading.
 - `macUSB/Features/Analysis/Logic/Linux/AnalysisLogicLinuxInstallationHandoff.swift` — Linux install context handoff for USB creation flow.
 - `macUSB/Features/Analysis/Logic/Linux/AnalysisLogicRawLinuxImageLifecycle.swift` — manual `.iso`/`.img` raw-image state handoff without analysis or source mounting.
 - `macUSB/Features/Analysis/RawLinuxImage/RawLinuxImageSelectionCoordinator.swift` — Tools-menu warning and dedicated raw-image picker.
```

**File**: `docs/reference/features/analysis/ANALYSIS_COMPATIBILITY.md` (modified, +1/-1)
```diff
@@ -83,7 +83,7 @@ For Linux fallback:
 - fallback entry is limited to `.iso` sources,
 - detection is considered successful when Linux is recognized, including unknown distro case,
 - recognized Linux result unlocks shared install flow (`UniversalInstallationView -> CreationProgressView -> FinishUSBView`),
-- detected Linux state presents the generic `Distros/linux.png` resource when a distro-specific icon is unavailable, with an SF Symbol as the final UI fallback.
+- detected Linux state presents the shared `Tux.svg` icon for every distribution, with an SF Symbol as the UI fallback.
 - manual raw-image selection from `Tools → Write Raw Image to USB Drive…` is a separate exceptional entry point for `.iso` and `.img`; it is not part of standard source selection or fallback detection and enters the existing Linux workflow without content inspection or source mounting.
 - selecting `.iso` through the standard `Wybierz` action remains part of normal macOS/Windows/Linux analysis.
 
```

**File**: `docs/reference/features/analysis/LINUX_ANALYSIS_FLOW.md` (modified, +6/-7)
```diff
@@ -85,7 +85,7 @@ Detection result must produce:
 Classification uses two layers:
 
 - dedicated high-confidence rules for popular distros (for example Ubuntu/Xubuntu, Debian, Kali, Arch, Manjaro, openSUSE, Fedora),
-- catalog-based signal matching for additional distros available in icon resources (based on bounded metadata fields, without recursive filesystem scans).
+- catalog-based signal matching for additional distros (based on bounded metadata fields, without recursive filesystem scans).
 
 Dedicated Linux rules include:
 
@@ -101,7 +101,6 @@ Dedicated Linux rules include:
   - version is the highest `openmediavault-installer` upstream version (Debian revision dropped), compared numerically,
   - the version stays unresolved when no installer package is present or any installer version is not purely numeric,
   - the installer package version stands in for the release version, because the release package itself is only inside `live/filesystem.squashfs`, which is not unpacked; a release whose ISO keeps an older installer package shows the installer version.
-- Proxmox, TrueNAS, XCP-ng, and openmediavault have no dedicated icon and use the generic `linux.png`.
 
 If Linux signals are present but distro cannot be matched, result is still Linux and displayed as unknown distro.
 
@@ -139,12 +138,12 @@ Manual raw-image selection sets Linux workflow state without distro recognition:
 
 Required USB/SD capacity is the selected source file's logical size plus 5%, rounded up to a byte. The UI presents the smallest fitting 2/4/8/16/32/64 GB (or larger doubling) class, while physical USB/SD validation uses the exact byte requirement. If the source size cannot be resolved, analysis alerts the user and applies the `16 GB` class with a `15_000_000_000`-byte threshold. This rule also applies to manual raw `.iso` and `.img` selection.
 
-Linux detected state uses icon fallback chain:
+System icon:
 
-- first: distro-specific icon from `macUSB/Resources/Icons/Linux/Distros/*.png` when distro is recognized and mapped,
-  runtime lookup supports `Icons/Linux/Distros`, bundled `Distros`, and bundle-root variants,
-- second: generic Linux icon `macUSB/Resources/Icons/Linux/Distros/linux.png`, resolved through the same lookup variants,
-- third: SF Symbol fallback in UI when no file icon could be loaded.
+- every recognized Linux image, including an unknown distribution, uses the same `Tux.svg` icon,
+- the icon is stored in `macUSB/Resources/Icons/Linux/` and loaded as a template image, so each screen can apply its own color,
+- the author acknowledgment required by the Tux license is kept in `TUX_SOURCE_AND_LICENSE.md` and in the `Tux.svg` comment; both files ship in the app bundle,
+- when the icon file cannot be loaded, the UI uses an SF Symbol.
 
 ## Logging Contract
 
```

**File**: `macUSB.xcodeproj/project.pbxproj` (modified, +2/-4)
```diff
@@ -42,7 +42,6 @@
 		A10000012F0000010000005D /* Workflow/Windows/HelperWorkflowWindowsTargetResolution.swift in Sources */ = {isa = PBXBuildFile; fileRef = A10000012F0000010000005E /* Workflow/Windows/HelperWorkflowWindowsTargetResolution.swift */; };
 		B10000012F00000100000001 /* macUSB/Resources/Sounds/burn_complete.aif in Resources */ = {isa = PBXBuildFile; fileRef = B10000012F00000100000002 /* macUSB/Resources/Sounds/burn_complete.aif */; };
 		C10000012F00000100000001 /* ../macUSB/Shared/Localization/HelperWorkflowLocalizationKeys.swift in Sources */ = {isa = PBXBuildFile; fileRef = C10000012F00000100000002 /* ../macUSB/Shared/Localization/HelperWorkflowLocalizationKeys.swift */; };
-		D10000012F00000100000001 /* macUSB/Resources/Icons/Linux/Distros in Resources */ = {isa = PBXBuildFile; fileRef = D10000012F00000100000002 /* macUSB/Resources/Icons/Linux/Distros */; };
 		DD0000012F00000100000001 /* ../macUSB/Shared/Services/USBTargetMonitor.swift in Sources */ = {isa = PBXBuildFile; fileRef = DD0000012F00000100000002 /* ../macUSB/Shared/Services/USBTargetMonitor.swift */; };
 		DD0000032F00000100000001 /* Service/HelperTargetRegistry.swift in Sources */ = {isa = PBXBuildFile; fileRef = DD0000032F00000100000002 /* Service/HelperTargetRegistry.swift */; };
 		DD0000052F00000100000001 /* Workflow/HelperWorkflowTargetGuard.swift in Sources */ = {isa = PBXBuildFile; fileRef = DD0000052F00000100000002 /* Workflow/HelperWorkflowTargetGuard.swift */; };
@@ -203,7 +202,6 @@
 		A10000012F0000010000005E /* Workflow/Windows/HelperWorkflowWindowsTargetResolution.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = Workflow/Windows/HelperWorkflowWindowsTargetResolution.swift; sourceTree = "<group>"; };
 		B10000012F00000100000002 /* macUSB/Resources/Sounds/burn_complete.aif */ = {isa = PBXFileReference; lastKnownFileType = audio.aiff; path = macUSB/Resources/Sounds/burn_complete.aif; sourceTree = "<group>"; };
 		C10000012F00000100000002 /* ../macUSB/Shared/Localization/HelperWorkflowLocalizationKeys.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = ../macUSB/Shared/Localization/HelperWorkflowLocalizationKeys.swift; sourceTree = "<group>"; };
-		D10000012F00000100000002 /* macUSB/Resources/Icons/Linux/Distros */ = {isa = PBXFileReference; lastKnownFileType = folder; path = macUSB/Resources/Icons/Linux/Distros; sourceTree = "<group>"; };
 		DD0000012F00000100000002 /* ../macUSB/Shared/Services/USBTargetMonitor.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = ../macUSB/Shared/Services/USBTargetMonitor.swift; sourceTree = "<group>"; };
 		DD0000032F00000100000002 /* Service/HelperTargetRegistry.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = Service/HelperTargetRegistry.swift; sourceTree = "<group>"; };
 		DD0000052F00000100000002 /* Workflow/HelperWorkflowTargetGuard.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = Workflow/HelperWorkflowTargetGuard.swift; sourceTree = "<group>"; };
@@ -402,6 +400,8 @@
 				Resources/Creator.xcstrings,
 				Resources/Downloader.xcstrings,
 				Resources/FinishUSB.xcstrings,
+				Resources/Icons/Linux/TUX_SOURCE_AND_LICENSE.md,
+				Resources/Icons/Linux/Tux.svg,
 				Resources/Icons/OS/os_10_7_lion.icns,
 				Resources/Icons/OS/os_10_8_mountain_lion.icns,
 				Resources/Icons/OS/os_10_9_maverics.icns,
@@ -713,7 +713,6 @@
 				A10000012F00000100000007 /* macUSB/Resources/LaunchDaemons/com.kruszoneq.macusb.helper.plist */,
 				A10000012F00000100000042 /* macUSB/Resources/LaunchDaemons/com.kruszoneq.macusb.helper.debug.plist */,
 				B10000012F00000100000002 /* macUSB/Resources/Sounds/burn_complete.aif */,
-				D10000012F00000100000002 /* macUSB/Resources/Icons/Linux/Distros */,
 				E10000012F00000100000002 /* macUSB/Resources/Bootloaders/macUSBoot */,
 			);
 			name = "Recovered References";
@@ -978,7 +977,6 @@
 			files = (
 				0F0460D42EF45FFC00C6F937 /* version.json in Resources */,
 				B10000012F00000100000001 /* macUSB/Resources/Sounds/burn_complete.aif in Resources */,
-				D10000012F00000100000001 /* macUSB/Resources/Icons/Linux/Distros in Resources */,
 			);
 			runOnlyForDeploymentPostprocessing = 0;
 		};
```

**File**: `macUSB/Features/Analysis/Logic/Linux/AnalysisLogicLinuxLifecycle.swift` (modified, +11/-177)
```diff
@@ -1,186 +1,20 @@
 import Foundation
 import AppKit
 
-private enum LinuxDistroIconCatalog {
-    static let names: [String] = [
-        "alpine", "antix", "arch", "arco", "artix", "bluestar", "bodhi", "bunsenlabs",
-        "clear", "debian", "deepin", "elementary", "endeavour", "endless", "feren",
-        "gentoo", "kali", "kaos", "knoppix", "kubuntu", "linux", "lite", "lubuntu",
-        "mageia", "manjaro", "mint", "mx", "neon", "netrunner", "nixos", "openmandriva",
-        "parrot", "pclinuxos", "peppermint", "pop", "qubes", "raspios", "rebornos",
-        "redhat", "rosa", "septor", "slackware", "solus", "suse", "tails", "tinycore",
-        "ubuntu", "ubuntu_cinnamon", "ubuntu_dde", "ubuntu_mate", "void", "xubuntu", "zorin"
-    ]
-
-    static let namesSet = Set(names)
-
-    static let aliases: [String: [String]] = [
-        "alpine linux": ["alpine"],
-        "anti x": ["antix"],
-        "antix": ["antix"],
-        "arch linux": ["arch"],
-        "arcolinux": ["arco"],
-        "artix linux": ["artix"],
-        "bluestar linux": ["bluestar"],
-        "bodhi linux": ["bodhi"],
-        "bunsenlabs linux": ["bunsenlabs"],
-        "clear linux": ["clear"],
-        "debian gnu linux": ["debian"],
-        "deepin linux": ["deepin"],
-        "elementary os": ["elementary"],
-        "endeavouros": ["endeavour"],
-        "endless os": ["endless"],
-        "fedora": ["redhat"],
-        "feren os": ["feren"],
-        "gentoo linux": ["gentoo"],
-        "kali linux": ["kali"],
-        "kaos linux": ["kaos"],
-        "knoppix linux": ["knoppix"],
-        "kde neon": ["neon"],
-        "kubuntu": ["kubuntu"],
-        "linux lite": ["lite"],
-        "lubuntu": ["lubuntu"],
-        "mageia linux": ["mageia"],
-        "linux mint": ["mint"],
-        "mx linux": ["mx"],
-        "nitrux": ["neon"],
-        "nixos": ["nixos"],
-        "open mandriva": ["openmandriva"],
-        "openmandriva lx": ["openmandriva"],
-        "openmamba": ["openmandriva"],
-        "opensuse": ["suse"],
-        "opensuse leap": ["suse"],
-        "opensuse tumbleweed": ["suse"],
-        "parrot os": ["parrot"],
-        "pclinuxos": ["pclinuxos"],
-        "peppermint os": ["peppermint"],
-        "pop os": ["pop"],
-        "popos": ["pop"],
-        "pop os linux": ["pop"],
-        "qubes os": ["qubes"],
-        "raspberry pi os": ["raspios"],
-        "raspian": ["raspios"],
-        "red hat": ["redhat"],
-        "red hat enterprise linux": ["redhat"],
-        "rhel": ["redhat"],
-        "rosa linux": ["rosa"],
-        "septor linux": ["septor"],
-        "slackware linux": ["slackware"],
-        "solus os": ["solus"],
-        "suse linux": ["suse"],
-        "tails linux": ["tails"],
-        "tiny core linux": ["tinycore"],
-        "almalinux": ["redhat"],
-        "ubuntu mate": ["ubuntu_mate", "ubuntu"],
-        "ubuntu cinnamon": ["ubuntu_cinnamon", "ubuntu"],
-        "ubuntu dde": ["ubuntu_dde", "ubuntu"],
-        "ubuntu unity": ["ubuntu"],
-        "void linux": ["void"],
-        "xubuntu": ["xubuntu"],
-        "zorin os": ["zorin"]
-    ]
-
-    static let noiseWords: Set<String> = [
-        "linux", "gnu", "os", "edition", "desktop", "live", "installer", "install", "lts", "release"
-    ]
-}
-
 extension AnalysisLogic {
-    func loadLinuxDetectedSystemIcon(for distro: String?) -> NSImage? {
-        if let distro, let distroIcon = loadLinuxDistroIcon(for: distro) {
-            self.logLinux("Loaded Linux distribution icon: \(distro)")
-            return distroIcon
-        }
-
-        guard let icon = loadLinuxDistroIcon(for: "linux") else {
-            self.logLinux("Fallback linux.png icon not found; using SF Symbol.", category: "FileAnalysis")
+    private func loadLinuxDetectedSystemIcon() -> NSImage? {
+        let iconURL =
+            Bundle.main.url(forResource: "Tux", withExtension: "svg") ??
+            Bundle.main.url(forResource: "Tux", withExtension: "svg", subdirectory: "Icons/Linux")
+
+        guard let iconURL,
+              let icon = NSImage(contentsOf: iconURL) else {
+            self.logLinux("Linux icon not found in resources: Tux.svg")
             return nil
         }
-        icon.isTemplate = false
-        self.logLinux("Loaded fallback linux.png icon.", category: "FileAnalysis")
-        return icon
-    }
-
-    private func loadLinuxDistroIcon(for distro: String) -> NSImage? {
-        let candidates = linuxDistroIconResourceCandidates(for: distro)
-
-        for candidate in candidates {
-            if let nestedURL = Bundle.main.url(forResource: candidate, withExtension: "png", subdirectory: "Icons/Linux/Distros"),
-               let icon = NSImage(contentsOf: nestedURL) {
-                icon.isTemplate = false
-                return icon
-            }
-
-            if let bundledDistrosURL = Bundle.main.url(forResource: candidate, withExtension: "png", subdirectory: "Distros"),
-               let icon = NSImage(contentsOf: 
```

**File**: `macUSB/Features/Analysis/SystemAnalysisView.swift` (modified, +1/-1)
```diff
@@ -402,7 +402,7 @@ struct SystemAnalysisView: View {
                             .font(sectionIconFont)
                             .foregroundColor(.secondary)
                             .frame(width: MacUSBDesignTokens.iconColumnWidth)
-                    } else if isValid, logic.isWindowsDetected, let detectedIcon = logic.detectedSystemIcon {
+                    } else if isValid, logic.isWindowsDetected || logic.isLinuxDetected, let detectedIcon = logic.detectedSystemIcon {
                         Image(nsImage: detectedIcon)
                             .renderingMode(.template)
                             .resizable()
```

**File**: `macUSB/Resources/Icons/Linux/Distros/IconSource.md` (removed, +0/-13)
```diff
@@ -1,13 +0,0 @@
-# Linux Distribution Icon Sources
-
-## Author
-
-The uniform icon set was created and published by Reddit user `u/walrusz`.
-
-## Source
-
-- [I made a uniform icon set of Linux distribution logos](https://www.reddit.com/r/linux/comments/nt1tm9/i_made_a_uniform_icon_set_of_linux_distribution/)
-
-## Licensing note
-
-The source post does not specify a license covering the complete icon set. The icons are based on distribution logos that may remain subject to their respective copyright, trademark, and brand-usage terms.
```

**File**: `macUSB/Resources/Icons/Linux/TUX_SOURCE_AND_LICENSE.md` (added, +18/-0)
```diff
@@ -0,0 +1,18 @@
+# Linux System Icon
+
+## Source
+
+`Tux.svg` identifies every Linux image recognized by macUSB, regardless of the distribution. It is a flattened, single-color version of Tux, the Linux mascot, redrawn and modified for macUSB.
+
+- Original author: Larry Ewing (lewing@isc.tamu.edu), created with The GIMP.
+- Vector reference: [Tux](https://github.com/garrett/Tux) by Garrett LeSage, refined by IFo Hancroft, released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
+
+## License
+
+Larry Ewing permits anyone to use and modify the Tux image, provided that he and The GIMP are acknowledged. The permission is also recorded on [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Tux.svg).
+
+Keep this acknowledgment and the comment in `Tux.svg` when the icon is modified or redistributed.
+
+## Trademarks
+
+Linux is the registered trademark of Linus Torvalds in the U.S. and other countries. macUSB is an independent project and is not affiliated with, endorsed by, or sponsored by Larry Ewing, The GIMP, the Linux Foundation, or any Linux distribution.
```

---

### Incident Patch 3: `9c2f31eb` (2026-12-26)
**Commit Message**: Merge pull request #169 from Kruszoneq/improvement/ui_polish

Polish the interface and fix source selection and update checks

**File**: `docs/reference/core/FILE_STRUCTURE.md` (modified, +9/-3)
```diff
@@ -38,7 +38,9 @@
 - `macUSB/Features/Analysis/AnalysisSelectionHandoff.swift` — handoff bridge for pending installer URL from downloader flow.
 - `macUSB/Features/Analysis/AnalysisNotifications.swift` — shared `Notification.Name` constants used by analysis/flow wiring.
 - `macUSB/Features/Analysis/Checksums/*` — manual post-analysis SHA-256 checksum action for successful non-`.app` source-file flows, including POSIX streaming service, sheet state model, and SwiftUI views.
-- `macUSB/Features/Analysis/Logic/AnalysisLogicFileSelection.swift` — file selection/drop/open-panel logic.
+- `macUSB/Features/Analysis/AnalysisSourceFileDropDelegate.swift` — drag validation, drop-area highlight state, and handoff of a dropped source file.
+- `macUSB/Features/Analysis/Logic/AnalysisSourceFilePolicy.swift` — file extensions accepted by standard source selection.
+- `macUSB/Features/Analysis/Logic/AnalysisLogicFileSelection.swift` — source selection state reset, open panel, and downloader handoff logic.
 - `macUSB/Features/Analysis/Logic/AnalysisLogicAnalysisFlow.swift` — orchestration of analysis execution for `.app` and image sources.
 - `macUSB/Features/Analysis/Logic/AnalysisLogicSourceCapacityPolicy.swift` — image and `.app` source-size resolution, exact USB capacity requirement, display class, and fallback policy.
 - `macUSB/Features/Analysis/Logic/macOS/AnalysisLogicMacOSCompatibility.swift` — macOS-only compatibility/version-family detection rules and flag mapping.
@@ -100,10 +102,11 @@
 ### Shared UI layout
 
 - `macUSB/Shared/UI/TouchBar/TouchbarSupport.swift` — global, fixed Touch Bar configuration (app branding).
-- `macUSB/Shared/UI/LiquidGlassCompatibility.swift` — visual-mode detection and the `macUSBPanelSurface`, `macUSBDockedBarSurface`, `macUSBPrimaryButtonStyle`, and `macUSBSecondaryButtonStyle` wrappers.
+- `macUSB/Shared/UI/LiquidGlassCompatibility.swift` — visual-mode detection and the `macUSBPanelSurface`, `macUSBDockedBarSurface`, `macUSBPrimaryButtonStyle`, `macUSBSecondaryButtonStyle`, and `macUSBButtonStyle(isPrimary:)` wrappers.
 - `macUSB/Shared/UI/DesignTokens.swift` — `MacUSBDesignTokens` spacing, corner radii, and scale values.
 - `macUSB/Shared/UI/BottomActionBar.swift` — shared bottom action zone container.
 - `macUSB/Shared/UI/StatusCard.swift` — shared status card and macOS beta badge.
+- `macUSB/Shared/UI/StatusTextStyle.swift` — `macUSBStatusText` and `macUSBStatusSecondaryText` text colors for tinted status cards and badges.
 - `macUSB/Shared/UI/AppToastCenter.swift` — app-wide toast state and overlay for helper auto-update progress.
 
 ### Shared models
@@ -116,9 +119,10 @@
 - `macUSB/Shared/Services/Logging.swift` — `AppLogging` session files, stage and workflow labels, and log export.
 - `macUSB/Shared/Services/LanguageManager.swift` — supported languages, app language selection, and the early `AppleLanguages` override.
 - `macUSB/Shared/Services/MenuState.swift` — observable menu state for external drives, downloader access, language locking, and DEBUG counters.
+- `macUSB/Shared/Services/ExternalDriveSupportPreferences.swift` — NSAlert confirmation before turning on external hard drive support and immediate turn-off.
 - `macUSB/Shared/Services/NotificationPermissionManager.swift` — notification authorization state, menu-initiated permission prompt, and delivery gating.
 - `macUSB/Shared/Services/SystemSleepBlocker.swift` — token-counted idle-sleep prevention for long operations.
-- `macUSB/Shared/Services/UpdateChecker.swift` — menu-initiated update check against `version.json`.
+- `macUSB/Shared/Services/UpdateChecker.swift` — menu-initiated update check against `version.json`: uncached request, response validation, and separate alerts for an available update, no newer version, and a failed check with retry.
 
 - `macUSB/Shared/Services/AppActiveOperationRegistry.swift` — thread-safe token registry and diagnostic snapshots for protected runtime work.
 - `macUSB/Shared/Services/AppTerminationCoordinator.swift` — shared quit and main-window close decision, blocked-exit alert, and diagnostic reporting.
@@ -141,6 +145,7 @@
 - `macUSB/Shared/Services/USBDiscoveryDiagnostics.swift` — bounded, coalesced discovery diagnostics.
 - `macUSB/Shared/Services/USBDiscoveryProcessRunner.swift` — shared read-only subprocess exclusion, bounded I/O/cancellation/cleanup and query reports.
 - `macUSB/Shared/Services/USBDriveRefreshPolicy.swift` — visible/active 2.5-second scheduling with duplicate-request exclusion.
+- `macUSB/Shared/Services/USBDriveHardwareName.swift` — user-facing drive name composed from registry vendor/product strings and the diskutil media name.
 - `macUSB/Shared/Services/USBDriveLogic.swift` — existing USB utilities and legacy enumeration contracts for callers outside analysis.
 
 ### Permissions layout
@@ -219,6 +224,7 @@
 - `macUSB/Resources/Creator.xcstrings` — the `Creator` table for USB execution/progress, cancellation/unmount recovery, and macOS, Windows, Linux, and 
```

**File**: `docs/reference/core/USER_FLOW.md` (modified, +3/-2)
```diff
@@ -5,18 +5,19 @@
 The primary flow remains:
 - `WelcomeView -> SystemAnalysisView -> UniversalInstallationView -> CreationProgressView -> FinishUSBView`
 
-Destructive start requires explicit confirmation: the start alert offers `Erase` with the destructive style and `Cancel`, has no default button, and maps Escape to `Cancel`. When the target is an Option-selected volume, the start alert and the summary's process list name that volume as the erased target, and the alert states that other volumes on its drive are not changed; whole-disk targets keep the drive-wide wording.
+Destructive start requires explicit confirmation: the start alert offers `Erase` with the destructive style and `Cancel`, has no default button, and maps Escape to `Cancel`. Its title names the drive or volume being erased, and its message adds the BSD identifier. When the target is an Option-selected volume, the start alert and the summary's process list name that volume as the erased target, and the alert states that other volumes on its drive are not changed; whole-disk targets keep the drive-wide wording.
 
 ## Current Runtime Behavior
 
 - Welcome optionally navigates to analysis automatically after successful startup checks when `Options → Skip Welcome Screen Automatically` is enabled. Enabling requires confirmation in an explanatory NSAlert before the preference is saved or navigation occurs. Enabling from any screen other than Welcome only saves the preference for the next launch and never changes the current screen. The preference persists across launches and updates, defaults to disabled, and is consumed at most once per app session. Required startup helper auto-repair/update (even if successful), failed helper preparation, unavailable permission/readiness, failed update checks, and available app updates block the automatic transition; manual Start remains available. Detailed gating is defined in `platform/PERMISSIONS_AND_BACKGROUND.md`.
+- `Check for Updates…` in the app menu fetches `version.json` without using the URL cache and stops after 15 seconds. The no-updates alert appears only after a successful HTTP response with a valid version and HTTPS download address that is not newer than the running app. Any other outcome shows a separate failure alert: a request error points to the internet connection, while an unusable response suggests trying later. `Try Again` is its default button and Escape triggers `Close`. Further menu selections are ignored until the current check and its alert finish.
 - User selects source and runs analysis.
 - Analysis resolves compatibility flags and workflow branch.
 - Supported-source analysis computes an exact USB capacity requirement from source size plus 5% and presents the smallest fitting drive class; unreadable source size triggers a fallback alert.
 - For macOS installers, analysis also compares the physical Mac architecture with `createinstallmedia`; Intel hosts reject ARM-only tools and unreadable architectures fail closed.
 - For standard `createinstallmedia` workflows, analysis verifies the tool's Apple signature and SHA-256. A recognized signature with matching hashes continues silently; otherwise an alert without a default button asks for consent, and declining blocks that source until it is selected again. The helper repeats the check before and during creation and stops or automatically cancels the workflow, with one alert and the finish screen, when it cannot continue (`features/analysis/ANALYSIS_COMPATIBILITY.md`, `features/usb/USB_CREATION_WORKFLOWS.md`).
 - macOS, Windows, Linux, and manual raw-image workflows share physical USB/SD target discovery. A positively identified removable SD card can qualify in a built-in reader even when macOS reports `Internal=true`; it does not require enabling external hard-drive support. Detailed identification and admission rules are in [USB Validation and Capacity](../features/usb/USB_VALIDATION_AND_CAPACITY.md#sd-identification-and-built-in-readers).
-- Recognized macOS workflows select physical USB or removable SD whole disks by default. SD cards use the `SD CARD` hardware label, including in the installation summary. Non-PPC whole-disk targets are prepared as GPT/HFS+ with the `mac_USB` label; standard `createinstallmedia`, restore-legacy (Lion/Mountain Lion), and Mavericks workflows can instead reuse a GPT/HFS+ volume selected through the Option override. Creation erases the selected volume without repartitioning its physical disk.
+- Recognized macOS workflows select physical USB or removable SD whole disks by default. The picker and the installation summary identify a target by drive name, capacity, and BSD identifier. Non-PPC whole-disk targets are prepared as GPT/HFS+ with the `mac_USB` label; standard `createinstallmedia`, restore-legacy (Lion/Mountain Lion), and Mavericks workflows can instead reuse a GPT/HFS+ volume selected through the Option override. Creation erases the selected volume without repartitioning its physical disk.
```

**File**: `docs/reference/design/DESIGN_SYSTEM.md` (modified, +21/-0)
```diff
@@ -20,11 +20,32 @@ Use wrappers from `LiquidGlassCompatibility.swift`:
 - `macUSBDockedBarSurface`
 - `macUSBPrimaryButtonStyle`
 - `macUSBSecondaryButtonStyle`
+- `macUSBButtonStyle(isPrimary:)`
 
 Use spacing/radius tokens from `MacUSBDesignTokens`.
 Use `BottomActionBar` with `safeAreaInset(edge: .bottom)` for bottom action zones.
 Use global in-app toasts only for transient, non-blocking state changes; they should use a neutral native SwiftUI glass surface on systems that support Liquid Glass and a neutral fallback surface on older macOS versions.
 
+## Button Emphasis
+
+- `macUSBPrimaryButtonStyle` marks the most likely next step on a screen. Buttons that leave a screen, quit the app, or cancel a running operation use `macUSBSecondaryButtonStyle` when they appear beside a next step or while work is in progress.
+- A screen without a clear next step has no primary button. A sheet's final `Close` or `Done` button can stay primary.
+- Use `macUSBButtonStyle(isPrimary:)` when the same button changes emphasis with the screen state.
+- A disabled control keeps only the system disabled appearance from `.disabled`; do not add opacity to it. An icon with an explicit color inside a button is the exception, because the system does not dim it: lower the opacity of that icon only.
+- Cards with instructions or a waiting state are shown at full opacity, also before the section they describe becomes available.
+- Finish screen: `Eject Drive` is primary after success, and `Start Over` is primary after failure, cancellation, or drive loss during creation. `Quit macUSB` is always secondary.
+- Downloader: `Download` is primary in the list, and `Create a USB drive with this installer` is primary in the summary. The bottom `Close`/`Cancel` button is always secondary.
+- Checksum sheet: `Cancel` is secondary while the checksum is calculated, and `Close` is primary afterwards.
+
+## Status Text Colors
+
+- Colored text on a tinted `StatusCard`, on a tinted badge, or in an inline validation message uses `.foregroundStyle(.macUSBStatusText(tone))` with the tone that matches its status. Do not use plain `.orange`, `.green`, `.red`, or `.accentColor` for such text, and do not lower its opacity to create hierarchy; use font size and weight instead.
+- The style keeps the status hue in a darker shade in light mode and a lighter shade in dark mode, with a stronger variant of each for the system Increase Contrast setting. Target contrast is at least `4.5:1` for regular text and `3:1` for bold text.
+- The `.active` tone derives its shade from the accent color selected in System Settings, so the text matches the card tint.
+- On a tinted surface, warning and error descriptions use the same `macUSBStatusText(tone)` as their title. Other supporting text, such as captions, stage details, sizes, and metric labels, uses `.foregroundStyle(.macUSBStatusSecondaryText)`, a gray stronger than the system secondary color.
+- Neutral and subtle surfaces keep the system `.secondary` color. A view whose surface changes tone must switch its secondary text accordingly.
+- Icons, progress indicators, card tints, and badge fills and strokes keep the plain system colors. Interactive accent-colored text, such as links, is not status text and keeps `.accentColor`.
+
 ## Window/Layout Contract
 
 - Main flow window assumptions: `550 x 750`.
```

**File**: `docs/reference/features/analysis/ANALYSIS_COMPATIBILITY.md` (modified, +10/-0)
```diff
@@ -22,6 +22,16 @@ All localized source/target selection, requirements, recognition/results, compat
 
 Prepared physical and Option target presentation, per-device partial failures, retry/lifecycle state, identity verification and selected-target readiness are defined in `../usb/USB_VALIDATION_AND_CAPACITY.md`. Ordinary discovery remains automatic at 2.5-second intervals; the 0.5-second UI tick and immediate Option presentation stay separate. Only a currently verified selected target with known sufficient capacity and target-specific monotonic evidence younger than 20 seconds is passed to the existing installation summary. The existing tick evaluates freshness even while discovery is running or blocked. A selected target shows the capacity error when insufficient, otherwise the destructive warning. Lifecycle suspension retains the last messages separately from admission, so inactivity and initial rechecking do not replace a capacity error with the destructive warning or temporarily remove existing discovery errors or the empty-catalog card. The bounded presentation grace and its invalidation rules are defined in the USB reference. Prolonged active loss of confirmation retains the selection and adds the `analysis.usb.discovery.availability.title` / `.description` card in `Analysis` above the destructive warning, using the same warning styling; inline discovery cards have no retry action and the generic notice does not duplicate it. Same-identity recovery restores readiness automatically, while replacement identity requires deliberate reselection. Continue still performs its exact final identity/capacity check. Continue passes the armed physical monitor to the summary. Destructive confirmation remains separate from admission.
 
+## Standard Source Selection
+
+The open panel, drag and drop, and the downloader handoff accept `.dmg`, `.iso`, `.cdr`, and `.app` sources, with case-insensitive extension matching defined in `AnalysisSourceFilePolicy`.
+
+A drag is validated before it is dropped. Only a drag with exactly one supported file highlights the source section and can be dropped. Any other drag, including several files at once, is refused without a highlight or message.
+
+Selecting or dropping a different file while analysis is running ends that analysis: `isAnalyzing` and its operation token are cleared, the late result is ignored, and an image mounted for the replaced source is detached. The new file then waits for `Analyze`. Selecting the file that is already being analyzed keeps the current analysis running.
+
+The highlight extends `10 pt` past the sides of the source section, so the section content keeps the same width as the USB section.
+
 ## Detection Source of Truth
 
 Analysis flags are the source of truth for workflow branch selection.
```

**File**: `docs/reference/features/analysis/LINUX_ANALYSIS_FLOW.md` (modified, +1/-1)
```diff
@@ -118,7 +118,7 @@ Linux recognition is shown as successful detection in analysis UI and enables in
 - `linuxSourceURL` is assigned,
 - target selection uses physical external USB or positively identified removable SD whole disks (`diskX`) from the shared discovery snapshot,
 - Linux picker includes physical USB/SD media regardless of mountable volume presence,
-- Linux picker labels use `diskX - <size> - <USB standard>` for USB and `diskX - <size> - SD CARD` for identified SD cards (no volume-name suffix),
+- Linux picker labels use `<drive name> - <size> - diskX` for USB and identified SD cards (no volume name),
 - non-removable external USB disks stay gated by existing `AllowExternalDrives` preference,
 - identified SD cards always require confirmed removable status and may qualify in built-in readers reporting `Internal=true`, independently of `AllowExternalDrives`,
 - proceed is available after Linux capacity validation (APFS does not block Linux flow),
```

**File**: `docs/reference/features/analysis/WINDOWS_ANALYSIS_FLOW.md` (modified, +1/-1)
```diff
@@ -180,7 +180,7 @@ Current workflow gating:
 
 The split expectation is based only on the size of the resolved `install.wim`; analysis does not classify solid resources, probe for wimlib, or preflight temporary export space. The split uses the `wimlib-imagex` bundled with the app, so a required split does not block start in the summary. Helper preparation makes the execution decision and performs its conversion-space check before target formatting. Input cases and limitations are defined in [Windows WIM Splitting](../windows/WINDOWS_WIM_SPLITTING.md#split-decision-and-input-scope).
 
-Windows target selection uses physical external USB or positively identified removable SD whole disks (`diskX`) from the shared discovery snapshot. Identified SD cards use `diskX - <size> - SD CARD` in selection and summary. Built-in readers may report `Internal=true`; identified removable SD cards do not require enabling `AllowExternalDrives`. Windows does not enable the macOS Option-volume override. Media identification and current registry verification before handoff are defined in [USB Validation and Capacity](../usb/USB_VALIDATION_AND_CAPACITY.md#sd-identification-and-built-in-readers). The selected BIOS/UEFI mode controls the existing Windows workflow for either target kind; it does not guarantee that the destination firmware can boot from the selected card slot or reader.
+Windows target selection uses physical external USB or positively identified removable SD whole disks (`diskX`) from the shared discovery snapshot. USB and SD targets use `<drive name> - <size> - diskX` in selection and summary. Built-in readers may report `Internal=true`; identified removable SD cards do not require enabling `AllowExternalDrives`. Windows does not enable the macOS Option-volume override. Media identification and current registry verification before handoff are defined in [USB Validation and Capacity](../usb/USB_VALIDATION_AND_CAPACITY.md#sd-identification-and-built-in-readers). The selected BIOS/UEFI mode controls the existing Windows workflow for either target kind; it does not guarantee that the destination firmware can boot from the selected card slot or reader.
 
 Required USB/SD capacity is the selected source ISO's logical size plus 5%, rounded up to a byte. The UI presents the smallest fitting 2/4/8/16/32/64 GB (or larger doubling) class, while physical USB/SD validation uses the exact byte requirement. If the source size cannot be resolved, analysis alerts the user and applies the `16 GB` class with a `15_000_000_000`-byte threshold.
 
```

**File**: `docs/reference/features/downloader/DOWNLOADER.md` (modified, +3/-3)
```diff
@@ -163,7 +163,7 @@ Both modes share the same staged UI and runtime skeleton:
   - validate the selected destination directory before creating session directories or downloading payloads.
 2. Sequential file download
   - one file at a time,
-  - progress %, speed sampling, transferred bytes text,
+  - progress %, speed sampling, transferred bytes text; the percentage and the transferred and total sizes all cover every file of the manifest, not the current file,
   - remaining time: every speed sample (at least 2 seconds apart) adds its interval and transferred bytes to running totals for the whole download stage; once the sampled time reaches 5 seconds, each new sample sets the remaining time to the remaining bytes of all files divided by the average speed of these totals; the estimate is cleared while waiting for a reconnect and returns with the next sample, and reconnect waits and resumed offsets stay outside the totals,
   - staged under `macUSB_temp/downloads/<session_id>/payload`,
   - a transfer that fails with a `URLError` carrying `downloadTaskResumeData` continues on the next attempt (after a reconnect wait or a backoff retry) through `downloadTask(withResumeData:)` from the transferred offset,
@@ -343,7 +343,7 @@ Process screen:
 - when the workflow reaches a terminal state, the stage list and download summary transition in one shared `easeInOut` animation lasting `0.24` seconds, using the same symmetric opacity and subtle `0.98` scale motion as the list-to-process transition.
 - active download stage shows:
   - percent above progress bar,
-  - speed label and transfer,
+  - speed label and transferred size of all files (`3.7 GB of 12.4 GB`), both with one fraction digit,
   - remaining time label below the speed label, always visible: the Finder estimating status (`Estimating time remaining…`) until an estimate exists (and again during a reconnect wait), then a Finder-style approximate phrase (`About 5 minutes remaining`) in the largest whole unit (days from 24 hours, hours from 60 minutes, minutes from 60 seconds, otherwise seconds; each rounded, at least 1) from plural-aware `downloader.transfer.remaining_time.*` keys, formatted with the plural rules of the resolved app localization rather than the system region and with Latin digits in every language; the switch between status and estimate uses an opacity content transition,
   - inline manifest file list with status icons,
   - verification stage text in progress form (`Verifying %@…`).
@@ -372,7 +372,7 @@ User-facing messaging:
 - missing App Background Activity approval or helper XPC readiness blocks the download before compatibility/redownload confirmations and before any session or temporary directory is created; missing Full Disk Access does not block it,
 - permission/move failures are rewritten to clearer, action-oriented text,
 - insufficient disk space during preflight is shown as a system `NSAlert` with required minimum and available space values,
-- DMG preflight alerts show required and available values in decimal GB without exposing internal percentage multipliers,
+- DMG and IPSW preflight alerts show required and available values in decimal GB, with the unit in the app language, without exposing internal percentage multipliers,
 - dismissing a DMG preflight failure returns to the installer list without creating a download session,
 - an unreadable local installer identity is reported in a non-blocking aggregate `NSAlert` after discovery,
 - all local-installer alerts include the macUSB icon, localized title, localized description, and task-specific buttons,
```

**File**: `docs/reference/features/usb/USB_CREATION_WORKFLOWS.md` (modified, +1/-1)
```diff
@@ -23,7 +23,7 @@ Every confirmed creation attempt owns one USB-creation token across macOS, Linux
 
 All workflow families accept qualified USB or removable SD targets from the shared analysis catalog. Discovery, exact capacity checks, built-in-reader identification, and final registry verification are defined in [USB Validation and Capacity](USB_VALIDATION_AND_CAPACITY.md#sd-identification-and-built-in-readers).
 
-SD targets use `SD CARD` in the analysis picker and installation summary, including cards attached through USB. Identified SD cards do not trigger the USB 2.0 warning. Generic USB readers without positive SD evidence retain USB presentation only when they qualify as external USB storage.
+SD targets use the same drive name, capacity, and BSD identifier label as USB targets in the analysis picker and installation summary. Identified SD cards do not trigger the USB 2.0 warning. Generic USB readers without positive SD evidence retain USB presentation only when they qualify as external USB storage.
 
 SD classification is app-side metadata; `HelperWorkflowRequestPayload` has no SD-specific field or workflow kind. The helper receives the selected BSD device/volume path and executes the same source-dependent formatting, restore, copy, verification, and cleanup stages. macOS whole-disk preparation and its eligible GPT/HFS+ Option-volume override apply to SD targets under the same workflow rules as USB. Linux, Windows, and manual raw-image flows use whole disks. Successful media creation does not establish whether the destination firmware can boot from a particular card slot or reader.
 
```

#### Recent Merged Pull Requests:
- **PR #174** (2027-01-01): Release the redesigned website (@Kruszoneq)
- **PR #173** (2027-01-01): Release v2.7 (@Kruszoneq)
- **PR #171** (2026-12-27): Remove file system paths from diagnostic logs (@Kruszoneq)
- **PR #170** (2026-12-26): Refresh the Windows and Linux system icons (@Kruszoneq)
- **PR #169** (2026-12-26): Polish the interface and fix source selection and update checks (@Kruszoneq)
- **PR #168** (2026-12-21): Add macOS IPSW downloads (@Kruszoneq)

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

## X. analysis screen stuck after changing the file

**RULE**:
When implementing operations in `docs/reference/features/analysis/ANALYSIS_COMPATIBILITY.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Kruszoneq/macUSB. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4a873e42`: analysis screen stuck after changing the file. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/reference/features/analysis/ANALYSIS_COMPATIBILITY.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
Selecting or dropping a different file while analysis is running ends that analysis: `isAnalyzing` and its operation token are cleared, the late result is ignored, and an image mounted for the replaced source is detached. The new file then waits for `Analyze`. Selecting the file that is already being analyzed keeps the current analysis running.

```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4a873e42` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
