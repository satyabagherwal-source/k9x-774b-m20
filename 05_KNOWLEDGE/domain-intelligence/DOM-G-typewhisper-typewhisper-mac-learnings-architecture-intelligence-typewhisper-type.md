# Domain G — Architecture Intelligence: Architecture Intelligence: typewhisper-typewhisper-mac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "typewhisper-typewhisper-mac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T21:25:19.149Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-typewhisper-typewhisper-mac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typewhisper-typewhisper-mac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T21:25:19.149Z`  
> **Learning ID**: `LEARN-EVO-typewhisper-typewhisper-mac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from typewhisper-typewhisper-mac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/typewhisper-typewhisper-mac-learnings.md`  
> **Source**: github ([https://github.com/TypeWhisper/typewhisper-mac](https://github.com/TypeWhisper/typewhisper-mac))  
> **Source Version**: `521a433c`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T21:25:07.874Z  
> **Learning ID**: `learn-github-typewhisper-typewhisper-mac`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): TypeWhisper/typewhisper-mac

> **Canonical Artifact**: `07_PROJECT_LEARNING/typewhisper-typewhisper-mac-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/TypeWhisper/typewhisper-mac](https://github.com/TypeWhisper/typewhisper-mac))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-22T21:25:07.868Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `TypeWhisper/typewhisper-mac`
- **Description**: Local speech-to-text for macOS  on-device AI, fully private, optional cloud
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2000 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Packages/TypeWhisperModuleKit/Sources/TypeWhisperModuleKit/ModuleTranscriptionEngine.swift`
```
import Combine
import SwiftUI

/// A speech-to-text engine that runs on this Mac, added through
/// `ModuleContributions.transcriptionEngines`. Since ModuleKit 2.5.
///
/// The app lists it with the transcription engines of its plugins, so
/// dictation, the Recorder, file transcription, watch folders and the local
/// API can use it. It counts as local: managed settings that keep audio on the
/// Mac allow it. Its page in the Integrations settings shows
/// `makeSettingsContent()`.
///
/// The app reads the members marked `@MainActor` on the main actor and keeps a
/// copy for code that runs elsewhere, so call the handler of
/// `observeChanges(_:)` whenever one of them changes. It runs `transcribe` and
/// the transcriptions of other local engines one at a time.
public protocol ModuleTranscriptionEngine: AnyObject, Sendable {
    /// Stable identifier. The app stores the choice of engine under it.
    ///
    /// Letters, digits, dots, hyphens and underscores, at most 128 characters.
    /// The app leaves out an engine with another identifier, or with one an
    /// earlier engine already uses, and loads no plugin with the same
    /// identifier. Identifiers are compared ignoring case.
    var id: String { get }

    /// The engine's name in pickers and settings.
    @MainActor var displayName: String { get }

    /// One or two sentences in the user's language on what the engine does.
    /// The app shows them next to the engine's name in its settings and where
    /// it offers the engine. Empty shows the app's generic line. Since
    /// ModuleKit 2.6.
    @MainActor var summary: String { get }

    /// Whether the engine can transcribe now. While it cannot, the app uses
    /// another engine and returns to this one once it is available again.
    @MainActor var availability: ModuleTranscriptionAvailability { get }

    /// The models the user can choose from, downloaded or not.
    @MainActor var models: [ModuleTranscriptionModel] { get }

    /// The model transcriptions use, or nil when none is chosen.
    @MainActor var selectedModelID: String? { get }

    /// Makes a model of `models` the selected one and keeps that choice
    /// across launches. Unloads a loaded model that differs. Ignores an
    /// identifier the engine does not offer.
    @MainActor func selectModel(_ id: String)

    /// Calls `handler` on the main actor after a member marked `@MainActor`
    /// changed, until the returned value is cancelled or released.
    @MainActor func observeChanges(_ handler: @escaping @MainActor () -> Void) -> AnyCancellable

    /// Downloads the model when its files are missing, then loads it, and
    /// returns once it is loaded. Reports both in the model's `state`. A call
    /// for a model that is already being prepared waits for that preparation.
    /// Throws `CancellationError` when the task is cancelled.
    func prepare(modelID: String) async throws

    /// Frees the memory of the loaded model; its `state` is no longer
    /// `.loaded` when this returns. The app calls it after the time without use
    /// the user chose. A transcription that runs finishes with the model.
    @MainActor func unload()

    /// Deletes the downloaded files of a model, after unloading it.
    func deleteModel(_ id: String) async throws

    /// A dictation started recording with this engine. A loaded model can get
    /// ready for the transcription that follows.
    func prewarm()

    /// Transcribes with the loaded model `request.modelID`.
    ///
    /// Calls `progress` as the work advances. When it returns false, or the
    /// task is cancelled, stop and throw `CancellationError`.
    func transcribe(
        _ request: ModuleTranscriptionRequest,
        progress: @escaping @Sendable (ModuleTranscriptionProgress) -> Bool
    ) async throws -> ModuleTranscriptionResult

    /// The engine's settings, made each time its page shows. Nil shows none.
    ///
    /// The app shows the engine's name, `summary` and why it is unavailable
    /// above it, so the content does not repeat them. With content, the page
    /// shows no list of models of its own.
    @MainActor func makeSettingsContent() -> AnyView?

    /// The engine's logo, made each time the app shows it. Nil shows the
    /// app's generic icon. Since ModuleKit 2.6.
    ///
    /// The app sets its size, from about 18 to 44 points, so the view has to
    /// scale, such as a resizable image or a shape. It is decorative: the
    /// engine's name always appears next to it.
    @MainActor func makeIcon() -> AnyView?
}

public extension ModuleTranscriptionEngine {
    func prewarm() {}

    @MainActor var summary: String { "" }

    @MainActor func makeSettingsContent() -> AnyView? { nil }

    @MainActor func makeIcon() -> AnyView? { nil }
}

/// Whether a transcription engine can be used. Since ModuleKit 2.5.
///
/// Check what stands in the way in this order: anything the engine cannot do
/// on this Mac, such as missing hardware or an older macOS, is `.unavailable`.
/// Only when nothing else is missing and the engine would run here with
/// Premium is it `.premiumRequired`. The app offers Premium for such an engine,
/// so it must never say so on a Mac that cannot run it.
///
/// A `switch` over this type has to handle `.premiumRequired` since ModuleKit
/// 2.6; `isAvailable` and `unavailableReason` cover every case.
public enum ModuleTranscriptionAvailability: Equatable, Sendable {
    case available
    /// The app shows `reason` where it offers the engine.
    case unavailable(reason: String)
    /// The engine runs on this Mac and only needs Premium, which the user does
    /// not have. The app shows `reason` where it offers the engine and offers
    /// Premium for it. Since ModuleKit 2.6.
    case premiumRequired(reason: String)

    public var isAvailable: Bool { self == .available }

    /// Whether only Premium is missing. Since ModuleKit 2.6.
    public var needsPremium: Bool {
        if case .premiumRequired = self { return true }
        return false
    }

    /// Why the engine cannot be used, or nil while it is available. Since ModuleKit 2.6.
    public var unavailableReason: String? {
        switch self {
        case .available:
            return nil
        case .unavailable(let reason), .premiumRequired(let reason):
            return reason
        }
    }
}

/// A model of a transcription engine. Since ModuleKit 2.5.
public struct ModuleTranscriptionModel: Identifiable, Equatable, Sendable {
    /// Stable identifier, unique within the engine. The local API names the model by it.
    public var id: String
    public var displayName: String
    /// A short line next to the name, such as the download size.
    public var detail: String
    /// The languages the model transcribes, as ISO 639-1 codes such as "en".
    public var languages: [String]
    /// Whether the model recognizes the spoken language itself. Otherwise the
    /// app always passes one of `languages`, picked from the user's settings.
    public var detectsLanguage: Bool
    public var features: ModuleTranscriptionFeatures
    public var state: ModuleTranscriptionModelState

    public init(
        id: String,
        displayName: String,
        detail: String = "",
        languages: [String],
        detectsLanguage: Bool,
        features: ModuleTranscriptionFeatures = [],
        state: ModuleTranscriptionModelState
    ) {
        self.id = id
        self.displayName = displayName
        self.detail = detail
        self.languages = languages
        self.detectsLanguage = detectsLanguage
        self.features = features
        self.state = state
    }
}

/// What a transcription model does beyond plain text. Since ModuleKit 2.5.
public struct ModuleTranscriptionFeatures: OptionSet, Hashable, Sendable {
    public let rawValue: Int

    public init(rawValue: Int) {
        self.rawValue = rawValue
    }

    /// Returns when each word was spoken (`ModuleTranscriptionResult.words`).
    public static let wordTimestamps = ModuleTranscriptionFeatures(rawValue: 1 << 0)
    /// Favors the terms of the user's dictionary (`ModuleTranscriptionRequest.vocabulary`).
    public static let vocabulary = ModuleTranscriptionFeatures(rawValue: 1 << 1)
}

/// Where a model's files and memory are. Since ModuleKit 2.5.
public enum ModuleTranscriptionModelState: Equatable, Sendable {
    case notDownloaded
    /// `fraction` from 0 to 1, or nil while it is not known.
    case downloading(fraction: Double?)
    case downloaded
    case loading
    case loaded
}

/// One transcription. Since ModuleKit 2.5.
public struct ModuleTranscriptionRequest: Sendable {
    /// The sample rate of `samples`.
    public static let sampleRate = 16_000

    /// The model to transcribe with, one of the engine's loaded models.
    public var modelID: String
    /// Mono audio at `sampleRate`, from -1 to 1.
    public var samples: [Float]
    /// One of the model's `languages`, or nil to let the model detect the language.
    public var language: String?
    /// Terms from the user's dictionary to favor. Empty unless the model has
    /// the `.vocabulary` feature.
    public var vocabulary: [String]
    /// Whether the app uses `ModuleTranscriptionResult.words`. False unless the
    /// model has the `.wordTimestamps` feature.
    public var wantsWordTimestamps: Bool

    public init(
        modelID: String,
        samples: [Float],
        language: String? = nil,
        vocabulary: [String] = [],
        wantsWordTimestamps: Bool = false
    ) {
        self.modelID = modelID
        self.samples = samples
        self.language = language
        self.vocabulary = vocabulary
        self.wantsWordTimestamps = wantsWordTimestamps
    }

    /// The length of `samples` in seconds.
    public var duration: Double {
        Double(samples.count) / Double(Self.sampleRate)
    }
}

/// How far a transcription got. Since ModuleKit 2.5.
public struct ModuleTranscriptionProgress:
```

### Core Architecture Module: `Packages/TypeWhisperModuleKit/Sources/TypeWhisperModuleKit/UserDataLifecycle.swift`
```
import Foundation

/// Gives a module a folder for its files and lets it erase and export its
/// own data with the user's data.
///
/// Data a module keeps in the app's preferences or in `dataFolder(forModuleID:)`
/// is erased and exported with them anyway. Register for data kept anywhere
/// else, or for data that needs its own export format.
@MainActor
public protocol UserDataLifecycle: AnyObject {
    /// The folder for a module's files, `Modules/<id>/` in the app's
    /// Application Support folder, created if needed. Each edition and the
    /// development build of the app has its own. Erasing all data deletes it,
    /// and a data export contains it, except its `models` folder: keep files
    /// there that can be downloaded again, such as models (since ModuleKit 2.5).
    ///
    /// - Parameter id: Letters, digits, dots, hyphens and underscores, at most
    ///   128 characters, like `ModuleUserData.id`. Identifiers that differ only
    ///   in case can share a folder.
    /// - Throws: For another identifier, or when the folder cannot be created.
    func dataFolder(forModuleID id: String) throws -> URL

    /// Registers a module's data. A later registration with the same
    /// identifier replaces the earlier one.
    func register(_ userData: ModuleUserData)
}

/// How the app erases and exports one module's data.
public struct ModuleUserData: Identifiable, Sendable {
    /// Also the folder of the exported files, so letters, digits, dots,
    /// hyphens and underscores only, at most 128 characters.
    public let id: String
    /// Runs when the user erases all data, before the app deletes its own.
    public let erase: @MainActor @Sendable () async throws -> Void
    /// Returns the files to add to a data export, by file name. A name with a
    /// path separator is left out; names that differ only in case fail the export.
    public let export: @MainActor @Sendable () async throws -> [String: Data]

    public init(
        id: String,
        erase: @escaping @MainActor @Sendable () async throws -> Void,
        export: @escaping @MainActor @Sendable () async throws -> [String: Data]
    ) {
        self.id = id
        self.erase = erase
        self.export = export
    }
}

```

### Core Architecture Module: `TypeWhisper/Services/AudioEngineRecoverySupport.swift`
```
import Foundation
import AudioToolbox
import CoreGraphics
import os

enum AudioEngineRecoveryAction: Equatable {
    case none
    case performImmediateRecovery
    case schedule(generation: UInt64, delay: TimeInterval)
    case fail(AudioEngineRecoveryFailure)
}

enum AudioEngineRecoveryFailure: Equatable {
    case configurationChangeBurstLimitExceeded
}

enum AudioEngineRecoveryPolicy {
    static let configurationDebounce: TimeInterval = 0.15
    // Real BT-default/headset repros continue posting self-induced config
    // changes ~700ms after each successful restart, so the filter needs to
    // cover more than the initial engine.start() call itself. We defer a
    // single recovery until this window expires instead of immediately
    // re-entering the startup path.
    static let configurationChangeQuiescence: TimeInterval = 1.0
    static let configurationChangeBurstWindow: TimeInterval = 5.0
    static let configurationChangeBurstLimit = 4

    /// Backoff schedule used by the asynchronous observer-based recovery path,
    /// which runs on a dedicated dispatch queue. Blocking sleeps here are
    /// safe because they do not stall the main thread.
    static let retryBackoff: [TimeInterval] = [0.15, 0.30, 0.50]

    /// Bounded backoff used when the retry loop executes on the main thread
    /// (e.g. from `AudioRecordingService.startRecording()` or the selected
    /// input device validation). A single short wait keeps UI responsive;
    /// longer recovery is delegated to the observer path on the recovery
    /// queue. See release review M1.
    static let mainThreadRetryBackoff: [TimeInterval] = [0.05]

    /// Returns the appropriate backoff schedule for the current thread.
    static func retryBackoffForCurrentThread() -> [TimeInterval] {
        Thread.isMainThread ? mainThreadRetryBackoff : retryBackoff
    }

    private static let retryableOSStatusCodes: Set<OSStatus> = [
        kAudioUnitErr_FormatNotSupported,
        kAudioUnitErr_InvalidElement,
        kAudioHardwareBadDeviceError,
    ]

    /// AVFoundation reports CoreAudio failures in this domain with the OSStatus as the code.
    static let avfAudioErrorDomain = "com.apple.coreaudio.avfaudio"

    /// '!dev': the engine was bound to an audio device that no longer exists. Without an
    /// explicit device, `AVAudioEngine` follows the system default route, and after an undock
    /// or sleep that route can keep pointing at the vanished device until the app relaunches
    /// (#1859). A retry should therefore bind the engine to the current default input itself.
    static func isMissingDevice(error: Error) -> Bool {
        extractOSStatus(from: error) == kAudioHardwareBadDeviceError
    }

    static func isRetryable(error: Error) -> Bool {
        let nsError = error as NSError
        if nsError.domain == AudioEngineRecoveryErrorDomains.avfException
            || nsError.domain == AudioEngineRecoveryErrorDomains.transientFormatMismatch {
            return true
        }

        let detail = nsError.localizedDescription
        return isRetryable(detail: detail, osStatus: extractOSStatus(from: error))
    }

    static func isRetryable(detail: String, osStatus: OSStatus?) -> Bool {
        if let osStatus, retryableOSStatusCodes.contains(osStatus) {
            return true
        }

        let lowercasedDetail = detail.lowercased()
        return lowercasedDetail.contains("config change pending")
            || lowercasedDetail.contains("format mismatch")
            || lowercasedDetail.contains("error -10868")
            || lowercasedDetail.contains("error -10877")
    }

    static func extractOSStatus(from error: Error) -> OSStatus? {
        let nsError = error as NSError
        if nsError.domain == NSOSStatusErrorDomain || nsError.domain == avfAudioErrorDomain {
            return OSStatus(truncatingIfNeeded: nsError.code)
        }

        let detail = nsError.localizedDescription
        if detail.contains("-10868") { return kAudioUnitErr_FormatNotSupported }
        if detail.contains("-10877") { return kAudioUnitErr_InvalidElement }
        return nil
    }
}

/// Bounds how often the armed microphone pre-roll input is re-armed after its stream
/// stalled, was reconfigured by the system, or failed to start. Every failure waits a little
/// longer, and a burst of failures disarms the pre-roll until something external (setting,
/// device change, wake, a recording that worked) calls `reset()`. The normal prewarm and
/// cold-start paths keep working while it is disarmed.
struct MicrophonePrerollRearmPolicy: Equatable {
    enum Decision: Equatable {
        case retry(after: TimeInterval)
        case giveUp
    }

    static let maximumFailuresInWindow = 3
    static let failureWindow: TimeInterval = 60
    static let retryBackoff: [TimeInterval] = [0.5, 2, 5]

    private var failureTimestamps: [TimeInterval] = []
    private(set) var hasGivenUp = false

    mutating func recordFailure(at timestamp: TimeInterval) -> Decision {
        failureTimestamps.removeAll { timestamp - $0 > Self.failureWindow }
        failureTimestamps.append(timestamp)
        guard failureTimestamps.count <= Self.maximumFailuresInWindow else {
            hasGivenUp = true
            return .giveUp
        }
        return .retry(after: Self.retryBackoff[min(failureTimestamps.count, Self.retryBackoff.count) - 1])
    }

    mutating func reset() {
        failureTimestamps.removeAll()
        hasGivenUp = false
    }

    /// A recording that delivered audio proves the input works, so earlier failures (and a
    /// given-up state, which keeps the pre-roll off until something external changes) no
    /// longer apply. Cold-start recordings never claim an armed stream, so they report here.
    mutating func noteWorkingRecording() {
        reset()
    }
}

/// Tracks stops that are still draining a recording. The recording is already inactive and
/// its engine already detached while a stop waits out the short-speech grace and finalizes,
/// yet the stop still owns the capture path. Input preparation (which would arm a second
/// stream) stays blocked until every stop has finished. A counter keeps overlapping stops
/// from releasing each other.
///
/// A Bluetooth release stop does not block preparation: it re-arms nothing, invalidates any
/// in-flight preparation itself and waits for its cleanup, so a preparation that overlaps it
/// is cancelled and cleaned up rather than colliding with a re-arm. Such a stop must not
/// re-arm the input afterwards either, which is why it never leaves a rejected request behind.
///
/// A preparation request that the stop gate rejects is remembered, because nothing else
/// retries it (for example a preference change while a stop drains, or a Bluetooth release
/// stop that schedules no follow-up). The last stop to finish reports it so the caller can
/// run the preparation once; the flag clears when a preparation pass runs with the gate open.
struct RecordingStopTracker: Equatable {
    private var activeStops = 0
    private var blockingStops = 0
    private(set) var hasRejectedPreparation = false

    var isStopping: Bool { blockingStops > 0 }

    mutating func begin(blocksPreparation: Bool = true) {
        activeStops += 1
        if blocksPreparation { blockingStops += 1 }
    }

    /// Returns true when this ended the last stop while a preparation request was rejected
    /// in the meantime, so the caller should run the preparation once.
    @discardableResult
    mutating func end(blocksPreparation: Bool = true) -> Bool {
        activeStops = max(0, activeStops - 1)
        if blocksPreparation { blockingStops = max(0, blockingStops - 1) }
        return activeStops == 0 && hasRejectedPreparation
    }

    /// Whether preparing or arming a microphone input is allowed right now.
    func allowsInputPreparation(isRecordingActive: Bool) -> Bool {
        !isRecordingActive && !isStopping
    }

    /// Gate check for a preparation request. A request rejected while a stop is draining is
    /// remembered for `end()`.
    mutating func evaluatePreparationRequest(isRecordingActive: Bool) -> Bool {
        let allowed = allowsInputPreparation(isRecordingActive: isRecordingActive)
        if !allowed, isStopping {
            hasRejectedPreparation = true
        }
        return allowed
    }

    /// A preparation pass is running with the gate open and re-evaluates eligibility itself,
    /// so a remembered request is satisfied.
    mutating func consumeRejectedPreparation() {
        hasRejectedPreparation = false
    }
}

/// A re-arm that cannot store its stream (slot taken, preparation generation changed) must
/// only disarm the capture it set up itself. When a different prepared stream is already
/// armed, disarming globally would route that stream's idle audio into the recording buffers.
enum MicrophonePrerollRearmStoreFailurePolicy {
    static func shouldDisarmCapture(otherStreamingInputIsPrepared: Bool) -> Bool {
        !otherStreamingInputIsPrepared
    }
}

/// Whether the armed pre-roll input still belongs to the route a recording is about to use.
/// Automatic selection follows the system default, which can change between watchdog ticks:
/// the recording then selects another route while the old input stays armed, and the global
/// armed flag would route the new route's audio into the pre-roll ring instead of the recording.
enum MicrophonePrerollRouteConsistencyPolicy {
    enum ArmedInput: Equatable {
        /// Built-in default input kept running through the engine path.
        case engine(defaultInputDeviceID: AudioDeviceID)
        /// Input-only HAL session for one device.
        case inputOnly(deviceID: AudioDeviceID)
    }

    /// `currentEngineDeviceID` is the system default input that is currently eligible for the
    /// engine pre-roll (nil when none is).
    static func armedInputMatches(
        _ armedInput: ArmedInput,
        route: AudioInputCapture
```

### Core Architecture Module: `TypeWhisper/Services/ClamshellStateProvider.swift`
```
import Foundation
import IOKit

// MARK: - Protocol

/// Abstraction for querying MacBook clamshell (lid) state.
///
/// On MacBooks with Apple Silicon or T2 chips, closing the lid physically
/// disconnects the built-in microphone for privacy. However, CoreAudio still
/// reports the device as connected. This provider lets callers check whether
/// the lid is closed so they can treat the built-in mic as unavailable and
/// trigger failover to an external microphone (see #888).
protocol ClamshellStateProviding: AnyObject, Sendable {
    /// Returns `true` when the MacBook lid is closed (clamshell mode).
    ///
    /// On desktop Macs (iMac, Mac mini, Mac Studio, Mac Pro) where no lid
    /// exists, this always returns `false`.
    func isLidClosed() -> Bool
}

// MARK: - IOKit Implementation

/// Boundary around the IORegistry calls used to obtain the clamshell state.
///
/// Keeping this small makes the production registry path testable without
/// depending on the hardware state of the Mac running the tests.
protocol IOKitRegistryQuerying: AnyObject, Sendable {
    func property(forServiceNamed serviceName: String, named propertyName: String) -> Any?
}

final class IOKitRegistry: IOKitRegistryQuerying, @unchecked Sendable {
    func property(forServiceNamed serviceName: String, named propertyName: String) -> Any? {
        let service = IOServiceGetMatchingService(
            kIOMainPortDefault,
            IOServiceMatching(serviceName)
        )
        guard service != IO_OBJECT_NULL else {
            return nil
        }
        defer { IOObjectRelease(service) }

        return IORegistryEntryCreateCFProperty(
            service,
            propertyName as CFString,
            kCFAllocatorDefault,
            0
        )?.takeRetainedValue()
    }
}

/// Production implementation that reads the clamshell state from IOKit's
/// `IOPMrootDomain` service in the IORegistry.
final class IOKitClamshellStateProvider: ClamshellStateProviding, @unchecked Sendable {
    private static let rootDomainServiceName = "IOPMrootDomain"
    private static let clamshellStatePropertyName = "AppleClamshellState"
    private let registry: IOKitRegistryQuerying

    init(registry: IOKitRegistryQuerying = IOKitRegistry()) {
        self.registry = registry
    }

    func isLidClosed() -> Bool {
        guard let property = registry.property(
            forServiceNamed: Self.rootDomainServiceName,
            named: Self.clamshellStatePropertyName
        ) else {
            return false
        }

        if let boolVal = property as? Bool {
            return boolVal
        } else if let numVal = property as? NSNumber {
            return numVal.boolValue
        }
        return false
    }
}

```

### Core Architecture Module: `TypeWhisper/Services/CoreAudioHALCallbackContext.c`
```
#include "CoreAudioHALCallbackContext.h"

#include <stdatomic.h>
#include <stddef.h>
#include <stdlib.h>
#include <string.h>

struct CoreAudioHALCallbackContext {
    _Atomic(unsigned long long) state;
    void *payload;
};

_Static_assert(ATOMIC_LLONG_LOCK_FREE == 2,
               "CoreAudio callback context requires a lock-free C11 atomic word");

#define CORE_AUDIO_HAL_CALLBACK_CLOSED ((unsigned long long)1)
#define CORE_AUDIO_HAL_CALLBACK_TEARDOWN_CLAIMED ((unsigned long long)2)
#define CORE_AUDIO_HAL_CALLBACK_DESTROY_SEALED ((unsigned long long)4)
#define CORE_AUDIO_HAL_CALLBACK_IN_FLIGHT_INCREMENT ((unsigned long long)8)
#define CORE_AUDIO_HAL_CALLBACK_IN_FLIGHT_MASK (~((unsigned long long)7))

CoreAudioHALCallbackContext *CoreAudioHALCallbackContextCreate(void *payload) {
    if (payload == NULL) {
        return NULL;
    }

    CoreAudioHALCallbackContext *context = calloc(1, sizeof(*context));
    if (context == NULL) {
        return NULL;
    }

    atomic_init(&context->state, CORE_AUDIO_HAL_CALLBACK_CLOSED);
    context->payload = payload;
    return context;
}

void CoreAudioHALCallbackContextDestroy(CoreAudioHALCallbackContext *context) {
    free(context);
}

bool CoreAudioHALCallbackContextOpen(CoreAudioHALCallbackContext *context) {
    unsigned long long observed = atomic_load_explicit(&context->state, memory_order_acquire);

    for (;;) {
        if ((observed & CORE_AUDIO_HAL_CALLBACK_TEARDOWN_CLAIMED) != 0) {
            return false;
        }
        if ((observed & CORE_AUDIO_HAL_CALLBACK_CLOSED) == 0) {
            return true;
        }
        // Defensively prevent future callers from reopening a reused context
        // while a callback is still observing its closed state.
        if ((observed & CORE_AUDIO_HAL_CALLBACK_IN_FLIGHT_MASK) != 0) {
            return false;
        }

        const unsigned long long desired = observed & ~CORE_AUDIO_HAL_CALLBACK_CLOSED;
        if (atomic_compare_exchange_weak_explicit(
                &context->state,
                &observed,
                desired,
                memory_order_release,
                memory_order_acquire)) {
            return true;
        }
    }
}

bool CoreAudioHALCallbackContextEnter(
    CoreAudioHALCallbackContext *context,
    void **payload
) {
    unsigned long long observed = atomic_load_explicit(&context->state, memory_order_acquire);

    for (;;) {
        if ((observed & CORE_AUDIO_HAL_CALLBACK_DESTROY_SEALED) != 0) {
            *payload = NULL;
            return false;
        }

        // Rejected callbacks count too: they still dereference this context while
        // observing the closed gate and must finish before it is destroyed.
        if ((observed & CORE_AUDIO_HAL_CALLBACK_IN_FLIGHT_MASK) == CORE_AUDIO_HAL_CALLBACK_IN_FLIGHT_MASK) {
            *payload = NULL;
            return false;
        }

        const unsigned long long desired = observed + CORE_AUDIO_HAL_CALLBACK_IN_FLIGHT_INCREMENT;
        if (atomic_compare_exchange_weak_explicit(
                &context->state,
                &observed,
                desired,
                memory_order_acq_rel,
                memory_order_acquire)) {
            *payload = (observed & CORE_AUDIO_HAL_CALLBACK_CLOSED) == 0 ? context->payload : NULL;
            return true;
        }
    }
}

void CoreAudioHALCallbackContextLeave(CoreAudioHALCallbackContext *context) {
    atomic_fetch_sub_explicit(
        &context->state,
        CORE_AUDIO_HAL_CALLBACK_IN_FLIGHT_INCREMENT,
        memory_order_release
    );
}

bool CoreAudioHALCallbackContextBeginTeardown(CoreAudioHALCallbackContext *context) {
    unsigned long long observed = atomic_load_explicit(&context->state, memory_order_acquire);

    for (;;) {
        if ((observed & CORE_AUDIO_HAL_CALLBACK_TEARDOWN_CLAIMED) != 0) {
            return false;
        }

        const unsigned long long desired = observed |
            CORE_AUDIO_HAL_CALLBACK_CLOSED |
            CORE_AUDIO_HAL_CALLBACK_TEARDOWN_CLAIMED;
        if (atomic_compare_exchange_weak_explicit(
                &context->state,
                &observed,
                desired,
                memory_order_acq_rel,
                memory_order_acquire)) {
            return true;
        }
    }
}

bool CoreAudioHALCallbackContextIsDrained(CoreAudioHALCallbackContext *context) {
    const unsigned long long state = atomic_load_explicit(&context->state, memory_order_acquire);
    return (state & CORE_AUDIO_HAL_CALLBACK_IN_FLIGHT_MASK) == 0;
}

bool CoreAudioHALCallbackContextSealForDestruction(CoreAudioHALCallbackContext *context) {
    unsigned long long observed = atomic_load_explicit(&context->state, memory_order_acquire);

    for (;;) {
        if ((observed & CORE_AUDIO_HAL_CALLBACK_TEARDOWN_CLAIMED) == 0) {
            return false;
        }
        if ((observed & CORE_AUDIO_HAL_CALLBACK_DESTROY_SEALED) != 0) {
            return true;
        }
        if ((observed & CORE_AUDIO_HAL_CALLBACK_IN_FLIGHT_MASK) != 0) {
            return false;
        }

        const unsigned long long desired = observed | CORE_AUDIO_HAL_CALLBACK_DESTROY_SEALED;
        if (atomic_compare_exchange_weak_explicit(
                &context->state,
                &observed,
                desired,
                memory_order_acq_rel,
                memory_order_acquire)) {
            return true;
        }
    }
}

// MARK: - Realtime input render state

#define CORE_AUDIO_HAL_INPUT_MAX_CHANNELS ((uint32_t)64)
#define CORE_AUDIO_HAL_INPUT_MAX_FRAMES_PER_SLICE ((uint32_t)1 << 20)
#define CORE_AUDIO_HAL_INPUT_MAX_RING_CAPACITY ((uint64_t)1 << 27)
#define CORE_AUDIO_HAL_INPUT_CACHE_LINE 64

_Static_assert(ATOMIC_INT_LOCK_FREE == 2,
               "CoreAudio input render state requires lock-free 32-bit atomics");

struct CoreAudioHALInputRenderState {
    // Written before the callback gate opens, read-only afterwards.
    uint32_t channelCount;
    uint32_t maximumFramesPerSlice;
    CoreAudioHALInputRenderProc renderProc;
    void *renderContext;
    AudioBufferList *bufferList;
    float *renderStorage;
    const float **renderChannels;
    float *ring;
    uint64_t ringCapacity;
    uint64_t ringMask;

    // Monotonic slot indices. The producer owns writeIndex, the consumer owns readIndex.
    _Alignas(CORE_AUDIO_HAL_INPUT_CACHE_LINE) _Atomic(uint64_t) writeIndex;
    _Alignas(CORE_AUDIO_HAL_INPUT_CACHE_LINE) _Atomic(uint64_t) readIndex;

    _Alignas(CORE_AUDIO_HAL_INPUT_CACHE_LINE) _Atomic(uint64_t) droppedFrames;
    _Atomic(uint64_t) renderFailures;
    _Atomic(int32_t) lastRenderFailureStatus;
};

CoreAudioHALInputRenderState *CoreAudioHALInputRenderStateCreate(
    uint32_t channelCount,
    CoreAudioHALInputRenderProc renderProc,
    void *renderContext
) {
    if (channelCount == 0 || channelCount > CORE_AUDIO_HAL_INPUT_MAX_CHANNELS ||
        renderProc == NULL || renderContext == NULL) {
        return NULL;
    }

    void *memory = NULL;
    if (posix_memalign(&memory, CORE_AUDIO_HAL_INPUT_CACHE_LINE, sizeof(CoreAudioHALInputRenderState)) != 0) {
        return NULL;
    }
    memset(memory, 0, sizeof(CoreAudioHALInputRenderState));

    CoreAudioHALInputRenderState *state = memory;
    state->channelCount = channelCount;
    state->renderProc = renderProc;
    state->renderContext = renderContext;
    atomic_init(&state->writeIndex, 0);
    atomic_init(&state->readIndex, 0);
    atomic_init(&state->droppedFrames, 0);
    atomic_init(&state->renderFailures, 0);
    atomic_init(&state->lastRenderFailureStatus, noErr);
    return state;
}

void CoreAudioHALInputRenderStateDestroy(CoreAudioHALInputRenderState *state) {
    free(state->bufferList);
    free(state->renderStorage);
    free((void *)state->renderChannels);
    free(state->ring);
    free(state);
}

bool CoreAudioHALInputRenderStatePrepare(
    CoreAudioHALInputRenderState *state,
    uint32_t maximumFramesPerSlice,
    uint64_t minimumRingCapacitySamples
) {
    if (state->bufferList != NULL ||
        maximumFramesPerSlice == 0 ||
        maximumFramesPerSlice > CORE_AUDIO_HAL_INPUT_MAX_FRAMES_PER_SLICE) {
        return false;
    }

    const uint64_t channelCount = state->channelCount;
    // Each slice is stored as one header slot followed by planar channel samples.
    const uint64_t largestPacket = 1 + (uint64_t)maximumFramesPerSlice * channelCount;
    uint64_t requiredCapacity = minimumRingCapacitySamples;
    if (requiredCapacity < largestPacket * 4) {
        requiredCapacity = largestPacket * 4;
    }
    uint64_t ringCapacity = 1;
    while (ringCapacity < requiredCapacity) {
        ringCapacity <<= 1;
        if (ringCapacity > CORE_AUDIO_HAL_INPUT_MAX_RING_CAPACITY) {
            return false;
        }
    }

    const size_t bufferListSize = offsetof(AudioBufferList, mBuffers) + (size_t)channelCount * sizeof(AudioBuffer);
    AudioBufferList *bufferList = calloc(1, bufferListSize);
    float *renderStorage = calloc((size_t)maximumFramesPerSlice * (size_t)channelCount, sizeof(float));
    const float **renderChannels = calloc((size_t)channelCount, sizeof(const float *));
    float *ring = calloc((size_t)ringCapacity, sizeof(float));
    if (bufferList == NULL || renderStorage == NULL || renderChannels == NULL || ring == NULL) {
        free(bufferList);
        free(renderStorage);
        free((void *)renderChannels);
        free(ring);
        return false;
    }

    bufferList->mNumberBuffers = state->channelCount;
    for (uint32_t channel = 0; channel < state->channelCount; channel++) {
        bufferList->mBuffers[channel].mNumberChannels = 1;
        bufferList->mBuffers[channel].mDataByteSize = 0;
        bufferList->mBuffers[channel].mData = renderStorage + (size_t)channel * maximumFramesPerSlice;
    }

    state->maximumFramesPerSlice = maximumFramesPerSlice;
    state->renderStorage = renderStorage;
    state->renderChannels = renderChannels;
    state->ring = ring;
    state->ringCapacity = ringCapacity;
    s
```

### Core Architecture Module: `TypeWhisper/Services/CoreAudioHALCallbackContext.h`
```
#pragma once

#include <AudioToolbox/AudioToolbox.h>
#include <stdbool.h>
#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

typedef struct CoreAudioHALCallbackContext CoreAudioHALCallbackContext;

CoreAudioHALCallbackContext * _Nullable CoreAudioHALCallbackContextCreate(void * _Nonnull payload);
void CoreAudioHALCallbackContextDestroy(CoreAudioHALCallbackContext * _Nonnull context);

bool CoreAudioHALCallbackContextOpen(CoreAudioHALCallbackContext * _Nonnull context);
/// Marks a callback in flight. `payload` is NULL when the gate is closed.
/// A successful caller must always invoke `CoreAudioHALCallbackContextLeave`.
bool CoreAudioHALCallbackContextEnter(
    CoreAudioHALCallbackContext * _Nonnull context,
    void * _Nullable * _Nonnull payload
);
void CoreAudioHALCallbackContextLeave(CoreAudioHALCallbackContext * _Nonnull context);

/// Atomically closes the callback gate and claims teardown. Only the first caller succeeds.
bool CoreAudioHALCallbackContextBeginTeardown(CoreAudioHALCallbackContext * _Nonnull context);
bool CoreAudioHALCallbackContextIsDrained(CoreAudioHALCallbackContext * _Nonnull context);
/// Atomically verifies the context is drained and prevents future callback admission.
bool CoreAudioHALCallbackContextSealForDestruction(CoreAudioHALCallbackContext * _Nonnull context);

// MARK: - Realtime input render state

/// Pulls one input slice into `ioData`. Runs on the CoreAudio IO thread and must not
/// allocate, lock, log, or call into Objective-C or Swift runtime machinery.
typedef OSStatus (*CoreAudioHALInputRenderProc)(
    void * _Nonnull context,
    AudioUnitRenderActionFlags * _Nonnull ioActionFlags,
    const AudioTimeStamp * _Nonnull inTimeStamp,
    UInt32 inBusNumber,
    UInt32 inNumberFrames,
    AudioBufferList * _Nonnull ioData
);

/// Preallocated render storage plus a lock-free single-producer/single-consumer ring.
/// The realtime IO callback is the only producer; one serial delivery queue is the only
/// consumer. Slices are stored as packets so the consumer sees the exact callback slicing.
typedef struct CoreAudioHALInputRenderState CoreAudioHALInputRenderState;

CoreAudioHALInputRenderState * _Nullable CoreAudioHALInputRenderStateCreate(
    uint32_t channelCount,
    CoreAudioHALInputRenderProc _Nonnull renderProc,
    void * _Nonnull renderContext
);
/// Must only be called once no callback can reach the state anymore.
void CoreAudioHALInputRenderStateDestroy(CoreAudioHALInputRenderState * _Nonnull state);

/// Allocates render buffers and the ring. Must happen before the callback gate opens.
bool CoreAudioHALInputRenderStatePrepare(
    CoreAudioHALInputRenderState * _Nonnull state,
    uint32_t maximumFramesPerSlice,
    uint64_t minimumRingCapacitySamples
);
uint64_t CoreAudioHALInputRenderStateRingCapacity(CoreAudioHALInputRenderState * _Nonnull state);

/// Production render proc: `context` is the `AudioUnit` to pull input from.
OSStatus CoreAudioHALInputAudioUnitRender(
    void * _Nonnull context,
    AudioUnitRenderActionFlags * _Nonnull ioActionFlags,
    const AudioTimeStamp * _Nonnull inTimeStamp,
    UInt32 inBusNumber,
    UInt32 inNumberFrames,
    AudioBufferList * _Nonnull ioData
);

/// AURenderCallback for input-only HAL capture. `inRefCon` is a CoreAudioHALCallbackContext
/// whose payload is a prepared CoreAudioHALInputRenderState.
OSStatus CoreAudioHALInputRenderCallback(
    void * _Nonnull inRefCon,
    AudioUnitRenderActionFlags * _Nonnull ioActionFlags,
    const AudioTimeStamp * _Nonnull inTimeStamp,
    UInt32 inBusNumber,
    UInt32 inNumberFrames,
    AudioBufferList * _Nullable ioData
);

/// Producer side. Rejects the whole slice and counts its frames as dropped when full.
bool CoreAudioHALInputRenderStateWriteSlice(
    CoreAudioHALInputRenderState * _Nonnull state,
    const float * _Nonnull const * _Nonnull channels,
    uint32_t frameCount
);
/// Consumer side. Returns the frame count of the oldest slice, or 0 when the ring is empty.
uint32_t CoreAudioHALInputRenderStatePeekSliceFrameCount(CoreAudioHALInputRenderState * _Nonnull state);
/// Consumer side. Discards the oldest slice, counts its frames as dropped, and returns them.
uint32_t CoreAudioHALInputRenderStateSkipSlice(CoreAudioHALInputRenderState * _Nonnull state);
/// Consumer side. Copies the oldest slice into non-interleaved `channels` and returns
/// its frame count, or 0 when the ring is empty.
uint32_t CoreAudioHALInputRenderStateReadSlice(
    CoreAudioHALInputRenderState * _Nonnull state,
    float * _Nonnull const * _Nonnull channels,
    uint32_t frameCapacity
);
/// Returns and resets the number of frames lost to ring overflow or oversized slices.
uint64_t CoreAudioHALInputRenderStateTakeDroppedFrames(CoreAudioHALInputRenderState * _Nonnull state);
/// Returns and resets the number of failed render calls and reports the latest status.
uint64_t CoreAudioHALInputRenderStateTakeRenderFailures(
    CoreAudioHALInputRenderState * _Nonnull state,
    OSStatus * _Nonnull lastStatus
);

#ifdef __cplusplus
}
#endif

```

### Core Architecture Module: `TypeWhisper/Services/Modules/ModuleEngineOffers.swift`
```
import Foundation

/// A module's transcription engine that runs on this Mac and only lacks
/// Premium, offered in Discover next to the catalog's plugins.
struct ModuleEngineOffer: Identifiable, Equatable {
    /// The engine's identifier, which is also the identifier of its page in the Integrations settings.
    let id: String
    let name: String
    /// The engine's own line, or the app's generic one.
    let summary: String
    /// Why the engine cannot be used now.
    let reason: String
}

/// An entry of the Discover list: a catalog plugin or a module engine.
enum DiscoverListEntry<Plugin>: Identifiable where Plugin: Identifiable, Plugin.ID == String {
    case plugin(Plugin)
    case moduleEngine(ModuleEngineOffer)

    var id: String {
        switch self {
        case .plugin(let plugin): "plugin:\(plugin.id)"
        case .moduleEngine(let offer): "module-engine:\(offer.id)"
        }
    }
}

enum ModuleEngineOffers {
    /// The engine's own summary, else a line that fits any module engine.
    static func summary(of snapshot: ModuleTranscriptionEngineAdapter.Snapshot) -> String {
        snapshot.summary.isEmpty ? genericSummary : snapshot.summary
    }

    static var genericSummary: String {
        localizedAppText(
            "Speech to text that runs on this Mac.",
            de: "Spracherkennung, die auf diesem Mac läuft.",
            ja: "このMacで動作する音声認識です。",
            zh: "在这台 Mac 上运行的语音转文字。",
            es: "Voz a texto que funciona en este Mac.",
            ru: "Распознавание речи, работающее на этом Mac."
        )
    }

    /// The module engines that only lack Premium. None while the managed settings hide optional prompts,
    /// as the Premium page then offers no purchase either, and none the managed settings refuse.
    @MainActor
    static func offers(
        in plugins: [LoadedPlugin],
        policyRefusals: [String: String],
        suppressesOptionalPrompts: Bool
    ) -> [ModuleEngineOffer] {
        guard !suppressesOptionalPrompts else { return [] }
        return plugins.compactMap { plugin in
            guard policyRefusals[plugin.id] == nil, let adapter = plugin.moduleEngineAdapter else { return nil }
            let snapshot = adapter.snapshot
            guard snapshot.availability.needsPremium, let reason = snapshot.availability.unavailableReason else {
                return nil
            }
            return ModuleEngineOffer(
                id: plugin.id,
                name: snapshot.displayName,
                summary: summary(of: snapshot),
                reason: reason
            )
        }
    }

    /// Whether the search text finds the offer: in its name, its summary or its category.
    static func matches(_ offer: ModuleEngineOffer, query: String, categoryTitles: [String]) -> Bool {
        let query = query.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !query.isEmpty else { return true }
        return offer.name.localizedCaseInsensitiveContains(query)
            || offer.summary.localizedCaseInsensitiveContains(query)
            || categoryTitles.contains { $0.localizedCaseInsensitiveContains(query) }
    }

    /// Puts each offer right after the last plugin whose name starts with the same word, so an engine
    /// sits next to the plugins of its provider. An offer with no such plugin goes to the top.
    static func merge<Plugin>(
        _ offers: [ModuleEngineOffer],
        into plugins: [Plugin],
        name: (Plugin) -> String
    ) -> [DiscoverListEntry<Plugin>] {
        var entries = plugins.map { DiscoverListEntry<Plugin>.plugin($0) }
        var topCount = 0
        for offer in offers {
            let word = firstWord(of: offer.name)
            let lastMatch = word.isEmpty ? nil : entries.lastIndex { entry in
                guard case .plugin(let plugin) = entry else { return false }
                return firstWord(of: name(plugin)) == word
            }
            if let lastMatch {
                entries.insert(.moduleEngine(offer), at: lastMatch + 1)
            } else {
                entries.insert(.moduleEngine(offer), at: topCount)
                topCount += 1
            }
        }
        return entries
    }

    /// The first word of a name, ignoring case and punctuation: "Acme Speech (Local)" gives "acme".
    static func firstWord(of name: String) -> String {
        name.split { !$0.isLetter && !$0.isNumber }.first.map { $0.lowercased() } ?? ""
    }
}

extension LoadedPlugin {
    /// The adapter of a module's transcription engine, or nil for a plugin bundle.
    var moduleEngineAdapter: ModuleTranscriptionEngineAdapter? {
        origin == .module ? instance as? ModuleTranscriptionEngineAdapter : nil
    }
}

```

### Core Architecture Module: `TypeWhisper/Services/Modules/ModuleTranscriptionEngineAdapter.swift`
```
import Combine
import Foundation
import os
import SwiftUI
import TypeWhisperModuleKit
import TypeWhisperPluginSDK

/// Presents a module's transcription engine to the app as the engine of a
/// built-in plugin.
///
/// `PluginManager` registers it with a local manifest, so the engine pickers,
/// dictation, the Recorder, file transcription, watch folders, the local API
/// and the managed settings treat it like the engine of a plugin. Modules
/// depend on ModuleKit only; this type keeps the plugin interface in the app.
///
/// The engine's state lives on the main actor. The adapter keeps a copy that
/// it refreshes when the engine reports a change, because the plugin interface
/// is also read from other threads.
final class ModuleTranscriptionEngineAdapter: NSObject,
    DictionaryTermHintSourceProgressTranscriptionEnginePlugin,
    TranscriptionModelCatalogProviding,
    DictionaryTermsCapabilityProviding,
    HostLanguageDetectionEnginePlugin,
    PluginSettingsActivityReporting,
    PluginDownloadedModelManaging,
    PluginAuthRoleStatusProviding,
    PassiveModelRestoreProviding,
    @unchecked Sendable
{
    static var pluginId: String { "com.typewhisper.module-transcription-engine" }
    static var pluginName: String { "Module Transcription Engine" }

    /// The engine's state as the adapter last read it.
    struct Snapshot: Equatable, Sendable {
        var displayName: String
        var summary: String
        var availability: ModuleTranscriptionAvailability
        var models: [ModuleTranscriptionModel]
        var selectedModelID: String?

        @MainActor
        init(_ engine: any ModuleTranscriptionEngine) {
            displayName = engine.displayName
            summary = engine.summary.trimmingCharacters(in: .whitespacesAndNewlines)
            availability = engine.availability
            models = engine.models
            selectedModelID = engine.selectedModelID
        }

        var selectedModel: ModuleTranscriptionModel? {
            selectedModelID.flatMap { id in models.first { $0.id == id } }
        }

        var isAvailable: Bool { availability.isAvailable }

        /// The same state apart from download progress, which changes too
        /// often to notify the app about each step.
        func differsBeyondProgress(from other: Snapshot) -> Bool {
            func withoutProgress(_ snapshot: Snapshot) -> Snapshot {
                var copy = snapshot
                copy.models = copy.models.map { model in
                    var model = model
                    if case .downloading = model.state { model.state = .downloading(fraction: nil) }
                    return model
                }
                return copy
            }
            return withoutProgress(self) != withoutProgress(other)
        }
    }

    private struct State {
        var snapshot: Snapshot
        var host: (any HostServices)?
        /// Why the last preparation the app asked for failed, until the next one.
        var preparationError: String?
        /// The model a preparation the app asked for is getting ready, reported
        /// as an activity from the moment it was asked, so the app waits for it.
        var preparingModelID: String?
        var restorableModelID: String?
        /// The preparations the app asked for, so deactivating can stop them.
        var preparations: [UUID: Task<Void, Never>] = [:]
        /// The last preparation the app asked for. Only it ends the activity
        /// and reports its error; deactivating clears it.
        var currentPreparation: UUID?
        /// Counts deactivations. A transcription that started before one does
        /// not load its model again, even when the engine is active again.
        var activation = 0
    }

    let engine: any ModuleTranscriptionEngine
    /// Called on the main actor after the engine's state changed beyond download progress.
    var onStateChange: (@MainActor () -> Void)?

    private let state: OSAllocatedUnfairLock<State>
    private let passiveRestore = PluginPassiveModelRestoreController()
    /// Main actor only.
    private var changeObservation: AnyCancellable?
    private let logger = Logger(subsystem: AppConstants.loggerSubsystem, category: "ModuleTranscriptionEngine")

    @MainActor
    init(engine: any ModuleTranscriptionEngine) {
        self.engine = engine
        state = OSAllocatedUnfairLock(initialState: State(snapshot: Snapshot(engine)))
        super.init()
        changeObservation = engine.observeChanges { [weak self] in
            self?.refresh()
        }
    }

    /// Adapters are made with `init(engine:)`; the plugin loader never makes one.
    required override init() {
        preconditionFailure("ModuleTranscriptionEngineAdapter needs an engine.")
    }

    var snapshot: Snapshot {
        state.withLock { $0.snapshot }
    }

    /// Reads the engine's state again and tells the app when it changed.
    @MainActor
    func refresh() {
        let new = Snapshot(engine)
        let (old, host, restorableChanged) = state.withLock { state in
            let old = state.snapshot
            state.snapshot = new
            let restorable = Self.restorableModelID(in: new)
            let changed = restorable != state.restorableModelID
            state.restorableModelID = restorable
            return (old, state.host, changed)
        }
        if restorableChanged {
            persistRestorableModel(new, host: host)
        }
        if new.differsBeyondProgress(from: old) {
            onStateChange?()
        }
    }

    /// The selected model when its files are on this Mac, so it can load without a download.
    private static func restorableModelID(in snapshot: Snapshot) -> String? {
        guard let model = snapshot.selectedModel else { return nil }
        switch model.state {
        case .downloaded, .loading, .loaded:
            return model.id
        case .notDownloaded, .downloading:
            return nil
        }
    }

    /// Local plugins keep the model they restore under `loadedModel`; the app
    /// reads it to tell whether a selected engine can get ready.
    private func persistRestorableModel(_ snapshot: Snapshot, host: (any HostServices)?) {
        host?.setUserDefault(Self.restorableModelID(in: snapshot), forKey: "loadedModel")
    }

    // MARK: - TypeWhisperPlugin

    func activate(host: any HostServices) {
        let snapshot = state.withLock { state in
            state.host = host
            state.restorableModelID = Self.restorableModelID(in: state.snapshot)
            return state.snapshot
        }
        persistRestorableModel(snapshot, host: host)
        if host.shouldRestoreLoadedModelsPassively {
            requestPassiveModelRestore()
        }
    }

    func deactivate() {
        passiveRestore.cancel()
        let preparations = state.withLock { state in
            state.host = nil
            state.preparationError = nil
            state.preparingModelID = nil
            state.currentPreparation = nil
            state.activation += 1
            defer { state.preparations = [:] }
            return Array(state.preparations.values)
        }
        for preparation in preparations {
            preparation.cancel()
        }
        onMain { adapter in
            adapter.engine.unload()
            adapter.refresh()
        }
    }

    @MainActor
    var settingsView: AnyView? {
        engine.makeSettingsContent()
    }

    /// The engine's logo, or nil for the app's generic icon.
    @MainActor
    func makeIcon() -> AnyView? {
        engine.makeIcon()
    }

    // MARK: - TranscriptionEnginePlugin

    var providerId: String { engine.id }
    var providerDisplayName: String { snapshot.displayName }

    var isConfigured: Bool {
        let snapshot = snapshot
        return snapshot.isAvailable && snapshot.selectedModel?.state == .loaded
    }

    var transcriptionModels: [PluginModelInfo] { availableModels }

    var availableModels: [PluginModelInfo] {
        snapshot.models.map(Self.pluginModelInfo)
    }

    var downloadedModels: [PluginModelInfo] {
        snapshot.models.filter(Self.isDownloaded).map(Self.pluginModelInfo)
    }

    var selectedModelId: String? { snapshot.selectedModelID }

    func selectModel(_ modelId: String) {
        state.withLock { $0.preparationError = nil }
        onMain { adapter in
            adapter.engine.selectModel(modelId)
            adapter.refresh()
        }
    }

    var supportsTranslation: Bool { false }
    var supportsStreaming: Bool { false }

    var supportedLanguages: [String] {
        let snapshot = snapshot
        if let model = snapshot.selectedModel {
            return model.languages
        }
        var seen = Set<String>()
        return snapshot.models.flatMap(\.languages).filter { seen.insert($0).inserted }
    }

    @objc(supportedLanguagesForModelId:)
    func supportedLanguages(forModelId modelId: String?) -> [String] {
        model(withID: modelId)?.languages ?? supportedLanguages
    }

    var dictionaryTermsSupport: DictionaryTermsSupport {
        snapshot.selectedModel?.features.contains(.vocabulary) == true ? .supported : .unsupported
    }

    @objc(supportsDictionaryTermsForModelId:)
    func supportsDictionaryTerms(forModelId modelId: String?) -> NSNumber {
        NSNumber(value: model(withID: modelId)?.features.contains(.vocabulary) == true)
    }

    var languagesForHostDetection: [String] {
        guard let model = snapshot.selectedModel, !model.detectsLanguage else { return [] }
        return model.languages
    }

    private func model(withID modelId: String?) -> ModuleTranscriptionModel? {
        let snapshot = snapshot
        guard let modelId else { return snapshot.selectedModel }
        return snapshot.models.first { $0.id == modelId }
    }

    // MARK: - Status

    func authStatus(for role: PluginAuthRole) -> PluginAuthRoleStatus {
        guard role == .transcription, let reason = snapshot.availabil
```

### Core Architecture Module: `TypeWhisper/Services/Sync/CloudFolderSyncEngine.swift`
```
import Foundation

enum CloudFolderSyncProvider: String, Equatable, Sendable {
    case iCloudDrive = "iCloud Drive"
    case oneDrive = "OneDrive"
    case dropbox = "Dropbox"
    case custom = "Custom Folder"

    var displayName: String {
        switch self {
        case .iCloudDrive:
            String(localized: "iCloud Drive")
        case .oneDrive:
            String(localized: "OneDrive")
        case .dropbox:
            String(localized: "Dropbox")
        case .custom:
            String(localized: "Custom Folder")
        }
    }

    static func detect(folderURL: URL) -> CloudFolderSyncProvider {
        let path = folderURL.path.lowercased()
        if path.contains("mobile documents") || path.contains("icloud drive") {
            return .iCloudDrive
        }
        if path.contains("onedrive") {
            return .oneDrive
        }
        if path.contains("dropbox") {
            return .dropbox
        }
        return .custom
    }
}

struct CloudFolderSyncState: Codable, Equatable, Sendable {
    var deviceId: String
    var knownLocalItemIDs: Set<String>
    var exportedItemVersions: [String: String]
    var appliedOperationIDs: Set<String>
    var lastSyncAt: Date?
    var historyGeneration: String

    init(
        deviceId: String = UUID().uuidString,
        knownLocalItemIDs: Set<String> = [],
        exportedItemVersions: [String: String] = [:],
        appliedOperationIDs: Set<String> = [],
        lastSyncAt: Date? = nil,
        historyGeneration: String = "history-v1"
    ) {
        self.deviceId = deviceId
        self.knownLocalItemIDs = knownLocalItemIDs
        self.exportedItemVersions = exportedItemVersions
        self.appliedOperationIDs = appliedOperationIDs
        self.lastSyncAt = lastSyncAt
        self.historyGeneration = historyGeneration
    }

    private enum CodingKeys: String, CodingKey {
        case deviceId
        case knownLocalItemIDs
        case exportedItemVersions
        case appliedOperationIDs
        case lastSyncAt
        case historyGeneration
    }

    init(from decoder: Decoder) throws {
        let container = try decoder.container(keyedBy: CodingKeys.self)
        deviceId = try container.decodeIfPresent(String.self, forKey: .deviceId)
            ?? UUID().uuidString
        knownLocalItemIDs = try container.decodeIfPresent(
            Set<String>.self,
            forKey: .knownLocalItemIDs
        ) ?? []
        exportedItemVersions = try container.decodeIfPresent(
            [String: String].self,
            forKey: .exportedItemVersions
        ) ?? [:]
        appliedOperationIDs = try container.decodeIfPresent(
            Set<String>.self,
            forKey: .appliedOperationIDs
        ) ?? []
        lastSyncAt = try container.decodeIfPresent(Date.self, forKey: .lastSyncAt)
        historyGeneration = try container.decodeIfPresent(
            String.self,
            forKey: .historyGeneration
        ) ?? "history-v1"
    }
}

struct CloudFolderSyncResult: Equatable, Sendable {
    let operationsRead: Int
    let operationsWritten: Int
    let mutationsApplied: Int
    let syncedAt: Date
    let diagnostics: [CloudFolderSyncDiagnostic]
    let devices: [CloudFolderSyncDeviceRecord]
    /// Package listing taken before the operations were read, so later remote changes differ from it.
    let packageFingerprint: CloudFolderSyncPackageFingerprint?
    /// Set when applied remote changes must be republished by another sync, even though the
    /// package did not change since this one.
    let requiresFollowUpSync: Bool
    /// When the first operation held back for its date can take part, even though the package
    /// did not change since this sync.
    let heldBackUntil: Date?
}

struct CloudFolderSyncDiagnostic: Equatable, Sendable {
    enum Kind: String, Sendable {
        case unreadableFile
        case malformedOperation
        case malformedDevice
        case unsupportedSchema
        case audioTransferFailed
    }
    let kind: Kind
    let fileName: String

    /// Failures that can clear up while the file keeps its size and modification date, such as
    /// restored permissions or a cloud placeholder that finished downloading.
    var isTransient: Bool {
        kind == .unreadableFile || kind == .audioTransferFailed
    }
}

struct CloudFolderSyncManifest: Codable, Equatable, Sendable {
    let schemaVersion: Int
    let createdBy: String
    let updatedAt: Date
}

struct CloudFolderSyncDeviceRecord: Codable, Equatable, Sendable {
    let deviceId: String
    let historyOriginDeviceID: String?
    let platform: String
    let appVersion: String
    let updatedAt: Date
    let name: String?
    /// What this device's version syncs beyond the base schema; nil from older versions.
    let capabilities: [String]?

    /// The device reads and writes the `transcript` and `speakers` history components.
    static let speakerTranscriptCapability = "history.transcript.v1"

    var syncsSpeakerTranscripts: Bool {
        capabilities?.contains(Self.speakerTranscriptCapability) == true
    }

    init(
        deviceId: String,
        historyOriginDeviceID: String? = nil,
        platform: String,
        appVersion: String,
        updatedAt: Date,
        name: String? = nil,
        capabilities: [String]? = nil
    ) {
        self.deviceId = deviceId
        self.historyOriginDeviceID = historyOriginDeviceID
        self.platform = platform
        self.appVersion = appVersion
        self.updatedAt = updatedAt
        self.name = name
        self.capabilities = capabilities
    }
}

struct CloudFolderSyncOperation: Codable, Equatable, Sendable {
    enum Kind: String, Codable, Sendable {
        case upsert
        case delete
    }

    let schemaVersion: Int
    let operationId: String
    let deviceId: String
    let collection: UserDataSyncCollection
    var itemId: String
    let kind: Kind
    let updatedAt: Date
    let deletedAt: Date?
    var dictionary: UserDataSyncDictionaryEntry?
    let snippet: UserDataSyncSnippet?
    let historyPayloadVersion: Int?
    let historyGeneration: String?
    let historyComponent: UserDataSyncHistoryComponent?
    let historyContent: UserDataSyncHistoryContentV1?
    let historyInbox: UserDataSyncHistoryInboxV1?
    let historyAudio: UserDataSyncHistoryAudioV1?
    var historyTranscript: UserDataSyncHistoryTranscriptV1? = nil
    var historySpeakers: UserDataSyncHistorySpeakersV1? = nil

    static func upsertDictionary(
        _ entry: UserDataSyncDictionaryEntry,
        itemID: String,
        deviceId: String,
        operationId: String = UUID().uuidString
    ) -> CloudFolderSyncOperation {
        CloudFolderSyncOperation(
            schemaVersion: entry.isRegex ? 2 : 1,
            operationId: operationId,
            deviceId: deviceId,
            collection: .dictionary,
            itemId: itemID,
            kind: .upsert,
            updatedAt: entry.updatedAt,
            deletedAt: nil,
            dictionary: entry,
            snippet: nil,
            historyPayloadVersion: nil,
            historyGeneration: nil,
            historyComponent: nil,
            historyContent: nil,
            historyInbox: nil,
            historyAudio: nil
        )
    }

    static func upsertSnippet(
        _ snippet: UserDataSyncSnippet,
        itemID: String,
        deviceId: String,
        operationId: String = UUID().uuidString
    ) -> CloudFolderSyncOperation {
        CloudFolderSyncOperation(
            schemaVersion: 1,
            operationId: operationId,
            deviceId: deviceId,
            collection: .snippets,
            itemId: itemID,
            kind: .upsert,
            updatedAt: snippet.updatedAt,
            deletedAt: nil,
            dictionary: nil,
            snippet: snippet,
            historyPayloadVersion: nil,
            historyGeneration: nil,
            historyComponent: nil,
            historyContent: nil,
            historyInbox: nil,
            historyAudio: nil
        )
    }

    static func upsertHistory(
        itemID: String,
        component: UserDataSyncHistoryComponent,
        generation: String,
        deviceId: String,
        content: UserDataSyncHistoryContentV1? = nil,
        inbox: UserDataSyncHistoryInboxV1? = nil,
        audio: UserDataSyncHistoryAudioV1? = nil,
        transcript: UserDataSyncHistoryTranscriptV1? = nil,
        speakers: UserDataSyncHistorySpeakersV1? = nil,
        operationId: String = UUID().uuidString
    ) -> CloudFolderSyncOperation {
        let updatedAt = content?.updatedAt ?? inbox?.updatedAt ?? audio?.updatedAt
            ?? transcript?.updatedAt ?? speakers?.updatedAt ?? .distantPast
        return CloudFolderSyncOperation(
            schemaVersion: 1,
            operationId: operationId,
            deviceId: deviceId,
            collection: .history,
            itemId: itemID,
            kind: .upsert,
            updatedAt: updatedAt,
            deletedAt: nil,
            dictionary: nil,
            snippet: nil,
            historyPayloadVersion: 1,
            historyGeneration: generation,
            historyComponent: component,
            historyContent: content,
            historyInbox: inbox,
            historyAudio: audio,
            historyTranscript: transcript,
            historySpeakers: speakers
        )
    }

    static func delete(
        collection: UserDataSyncCollection,
        itemID: String,
        deviceId: String,
        deletedAt: Date,
        operationId: String = UUID().uuidString
    ) -> CloudFolderSyncOperation {
        CloudFolderSyncOperation(
            schemaVersion: itemID.hasPrefix(UserDataSyncIdentity.regexCorrectionPrefix) ? 2 : 1,
            operationId: operationId,
            deviceId: deviceId,
            collection: collection,
            itemId: itemID,
            kind: .delete,
            updatedAt: deletedAt,
            deletedAt: deletedAt,
            dictionary
```

### Core Architecture Module: `TypeWhisper/ViewModels/SetupWizardEngineRecommendation.swift`
```
import Foundation
import Network
import TypeWhisperPluginSDK

// Issue #1332: the setup wizard recommends a local engine for the language the user
// dictates in, on the hardware at hand. The recommendation is a pure function of the
// inputs below, so every combination can be tested without plugins or a network.

// MARK: - Spoken languages

/// The languages to recommend an engine for, taken from the spoken language setting.
/// The app language is not an input: it does not say which language someone dictates in.
enum SetupWizardSpokenLanguages: Equatable, Sendable {
    /// Automatic detection, so the language is not known.
    case automatic
    /// One or more languages as base language codes, "pt" for "pt-BR".
    case specific([String])

    init(_ selection: LanguageSelection) {
        var codes: [String] = []
        for code in selection.selectedCodes.map(Self.baseLanguageCode) where !code.isEmpty && !codes.contains(code) {
            codes.append(code)
        }
        self = codes.isEmpty ? .automatic : .specific(codes)
    }

    var codes: [String] {
        switch self {
        case .automatic: []
        case .specific(let codes): codes
        }
    }

    static func baseLanguageCode(_ code: String) -> String {
        let trimmed = code.trimmingCharacters(in: .whitespacesAndNewlines).lowercased()
        return trimmed.split(whereSeparator: { $0 == "-" || $0 == "_" }).first.map(String.init) ?? trimmed
    }
}

// MARK: - Engine table

/// Local engines the wizard can recommend, in the order it prefers them when several
/// support the spoken languages. The wizard's GigaAM v3 model transcribes Russian only, so it
/// comes first but only counts when Russian is the only spoken language. Parakeet comes
/// next because it transcribes far faster than the others in the benchmark at similar
/// accuracy in English, German and Russian. WhisperKit covers the most languages. Qwen3
/// adds Filipino. Apple Speech needs no plugin download but was the least accurate where
/// measured. None of them takes language hints: with a mix of languages, each transcribes
/// the first one, and Apple Speech loads the system model for it before each transcription.
enum SetupWizardLocalEngine: String, CaseIterable, Sendable {
    case gigaAM
    case parakeet
    case whisperKit
    case qwen3
    case appleSpeech
}

/// A model the wizard downloads for an engine, with the plugin's own memory requirement.
struct SetupWizardEngineModel: Equatable, Sendable {
    let id: String
    let minimumMemoryGB: Int
}

extension SetupWizardLocalEngine {
    var providerId: String {
        switch self {
        case .gigaAM: "gigaam"
        case .parakeet: SetupWizardParakeetRecommendation.providerId
        case .whisperKit: "whisper"
        case .qwen3: "qwen3"
        case .appleSpeech: AppleSpeechModelSelection.providerId
        }
    }

    var manifestId: String {
        switch self {
        case .gigaAM: "com.typewhisper.gigaam"
        case .parakeet: SetupWizardParakeetRecommendation.manifestId
        case .whisperKit: "com.typewhisper.whisperkit"
        case .qwen3: "com.typewhisper.qwen3"
        case .appleSpeech: AppleSpeechModelSelection.manifestId
        }
    }

    var displayName: String {
        switch self {
        case .gigaAM: "GigaAM"
        case .parakeet: "Parakeet"
        case .whisperKit: "WhisperKit"
        case .qwen3: "Qwen3 ASR"
        case .appleSpeech: "Apple Speech"
        }
    }

    /// From the plugin manifests: GigaAM, Parakeet, WhisperKit and Qwen3 ship for arm64 only.
    var requiresAppleSilicon: Bool {
        self != .appleSpeech
    }

    /// From the plugin manifests (`minOSVersion`).
    var minimumMacOSMajorVersion: Int {
        self == .appleSpeech ? 26 : 14
    }

    /// Languages of the models below, as the plugins declare them. Nil for Apple Speech,
    /// whose languages only the installed engine knows, because they depend on the system.
    /// `SetupWizardEngineRecommendationTests` checks these lists against the plugins.
    var knownLanguages: [String]? {
        switch self {
        case .gigaAM:
            // The wizard downloads GigaAM v3, not v4 or Multilingual v2.
            ["ru"]
        case .parakeet:
            // ParakeetVersion.ultra and .v3
            ["bg", "hr", "cs", "da", "nl", "en", "et", "fi", "fr", "de", "el", "hu", "it", "lv", "lt", "mt", "pl", "pt", "ro", "sk", "sl", "es", "sv", "ru", "uk"]
        case .whisperKit:
            // WhisperKitPlugin.supportedLanguages, the list the language picker also falls back to
            defaultSpokenLanguageCodes
        case .qwen3:
            // Qwen3Plugin.qwenSupportedLanguageCodes
            [
                "zh", "en", "yue", "ar", "de", "fr", "es", "pt", "id", "it",
                "ko", "ru", "th", "vi", "ja", "tr", "hi", "ms", "nl", "sv",
                "da", "fi", "pl", "cs", "fil", "tl", "fa", "el", "ro", "hu",
                "mk",
            ]
        case .appleSpeech:
            nil
        }
    }

    /// Models to download, best first. The first one that fits the Mac's memory is used.
    /// Apple Speech picks a model for the spoken language itself.
    var models: [SetupWizardEngineModel] {
        switch self {
        case .gigaAM:
            [SetupWizardEngineModel(id: "gigaam-v3-e2e-rnnt", minimumMemoryGB: 2)]
        case .parakeet:
            // Ultra is the plugin's default; v3 only for an installed plugin without Ultra.
            [
                SetupWizardEngineModel(id: "parakeet-ultra", minimumMemoryGB: 8),
                SetupWizardEngineModel(id: "parakeet-tdt-0.6b-v3", minimumMemoryGB: 8),
            ]
        case .whisperKit:
            [SetupWizardEngineModel(id: "openai_whisper-large-v3_turbo", minimumMemoryGB: 8)]
        case .qwen3:
            // The plugin's "Best default" and "8 GB pick".
            [
                SetupWizardEngineModel(id: "qwen3-asr-1.7b-6bit", minimumMemoryGB: 16),
                SetupWizardEngineModel(id: "qwen3-asr-0.6b-6bit", minimumMemoryGB: 8),
            ]
        case .appleSpeech:
            []
        }
    }

    static func engine(forProviderId providerId: String) -> SetupWizardLocalEngine? {
        allCases.first { $0.providerId == providerId }
    }

    /// The engines the wizard can set up, in its order. Both editions include all of them.
    static var offered: [SetupWizardLocalEngine] {
        allCases
    }
}

// MARK: - Inputs

/// What the app knows about one engine right now.
struct SetupWizardEngineState: Equatable, Sendable {
    /// The plugin is installed, enabled or not. Apple Speech is built in.
    var isInstalled = false
    /// The engine can transcribe without downloading anything first.
    var isReady = false
    /// Languages the loaded engine reports, nil while it is not loaded.
    var reportedLanguages: [String]?
    /// Models the loaded engine offers, nil while it is not loaded.
    var modelIds: [String]?
    /// The model selected in the engine, nil while none is.
    var selectedModelId: String?
    /// Models whose files are on disk, as the plugin reports them. Empty for a plugin
    /// that does not report them, such as Parakeet, whose model then counts as a download.
    var downloadedModelIds: Set<String> = []
}

/// The plugin marketplace as far as the app could load it.
enum SetupWizardCatalogState: Equatable, Sendable {
    case loading
    /// IDs of the plugins with a download for this Mac and app version.
    case loaded(Set<String>)
    /// The marketplace could not be reached and no copy was cached.
    case unavailable
}

struct SetupWizardEngineRecommendationInput: Equatable, Sendable {
    var spokenLanguages: SetupWizardSpokenLanguages
    /// "arm64" or "x86_64", as `RuntimeArchitecture.current` reports it.
    var architecture: String
    var physicalMemory: UInt64
    var macOSMajorVersion: Int
    var engines: [SetupWizardLocalEngine: SetupWizardEngineState]
    var catalog: SetupWizardCatalogState
    var isOffline: Bool
}

// MARK: - Recommendation

enum SetupWizardEngineRecommendation: Equatable, Sendable {
    /// A local engine that supports the spoken languages and runs on this Mac.
    case engine(SetupWizardEngineChoice)
    /// No local engine can be recommended. The wizard explains why.
    case limitation(SetupWizardEngineLimitation)
    /// Only Apple Speech could still support the languages, and it has not reported its
    /// languages yet. The recommendation follows once it has.
    case pending

    var choice: SetupWizardEngineChoice? {
        if case .engine(let choice) = self { return choice }
        return nil
    }
}

struct SetupWizardEngineChoice: Equatable, Sendable {
    enum Reason: Equatable, Sendable {
        /// The engine supports every selected language.
        case supportsLanguages([String])
        /// Automatic detection among this many languages, nil when the count is unknown.
        case detectsLanguages(count: Int?)
    }

    enum Availability: Equatable, Sendable {
        /// Ready, installed with its model on disk, or the plugin or model can be
        /// downloaded now.
        case available
        /// The plugin or model needs a download and the Mac is offline.
        case needsConnection
        /// The marketplace has no download of the plugin for this Mac.
        case notInCatalog
        /// The marketplace could not be reached.
        case catalogUnavailable
    }

    let engine: SetupWizardLocalEngine
    /// The model to load when the engine has none yet. Nil for Apple Speech.
    let modelId: String?
    /// The model that activating the engine loads, the one selected in it or `modelId`,
    /// is on disk, so the engine can be activated offline.
    let modelIsDownloaded: Bool
    let reason: Reason
    let availability: Availability
}

enum SetupWizardEngineLimitation: Equatable, Sendable {
    /// No local engine runs on this Mac: an Intel Mac before macOS 26.
    case 
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2181** (2026-12-14): **verifyPaste runs synchronous AX IPC on @MainActor, stalling HotkeyService (101-309ms) in Chrome/Discord**
  *Symptoms*: ### Platform  macOS  ### Description  Note: Apologies if this is very AI sloppy 😅. I am still seeing post-dictation latency, and this was the best I could do in having my agent take measurements and diagnose with minimal repro steps. If there is a prompt/test I can run to provide better signal to noise, please let me know :)  `TextInsertionService` is `@MainActor`. During [`waitForPasteVerification`](https://github.com/TypeWhisper/typewhisper-mac/blob/4b5930a1/TypeWhisper/Services/TextInsertionService.swift#L1948-L1993), [`canRestoreClipboard`](https://github.com/TypeWhisper/typewhisper-mac/blob/4b5930a1/TypeWhisper/Services/TextInsertionService.swift#L1702-L1719) -> [`captureFocusedTextState`](https://github.com/TypeWhisper/typewhisper-mac/blob/4b5930a1/TypeWhisper/Services/TextInsertionService.swift#L2522-L2557) calls `AXUIElementCopyAttributeValue` synchronously on the main thread with `messagingTimeout: nil` ([`applyMessagingTimeout`](https://github.com/TypeWhisper/typewhisper-mac/blob/4b5930a1/TypeWhisper/Services/TextInsertionService.swift#L2832-L2839) skips `nil`).  1. In Chrome and Discord, those cross-process AX calls block `@MainActor` and trip `HotkeyService`'s 100 ms event-tap watchdog right before `insertText delaying clipboard restore after unverified paste` (38 stalls over 48h):    - `com.google.Chrome`: 20x (104-308 ms, p50 224 ms)    - `com.hnc.Discord`: 17x (101-309 ms, p50 174 ms)    - `com.colliderli.iina`: 1x (427 ms) 2. [`DictationViewModel.swift#L3764`

- **Issue #2145** (2026-12-08): **OpenAI plugin: GPT-6 models fail with HTTP 400 and get no reasoning effort**
  *Symptoms*: ## Problem  The OpenAI plugin (1.5.0, `main` at 43ca4e75) does not know any GPT-6 model. With an API key, the catalog offers `gpt-6-astra`, `gpt-6-luna`, `gpt-6-sol`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6.2-astra` and `gpt-6.2-sol` (plus `-healthcare` variants), and text processing fails on every one of them:  - `usesResponsesAPI(for:)` matches only `gpt-5`, so GPT-6 goes through Chat Completions. - `outputTokenParameter(for:)` returns `max_tokens` for them. Every GPT-6 model rejects it: `400 Unsupported parameter: 'max_tokens' is not supported with this model. Use 'max_completion_tokens' instead.` - `supportedReasoningEfforts(for:)` returns `[]`, so the Reasoning Effort setting is hidden and no effort is sent. - `chatCompletionTemperature(for:reasoningEffort:)` returns 0.3 for every model that is not GPT-5. With a custom temperature, GPT-6 rejects it unless the reasoning effort is `none`: `400 Unsupported value: 'temperature' does not support 0.3 with this model. Only the default (1) value is supported.`  The Windows plugin had the same gap for GPT-6 Luna and fixes it in TypeWhisper/typewhisper-win#854 (OpenAI / ChatGPT 1.2.1).  ## Checked against the API (8 December 2026)  Chat Completions requests as the plugin builds them today:  | Request | Result | |---|---| | `gpt-6-astra`, `max_tokens`, no effort | 400 `max_tokens` not supported | | `gpt-6.2-sol`, `max_tokens`, no effort | 400 `max_tokens` not supported | | `gpt-6-luna`, `max_completion_tokens`, `temperature: 0.3`, n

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

### Incident Patch 1: `212a155c` (2026-12-21)
**Commit Message**: (bug) Transcribe the whole recording when Gemini Live ends on provisional text (#2236)

* (chore) Add the 1.9.0 release notes and start the 1.9.1 development line

Adds the stable 1.9.0 notes, compared with 1.8.3. Stable 1.9.0 is tagged
on the Release Candidate 1 commit 682bef9d, whose Mac App Store build is
in App Review, so the notes match RC1 apart from the Polar line in Fixes
and the compatibility section.

Moves main and the App Store edition to 1.9.1, keeps only the changes
merged after RC1 in the unreleased notes, points the README and the
release readiness guide at 1.9.0, and notes in the support matrix that
the HTTP API always requires its token.

* (bug) Keep the whole dictation with Gemini Transcribe 1 instead of its first seconds

Gemini 1.1.9 found no live model for gemini-transcribe-1, whose live model
is named gemini-transcribe-live-1, and did not tell the host that this
model has no live session. The host inserted its batch preview as the
transcript, which ends with the last answered preview.

Gemini 1.1.10 pairs live models under both naming schemes, makes
Transcribe 1 the default without a stored model, lets a model without a
live model get the whole recording tra

**File**: `TypeWhisperPluginSDK/Plugins/GeminiPlugin/GeminiPlugin.swift` (modified, +39/-65)
```diff
@@ -1335,7 +1335,6 @@ protocol GeminiLiveWebSocket: Sendable {
     func resume()
     func send(_ message: URLSessionWebSocketTask.Message) async throws
     func receive() async throws -> URLSessionWebSocketTask.Message
-    func ping() async throws
     func close(code: URLSessionWebSocketTask.CloseCode)
 }
 
@@ -1354,38 +1353,12 @@ private final class GeminiURLSessionWebSocket: GeminiLiveWebSocket, @unchecked S
     func resume() { socket.resume() }
     func send(_ message: URLSessionWebSocketTask.Message) async throws { try await socket.send(message) }
     func receive() async throws -> URLSessionWebSocketTask.Message { try await socket.receive() }
-    func ping() async throws {
-        try await GeminiWebSocketPing.send { socket.sendPing(pongReceiveHandler: $0) }
-    }
     func close(code: URLSessionWebSocketTask.CloseCode) {
         socket.cancel(with: code, reason: nil)
         session.invalidateAndCancel()
     }
 }
 
-enum GeminiWebSocketPing {
-    /// URLSession can call the pong handler more than once, for example with an
-    /// error once the socket is cancelled. Resuming a checked continuation twice
-    /// traps the whole app, so only the first call counts.
-    static func send(_ sendPing: (@escaping @Sendable (Error?) -> Void) -> Void) async throws {
-        let completed = OSAllocatedUnfairLock(initialState: false)
-        try await withCheckedThrowingContinuation { (continuation: CheckedContinuation<Void, Error>) in
-            sendPing { error in
-                let isFirstCall = completed.withLock { completed in
-                    defer { completed = true }
-                    return !completed
-                }
-                guard isFirstCall else { return }
-                if let error {
-                    continuation.resume(throwing: error)
-                } else {
-                    continuation.resume()
-                }
-            }
-        }
-    }
-}
-
 struct GeminiLiveConfiguration: Equatable, Sendable {
     let apiKey: String
     let modelId: String
@@ -1396,6 +1369,12 @@ struct GeminiLiveConfiguration: Equatable, Sendable {
 
 /// Keeps one unused connection ready. A consumed session is never reused: its
 /// server-side transcript must not become context for the next dictation.
+///
+/// Gemini closes a session with code 1008, without a `goAway`, when the client
+/// sends nothing after setup. Its documentation names 120 seconds, but both
+/// transcription Live models closed idle sessions after 60 seconds, and
+/// WebSocket pings did not delay that. So the ready connection is closed after
+/// `standbyLifetime` instead of kept alive, and the next dictation connects anew.
 actor GeminiLiveSessionPool {
     typealias Factory = @Sendable (GeminiLiveConfiguration) async throws -> GeminiLiveTranscriptionSession
     private struct Standby {
@@ -1404,14 +1383,12 @@ actor GeminiLiveSessionPool {
     }
 
     private let factory: Factory
-    private let idleTimeout: Duration
-    private let pingInterval: Duration
+    private let standbyLifetime: Duration
     private var standby: Standby?
     private var stopped = false
 
     init(
-        idleTimeout: Duration = .seconds(300),
-        pingInterval: Duration = .seconds(15),
+        standbyLifetime: Duration = .seconds(45),
         factory: @escaping Factory = { configuration in
             try await GeminiLiveTranscriptionSession.connect(
                 apiKey: configuration.apiKey, modelId: configuration.modelId,
@@ -1421,8 +1398,7 @@ actor GeminiLiveSessionPool {
         }
     ) {
         self.factory = factory
-        self.idleTimeout = idleTimeout
-        self.pingInterval = pingInterval
+        self.standbyLifetime = standbyLifetime
     }
 
     func checkout(
@@ -1486,15 +1462,14 @@ actor GeminiLiveSessionPool {
         if standby?.configuration == configuration { return }
         if let standby { Self.discard(standby) }
         let factory = factory
-        let idleTimeout = idleTimeout
-        let pingInterval = pingInterval
+        let standbyLifetime = standbyLifetime
         standby = Standby(configuration: configuration, task: Task {
             let session = try await factory(configuration)
             guard !Task.isCancelled else {
                 await session.cancel()
                 throw CancellationError()
             }
-            await session.prepareStandby(idleTimeout: idleTimeout, pingInterval: pingInterval)
+            await session.prepareStandby(lifetime: standbyLifetime)
             return session
         })
     }
@@ -1542,8 +1517,9 @@ actor GeminiLiveTranscriptionSession: LiveTranscriptionSession {
     private var receiveTask: Task<Void, Never>?
     private var finishTask: Task<PluginTranscriptionResult, Error>?
     private var expiryTask: Task<Void, Never>?
-    private var keepAliveTask: Task<Void, Never>?
-    private var idleDeadline: ContinuousClock.Instant?
+    private var standbyDeadline: ContinuousClock.Instant?
+   
```

**File**: `TypeWhisperPluginSDK/Plugins/GeminiPlugin/Tests/GeminiLiveProviderTests.swift` (modified, +108/-4)
```diff
@@ -83,6 +83,90 @@ final class GeminiLiveProviderTests: XCTestCase {
         }
     }
 
+    /// Gemini closes a session 60 s after setup without client input, and pings
+    /// do not count. A dictation within the 45-second standby uses the ready
+    /// connection. After a longer pause it must not land on a connection Gemini
+    /// closed: the ready connection closes itself first, and the next dictation
+    /// connects anew. Both finish live.
+    func testDictationAfterAPauseStaysLive() async throws {
+        let environment = ProcessInfo.processInfo.environment
+        guard environment["TYPEWHISPER_GEMINI_LIVE_TEST"] == "1",
+              let apiKey = environment["TYPEWHISPER_GEMINI_LIVE_API_KEY"], !apiKey.isEmpty,
+              let firstPath = environment["TYPEWHISPER_GEMINI_LIVE_FIRST_WAV"],
+              let secondPath = environment["TYPEWHISPER_GEMINI_LIVE_SECOND_WAV"],
+              let pauseSeconds = environment["TYPEWHISPER_GEMINI_LIVE_PAUSE_SECONDS"].flatMap(Double.init) else {
+            throw XCTSkip("Opt-in Gemini pause test requires an API key, two WAV fixtures and a pause in seconds.")
+        }
+        // The pool tests cover the limit itself with a controlled clock.
+        guard !(43.0..<47.0).contains(pauseSeconds) else {
+            throw XCTSkip("Choose a pause at least 2 seconds away from the 45-second standby limit.")
+        }
+        let fixtures = try [firstPath, secondPath].map(Self.samples)
+        let liveModelId = environment["TYPEWHISPER_GEMINI_LIVE_MODEL"] ?? "gemini-transcribe-live-1"
+        let sockets = OSAllocatedUnfairLock(initialState: [GeminiRecordingWebSocket]())
+        let pool = GeminiLiveSessionPool { configuration in
+            let socket = try GeminiRecordingWebSocket(apiKey: configuration.apiKey)
+            sockets.withLock { $0.append(socket) }
+            return try await GeminiLiveTranscriptionSession.connect(
+                apiKey: configuration.apiKey, modelId: configuration.modelId, mode: configuration.mode,
+                languageCodes: configuration.languageCodes, customVocabulary: configuration.customVocabulary,
+                socket: socket
+            )
+        }
+        let configuration = GeminiLiveConfiguration(
+            apiKey: apiKey, modelId: liveModelId, mode: .verbatim,
+            languageCodes: ["en-US"], customVocabulary: ["TypeWhisper"]
+        )
+        let standbyExpires = pauseSeconds >= 45
+        do {
+            for index in fixtures.indices {
+                if index == 1 {
+                    let deadline = ContinuousClock.now.advanced(by: .seconds(10))
+                    while !sockets.withLock({ $0.count > 1 && $0[1].setupComplete }), ContinuousClock.now < deadline {
+                        try await Task.sleep(for: .milliseconds(25))
+                    }
+                    guard sockets.withLock({ $0.count == 2 && $0[1].setupComplete }) else {
+                        XCTFail("The next connection was not ready within 10 seconds")
+                        break
+                    }
+                    // The pause counts from the ready connection, whose lifetime starts now.
+                    try await Task.sleep(for: .seconds(pauseSeconds))
+                    let standby = sockets.withLock { $0[1] }
+                    XCTAssertNil(standby.closedByServer, "Gemini must not close the standby first")
+                    if standbyExpires {
+                        XCTAssertNotNil(standby.closedByClientAfter, "The standby closes itself")
+                    } else {
+                        XCTAssertNil(standby.closedByClientAfter, "The standby is still ready")
+                    }
+                }
+                let connectStart = ContinuousClock.now
+                let session = try await pool.checkout(configuration: configuration, onProgress: { _ in true })
+                let connectDuration = connectStart.duration(to: .now)
+                // Counted before finish(), which already opens the connection after this one.
+                let socketsAfterCheckout = sockets.withLock { $0.count }
+                let samples = fixtures[index] + [Float](repeating: 0, count: 16_000)
+                for offset in stride(from: 0, to: samples.count, by: 1_600) {
+                    try await session.appendAudio(samples: Array(samples[offset..<min(offset + 1_600, samples.count)]))
+                    try await Task.sleep(for: .milliseconds(100))
+                }
+                let finishStart = ContinuousClock.now
+                let result = try await session.finish()
+                let finishDuration = finishStart.duration(to: .now)
+                let standbyState = sockets.withLock { $0.count > 1 ? $0[1].closeDescription : "none" }
+                print("[Gemini live pause] model=\(liveModelId) pause=\(pauseSeconds)s dictation=\(index + 1) connect=\(connectDuration) finish=\(finishDuration) sockets=\(sockets.withLock { $0.count }) standby=\(stand
```

**File**: `TypeWhisperPluginSDK/Plugins/GeminiPlugin/Tests/GeminiLiveSessionPoolTests.swift` (modified, +50/-11)
```diff
@@ -58,14 +58,12 @@ final class GeminiLiveSessionPoolTests: XCTestCase {
         }
     }
 
-    func testStandbyPingsButStillExpiresAndReconnects() async throws {
+    func testStandbyExpiresAndTheNextDictationReconnects() async throws {
         let factory = GeminiTestSessionFactory()
-        let pool = GeminiLiveSessionPool(
-            idleTimeout: .milliseconds(100), pingInterval: .milliseconds(10), factory: factory.connect
-        )
+        let pool = GeminiLiveSessionPool(standbyLifetime: .milliseconds(100), factory: factory.connect)
         await pool.prewarm(configuration: configuration())
         try await waitUntil { factory.sockets.first?.isClosed == true }
-        XCTAssertGreaterThan(factory.sockets[0].pingCount, 0)
+        XCTAssertEqual(factory.sockets[0].sentMessages.count, 1, "The standby sends only its setup")
         let session = try await pool.checkout(configuration: configuration(), onProgress: { _ in true })
         XCTAssertEqual(factory.sockets.count, 2)
         XCTAssertTrue(session === factory.sessions[1])
@@ -78,7 +76,7 @@ final class GeminiLiveSessionPoolTests: XCTestCase {
         let factory = GeminiTestSessionFactory(now: clock.now)
         let pool = GeminiLiveSessionPool(factory: factory.connect)
         await pool.prewarm(configuration: configuration())
-        try await waitUntil { factory.sessions.count == 1 }
+        try await waitForStandby(in: factory)
         clock.advance(by: .seconds(61))
 
         let session = try await pool.checkout(configuration: configuration(), onProgress: { _ in true })
@@ -89,12 +87,40 @@ final class GeminiLiveSessionPoolTests: XCTestCase {
         await pool.shutdown()
     }
 
+    /// Gemini closes an idle session 60 s after setup. The standby ends after
+    /// its 45-second lifetime, and with a longer lifetime the connection-age
+    /// rule still ends it 55 s after connecting.
+    func testStandbyIsClaimedOnlyBeforeItsWindowEnds() async throws {
+        let cases: [(lifetime: Duration?, age: Duration, usesStandby: Bool)] = [
+            (nil, .seconds(44), true), (nil, .seconds(46), false),
+            (.seconds(90), .seconds(54), true), (.seconds(90), .seconds(56), false),
+        ]
+        for (lifetime, age, usesStandby) in cases {
+            let clock = GeminiTestClock()
+            let factory = GeminiTestSessionFactory(now: clock.now)
+            let pool = lifetime.map { GeminiLiveSessionPool(standbyLifetime: $0, factory: factory.connect) }
+                ?? GeminiLiveSessionPool(factory: factory.connect)
+            await pool.prewarm(configuration: configuration())
+            try await waitForStandby(in: factory)
+            clock.advance(by: age)
+
+            let session = try await pool.checkout(configuration: configuration(), onProgress: { _ in true })
+
+            let label = "lifetime \(lifetime.map { "\($0)" } ?? "default"), age \(age)"
+            XCTAssertEqual(session === factory.sessions[0], usesStandby, label)
+            XCTAssertEqual(factory.sockets.count, usesStandby ? 1 : 2, label)
+            XCTAssertEqual(factory.sockets[0].isClosed, !usesStandby, label)
+            await session.cancel()
+            await pool.shutdown()
+        }
+    }
+
     func testRecentStandbyStillUsesWarmConnection() async throws {
         let clock = GeminiTestClock()
         let factory = GeminiTestSessionFactory(now: clock.now)
         let pool = GeminiLiveSessionPool(factory: factory.connect)
         await pool.prewarm(configuration: configuration())
-        try await waitUntil { factory.sessions.count == 1 }
+        try await waitForStandby(in: factory)
         clock.advance(by: .seconds(30))
 
         let session = try await pool.checkout(configuration: configuration(), onProgress: { _ in true })
@@ -125,11 +151,9 @@ final class GeminiLiveSessionPoolTests: XCTestCase {
         await session.cancel()
     }
 
-    func testClaimedConnectionSurvivesFormerIdleDeadline() async throws {
+    func testClaimedConnectionSurvivesTheStandbyDeadline() async throws {
         let factory = GeminiTestSessionFactory()
-        let pool = GeminiLiveSessionPool(
-            idleTimeout: .milliseconds(100), pingInterval: .milliseconds(10), factory: factory.connect
-        )
+        let pool = GeminiLiveSessionPool(standbyLifetime: .milliseconds(100), factory: factory.connect)
         await pool.prewarm(configuration: configuration())
         let session = try await pool.checkout(configuration: configuration(), onProgress: { _ in true })
         try await Task.sleep(for: .milliseconds(150))
@@ -238,6 +262,21 @@ final class GeminiLiveSessionPoolTests: XCTestCase {
     }
 }
 
+/// The factory returns the session before the pool sets its closing time. A test
+/// clock may only advance after that, or the closing time moves with it.
+private func waitForStandby(in factory: GeminiTestSessionFactory) async throws {
+    try await waitUntil { factory.sessions.count == 1 }
+    let sess
```

**File**: `TypeWhisperPluginSDK/Plugins/GeminiPlugin/Tests/GeminiLiveTranscriptionTests.swift` (modified, +57/-16)
```diff
@@ -49,16 +49,66 @@ final class GeminiLiveTranscriptionTests: XCTestCase {
         }
     }
 
-    func testTimeoutReturnsCommittedAndInterimText() async throws {
+    func testTimeoutReturnsFinalText() async throws {
         let session = try await makeSession(socket: GeminiTestWebSocket())
         try await session.handle(.string(#"{"serverContent":{"inputTranscription":{"text":"Hello"}}}"#))
-        try await session.handle(.string(#"{"serverContent":{"interimInputTranscription":{"text":"world"}}}"#))
+        try await session.handle(.string(#"{"serverContent":{"inputTranscription":{"text":"world"}}}"#))
 
         let result = try await session.finish()
 
         XCTAssertEqual(result.text, "Hello world")
     }
 
+    func testOnlyInterimTextForTheEndFailsSoTheWholeRecordingIsTranscribed() async throws {
+        for connectionDrops in [false, true] {
+            let socket = GeminiTestWebSocket()
+            let session = try await makeSession(socket: socket, clock: connectionDrops ? GeminiTestClock() : nil)
+            try await session.handle(.string(#"{"serverContent":{"inputTranscription":{"text":"Hello"}}}"#))
+            try await session.handle(.string(#"{"serverContent":{"interimInputTranscription":{"text":"world"}}}"#))
+            if connectionDrops {
+                socket.close(code: .abnormalClosure)
+            }
+
+            do {
+                _ = try await finishWithWatchdog(session)
+                XCTFail("Interim text for the end must not become the transcript (connection drops: \(connectionDrops))")
+            } catch is PluginTranscriptionError {
+                XCTAssertTrue(socket.isClosed)
+            }
+        }
+    }
+
+    func testGoAwayDuringDictationTranscribesTheWholeRecordingUnlessTheEndSettled() async throws {
+        for connectionCloses in [false, true] {
+            let socket = GeminiTestWebSocket()
+            let session = try await makeSession(socket: socket, clock: connectionCloses ? GeminiTestClock() : nil)
+            let claimed = await session.claim(onProgress: { _ in true }, onFinished: {})
+            XCTAssertTrue(claimed)
+            try await session.handle(.string(#"{"goAway":{"timeLeft":"5s"}}"#))
+            XCTAssertFalse(socket.isClosed, "A dictation keeps its connection after goAway")
+            try await session.handle(.string(#"{"serverContent":{"inputTranscription":{"text":"Hello"}}}"#))
+            if connectionCloses {
+                socket.close(code: .abnormalClosure)
+            }
+
+            do {
+                _ = try await finishWithWatchdog(session)
+                XCTFail("Text that may stop short must not become the transcript (connection closes: \(connectionCloses))")
+            } catch is PluginTranscriptionError {
+                XCTAssertTrue(socket.isClosed)
+            }
+        }
+
+        let socket = GeminiTestWebSocket()
+        let session = try await makeImmediateCompletionSession(socket: socket)
+        let claimed = await session.claim(onProgress: { _ in true }, onFinished: {})
+        XCTAssertTrue(claimed)
+        try await session.handle(.string(#"{"goAway":{"timeLeft":"5s"}}"#))
+        try await session.handle(.string(#"{"serverContent":{"inputTranscription":{"text":"Complete"},"turnComplete":true}}"#))
+        let result = try await finishWithWatchdog(session)
+        XCTAssertEqual(result.text, "Complete")
+    }
+
     func testTurnCompleteReceivedBeforeReleaseEndsWait() async throws {
         let socket = GeminiTestWebSocket()
         let session = try await makeImmediateCompletionSession(socket: socket)
@@ -583,13 +633,13 @@ final class GeminiLiveTranscriptionTests: XCTestCase {
     func testTranscriptExtensionStopsAtMaximumFinishTime() async throws {
         let socket = GeminiTestWebSocket()
         let session = try await makeSession(socket: socket, maximumFinishTime: .milliseconds(900))
-        try await session.handle(.string(#"{"serverContent":{"interimInputTranscription":{"text":"word"}}}"#))
+        try await session.handle(.string(#"{"serverContent":{"inputTranscription":{"text":"word"}}}"#))
         let feeder = Task {
             var text = "word"
             while !Task.isCancelled {
                 try await Task.sleep(for: .milliseconds(100))
                 text += " word"
-                socket.enqueue("{\"serverContent\":{\"interimInputTranscription\":{\"text\":\"\(text)\"}}}")
+                socket.enqueue("{\"serverContent\":{\"inputTranscription\":{\"text\":\"\(text)\"}}}")
             }
         }
         defer { feeder.cancel() }
@@ -603,11 +653,11 @@ final class GeminiLiveTranscriptionTests: XCTestCase {
         XCTAssertLessThan(elapsed, .milliseconds(1_200))
     }
 
-    func testReceiveFailureReturnsAvailableText() async throws {
+    func testReceiveFailureReturnsAvailableFinalText() async throws {
         let socket = GeminiTestWebSocket()
         let session = try await makeSession(socket: socket, clock:
```

**File**: `TypeWhisperPluginSDK/Plugins/GeminiPlugin/Tests/GeminiWebSocketPingTests.swift` (removed, +0/-39)
```diff
@@ -1,39 +0,0 @@
-import Foundation
-import XCTest
-@testable import GeminiPlugin
-
-final class GeminiWebSocketPingTests: XCTestCase {
-    func testPongHandlerCalledAgainAfterSuccessIsIgnored() async throws {
-        try await GeminiWebSocketPing.send { pongReceiveHandler in
-            pongReceiveHandler(nil)
-            pongReceiveHandler(URLError(.cancelled))
-        }
-    }
-
-    func testPongHandlerCalledAgainAfterFailureKeepsFirstError() async {
-        do {
-            try await GeminiWebSocketPing.send { pongReceiveHandler in
-                pongReceiveHandler(URLError(.networkConnectionLost))
-                pongReceiveHandler(URLError(.cancelled))
-            }
-            XCTFail("Expected the first ping error")
-        } catch {
-            XCTAssertEqual((error as? URLError)?.code, .networkConnectionLost)
-        }
-    }
-
-    func testConcurrentPongHandlerCallsResumeOnce() async {
-        for _ in 0..<100 {
-            do {
-                try await GeminiWebSocketPing.send { pongReceiveHandler in
-                    DispatchQueue.concurrentPerform(iterations: 4) { _ in
-                        pongReceiveHandler(URLError(.cancelled))
-                    }
-                }
-                XCTFail("Expected the ping to fail")
-            } catch {
-                XCTAssertEqual((error as? URLError)?.code, .cancelled)
-            }
-        }
-    }
-}
```

**File**: `TypeWhisperPluginSDK/Plugins/GeminiPlugin/manifest.json` (modified, +1/-1)
```diff
@@ -1,7 +1,7 @@
 {
     "id": "com.typewhisper.gemini",
     "name": "Gemini",
-    "version": "1.1.10",
+    "version": "1.1.11",
     "minHostVersion": "1.8.0",
     "sdkCompatibilityVersion": "v1",
     "minOSVersion": "14.0",
```

**File**: `docs/release-notes/unreleased.md` (modified, +1/-0)
```diff
@@ -8,6 +8,7 @@
 - Plugins: When a plugin update needs a restart, the plugin's page now shows **Restart Now** next to "Restart TypeWhisper to finish updating.", so you no longer quit and reopen TypeWhisper yourself. One restart finishes every plugin update that is waiting, and Settings opens again on Discover plugins. If TypeWhisper is still recording, transcribing or downloading a plugin, Restart Now asks first. **Update All and Restart** asks the same way when such work started while its downloads ran. When some of its updates fail, its message now offers **Restart Now** to finish the others.
 - Recorder: In the meeting picker of a recording, choosing an event or **Remove Meeting** now closes the picker. It used to stay open with the checkmark on the old meeting, so it looked as if nothing had happened, although the change was saved. **Remove Meeting** is now red and highlighted on hover like the events above it, instead of grey as if it were turned off.
 - Recorder: A transcript you edit in History now also changes the transcript beside the recording (`.txt`), the Markdown of a calendar recording (`.transcript.md`) and, with Live Sync, its Obsidian note. Before, only History had the edit. Text you edit before the speakers are detected now also appears in the transcript by speaker, which showed the transcribed text before. Plugins get the edited text with `recorderTranscriptUpdated`. (#2211)
+- Gemini 1.1.11: When Gemini's live model has sent only provisional text for the end of a dictation, because its final text did not arrive or the connection dropped, TypeWhisper now transcribes the whole recording again instead of inserting the provisional text, whose words can still change. The same happens when Gemini announces during a dictation that it will end the connection, unless it has finished transcribing the end of the recording. After the up to 5 seconds TypeWhisper waits for the final text, this takes about 2 to 3 seconds more for a 25-second dictation. TypeWhisper for iOS already does this.
 - Recorder: A Recorder recording transcribed again in History now gets that transcript in its own files and in plugins such as Obsidian. Before, only History had the new text: the transcript files beside the recording kept the earlier one, and speakers detected afterwards for the new text never reached those files or the Obsidian note, also not after changing the recording's meeting. The new text now replaces the transcript beside the recording, keeps its meeting, and goes to plugins as a new transcript, the same way as transcribing the recording again in the Recorder; speakers detected for it follow.
 - Gemini 1.1.10: Dictations with Gemini Transcribe 1 no longer keep only their first words. The plugin knew no live model for Transcribe 1, so TypeWhisper previewed it by sending the last seconds of the recording to Gemini every few seconds and then inserted that preview as the transcript. The preview covers the audio only up to its last answer, so in our tests a 12-second dictation came back with its first three seconds. Transcribe 1 now shows the text while you speak through Gemini Transcribe Live 1, as Gemini 3.5 Transcribe does through its live model. A Gemini model without a live model gets the whole recording transcribed after you stop. Transcribe 1 is the default for new setups, and a model you picked before stays selected. Recordings whose compressed audio is under 14 MB, about half an hour, now go to Gemini with the request instead of being uploaded first, so in our tests a 25-second recording came back after 2 to 3 seconds instead of 5 to 6. Longer recordings are still uploaded, and the plugin deletes the file afterwards without making you wait. Stopping a dictation while a preview was still on its way could also make TypeWhisper quit unexpectedly; the plugin no longer starts a request for a preview that was already cancelled. The model list loads again when it is more than a day old, while TypeWhisper runs and when the plugin settings open, so new Gemini models appear without pressing Refresh.
 - WhisperKit 1.3.2: Dictionary terms no longer add several seconds to every dictation. On an M1 Pro, test dictations with 30 terms took 8.9 seconds instead of 17.3. A dictation of up to 30 seconds is now transcribed without the terms first and a second time only when its words come close to a term, so a dictation that contains one still takes longer. (#2230)
```

---

### Incident Patch 2: `cac5d05a` (2026-12-22)
**Commit Message**: (bug) Stop a plugin request in a cancelled task from ending TypeWhisper (#2235)

* (chore) Add the 1.9.0 release notes and start the 1.9.1 development line

Adds the stable 1.9.0 notes, compared with 1.8.3. Stable 1.9.0 is tagged
on the Release Candidate 1 commit 682bef9d, whose Mac App Store build is
in App Review, so the notes match RC1 apart from the Polar line in Fixes
and the compatibility section.

Moves main and the App Store edition to 1.9.1, keeps only the changes
merged after RC1 in the unreleased notes, points the README and the
release readiness guide at 1.9.0, and notes in the support matrix that
the HTTP API always requires its token.

* (bug) Stop a plugin request in a cancelled task from ending TypeWhisper

PluginHTTPClient reset the request's session in its cancellation handler.
In a task that is already cancelled, that handler runs before the request
exists, so the request was created on an invalidated URLSession, which
raises an exception and aborts the app.

A shared session taken out of use is now invalidated only after its last
request ends, and dedicated sessions are left to dataWithRetries.

* Run the cancelled long-upload test on its own session

* Say that

**File**: `TypeWhisperPluginSDK/Sources/TypeWhisperPluginSDK/HostServices.swift` (modified, +75/-26)
```diff
@@ -260,6 +260,14 @@ public enum PluginHTTPClient {
         lock.withLock { _jitterFraction }
     }
     nonisolated(unsafe) private static var sharedSession: (any PluginHTTPClientSession)?
+    /// Requests that took a shared session and have not ended, by session. A shared
+    /// session taken out of use stays valid until its last request ends: a request
+    /// created on an invalidated `URLSession` raises an Objective-C exception, which
+    /// ends the app.
+    nonisolated(unsafe) private static var sharedSessionRequestCounts: [ObjectIdentifier: Int] = [:]
+    /// Shared sessions taken out of use that still have requests, invalidated when
+    /// the last one ends.
+    nonisolated(unsafe) private static var retiredSharedSessions: [ObjectIdentifier: any PluginHTTPClientSession] = [:]
     nonisolated(unsafe) private static var sessionFactory: (URLSessionConfiguration) -> any PluginHTTPClientSession = {
         URLSession(configuration: $0)
     }
@@ -395,13 +403,13 @@ public enum PluginHTTPClient {
     }
 
     public static func resetSharedSession(reason: String? = nil) {
-        let session = lock.withLock {
-            let existing = sharedSession
+        let idleSession = lock.withLock { () -> (any PluginHTTPClientSession)? in
+            guard let existing = sharedSession else { return nil }
             sharedSession = nil
-            return existing
+            return retireLocked(existing)
         }
 
-        session?.finishTasksAndInvalidate()
+        idleSession?.finishTasksAndInvalidate()
         if let reason {
             logger.info("Reset shared plugin HTTP session: \(reason)")
         } else {
@@ -478,10 +486,12 @@ public enum PluginHTTPClient {
         var unsentRestarts = 0
 
         while true {
-            let session = dedicatedConfiguration.map { sessionFactory($0) } ?? sharedOrCreateSession()
+            let session = dedicatedConfiguration.map { sessionFactory($0) } ?? takeSharedSession()
             defer {
                 if dedicatedConfiguration != nil {
                     session.finishTasksAndInvalidate()
+                } else {
+                    endRequest(onSharedSession: session)
                 }
             }
             let sessionDescription = dedicatedConfiguration.map {
@@ -491,7 +501,11 @@ public enum PluginHTTPClient {
             let start = ContinuousClock.now
 
             do {
-                let (data, response) = try await dataStartingFreshAfterCancellation(for: request, on: session)
+                let (data, response) = try await dataStartingFreshAfterCancellation(
+                    for: request,
+                    on: session,
+                    isShared: dedicatedConfiguration == nil
+                )
                 let elapsed = ContinuousClock.now - start
                 let status = (response as? HTTPURLResponse)?.statusCode ?? 0
                 logger.info("\(method) \(url) -> \(status) (\(elapsed))")
@@ -551,13 +565,13 @@ public enum PluginHTTPClient {
                 try await sleeper(delay)
             } catch {
                 let elapsed = ContinuousClock.now - start
-                // Another request's cancellation can invalidate the shared session
-                // after this request borrowed it but before its task started. That
-                // surfaces as `.cancelled` although this task was not cancelled.
-                // `finishTasksAndInvalidate()` lets running tasks finish, so on a
-                // session that is no longer the shared one, `.cancelled` means the
-                // task was created after the invalidation and sent nothing; only
-                // then is it safe to start over, even for a POST.
+                // A shared session is invalidated only after its last request ended,
+                // so another request's cancellation no longer invalidates it under
+                // this one. Kept as a guard: `finishTasksAndInvalidate()` lets running
+                // tasks finish, so `.cancelled` in a task that was not cancelled, from
+                // a session that is no longer the shared one, means the task was
+                // created after an invalidation and sent nothing. Only then is it safe
+                // to start over, even for a POST.
                 if dedicatedConfiguration == nil,
                    (error as? URLError)?.code == .cancelled,
                    !Task.isCancelled,
@@ -632,16 +646,22 @@ public enum PluginHTTPClient {
     /// of a dictation, the final transcription started on that connection 28 ms later
     /// and hung until its request timeout (#1532). The reset runs in the cancellation
     /// handler, synchronously with `Task.cancel()`, so it lands before any request the
-    /// caller starts next.
+    /// caller starts next. In a task that is already cancelled, the handler runs before
+    /// the request exists, so the session it takes out of use is invalidated only after
+    /// this request ends (#
```

**File**: `TypeWhisperPluginSDK/Tests/TypeWhisperPluginSDKTests/PluginHTTPClientTests.swift` (modified, +86/-1)
```diff
@@ -84,11 +84,81 @@ final class PluginHTTPClientTests: XCTestCase {
         XCTAssertEqual(String(data: data, encoding: .utf8), "ok")
         XCTAssertEqual(store.sessions.count, 2)
         guard store.sessionCount == 2 else { return }
-        XCTAssertTrue(store.sessions[0].didInvalidate)
         XCTAssertEqual(store.sessions[0].requestedPaths, ["/preview"])
         XCTAssertEqual(store.sessions[1].requestedPaths, ["/final"])
+        // The preview's session is invalidated once the preview has ended.
         let previewResult = await preview.result
         XCTAssertThrowsError(try previewResult.get())
+        XCTAssertTrue(store.sessions[0].didInvalidate)
+    }
+
+    func testRequestInACancelledTaskStartsBeforeItsSessionIsInvalidated() async throws {
+        let store = MockHTTPSessionStore()
+        PluginHTTPClient.configureForTesting { _ in
+            // What a URLSession answers for a task that is already cancelled.
+            store.makeSession(outcomes: [.failure(URLError(.cancelled))])
+        }
+
+        // A request started after the dictation's stop cancelled its preview task.
+        let request = Self.request(path: "/after-stop")
+        let cancelled = Task {
+            withUnsafeCurrentTask { $0?.cancel() }
+            _ = try await PluginHTTPClient.data(for: request)
+        }
+        let result = await cancelled.result
+
+        XCTAssertThrowsError(try result.get())
+        XCTAssertEqual(store.sessionCount, 1)
+        XCTAssertEqual(store.sessions[0].requestedPaths, ["/after-stop"])
+        XCTAssertFalse(store.sessions[0].startedAfterInvalidation)
+        XCTAssertTrue(store.sessions[0].didInvalidate)
+    }
+
+    func testDedicatedRequestInACancelledTaskStartsBeforeItsSessionIsInvalidated() async throws {
+        let store = MockHTTPSessionStore()
+        PluginHTTPClient.configureForTesting { configuration in
+            store.makeSession(outcomes: [.failure(URLError(.cancelled))], configuration: configuration)
+        }
+
+        let request = Self.request(path: "/long-after-stop")
+        let cancelled = Task {
+            withUnsafeCurrentTask { $0?.cancel() }
+            // Above the shared session's 600 s, so the request gets its own session.
+            _ = try await PluginHTTPClient.data(for: request, resourceTimeout: 1_650)
+        }
+        let result = await cancelled.result
+
+        XCTAssertThrowsError(try result.get())
+        XCTAssertEqual(store.sessionCount, 1)
+        XCTAssertEqual(store.configurations.map(\.timeoutIntervalForResource), [1_650])
+        XCTAssertFalse(store.sessions[0].startedAfterInvalidation)
+        XCTAssertTrue(store.sessions[0].didInvalidate)
+    }
+
+    func testResetWhileARequestRunsInvalidatesTheSessionWhenTheRequestEnds() async throws {
+        let store = MockHTTPSessionStore()
+        let invalidatedDuringRequest = LockedFlag()
+        PluginHTTPClient.configureForTesting { _ in
+            guard store.sessionCount == 0 else {
+                return store.makeSession(outcomes: [.success(Self.okResponse())])
+            }
+            return store.makeSession(
+                outcomes: [.success(Self.okResponse())],
+                beforeResponding: {
+                    PluginHTTPClient.resetSharedSession(reason: "macOS wake")
+                    invalidatedDuringRequest.value = store.sessions[0].didInvalidate
+                }
+            )
+        }
+
+        _ = try await PluginHTTPClient.data(for: Self.request(path: "/during-wake"))
+        _ = try await PluginHTTPClient.data(for: Self.request(path: "/after-wake"))
+
+        XCTAssertFalse(invalidatedDuringRequest.value)
+        XCTAssertEqual(store.sessionCount, 2)
+        XCTAssertTrue(store.sessions[0].didInvalidate)
+        XCTAssertEqual(store.sessions[1].requestedPaths, ["/after-wake"])
+        XCTAssertFalse(store.sessions[1].didInvalidate)
     }
 
     func testCompletedRequestsKeepTheSharedSession() async throws {
@@ -977,6 +1047,8 @@ private final class MockHTTPSession: PluginHTTPClientSession, @unchecked Sendabl
     private(set) var requestedPaths: [String] = []
     private(set) var requestedRequests: [URLRequest] = []
     private(set) var didInvalidate = false
+    /// A `URLSession` raises an Objective-C exception here, which ends the app.
+    private(set) var startedAfterInvalidation = false
     private let hangsUntilCancelled: Bool
     private let beforeResponding: (@Sendable () -> Void)?
 
@@ -992,6 +1064,9 @@ private final class MockHTTPSession: PluginHTTPClientSession, @unchecked Sendabl
 
     func data(for request: URLRequest) async throws -> (Data, URLResponse) {
         let outcome = lock.withLock {
+            if didInvalidate {
+                startedAfterInvalidation = true
+            }
             requestedRequests.append(request)
             requestedPaths.append(request.url?.path ?? "")
             if outcomes.count > 1 {
@@ -1018,6 +1093,16 @@ private final class MockHTTPS
```

**File**: `docs/release-notes/unreleased.md` (modified, +1/-0)
```diff
@@ -7,6 +7,7 @@
 - Reson8 1.3.0 (requires TypeWhisper 1.8.3): A new Numbers setting writes numbers as digits, such as "25", as before, or as words, such as "twenty-five", with Rumble-2. To keep words, turn off "Normalize spoken numbers to digits", which the settings point out. Recordings and files go to Reson8 in parts of up to four hours instead of five minutes, so with Detect Speakers a speaker keeps one number for up to four hours. The default model is now Rumble-2, which Reson8 recommends, and custom models run on it too; Rumble-2 and Resonant-1 also appear as separate model choices. Pattern sets keep using Resonant-1. With "End dictation when you finish speaking" enabled, dictation may end a little sooner with Rumble-2.
 - Cloud folder sync: Deleted dictionary entries, snippets and History entries no longer come back when a device joins the sync folder more than 90 days later. A Mac removed its deletes after 90 days, even while the folder still held an older copy of the entry from another device. It now keeps a delete until no copy is left, and removes its own outdated files after 90 days. A deleted History entry is now written to the folder once; the Mac used to write the same delete again on every second sync. An edit from a device whose clock runs ahead no longer beats every edit until that date; the Mac holds it back until then. When the folder has two versions of a snippet, one from an older client, the Mac keeps the newer text. Deletes from older versions now reach their snippets, and deletes from Windows also reach entries with words such as "Straße". If a newer version of TypeWhisper has changed the format of the sync folder, the Mac stops syncing and asks for an update instead of overwriting it. (#2247)
 - Plugins: When a plugin update needs a restart, the plugin's page now shows **Restart Now** next to "Restart TypeWhisper to finish updating.", so you no longer quit and reopen TypeWhisper yourself. One restart finishes every plugin update that is waiting, and Settings opens again on Discover plugins. If TypeWhisper is still recording, transcribing or downloading a plugin, Restart Now asks first. **Update All and Restart** asks the same way when such work started while its downloads ran. When some of its updates fail, its message now offers **Restart Now** to finish the others.
+- Plugins: TypeWhisper no longer quits unexpectedly when a cloud plugin starts a request right after its work was cancelled, for example when a dictation stops while its live preview is still being transcribed. TypeWhisper closed the plugin's network session on the cancellation before the request had started on it, and macOS ends an app that starts a request on a closed session. In our tests this happened with Gemini 1.1.9, which deleted its uploaded audio after the stop had cancelled the preview. A session that TypeWhisper replaces after a cancelled request or after the Mac wakes now closes when its last request has ended.
 - Recorder: In the meeting picker of a recording, choosing an event or **Remove Meeting** now closes the picker. It used to stay open with the checkmark on the old meeting, so it looked as if nothing had happened, although the change was saved. **Remove Meeting** is now red and highlighted on hover like the events above it, instead of grey as if it were turned off.
 - Recorder: A transcript you edit in History now also changes the transcript beside the recording (`.txt`), the Markdown of a calendar recording (`.transcript.md`) and, with Live Sync, its Obsidian note. Before, only History had the edit. Text you edit before the speakers are detected now also appears in the transcript by speaker, which showed the transcribed text before. Plugins get the edited text with `recorderTranscriptUpdated`. (#2211)
 - Gemini 1.1.11: When Gemini's live model has sent only provisional text for the end of a dictation, because its final text did not arrive or the connection dropped, TypeWhisper now transcribes the whole recording again instead of inserting the provisional text, whose words can still change. The same happens when Gemini announces during a dictation that it will end the connection, unless it has finished transcribing the end of the recording. After the up to 5 seconds TypeWhisper waits for the final text, this takes about 2 to 3 seconds more for a 25-second dictation. TypeWhisper for iOS already does this.
```

---

### Incident Patch 3: `521a433c` (2026-12-22)
**Commit Message**: (bug) Keep the ChatGPT login when the plugin is turned off during a renewal (#2283)

* (bug) Keep the ChatGPT login when the plugin or its account changes during a request

- Save a renewed refresh token even if the plugin was turned off meanwhile
- Keep it when OpenAI refuses the plan during the renewal
- Ignore a usage limit reported for the account used before
- Number several workspaces of one account in the settings

* Reject a ChatGPT reply with a damaged event

* Share the ChatGPT login between instances of the plugin

- A plugin turned off and on again knows about a renewal that still runs
- A late renewal does not overwrite a newer login or bring back a deleted one

* Keep a ChatGPT login that a failed save removed from the Keychain

* Do not bring back a ChatGPT login that is gone from the Keychain

Takes back c15823eb: after a failed save that also removed the item, the plugin
cannot tell that case from an uninstall, which has to delete the login.

* Keep a ChatGPT renewal from saving during an uninstall

* Use the full text of a completed ChatGPT reply after a damaged event

The last event repeats the whole text, so one unreadable event no longer rejects a reply that ar

**File**: `TypeWhisperPluginSDK/Plugins/OpenAIPlugin/OpenAIChatGPTLogin.swift` (modified, +109/-42)
```diff
@@ -118,6 +118,15 @@ final class OpenAIChatGPTAccount: @unchecked Sendable {
         var email: String?
         /// Tells OpenAI which account signs in again. Removed on sign-out.
         var idToken: String?
+        /// OpenAI does not name the workspace, so registrations of the same account are numbered.
+        /// Missing for the first one.
+        var number: Int?
+
+        /// What the settings call it.
+        var name: String? {
+            guard let email, let number else { return email }
+            return "\(email) #\(number)"
+        }
     }
 
     struct Credentials: Codable, Equatable, Sendable {
@@ -174,8 +183,8 @@ final class OpenAIChatGPTAccount: @unchecked Sendable {
         var stored = Stored()
         var notice: Notice?
         var refresh: Task<AccessToken, Error>?
-        /// The Keychain did not take the last change. The host deletes an item before it writes the
-        /// new one, so the Keychain may hold nothing now.
+        /// The Keychain does not have the last change yet, or did not take it. The host deletes an
+        /// item before it writes the new one, so the Keychain may hold nothing now.
         var isUnsaved = false
         var loginServer: OpenAILoopbackOAuthServer?
         var isUsageLimitReached = false
@@ -186,6 +195,10 @@ final class OpenAIChatGPTAccount: @unchecked Sendable {
         }
     }
 
+    /// One for every instance of the plugin: turning it off and on creates a new instance, while a
+    /// renewal the old one started may still run.
+    static let shared = OpenAIChatGPTAccount()
+
     private let state = OSAllocatedUnfairLock(uncheckedState: State())
     private let storageLock = NSLock()
     private let now: @Sendable () -> Date
@@ -195,29 +208,43 @@ final class OpenAIChatGPTAccount: @unchecked Sendable {
     }
 
     func activate(host: HostServices) {
-        var stored = Stored()
-        if let secret = host.loadSecret(key: Self.storageKey),
-           let decoded = try? JSONDecoder().decode(Stored.self, from: Data(secret.utf8)) {
-            stored = decoded
+        // A renewal goes on while the plugin is turned off. Until its result is saved, the Keychain
+        // holds a refresh token that is used up.
+        let isNewerThanSaved = state.withLockUnchecked { $0.refresh != nil || $0.isUnsaved }
+        // Waits for a save in progress, which deletes the item first.
+        let saved = storageLock.withLock { Self.savedLogin(in: host) }
+        let stored = state.withLockUnchecked { state in
+            state.host = host
+            // Without a saved login the plugin was uninstalled, or a failed save removed the login.
+            // Both look the same here, and a login the user deleted must not come back.
+            if saved == nil || !isNewerThanSaved {
+                state.stored = saved ?? Stored()
+                state.isUnsaved = false
+            }
+            state.isUsageLimitReached = false
+            return state.stored
         }
         // Set by every earlier login, so other launches do not wait for the Keychain.
         if host.userDefault(forKey: Self.legacyExpiryKey) != nil {
             removeLegacyLogin(from: host, isSignedIn: stored.credentials != nil)
         }
         let notice = (host.userDefault(forKey: Self.noticeKey) as? String).flatMap(Notice.init(rawValue:))
-        state.withLockUnchecked {
-            $0.host = host
-            $0.stored = stored
-            $0.notice = notice
-        }
+        state.withLockUnchecked { $0.notice = notice }
+    }
+
+    private static func savedLogin(in host: HostServices) -> Stored? {
+        host.loadSecret(key: storageKey).flatMap { try? JSONDecoder().decode(Stored.self, from: Data($0.utf8)) }
     }
 
     func deactivate() {
         saveAgainIfNeeded()
-        let server = state.withLockUnchecked { state in
-            state.host = nil
-            defer { state.loginServer = nil }
-            return state.loginServer
+        // Waits for a save in progress. Uninstalling the plugin deletes the login right after this.
+        let server = storageLock.withLock {
+            state.withLockUnchecked { state in
+                state.host = nil
+                defer { state.loginServer = nil }
+                return state.loginServer
+            }
         }
         if let server {
             Task { await server.stop() }
@@ -284,18 +311,29 @@ final class OpenAIChatGPTAccount: @unchecked Sendable {
 
     /// Whether the last request ended at the plan's limit or at the one set for TypeWhisper.
     var isUsageLimitReached: Bool {
-        get { state.withLockUnchecked { $0.isUsageLimitReached } }
-        set { state.withLockUnchecked { $0.isUsageLimitReached = newValue } }
+        state.withLockUnchecked { $0.isUsageLimitReached }
+    }
+
+    /// An answer that arrives after the user changed the account says nothing about the new one.
+    func setUsageLimitReached(_ isReached: Bool, for token: AccessTo
```

**File**: `TypeWhisperPluginSDK/Plugins/OpenAIPlugin/OpenAIPlugin.swift` (modified, +9/-8)
```diff
@@ -1758,7 +1758,8 @@ final class OpenAIPlugin: NSObject,
     fileprivate var _liveTranscriptionDelay: OpenAILiveTranscriptionDelay = .low
     fileprivate var _authMode: OpenAIAuthMode = .apiKey
     #if !APPSTORE
-    let chatGPT = OpenAIChatGPTAccount()
+    /// Tests replace it, so that they do not share an account.
+    var chatGPT = OpenAIChatGPTAccount.shared
     #endif
     fileprivate var _reasoningEffort: OpenAIReasoningEffort = .medium
     fileprivate var _llmTemperatureModeRaw: String = PluginLLMTemperatureMode.providerDefault.rawValue
@@ -2950,10 +2951,10 @@ final class OpenAIPlugin: NSObject,
                 throw OpenAIChatGPTReply.error(from: data, statusCode: response.statusCode)
             }
             let text = try OpenAIChatGPTReply.text(fromEventStream: data)
-            chatGPT.isUsageLimitReached = false
+            chatGPT.setUsageLimitReached(false, for: token)
             return text
         } catch OpenAIChatGPTError.usageLimitReached {
-            chatGPT.isUsageLimitReached = true
+            chatGPT.setUsageLimitReached(true, for: token)
             throw OpenAIChatGPTError.usageLimitReached
         } catch OpenAIChatGPTError.planUsageNotAllowed {
             chatGPT.planUsageWasRefused(for: token)
@@ -3573,8 +3574,8 @@ private struct OpenAISettingsView: View {
                 signOutOfChatGPT()
             }
             .buttonStyle(.bordered)
-            if let email = registration?.email {
-                Text(email)
+            if let name = registration?.name {
+                Text(name)
                     .font(.caption)
                     .foregroundStyle(.secondary)
                     .textSelection(.enabled)
@@ -3595,7 +3596,7 @@ private struct OpenAISettingsView: View {
             if !registrations.isEmpty {
                 Menu(String(localized: "Other Account", bundle: bundle)) {
                     ForEach(registrations.dropFirst(), id: \.clientID) { registration in
-                        Button(registration.email ?? registration.clientID) {
+                        Button(registration.name ?? registration.clientID) {
                             signInWithChatGPT(registration)
                         }
                     }
@@ -3608,8 +3609,8 @@ private struct OpenAISettingsView: View {
         }
         .disabled(chatGPTActivity != nil)
 
-        if let email = registrations.first?.email {
-            Text("Last used: \(email)", bundle: bundle)
+        if let name = registrations.first?.name {
+            Text("Last used: \(name)", bundle: bundle)
                 .font(.caption)
                 .foregroundStyle(.secondary)
         }
```

**File**: `TypeWhisperPluginSDK/Plugins/OpenAIPlugin/Tests/OpenAIChatGPTLoginTests.swift` (modified, +218/-0)
```diff
@@ -87,6 +87,8 @@ final class OpenAIChatGPTLoginTests: XCTestCase {
         XCTAssertEqual(account.registrations.map(\.clientID), ["oaiapp_2", "oaiapp_1"])
         XCTAssertEqual(account.activeRegistration?.clientID, "oaiapp_2")
 
+        XCTAssertEqual(account.registrations.map(\.name), ["two@example.com", "user+1@example.com"])
+
         // The user picks the second account although the first one was chosen in TypeWhisper.
         openAI.configure { $0.callbackClientID = .omitted }
         do {
@@ -303,6 +305,28 @@ final class OpenAIChatGPTLoginTests: XCTestCase {
         XCTAssertNil(host.userDefault(forKey: "oauthExpiresAt"))
     }
 
+    func testWorkspacesOfOneAccountAreNumbered() async throws {
+        let openAI = FakeOpenAI()
+        let host = try Self.signedInHost(expiresIn: 3_600)
+        let account = OpenAIChatGPTAccount()
+        account.activate(host: host)
+
+        openAI.configure { $0.email = "user@example.com"; $0.clientID = "oaiapp_2" }
+        try await account.signIn(with: nil, openURL: openAI.browser)
+        openAI.configure { $0.clientID = "oaiapp_3" }
+        try await account.signIn(with: nil, openURL: openAI.browser)
+        XCTAssertEqual(account.registrations.map(\.name), ["user@example.com #3", "user@example.com #2", "user@example.com"])
+
+        // Signing in again changes the order, not the names.
+        for clientID in ["oaiapp_1", "oaiapp_2"] {
+            try await account.signIn(with: account.registrations.first { $0.clientID == clientID }, openURL: openAI.browser)
+        }
+        let restarted = OpenAIChatGPTAccount()
+        restarted.activate(host: host)
+        XCTAssertEqual(restarted.registrations.map(\.clientID), ["oaiapp_2", "oaiapp_1", "oaiapp_3"])
+        XCTAssertEqual(restarted.registrations.map(\.name), ["user@example.com #2", "user@example.com", "user@example.com #3"])
+    }
+
     // MARK: Tokens
 
     func testRequestsAtTheSameTimeShareOneRenewal() async throws {
@@ -378,6 +402,187 @@ final class OpenAIChatGPTLoginTests: XCTestCase {
         XCTAssertEqual(account.status, .signedOut)
     }
 
+    func testARenewalIsSavedAfterThePluginWasTurnedOff() async throws {
+        let openAI = FakeOpenAI()
+        openAI.configure { $0.tokenDelay = .milliseconds(200) }
+        let host = try Self.signedInHost(expiresIn: -10)
+        let account = OpenAIChatGPTAccount()
+        account.activate(host: host)
+        let request = Task { try await account.accessToken() }
+        while openAI.tokenRequests.isEmpty { try await Task.sleep(for: .milliseconds(5)) }
+
+        account.deactivate()
+        _ = try await request.value
+        XCTAssertEqual(try Self.stored(in: host).credentials?.refreshToken, "refresh-1")
+
+        // A renewal that starts now could not be saved.
+        do {
+            _ = try await account.accessToken(replacing: .init(value: "access-1", clientID: "oaiapp_1"))
+            XCTFail("Expected no renewal while the plugin is turned off")
+        } catch OpenAIChatGPTError.notSignedIn {}
+        XCTAssertEqual(openAI.tokenRequests.count, 1)
+    }
+
+    func testTurningThePluginOffAndOnDuringARenewalKeepsTheNewestLogin() async throws {
+        XCTAssertTrue(OpenAIPlugin().chatGPT === OpenAIPlugin().chatGPT, "Every instance has to know about the renewal")
+
+        for signsOut in [false, true] {
+            let openAI = FakeOpenAI()
+            openAI.configure { $0.tokenDelay = .milliseconds(200) }
+            let host = try Self.signedInHost(expiresIn: -10)
+            let account = OpenAIChatGPTAccount()
+            account.activate(host: host)
+            let request = Task { try await account.accessToken() }
+            while openAI.tokenRequests.isEmpty { try await Task.sleep(for: .milliseconds(5)) }
+
+            account.deactivate()
+            account.activate(host: host)
+            if signsOut {
+                _ = try await account.signOut()
+            } else {
+                let token = try await account.accessToken()
+                XCTAssertEqual(token.value, "access-1")
+            }
+            _ = try await request.value
+            XCTAssertEqual(openAI.tokenRequests.count, 1)
+            XCTAssertEqual(try Self.stored(in: host).credentials?.refreshToken, signsOut ? nil : "refresh-1")
+        }
+    }
+
+    func testARenewalThatWasNotSavedIsKnownWhenThePluginIsTurnedOnAgain() async throws {
+        let openAI = FakeOpenAI()
+        openAI.configure { $0.tokenDelay = .milliseconds(200) }
+        let host = try Self.signedInHost(expiresIn: -10)
+        let account = OpenAIChatGPTAccount()
+        account.activate(host: host)
+        let request = Task { try await account.accessToken() }
+        while openAI.tokenRequests.isEmpty { try await Task.sleep(for: .milliseconds(5)) }
+
+        account.deactivate()
+        host.storeSecretError = CocoaError(.fileWriteUnknown)
+        _ = try await request.value
+        XCTAssertEqual(try Self.stored(in: h
```

**File**: `TypeWhisperPluginSDK/Plugins/OpenAIPlugin/Tests/OpenAIPluginTests.swift` (modified, +1/-0)
```diff
@@ -15,6 +15,7 @@ enum OpenAITestDates {
 func makeOpenAIPlugin(at date: Date = OpenAITestDates.beforeLegacyShutdown) -> OpenAIPlugin {
     let plugin = OpenAIPlugin()
     plugin.currentDate = { date }
+    plugin.chatGPT = OpenAIChatGPTAccount()
     return plugin
 }
 
```

**File**: `TypeWhisperPluginSDK/Sources/TypeWhisperPluginSDKTesting/PluginTestSupport.swift` (modified, +3/-0)
```diff
@@ -67,6 +67,8 @@ public final class PluginTestHostServices: HostServices, HostModelLifecyclePolic
     public var modelDownloadRefusal: String?
     /// Set to simulate a Keychain that takes no changes.
     public var storeSecretError: Error?
+    /// Runs before a change reaches the Keychain, to simulate one that takes its time.
+    public var willStoreSecret: (@Sendable () -> Void)?
 
     public init(
         defaults: [String: Any] = [:],
@@ -115,6 +117,7 @@ public final class PluginTestHostServices: HostServices, HostModelLifecyclePolic
     }
 
     public func storeSecret(key: String, value: String) throws {
+        willStoreSecret?()
         if let storeSecretError { throw storeSecretError }
         lock.withLock {
             state.secrets[key] = value
```

#### Recent Merged Pull Requests:
- **PR #2283** (2026-12-22): (bug) Keep the ChatGPT login when the plugin is turned off during a renewal (@SeoFood)
- **PR #2281** (2026-12-22): (feature) Add a Get API Key button to the settings of cloud plugins (@SeoFood)
- **PR #2280** (2026-12-22): (bug) Stop Gemini's Smart mode from repeating text after a spoken correction (@SeoFood)
- **PR #2279** (2026-12-22): (feature) Connect ChatGPT with OpenAI's sign-in for open-source apps (@SeoFood)
- **PR #2278** (2026-12-22): (bug) Keep the ChatGPT login waiting for OpenAI's redirect only (@SeoFood)
- **PR #2277** (2026-12-22): (bug) Check plugin identifiers and quote the app path when installing the command line tool (@SeoFood)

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

## X. (bug) Transcribe the whole recording when Gemini Live ends on provisional text

**RULE**:
When implementing operations in `TypeWhisperPluginSDK/Plugins/GeminiPlugin/GeminiPlugin.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TypeWhisper/typewhisper-mac. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `212a155c`: (bug) Transcribe the whole recording when Gemini Live ends on provisional text. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `TypeWhisperPluginSDK/Plugins/GeminiPlugin/GeminiPlugin.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
///
/// Gemini closes a session with code 1008, without a `goAway`, when the client
/// sends nothing after setup. Its documentation names 120 seconds, but both
/// transcription Live models closed idle sessions after 60 seconds, and
/// WebSocket pings did not delay that. So the ready connection is closed after
/// `standbyLifetime` instead of kept alive, and the next dictation connects anew.
    private let standbyLifetime: Duration
        standbyLifetime: Duration = .seconds(45),
        self.standbyLifetime = standbyLifetime
        let standbyLifetime = standbyLifetime
            await session.prepareStandby(lifetime: standbyLifetime)
    private var standbyDeadline: ContinuousClock.Instant?
   
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    func ping() async throws
    func ping() async throws {
        try await GeminiWebSocketPing.send { socket.sendPing(pongReceiveHandler: $0) }
    }
enum GeminiWebSocketPing {
    /// URLSession can call the pong handler more than once, for example with an
    /// error once the socket is cancelled. Resuming a checked continuation twice
    /// traps the whole app, so only the first call counts.
    static func send(_ sendPing: (@escaping @Sendable (Error?) -> Void) -> Void) async throws {
        let completed = OSAllocatedUnfairLock(initialState: false)
        try await withCheckedThrowingContinuation { (continuation: CheckedContinuation<Void, Error>) in
            sendPing { error in
                let isFirstCall = completed.withLock { completed in
                    defer { completed = true }
                    return !completed
                }
                guard isFirstCall else { return }
                if let error {
                    continuation.resume(throwing: error)
                } else {
                    continuation.resume()
                }
            }
        }
    }
}

    private let idleTimeout: Duration
    private let pingInterval: Dur
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `212a155c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
