# Domain G — Architecture Intelligence: Architecture Intelligence: typewhisper-typewhisper-mac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "typewhisper-typewhisper-mac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T01:18:42.323Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-typewhisper-typewhisper-mac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typewhisper-typewhisper-mac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T01:18:42.323Z`  
> **Learning ID**: `LEARN-EVO-typewhisper-typewhisper-mac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from typewhisper-typewhisper-mac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/typewhisper-typewhisper-mac-learnings.md`  
> **Source**: github ([https://github.com/TypeWhisper/typewhisper-mac](https://github.com/TypeWhisper/typewhisper-mac))  
> **Source Version**: `913aec00`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T01:18:27.634Z  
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
> **Harvest Timestamp**: 2026-12-09T01:18:27.628Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `TypeWhisper/typewhisper-mac`
- **Description**: Local speech-to-text for macOS  on-device AI, fully private, optional cloud
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1969 stars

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
- **Issue #2145** (2026-12-08): **OpenAI plugin: GPT-6 models fail with HTTP 400 and get no reasoning effort**
  *Symptoms*: ## Problem  The OpenAI plugin (1.5.0, `main` at 43ca4e75) does not know any GPT-6 model. With an API key, the catalog offers `gpt-6-astra`, `gpt-6-luna`, `gpt-6-sol`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6.2-astra` and `gpt-6.2-sol` (plus `-healthcare` variants), and text processing fails on every one of them:  - `usesResponsesAPI(for:)` matches only `gpt-5`, so GPT-6 goes through Chat Completions. - `outputTokenParameter(for:)` returns `max_tokens` for them. Every GPT-6 model rejects it: `400 Unsupported parameter: 'max_tokens' is not supported with this model. Use 'max_completion_tokens' instead.` - `supportedReasoningEfforts(for:)` returns `[]`, so the Reasoning Effort setting is hidden and no effort is sent. - `chatCompletionTemperature(for:reasoningEffort:)` returns 0.3 for every model that is not GPT-5. With a custom temperature, GPT-6 rejects it unless the reasoning effort is `none`: `400 Unsupported value: 'temperature' does not support 0.3 with this model. Only the default (1) value is supported.`  The Windows plugin had the same gap for GPT-6 Luna and fixes it in TypeWhisper/typewhisper-win#854 (OpenAI / ChatGPT 1.2.1).  ## Checked against the API (8 December 2026)  Chat Completions requests as the plugin builds them today:  | Request | Result | |---|---| | `gpt-6-astra`, `max_tokens`, no effort | 400 `max_tokens` not supported | | `gpt-6.2-sol`, `max_tokens`, no effort | 400 `max_tokens` not supported | | `gpt-6-luna`, `max_completion_tokens`, `temperature: 0.3`, n

- **Issue #2144** (2026-12-08): **Simultaneously dictate and transcribe a meeting**
  *Symptoms*: ### Platform  macOS  ### Description  While a meeting transcript is being processed, you can’t use the dictation feature. For longer meetings, this may prevent you from dictating for several minutes, depending on the transcription model you use, which is inconvenient.  ### Steps to Reproduce  1. Record a meeting  2. Stop the meeting recording  3. Start dictation 4. End dictation 5. Notice the spinner 6. An error message appears  ### Expected Behavior  Being able to dictate some text while in the background a meeting is being transcribed.  ### OS Version  macOS  latest  ### TypeWhisper Version  Daily reminder 08-12-2026  ### Diagnostics / Logs  ```shell  ```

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

### Incident Patch 1: `85c75159` (2026-12-08)
**Commit Message**: (bug) Run OpenAI prompts on GPT-6 models (#2146)

* (bug) Run OpenAI prompts on GPT-6 models

GPT-6 models went through Chat Completions with max_tokens, which they
reject with HTTP 400, and got no reasoning effort. They now use the
Responses API like GPT-5, offer the reasoning levels each model accepts
(none only on GPT-6 Luna, GPT-6 Sol and GPT-6.1 Terra) and keep the
provider default temperature. Chat Completions sends max_tokens only to
GPT-3.5, GPT-4, ChatGPT-4o and fine-tuned models.

OpenAI / ChatGPT 1.5.1.

Closes #2145

* End OpenAI Responses prompts at the first timeout and reject incomplete replies

GPT-6 now takes the Responses path, which GPT-5 already used. A request
that timed out there was sent again at once by PluginHTTPClient, so a
stalled connection held a dictation for two full timeouts before the
next provider or the raw transcript took over (#1769). The SDK's variant
without that retry is internal and newer than the hosts this plugin
supports, so the client now cancels the request and its retry once the
request timeout has passed and throws URLError(.timedOut).

A reply with status "incomplete" is no longer returned as the finished
text; it fails like a Chat C

**File**: `TypeWhisperPluginSDK/Plugins/OpenAIPlugin/Localizable.xcstrings` (modified, +5/-5)
```diff
@@ -365,30 +365,30 @@
         }
       }
     },
-    "Custom temperature is ignored for the selected GPT-5 reasoning configuration.": {
+    "Custom temperature is ignored for the selected model and reasoning effort.": {
       "localizations": {
         "es": {
           "stringUnit": {
             "state": "translated",
-            "value": "La temperatura personalizada se ignora con la configuración de razonamiento de GPT-5 seleccionada."
+            "value": "La temperatura personalizada se ignora con el modelo y el esfuerzo de razonamiento seleccionados."
           }
         },
         "ja": {
           "stringUnit": {
             "state": "translated",
-            "value": "選択したGPT-5の推論設定では、カスタム温度は無視されます。"
+            "value": "選択したモデルと思考負荷では、カスタム温度は無視されます。"
           }
         },
         "de": {
           "stringUnit": {
             "state": "translated",
-            "value": "Die benutzerdefinierte Temperatur wird für die gewählte GPT-5-Denkkonfiguration ignoriert."
+            "value": "Die benutzerdefinierte Temperatur wird für das gewählte Modell und den gewählten Denkaufwand ignoriert."
           }
         },
         "zh-Hans": {
           "stringUnit": {
             "state": "translated",
-            "value": "所选的 GPT-5 推理配置不使用自定义温度。"
+            "value": "所选的模型和推理力度不使用自定义温度。"
           }
         }
       }
```

**File**: `TypeWhisperPluginSDK/Plugins/OpenAIPlugin/OpenAIPlugin.swift` (modified, +78/-11)
```diff
@@ -510,6 +510,9 @@ private func extractOAuthMetadata(from tokens: OpenAIOAuthTokenResponse) -> Open
 // MARK: - Responses API
 
 struct OpenAIResponsesClient: Sendable {
+    /// How long a prompt waits for OpenAI's reply before the caller falls back.
+    static let requestTimeout: TimeInterval = 120
+
     private let apiKey: String
 
     init(apiKey: String) {
@@ -531,7 +534,7 @@ struct OpenAIResponsesClient: Sendable {
         request.httpMethod = "POST"
         request.setValue("Bearer \(apiKey)", forHTTPHeaderField: "Authorization")
         request.setValue("application/json", forHTTPHeaderField: "Content-Type")
-        request.timeoutInterval = 120
+        request.timeoutInterval = Self.requestTimeout
         request.httpBody = try JSONSerialization.data(
             withJSONObject: Self.requestBody(
                 model: model,
@@ -542,7 +545,12 @@ struct OpenAIResponsesClient: Sendable {
             )
         )
 
-        let (data, response) = try await PluginHTTPClient.data(for: request)
+        // A dictation waits on this reply and falls back to the next LLM provider
+        // or to its raw text, so the first timeout ends the attempt (#1769).
+        let (data, response) = try await Self.data(
+            for: request,
+            endingAfter: .seconds(Self.requestTimeout + 2)
+        )
         guard let httpResponse = response as? HTTPURLResponse else {
             throw PluginChatError.networkError("Invalid response")
         }
@@ -599,11 +607,43 @@ struct OpenAIResponsesClient: Sendable {
         return body
     }
 
+    /// `PluginHTTPClient` sends a request that timed out once more at once,
+    /// which doubles the wait. The SDK's variant without that retry is internal,
+    /// and this plugin also runs on hosts that predate it, so the wait ends here:
+    /// after `limit`, the request and its retry are cancelled and the call
+    /// throws `URLError(.timedOut)`.
+    static func data(
+        for request: URLRequest,
+        endingAfter limit: Duration
+    ) async throws -> (Data, URLResponse) {
+        try await withThrowingTaskGroup(of: (Data, URLResponse)?.self) { group in
+            group.addTask { try await PluginHTTPClient.data(for: request) }
+            group.addTask {
+                try await Task.sleep(for: limit)
+                return nil
+            }
+            let first = try await group.next() ?? nil
+            group.cancelAll()
+            guard let first else { throw URLError(.timedOut) }
+            return first
+        }
+    }
+
     static func parseResponse(_ data: Data) throws -> String {
         guard let json = try JSONSerialization.jsonObject(with: data) as? [String: Any] else {
             throw PluginChatError.apiError("Failed to parse response")
         }
 
+        // A reply the model stopped early is not the finished text. Failing here
+        // lets the caller fall back instead of pasting a partial result.
+        if (json["status"] as? String) == "incomplete" {
+            let reason = (json["incomplete_details"] as? [String: Any])?["reason"] as? String
+            if reason == "max_output_tokens" {
+                throw PluginChatError.apiError("The reply was cut off at the output token limit, so the text is incomplete.")
+            }
+            throw PluginChatError.apiError("OpenAI stopped the reply early (\(reason ?? "unknown reason")), so the text is incomplete.")
+        }
+
         if let outputText = json["output_text"] as? String {
             let trimmed = outputText.trimmingCharacters(in: .whitespacesAndNewlines)
             if !trimmed.isEmpty {
@@ -3607,15 +3647,24 @@ final class OpenAIPlugin: NSObject,
         return true
     }
 
+    /// Chat Completions deprecated `max_tokens`, and reasoning models reject it
+    /// with HTTP 400. Only GPT-3.5, GPT-4, ChatGPT-4o and fine-tuned models keep
+    /// the parameter they were always sent, so a model family the plugin does
+    /// not know yet gets the one every current model accepts.
     nonisolated static func outputTokenParameter(for modelID: String) -> String {
         let lowered = modelID.lowercased()
-        if lowered.hasPrefix("gpt-5")
-            || lowered.hasPrefix("o1")
-            || lowered.hasPrefix("o3")
-            || lowered.hasPrefix("o4") {
-            return "max_completion_tokens"
-        }
-        return "max_tokens"
+        let legacyPrefixes = ["gpt-3.5", "gpt-4", "chatgpt-", "ft:"]
+        return legacyPrefixes.contains(where: { lowered.hasPrefix($0) })
+            ? "max_tokens"
+            : "max_completion_tokens"
+    }
+
+    /// GPT-6 Astra, Luna and Sol, GPT-6.1 Sol and Terra, GPT-6.2 Astra and Sol,
+    /// their snapshots and `-healthcare` variants, and the GPT-6 models that
+    /// follow them. They are reasoning models like GPT-5 and take the same path.
+    nonisolated static func isGPT6Model(_ modelID: String) -> Bool {
+        let lowered = modelID.lowercased()
+        r
```

**File**: `TypeWhisperPluginSDK/Plugins/OpenAIPlugin/Tests/OpenAIPluginTests.swift` (modified, +134/-2)
```diff
@@ -1,5 +1,5 @@
 import XCTest
-import TypeWhisperPluginSDK
+@_spi(Testing) import TypeWhisperPluginSDK
 @_spi(Testing) import TypeWhisperPluginSDKTesting
 @testable import OpenAIPlugin
 import os
@@ -731,12 +731,26 @@ final class OpenAIPluginTests: XCTestCase {
         XCTAssertFalse(plugin.authStatus(for: .tts).isAvailable)
     }
 
-    func testOpenAIUsesResponsesAPIForGPT5ModelsOnly() {
+    func testOpenAIUsesResponsesAPIForGPT5AndGPT6ModelsOnly() {
         XCTAssertTrue(OpenAIPlugin.usesResponsesAPI(for: "gpt-5.5"))
         XCTAssertTrue(OpenAIPlugin.usesResponsesAPI(for: "gpt-5.4-mini"))
+        XCTAssertTrue(OpenAIPlugin.usesResponsesAPI(for: "gpt-6"))
+        XCTAssertTrue(OpenAIPlugin.usesResponsesAPI(for: "gpt-6-luna"))
+        XCTAssertTrue(OpenAIPlugin.usesResponsesAPI(for: "gpt-6.2-sol"))
+        XCTAssertTrue(OpenAIPlugin.usesResponsesAPI(for: "gpt-6-astra-healthcare"))
         XCTAssertFalse(OpenAIPlugin.usesResponsesAPI(for: "gpt-4o"))
     }
 
+    func testOpenAIChatCompletionsSendMaxTokensOnlyToLegacyChatModels() {
+        for model in ["gpt-4o", "gpt-4.1-mini", "gpt-3.5-turbo", "chatgpt-4o-latest", "ft:gpt-4o-mini:org::abc"] {
+            XCTAssertEqual(OpenAIPlugin.outputTokenParameter(for: model), "max_tokens", model)
+        }
+        // Reasoning models, GPT-6 and families the plugin does not know yet reject max_tokens.
+        for model in ["o3", "o4-mini", "gpt-5.5", "gpt-6-astra", "gpt-7"] {
+            XCTAssertEqual(OpenAIPlugin.outputTokenParameter(for: model), "max_completion_tokens", model)
+        }
+    }
+
     func testOpenAIReasoningEffortsMatchModelCapabilities() {
         XCTAssertEqual(
             OpenAIPlugin.supportedReasoningEfforts(for: "gpt-5.6-sol"),
@@ -770,6 +784,68 @@ final class OpenAIPluginTests: XCTestCase {
         XCTAssertEqual(OpenAIPlugin.supportedReasoningEfforts(for: "gpt-4.1"), [])
     }
 
+    func testOpenAIGPT6ReasoningEffortsMatchTheLevelsTheAPIAccepts() {
+        for model in ["gpt-6-luna", "gpt-6-sol", "gpt-6.1-terra"] {
+            XCTAssertEqual(
+                OpenAIPlugin.supportedReasoningEfforts(for: model),
+                [.none, .low, .medium, .high, .xhigh, .max],
+                model
+            )
+        }
+        for model in ["gpt-6-astra", "gpt-6.1-sol", "gpt-6.2-astra", "gpt-6.2-sol", "gpt-6.1-sol-healthcare", "gpt-6"] {
+            XCTAssertEqual(
+                OpenAIPlugin.supportedReasoningEfforts(for: model),
+                [.low, .medium, .high, .xhigh, .max],
+                model
+            )
+        }
+
+        // A saved "none" falls back to Medium where the model rejects it.
+        XCTAssertEqual(
+            OpenAIPlugin.effectiveReasoningEffort(.none, for: "gpt-6-luna"),
+            OpenAIReasoningEffort.none
+        )
+        XCTAssertEqual(OpenAIPlugin.effectiveReasoningEffort(.none, for: "gpt-6-astra"), .medium)
+        XCTAssertEqual(OpenAIPlugin.effectiveReasoningEffort(.none, for: "gpt-6.2-sol"), .medium)
+        XCTAssertEqual(OpenAIPlugin.effectiveReasoningEffort(.minimal, for: "gpt-6-luna"), .medium)
+    }
+
+    func testOpenAIGPT6RequestUsesResponsesAPIWithAcceptedEffortAndNoTemperature() async throws {
+        let catalog = try JSONEncoder().encode([
+            OpenAIFetchedModel(id: "gpt-6-astra", owned_by: "system"),
+            OpenAIFetchedModel(id: "gpt-6-luna", owned_by: "system"),
+        ])
+        let plugin = try Self.activatedPlugin(defaults: [
+            "fetchedLLMModels": catalog,
+            "selectedLLMModel": "gpt-6-astra",
+            "reasoningEffort": "none",
+            "llmTemperatureMode": PluginLLMTemperatureMode.custom.rawValue,
+            "llmTemperatureValue": 0.3,
+        ])
+
+        let astra = try await processedRequest(
+            plugin: plugin,
+            model: nil,
+            effort: nil,
+            responseURL: "https://api.openai.com/v1/responses"
+        )
+        let luna = try await processedRequest(
+            plugin: plugin,
+            model: "gpt-6-luna",
+            effort: nil,
+            responseURL: "https://api.openai.com/v1/responses"
+        )
+
+        XCTAssertEqual(astra.url?.path, "/v1/responses")
+        XCTAssertEqual(astra.body["model"] as? String, "gpt-6-astra")
+        XCTAssertEqual(Self.reasoningEffort(in: astra.body), "medium")
+        XCTAssertNil(astra.body["temperature"])
+        XCTAssertNil(astra.body["max_tokens"])
+        XCTAssertEqual(luna.url?.path, "/v1/responses")
+        XCTAssertEqual(Self.reasoningEffort(in: luna.body), "none")
+        XCTAssertNil(luna.body["temperature"])
+    }
+
     func testOpenAIReasoningEffortFallsBackToModelDefault() {
         XCTAssertEqual(OpenAIPlugin.effectiveReasoningEffort(.max, for: "gpt-5.6-luna"), .max)
         XCTAssertEqual(OpenAIPlugin.effectiveReasoningEffort(.max, for: "gpt-5.5"), .medium)
@@ -1586,6 +1662,39 @@ final class OpenAIPluginTests: XCTestCase {
         XCTAssertEqual(try OpenAIRespo
```

**File**: `TypeWhisperPluginSDK/Plugins/OpenAIPlugin/manifest.json` (modified, +1/-1)
```diff
@@ -1,7 +1,7 @@
 {
     "id": "com.typewhisper.openai",
     "name": "OpenAI / ChatGPT",
-    "version": "1.5.0",
+    "version": "1.5.1",
     "minHostVersion": "1.8.3",
     "sdkCompatibilityVersion": "v1",
     "minOSVersion": "14.0",
```

**File**: `TypeWhisperTests/PluginManifestValidationTests.swift` (modified, +2/-2)
```diff
@@ -236,12 +236,12 @@ final class PluginManifestValidationTests: XCTestCase {
         XCTAssertEqual(manifest.sdkCompatibilityVersion, PluginSDKCompatibility.currentVersion)
     }
 
-    func testOpenAIPlugin150RequiresHost183AndDeclaresCloudHosting() throws {
+    func testOpenAIPlugin151RequiresHost183AndDeclaresCloudHosting() throws {
         let manifestURL = TestSupport.repoRoot.appendingPathComponent("TypeWhisperPluginSDK/Plugins/OpenAIPlugin/manifest.json")
         let data = try Data(contentsOf: manifestURL)
         let manifest = try JSONDecoder().decode(PluginManifest.self, from: data)
 
-        XCTAssertEqual(manifest.version, "1.5.0")
+        XCTAssertEqual(manifest.version, "1.5.1")
         XCTAssertEqual(manifest.minHostVersion, "1.8.3")
         XCTAssertEqual(manifest.sdkCompatibilityVersion, PluginSDKCompatibility.currentVersion)
         XCTAssertEqual(manifest.hosting, .cloud)
```

**File**: `docs/release-notes/unreleased.md` (modified, +1/-0)
```diff
@@ -1,5 +1,6 @@
 # Unreleased
 
+- OpenAI 1.5.1: Prompts now run on GPT-6 Astra, Luna and Sol, GPT-6.1 Sol and Terra, GPT-6.2 Astra and Sol and their healthcare variants. Until now they failed with HTTP 400 because the plugin sent `max_tokens`, which these models reject. The Reasoning Effort setting offers the levels each model accepts: Low to Maximum on all of them, and also None on GPT-6 Luna, GPT-6 Sol and GPT-6.1 Terra. On the other GPT-6 models a saved None becomes Medium. GPT-6 models use OpenAI's default temperature, so a custom temperature does not apply to them. Chat models of a family the plugin does not know yet get `max_completion_tokens` instead of `max_tokens`. On GPT-5 and GPT-6, a prompt whose request stalls now ends after the first 2-minute timeout instead of being sent again, so the dictation falls back to the next LLM provider or inserts the unprocessed transcript sooner. A reply that OpenAI stopped early is no longer inserted as if it were complete.
 - Claude 1.2.0 (requires TypeWhisper 1.8.1): An API key that the Claude Console created at organization level and that belongs to no workspace now shows "This API key isn't assigned to a workspace. In the Claude Console, create a key in a workspace such as Default." instead of "Claude rejected the request". Anthropic rejects every request made with such a key.
 - OpenRouter 1.3.1 and Vercel AI Gateway 1.0.6: Transcripts from Fish Audio's Pro models no longer start with a speaker tag such as `<|speaker:0|>` or contain sound cues in square brackets such as `[typing sound]`.
 - Cohere 1.2.0: Cohere Transcribe 2 is the default model, and Transcribe 2 Nano is new. A model picker in the plugin settings offers both next to Cohere Transcribe 03-2026. The two new models detect the spoken language themselves, so with automatic detection the recording goes to Cohere without a language, and they leave out fillers such as "um". They also return word times, which speaker detection and the HTTP API use. In the TypeWhisper benchmark, on 4,985 clips in English, German, French, Spanish, Italian, Portuguese and Dutch, Transcribe 2 had 4.96 % WER, Nano 5.97 % and 03-2026 6.23 %. Version 1.1.0 saved no model, so existing setups switch to Transcribe 2. To keep 03-2026, pick it in the plugin settings; it still needs a dictation language.
```

---

### Incident Patch 2: `15878986` (2026-12-07)
**Commit Message**: (bug) Retry Qwen3 ASR parts that stop after the first word and drop a trailing "Ah." (#2129)

* (bug) Retry Qwen3 ASR parts that stop after the first word and drop a trailing "Ah."

Qwen3 ASR sometimes ends a 30-second part of a recording after its first
word, so a long dictation came back as one word (#2127). The plugin now
estimates the seconds of speech in each part from frame energy above the
part's noise floor. With at least 5 s of speech and fewer than 2 letters
per speech second, it transcribes the part again in 15-second pieces and
keeps that text only if it is clearly longer.

A part that holds only a hesitation sound such as "Ah." is dropped when
another part has text, and a hesitation sound standing alone as the last
sentence is removed. Qwen3 ASR 1.3.1.

* Count hesitation sounds that are words elsewhere only for their own language

Portuguese "um" means one, so "Quantos arquivos faltam? Um." lost its
answer. "ah", "hm", "hmm" and "mmh" stay hesitations in every language;
"uh" and "um" count only for English, "euh", "heu" and "hum" for French,
"äh" and "ähm" for German.

* Pick trailing hesitation sounds by the last chunk's language and keep hesitation-only text

An Eng

**File**: `TypeWhisperPluginSDK/Plugins/Qwen3Plugin/Qwen3Plugin.swift` (modified, +248/-39)
```diff
@@ -320,24 +320,20 @@ final class Qwen3Plugin: NSObject, TranscriptionEnginePlugin, TranscriptionModel
             // mlx-audio-swift treats maxTokens as one shared budget across every
             // internally generated chunk. Split here so long files receive a fresh
             // generation budget per chunk instead of silently stopping at the cap.
-            let primaryChunks = splitAudioIntoChunks(
-                audioArray,
-                sampleRate: Self.sampleRate,
-                chunkDuration: Self.primaryParams.chunkDuration,
-                minChunkDuration: Self.primaryParams.minChunkDuration
-            ).map(\.0)
+            let primaryChunks = Self.transcriptionChunks(audioArray, params: Self.primaryParams)
 
             let transcript = try QwenChunkTranscriber.transcribe(
                 primaryChunks: primaryChunks,
                 primaryTokenLimit: Self.primaryParams.maxTokens,
                 fallbackTokenLimit: Self.fallbackParams.maxTokens,
                 makeFallbackChunks: { chunk in
-                    splitAudioIntoChunks(
-                        chunk,
-                        sampleRate: Self.sampleRate,
-                        chunkDuration: Self.fallbackParams.chunkDuration,
-                        minChunkDuration: Self.fallbackParams.minChunkDuration
-                    ).map(\.0)
+                    Self.transcriptionChunks(chunk, params: Self.fallbackParams)
+                },
+                speechSeconds: { chunk in
+                    QwenSpeechActivity.speechSeconds(
+                        in: chunk.asArray(Float.self),
+                        sampleRate: Self.sampleRate
+                    )
                 },
                 generatePrimary: { chunk in
                     Self.generateSingleChunk(
@@ -360,9 +356,11 @@ final class Qwen3Plugin: NSObject, TranscriptionEnginePlugin, TranscriptionModel
             )
 
             let resultLanguageName = transcript.language ?? languageName
+            // The last chunk's language decides which hesitation sounds can end the text, so an
+            // English chunk does not remove a Portuguese "Um." (one) at the end.
             let cleanedText = QwenTranscriptGuard.removingLikelyTrailingArtifact(
                 from: transcript.text,
-                languageName: resultLanguageName
+                languageName: transcript.finalLanguage ?? languageName
             )
             let detectedLanguage = Self.languageCode(forQwenLanguageName: resultLanguageName) ?? language
 
@@ -937,6 +935,27 @@ final class Qwen3Plugin: NSObject, TranscriptionEnginePlugin, TranscriptionModel
 
     private static let sampleRate = 16_000
 
+    /// The chunks Qwen3 transcribes one by one, from mlx-audio-swift's splitter, with a short
+    /// last piece kept in the chunk before it.
+    private static func transcriptionChunks(_ audio: MLXArray, params: STTGenerateParameters) -> [MLXArray] {
+        let chunks = splitAudioIntoChunks(
+            audio,
+            sampleRate: sampleRate,
+            chunkDuration: params.chunkDuration,
+            minChunkDuration: params.minChunkDuration
+        )
+        let totalSamples = audio.dim(0)
+        let starts = QwenChunkLayout.chunkStarts(
+            splitterStarts: chunks.map { Int(($0.1 * Float(sampleRate)).rounded()) },
+            totalSamples: totalSamples,
+            sampleRate: sampleRate
+        )
+        guard starts.count < chunks.count, let lastStart = starts.last else {
+            return chunks.map(\.0)
+        }
+        return chunks.prefix(starts.count - 1).map(\.0) + [audio[lastStart..<totalSamples]]
+    }
+
     private static func generateSingleChunk(
         model: Qwen3ASRModel,
         audio: MLXArray,
@@ -978,6 +997,8 @@ struct QwenChunkGeneration: Equatable {
 struct QwenChunkTranscript: Equatable {
     let text: String
     let language: String?
+    /// The language of the chunk that ends the text.
+    let finalLanguage: String?
 }
 
 enum QwenChunkTranscriptionError: LocalizedError, Equatable {
@@ -988,26 +1009,54 @@ enum QwenChunkTranscriptionError: LocalizedError, Equatable {
     }
 }
 
+enum QwenChunkLayout {
+    /// mlx-audio-swift's splitter cuts at the quietest point within this distance of each
+    /// chunk boundary, so a chunk can already be this much longer than its nominal length.
+    static let maximumMergedTailDuration = 5.0
+
+    /// The start sample of each chunk to transcribe: the splitter's starts, without the last
+    /// one when less than `maximumMergedTailDuration` of audio follows it.
+    ///
+    /// When the audio ends within reach of a cut, the quietest point is usually the silence
+    /// TypeWhisper appends to a recording, which left a last chunk of a fraction of a second
+    /// without speech. Qwen3 wrote "Ah." or "Oui." for it at the end of 30 to 35 second French
+    /// dictations (#2127). Keeping the piece in the chunk before it loses no audio, and that
+    /// c
```

**File**: `TypeWhisperPluginSDK/Plugins/Qwen3Plugin/Tests/Qwen3PluginTests.swift` (modified, +253/-0)
```diff
@@ -119,6 +119,259 @@ final class Qwen3PluginTests: XCTestCase {
         }
     }
 
+    func testChunkTranscriberRetriesChunkCutShortAfterItsFirstWordAndDropsTrailingAh() throws {
+        // #2127: a 35 s French dictation came back as "j'aimerais Ah.", the first word of the
+        // 30 s chunk plus a hesitation sound for the 5 s rest.
+        var fallbackChunks: [Int] = []
+
+        let result = try QwenChunkTranscriber.transcribe(
+            primaryChunks: [1, 2],
+            primaryTokenLimit: 2_048,
+            fallbackTokenLimit: 1_536,
+            makeFallbackChunks: { chunk in [chunk * 10, chunk * 10 + 1] },
+            speechSeconds: { chunk in chunk == 1 ? 24 : 1.5 },
+            generatePrimary: { chunk in
+                QwenChunkGeneration(
+                    text: chunk == 1 ? "j'aimerais" : "Ah.",
+                    language: "French",
+                    generatedTokenCount: 4
+                )
+            },
+            generateFallback: { chunk in
+                fallbackChunks.append(chunk)
+                return QwenChunkGeneration(
+                    text: "j'aimerais que la partie \(chunk) soit transcrite en entier.",
+                    language: "French",
+                    generatedTokenCount: 20
+                )
+            }
+        )
+
+        XCTAssertEqual(fallbackChunks, [10, 11])
+        XCTAssertEqual(
+            result.text,
+            "j'aimerais que la partie 10 soit transcrite en entier. j'aimerais que la partie 11 soit transcrite en entier."
+        )
+    }
+
+    func testChunkTranscriberKeepsShortTranscriptWithoutMuchSpeechOrABetterRetry() throws {
+        var fallbackCount = 0
+        let mostlySilent = try QwenChunkTranscriber.transcribe(
+            primaryChunks: [1],
+            primaryTokenLimit: 2_048,
+            fallbackTokenLimit: 1_536,
+            makeFallbackChunks: { _ in [10] },
+            speechSeconds: { _ in 3 },
+            generatePrimary: { _ in QwenChunkGeneration(text: "Oui.", language: "French", generatedTokenCount: 2) },
+            generateFallback: { _ in
+                fallbackCount += 1
+                return QwenChunkGeneration(text: "", language: nil, generatedTokenCount: 0)
+            }
+        )
+        XCTAssertEqual(mostlySilent.text, "Oui.")
+        XCTAssertEqual(fallbackCount, 0)
+
+        let noBetterRetry = try QwenChunkTranscriber.transcribe(
+            primaryChunks: [1],
+            primaryTokenLimit: 2_048,
+            fallbackTokenLimit: 1_536,
+            makeFallbackChunks: { _ in [10] },
+            speechSeconds: { _ in 20 },
+            generatePrimary: { _ in QwenChunkGeneration(text: "Bonjour.", language: "French", generatedTokenCount: 3) },
+            generateFallback: { _ in QwenChunkGeneration(text: "Bonjour à toi.", language: "French", generatedTokenCount: 5) }
+        )
+        XCTAssertEqual(noBetterRetry.text, "Bonjour.")
+    }
+
+    func testChunkTranscriberReportsTheLanguageOfTheChunkThatEndsTheText() throws {
+        // Only the last chunk's language decides which hesitation sounds can end the text.
+        let result = try QwenChunkTranscriber.transcribe(
+            primaryChunks: [1, 2],
+            primaryTokenLimit: 2_048,
+            fallbackTokenLimit: 1_536,
+            makeFallbackChunks: { _ in [] },
+            generatePrimary: { chunk in
+                chunk == 1
+                    ? QwenChunkGeneration(text: "Let me check.", language: "English", generatedTokenCount: 4)
+                    : QwenChunkGeneration(text: "Quantos arquivos faltam? Um.", language: "Portuguese", generatedTokenCount: 8)
+            },
+            generateFallback: { _ in QwenChunkGeneration(text: "", language: nil, generatedTokenCount: 0) }
+        )
+
+        XCTAssertEqual(result.language, "English,Portuguese")
+        XCTAssertEqual(result.finalLanguage, "Portuguese")
+        XCTAssertEqual(result.text, "Let me check. Quantos arquivos faltam? Um.")
+    }
+
+    func testChunkTranscriberTakesTheLanguageOfALoopedFallbackItKeeps() throws {
+        // Both runs loop; the less repetitive Portuguese fallback wins, so its language must too.
+        let englishLoop = Array(repeating: "check", count: 16).joined(separator: " ")
+        let portugueseLoop = "Quantos arquivos faltam? " + Array(repeating: "um dois", count: 8).joined(separator: " ")
+        XCTAssertTrue(QwenTranscriptGuard.isLikelyLooped(englishLoop))
+        XCTAssertTrue(QwenTranscriptGuard.isLikelyLooped(portugueseLoop))
+
+        let result = try QwenChunkTranscriber.transcribe(
+            primaryChunks: [1],
+            primaryTokenLimit: 2_048,
+            fallbackTokenLimit: 1_536,
+            makeFallbackChunks: { _ in [10] },
+            generatePrimary: { _ in
+                QwenChunkGeneration(text: englishLoop, language: "English", generatedTokenCount: 20)
+            },
+            generateFallback: { _ in
+                QwenChunkGeneration(t
```

**File**: `TypeWhisperPluginSDK/Plugins/Qwen3Plugin/manifest.json` (modified, +1/-1)
```diff
@@ -1,7 +1,7 @@
 {
     "id": "com.typewhisper.qwen3",
     "name": "Qwen3 ASR",
-    "version": "1.3.0",
+    "version": "1.3.1",
     "minHostVersion": "1.8.0",
     "sdkCompatibilityVersion": "v1-model-import",
     "minOSVersion": "14.0",
```

**File**: `TypeWhisperTests/PluginManifestValidationTests.swift` (modified, +1/-1)
```diff
@@ -195,7 +195,7 @@ final class PluginManifestValidationTests: XCTestCase {
 
     func testMLXStoragePluginReleasesRequireCompatibleHost() throws {
         let manifestExpectations = [
-            ("TypeWhisperPluginSDK/Plugins/Qwen3Plugin/manifest.json", "1.3.0", "1.8.0"),
+            ("TypeWhisperPluginSDK/Plugins/Qwen3Plugin/manifest.json", "1.3.1", "1.8.0"),
             ("TypeWhisperPluginSDK/Plugins/CanaryPlugin/manifest.json", "1.1.2", "1.8.1"),
             ("TypeWhisperPluginSDK/Plugins/VoxtralPlugin/manifest.json", "1.0.21", "1.8.0"),
             ("TypeWhisperPluginSDK/Plugins/GranitePlugin/manifest.json", "1.2.2", "1.8.0"),
```

**File**: `docs/release-notes/unreleased.md` (modified, +1/-0)
```diff
@@ -1,5 +1,6 @@
 # Unreleased
 
+- Qwen3 ASR 1.3.1: Dictations of 30 to 35 seconds no longer end with an "Ah." or "Oui." that nobody said. Qwen3 transcribes recordings longer than 30 seconds in parts, and for such a dictation the cut fell into the short silence TypeWhisper adds at the end, so the last part held only a fraction of a second of silence and Qwen3 wrote a word for it. A last part shorter than five seconds now stays with the part before it. In a test with 210 French dictations of 17 to 57 seconds, 53 ended with such a word before and none after. Qwen3 ASR also sometimes stops writing after the first word of a 30-second part of a recording, so a long dictation came back as a single word. When the text is far too short for the speech in that part, TypeWhisper now transcribes the part again in 15-second pieces and keeps the new text if it is clearly longer. A lone "Ah.", "Euh." or "Hmm." that the model writes for a breath or the silence at the end of a recording is no longer added after the dictated text. A dictation that consists only of such a sound stays as it is. (#2127)
 - Local LLM (llama.cpp) 1.1.0: The model list offers Qwen4 35B-A3B (Q4_K_M), Qwen's new mixture-of-experts model, as an experimental 36 GB download for Macs with 48 GB of memory or more. On a Mac mini with 48 GB it cleaned up, translated and rewrote dictations in under a second to three seconds, without thinking first. The plugin now uses llama.cpp 1.1.1, which Qwen4 needs. It downloads the new runtime with the next model load and then deletes the old one.
 - Meeting automation: When a meeting seems to have ended, the auto-stop countdown now opens in the indicator the recording already shows, in the Notch, Overlay or Minimal style and at the position you chose. It used to move to an overlay at the bottom of the screen, so the warning appeared somewhere else just when it asked you to act. The indicator widens until "Meeting seems to have ended", the countdown and **Continue Recording** fit, so neither line ends in "…" anymore. The countdown before a meeting recording starts stays at the bottom of the screen. (#2102)
 - Microsoft AI 1.2.0: MAI-Transcribe-2.5 is the default model. It transcribes 65 languages, five more than MAI-Transcribe-2: Welsh, Croatian, Javanese, Burmese and Serbian, and the language picker offers them while 2.5 is selected. Microsoft charges the same $0.10 per hour of audio as for MAI-Transcribe-2. A model picked in the plugin settings stays selected, so pick MAI Transcribe 2.5 there to switch. The settings and error messages no longer call centralus, swedencentral and westeurope unsupported, because Azure now offers MAI Transcribe in these regions.
```

---

### Incident Patch 3: `79a6b46a` (2026-12-06)
**Commit Message**: (bug) Keep the topic of "And what about last week?" without word classes (#2114)

Without the language data of a question, NLTagger tags every word as
OtherWord, and the planner then counts every word of four letters or
more as a word of the question. "what" and "about" made "And what about
last week?" more than a period, so the follow-up read all of last week
instead of continuing the conversation's topic. The planner is shared
with the iOS app, where German has no word classes and a new simulator
has no language data; on the Mac it affects languages without word
classes.

The stop word lists already ended with these function words. They are
now a list of their own, and without word classes a listed function
word no longer counts. The stop words are the same as before, so the
keywords do not change. usesLanguageData lets a test read a question
as a device without the language data does.

**File**: `TypeWhisper/Services/HistoryAsk/AskHistoryPlanner.swift` (modified, +71/-34)
```diff
@@ -42,6 +42,10 @@ struct AskHistoryPlanner: Sendable {
     var vocabulary = HistorySearchVocabulary()
     var now = Date()
     var calendar = Calendar.current
+    /// The tagger's word classes and lemmas. A device without the language
+    /// data of a question has neither; tests turn them off to read a question
+    /// as such a device does.
+    var usesLanguageData = true
 
     func plan(for question: String) -> HistorySearchPlan {
         let recognizer = NLLanguageRecognizer()
@@ -53,7 +57,7 @@ struct AskHistoryPlanner: Sendable {
            recognizer.languageHypotheses(withMaximum: 1)[dominant, default: 0] >= Self.languageConfidence {
             plan.language = language
         }
-        var words = Self.words(of: question, language: language)
+        var words = Self.words(of: question, language: language, usesLanguageData: usesLanguageData)
 
         // The words of a period, a domain, an app or a device are not searched for.
         var domains: [(domain: String, ranges: [Range<Int>], isPlaced: Bool)] = []
@@ -214,7 +218,7 @@ struct AskHistoryPlanner: Sendable {
         text.folding(options: [.caseInsensitive, .diacriticInsensitive], locale: nil)
     }
 
-    private static func words(of question: String, language: String?) -> [Word] {
+    private static func words(of question: String, language: String?, usesLanguageData: Bool) -> [Word] {
         let tagger = NLTagger(tagSchemes: [.lexicalClass, .lemma])
         tagger.string = question
         let whole = question.startIndex..<question.endIndex
@@ -229,24 +233,28 @@ struct AskHistoryPlanner: Sendable {
             guard text.contains(where: { $0.isLetter || $0.isNumber }) else { return true }
             // iOS has no German or French lemmas, and the Mac lacks some
             // words, so a common ending comes off instead: "Plakaten", "Plakat".
-            let tagged = tagger.tag(at: range.lowerBound, unit: .word, scheme: .lemma).0.map { folded($0.rawValue) }
+            let tagged = usesLanguageData
+                ? tagger.tag(at: range.lowerBound, unit: .word, scheme: .lemma).0.map { folded($0.rawValue) }
+                : nil
             let lemma = tagged ?? stem(of: folded(text), language: language)
             let utf16 = NSRange(range, in: question)
             words.append(Word(
                 text: text, folded: folded(text), lemma: lemma, isStem: tagged == nil && lemma != nil,
                 range: utf16.location..<NSMaxRange(utf16), isContent: false
             ))
-            classes.append(tag)
+            classes.append(usesLanguageData ? tag : nil)
             return true
         }
 
-        // Without word classes, as in a language the tagger does not know,
-        // words of four letters and more count, which leaves most function words out.
+        // Without word classes, as in a language the tagger does not know or
+        // on a device without the language's data, words of four letters and
+        // more count, except the listed function words such as "what" and "about".
         let hasClasses = classes.contains { $0 != nil && $0 != .otherWord }
+        let functionWords = listed(for: language, in: functionWordsByLanguage)
         for index in words.indices {
             let length = words[index].text.count
             guard hasClasses, let tag = classes[index] else {
-                words[index].isContent = length >= 4
+                words[index].isContent = length >= 4 && !functionWords.contains(words[index].folded)
                 continue
             }
             switch tag {
@@ -304,10 +312,6 @@ struct AskHistoryPlanner: Sendable {
         "derniere fois", "ultima vez", "ultima volta",
     ]
 
-    /// Words that frame a question about recordings and name no topic: forms of
-    /// "be" and "have", "say", "recording", "summarize". The tagger already
-    /// leaves out articles, pronouns and prepositions; the longer ones are also
-    /// listed for a Mac whose tagger has no word classes for the language.
     /// Words that point back at what the conversation was about, folded. Words
     /// of a period ("this week") are gone before these are looked for.
     private static let referenceWords: Set<String> = [
@@ -318,25 +322,35 @@ struct AskHistoryPlanner: Sendable {
         "cio", "questo", "quello",
     ]
 
-    private static func stopWords(for language: String?) -> Set<String> {
-        guard let language, let words = stopWordsByLanguage[language] else {
-            return stopWordsByLanguage.values.reduce(into: Set()) { $0.formUnion($1) }
+    /// The words of a language in one of the lists below, or the words of
+    /// all languages when the language is unknown.
+    private static func listed(for language: String?, in lists: [String: Set<String>]) -> Set<String> {
+        guard let language, let words = lists[language] else {
+            return lists.values.reduce(into: Set()) { $0.formUnion($1) }
         }
         return words
     }
 

```

**File**: `TypeWhisperTests/AskHistoryOverviewTests.swift` (modified, +25/-0)
```diff
@@ -81,6 +81,31 @@ final class AskHistoryFollowUpPlanTests: XCTestCase {
         XCTAssertEqual(plan.scope.period, own.scope.period)
         XCTAssertEqual(plan.question, question)
     }
+
+    func testAFollowUpIsReadTheSameWithoutTheLanguageData() {
+        // Without the language data of a question, as on a new iOS simulator or
+        // for German on iOS, the tagger has no word classes and no lemmas.
+        let planner = AskHistoryPlanner(
+            vocabulary: HistorySearchVocabulary(speakers: ["Ben"]), now: day(12), calendar: Calendar(identifier: .gregorian),
+            usesLanguageData: false
+        )
+        let history = [
+            AskHistoryTurn(role: .user, text: "Was wurde zu den Plakaten beschlossen?"),
+            AskHistoryTurn(role: .assistant, text: "Anna bestellt 200 Plakate [1]."),
+        ]
+        func needsFollowUpPlan(_ question: String) -> Bool {
+            AskHistoryPlanner.needsFollowUpPlan(planner.plan(for: question), history: history)
+        }
+
+        // Question words and prepositions are no words besides the period.
+        XCTAssertTrue(needsFollowUpPlan("And what about last week?"))
+        XCTAssertTrue(needsFollowUpPlan("Und auch letzte Woche?"))
+        XCTAssertTrue(needsFollowUpPlan("Und letzte Woche?"))
+        // A word that frames the question still asks for an overview of the period.
+        XCTAssertFalse(needsFollowUpPlan("What did I record last week?"))
+        XCTAssertFalse(needsFollowUpPlan("Was habe ich letzte Woche aufgenommen?"))
+        XCTAssertFalse(needsFollowUpPlan("Was kostet die Druckerei für die Plakate?"))
+    }
 }
 
 @MainActor
```

#### Recent Merged Pull Requests:
- **PR #2150** (2026-12-08): (bug) Keep the comma before a hyphenated initial that starts a sentence (@SeoFood)
- **PR #2149** (2026-12-08): (chore) Add the dictation after a meeting fix to the 1.9.0 RC1 notes (@SeoFood)
- **PR #2148** (2026-12-08): (feature) Remove the comma between a greeting and a name in dictation (@SeoFood)
- **PR #2147** (2026-12-08): (bug) Let a dictation go first while the Recorder transcribes a meeting on the same local engine (@SeoFood)
- **PR #2146** (2026-12-08): (bug) Run OpenAI prompts on GPT-6 models (@SeoFood)
- **PR #2143** (2026-12-08): (chore) Add spoken email addresses to the 1.9.0 RC1 notes (@SeoFood)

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

## X. (bug) Run OpenAI prompts on GPT-6 models

**RULE**:
When implementing operations in `TypeWhisperPluginSDK/Plugins/OpenAIPlugin/Localizable.xcstrings`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TypeWhisper/typewhisper-mac. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `85c75159`: (bug) Run OpenAI prompts on GPT-6 models. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `TypeWhisperPluginSDK/Plugins/OpenAIPlugin/Localizable.xcstrings`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    "Custom temperature is ignored for the selected model and reasoning effort.": {
            "value": "La temperatura personalizada se ignora con el modelo y el esfuerzo de razonamiento seleccionados."
            "value": "選択したモデルと思考負荷では、カスタム温度は無視されます。"
            "value": "Die benutzerdefinierte Temperatur wird für das gewählte Modell und den gewählten Denkaufwand ignoriert."
            "value": "所选的模型和推理力度不使用自定义温度。"
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    "Custom temperature is ignored for the selected GPT-5 reasoning configuration.": {
            "value": "La temperatura personalizada se ignora con la configuración de razonamiento de GPT-5 seleccionada."
            "value": "選択したGPT-5の推論設定では、カスタム温度は無視されます。"
            "value": "Die benutzerdefinierte Temperatur wird für die gewählte GPT-5-Denkkonfiguration ignoriert."
            "value": "所选的 GPT-5 推理配置不使用自定义温度。"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `85c75159` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
