# Domain G — Architecture Intelligence: Architecture Intelligence: typewhisper-typewhisper-mac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "typewhisper-typewhisper-mac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T21:37:47.065Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-typewhisper-typewhisper-mac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typewhisper-typewhisper-mac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T21:37:47.065Z`  
> **Learning ID**: `LEARN-EVO-typewhisper-typewhisper-mac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 79%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from typewhisper-typewhisper-mac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/typewhisper-typewhisper-mac-learnings.md`  
> **Source**: github ([https://github.com/TypeWhisper/typewhisper-mac](https://github.com/TypeWhisper/typewhisper-mac))  
> **Source Version**: `add5dfa6`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T21:37:26.939Z  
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
> **Harvest Timestamp**: 2026-12-29T21:37:26.933Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `TypeWhisper/typewhisper-mac`
- **Description**: Local speech-to-text for macOS  on-device AI, fully private, optional cloud
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2011 stars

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
            ru: "Локальное распознавание речи на этом Mac."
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
    /// Passes since the last complete one that started to write operations, each as the
    /// timestamp its file names begin with. The values above only describe complete passes;
    /// what these passes published is read from their files.
    var unfinishedPasses: [String]

    init(
        deviceId: String = UUID().uuidString,
        knownLocalItemIDs: Set<String> = [],
        exportedItemVersions: [String: String] = [:],
        appliedOperationIDs: Set<String> = [],
        lastSyncAt: Date? = nil,
        historyGeneration: String = "history-v1",
        unfinishedPasses: [String] = []
    ) {
        self.deviceId = deviceId
        self.knownLocalItemIDs = knownLocalItemIDs
        self.exportedItemVersions = exportedItemVersions
        self.appliedOperationIDs = appliedOperationIDs
        self.lastSyncAt = lastSyncAt
        self.historyGeneration = historyGeneration
        self.unfinishedPasses = unfinishedPasses
    }

    private enum CodingKeys: String, CodingKey {
        case deviceId
        case knownLocalItemIDs
        case exportedItemVersions
        case appliedOperationIDs
        case lastSyncAt
        /// The same with its fraction of a second. Earlier versions expect whole seconds in
        /// `lastSyncAt` and would start over with a state they cannot read.
        case lastSyncTime
        case historyGeneration
        case unfinishedPasses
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
        let lastSyncTime = try container.decodeIfPresent(TimeInterval.self, forKey: .lastSyncTime)
        lastSyncAt = try lastSyncTime.map(Date.init(timeIntervalSinceReferenceDate:))
            ?? container.decodeIfPresent(Date.self, forKey: .lastSyncAt)
        historyGeneration = try container.decodeIfPresent(
            String.self,
            forKey: .historyGeneration
        ) ?? "history-v1"
        unfinishedPasses = try container.decodeIfPresent(
            [String].self,
            forKey: .unfinishedPasses
        ) ?? []
    }

    func encode(to encoder: Encoder) throws {
        var container = encoder.container(keyedBy: CodingKeys.self)
        try container.encode(deviceId, forKey: .deviceId)
        try container.encode(knownLocalItemIDs, forKey: .knownLocalItemIDs)
        try container.encode(exportedItemVersions, forKey: .exportedItemVersions)
        try container.encode(appliedOperationIDs, forKey: .appliedOperationIDs)
        try container.encodeIfPresent(lastSyncAt, forKey: .lastSyncAt)
        try container.encodeIfPresent(lastSyncAt?.timeIntervalSinceReferenceDate, forKey: .lastSyncTime)
        try container.encode(historyGeneration, forKey: .historyGeneration)
        try container.encode(unfinishedPasses, forKey: .unfinishedPasses)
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
        audio: UserDataSyncHistoryAu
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
- **Issue #2293** (2026-12-23): **Action-feedback banners ("No speech recognized" 12s / "No text field detected" 30s) cannot be dismissed with Escape or disabled**
  *Symptoms*: ### Platform  macOS  ### Description  When a dictation ends without inserting text, TypeWhisper shows long-lived action-feedback banners with an `×` button:  - **No speech recognized** (`12s`): *"The recording was saved to Dictation Recovery."* `[Open Recovery]` `[×]` - **No text field detected** (`30s`): `[Insert]` `[×]`  In a keyboard-driven workflow, both banners are painful to hit repeatedly: - **Escape does not dismiss them.** I have to move my hand to the mouse and click `×` (or wait 12s / 30s). - **My paste-override shortcut cannot dismiss/refocus around them** while they are up. - **There is no setting or `defaults` switch** to suppress these banners or shorten their duration.  I checked `main` (`ab0d5136`) and this matches the current code: - [`DictationViewModel.swift#L3587-L3603`](https://github.com/TypeWhisper/typewhisper-mac/blob/ab0d5136/TypeWhisper/ViewModels/DictationViewModel.swift#L3587-L3603) calls `showRecoveryAwareFeedback(...)` with `duration: 2.0`, and when `newlyPreservedURL != nil`, [`showRecoveryAwareFeedback`](https://github.com/TypeWhisper/typewhisper-mac/blob/ab0d5136/TypeWhisper/ViewModels/DictationViewModel.swift#L6244-L6266) overrides `duration` to `12.0`s with `.openDictationRecovery`. - [`DictationViewModel.swift#L5101-L5108`](https://github.com/TypeWhisper/typewhisper-mac/blob/ab0d5136/TypeWhisper/ViewModels/DictationViewModel.swift#L5101-L5108) shows `"No text field detected"` via the same `showNotchFeedback(...)` path with `undeliveredTran

- **Issue #2181** (2026-12-14): **verifyPaste runs synchronous AX IPC on @MainActor, stalling HotkeyService (101-309ms) in Chrome/Discord**
  *Symptoms*: ### Platform  macOS  ### Description  Note: Apologies if this is very AI sloppy 😅. I am still seeing post-dictation latency, and this was the best I could do in having my agent take measurements and diagnose with minimal repro steps. If there is a prompt/test I can run to provide better signal to noise, please let me know :)  `TextInsertionService` is `@MainActor`. During [`waitForPasteVerification`](https://github.com/TypeWhisper/typewhisper-mac/blob/4b5930a1/TypeWhisper/Services/TextInsertionService.swift#L1948-L1993), [`canRestoreClipboard`](https://github.com/TypeWhisper/typewhisper-mac/blob/4b5930a1/TypeWhisper/Services/TextInsertionService.swift#L1702-L1719) -> [`captureFocusedTextState`](https://github.com/TypeWhisper/typewhisper-mac/blob/4b5930a1/TypeWhisper/Services/TextInsertionService.swift#L2522-L2557) calls `AXUIElementCopyAttributeValue` synchronously on the main thread with `messagingTimeout: nil` ([`applyMessagingTimeout`](https://github.com/TypeWhisper/typewhisper-mac/blob/4b5930a1/TypeWhisper/Services/TextInsertionService.swift#L2832-L2839) skips `nil`).  1. In Chrome and Discord, those cross-process AX calls block `@MainActor` and trip `HotkeyService`'s 100 ms event-tap watchdog right before `insertText delaying clipboard restore after unverified paste` (38 stalls over 48h):    - `com.google.Chrome`: 20x (104-308 ms, p50 224 ms)    - `com.hnc.Discord`: 17x (101-309 ms, p50 174 ms)    - `com.colliderli.iina`: 1x (427 ms) 2. [`DictationViewModel.swift#L3764`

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

### Incident Patch 1: `4ba37339` (2026-12-26)
**Commit Message**: (bug) Stop cloud folder sync from losing deletions and edits (#2312)

* Continue after an interrupted sync without losing deletions

The Mac saved its sync state only after a complete pass. After an interrupted
one it wrote the same changes again, and it had forgotten that it had sent an
entry. Deleting that dictionary entry or snippet then deleted nothing, and the
entry came back from the Mac's own file.

A pass now saves its start time before it writes. The next pass reads from the
files of that time what was already sent. The state also counts dictionary and
snippet changes that were applied before the store failed.

The device ID is saved before the first file is written. Until now every
interrupted first sync left another device in the folder.

A change this pass has just written no longer counts as new. Files round dates
to milliseconds, so it could look newer than the entry itself and restore an
entry that was deleted while the pass was running.

* Keep winning deletions in the sync folder for good

A deletion was removed after 90 days once no other file about its entry was
left. A device that had been away for longer could then bring the entry back.
Only deletions that a ne

**File**: `TypeWhisper/Models/SpeakerTranscript.swift` (modified, +20/-5)
```diff
@@ -515,6 +515,18 @@ struct SpeakerNameTable: Codable, Equatable, Sendable {
         return table
     }
 
+    /// Replaces the dates of names and removals that are too far ahead to count. Without another
+    /// date, a name takes the one of the whole table and a removal is dropped.
+    mutating func replaceInvalidDates(with date: Date?) {
+        for index in entries.indices where UserDataSyncDate.valid(entries[index].updatedAt) == nil {
+            entries[index].updatedAt = date
+        }
+        cleared = cleared.compactMap { removal in
+            guard UserDataSyncDate.isTooFarAhead(removal.updatedAt) else { return removal }
+            return date.map { ClearedName(speakerID: removal.speakerID, updatedAt: $0) }
+        }
+    }
+
     /// Takes this device's suggestions from `local` for speakers this table
     /// has no name for, and the suggestions rejected there.
     mutating func keepSuggestions(of local: SpeakerNameTable?) {
@@ -563,9 +575,10 @@ struct SpeakerNameTable: Codable, Equatable, Sendable {
     }
 
     /// Merges names from another device for the same transcript revision, one
-    /// speaker at a time: the newer name or removal wins. `localDate` stands
-    /// in for local names stored without a date. Returns true when this table
-    /// now holds something the other device lacks, so it has to publish it.
+    /// speaker at a time: the newer name or removal wins, and with the same date
+    /// in the sync files the one from the other device. `localDate` stands in
+    /// for local names stored without a date. Returns true when this table now
+    /// holds something the other device lacks, so it has to publish it.
     mutating func merge(
         names remoteNames: [Entry],
         cleared remoteCleared: [ClearedName],
@@ -579,7 +592,8 @@ struct SpeakerNameTable: Codable, Equatable, Sendable {
         }
         for name in remoteNames {
             let date = name.updatedAt ?? remoteDate
-            if let local = localStamp(of: name.speakerID), local > date { continue }
+            if let local = localStamp(of: name.speakerID),
+               UserDataSyncDate.order(local, date) == .orderedDescending { continue }
             // Profile links stay on their device: the same name keeps this
             // device's link, another name has none here.
             let current = confirmedEntries.first { $0.speakerID == name.speakerID }
@@ -590,7 +604,8 @@ struct SpeakerNameTable: Codable, Equatable, Sendable {
             }
         }
         for removal in remoteCleared {
-            if let local = localStamp(of: removal.speakerID), local > removal.updatedAt { continue }
+            if let local = localStamp(of: removal.speakerID),
+               UserDataSyncDate.order(local, removal.updatedAt) == .orderedDescending { continue }
             entries.removeAll { $0.speakerID == removal.speakerID && $0.isSuggestion != true }
             cleared.removeAll { $0.speakerID == removal.speakerID }
             cleared.append(removal)
```

**File**: `TypeWhisper/Models/TranscriptionRecord.swift` (modified, +13/-0)
```diff
@@ -239,6 +239,19 @@ final class TranscriptionRecord {
         set { llmUsageData = newValue?.encodedData() }
     }
 
+    /// The engine of a synchronized record until its text is there.
+    static let awaitedTextEngine = "remote"
+
+    var textState: UserDataSyncHistoryTextState {
+        UserDataSyncHistoryTextState(
+            rawText: rawText, finalText: finalText, renderedDocument: renderedDocument,
+            processingState: processingStateRaw, engine: engineUsed
+        )
+    }
+
+    /// Left by earlier versions, which took over every part another device sent.
+    var awaitsSynchronizedText: Bool { textState == .awaited }
+
     var wasPostProcessed: Bool {
         rawText.trimmingCharacters(in: .whitespacesAndNewlines) != finalText.trimmingCharacters(in: .whitespacesAndNewlines)
     }
```

**File**: `TypeWhisper/Services/DictionaryService.swift` (modified, +8/-7)
```diff
@@ -333,7 +333,7 @@ final class DictionaryService: ObservableObject {
         entry.caseSensitive = caseSensitive
         entry.isRegex = entry.type == .correction && (isRegex ?? entry.isRegex)
         entry.ctcMinSimilarity = Self.normalizedCtcMinSimilarity(entry.type == .term ? ctcMinSimilarity : nil)
-        entry.updatedAt = Date()
+        entry.updatedAt = UserDataSyncDate.ofEntryChange(after: entry.effectiveUpdatedAt)
         // A name from Contacts that the user changed is theirs: removing imported
         // names or a later contacts update leaves it alone.
         if entry.source == .contacts,
@@ -383,7 +383,7 @@ final class DictionaryService: ObservableObject {
         guard let context = modelContext else { return }
 
         entry.isEnabled.toggle()
-        entry.updatedAt = Date()
+        entry.updatedAt = UserDataSyncDate.ofEntryChange(after: entry.effectiveUpdatedAt)
 
         do {
             try context.save()
@@ -400,7 +400,7 @@ final class DictionaryService: ObservableObject {
         let previousEnabled = entry.isEnabled
         let previousUpdatedAt = entry.updatedAt
         entry.isEnabled = enabled
-        entry.updatedAt = Date()
+        entry.updatedAt = UserDataSyncDate.ofEntryChange(after: entry.effectiveUpdatedAt)
 
         do {
             try context.save()
@@ -620,7 +620,7 @@ final class DictionaryService: ObservableObject {
                 entry.source = .manual
             }
             entry.ctcMinSimilarity = normalized
-            entry.updatedAt = now
+            entry.updatedAt = UserDataSyncDate.ofEntryChange(after: entry.effectiveUpdatedAt, now: now)
         }
 
         do {
@@ -683,7 +683,7 @@ final class DictionaryService: ObservableObject {
             if let desiredTerm = normalizedByKey[key] {
                 entry.original = desiredTerm
                 entry.isEnabled = true
-                entry.updatedAt = Date()
+                entry.updatedAt = UserDataSyncDate.ofEntryChange(after: entry.effectiveUpdatedAt)
             } else if replaceExisting {
                 context.delete(entry)
             }
@@ -733,7 +733,7 @@ final class DictionaryService: ObservableObject {
                 entry.original = desiredTerm.text
                 entry.isEnabled = true
                 entry.ctcMinSimilarity = desiredTerm.ctcMinSimilarity
-                entry.updatedAt = Date()
+                entry.updatedAt = UserDataSyncDate.ofEntryChange(after: entry.effectiveUpdatedAt)
             } else if replaceExisting {
                 context.delete(entry)
             }
@@ -1945,7 +1945,7 @@ final class DictionaryService: ObservableObject {
             entry.isRegex = isRegex
             entry.isEnabled = true
             entry.source = .manual
-            entry.updatedAt = Date()
+            entry.updatedAt = UserDataSyncDate.ofEntryChange(after: entry.effectiveUpdatedAt)
         } else {
             let now = Date()
             let entry = DictionaryEntry(
@@ -2072,6 +2072,7 @@ final class DictionaryService: ObservableObject {
                  .upsertHistoryAudio,
                  .upsertHistoryTranscript,
                  .upsertHistorySpeakers,
+                 .raiseHistoryDates,
                  .deleteHistory:
                 continue
             }
```

**File**: `TypeWhisper/Services/HistoryService.swift` (modified, +163/-63)
```diff
@@ -591,12 +591,15 @@ final class HistoryService: ObservableObject {
     ) -> Bool {
         guard transcript.isValid, let record = record(withID: id) else { return false }
         let now = Date()
+        let namesDate = nameChangeDate(for: record, now: now)
         // A new run replaces the names too, even when it carries none over.
-        if record.speakerNamesData != nil || names != nil { record.speakerNamesUpdatedAt = now }
+        if record.speakerNamesData != nil || names != nil { record.speakerNamesUpdatedAt = namesDate }
         record.speakerTranscript = transcript
-        record.speakerNames = names.flatMap { $0.applies(to: transcript) ? $0.stamped(against: nil, at: now) : nil }
+        record.speakerNames = names.flatMap {
+            $0.applies(to: transcript) ? $0.stamped(against: nil, at: namesDate) : nil
+        }
         record.speakerTranscriptState = .ready
-        record.speakerTranscriptUpdatedAt = now
+        record.speakerTranscriptUpdatedAt = changeDate(after: record.speakerTranscriptUpdatedAt, in: record, now: now)
         save()
         refreshRecentRecords()
         changes.send(.upserted([id]))
@@ -624,14 +627,17 @@ final class HistoryService: ObservableObject {
         guard !updatesText || !text.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty else { return false }
         let movedNames = names?.renamingSpeakers(newSpeakerIDs)
         let now = Date()
-        if record.speakerTranscript != renumbered { record.speakerTranscriptUpdatedAt = now }
+        let namesDate = nameChangeDate(for: record, now: now)
+        if record.speakerTranscript != renumbered {
+            record.speakerTranscriptUpdatedAt = changeDate(after: record.speakerTranscriptUpdatedAt, in: record, now: now)
+        }
         // Names moved to renumbered speakers are new names there; the old
         // speakers' names are recorded as removed so other devices drop them.
         let newNames = movedNames
-            .map { $0.stamped(against: record.speakerNames, at: now) }
+            .map { $0.stamped(against: record.speakerNames, at: namesDate) }
             .flatMap { $0.isEmpty ? nil : $0 }
         if !(newNames?.hasSameNames(as: record.speakerNames) ?? (record.speakerNames == nil)) {
-            record.speakerNamesUpdatedAt = now
+            record.speakerNamesUpdatedAt = namesDate
         }
         record.speakerTranscript = renumbered
         record.speakerNames = newNames
@@ -640,7 +646,7 @@ final class HistoryService: ObservableObject {
             record.renderedDocument = nil
             record.synchronizedStructuredDocument = nil
             record.wordsCount = WordCount.count(in: text)
-            record.contentUpdatedAt = Date()
+            record.contentUpdatedAt = changeDate(after: record.contentUpdatedAt, in: record, now: now)
         }
         save()
         refreshRecentRecords()
@@ -708,7 +714,7 @@ final class HistoryService: ObservableObject {
         existing.language = transcript.language ?? existing.language
         if !transcript.engineUsed.isEmpty { existing.engineUsed = transcript.engineUsed }
         existing.modelUsed = transcript.modelUsed ?? existing.modelUsed
-        existing.contentUpdatedAt = Date()
+        existing.contentUpdatedAt = changeDate(after: existing.contentUpdatedAt, in: existing)
         save()
         refreshRecentRecords()
         changes.send(.upserted([existing.id]))
@@ -816,13 +822,14 @@ final class HistoryService: ObservableObject {
         for record in recordsWithSpeakerNames() {
             guard let original = record.speakerNames else { continue }
             var names = original
+            let date = nameChangeDate(for: record, now: now)
             for entry in names.entries where entry.profileID == profileID && entry.displayName != name {
                 names.setName(name, for: entry.speakerID, profileID: profileID, isSuggestion: entry.isSuggestion == true)
                 changedIDs.insert(record.id)
                 // A renamed suggestion is still only a suggestion and is not synced.
-                if entry.isSuggestion != true { record.speakerNamesUpdatedAt = now }
+                if entry.isSuggestion != true { record.speakerNamesUpdatedAt = date }
             }
-            record.speakerNames = names.stamped(against: original, at: now)
+            record.speakerNames = names.stamped(against: original, at: date)
         }
         guard !changedIDs.isEmpty else { return }
         save()
@@ -858,13 +865,13 @@ final class HistoryService: ObservableObject {
         var names = record.speakerNames ?? SpeakerNameTable(transcriptRevision: transcript.revision)
         let confirmedBefore = names.confirmedEntries
         names.setName(name, for: speakerID, profileID: profileID, isSuggestion: isSuggestion)
-        let now = Date()
-        let stamped = names.stamped(against: record.speakerNames, at: now)
+        let date = nameChangeDate(for: record)
+        let stamped 
```

**File**: `TypeWhisper/Services/SnippetService.swift` (modified, +3/-2)
```diff
@@ -126,7 +126,7 @@ final class SnippetService: ObservableObject {
         snippet.trigger = trigger
         snippet.replacement = replacement
         snippet.caseSensitive = caseSensitive
-        snippet.updatedAt = Date()
+        snippet.updatedAt = UserDataSyncDate.ofEntryChange(after: snippet.effectiveUpdatedAt)
 
         do {
             try context.save()
@@ -153,7 +153,7 @@ final class SnippetService: ObservableObject {
         guard let context = modelContext else { return }
 
         snippet.isEnabled.toggle()
-        snippet.updatedAt = Date()
+        snippet.updatedAt = UserDataSyncDate.ofEntryChange(after: snippet.effectiveUpdatedAt)
 
         do {
             try context.save()
@@ -300,6 +300,7 @@ final class SnippetService: ObservableObject {
                  .upsertHistoryAudio,
                  .upsertHistoryTranscript,
                  .upsertHistorySpeakers,
+                 .raiseHistoryDates,
                  .deleteHistory:
                 continue
             }
```

**File**: `TypeWhisper/Services/Sync/CloudFolderSyncEngine.swift` (modified, +917/-181)
```diff
@@ -41,21 +41,27 @@ struct CloudFolderSyncState: Codable, Equatable, Sendable {
     var appliedOperationIDs: Set<String>
     var lastSyncAt: Date?
     var historyGeneration: String
+    /// Passes since the last complete one that started to write operations, each as the
+    /// timestamp its file names begin with. The values above only describe complete passes;
+    /// what these passes published is read from their files.
+    var unfinishedPasses: [String]
 
     init(
         deviceId: String = UUID().uuidString,
         knownLocalItemIDs: Set<String> = [],
         exportedItemVersions: [String: String] = [:],
         appliedOperationIDs: Set<String> = [],
         lastSyncAt: Date? = nil,
-        historyGeneration: String = "history-v1"
+        historyGeneration: String = "history-v1",
+        unfinishedPasses: [String] = []
     ) {
         self.deviceId = deviceId
         self.knownLocalItemIDs = knownLocalItemIDs
         self.exportedItemVersions = exportedItemVersions
         self.appliedOperationIDs = appliedOperationIDs
         self.lastSyncAt = lastSyncAt
         self.historyGeneration = historyGeneration
+        self.unfinishedPasses = unfinishedPasses
     }
 
     private enum CodingKeys: String, CodingKey {
@@ -64,7 +70,11 @@ struct CloudFolderSyncState: Codable, Equatable, Sendable {
         case exportedItemVersions
         case appliedOperationIDs
         case lastSyncAt
+        /// The same with its fraction of a second. Earlier versions expect whole seconds in
+        /// `lastSyncAt` and would start over with a state they cannot read.
+        case lastSyncTime
         case historyGeneration
+        case unfinishedPasses
     }
 
     init(from decoder: Decoder) throws {
@@ -83,11 +93,29 @@ struct CloudFolderSyncState: Codable, Equatable, Sendable {
             Set<String>.self,
             forKey: .appliedOperationIDs
         ) ?? []
-        lastSyncAt = try container.decodeIfPresent(Date.self, forKey: .lastSyncAt)
+        let lastSyncTime = try container.decodeIfPresent(TimeInterval.self, forKey: .lastSyncTime)
+        lastSyncAt = try lastSyncTime.map(Date.init(timeIntervalSinceReferenceDate:))
+            ?? container.decodeIfPresent(Date.self, forKey: .lastSyncAt)
         historyGeneration = try container.decodeIfPresent(
             String.self,
             forKey: .historyGeneration
         ) ?? "history-v1"
+        unfinishedPasses = try container.decodeIfPresent(
+            [String].self,
+            forKey: .unfinishedPasses
+        ) ?? []
+    }
+
+    func encode(to encoder: Encoder) throws {
+        var container = encoder.container(keyedBy: CodingKeys.self)
+        try container.encode(deviceId, forKey: .deviceId)
+        try container.encode(knownLocalItemIDs, forKey: .knownLocalItemIDs)
+        try container.encode(exportedItemVersions, forKey: .exportedItemVersions)
+        try container.encode(appliedOperationIDs, forKey: .appliedOperationIDs)
+        try container.encodeIfPresent(lastSyncAt, forKey: .lastSyncAt)
+        try container.encodeIfPresent(lastSyncAt?.timeIntervalSinceReferenceDate, forKey: .lastSyncTime)
+        try container.encode(historyGeneration, forKey: .historyGeneration)
+        try container.encode(unfinishedPasses, forKey: .unfinishedPasses)
     }
 }
 
@@ -374,6 +402,10 @@ enum CloudFolderSyncEngine {
         folderURL.appendingPathComponent(packageDirectoryName, isDirectory: true)
     }
 
+    /// - Parameter saveState: Stores a state the next pass must start from if this one does not
+    ///   complete: before anything is written under a new device ID, before the first operation
+    ///   is written, before the store deletes entries that another device deleted, and when it
+    ///   fails to apply changes. A pass that returns leaves its state in `state`.
     static func sync(
         folderURL: URL,
         store: (any UserDataSyncStore)?,
@@ -382,6 +414,7 @@ enum CloudFolderSyncEngine {
         historyOriginDeviceID: String? = nil,
         now: Date = Date(),
         cache: CloudFolderSyncCache? = nil,
+        saveState: (@MainActor @Sendable (CloudFolderSyncState) -> Void)? = nil,
         afterFileIO: (@Sendable () async -> Void)? = nil
     ) async throws -> CloudFolderSyncResult {
         guard entitlements.canUseCloudFolderSync else {
@@ -395,6 +428,9 @@ enum CloudFolderSyncEngine {
         _ = try await Task.detached(priority: .utility) {
             try manifestNeedsWriting(packageURL: packageURL(for: folderURL))
         }.value
+        // A new device ID must survive this pass, or an interrupted one leaves a device behind
+        // that nobody uses again.
+        if state.lastSyncAt == nil { await saveState?(state) }
 
         let previousState = state
         // Repair modes dropped by a pre-regex Mac before it can republish them as
@@ -408,7 +444,7 @@ enum CloudFolderSyncEngine {
                 let operationsURL = packageURL(for: folderURL).appendingPathCompon
```

**File**: `TypeWhisper/Services/Sync/CloudFolderSyncSettingsView.swift` (modified, +4/-1)
```diff
@@ -1219,6 +1219,8 @@ final class CloudFolderSyncController: ObservableObject {
         guard let historySyncPreferences,
               historySyncPreferences.isEnabled != enabled else { return }
         historySyncPreferences.isEnabled = enabled
+        // The records that waited in the folder need a full pass, even if it has not changed.
+        if enabled { hasPendingLocalChanges = true }
         objectWillChange.send()
         if enabled, isConfigured, canUseSync {
             await syncNow()
@@ -1359,7 +1361,8 @@ final class CloudFolderSyncController: ObservableObject {
                 state: &syncState,
                 entitlements: PaidEntitlements(canUseCloudFolderSync: canUseSync),
                 historyOriginDeviceID: historySyncPreferences?.deviceID,
-                cache: syncCache
+                cache: syncCache,
+                saveState: { [weak self] in self?.setState($0, for: syncMode) }
             )
             setState(syncState, for: syncMode)
             if syncMode == .automaticICloud {
```

**File**: `TypeWhisper/Services/Sync/HistorySyncAssetStore.swift` (modified, +92/-30)
```diff
@@ -28,43 +28,47 @@ enum HistorySyncAssetStore {
         durationSeconds: Double?,
         digestCache: CloudFolderSyncCache? = nil
     ) throws -> UserDataSyncHistoryAudioV1 {
-        let digest = try sha256AndSize(of: sourceURL, cache: digestCache)
-        let relativePath = [
-            "assets",
-            "history",
-            generation,
-            recordID.uuidString.lowercased(),
-            "\(digest.sha256).wav",
-        ].joined(separator: "/")
-        let destination = packageURL.appendingPathComponent(relativePath)
-        try FileManager.default.createDirectory(
-            at: destination.deletingLastPathComponent(),
-            withIntermediateDirectories: true
+        let audio = try descriptor(
+            of: sourceURL, generation: generation, recordID: recordID, updatedAt: updatedAt,
+            durationSeconds: durationSeconds, digestCache: digestCache
         )
+        try publish(audio, from: sourceURL, packageURL: packageURL, digestCache: digestCache)
+        return audio
+    }
 
-        if !FileManager.default.fileExists(atPath: destination.path) {
-            let temporary = destination
-                .deletingLastPathComponent()
-                .appendingPathComponent(".\(UUID().uuidString).partial")
-            try FileManager.default.copyItem(at: sourceURL, to: temporary)
-            do {
-                try FileManager.default.moveItem(at: temporary, to: destination)
-            } catch {
-                try? FileManager.default.removeItem(at: temporary)
-                if !FileManager.default.fileExists(atPath: destination.path) {
-                    throw error
-                }
-            }
-        }
-
-        let published = try sha256AndSize(of: destination, cache: digestCache)
-        guard published == digest else {
+    static func publish(
+        _ audio: UserDataSyncHistoryAudioV1,
+        from sourceURL: URL,
+        packageURL: URL,
+        digestCache: CloudFolderSyncCache?
+    ) throws {
+        let destination = packageURL.appendingPathComponent(audio.relativeAssetPath)
+        try copyIfMissing(from: sourceURL, to: destination, in: packageURL)
+        guard try sha256AndSize(of: destination, cache: digestCache) == (audio.sha256, audio.byteCount) else {
             throw HistorySyncAssetStoreError.integrityMismatch
         }
+    }
+
+    /// How a recording made on this Mac is described, whether its file is in the folder or not.
+    static func descriptor(
+        of sourceURL: URL,
+        generation: String,
+        recordID: UUID,
+        updatedAt: Date,
+        durationSeconds: Double?,
+        digestCache: CloudFolderSyncCache?
+    ) throws -> UserDataSyncHistoryAudioV1 {
+        let digest = try sha256AndSize(of: sourceURL, cache: digestCache)
         return UserDataSyncHistoryAudioV1(
             recordID: recordID,
             updatedAt: updatedAt,
-            relativeAssetPath: relativePath,
+            relativeAssetPath: [
+                "assets",
+                "history",
+                generation,
+                recordID.uuidString.lowercased(),
+                "\(digest.sha256).wav",
+            ].joined(separator: "/"),
             mediaType: "audio/wav",
             byteCount: digest.byteCount,
             sha256: digest.sha256,
@@ -73,6 +77,64 @@ enum HistorySyncAssetStore {
         )
     }
 
+    /// Whether the folder has the recording. The file is not opened, so one that iCloud has not
+    /// downloaded yet counts too.
+    static func hasAsset(for audio: UserDataSyncHistoryAudioV1, packageURL: URL) -> Bool {
+        FileManager.default.fileExists(atPath: packageURL.appendingPathComponent(audio.relativeAssetPath).path)
+    }
+
+    /// Puts a recording back into the folder, from the copy on this Mac.
+    /// - Returns: Whether the folder has it now.
+    static func restoreIfMissing(
+        _ audio: UserDataSyncHistoryAudioV1,
+        from sourceURL: URL,
+        packageURL: URL,
+        digestCache: CloudFolderSyncCache
+    ) throws -> Bool {
+        guard audio.isValid else { return false }
+        guard !hasAsset(for: audio, packageURL: packageURL) else { return true }
+        guard try sha256AndSize(of: sourceURL, cache: digestCache) == (audio.sha256, audio.byteCount) else {
+            return false
+        }
+        try copyIfMissing(
+            from: sourceURL, to: packageURL.appendingPathComponent(audio.relativeAssetPath), in: packageURL
+        )
+        return true
+    }
+
+    private static func copyIfMissing(from sourceURL: URL, to destination: URL, in packageURL: URL) throws {
+        guard staysInside(packageURL, destination) else { throw HistorySyncAssetStoreError.invalidDescriptor }
+        try FileManager.default.createDirectory(
+            at: destination.deletingLastPathComponent(),
+            withIntermediateDirectories: true
+        )
+        guard !FileManager.default.fileExists(atPath: destination.path) else
```

---

### Incident Patch 2: `51f71ff3` (2026-12-24)
**Commit Message**: (bug) Handle a shortcut press only once in the Mac App Store edition (#2301)

* (bug) Handle a shortcut press only once in the Mac App Store edition

With Input Monitoring, the listen-only event tap and Carbon both report a shortcut such as Option-Space. Carbon's copy only arrives once the main thread is free. When starting a dictation kept it busy for more than 120 ms, the copy counted as a second press and stopped the dictation, or started a new one after a stop.

Each press and release the event tap handled now cancels the Carbon copy that follows, however late it arrives. The direct download is unchanged: its event tap consumes the keys, so Carbon never sees them.

* Expect one Carbon release per press

Releasing the modifier before the key makes the event tap report two releases, but Carbon reports one. The leftover entry could cancel the release of a later press that only Carbon sees, for example a push-to-talk dictation during Secure Input.

* Drop leftover releases when Carbon reports a new press

The event tap can report more releases for a press than Carbon. Instead of counting releases per press, a press reported by Carbon now discards every expected release from before 

**File**: `AppStore/Tests/AppStoreHotkeyDuplicateTests.swift` (added, +119/-0)
```diff
@@ -0,0 +1,119 @@
+import AppKit
+import XCTest
+@testable import TypeWhisper
+
+/// With Input Monitoring, the listen-only event tap and Carbon both report a shortcut such as
+/// Option-Space. Carbon's copy waits for the main thread, which starting a dictation can block.
+@MainActor
+final class AppStoreHotkeyDuplicateTests: XCTestCase {
+    private let hotkey = UnifiedHotkey(
+        keyCode: 0x31,
+        modifierFlags: NSEvent.ModifierFlags.option.rawValue,
+        isFn: false
+    )
+
+    func testLateCarbonCopyNeitherStopsNorStartsADictation() async throws {
+        let service = HotkeyService()
+        service.suspendMonitoring()
+        service.setHotkeyForTesting(hotkey, for: .hybrid)
+        var actions: [String] = []
+        service.onDictationStart = { _ in actions.append("start") }
+        service.onDictationStop = { actions.append("stop") }
+
+        try await pressAndRelease(service)
+        try await waitPastDedupWindow()
+        reportThroughCarbon(service)
+        XCTAssertEqual(actions, ["start"])
+
+        try await waitPastDedupWindow()
+        try await pressAndRelease(service)
+        try await waitPastDedupWindow()
+        reportThroughCarbon(service)
+        XCTAssertEqual(actions, ["start", "stop"])
+    }
+
+    /// Secure Input hides the keys from the event tap, but not from Carbon.
+    func testCarbonStillWorksWhenTheEventTapReportsNothing() async throws {
+        let service = HotkeyService()
+        service.suspendMonitoring()
+        service.setHotkeyForTesting(hotkey, for: .hybrid)
+        var actions: [String] = []
+        service.onDictationStart = { _ in actions.append("start") }
+        service.onDictationStop = { actions.append("stop") }
+
+        try await pressAndRelease(service)
+        reportThroughCarbon(service)
+        try await waitPastDedupWindow()
+        reportThroughCarbon(service)
+
+        XCTAssertEqual(actions, ["start", "stop"])
+    }
+
+    /// Letting go of Option before Space makes the event tap report two releases, but Carbon only
+    /// one. The extra one must not cancel a later release that the event tap misses.
+    func testExtraEventTapReleaseDoesNotCancelALaterCarbonRelease() async throws {
+        let service = HotkeyService()
+        service.suspendMonitoring()
+        service.setHotkeyForTesting(hotkey, for: .pushToTalk)
+        var actions: [String] = []
+        service.onDictationStart = { _ in actions.append("start") }
+        service.onDictationStop = { actions.append("stop") }
+
+        try await releaseModifierFirst(service)
+        reportThroughCarbon(service, slotType: .pushToTalk)
+        XCTAssertEqual(actions, ["start", "stop"])
+
+        // Secure Input is on: only Carbon reports the next press.
+        try await waitPastDedupWindow()
+        reportThroughCarbon(service, slotType: .pushToTalk)
+        XCTAssertEqual(actions, ["start", "stop", "start", "stop"])
+
+        // Secure Input starts during a press: only Carbon reports its release.
+        try await waitPastDedupWindow()
+        try await releaseModifierFirst(service)
+        reportThroughCarbon(service, slotType: .pushToTalk)
+        try await waitPastDedupWindow()
+        try await report(service, keyCode: 0x31, isDown: true, flags: .maskAlternate)
+        try await waitPastDedupWindow()
+        reportThroughCarbon(service, slotType: .pushToTalk)
+        XCTAssertEqual(actions.suffix(4), ["start", "stop", "start", "stop"])
+    }
+
+    private func releaseModifierFirst(_ service: HotkeyService) async throws {
+        try await report(service, keyCode: 0x31, isDown: true, flags: .maskAlternate)
+        try await report(service, keyCode: 0x3A, isDown: false, type: .flagsChanged)
+        try await waitPastDedupWindow()
+        try await report(service, keyCode: 0x31, isDown: false)
+    }
+
+    private func pressAndRelease(_ service: HotkeyService) async throws {
+        try await report(service, keyCode: 0x31, isDown: true, flags: .maskAlternate)
+        try await report(service, keyCode: 0x31, isDown: false, flags: .maskAlternate)
+    }
+
+    private func report(
+        _ service: HotkeyService,
+        keyCode: CGKeyCode,
+        isDown: Bool,
+        flags: CGEventFlags = [],
+        type: CGEventType? = nil
+    ) async throws {
+        let event = try XCTUnwrap(CGEvent(keyboardEventSource: nil, virtualKey: keyCode, keyDown: isDown))
+        if let type { event.type = type }
+        event.flags = flags
+        service.processEventForTesting(try XCTUnwrap(NSEvent(cgEvent: event)), source: .eventTap)
+        // The event tap runs its actions in later main queue blocks.
+        await withCheckedContinuation { continuation in
+            DispatchQueue.main.async { continuation.resume() }
+        }
+    }
+
+    private func reportThroughCarbon(_ service: HotkeyService, slotType: HotkeySlotType = .hybrid) {
+        service.processCarbonHotkeyForTesting(slotType: slotType, hotkey: hotkey, i
```

**File**: `TypeWhisper/Services/HotkeyService.swift` (modified, +43/-0)
```diff
@@ -867,6 +867,13 @@ final class HotkeyService: ObservableObject, @unchecked Sendable {
     private var failedCarbonHotkeyIDs: Set<UInt32> = []
     private var carbonHotkeyEventHandlerRef: EventHandlerRef?
     private var recentEventTapDispatches: [HotkeyDispatchKey: Date] = [:]
+#if APPSTORE
+    /// Presses and releases the event tap reported that Carbon still has to report. The tap is
+    /// listen-only, so Carbon sees them too, but its copy waits until the main thread is free.
+    /// Starting a dictation can take longer than `monitorDedupWindow`.
+    private var expectedCarbonCopies: [HotkeyDispatchKey: [Date]] = [:]
+    private static let carbonCopyLifetime: TimeInterval = 10
+#endif
     private var capsLockOriginSuppressionUntil: Date?
 
 #if APPSTORE
@@ -1416,6 +1423,9 @@ final class HotkeyService: ObservableObject, @unchecked Sendable {
         }
         tearDownEventTap()
         recentEventTapDispatches.removeAll()
+#if APPSTORE
+        expectedCarbonCopies.removeAll()
+#endif
         capsLockOriginSuppressionUntil = nil
     }
 
@@ -2824,15 +2834,48 @@ final class HotkeyService: ObservableObject, @unchecked Sendable {
         }
 
         let dispatchKey = HotkeyDispatchKey(target: target, phase: phase, hotkey: hotkey)
+#if APPSTORE
+        if source == .carbon, isExpectedCarbonCopy(dispatchKey, now: now) {
+            return false
+        }
+#endif
         if let recentDispatch = recentEventTapDispatches[dispatchKey],
            now.timeIntervalSince(recentDispatch) < Self.monitorDedupWindow {
             return false
         }
 
         recentEventTapDispatches[dispatchKey] = now
+#if APPSTORE
+        if source == .eventTap {
+            expectedCarbonCopies[dispatchKey] = pendingCarbonCopies(of: dispatchKey, now: now) + [now]
+        }
+#endif
         return true
     }
 
+#if APPSTORE
+    private func pendingCarbonCopies(of dispatchKey: HotkeyDispatchKey, now: Date) -> [Date] {
+        (expectedCarbonCopies[dispatchKey] ?? []).filter {
+            now.timeIntervalSince($0) < Self.carbonCopyLifetime
+        }
+    }
+
+    /// Whether Carbon reports a press or release that the event tap already handled.
+    private func isExpectedCarbonCopy(_ dispatchKey: HotkeyDispatchKey, now: Date) -> Bool {
+        let copies = pendingCarbonCopies(of: dispatchKey, now: now)
+        expectedCarbonCopies[dispatchKey] = Array(copies.dropFirst())
+        if dispatchKey.phase == .down {
+            // Carbon reports in order, so a release from before this press can no longer follow.
+            // Some are left over: the event tap reports two releases when the modifier is
+            // released before the key, Carbon only one.
+            let pressedAt = copies.first ?? now
+            let release = HotkeyDispatchKey(target: dispatchKey.target, phase: .up, hotkey: dispatchKey.hotkey)
+            expectedCarbonCopies[release]?.removeAll { $0 < pressedAt }
+        }
+        return !copies.isEmpty
+    }
+#endif
+
     private func logFallbackMatchIfNeeded(hotkey: UnifiedHotkey, source: HotkeyEventSource) {
         guard source == .monitor, eventTap != nil, hotkey.mouseButton == nil else { return }
         logger.info("Matched hotkey via NSEvent compatibility fallback: \(Self.displayName(for: hotkey), privacy: .public)")
```

**File**: `docs/release-notes/unreleased.md` (modified, +1/-0)
```diff
@@ -48,3 +48,4 @@
 - Dictation: Spoken punctuation now works in French. "Bonjour virgule tu viens point d'interrogation" becomes "Bonjour, tu viens ?". It covers "virgule", "point", "point final", "point d'interrogation", "point d'exclamation", "deux points", "point-virgule", and commands such as "ouvrez la parenthèse" and "fermez les guillemets" for parentheses, square brackets and « guillemets ». Dictated `?`, `!`, `:` and `;` get the no-break space French uses before them. "Point", "deux points" and "virgule" stay words where the sentence uses them as words, as in "un point important" or "il a marqué deux points", and decimal numbers such as "deux virgule cinq" still become 2,5. A decimal the engine writes as "3 virgule 14" becomes 3,14.
 - Mac App Store edition: Cohere Transcribe (Local) is now under Discover plugins. It runs Transcribe 2 and Transcribe 2 Nano on Macs with Apple silicon, without an API key. The App Sandbox does not let the plugin start the server the direct download uses, so in this edition the model runs inside the app. Text and word times are the same. The older 03-2026 models are only in the direct download.
 - Mac App Store edition: Dictations are copied to the clipboard, and you paste them with ⌘V. The edition no longer asks for Accessibility, because Apple does not accept that permission for pasting dictated text. To run a workflow on selected text, copy the text first. **Preserve clipboard content**, **Terminal Apps** and the Enter options of a workflow are gone from its settings. The direct download keeps pasting for you.
+- Mac App Store edition: With Input Monitoring turned on, a shortcut such as Option-Space no longer counts twice when the Mac is briefly busy. The first dictation after opening TypeWhisper could stop as soon as it began, or a new recording could start right after a dictation ended.
```

---

### Incident Patch 3: `dbc8869e` (2026-12-28)
**Commit Message**: (bug) Keep deleted entries deleted after the clock was corrected (#2320)

* Send an edit of an entry that is older than its deletion

Versions up to 1.9.0 ignored a deletion dated ahead when an entry was
added again on that Mac, so the entry stayed there only. An edit got the
current time and still lost. It now gets a date after the deletion if
this Mac has already applied it.

* Count a deletion this Mac has carried out before its date comes

A deletion dated more than five minutes ahead was held back even on the
Mac that had already removed the item. An older edit from another device
brought it back there, and only there. Such a deletion now counts at
once while the item is missing here, up to 24 hours ahead. An item added
again gets a date after it, also if only the folder knows that date.

* Test how recordings from other devices arrive and come back

* Test the last places that compare History dates in whole milliseconds

Three comparisons from #2312 could go back to exact dates without a failing
test: the same recording received again, a deletion that meets a transcript
still waiting on this Mac, and an inbox state that lost against one the folder
no longer has. Each new test

**File**: `TypeWhisper/Services/Sync/CloudFolderSyncEngine.swift` (modified, +56/-4)
```diff
@@ -595,8 +595,16 @@ enum CloudFolderSyncEngine {
             }
             let deviceReadResult = try readDevices(from: devicesURL)
             let acceptedUntil = now.addingTimeInterval(futureDateTolerance)
-            let operations = readResult.operations.filter { latestDate(of: $0) <= acceptedUntil }
-            let heldBackOperations = readResult.operations.filter { latestDate(of: $0) > acceptedUntil }
+            let countingEarlyIDs = deletionIDsCountingEarly(
+                among: readResult.operations.filter { latestDate(of: $0) > acceptedUntil },
+                otherOperations: readResult.operations.filter { latestDate(of: $0) <= acceptedUntil },
+                records: initialRecords, state: resumedState, now: now
+            )
+            func takesPart(_ operation: CloudFolderSyncOperation) -> Bool {
+                latestDate(of: operation) <= acceptedUntil || countingEarlyIDs.contains(operation.operationId)
+            }
+            let operations = readResult.operations.filter(takesPart)
+            let heldBackOperations = readResult.operations.filter { !takesPart($0) }
             let winners = winningOperations(from: operations, localRecords: initialRecords)
             // Files round dates to milliseconds, so what this pass has just written can look newer
             // than the item here. Applied, it would bring back an item deleted in the meantime.
@@ -1174,12 +1182,14 @@ enum CloudFolderSyncEngine {
     /// The items that IDs from schema 1 deletes stand for.
     private struct LegacyItemIDs {
         private var canonicalIDs = Set<String>()
+        private var localCanonicalIDs = Set<String>()
         private var canonicalIDsByAlias: [String: Set<String>] = [:]
 
         init(operations: [CloudFolderSyncOperation], localRecords: [String: CloudFolderSyncRecord] = [:]) {
             for record in localRecords.values {
                 remember(dictionary: record.dictionary, snippet: record.snippet)
             }
+            localCanonicalIDs = canonicalIDs
             for operation in operations
             where operation.schemaVersion == 1 && operation.kind == .upsert && operationIsValid(operation) {
                 remember(
@@ -1217,6 +1227,12 @@ enum CloudFolderSyncEngine {
             canonicalIDsByAlias[itemID] != nil
         }
 
+        /// Whether a schema 1 deletion of this ID can mean one of the local items.
+        func canMeanALocalItem(_ itemID: String) -> Bool {
+            let candidates = canonicalIDsByAlias[itemID, default: []].union([itemID, resolve(itemID)])
+            return !candidates.isDisjoint(with: localCanonicalIDs)
+        }
+
         /// The older IDs that `resolve` learns from this upsert.
         static func aliases(of operation: CloudFolderSyncOperation) -> Set<String> {
             guard operation.schemaVersion == 1, operation.kind == .upsert else { return [] }
@@ -1602,7 +1618,43 @@ enum CloudFolderSyncEngine {
         return operations
     }
 
-    /// The deletions this Mac has already applied to dictionary entries and snippets that were
+    /// Whether this Mac has carried out a deletion, as far as its saved state tells. That the item
+    /// is missing does not tell it. Its own deletions always are.
+    private static func isCarriedOut(_ operation: CloudFolderSyncOperation, state: CloudFolderSyncState) -> Bool {
+        operation.kind == .delete
+            && (operation.deviceId == state.deviceId || state.appliedOperationIDs.contains(operation.operationId))
+    }
+
+    /// Deletions that count here although their date still holds them back, because this Mac has
+    /// carried them out: its clock was ahead, or version 1.9.0 did not hold them back. Otherwise an
+    /// older edit from another device would bring the item back, and only here. An item that was
+    /// added again has a later date than its deletion and does not need this.
+    private static func deletionIDsCountingEarly(
+        among heldBackOperations: [CloudFolderSyncOperation],
+        otherOperations: [CloudFolderSyncOperation],
+        records: [String: CloudFolderSyncRecord],
+        state: CloudFolderSyncState,
+        now: Date
+    ) -> Set<String> {
+        let deletions = heldBackOperations.filter {
+            isCarriedOut($0, state: state) && !UserDataSyncDate.isTooFarAhead($0.updatedAt, of: now)
+        }
+        guard !deletions.isEmpty else { return [] }
+        // An old ID can stand for an item here under a spelling only another device has sent. The
+        // comparison of all changes resolves it the same way.
+        let legacyItemIDs = LegacyItemIDs(
+            operations: otherOperations.filter(operationRegexIsSupported), localRecords: records
+        )
+        return Set(deletions.filter { deletion in
+            if deletion.collection == .history {
+                return records[UserDataSyncIdentity.historyStateKey(itemID: deletion.itemId, component: .content)] == nil
+            }
+   
```

**File**: `TypeWhisperTests/CloudFolderSyncTests.swift` (modified, +507/-11)
```diff
@@ -1,3 +1,4 @@
+import AVFoundation
 import CryptoKit
 import XCTest
 @testable import TypeWhisper
@@ -4155,12 +4156,14 @@ final class CloudFolderSyncTests: XCTestCase {
 
     /// Two devices that share entries last changed at 10 seconds.
     @MainActor
-    private static func devicesSharingEntries(in folder: URL) async throws -> (EntriesDevice, EntriesDevice) {
-        let devices = (EntriesDevice("mac-a"), EntriesDevice("mac-b"))
+    private static func devicesSharingEntries(
+        in folder: URL, hasRegex: Bool = false
+    ) async throws -> (EntriesDevice, EntriesDevice) {
+        let devices = (EntriesDevice("mac-a", hasRegex: hasRegex), EntriesDevice("mac-b", hasRegex: hasRegex))
         devices.0.set(10)
         try await devices.0.sync(folder, at: 20)
         try await devices.1.sync(folder, at: 30)
-        XCTAssertEqual(devices.1.times, [10, 10, 10])
+        XCTAssertEqual(devices.1.times, Array(repeating: 10, count: hasRegex ? 4 : 3))
         return devices
     }
 
@@ -4391,6 +4394,22 @@ final class CloudFolderSyncTests: XCTestCase {
             XCTAssertEqual(diagnostics, [])
         }
 
+        /// The app's own sync with a cloud folder. It also copies the audio another device sent.
+        func controller(for folder: URL) throws -> CloudFolderSyncController {
+            defaults.set(try folder.bookmarkData(
+                options: .withSecurityScope, includingResourceValuesForKeys: nil, relativeTo: nil
+            ), forKey: "cloudFolderSync.folderBookmark")
+            return try CloudFolderSyncTests.makeAutomaticSyncController(
+                suiteName: suiteName, defaults: defaults, folder: folder, store: store, mode: .cloudFolder,
+                historyService: historyService, historySyncPreferences: preferences
+            )
+        }
+
+        /// The names of all files in the folder where History keeps its audio.
+        func audioFileNames() throws -> [String] {
+            try FileManager.default.contentsOfDirectory(atPath: directory.appendingPathComponent("audio").path)
+        }
+
         func parts(of recordID: UUID) -> HistoryParts? {
             guard let record = historyService.record(withID: recordID) else { return nil }
             return HistoryParts(
@@ -5580,6 +5599,101 @@ final class CloudFolderSyncTests: XCTestCase {
         }
     }
 
+    /// Only the recording of the deleted record goes. Records are changed in the order of their IDs,
+    /// so the new one arrives once after and once before the deletion.
+    @MainActor
+    func testRecordingArrivingWithTheDeletionOfAnotherOneStays() async throws {
+        let recordIDs = [UUID(), UUID()].sorted { $0.uuidString < $1.uuidString }
+        for (deletedID, newID) in [(recordIDs[0], recordIDs[1]), (recordIDs[1], recordIDs[0])] {
+            let context = "deletion first \(deletedID == recordIDs[0])"
+            let folder = try TestSupport.makeTemporaryDirectory(prefix: "CloudFolderSyncArrivingAudio")
+            defer { TestSupport.remove(folder) }
+            let macs = try ["origin", "unused"].map { try HistoryMac(deviceId: $0) }
+            defer { macs.forEach { $0.remove() } }
+            let (origin, receiver) = (macs[0], macs[1])
+            let controller = try receiver.controller(for: folder)
+            defer { controller.deactivate() }
+            await controller.initialSyncTask?.value
+            try Self.addRecordWithAllParts(deletedID, to: origin)
+            try await origin.sync(folder)
+            await controller.syncNow()
+            XCTAssertNotNil(receiver.parts(of: deletedID)?.audio, context)
+
+            try origin.delete(deletedID)
+            try Self.addRecordWithAllParts(newID, to: origin)
+            let audio = try XCTUnwrap(origin.parts(of: newID)?.audio)
+            try await origin.sync(folder)
+            XCTAssertNotNil(receiver.parts(of: deletedID), context)
+            XCTAssertNil(receiver.parts(of: newID), context)
+            await controller.syncNow()
+
+            XCTAssertNil(controller.errorMessage, context)
+            XCTAssertNil(receiver.parts(of: deletedID), context)
+            XCTAssertEqual(receiver.parts(of: newID)?.text, "Original", context)
+            XCTAssertEqual(receiver.parts(of: newID)?.audio, audio, context)
+            XCTAssertEqual(try receiver.audioFileNames(), ["\(newID.uuidString.lowercased()).wav"], context)
+            let record = try XCTUnwrap(receiver.historyService.record(withID: newID))
+            let file = try AVAudioFile(forReading: XCTUnwrap(receiver.historyService.audioFileURL(for: record)))
+            XCTAssertEqual(file.length, 3, context)
+        }
+    }
+
+    /// The folder still has the recording. A check for changes skips a folder that has not changed,
+    /// so the copy comes back with the next complete pass, which any change here starts too.
+    @MainActor
+    func testLostCopyOfAReceivedRecordingComesBack() async throws {
+        let folder = try TestS
```

**File**: `TypeWhisperTests/SettingsBackupExporterTests.swift` (modified, +1/-1)
```diff
@@ -209,7 +209,7 @@ final class SettingsBackupExporterTests: XCTestCase {
         }
         for source in Source.allCases {
             // With the clock ahead, the deletion gets a date ahead. It is right again for the import.
-            for (clockAhead, passesAfterDeletion) in [(0, 1), (0, 2), (600, 1)] as [(TimeInterval, Int)] {
+            for (clockAhead, passesAfterDeletion) in [(0, 1), (0, 2), (600, 1), (600, 2)] as [(TimeInterval, Int)] {
                 let context = "\(source), clock ahead \(clockAhead), \(passesAfterDeletion) passes"
                 let folder = try TestSupport.makeTemporaryDirectory(prefix: "ImportAfterDeletion")
                 defer { TestSupport.remove(folder) }
```

#### Recent Merged Pull Requests:
- **PR #2333** (2026-12-29): (bug) Keep recordings on the engine and in the sync folder they were meant for (@SeoFood)
- **PR #2332** (2026-12-29): (bug) Keep Accessibility functions out of App Store uploads (@SeoFood)
- **PR #2331** (2026-12-29): (bug) Offer only English for WhisperKit's Distil models and detect the right language with Large v3 Turbo (@SeoFood)
- **PR #2329** (2026-12-28): (chore) Add the 1.9.1 RC2 release notes (@SeoFood)
- **PR #2328** (2026-12-29): (perf) Publish the History deletion journal once per batch (@SeoFood)
- **PR #2327** (2026-12-29): (perf) Read only the words next to spoken French marks (@SeoFood)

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

## X. (bug) Stop cloud folder sync from losing deletions and edits

**RULE**:
When implementing operations in `TypeWhisper/Models/SpeakerTranscript.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TypeWhisper/typewhisper-mac. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4ba37339`: (bug) Stop cloud folder sync from losing deletions and edits. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `TypeWhisper/Models/SpeakerTranscript.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    /// Replaces the dates of names and removals that are too far ahead to count. Without another
    /// date, a name takes the one of the whole table and a removal is dropped.
    mutating func replaceInvalidDates(with date: Date?) {
        for index in entries.indices where UserDataSyncDate.valid(entries[index].updatedAt) == nil {
            entries[index].updatedAt = date
        }
        cleared = cleared.compactMap { removal in
            guard UserDataSyncDate.isTooFarAhead(removal.updatedAt) else { return removal }
            return date.map { ClearedName(speakerID: removal.speakerID, updatedAt: $0) }
        }
    }

    /// speaker at a time: the newer name or removal wins, and with the same date
    /// in the sync files the one from the other device. `localDate` stands in
    /// for local names stored without a date. Returns true when this table now
    /// holds something the other device lacks, so it has to publish it.
            if let local = localStamp(of: name.speakerID),
               UserDataSyncDate.order(local, date) == .orderedDescending { continue }
            if let local = localStamp(of: removal.speakerID),
               UserDataSyncDate.order(lo
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    /// speaker at a time: the newer name or removal wins. `localDate` stands
    /// in for local names stored without a date. Returns true when this table
    /// now holds something the other device lacks, so it has to publish it.
            if let local = localStamp(of: name.speakerID), local > date { continue }
            if let local = localStamp(of: removal.speakerID), local > removal.updatedAt { continue }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4ba37339` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
