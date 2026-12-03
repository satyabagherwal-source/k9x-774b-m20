# Domain G — Architecture Intelligence: Architecture Intelligence: typewhisper-typewhisper-mac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "typewhisper-typewhisper-mac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T09:57:37.866Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-typewhisper-typewhisper-mac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typewhisper-typewhisper-mac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T09:57:37.866Z`  
> **Learning ID**: `LEARN-EVO-typewhisper-typewhisper-mac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), C (Market & Business Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from typewhisper-typewhisper-mac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/typewhisper-typewhisper-mac-learnings.md`  
> **Source**: github ([https://github.com/TypeWhisper/typewhisper-mac](https://github.com/TypeWhisper/typewhisper-mac))  
> **Source Version**: `2bd06da4`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T09:52:36.877Z  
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
> **Harvest Timestamp**: 2026-12-03T09:52:36.786Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `TypeWhisper/typewhisper-mac`
- **Description**: Local speech-to-text for macOS  on-device AI, fully private, optional cloud
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1955 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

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
    /// and a data export contains it.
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

### Core Architecture Module: `TypeWhisperPluginSDK/Plugins/ContributorPlugin/ContributorQueueStore.swift`
```
import Foundation
import TypeWhisperPluginSDK

final class ContributorQueueStore: @unchecked Sendable {
    private static let privateDirectoryPermissions = 0o700
    private static let privateFilePermissions = 0o600

    private let rootDirectory: URL
    private let pendingDirectory: URL
    private let receiptsDirectory: URL
    private let fileManager: FileManager
    private let lock = NSLock()
    private let encoder: JSONEncoder
    private let decoder: JSONDecoder

    init(rootDirectory: URL, fileManager: FileManager = .default) {
        self.rootDirectory = rootDirectory
        self.pendingDirectory = rootDirectory.appendingPathComponent("pending", isDirectory: true)
        self.receiptsDirectory = rootDirectory.appendingPathComponent("receipts", isDirectory: true)
        self.fileManager = fileManager

        let encoder = JSONEncoder()
        encoder.dateEncodingStrategy = .iso8601
        encoder.outputFormatting = [.prettyPrinted, .sortedKeys]
        self.encoder = encoder

        let decoder = JSONDecoder()
        decoder.dateDecodingStrategy = .iso8601
        self.decoder = decoder
    }

    func loadRecords() throws -> [ContributionRecord] {
        try lock.withLock {
            try ensureDirectories()
            let urls = try fileManager.contentsOfDirectory(
                at: pendingDirectory,
                includingPropertiesForKeys: nil,
                options: [.skipsHiddenFiles]
            )
            return urls
                .filter { $0.pathExtension == "json" }
                .compactMap { url in
                    guard let data = try? Data(contentsOf: url) else { return nil }
                    return try? decoder.decode(ContributionRecord.self, from: data)
                }
                .sorted { $0.capturedAt > $1.capturedAt }
        }
    }

    @discardableResult
    func insert(_ record: ContributionRecord) throws -> Bool {
        guard record.isValidCorrection else {
            throw ContributorQueueError.invalidCorrection
        }
        return try lock.withLock {
            try ensureDirectories()
            let destination = recordURL(record.id)
            guard !fileManager.fileExists(atPath: destination.path) else { return false }
            try writeSecurely(encoder.encode(record), to: destination)
            return true
        }
    }

    func upsert(_ record: ContributionRecord) throws {
        guard record.isValidCorrection else {
            throw ContributorQueueError.invalidCorrection
        }
        try lock.withLock {
            try ensureDirectories()
            try writeSecurely(encoder.encode(record), to: recordURL(record.id))
        }
    }

    func remove(_ id: UUID) throws {
        try lock.withLock {
            let url = recordURL(id)
            guard fileManager.fileExists(atPath: url.path) else { return }
            try fileManager.removeItem(at: url)
        }
    }

    func complete(_ record: ContributionRecord) throws {
        guard record.status.isTerminal else { return }
        try lock.withLock {
            try ensureDirectories()
            let receipt = ContributionReceipt(
                id: record.id,
                status: record.status,
                reasonCode: record.reasonCode,
                qualityCredit: record.qualityCredit,
                completedAt: Date()
            )
            try writeSecurely(
                encoder.encode(receipt),
                to: receiptsDirectory.appendingPathComponent("\(record.id.uuidString.lowercased()).json")
            )
            let pendingURL = recordURL(record.id)
            if fileManager.fileExists(atPath: pendingURL.path) {
                try fileManager.removeItem(at: pendingURL)
            }
        }
    }

    private func ensureDirectories() throws {
        try secureDirectory(rootDirectory)
        try secureDirectory(pendingDirectory)
        try secureDirectory(receiptsDirectory)
        try secureExistingFiles(in: pendingDirectory)
        try secureExistingFiles(in: receiptsDirectory)
    }

    private func secureDirectory(_ directory: URL) throws {
        try fileManager.createDirectory(at: directory, withIntermediateDirectories: true)
        try fileManager.setAttributes(
            [.posixPermissions: Self.privateDirectoryPermissions],
            ofItemAtPath: directory.path
        )
    }

    private func writeSecurely(_ data: Data, to destination: URL) throws {
        try data.write(to: destination, options: .atomic)
        try secureFile(destination)
    }

    private func secureExistingFiles(in directory: URL) throws {
        let urls = try fileManager.contentsOfDirectory(
            at: directory,
            includingPropertiesForKeys: [.isRegularFileKey],
            options: [.skipsHiddenFiles]
        )
        for url in urls where try url.resourceValues(forKeys: [.isRegularFileKey]).isRegularFile == true {
            try secureFile(url)
        }
    }

    private func secureFile(_ file: URL) throws {
        try fileManager.setAttributes(
            [.posixPermissions: Self.privateFilePermissions],
            ofItemAtPath: file.path
        )
    }

    private func recordURL(_ id: UUID) -> URL {
        pendingDirectory.appendingPathComponent("\(id.uuidString.lowercased()).json")
    }
}

enum ContributorQueueError: LocalizedError {
    case invalidCorrection

    var errorDescription: String? {
        switch self {
        case .invalidCorrection:
            "The correction is incomplete or unchanged."
        }
    }
}

```

### Core Architecture Module: `TypeWhisperPluginSDK/Plugins/MemPalacePlugin/OfflineQueue.swift`
```
import Foundation
import TypeWhisperPluginSDK
import os

private let queueLogger = Logger(subsystem: "com.mempalace.memory", category: "queue")

struct QueuedStore: Codable {
    var entry: MemoryEntry
    var wing: String
    var room: String
    var attemptCount: Int
    var firstQueuedAt: Date
}

/// Actor-isolated write-ahead log. Stores entries that failed `store()` due to
/// network errors. Drained on a background loop with exponential backoff.
actor OfflineQueue {
    private let url: URL
    private var items: [QueuedStore] = []
    private var isDirty = false

    init(url: URL) {
        self.url = url
        if FileManager.default.fileExists(atPath: url.path),
           let data = try? Data(contentsOf: url),
           let array = try? JSONDecoder.memoryDecoder.decode([QueuedStore].self, from: data) {
            items = array
        }
    }

    var count: Int { items.count }
    var isEmpty: Bool { items.isEmpty }

    func enqueue(_ entry: MemoryEntry, wing: String, room: String) {
        // Dedupe by entry.id: if the same memory is being re-enqueued (e.g.
        // the user retries a failed dictation, or a drain batch returned the
        // entry after another store() ran), replace the existing item so we
        // never create duplicate remote drawers for one local entry.
        if let existing = items.firstIndex(where: { $0.entry.id == entry.id }) {
            items[existing] = QueuedStore(
                entry: entry,
                wing: wing,
                room: room,
                attemptCount: items[existing].attemptCount,
                firstQueuedAt: items[existing].firstQueuedAt
            )
        } else {
            items.append(
                QueuedStore(
                    entry: entry,
                    wing: wing,
                    room: room,
                    attemptCount: 0,
                    firstQueuedAt: Date()
                )
            )
        }
        isDirty = true
        flush()
    }

    /// Returns the next batch to retry (FIFO), bumping attemptCount.
    func nextBatch(limit: Int) -> [QueuedStore] {
        let batch = Array(items.prefix(limit))
        for i in 0..<batch.count {
            items[i].attemptCount += 1
        }
        if !batch.isEmpty { isDirty = true }
        return batch
    }

    func remove(_ entryId: UUID) {
        let before = items.count
        items.removeAll { $0.entry.id == entryId }
        if items.count != before {
            isDirty = true
            flush()
        }
    }

    func clear() {
        items.removeAll()
        isDirty = true
        flush()
    }

    @discardableResult
    func flush() -> Bool {
        guard isDirty else { return false }
        do {
            let data = try JSONEncoder.memoryEncoder.encode(items)
            try data.write(to: url, options: .atomic)
            isDirty = false
            return true
        } catch {
            queueLogger.error("queue persist failed: \(String(describing: error))")
            return false
        }
    }
}

```

### Core Architecture Module: `TypeWhisperPluginSDK/Plugins/WebhookPlugin/WebhookPlugin.swift`
```
// Example TypeWhisper Plugin - Webhook Notifications
//
// This is a reference implementation showing how to build an external
// TypeWhisper plugin as a .bundle. The builtin webhook integration in
// TypeWhisper uses the same SDK patterns shown here.
//
// To build your own plugin:
// 1. Create a new macOS Bundle target
// 2. Add TypeWhisperPluginSDK as a dependency
// 3. Implement the TypeWhisperPlugin protocol
// 4. Create a manifest.json in Contents/Resources/
// 5. Place the built .bundle in ~/Library/Application Support/TypeWhisper/Plugins/

import Foundation
import SwiftUI
import TypeWhisperPluginSDK

// MARK: - Plugin Entry Point

@objc(WebhookPlugin)
final class WebhookPlugin: NSObject, FileJobAutomationPlugin, @unchecked Sendable {
    static let pluginId = "com.typewhisper.webhook"
    static let pluginName = "Webhook Notifications"

    private var host: HostServices?
    private var subscriptionId: UUID?
    private var service: ExampleWebhookService?

    required override init() {
        super.init()
    }

    func activate(host: HostServices) {
        self.host = host

        // Create the service with the plugin's data directory for persistence
        let svc = ExampleWebhookService(dataDirectory: host.pluginDataDirectory, host: host)
        self.service = svc

        // Subscribe to transcription events via the Event Bus
        subscriptionId = host.eventBus.subscribe { [weak svc] event in
            switch event {
            case .transcriptionCompleted(let payload):
                await svc?.sendWebhooks(for: payload)
            case .recorderTranscriptReady(let payload):
                await svc?.sendWebhooks(for: payload)
            default:
                break
            }
        }
    }

    func deactivate() {
        // Unsubscribe from events and clean up
        if let id = subscriptionId {
            host?.eventBus.unsubscribe(id: id)
            subscriptionId = nil
        }
        host = nil
        service = nil
    }

    // MARK: - File Jobs

    var automationName: String { Self.pluginName }
    // Runs after automations that may still change the transcript.
    var priority: Int { 900 }

    @MainActor
    func process(artifact: FileJobArtifact, context: FileJobContext) async throws -> FileJobAutomationResult {
        // Delivery runs on its own so a slow endpoint does not hold up the file.
        if let service {
            let payload = FileTranscriptWebhookPayload(context: context)
            Task { await service.sendWebhooks(for: payload) }
        }
        return FileJobAutomationResult(artifact: artifact)
    }

    // Provide a settings view for the Plugin Settings UI
    var settingsView: AnyView? {
        guard let service else { return nil }
        return AnyView(ExampleWebhookSettingsView(service: service))
    }
}

// MARK: - Webhook Config Model

struct ExampleWebhookConfig: Codable, Identifiable {
    static let secretHeaderPlaceholder = "__typewhisper_keychain_secret__"

    var id: UUID
    var name: String
    var url: String
    var httpMethod: String
    var headers: [String: String]
    var secretHeaderNames: [String]
    var isEnabled: Bool
    var workflowFilter: [String]  // Empty = all transcriptions
    var includesRecordings: Bool
    var includesDictations: Bool  // False = no dictations
    var includesFileJobs: Bool

    init(name: String = "", url: String = "", httpMethod: String = "POST",
         headers: [String: String] = ["Content-Type": "application/json"],
         secretHeaderNames: [String] = [],
         isEnabled: Bool = true, workflowFilter: [String] = [], includesRecordings: Bool = false,
         includesDictations: Bool = true, includesFileJobs: Bool = false) {
        self.id = UUID()
        self.name = name
        self.url = url
        self.httpMethod = httpMethod
        self.headers = headers
        self.secretHeaderNames = secretHeaderNames
        self.isEnabled = isEnabled
        self.workflowFilter = workflowFilter
        self.includesRecordings = includesRecordings
        self.includesDictations = includesDictations
        self.includesFileJobs = includesFileJobs
    }

    var isUnmodifiedDefaultDraft: Bool {
        name.isEmpty
            && url.isEmpty
            && httpMethod == "POST"
            && headers == ["Content-Type": "application/json"]
            && secretHeaderNames.isEmpty
            && isEnabled
            && workflowFilter.isEmpty
            && !includesRecordings
            && includesDictations
            && !includesFileJobs
    }

    private enum CodingKeys: String, CodingKey {
        case id
        case name
        case url
        case httpMethod
        case headers
        case secretHeaderNames
        case isEnabled
        case workflowFilter = "profileFilter"
        case includesRecordings
        case includesDictations
        case includesFileJobs
    }

    init(from decoder: Decoder) throws {
        let container = try decoder.container(keyedBy: CodingKeys.self)
        id = try container.decode(UUID.self, forKey: .id)
        name = try container.decode(String.self, forKey: .name)
        url = try container.decode(String.self, forKey: .url)
        httpMethod = try container.decode(String.self, forKey: .httpMethod)
        headers = try container.decode([String: String].self, forKey: .headers)
        secretHeaderNames = try container.decodeIfPresent([String].self, forKey: .secretHeaderNames) ?? []
        isEnabled = try container.decode(Bool.self, forKey: .isEnabled)
        workflowFilter = try container.decode([String].self, forKey: .workflowFilter)
        includesRecordings = try container.decodeIfPresent(Bool.self, forKey: .includesRecordings) ?? false
        includesDictations = try container.decodeIfPresent(Bool.self, forKey: .includesDictations) ?? true
        includesFileJobs = try container.decodeIfPresent(Bool.self, forKey: .includesFileJobs) ?? false
    }

    func encode(to encoder: Encoder) throws {
        var container = encoder.container(keyedBy: CodingKeys.self)
        try container.encode(id, forKey: .id)
        try container.encode(name, forKey: .name)
        try container.encode(url, forKey: .url)
        try container.encode(httpMethod, forKey: .httpMethod)
        try container.encode(headers, forKey: .headers)
        try container.encode(secretHeaderNames, forKey: .secretHeaderNames)
        try container.encode(isEnabled, forKey: .isEnabled)
        try container.encode(workflowFilter, forKey: .workflowFilter)
        try container.encode(includesRecordings, forKey: .includesRecordings)
        try container.encode(includesDictations, forKey: .includesDictations)
        try container.encode(includesFileJobs, forKey: .includesFileJobs)
    }
}

// MARK: - Payloads

/// A dictation payload with its source, so one endpoint can tell the events apart.
struct DictationWebhookPayload: Encodable, Sendable {
    let payload: TranscriptionCompletedPayload

    private enum CodingKeys: String, CodingKey { case source }

    func encode(to encoder: Encoder) throws {
        try payload.encode(to: encoder)
        var container = encoder.container(keyedBy: CodingKeys.self)
        try container.encode("dictation", forKey: .source)
    }
}

/// A finished watch-folder or File Transcription file.
struct FileTranscriptWebhookPayload: Encodable, Sendable, Equatable {
    let completionID: UUID
    let completedAt: Date
    let source: String
    let text: String
    let sourceFilePath: String?
    let sourceFileName: String?
    let outputFilePath: String?
    let outputFormat: String?
    let engine: String?
    let model: String?
    let language: String?
    let segments: [FileJobTranscriptSegment]

    init(context: FileJobContext, completionID: UUID = UUID(), completedAt: Date = Date()) {
        self.completionID = completionID
        self.completedAt = completedAt
        source = context.jobKind.rawValue
        text = context.transcriptText
        sourceFilePath = context.sourceFilePath
        sourceFileName = context.sourceFileName
        outputFilePath = context.outputFilePath
        outputFormat = context.outputFormat
        engine = context.engineName ?? context.engineId
        model = context.modelId
        language = context.detectedLanguage
        segments = context.segments
    }

    private enum CodingKeys: String, CodingKey {
        case completionID = "completion_id", completedAt = "completed_at", source, text
        case sourceFilePath = "source_file", sourceFileName = "source_file_name"
        case outputFilePath = "output_file", outputFormat = "output_format"
        case engine, model, language, segments
    }

    func encode(to encoder: Encoder) throws {
        var values = encoder.container(keyedBy: CodingKeys.self)
        try values.encode(completionID, forKey: .completionID)
        // Unix seconds, like Recorder payloads, independently of the encoder's date strategy.
        try values.encode(completedAt.timeIntervalSince1970, forKey: .completedAt)
        try values.encode(source, forKey: .source)
        try values.encode(text, forKey: .text)
        try values.encodeIfPresent(sourceFilePath, forKey: .sourceFilePath)
        try values.encodeIfPresent(sourceFileName, forKey: .sourceFileName)
        try values.encodeIfPresent(outputFilePath, forKey: .outputFilePath)
        try values.encodeIfPresent(outputFormat, forKey: .outputFormat)
        try values.encodeIfPresent(engine, forKey: .engine)
        try values.encodeIfPresent(model, forKey: .model)
        try values.encodeIfPresent(language, forKey: .language)
        try values.encode(segments, forKey: .segments)
    }
}

// MARK: - Delivery Log

struct ExampleDeliveryLogEntry: Identifiable {
    let id = UUID()
    let timestamp = Date()
    let webhookName: String
    let url: String
    let statusCode: Int?
    let error: String?
    let success: Bool
}

// MARK: - Webhook Service

final class ExampleWebhookS
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2071** (2026-12-02): **Cloud folder sync: editing a snippet on the Mac removes its Windows tags**
  *Symptoms*: Snippets on Windows can have tags, and cloud folder sync carries them in the `tags` field of each snippet operation. The Mac has no tags on snippets. `SnippetService.userDataSyncSnippets()` builds `UserDataSyncSnippet` values without tags, so every snippet operation the Mac writes contains `tags: []`, and tags that arrive from Windows are not stored.  When a snippet is edited on the Mac, its new operation has the newer `updatedAt` and wins on Windows. Windows then replaces the snippet's tags with the empty list.  **Steps** 1. Sync a Mac and a Windows PC through the same cloud folder. 2. On Windows, add tags to a snippet and wait for the sync. 3. On the Mac, change the snippet's replacement text and wait for the sync. 4. On Windows, the snippet has no tags any more.  **Expected** The Mac stores the tags it receives, even without showing them, and writes them back unchanged. 

- **Issue #2058** (2026-11-29): **macOS 27.3: the system-wide focused element fails under per-app System & App Protection Override**
  *Symptoms*: ## Problem  On macOS 27.3 beta 2 (26C5047e), an app that is allowed to control only selected apps (System & App Protection Override > Choose Apps) gets `-25204` (`kAXErrorCannotComplete`) from `AXUIElementCopyAttributeValue(AXUIElementCreateSystemWide(), kAXFocusedUIElementAttribute, …)`, also while an allowed app is in front. Asking the frontmost app's element (`AXUIElementCreateApplication(pid)`) works for allowed apps.  TypeWhisper reads the focused element through the system-wide element in `TextInsertionService` (`getTextSelection`, `queryFocusedTextElement`, and the element at line 1945) and in `IndicatorCoordinator`. With a per-app grant, everything built on it would fail: Accessibility insertion, selected text, the insertion context, live field updates, paste verification and the caret position for the indicator. Paste falls back to ⌘V.  Measured with a probe app in a VM, see the second comment in #2054. TypeWhisper itself was not tested with this grant yet.  ## Expected  With a per-app grant, TypeWhisper finds the focused element of the frontmost app when that app is allowed.  ## Notes  - `AXUIElementCreateApplication(frontmostPid)` + `kAXFocusedUIElementAttribute` worked for the allowed app (TextEdit) and returned `-25211` for an app outside the list. - Before macOS 27.3, the system-wide query should stay as it is. A fallback to the app element when the system-wide query fails would keep older systems unchanged. - Related: #2054. 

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

### Incident Patch 1: `60bff1f7` (2026-12-02)
**Commit Message**: (bug) Reuse this Mac's activation when the same license key is entered again (#2069)

* (bug) Reuse this Mac's activation when the same license key is entered again

Entering a key that this Mac already activated created a new Polar
activation each time, so a second click on Activate used up another
device slot. The app now validates the stored activation for that key
and only activates again when Polar reports it as gone.

The License key section shows the active key, masked, instead of an
empty field, with a link to enter another key.

* (bug) Keep license activation and deactivation from overlapping

A reused activation could be saved after a deactivation running at the
same time had removed it on Polar. Deactivation now blocks activation
while it waits, and the reverse. Cancel stays disabled while an
activation request is running, so its result is not hidden.

* (bug) Let license work wait for a running deactivation

The key field and Enter Another Key are disabled while a deactivation
runs, instead of ignoring Activate. Managed provisioning skips the pass
while a deactivation runs, and erasing data waits for running license
requests before it releases the activations and wipes

**File**: `TypeWhisper/Services/Cloud/KeychainService.swift` (modified, +4/-2)
```diff
@@ -129,7 +129,8 @@ struct KeychainService: Sendable {
     /// - Parameter prefix: The service-name prefix used to scope deletions.
     /// - Throws: `KeychainError.deleteFailed` if one or more items could not
     ///   be removed from the Keychain.
-    static func deleteAll(withServicePrefix prefix: String) throws {
+    /// `keepingServices` are full service names that stay untouched.
+    static func deleteAll(withServicePrefix prefix: String, keepingServices: Set<String> = []) throws {
         let fullServicePrefix = servicePrefix + prefix
 
         let query: [String: Any] = [
@@ -151,7 +152,8 @@ struct KeychainService: Sendable {
         var failedStatus: OSStatus?
         for item in items {
             if let serviceName = item[kSecAttrService as String] as? String,
-               serviceName.hasPrefix(fullServicePrefix) {
+               serviceName.hasPrefix(fullServicePrefix),
+               !keepingServices.contains(serviceName) {
                 let deleteQuery: [String: Any] = [
                     kSecClass as String: kSecClassGenericPassword,
                     kSecAttrService as String: serviceName
```

**File**: `TypeWhisper/Services/LicenseService.swift` (modified, +226/-62)
```diff
@@ -165,6 +165,14 @@ final class LicenseService: ObservableObject {
     private let keychainDelete: (CFDictionary) -> OSStatus
     private let now: () -> Date
     private var isRetiringActivations = false
+    /// Set while a manual deactivation waits for Polar. Activation must not reuse or save the
+    /// activation that is being removed, so the two never overlap.
+    @Published private(set) var isDeactivating = false
+    /// Set when a managed provisioning pass was skipped because another license request ran.
+    private var isManagedProvisioningDeferred = false
+    /// Set once "Erase all data" starts. No new activation may begin after that, because the
+    /// wipe decides which records to keep before it deletes them.
+    private(set) var isSuspendedForErase = false
 
     /// Old activations are only retried during validation passes (launch, Settings retry), so
     /// these bound how often a long-unreachable or rejecting activation is requested.
@@ -354,7 +362,7 @@ final class LicenseService: ObservableObject {
     // MARK: - Polar License Key
 
     func activateAnyKey(_ key: String) async -> ActivatedEntitlement? {
-        guard !isLicenseManaged, !isActivating else { return nil }
+        guard !isLicenseManaged, !isActivating, !isDeactivating, !isSuspendedForErase else { return nil }
         let trimmedKey = key.trimmingCharacters(in: .whitespacesAndNewlines)
         guard !trimmedKey.isEmpty else { return nil }
 
@@ -363,7 +371,10 @@ final class LicenseService: ObservableObject {
         deactivationError = nil
         supporterActivationError = nil
         supporterDeactivationError = nil
-        defer { isActivating = false }
+        defer {
+            isActivating = false
+            scheduleDeferredManagedProvisioning()
+        }
 
         do {
             let entitlement = try await activateKey(trimmedKey, expecting: .any)
@@ -377,14 +388,17 @@ final class LicenseService: ObservableObject {
     }
 
     func activateLicenseKey(_ key: String) async {
-        guard !isLicenseManaged, !isActivating else { return }
+        guard !isLicenseManaged, !isActivating, !isDeactivating, !isSuspendedForErase else { return }
         let trimmedKey = key.trimmingCharacters(in: .whitespacesAndNewlines)
         guard !trimmedKey.isEmpty else { return }
 
         isActivating = true
         activationError = nil
         deactivationError = nil
-        defer { isActivating = false }
+        defer {
+            isActivating = false
+            scheduleDeferredManagedProvisioning()
+        }
 
         do {
             _ = try await activateKey(trimmedKey, expecting: .commercial)
@@ -395,6 +409,30 @@ final class LicenseService: ObservableObject {
         }
     }
 
+    /// The keys stored on this Mac, masked, so Settings can show which key is active without
+    /// revealing it. Reads Keychain, so call it on demand rather than from a view body.
+    func storedKeyHints() -> (license: String?, supporter: String?) {
+        (
+            license: loadLicenseFromKeychain().map { Self.maskedLicenseKey($0.key) },
+            supporter: loadSupporterFromKeychain().map { Self.maskedLicenseKey($0.key) }
+        )
+    }
+
+    /// "TYPEWHISPER-••••-1A2B": keeps a short prefix up to the first dash and the last four characters.
+    nonisolated static func maskedLicenseKey(_ key: String) -> String {
+        let trimmed = key.trimmingCharacters(in: .whitespacesAndNewlines)
+        let mask = "••••"
+        guard trimmed.count > 8 else { return mask }
+        let suffix = String(trimmed.suffix(4))
+        if let dash = trimmed.firstIndex(of: "-") {
+            let prefix = trimmed[..<dash]
+            if !prefix.isEmpty, prefix.count <= 16, trimmed.distance(from: dash, to: trimmed.endIndex) > 5 {
+                return "\(prefix)-\(mask)-\(suffix)"
+            }
+        }
+        return "\(mask)\(suffix)"
+    }
+
     func validateLicense() async {
         guard let (key, activationId) = loadLicenseFromKeychain() else { return }
 
@@ -438,6 +476,23 @@ final class LicenseService: ObservableObject {
         await retirePendingActivations()
     }
 
+    /// Reruns a managed provisioning pass that was skipped while another license request ran.
+    private func scheduleDeferredManagedProvisioning() {
+        guard isManagedProvisioningDeferred, !isSuspendedForErase else { return }
+        Task { @MainActor [weak self] in
+            guard let self, self.isManagedProvisioningDeferred,
+                  !self.isActivating, !self.isSupporterActivating, !self.isDeactivating else { return }
+            self.isManagedProvisioningDeferred = false
+            await self.validateIfNeeded()
+        }
+    }
+
+    /// Stops new activations for the rest of this process. Running requests still finish.
+    func suspendForErase() {
+        isSuspendedForErase = true
+        isManagedProvisioningDeferred = false
+    }
+
     private static func configuredLicenseKey(defa
```

**File**: `TypeWhisper/Services/UserDataEraser.swift` (modified, +59/-15)
```diff
@@ -26,13 +26,20 @@ enum UserDataEraser {
 
     private static let logger = Logger(subsystem: AppConstants.loggerSubsystem, category: "UserDataEraser")
 
+    struct Preparation {
+        var failures: [Failure]
+        /// Set when Polar did not confirm the release of every activation. The wipe leaves this
+        /// Keychain service untouched, so the records survive and the slot can be freed later.
+        var keptKeychainService: String?
+    }
+
     /// Stops everything that could write user data while it is being deleted,
     /// then frees remote activation slots. Returns failures to report together
     /// with those of `eraseAll`.
     static func prepareForErase(
         apiServer: APIServerViewModel,
         container: ServiceContainer
-    ) async -> [Failure] {
+    ) async -> Preparation {
         apiServer.stopServerAndCancelActiveRequests()
         container.remoteLinkViewModel.endPairing()
         container.remoteLinkViewModel.stop()
@@ -47,35 +54,67 @@ enum UserDataEraser {
         await waitUntil { !container.cloudFolderSyncController.isSyncing }
         container.cloudFolderSyncController.deactivate()
 
-        await releaseRemoteActivations(
+        // From here on, no license activation may create a record the wipe would not know of.
+        container.licenseService.suspendForErase()
+        let release = await releaseRemoteActivations(
             licenseService: container.licenseService,
             premiumAccountService: container.premiumAccountService
         )
-        return failures
+        return Preparation(
+            failures: failures + release.failures,
+            keptKeychainService: release.keptKeychainService
+        )
     }
 
     /// Frees the license and supporter activation slots on Polar and detaches
     /// this Mac from the premium account, so the slots can be used on another
-    /// Mac. Failures are ignored; the local wipe proceeds.
+    /// Mac. The wipe proceeds either way, but an activation Polar did not
+    /// release keeps its license record, so it can still be freed later.
+    /// `licenseWaitTimeout` exists for tests; the app waits for running license requests.
     static func releaseRemoteActivations(
         licenseService: LicenseService,
-        premiumAccountService: PremiumAccountService
-    ) async {
+        premiumAccountService: PremiumAccountService,
+        licenseWaitTimeout: Duration? = nil
+    ) async -> Preparation {
+        // Deactivation is a no-op while another license request runs. Wait for it, so the wipe
+        // never removes a record whose activation is still being created or released. There is
+        // no fixed limit: a timeout could leave an activation Polar accepted without a record.
+        // Each Polar request ends on its own, as URLSession fails it after 60 s without data.
+        await waitUntil(timeout: licenseWaitTimeout) {
+            !licenseService.isActivating && !licenseService.isSupporterActivating && !licenseService.isDeactivating
+        }
         await licenseService.deactivateLicense()
         await licenseService.deactivateSupporterLicense()
+        // Deactivation removes a record only after Polar confirmed the release.
+        let hasUnreleased = licenseService.hasUnreleasedActivationRecords()
+        var failures: [Failure] = []
+        if hasUnreleased {
+            failures.append(Failure(
+                item: localizedAppText("License", de: "Lizenz", es: "Licencia"),
+                message: localizedAppText(
+                    "The license could not be released on the license server, so it stays activated on this Mac. Deactivate it later in TypeWhisper or in the Polar customer portal.",
+                    de: "Die Lizenz konnte auf dem Lizenzserver nicht freigegeben werden und bleibt deshalb auf diesem Mac aktiviert. Deaktiviere sie später in TypeWhisper oder im Polar-Kundenportal.",
+                    es: "No se pudo liberar la licencia en el servidor de licencias, así que sigue activada en este Mac. Desactívala más tarde en TypeWhisper o en el portal de clientes de Polar."
+                )
+            ))
+        }
         // `signOutFromAccount()` is a no-op while another account operation runs.
         await waitUntil { !premiumAccountService.isWorking }
         if premiumAccountService.isSignedIn {
             await premiumAccountService.signOutFromAccount()
         }
+        return Preparation(
+            failures: failures,
+            keptKeychainService: hasUnreleased ? licenseService.activationKeychainService : nil
+        )
     }
 
     private static func waitUntil(
-        timeout: Duration = .seconds(30),
+        timeout: Duration? = .seconds(30),
         _ condition: () -> Bool
     ) async {
-        let deadline = ContinuousClock.now + timeout
-        while !condition(), ContinuousClock.now < deadline {
+        let deadline = timeout.map { ContinuousClock.now + $0 }
+        while !condition(), deadli
```

**File**: `TypeWhisper/Views/AdvancedSettingsView.swift` (modified, +2/-2)
```diff
@@ -1071,11 +1071,11 @@ struct AdvancedSettingsView: View {
     private func deleteAllData() {
         isDeletingAllData = true
         Task {
-            let failures = await UserDataEraser.prepareForErase(
+            let preparation = await UserDataEraser.prepareForErase(
                 apiServer: viewModel,
                 container: ServiceContainer.shared
             )
-            UserDataEraser.eraseAllAndQuit(earlierFailures: failures)
+            UserDataEraser.eraseAllAndQuit(preparation)
         }
     }
 
```

**File**: `TypeWhisper/Views/LicenseSettingsView.swift` (modified, +108/-12)
```diff
@@ -20,6 +20,9 @@ struct LicenseSettingsView: View {
 
     @State private var licenseKeyInput = ""
     @State private var activationNotice: String?
+    /// Shows the key field while a key is already active, to add or switch a key.
+    @State private var showsKeyEntry = false
+    @State private var storedKeyHints: (license: String?, supporter: String?) = (nil, nil)
     @FocusState private var focusedField: FocusField?
 
     @State private var purchaseCadence: CommercialPurchaseCadence = .monthly
@@ -410,6 +413,7 @@ struct LicenseSettingsView: View {
                     actionButton(title: localizedAppText("Deactivate License on This Mac", de: "Lizenz auf diesem Mac deaktivieren"), systemImage: "trash", role: .destructive) {
                         Task { await license.deactivateLicense() }
                     }
+                    .disabled(isLicenseRequestRunning)
                 }
                 .fixedSize()
 
@@ -478,6 +482,7 @@ struct LicenseSettingsView: View {
                         ) {
                             Task { await license.deactivateSupporterLicense() }
                         }
+                        .disabled(isLicenseRequestRunning)
                     }
                     .fixedSize()
 
@@ -504,6 +509,7 @@ struct LicenseSettingsView: View {
                             await license.activateSupporterKey(licenseKeyInput)
                             if license.isSupporter { licenseKeyInput = "" }
                         }
+                        .disabled(license.isDeactivating)
                     } else {
                         Text(localizedAppText(
                             "If you already bought a supporter key, enter it below. GitHub Sponsors can still be claimed on the web.",
@@ -551,19 +557,36 @@ struct LicenseSettingsView: View {
                 .foregroundStyle(.secondary)
                 .fixedSize(horizontal: false, vertical: true)
 
-                keyActivationField(
-                    input: $licenseKeyInput,
-                    isActivating: license.isActivating,
-                    error: license.activationError
-                ) {
-                    await activateDetectedKey()
-                }
-                .frame(maxWidth: 520)
+                if hasActiveKey && !showsKeyEntry {
+                    activeKeysSummary
+                } else {
+                    keyActivationField(
+                        input: $licenseKeyInput,
+                        isActivating: license.isActivating,
+                        error: license.activationError
+                    ) {
+                        await activateDetectedKey()
+                    }
+                    .disabled(license.isDeactivating)
+                    .frame(maxWidth: 520)
 
-                if let activationNotice {
-                    Label(activationNotice, systemImage: "checkmark.circle.fill")
-                        .foregroundStyle(.green)
-                        .font(.caption)
+                    if let activationNotice {
+                        Label(activationNotice, systemImage: "checkmark.circle.fill")
+                            .foregroundStyle(.green)
+                            .font(.caption)
+                    }
+
+                    if hasActiveKey {
+                        Button(localizedAppText("Cancel", de: "Abbrechen", es: "Cancelar")) {
+                            licenseKeyInput = ""
+                            license.activationError = nil
+                            showsKeyEntry = false
+                        }
+                        // The request keeps running after Cancel, and its result would be hidden.
+                        .disabled(license.isActivating)
+                        .buttonStyle(.link)
+                        .modifier(PointingHandCursorModifier())
+                    }
                 }
 
                 Button {
@@ -584,6 +607,77 @@ struct LicenseSettingsView: View {
         }
     }
 
+    /// Deactivation is ignored while another license request runs, so its buttons wait for it.
+    private var isLicenseRequestRunning: Bool {
+        license.isActivating || license.isSupporterActivating || license.isDeactivating
+    }
+
+    private var hasActiveKey: Bool {
+        license.licenseStatus == .active || license.isSupporter
+    }
+
+    private var storedKeyHintsTaskID: String {
+        "\(license.licenseStatus.rawValue)-\(license.isSupporter)"
+    }
+
+    /// Replaces the empty key field while a key is active, so a successful
+    /// activation stays visible and the key is not entered a second time.
+    private var activeKeysSummary: some View {
+        VStack(alignment: .leading, spacing: 8) {
+            if license.licenseStatus == .active {
+                activeKeyRow(
+                    title: license.licenseTier.map(activeTierTitle) ?? localizedAppText("Commercial license", de: "Kommerzielle Lizenz", es: "Licencia comercial"),
+                    hint: stored
```

**File**: `TypeWhisperTests/CLISupportTests.swift` (modified, +157/-0)
```diff
@@ -1417,6 +1417,11 @@ final class CLISupportTests: XCTestCase {
                     body = ""
                 case .offline:
                     throw URLError(.notConnectedToInternet)
+                case .slow:
+                    try await Task.sleep(for: .seconds(1))
+                    deactivatedActivationIDs.append(activationID)
+                    status = 204
+                    body = ""
                 case .http(let statusCode, let errorBody):
                     status = statusCode
                     body = errorBody
@@ -1433,6 +1438,7 @@ final class CLISupportTests: XCTestCase {
     private enum ManagedDeactivationResponse: Sendable {
         case success
         case offline
+        case slow
         case http(Int, String)
     }
 
@@ -1550,6 +1556,157 @@ final class CLISupportTests: XCTestCase {
         XCTAssertTrue(restarted.hasCommercialLicense)
     }
 
+    @MainActor
+    func testEnteringTheSameKeyAgainReusesThisMacsActivation() async throws {
+        let fixture = try ManagedLicenseFixture(key: nil)
+        defer { fixture.cleanup() }
+
+        let first = await fixture.service.activateAnyKey("TYPEWHISPER-ABCD-1234-WXYZ")
+        let second = await fixture.service.activateAnyKey("  TYPEWHISPER-ABCD-1234-WXYZ\n")
+
+        XCTAssertEqual(first, .commercial(tier: .enterprise, isLifetime: true))
+        XCTAssertEqual(second, first)
+        XCTAssertNil(fixture.service.activationError)
+        let paths = await fixture.server.paths
+        XCTAssertEqual(paths, ["activate", "validate", "validate"])
+        XCTAssertEqual(fixture.activeActivationID, "activation-1")
+        XCTAssertEqual(fixture.service.storedKeyHints().license, "TYPEWHISPER-••••-WXYZ")
+
+        // Once Polar confirms the stored activation is gone, the key takes a new slot.
+        await fixture.server.configure(missingActivation: true)
+        let third = await fixture.service.activateAnyKey("TYPEWHISPER-ABCD-1234-WXYZ")
+
+        XCTAssertEqual(third, first)
+        let pathsAfterRemoval = await fixture.server.paths
+        XCTAssertEqual(pathsAfterRemoval, ["activate", "validate", "validate", "validate", "activate", "validate"])
+        XCTAssertEqual(fixture.activeActivationID, "activation-2")
+        let deactivated = await fixture.server.deactivationAttempts
+        XCTAssertEqual(deactivated, [])
+    }
+
+    @MainActor
+    func testEraseKeepsLicenseRecordsThatPolarDidNotRelease() async throws {
+        let fixture = try ManagedLicenseFixture(key: nil)
+        defer { fixture.cleanup() }
+        let premium = PremiumAccountService(
+            defaults: fixture.defaults,
+            keychainService: "\(fixture.suite).premium",
+            isSignedInOverride: false,
+            automaticallyRefresh: false
+        )
+        _ = await fixture.service.activateAnyKey("TYPEWHISPER-ABCD-1234-WXYZ")
+
+        // A failed release keeps the record, and it is written back after the wipe.
+        await fixture.server.configureDeactivation(.offline)
+        let failed = await UserDataEraser.releaseRemoteActivations(
+            licenseService: fixture.service,
+            premiumAccountService: premium
+        )
+        XCTAssertEqual(failed.keptKeychainService, fixture.suite)
+        XCTAssertEqual(failed.failures.count, 1)
+        XCTAssertEqual(fixture.activeActivationID, "activation-1")
+
+        // A Keychain that cannot be read counts as unreleased, so the wipe keeps it.
+        let lockedKeychain = fixture.restartedService(keychainCopyMatching: { _, _ in errSecInteractionNotAllowed })
+        XCTAssertTrue(lockedKeychain.hasUnreleasedActivationRecords())
+
+        // A release still running when the wait ends is not confirmed either.
+        await fixture.server.configureDeactivation(.slow)
+        let running = Task { await fixture.service.deactivateLicense() }
+        try await Task.sleep(for: .milliseconds(100))
+        let timedOut = await UserDataEraser.releaseRemoteActivations(
+            licenseService: fixture.service,
+            premiumAccountService: premium,
+            licenseWaitTimeout: .milliseconds(100)
+        )
+        XCTAssertEqual(timedOut.keptKeychainService, fixture.suite)
+        await running.value
+
+        // A confirmed release leaves nothing to restore.
+        _ = await fixture.service.activateAnyKey("TYPEWHISPER-ABCD-1234-WXYZ")
+        await fixture.server.configureDeactivation(.success)
+        let released = await UserDataEraser.releaseRemoteActivations(
+            licenseService: fixture.service,
+            premiumAccountService: premium
+        )
+        XCTAssertNil(released.keptKeychainService)
+        XCTAssertEqual(released.failures, [])
+    }
+
+    @MainActor
+    func testEraseSuspensionStopsNewActivations() async throws {
+        let fixture = try ManagedLicenseFixture(key: nil)
+        defer { fixture.cleanup() }
+        fixture.service.suspendForErase()
+
+        let manual = await fi
```

---

### Incident Patch 2: `e5660a75` (2026-12-01)
**Commit Message**: (chore) Let --debug-premium grant Premium on its own in Debug builds (#2068)

* (chore) Let --debug-premium grant Premium on its own in Debug builds

Debug builds launched with --debug-premium report an active Premium entitlement for that run. Nothing is stored or sent to the server. The Remote Link pairing path keeps its screenshot account.

* Keep refreshes and license links on the real entitlement

The Debug grant now only decides feature access, including both sync gates. Refreshes and license links check the account's own entitlement, and debugGrantsPremium exists in Release builds as false.

* Wait for the Recorder start in the startup-stop test

On a busy runner the start reached the recorder after the test's 1-second wait, so the stop came first and the start waited at the gate until the test timed out. The test now waits up to 10 seconds and fails instead of hanging.

* Release the start gate when the startup test gives up

The gate now stays open once released, so a start that arrives after the test stopped waiting passes too, and the test cancels its start task before returning.

* Check the start gate after the last wait as well

**File**: `TypeWhisper/App/TypeWhisperApp.swift` (modified, +4/-3)
```diff
@@ -1257,9 +1257,10 @@ final class AppDelegate: NSObject, NSApplicationDelegate {
     /// and opens the pairing sheet with its QR code, so it can be shown
     /// without clicking. The secret stays in memory like a normal pairing.
     private func openRemoteLinkPairingForDebugging() {
-        // `--debug-premium` grants Premium in memory for this run, like the
-        // screenshot fixtures, so a dev build without an account can pair.
-        if ProcessInfo.processInfo.arguments.contains("--debug-premium") {
+        // `--debug-premium` grants Premium for this run (see
+        // `PremiumAccountService.debugGrantsPremium`); the screenshot fixture
+        // adds a signed-in account, so a dev build without one can pair.
+        if PremiumAccountService.debugGrantsPremium {
             ServiceContainer.shared.premiumAccountService.prepareScreenshotFixture(hasPremiumAccess: true)
         }
         let remoteLink = ServiceContainer.shared.remoteLinkViewModel
```

**File**: `TypeWhisper/Services/Sync/CloudFolderSyncSettingsView.swift` (modified, +29/-8)
```diff
@@ -313,7 +313,24 @@ final class PremiumAccountService: ObservableObject {
     private static let productionEntitlementPublicKeyBase64 =
         "8ZwFh+yrpkZZ1VsZgjpZcOz2h3jKpGG93MTdRaCPqXFn/Loqh8u36hB9FLho+ozwuHbaNeoN1MxM2/AJKyBNvQ=="
 
-    var hasPremiumEntitlement: Bool { entitlement?.isActive == true }
+    /// Whether Premium features are available: an active account entitlement,
+    /// or the Debug grant of `--debug-premium`.
+    var hasPremiumEntitlement: Bool { Self.debugGrantsPremium || hasActiveEntitlement }
+
+    /// The account's own entitlement, without the Debug grant, for refreshes
+    /// and license links.
+    private var hasActiveEntitlement: Bool { entitlement?.isActive == true }
+
+    /// Debug builds started with `--debug-premium` have Premium for that run,
+    /// without an account. Nothing is stored or sent to the server. Always
+    /// false in Release builds.
+    static let debugGrantsPremium: Bool = {
+        #if DEBUG
+        ProcessInfo.processInfo.arguments.contains("--debug-premium")
+        #else
+        false
+        #endif
+    }()
 
     /// The verified entitlement exactly as the server signed it, for modules
     /// that check it themselves. Nil without a signed-in account, also while
@@ -496,7 +513,7 @@ final class PremiumAccountService: ObservableObject {
     /// entitlement, otherwise once per `refreshInterval`.
     func refreshIfNeeded() async {
         guard isSignedIn else { return }
-        if hasPremiumEntitlement, !isRefreshDue(at: now()) { return }
+        if hasActiveEntitlement, !isRefreshDue(at: now()) { return }
         await refreshKeepingLastState()
     }
 
@@ -643,7 +660,7 @@ final class PremiumAccountService: ObservableObject {
         await perform {
             let entitlement = try await attachCommercialLicense(proof)
             try acceptEntitlement(entitlement)
-            guard hasPremiumEntitlement else {
+            guard hasActiveEntitlement else {
                 throw PremiumAccountServiceError.commercialLicenseLinkFailed
             }
             defaults.set(Date(), forKey: Keys.lastRefresh)
@@ -926,7 +943,7 @@ extension PremiumAccountService {
             ])
         )
         try acceptEntitlement(response.entitlement)
-        guard hasPremiumEntitlement else { throw AppStoreLicenseLink.Failure.notConnected }
+        guard hasActiveEntitlement else { throw AppStoreLicenseLink.Failure.notConnected }
         defaults.set(Date(), forKey: Keys.lastRefresh)
     }
 }
@@ -993,7 +1010,8 @@ final class CloudFolderSyncController: ObservableObject {
         #if APPSTORE
         // An App Store purchase also unlocks sync; the account connects the devices.
         AppConstants.isPremiumSyncSmokeTest
-            || (premiumAccountService.isSignedIn && AppStorePremiumService.shared?.hasPremiumAccess == true)
+            || (premiumAccountService.isSignedIn
+                && (AppStorePremiumService.shared?.hasPremiumAccess == true || PremiumAccountService.debugGrantsPremium))
         #else
         AppConstants.isPremiumSyncSmokeTest
             || (premiumAccountService.isSignedIn && premiumAccountService.hasPremiumEntitlement)
@@ -1072,11 +1090,14 @@ final class CloudFolderSyncController: ObservableObject {
         #endif
         // Entitlement refreshes republish unchanged values; only gaining access starts a sync.
         #if APPSTORE
-        let premiumAccess = AppStorePremiumService.shared?.$hasPremiumAccess.eraseToAnyPublisher()
-            ?? Just(false).eraseToAnyPublisher()
+        let premiumAccess = (AppStorePremiumService.shared?.$hasPremiumAccess.eraseToAnyPublisher()
+            ?? Just(false).eraseToAnyPublisher())
+            .map { $0 || PremiumAccountService.debugGrantsPremium }
+            .eraseToAnyPublisher()
         #else
+        // The same access `canUseSync` sees, the Debug grant included.
         let premiumAccess = premiumAccountService.$entitlement
-            .map { $0?.isActive == true }
+            .map { $0?.isActive == true || PremiumAccountService.debugGrantsPremium }
             .eraseToAnyPublisher()
         #endif
         entitlementCancellable = premiumAccess
```

**File**: `TypeWhisperTests/AudioRecorderViewModelTests.swift` (modified, +15/-1)
```diff
@@ -32,11 +32,13 @@ private actor RecorderStopFinalizationGate {
 private actor RecorderStartGate {
     private var continuation: CheckedContinuation<URL, Never>?
     private var started = false
+    private var isOpen = false
     private var outputURL: URL?
 
     func wait(outputURL: URL) async -> URL {
         started = true
         self.outputURL = outputURL
+        if isOpen { return outputURL }
         return await withCheckedContinuation { continuation in
             self.continuation = continuation
         }
@@ -46,7 +48,9 @@ private actor RecorderStartGate {
         started
     }
 
+    /// Lets a waiting start continue, and one that arrives later pass at once.
     func resume() {
+        isOpen = true
         guard let continuation, let outputURL else { return }
         continuation.resume(returning: outputURL)
         self.continuation = nil
@@ -1956,8 +1960,18 @@ final class AudioRecorderViewModelTests: XCTestCase {
         defer { observation.cancel() }
 
         let startTask = Task { try await viewModel.apiStartRecording(micEnabled: true, systemAudioEnabled: true) }
-        for _ in 0..<100 where !(await startGate.hasStarted()) {
+        // A busy machine can take a while to reach the recorder. A stop before
+        // that would leave the start waiting at the gate for good.
+        var startupDidSuspend = await startGate.hasStarted()
+        for _ in 0..<1000 where !startupDidSuspend {
             try await Task.sleep(for: .milliseconds(10))
+            startupDidSuspend = await startGate.hasStarted()
+        }
+        XCTAssertTrue(startupDidSuspend, "The start reached the recorder")
+        guard startupDidSuspend else {
+            await startGate.resume()
+            startTask.cancel()
+            return
         }
         viewModel.stopRecording()
         await startGate.resume()
```

---

### Incident Patch 3: `5ec36df5` (2026-12-02)
**Commit Message**: (bug) Skip Auto Enter when the paste provably missed the focused field (#2074)

* (bug) Skip Auto Enter when the paste provably missed the focused field

Closes #1860

* Keep Auto Enter when the field doesn't expose its selection

* Skip Auto Enter only when a landed paste would have changed the field

**File**: `TypeWhisper/Services/TextInsertionService.swift` (modified, +21/-2)
```diff
@@ -682,6 +682,17 @@ final class TextInsertionService {
             value != nil || selectedText != nil || selectedRange != nil
         }
 
+        /// Whether a paste that landed must change an attribute this read exposes, so that an
+        /// unchanged field proves the paste missed. A paste moves the caret, replaces selected
+        /// text, and adds to the value when nothing is selected. A field that exposes only its
+        /// value, or only an empty selection, can look unchanged after a paste that landed: the
+        /// paste may have replaced selected text with the same text, or moved an unreadable caret.
+        var showsLandedPaste: Bool {
+            selectedRange != nil
+                || selectedText?.isEmpty == false
+                || (selectedText?.isEmpty == true && value != nil)
+        }
+
         /// Whether this read still exposes every text attribute `earlier` exposed. Only then can
         /// comparing the two show that the text stayed unchanged.
         func keepsReadableText(of earlier: FocusedTextState) -> Bool {
@@ -1879,8 +1890,16 @@ final class TextInsertionService {
         }
 
         if autoEnter {
-            try? await Task.sleep(for: autoEnterDelay)
-            simulateReturn()
+            // A native field that provably stayed unchanged still holds its earlier content, so
+            // Return would submit that instead of the dictation (#1860). Every other result keeps
+            // Return: the paste may still have landed there.
+            if verification == .unverified(.focusedTextUnchanged),
+               pasteVerificationState?.focusedTextState?.showsLandedPaste == true {
+                logger.info("insertText skipped Auto Enter: the paste missed the focused field")
+            } else {
+                try? await Task.sleep(for: autoEnterDelay)
+                simulateReturn()
+            }
         }
 
         lastInsertionTiming = InsertionTiming(
```

**File**: `TypeWhisperTests/TypeWhisperIntegrationTests.swift` (modified, +44/-0)
```diff
@@ -7263,6 +7263,50 @@ final class TypeWhisperIntegrationTests: XCTestCase {
         }
     }
 
+    @MainActor
+    func testAutoEnterSkipsReturnWhenThePasteMissedANativeField() async throws {
+        // A chat field that still holds an earlier draft must not be submitted (#1860). An
+        // unchanged field proves the miss only when a landed paste would have changed what it
+        // exposes: its selected range, a non-empty selection, or its value next to an empty one.
+        typealias FocusedState = (value: String?, selectedText: String?, selectedRange: NSRange?)
+        let cases: [(label: String, pasteLands: Bool, state: (String) -> FocusedState, returns: Int)] = [
+            ("missed, range readable", false, { ($0, "", NSRange(location: $0.count, length: 0)) }, 0),
+            ("landed, range readable", true, { ($0, "", NSRange(location: $0.count, length: 0)) }, 1),
+            ("missed, value and empty selection", false, { ($0, "", nil) }, 0),
+            ("unchanged, value only", false, { ($0, nil, nil) }, 1),
+            ("unchanged, empty selection only", false, { _ in (nil, "", nil) }, 1),
+        ]
+        for testCase in cases {
+            let service = TextInsertionService()
+            let field = AXUIElementCreateApplication(1)
+            let window = AXUIElementCreateApplication(2)
+            let pasteboard = NSPasteboard.withUniqueName()
+            var value = "Earlier draft"
+            service.accessibilityGrantedOverride = true
+            service.pasteboardProvider = { pasteboard }
+            service.captureActiveAppOverride = { ("Chat", "com.example.chat", nil) }
+            service.focusedTextElementOverride = { field }
+            service.accessibilityRoleOverride = { $0 == field ? "AXTextArea" : "AXWindow" }
+            service.accessibilityParentOverride = { $0 == field ? window : nil }
+            service.focusedTextStateOverride = { _ in testCase.state(value) }
+            service.pasteVerificationAttempts = 1
+            service.pasteVerificationPollingDelay = .milliseconds(1)
+            service.pasteSimulatorOverride = { if testCase.pasteLands { value += " Hello" } }
+            service.autoEnterDelay = .milliseconds(1)
+            var returnCount = 0
+            service.returnSimulatorOverride = { returnCount += 1 }
+
+            let result = try await service.insertText("Hello", autoEnter: true)
+
+            XCTAssertEqual(
+                result,
+                .pasted(verification: testCase.pasteLands ? .verified : .unverified(.focusedTextUnchanged)),
+                testCase.label
+            )
+            XCTAssertEqual(returnCount, testCase.returns, testCase.label)
+        }
+    }
+
     @MainActor
     func testUnchangedInputProxyDoesNotReportMissedTextField() async throws {
         // kitty exposes its terminal as a text area whose value can be set but that takes no
```

#### Recent Merged Pull Requests:
- **PR #2084** (2026-12-03): (chore) Bump the bundler-minor-patch group with 5 updates (@dependabot[bot])
- **PR #2083** (2026-12-03): (chore) Bump the actions-minor-patch group with 3 updates (@dependabot[bot])
- **PR #2082** (2026-12-03): (feature) Allow skipping AI post-processing for dictations of up to 50 words (@SeoFood)
- **PR #2081** (2026-12-03): (bug) Include the sound choices in settings backups (@SeoFood)
- **PR #2080** (2026-12-02): (bug) Fail instead of sending a macOS language when the engine doesn't offer the saved one (@SeoFood)
- **PR #2079** (2026-12-03): (feature) Add a volume slider for sound cues (@SeoFood)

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

## X. (bug) Reuse this Mac's activation when the same license key is entered again

**RULE**:
When implementing operations in `TypeWhisper/Services/Cloud/KeychainService.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TypeWhisper/typewhisper-mac. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `60bff1f7`: (bug) Reuse this Mac's activation when the same license key is entered again. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `TypeWhisper/Services/Cloud/KeychainService.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    /// `keepingServices` are full service names that stay untouched.
    static func deleteAll(withServicePrefix prefix: String, keepingServices: Set<String> = []) throws {
               serviceName.hasPrefix(fullServicePrefix),
               !keepingServices.contains(serviceName) {
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    static func deleteAll(withServicePrefix prefix: String) throws {
               serviceName.hasPrefix(fullServicePrefix) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `60bff1f7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
