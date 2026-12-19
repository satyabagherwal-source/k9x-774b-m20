# Domain G — Architecture Intelligence: Architecture Intelligence: typewhisper-typewhisper-mac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "typewhisper-typewhisper-mac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T07:40:19.835Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-typewhisper-typewhisper-mac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typewhisper-typewhisper-mac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T07:40:19.835Z`  
> **Learning ID**: `LEARN-EVO-typewhisper-typewhisper-mac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), E (Creative Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 80%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from typewhisper-typewhisper-mac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/typewhisper-typewhisper-mac-learnings.md`  
> **Source**: github ([https://github.com/TypeWhisper/typewhisper-mac](https://github.com/TypeWhisper/typewhisper-mac))  
> **Source Version**: `57030785`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T07:40:09.776Z  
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
> **Harvest Timestamp**: 2026-12-19T07:40:09.769Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `TypeWhisper/typewhisper-mac`
- **Description**: Local speech-to-text for macOS  on-device AI, fully private, optional cloud
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1992 stars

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
            dictionary: nil,
            snippet: nil,
            historyPayloadVersion: collection == .history ? 1 : nil,
            historyGeneration: nil,
            historyCompone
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

### Incident Patch 1: `31cbbcf0` (2026-12-16)
**Commit Message**: (bug) Let a Recorder stop wait for a start that is still running (#2209)

* (bug) Let a Recorder stop wait for a start that is still running

AudioRecorderService.startRecording and stopCapture both run off the main
actor. A stop that came while the start waited for its capture (the
system audio stream, or a test override) reset finalOutputURL, micTempURL
and the other recording fields from another thread while the start was
still writing them. The test host crashed when it released the service
(EXC_BREAKPOINT in swift_unknownObjectRelease, destroying a URL? in
deinit): testManualStopDuringCalendarStartupPersistsMetadata crashed in
run 19 and run 74 of two local 200-run loops, and once in CI on #2201.

A first-in, first-out async lock now lets a start and a stop run one at a
time. The stop releases it once the recording's fields are reset, before
the speech classification, so a following recording does not wait for it.

* (bug) Wait in the start and stop test until the stop queues behind the start

The test slept 200 ms and checked that the stop had not finished. If the
stop task had not run yet, the test passed without a stop waiting on the
lock. The service now reports how many c

**File**: `TypeWhisper/Services/AudioRecorderService.swift` (modified, +57/-0)
```diff
@@ -710,6 +710,11 @@ final class AudioRecorderService: ObservableObject, @unchecked Sendable {
     private(set) var systemAudioStartDate: Date?
     private let systemAudioDiagnosticsLock = OSAllocatedUnfairLock(initialState: SystemAudioCaptureDiagnostics())
 
+    /// Lets a start and a stop change the fields below one at a time.
+    private let lifecycleLock = RecorderLifecycleLock()
+    /// How many starts or stops wait for the one that is running. Tests use it to
+    /// see a stop queue up behind a start.
+    var lifecycleWaiterCount: Int { lifecycleLock.waiterCount }
     private var micTempURL: URL?
     private var systemTempURL: URL?
     private var finalOutputURL: URL?
@@ -901,6 +906,11 @@ final class AudioRecorderService: ObservableObject, @unchecked Sendable {
             throw RecorderError.noSourceEnabled
         }
 
+        // A stop that arrives while the capture starts waits for the start, so
+        // both never write the recording's fields from two threads at once.
+        await lifecycleLock.lock()
+        defer { lifecycleLock.unlock() }
+
         self.micEnabled = micEnabled
         self.systemAudioEnabled = systemAudioEnabled
         self.outputFormat = format
@@ -1003,6 +1013,11 @@ final class AudioRecorderService: ObservableObject, @unchecked Sendable {
     }
 
     func stopCapture(includeTranscriptionSamples: Bool = false) async -> StoppedRecording {
+        // Waits for a start that is still running. Released once the recording's
+        // fields are reset, so the speech classification below does not hold up
+        // the next recording.
+        await lifecycleLock.lock()
+
         // Stop timer
         durationTimer?.invalidate()
         durationTimer = nil
@@ -1072,6 +1087,7 @@ final class AudioRecorderService: ObservableObject, @unchecked Sendable {
             self.micLevel = 0
             self.systemLevel = 0
         }
+        lifecycleLock.unlock()
 
         // Classified after the reset above, on copies of the tracks: the
         // classifier takes about a second for five minutes of audio, and
@@ -2580,6 +2596,47 @@ final class AudioRecorderService: ObservableObject, @unchecked Sendable {
     }
 }
 
+// MARK: - Recorder Lifecycle Lock
+
+/// A first-in, first-out lock for async code. Unlike a plain lock it can be
+/// held across an `await`, such as a capture that is still starting.
+private final class RecorderLifecycleLock: Sendable {
+    private struct State {
+        var isLocked = false
+        var waiters: [CheckedContinuation<Void, Never>] = []
+    }
+
+    private let state = OSAllocatedUnfairLock(initialState: State())
+
+    var waiterCount: Int { state.withLock { $0.waiters.count } }
+
+    func lock() async {
+        await withCheckedContinuation { (continuation: CheckedContinuation<Void, Never>) in
+            let acquired = state.withLock { state -> Bool in
+                guard state.isLocked else {
+                    state.isLocked = true
+                    return true
+                }
+                state.waiters.append(continuation)
+                return false
+            }
+            if acquired { continuation.resume() }
+        }
+    }
+
+    func unlock() {
+        let next = state.withLock { state -> CheckedContinuation<Void, Never>? in
+            guard !state.waiters.isEmpty else {
+                state.isLocked = false
+                return nil
+            }
+            // The next waiter takes the lock over directly.
+            return state.waiters.removeFirst()
+        }
+        next?.resume()
+    }
+}
+
 // MARK: - System Level Setter (breaks Sendable capture chain for Swift 6)
 
 private final class SystemLevelSetter: @unchecked Sendable {
```

**File**: `TypeWhisperTests/AudioRecorderViewModelTests.swift` (modified, +41/-0)
```diff
@@ -2731,6 +2731,47 @@ final class AudioRecorderViewModelTests: XCTestCase {
         XCTAssertNil(recording.transcript)
     }
 
+    /// A stop that came while the capture was starting changed the recording's
+    /// fields from another thread, which could crash when the service was released.
+    func testAStopWaitsForTheStartThatIsStillRunning() async throws {
+        let recorderService = AudioRecorderService()
+        recorderService.recordingsDirectoryOverride = makeTemporaryDirectory()
+        let startGate = RecorderStartGate()
+        recorderService.startRecordingOverride = { _, _, _, outputURL, _ in
+            await startGate.wait(outputURL: outputURL)
+        }
+        recorderService.stopRecordingOverride = { $0 }
+
+        let startTask = Task {
+            try await recorderService.startRecording(micEnabled: true, systemAudioEnabled: false, format: .wav)
+        }
+        var startReachedCapture = await startGate.hasStarted()
+        for _ in 0..<1000 where !startReachedCapture {
+            try await Task.sleep(for: .milliseconds(10))
+            startReachedCapture = await startGate.hasStarted()
+        }
+        XCTAssertTrue(startReachedCapture, "The start reached the capture")
+
+        let stopFinished = OSAllocatedUnfairLock(initialState: false)
+        let stopTask = Task {
+            let stoppedRecording = await recorderService.stopCapture()
+            stopFinished.withLock { $0 = true }
+            return stoppedRecording
+        }
+        var stopQueued = recorderService.lifecycleWaiterCount == 1
+        for _ in 0..<1000 where !stopQueued && !stopFinished.withLock({ $0 }) {
+            try await Task.sleep(for: .milliseconds(10))
+            stopQueued = recorderService.lifecycleWaiterCount == 1
+        }
+        XCTAssertTrue(stopQueued, "The stop queues up behind the start")
+        XCTAssertFalse(stopFinished.withLock { $0 }, "The stop waits while the capture starts")
+
+        await startGate.resume()
+        let startedURL = try await startTask.value
+        let stoppedRecording = await stopTask.value
+        XCTAssertEqual(stoppedRecording.finalOutputURL, startedURL)
+    }
+
     func testAStopDuringStartupReportsNoSession() async throws {
         try preserveStandardDefaults()
         let recorderService = AudioRecorderService()
```

**File**: `docs/release-notes/unreleased.md` (modified, +1/-0)
```diff
@@ -1,5 +1,6 @@
 # Unreleased
 
+- Recorder: A stop while the Recorder is still starting a recording, for example when you click Stop right after Start, no longer risks a crash. The stop and the start changed the same recording details at the same time. The stop now waits until the capture has started and then ends it.
 - Microphone access: When macOS asks for the microphone on its own as TypeWhisper starts, as macOS 27.3 does after a new install, allowing it now shows as granted. Setup, Home and Settings kept showing "Needs Access" or "Microphone access required" until TypeWhisper was restarted, and dictations stopped with "Microphone permission required." TypeWhisper now asks macOS itself when one of these views appears or a dictation finds no access. If you already answered, macOS replies at once without asking again; if not, its prompt appears there, as it did after clicking Grant Access. (#2057)
 - Recorder: With auto-stop on, a call without a calendar event now shows the stop warning as soon as you hang up, as a calendar meeting does. Before, the Recorder waited 90 seconds without meeting audio and then ran the 15-second warning, so it kept recording for almost two minutes after the call, and room sound from that time could end up in the transcript as invented text. The warning now shows at once when the call app stops the microphone and the call audio together. A chat ping or the call-ended tone does not cancel it; the microphone coming back for three seconds, as after a reconnect, does. If the microphone was already off, for example because you muted it, a pause in the call audio still waits 90 seconds. The call-ended tone that new Teams plays for about 11 seconds after you leave a call no longer counts as the call, in calendar meetings too.
 - Recorder: With Premium, the calendar button of a recording links it to a calendar event afterwards, also when you recorded it by hand, and changes or removes the event when automatic matching picked the wrong one. It lists the events of the recording's day, those during the recording first, so of two meetings back to back the one the recording mostly falls into is on top. The meeting's title then appears below the recording's name, and its Markdown and automations get the meeting's details as if it had been recorded for that event. With Live Sync, its Obsidian note follows. The audio file keeps its name.
```

---

### Incident Patch 2: `80eaea9f` (2026-12-16)
**Commit Message**: (bug) Show the stop warning as soon as you hang up a call without a calendar event (#2202)

* (bug) Show the stop warning as soon as you hang up a call without a calendar event

Ad-hoc recordings waited 90 seconds without meeting audio before the
15-second stop warning, so the Recorder kept recording for almost two
minutes after a hang-up, and room sound from that time reached the
transcript (#1777).

When the meeting audio stops within 5 seconds of the call app's last
microphone use, the policy now treats the gap as a hang-up and shows the
warning at once. Until the warning is dismissed, only the microphone
counts as the call coming back, so a chat ping, the call-ended tone or one
second of microphone followed by speaker sound leaves it in place. A gap
after a mute keeps the 90 seconds.

NativeCallEndFilter tracks each process that ran the microphone and the
speaker together while it runs either of them. When it stops both within
5 seconds of its last microphone use and no process of the app uses the
microphone, the app's sound stops counting until the app uses the
microphone again or a minute has passed. New Teams' call-ended tone, played
from a helper process for about 11 second

**File**: `TypeWhisper/Models/CalendarMeetingAutomationModels.swift` (modified, +62/-0)
```diff
@@ -503,6 +503,68 @@ struct AdHocMeetingSessionTracker: Sendable {
     }
 }
 
+/// Finds the end of a native call at the process level (#1777). New Teams plays its
+/// call-ended tone from a helper process for about 11 seconds after the process that
+/// carried the call stopped the microphone and the speaker. Without this filter the
+/// tone counts as the call, so the hang-up looks like a mute and waits through the
+/// ad-hoc grace.
+///
+/// A call process is one that ran the microphone and the speaker together. It stays
+/// tracked while it runs either of them. When it stops both within the policy's
+/// hang-up window after its last microphone use, and no process of the app uses the
+/// microphone, the app's call has ended: sound from any of its processes then does not
+/// count as meeting audio until the app uses the microphone again. A process that
+/// muted long before its audio stopped does not end the call.
+struct NativeCallEndFilter: Sendable {
+    /// Longer than the call-ended tone and the stop warning. Starts need the microphone
+    /// or the camera, so the filter mostly matters for auto-stop; the limit keeps a
+    /// listen-only call in the same app, joined right after, from staying filtered.
+    static let endedCallLifetime: TimeInterval = 60
+
+    private struct CallProcess: Sendable {
+        let provider: MeetingProvider
+        var lastInputAt: Date
+    }
+
+    private var callProcesses: [pid_t: CallProcess] = [:]
+    private var endedCalls: [MeetingProvider: Date] = [:]
+
+    mutating func activeProcesses(
+        in processes: [MeetingAudioProcess],
+        now: Date,
+        provider: (String) -> MeetingProvider?
+    ) -> [MeetingAudioProcess] {
+        let active = processes.filter { $0.isRunningInput || $0.isRunningOutput }
+        var inputProviders = Set<MeetingProvider>()
+        for process in active {
+            guard let appProvider = provider(process.bundleIdentifier) else { continue }
+            if process.isRunningInput { inputProviders.insert(appProvider) }
+            if var call = callProcesses[process.processID] {
+                if process.isRunningInput { call.lastInputAt = now }
+                callProcesses[process.processID] = call
+            } else if process.isRunningInput && process.isRunningOutput {
+                callProcesses[process.processID] = CallProcess(provider: appProvider, lastInputAt: now)
+            }
+        }
+        let activeIDs = Set(active.map(\.processID))
+        for (processID, call) in callProcesses where !activeIDs.contains(processID) {
+            callProcesses[processID] = nil
+            if !inputProviders.contains(call.provider),
+               now.timeIntervalSince(call.lastInputAt) <= CalendarMeetingAutomationPolicy.autoStopHangUpInputWindow {
+                endedCalls[call.provider] = now
+            }
+        }
+        endedCalls = endedCalls.filter {
+            !inputProviders.contains($0.key) && now.timeIntervalSince($0.value) < Self.endedCallLifetime
+        }
+        guard !endedCalls.isEmpty else { return active }
+        return active.filter { process in
+            guard let appProvider = provider(process.bundleIdentifier) else { return true }
+            return endedCalls[appProvider] == nil
+        }
+    }
+}
+
 struct MeetingCameraActivitySnapshot: Equatable, Sendable {
     let capturedAt: Date
     let availability: MeetingActivityAvailability
```

**File**: `TypeWhisper/Resources/Localizable.xcstrings` (modified, +6/-6)
```diff
@@ -73706,37 +73706,37 @@
         "ru" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Если звонка нет в календаре, обратный отсчёт начинается через 90 секунд тишины. Так короткие паузы не прерывают запись."
+            "value" : "Если звонка нет в календаре, обратный отсчёт начинается сразу, когда приложение для звонков одновременно отключает микрофон и звук звонка, например когда вы завершаете звонок или пропадает связь. Отсчёт исчезнет, когда приложение для звонков снова будет использовать микрофон несколько секунд. Если микрофон уже был выключен, например если вы отключили его во время звонка, отсчёт начинается через 90 секунд тишины. Так короткие паузы не прерывают запись."
           }
         },
         "de" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Bei Anrufen ohne Kalendertermin beginnt der Stopp-Countdown erst nach 90 Sekunden ohne Meeting-Audio. Kurze Unterbrechungen beenden die Aufnahme dadurch nicht."
+            "value" : "Bei Anrufen ohne Kalendertermin beginnt der Stopp-Countdown sofort, wenn die Anruf-App Mikrofon und Anruf-Audio gleichzeitig beendet, etwa beim Auflegen oder bei einem Verbindungsabbruch. Nutzt die Anruf-App das Mikrofon wieder einige Sekunden lang, verschwindet der Countdown. War das Mikrofon schon aus, etwa nach dem Stummschalten, beginnt der Countdown erst nach 90 Sekunden ohne Meeting-Audio. Kurze Unterbrechungen beenden die Aufnahme dadurch nicht."
           }
         },
         "en" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "Calls without a calendar event allow 90 seconds without meeting audio before the stop countdown begins, so brief interruptions do not end the recording."
+            "value" : "For calls without a calendar event, the stop countdown begins at once when the call app stops the microphone and the call audio together, as when you hang up or the connection drops. It goes away once the call app uses the microphone again for a few seconds. If the microphone was already off, for example because you muted it, the countdown waits for 90 seconds without meeting audio, so brief interruptions do not end the recording."
           }
         },
         "es" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "En las llamadas sin evento en el calendario se permiten 90 segundos sin audio de la reunión antes de que empiece la cuenta atrás para detener la grabación, así las interrupciones breves no la terminan."
+            "value" : "En las llamadas sin evento en el calendario, la cuenta atrás para detener la grabación empieza de inmediato cuando la app de llamadas detiene a la vez el micrófono y el audio de la llamada, como al colgar o si se corta la conexión. Desaparece cuando la app de llamadas vuelve a usar el micrófono durante unos segundos. Si el micrófono ya estaba apagado, por ejemplo después de silenciarlo, la cuenta atrás empieza tras 90 segundos sin audio de la reunión, así las interrupciones breves no terminan la grabación."
           }
         },
         "ja" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "カレンダーにない通話では、ミーティング音声が90秒間使用されなくなってから停止カウントダウンが始まるため、短い中断で録音が終了することはありません。"
+            "value" : "カレンダーにない通話では、通話を終えたときや接続が切れたときなど、通話アプリがマイクと通話音声を同時に停止すると、停止カウントダウンがすぐに始まります。通話アプリが再び数秒間マイクを使うと、カウントダウンは消えます。ミュートなどでマイクがすでにオフだった場合は、ミーティング音声が90秒間途切れてからカウントダウンが始まるため、短い中断で録音が終了することはありません。"
           }
         },
         "zh-Hans" : {
           "stringUnit" : {
             "state" : "translated",
-            "value" : "对于没有日历事件的通话，连续 90 秒未检测到会议音频活动后，才会开始停止录音的倒计时，避免短暂中断导致录音结束。"
+            "value" : "对于没有日历事件的通话，如果通话应用同时停止麦克风和通话音频（例如挂断或连接中断时），停止录音的倒计时会立即开始；通话应用重新使用麦克风几秒后，倒计时会消失。如果麦克风此前已关闭（例如静音后），则连续 90 秒没有会议音频后才会开始倒计时，避免短暂中断导致录音结束。"
           }
         }
       }
```

**File**: `TypeWhisper/Services/CalendarMeetingAutomationController.swift` (modified, +8/-3)
```diff
@@ -184,6 +184,7 @@ final class CalendarMeetingAutomationController: ObservableObject {
     private var policy = CalendarMeetingAutomationPolicy()
     private var currentOccurrences: [CalendarMeetingOccurrence] = []
     private var adHocMeetings = AdHocMeetingSessionTracker()
+    private var nativeCallEnds = NativeCallEndFilter()
     private var allOccurrences: [CalendarMeetingOccurrence] {
         currentOccurrences + adHocMeetings.occurrences
     }
@@ -693,6 +694,7 @@ final class CalendarMeetingAutomationController: ObservableObject {
         eventProvider = nil
         browserResolver = nil
         latestActivitySnapshot = nil
+        nativeCallEnds = NativeCallEndFilter()
         adHocMeetings = AdHocMeetingSessionTracker()
         calendarAutoStopTrackingActive = false
         currentOccurrences = []
@@ -1271,6 +1273,7 @@ final class CalendarMeetingAutomationController: ObservableObject {
         audioCollector = nil
         browserResolver = nil
         latestActivitySnapshot = nil
+        nativeCallEnds = NativeCallEndFilter()
         if let collectorToStop {
             await collectorToStop.stopCollecting()
         }
@@ -1345,9 +1348,11 @@ final class CalendarMeetingAutomationController: ObservableObject {
         var signals: [CalendarMeetingJoinSignal] = []
         var detectedActivities: [DetectedMeetingActivity] = []
         var activeBrowserResolutionFailed = false
-        let activeProcesses = snapshot.processes.filter {
-            $0.isRunningInput || $0.isRunningOutput
-        }
+        let activeProcesses = nativeCallEnds.activeProcesses(
+            in: snapshot.processes,
+            now: snapshot.capturedAt,
+            provider: NativeMeetingAudioProcessRegistry.provider(for:)
+        )
         for process in activeProcesses {
             guard let provider = nativeProvider(for: process.bundleIdentifier) else { continue }
             appendNativeSignals(process: process, provider: provider, to: &signals)
```

**File**: `TypeWhisper/Services/CalendarMeetingAutomationPolicy.swift` (modified, +30/-4)
```diff
@@ -170,6 +170,13 @@ enum CalendarMeetingAutomationEffect: Equatable, Sendable {
 
 struct CalendarMeetingAutomationPolicy: Sendable {
     private static let autoStopSignalReturnDwell: TimeInterval = 3
+    /// Ad-hoc calls have no calendar event, so an audio gap after a mute waits this
+    /// long before the stop warning: a muted call whose audio pauses goes on.
+    private static let adHocAutoStopIdleGrace: TimeInterval = 90
+    /// Meeting audio that stops this soon after the call app last used the microphone
+    /// is a hang-up, not a mute (#1777). An ad-hoc recording then shows the stop warning
+    /// at once, as a calendar recording does.
+    static let autoStopHangUpInputWindow: TimeInterval = 5
 
     private struct DwellState: Equatable, Sendable {
         let identity: CalendarMeetingCanonicalLink
@@ -197,6 +204,11 @@ struct CalendarMeetingAutomationPolicy: Sendable {
         var missingSince: Date?
         var stopDeadline: Date?
         var signalReturnSince: Date?
+        var lastInputAt: Date?
+        /// The audio gap began right after the call app's last microphone use. Until the
+        /// warning is dismissed, speaker sound alone (a chat ping, the call-ended tone)
+        /// does not count as the call coming back; only the microphone does.
+        var hungUp = false
         var stickyVeto = false
         var stopRequested = false
         var hasObservedSignal = false
@@ -373,7 +385,7 @@ struct CalendarMeetingAutomationPolicy: Sendable {
                 occurrenceDigest: occurrenceDigest,
                 identity: identity,
                 autoStopArmed: autoStopArmed && configuration.autoStopEnabled,
-                idleGrace: occurrence(for: occurrenceDigest)?.isAdHoc == true ? 90 : 0,
+                idleGrace: occurrence(for: occurrenceDigest)?.isAdHoc == true ? Self.adHocAutoStopIdleGrace : 0,
                 missingSince: nil,
                 stopDeadline: nil,
                 signalReturnSince: nil,
@@ -895,11 +907,14 @@ struct CalendarMeetingAutomationPolicy: Sendable {
             return
         }
 
-        let signalPresent = signals.contains {
+        let matchingSignals = signals.filter {
             $0.occurrenceDigest == recording.occurrenceDigest
                 && $0.meetingIdentity == recording.identity
                 && $0.countsForAutoStop
         }
+        let inputRunning = matchingSignals.contains(where: \.isRunningInput)
+        if inputRunning { recording.lastInputAt = now }
+        let signalPresent = recording.hungUp ? inputRunning : !matchingSignals.isEmpty
         if signalPresent {
             recording.hasObservedSignal = true
             guard recording.stopDeadline != nil else {
@@ -924,6 +939,7 @@ struct CalendarMeetingAutomationPolicy: Sendable {
             recording.missingSince = nil
             recording.stopDeadline = nil
             recording.signalReturnSince = nil
+            recording.hungUp = false
             activeRecording = recording
             return
         }
@@ -936,10 +952,20 @@ struct CalendarMeetingAutomationPolicy: Sendable {
         }
 
         if recording.stopDeadline == nil {
-            if recording.missingSince == nil { recording.missingSince = now }
+            if recording.missingSince == nil {
+                recording.missingSince = now
+                // A call app stops the microphone and the meeting audio together when the
+                // call ends. Only a gap that follows an earlier mute waits through the grace.
+                if recording.idleGrace > 0,
+                   let lastInputAt = recording.lastInputAt,
+                   now.timeIntervalSince(lastInputAt) <= Self.autoStopHangUpInputWindow {
+                    recording.hungUp = true
+                }
+            }
             activeRecording = recording
+            let idleGrace = recording.hungUp ? 0 : recording.idleGrace
             guard let missingSince = recording.missingSince,
-                  now.timeIntervalSince(missingSince) >= recording.idleGrace else { return }
+                  now.timeIntervalSince(missingSince) >= idleGrace else { return }
             let deadline = now.addingTimeInterval(15)
             recording.stopDeadline = deadline
             activeRecording = recording
```

**File**: `TypeWhisperTests/CalendarMeetingAutomationPolicyTests.swift` (modified, +204/-1)
```diff
@@ -1447,7 +1447,8 @@ extension CalendarMeetingAutomationPolicyTests {
 
     func testAdHocAutoStopWaitsThroughShortGapsAndKeepsContinueVeto() {
         let now = Date(timeIntervalSince1970: 2_000_000_000)
-        let (occurrence, signal) = detectedSession(at: now)
+        // Muted: only the call app's speaker runs, so a gap is not a hang-up.
+        let (occurrence, signal) = detectedSession(at: now, input: false, output: true)
         let handle = CalendarMeetingRecordingHandle(id: UUID(), outputURL: URL(fileURLWithPath: "/tmp/ad-hoc.wav"))
         var policy = CalendarMeetingAutomationPolicy()
         _ = policy.reduce(.configure(adHocConfiguration(), occurrences: [occurrence], now: now))
@@ -1467,6 +1468,208 @@ extension CalendarMeetingAutomationPolicyTests {
         XCTAssertFalse(policy.reduce(.timeAdvanced(now.addingTimeInterval(300))).contains(.stopRecording(handle)))
     }
 
+    /// An ad-hoc Teams call recorded from `now`, with microphone and speaker running at 60 s.
+    private func recordedAdHocCall(at now: Date) -> (
+        policy: CalendarMeetingAutomationPolicy,
+        handle: CalendarMeetingRecordingHandle,
+        live: CalendarMeetingJoinSignal,
+        speakerOnly: CalendarMeetingJoinSignal
+    ) {
+        let (occurrence, live) = detectedSession(at: now, provider: .teams, input: true, output: true)
+        let speakerOnly = CalendarMeetingJoinSignal(
+            occurrenceDigest: occurrence.id, meetingIdentity: live.meetingIdentity,
+            quality: .nativeProvider, isRunningInput: false, isRunningOutput: true
+        )
+        let handle = CalendarMeetingRecordingHandle(id: UUID(), outputURL: URL(fileURLWithPath: "/tmp/ad-hoc-call.wav"))
+        var policy = CalendarMeetingAutomationPolicy()
+        _ = policy.reduce(.configure(adHocConfiguration(), occurrences: [occurrence], now: now))
+        _ = policy.reduce(.activity([live], now: now))
+        _ = policy.reduce(.recordingStarted(handle: handle, occurrenceDigest: occurrence.id,
+            identity: live.meetingIdentity, autoStopArmed: true, now: now))
+        _ = policy.reduce(.activity([live], now: now.addingTimeInterval(60)))
+        return (policy, handle, live, speakerOnly)
+    }
+
+    func testAdHocAutoStopWarnsAsSoonAsTheCallIsHungUp() {
+        let now = Date(timeIntervalSince1970: 2_000_000_000)
+        var call = recordedAdHocCall(at: now)
+        // Hanging up stops the microphone and, a moment later, the speaker.
+        XCTAssertTrue(call.policy.reduce(.activity([call.speakerOnly], now: now.addingTimeInterval(61))).isEmpty)
+        XCTAssertEqual(call.policy.reduce(.activity([], now: now.addingTimeInterval(62))), [
+            .showStopCountdown(call.handle, deadline: now.addingTimeInterval(77))
+        ])
+        XCTAssertTrue(call.policy.reduce(.timeAdvanced(now.addingTimeInterval(76.9))).isEmpty)
+        XCTAssertEqual(call.policy.reduce(.timeAdvanced(now.addingTimeInterval(77))), [.stopRecording(call.handle)])
+    }
+
+    func testAdHocHangUpNeedsTheAudioToStopWithinFiveSecondsOfTheMicrophone() {
+        let now = Date(timeIntervalSince1970: 2_000_000_000)
+        var hungUp = recordedAdHocCall(at: now)
+        _ = hungUp.policy.reduce(.activity([hungUp.speakerOnly], now: now.addingTimeInterval(60.5)))
+        XCTAssertEqual(hungUp.policy.reduce(.activity([], now: now.addingTimeInterval(64.9))), [
+            .showStopCountdown(hungUp.handle, deadline: now.addingTimeInterval(64.9).addingTimeInterval(15))
+        ])
+
+        // The speaker outlasts the microphone by more than five seconds: a mute, so the grace applies.
+        var muted = recordedAdHocCall(at: now)
+        _ = muted.policy.reduce(.activity([muted.speakerOnly], now: now.addingTimeInterval(60.5)))
+        XCTAssertTrue(muted.policy.reduce(.activity([], now: now.addingTimeInterval(65.1))).isEmpty)
+        XCTAssertTrue(muted.policy.reduce(.timeAdvanced(now.addingTimeInterval(155))).isEmpty)
+        XCTAssertEqual(muted.policy.reduce(.timeAdvanced(now.addingTimeInterval(156))), [
+            .showStopCountdown(muted.handle, deadline: now.addingTimeInterval(171))
+        ])
+    }
+
+    func testAdHocAutoStopKeepsGraceWhenTheMicrophoneWasReleasedLongBeforeTheAudioGap() {
+        let now = Date(timeIntervalSince1970: 2_000_000_000)
+        var call = recordedAdHocCall(at: now)
+        _ = call.policy.reduce(.activity([call.speakerOnly], now: now.addingTimeInterval(61)))
+        XCTAssertTrue(call.policy.reduce(.activity([], now: now.addingTimeInterval(90))).isEmpty)
+        XCTAssertTrue(call.policy.reduce(.timeAdvanced(now.addingTimeInterval(179))).isEmpty)
+        XCTAssertEqual(call.policy.reduce(.timeAdvanced(now.addingTimeInterval(180))), [
+            .showStopCountdown(call.handle, deadline: now.addingTimeInterval(195))
+        ])
+    }
+
+    func testAdHocStopWarningIgnoresSpeakerOnlySoundAfterAHangUp() {
+        let now = Date(timeIntervalSince1970: 2_000_000_000)
+       
```

**File**: `TypeWhisperTests/TypeWhisperIntegrationTests.swift` (modified, +2/-5)
```diff
@@ -27622,11 +27622,8 @@ extension TypeWhisperIntegrationTests {
             await controller.testingActivity(MeetingActivitySnapshot(capturedAt: now,
                 availability: .available, processes: []))
         }
-        if adHoc {
-            XCTAssertNil(countdown.presentation)
-            now = now.addingTimeInterval(90)
-            await controller.testingAdvanceTime()
-        }
+        // The call's microphone and audio stopped together, as on a hang-up, so an ad-hoc
+        // call shows the stop warning at once instead of after 90 seconds (#1777).
         if !showsIndicator {
             XCTAssertNil(countdown.presentation)
             XCTAssertEqual(notifications.autoStopAttempts, 0)
```

**File**: `docs/release-notes/unreleased.md` (modified, +1/-0)
```diff
@@ -1,6 +1,7 @@
 # Unreleased
 
 - Microphone access: When macOS asks for the microphone on its own as TypeWhisper starts, as macOS 27.3 does after a new install, allowing it now shows as granted. Setup, Home and Settings kept showing "Needs Access" or "Microphone access required" until TypeWhisper was restarted, and dictations stopped with "Microphone permission required." TypeWhisper now asks macOS itself when one of these views appears or a dictation finds no access. If you already answered, macOS replies at once without asking again; if not, its prompt appears there, as it did after clicking Grant Access. (#2057)
+- Recorder: With auto-stop on, a call without a calendar event now shows the stop warning as soon as you hang up, as a calendar meeting does. Before, the Recorder waited 90 seconds without meeting audio and then ran the 15-second warning, so it kept recording for almost two minutes after the call, and room sound from that time could end up in the transcript as invented text. The warning now shows at once when the call app stops the microphone and the call audio together. A chat ping or the call-ended tone does not cancel it; the microphone coming back for three seconds, as after a reconnect, does. If the microphone was already off, for example because you muted it, a pause in the call audio still waits 90 seconds. The call-ended tone that new Teams plays for about 11 seconds after you leave a call no longer counts as the call, in calendar meetings too.
 - Recorder: With Premium, the calendar button of a recording links it to a calendar event afterwards, also when you recorded it by hand, and changes or removes the event when automatic matching picked the wrong one. It lists the events of the recording's day, those during the recording first, so of two meetings back to back the one the recording mostly falls into is on top. The meeting's title then appears below the recording's name, and its Markdown and automations get the meeting's details as if it had been recorded for that event. With Live Sync, its Obsidian note follows. The audio file keeps its name.
 - Recorder: After speaker detection, the transcript beside the recording (`.txt`) and the Markdown of a calendar recording (`.transcript.md`) show who said what, one paragraph per turn with the speaker's name and start time, such as `[0:12] Anna: …`. When you name, merge or confirm speakers in History, or detect them again, TypeWhisper writes both files again. Names a voice profile only suggested stay out. Obsidian 1.5.0 (requires TypeWhisper 1.9.0): with Live Sync on, such a change also updates the note exported for the recording, which kept the old names before. Plugin SDK: the new `recorderTranscriptUpdated` event tells plugins about the change.
 - Recorder: With speaker detection on, typing, a cough, mouse clicks or other sounds your microphone picks up in a call no longer count as you talking. Only the level of the microphone decided, so such a sound took the other person's words at that moment and gave them to you. TypeWhisper now also checks the microphone with the sound classifier built into macOS and counts only the parts where you speak. With the call on loudspeakers, it first takes the other person's voice out of the microphone. A word said while coughing or laughing is then left to speaker detection. Recordings made before this version keep their earlier split, also after a new transcription.
```

**File**: `docs/specs/2026-08-02-premium-calendar-meeting-automation-design.md` (modified, +1/-1)
```diff
@@ -71,7 +71,7 @@ Meeting-tab queries use a separate operation queue with at most two concurrent `
 
 Ad-hoc native calls require five seconds of attributed microphone activity; browser calls require twenty seconds plus exactly one recognized meeting identity across open tabs. Both then use the cancellable five-second start countdown. Reminder mode publishes a detected-call notification and waits for the explicit Start action. Output-only activity and generic camera presence cannot start an ad-hoc recording. FaceTime's shared telephony services remain calendar-only.
 
-A matching selected calendar event takes precedence, including its declined/suppressed state; ad-hoc detection does not bypass it. Detected sessions have ephemeral IDs, use a provider-based filename, and never export fabricated calendar metadata. A ninety-second gap permits a new session; shorter gaps preserve cancellation and recorded-session state. Active recordings retain their session until stopped. Auto-stop waits through ninety seconds without matching activity before showing the existing fifteen-second warning.
+A matching selected calendar event takes precedence, including its declined/suppressed state; ad-hoc detection does not bypass it. Detected sessions have ephemeral IDs, use a provider-based filename, and never export fabricated calendar metadata. A ninety-second gap permits a new session; shorter gaps preserve cancellation and recorded-session state. Active recordings retain their session until stopped. Auto-stop waits through ninety seconds without matching activity before showing the existing fifteen-second warning, unless the gap is a hang-up (#1777): if the call app used the microphone within five seconds before the meeting audio ended, the warning shows at once, as it does for calendar recordings. Until that warning is dismissed, speaker-only sound from the call app (a chat ping, the call-ended tone) does not count as the call coming back; only the microphone returning for the three-second dwell dismisses it, as after a reconnect or an audio-device switch. A gap that follows a mute, where the call app had released the microphone earlier, keeps the ninety seconds. For native call apps, calendar recordings included, a process that ran the microphone and the speaker together and stops both within five seconds of its last microphone use ends the app's call when no other process of the app uses the microphone. Sound from any of the app's processes then stops counting until the app uses the microphone again or a minute has passed, so New Teams' call-ended tone, played from a helper process for about eleven seconds, does not delay the warning.
 
 CoreAudio attributes browser audio to the browser process, not to an individual tab. A unique meeting tab plus microphone activity is still a heuristic: an unrelated microphone-using tab can be misattributed. The feature remains opt-in, supports Reminder mode, and refuses ambiguous meeting identities. Browser automation denial/timeouts detach auto-stop without stopping the recording.
 
```

---

### Incident Patch 3: `b43a4a42` (2026-12-17)
**Commit Message**: (bug) Write a transcript made again in History into the recording's files and its Obsidian note (#2221)

* (bug) Write a transcript made again in History into the recording's files and its Obsidian note

A Recorder recording transcribed again in History only changed the History
record. The receipt, .txt, meeting Markdown/JSON and word timestamps beside
the recording kept the earlier text, so speakers detected afterwards were
refused as belonging to another text and never reached the files or plugins.

A promoted History version of a Recorder record now becomes the recording's
completion through the Recorder's own completion writer, goes out as
recorderTranscriptReady, and later speakers follow through the existing
refresh path.

* Refresh records without speakers in the test's History subscription, as the app does

Since #2218 the app also writes the files of a record without speakers,
once its speakers are not being detected, so an edit reaches them.
makeRecordingWithHistoryRecord now subscribes the same way.

* Remove older word timestamps in the same transaction as the new transcript

A failed removal after the writes left the previous transcript's word
times beside the new text

**File**: `TypeWhisper/App/ServiceContainer.swift` (modified, +5/-0)
```diff
@@ -537,6 +537,11 @@ final class ServiceContainer: ObservableObject {
         audioRecorderViewModel.addingRecorderSpeakers = { [speakerCoordinator] payload, waits in
             await speakerCoordinator.addingSpeakers(to: payload, waitsForDetection: waits)
         }
+        // A transcript made again in History becomes the recording's own, so that
+        // the speakers detected for it reach its files too.
+        historyService.onTranscriptionVersionPromoted = { [weak audioRecorderViewModel] record in
+            audioRecorderViewModel?.useHistoryTranscript(of: record)
+        }
         // Text edited in History, and speakers named, merged, confirmed or detected
         // again, reach the files beside the recording and plugins that keep a copy
         // of its transcript. Speakers being detected write the files once they are done.
```

**File**: `TypeWhisper/Services/HistoryService.swift` (modified, +4/-0)
```diff
@@ -217,6 +217,9 @@ final class HistoryService: ObservableObject {
     var onSpeakerNamesWillChange: ((TranscriptionRecord) throws -> Void)?
     /// A pending detector must finish before a version replaces the text it captured.
     var isSpeakerDetectionActive: ((UUID) -> Bool)?
+    /// Called with the record once a saved transcription version became its text, before
+    /// its change is sent, so a Recorder recording's files get that text first.
+    var onTranscriptionVersionPromoted: (@MainActor (TranscriptionRecord) -> Void)?
 
     /// Incremented by `clearAll()`. Records captured before a clear but added afterwards, such
     /// as dictations persisted after insertion, pass the generation they were captured in.
@@ -2170,6 +2173,7 @@ final class HistoryService: ObservableObject {
             throw error
         }
         refreshRecentRecords()
+        onTranscriptionVersionPromoted?(record)
         changes.send(.upserted([record.id]))
     }
 
```

**File**: `TypeWhisper/ViewModels/AudioRecorderViewModel.swift` (modified, +208/-35)
```diff
@@ -2245,21 +2245,26 @@ final class AudioRecorderViewModel: ObservableObject {
 
     /// The audio file of the recording with this ID, found through the ID files beside
     /// the recordings. The recording named `title` is read first. Returns nil when no
-    /// folder holds the recording any more. Reads files, so call it off the main actor.
+    /// folder holds the recording any more; with `allowsMissingAudio`, a recording whose
+    /// audio is gone but whose files are still there counts too. Reads files, so call it
+    /// off the main actor.
     nonisolated static func audioURL(
         ofRecordingID recordingID: UUID,
         title: String? = nil,
-        in directories: [URL]
+        in directories: [URL],
+        allowsMissingAudio: Bool = false
     ) -> URL? {
+        var withoutAudio: URL?
         for directory in directories {
             let audioURLs = identifiedAudioURLs(in: directory)
             let isTitled = { (url: URL) in title == url.deletingPathExtension().lastPathComponent }
             for audioURL in audioURLs.filter(isTitled) + audioURLs.filter({ !isTitled($0) })
             where self.recordingID(ofAudio: audioURL) == recordingID {
                 if let existingURL = existingAudioURL(audioURL) { return existingURL }
+                if withoutAudio == nil { withoutAudio = audioURL }
             }
         }
-        return nil
+        return allowsMissingAudio ? withoutAudio : nil
     }
 
     /// The IDs of the recordings whose audio file the folders hold. Reads files, so call
@@ -2664,7 +2669,6 @@ final class AudioRecorderViewModel: ObservableObject {
         guard try isRegularRecorderAutomationFile(audioURL) else {
             throw CocoaError(.fileReadNoSuchFile, userInfo: [NSFilePathErrorKey: audioURL.path])
         }
-        let receiptURL = transcriptReadyURL(for: audioURL)
         let identity = try recordingIdentity(for: audioURL, newID: recordingID)
         // The header holds the length; the samples are not read.
         let duration = (try? AVAudioFile(forReading: audioURL)).map {
@@ -2680,10 +2684,23 @@ final class AudioRecorderViewModel: ObservableObject {
             durationSeconds: duration.isFinite && duration > 0 ? duration : nil,
             calendarEvent: calendarEvent?.recorderCalendarEvent
         )
-        var writes = [RecordingFileWrite(url: txtURL, data: Data(text.utf8))]
+        try writeCompletion(payload, calendarEvent: calendarEvent, timestamps: timestamps, besideAudio: audioURL)
+        return payload
+    }
+
+    /// Writes the files of a completion beside the recording, all or none: `.txt`,
+    /// the meeting's document and Markdown, the word timestamps, the ID and the
+    /// receipt. Without `timestamps` an older file is removed.
+    private func writeCompletion(
+        _ payload: RecorderTranscriptReadyPayload,
+        calendarEvent: CalendarMeetingTranscriptMetadata?,
+        timestamps: Data?,
+        besideAudio audioURL: URL
+    ) throws {
+        var writes = [RecordingFileWrite(url: transcriptURL(for: audioURL), data: Data(payload.text.utf8))]
         if let calendarEvent {
             writes += try transcriptDocumentWrites(
-                text: text,
+                text: payload.text,
                 calendarEvent: calendarEvent,
                 for: audioURL
             )
@@ -2692,14 +2709,12 @@ final class AudioRecorderViewModel: ObservableObject {
         if let timestamps {
             writes.append(RecordingFileWrite(url: timestampsURL, data: timestamps))
         }
+        let identity = RecordingIdentity(recordingID: payload.recordingID)
         writes.append(RecordingFileWrite(url: recordingIdentityURL(for: audioURL), data: try JSONEncoder().encode(identity)))
-        writes.append(RecordingFileWrite(url: receiptURL, data: try JSONEncoder().encode(payload)))
-        try writeRecordingFilesTransactionally(writes)
-        if timestamps == nil {
-            try? FileManager.default.removeItem(at: timestampsURL)
-        }
+        writes.append(RecordingFileWrite(url: transcriptReadyURL(for: audioURL), data: try JSONEncoder().encode(payload)))
+        // Older word timestamps go with the same writes, so they never stay beside a new text.
+        try writeRecordingFilesTransactionally(writes, removing: timestamps == nil ? [timestampsURL] : [])
         clearTranscriptionFailure(for: audioURL)
-        return payload
     }
 
     private func transcriptReadyURL(for audioURL: URL) -> URL {
@@ -2949,37 +2964,119 @@ final class AudioRecorderViewModel: ObservableObject {
     /// Recordings whose completion waits for speaker detection, with how many wait;
     /// `announce` writes their speakers into the files before the completion goes out.
     private var recordingsAwaitingSpeakers: [UUID: Int] = [:]
-    /// Recordings whose files get their speakers again, with the file name of each and
-    /// whether the change is announced also when no file changed.
-    privat
```

**File**: `TypeWhisperTests/AudioRecorderViewModelTests.swift` (modified, +278/-0)
```diff
@@ -859,6 +859,284 @@ final class AudioRecorderViewModelTests: XCTestCase {
         XCTAssertEqual(updates.last?.calendarEvent?.title, "Weekly sync")
     }
 
+    /// A recorded recording without speakers, with its History record holding the
+    /// speakers of its text, wired as the app wires them.
+    private func makeRecordingWithHistoryRecord(
+        _ text: String = "Hello. Hi."
+    ) async throws -> (viewModel: AudioRecorderViewModel, history: HistoryService, record: TranscriptionRecord, completion: RecorderTranscriptReadyPayload) {
+        try preserveStandardDefaults()
+        setupPluginManager(groqBehavior: .success(text))
+        let modelManager = ModelManagerService()
+        modelManager.selectProvider("groq")
+        let viewModel = makeFinalTranscriptionViewModel(defaults: try makeDefaults(), modelManager: modelManager)
+        var completions: [RecorderTranscriptReadyPayload] = []
+        EventBus.shared.emissionObserverForTesting = { event in
+            if case .recorderTranscriptReady(let payload) = event { completions.append(payload) }
+        }
+        let sessionID = try await viewModel.apiStartRecording(micEnabled: true, systemAudioEnabled: false)
+        _ = try viewModel.apiStopRecording()
+        _ = try await waitForRecorderSession(viewModel, id: sessionID, status: .completed)
+        try await waitUntil("the completion is emitted") { completions.count == 1 }
+        let completion = try XCTUnwrap(completions.first)
+
+        let history = HistoryService(appSupportDirectory: makeTemporaryDirectory(), eventEmitter: { _ in })
+        let recordID = UUID()
+        XCTAssertTrue(history.addSpeakerRecord(
+            id: recordID,
+            text: text,
+            title: URL(fileURLWithPath: completion.audioFilePath).deletingPathExtension().lastPathComponent,
+            source: .recorder,
+            durationSeconds: 2,
+            language: "en",
+            engineUsed: "groq",
+            timedText: [],
+            granularity: .segment,
+            recorderRecordingID: completion.recordingID,
+            transcript: SpeakerTranscript(source: .localDiarizer, segments: [
+                SpeakerTranscriptSegment(text: "Hello.", start: 0, end: 1, speakerID: "S1"),
+                SpeakerTranscriptSegment(text: "Hi.", start: 1, end: 2, speakerID: "S2"),
+            ])
+        ))
+        // As ServiceContainer wires them, with the real check that speakers belong to the text.
+        viewModel.addingRecorderSpeakers = { [history] payload, _ in
+            RecorderSpeakerSnapshot.adding(try? history.record(forRecorderRecordingID: payload.recordingID), to: payload)
+        }
+        history.onTranscriptionVersionPromoted = { [weak viewModel] in viewModel?.useHistoryTranscript(of: $0) }
+        let subscription = history.changes.sink { [history, weak viewModel] change in
+            guard case .upserted(let ids) = change else { return }
+            for id in ids {
+                guard let record = history.record(withID: id), record.source == .recorder,
+                      let recordingID = record.recorderRecordingID,
+                      record.speakerTranscriptState != .pending,
+                      record.speakerTranscriptState == .ready || record.audioFileName != nil
+                        || record.recorderAudioAvailable else { continue }
+                viewModel?.refreshSpeakerTranscriptFiles(ofRecordingID: recordingID, title: record.appName)
+            }
+        }
+        addTeardownBlock { subscription.cancel() }
+        EventBus.shared.emissionObserverForTesting = nil
+        return (viewModel, history, try XCTUnwrap(history.record(withID: recordID)), completion)
+    }
+
+    private func promote(_ rawText: String, words: [TranscriptionWord] = [], in record: TranscriptionRecord, of history: HistoryService) throws {
+        var version = HistoryTranscriptionVersion(
+            rawText: rawText, finalText: rawText, engineID: "other-engine", modelID: "other-model", modelName: "Other Model"
+        )
+        if !words.isEmpty { version.speakerWordsData = try JSONEncoder().encode(words) }
+        try history.appendTranscriptionVersion(version, to: record, expected: .capture(record))
+        try history.promoteTranscriptionVersion(version.id, in: record)
+    }
+
+    /// A calendar recording transcribed again in History gets the new text in its
+    /// receipt, transcript files and word timestamps, and plugins get it as a new
+    /// completion. The speakers detected for it afterwards reach the files and plugins,
+    /// also after the meeting changes.
+    func testTranscriptMadeAgainInHistoryBecomesTheRecordingsOwnWithItsSpeakers() async throws {
+        let (viewModel, history, record, completion) = try await makeRecordingWithHistoryRecord()
+        let audioURL = URL(fileURLWithPath: completion.audioFilePath)
+        let documentURL = audioURL.deletingPathExtension().appendingPathExtension("transcript.j
```

**File**: `docs/release-notes/unreleased.md` (modified, +1/-0)
```diff
@@ -4,6 +4,7 @@
 - Plugins: When a plugin update needs a restart, the plugin's page now shows **Restart Now** next to "Restart TypeWhisper to finish updating.", so you no longer quit and reopen TypeWhisper yourself. One restart finishes every plugin update that is waiting, and Settings opens again on Discover plugins. If TypeWhisper is still recording, transcribing or downloading a plugin, Restart Now asks first. **Update All and Restart** asks the same way when such work started while its downloads ran. When some of its updates fail, its message now offers **Restart Now** to finish the others.
 - Recorder: In the meeting picker of a recording, choosing an event or **Remove Meeting** now closes the picker. It used to stay open with the checkmark on the old meeting, so it looked as if nothing had happened, although the change was saved. **Remove Meeting** is now red and highlighted on hover like the events above it, instead of grey as if it were turned off.
 - Recorder: A transcript you edit in History now also changes the transcript beside the recording (`.txt`), the Markdown of a calendar recording (`.transcript.md`) and, with Live Sync, its Obsidian note. Before, only History had the edit. Text you edit before the speakers are detected now also appears in the transcript by speaker, which showed the transcribed text before. Plugins get the edited text with `recorderTranscriptUpdated`. (#2211)
+- Recorder: A Recorder recording transcribed again in History now gets that transcript in its own files and in plugins such as Obsidian. Before, only History had the new text: the transcript files beside the recording kept the earlier one, and speakers detected afterwards for the new text never reached those files or the Obsidian note, also not after changing the recording's meeting. The new text now replaces the transcript beside the recording, keeps its meeting, and goes to plugins as a new transcript, the same way as transcribing the recording again in the Recorder; speakers detected for it follow.
 - Recorder: A stop while the Recorder is still starting a recording, for example when you click Stop right after Start, no longer risks a crash. The stop and the start changed the same recording details at the same time. The stop now waits until the capture has started and then ends it.
 - Microphone access: When macOS asks for the microphone on its own as TypeWhisper starts, as macOS 27.3 does after a new install, allowing it now shows as granted. Setup, Home and Settings kept showing "Needs Access" or "Microphone access required" until TypeWhisper was restarted, and dictations stopped with "Microphone permission required." TypeWhisper now asks macOS itself when one of these views appears or a dictation finds no access. If you already answered, macOS replies at once without asking again; if not, its prompt appears there, as it did after clicking Grant Access. (#2057)
 - Recorder: With auto-stop on, a call without a calendar event now shows the stop warning as soon as you hang up, as a calendar meeting does. Before, the Recorder waited 90 seconds without meeting audio and then ran the 15-second warning, so it kept recording for almost two minutes after the call, and room sound from that time could end up in the transcript as invented text. The warning now shows at once when the call app stops the microphone and the call audio together. A chat ping or the call-ended tone does not cancel it; the microphone coming back for three seconds, as after a reconnect, does. If the microphone was already off, for example because you muted it, a pause in the call audio still waits 90 seconds. The call-ended tone that new Teams plays for about 11 seconds after you leave a call no longer counts as the call, in calendar meetings too.
```

#### Recent Merged Pull Requests:
- **PR #2231** (closed): Feature/balanced rim plugin (@llenn-collab)
- **PR #2227** (2026-12-18): (feature) Show live subtitles in your language for what other apps play (@SeoFood)
- **PR #2226** (2026-12-16): (chore) Bump the bundler-minor-patch group with 24 updates (@dependabot[bot])
- **PR #2225** (2026-12-16): (chore) Bump the actions-minor-patch group with 3 updates (@dependabot[bot])
- **PR #2224** (2026-12-16): (bug) Require TypeWhisper 1.8.2 for Apple Speech 1.0.18 (@SeoFood)
- **PR #2223** (2026-12-17): (bug) Date Recorder recordings by when they started, not when their file was written (@SeoFood)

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

## X. (bug) Let a Recorder stop wait for a start that is still running

**RULE**:
When implementing operations in `TypeWhisper/Services/AudioRecorderService.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TypeWhisper/typewhisper-mac. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `31cbbcf0`: (bug) Let a Recorder stop wait for a start that is still running. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `TypeWhisper/Services/AudioRecorderService.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    /// Lets a start and a stop change the fields below one at a time.
    private let lifecycleLock = RecorderLifecycleLock()
    /// How many starts or stops wait for the one that is running. Tests use it to
    /// see a stop queue up behind a start.
    var lifecycleWaiterCount: Int { lifecycleLock.waiterCount }
        // A stop that arrives while the capture starts waits for the start, so
        // both never write the recording's fields from two threads at once.
        await lifecycleLock.lock()
        defer { lifecycleLock.unlock() }

        // Waits for a start that is still running. Released once the recording's
        // fields are reset, so the speech classification below does not hold up
        // the next recording.
        await lifecycleLock.lock()

        lifecycleLock.unlock()
// MARK: - Recorder Lifecycle Lock

/// A first-in, first-out lock for async code. Unlike a plain lock it can be
/// held across an `await`, such as a capture that is still starting.
private final class RecorderLifecycleLock: Sendable {
    private struct State {
        var isLocked = false
        var waiters: [CheckedContinuation<Void, Never>] = []
    }

    private let state = OS
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `31cbbcf0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
