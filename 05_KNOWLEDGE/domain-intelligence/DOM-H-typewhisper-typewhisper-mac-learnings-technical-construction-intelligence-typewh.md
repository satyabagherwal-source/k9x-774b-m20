# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: typewhisper-typewhisper-mac-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "typewhisper-typewhisper-mac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T00:14:26.867Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-typewhisper-typewhisper-mac-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typewhisper-typewhisper-mac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T00:14:26.867Z`  
> **Learning ID**: `LEARN-EVO-typewhisper-typewhisper-mac-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), F (Design Intelligence), B (Product Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from typewhisper-typewhisper-mac-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/typewhisper-typewhisper-mac-learnings.md`  
> **Source**: github ([https://github.com/TypeWhisper/typewhisper-mac](https://github.com/TypeWhisper/typewhisper-mac))  
> **Source Version**: `a3afa010`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T00:14:11.734Z  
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
> **Harvest Timestamp**: 2026-12-06T00:14:11.727Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `TypeWhisper/typewhisper-mac`
- **Description**: Local speech-to-text for macOS  on-device AI, fully private, optional cloud
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1960 stars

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
- **Issue #2108** (2026-12-05): **Clipboard stays overwritten for ~1.5s after synthetic paste in terminals (double-paste on user Cmd+V)**
  *Symptoms*: ### Platform  macOS  ### Description  With **Preserve Clipboard** enabled, dictating into a terminal (e.g. Ghostty `com.mitchellh.ghostty`) writes the dictation to `NSPasteboard.general`, sends synthetic `Cmd+V`, and puts the dictated text on screen. However, TypeWhisper keeps holding the dictated text on the clipboard for **~1.54 s** (`1,426–1,726 ms`, `n=60` in Ghostty) after `Cmd+V` lands.  When I see the dictated text appear and immediately hit `Cmd+V` to paste whatever I had copied beforehand, TypeWhisper hasn't restored my clipboard yet — so `Cmd+V` **pastes the dictated text a second time**.  ### Why it holds the clipboard for ~1.54 s  1. **Double-wait in [`schedulePendingClipboardRestore`](https://github.com/TypeWhisper/typewhisper-mac/blob/5ec36df5/TypeWhisper/Services/TextInsertionService.swift#L1176-L1192):**    PR #678 intentionally uses `terminalPasteFallbackRestoreDelay` (`900 ms`) for terminals (over `verifiedRestoreGraceDelay = 150 ms`) to prevent #677's premature-restore race when AX changes before the terminal reads `NSPasteboard`.    However, `schedulePendingClipboardRestore` awaits `verification.value` first (`~529 ms` median in Ghostty; `min 499.6 ms`, `max 570.1 ms`), then sleeps a fresh `900 ms` without subtracting elapsed time since `pastedAt` — even though `pastedAt` is passed in and `flushPendingClipboardRestore()` (line 1050) already uses `ContinuousClock.now.duration(to: pending.pastedAt + ...)`.    With ~100 ms `@MainActor` jitter, Ghostty takes `

- **Issue #2071** (2026-12-02): **Cloud folder sync: editing a snippet on the Mac removes its Windows tags**
  *Symptoms*: Snippets on Windows can have tags, and cloud folder sync carries them in the `tags` field of each snippet operation. The Mac has no tags on snippets. `SnippetService.userDataSyncSnippets()` builds `UserDataSyncSnippet` values without tags, so every snippet operation the Mac writes contains `tags: []`, and tags that arrive from Windows are not stored.  When a snippet is edited on the Mac, its new operation has the newer `updatedAt` and wins on Windows. Windows then replaces the snippet's tags with the empty list.  **Steps** 1. Sync a Mac and a Windows PC through the same cloud folder. 2. On Windows, add tags to a snippet and wait for the sync. 3. On the Mac, change the snippet's replacement text and wait for the sync. 4. On Windows, the snippet has no tags any more.  **Expected** The Mac stores the tags it receives, even without showing them, and writes them back unchanged. 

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

### Incident Patch 1: `1ff68479` (2026-12-04)
**Commit Message**: (bug) Restart the Recorder microphone when it freezes or stops mid-recording (#1864)

* (bug) Restart the Recorder microphone when it freezes or stops mid-recording

The Recorder never watched its microphone capture. When a capture froze into
a looping buffer or stopped delivering audio, the recording kept running and
the rest of the mic track was lost without a warning (#1863).

A watchdog checks the microphone every second while it records. No audio for
3 s (6 s for a capture's first buffer) means the capture stopped. Audio that
repeats earlier samples almost bit for bit for 15 s means it froze; speech,
room noise and sound replayed through loudspeakers never repeat that exactly.

The Recorder then restarts only the microphone capture, into the same file.
The time without audio is filled with silence so the track stays in step with
the recording, and the repeated stretch is silenced in the finished recording
and in the audio the transcript is made from. The Recorder page and VoiceOver
say where the track stopped updating and where it records again, and a
notification tells users who are in their meeting app.

Debug builds can break the first capture on purpose
(debugRecorderMicro

**File**: `TypeWhisper.xcodeproj/project.pbxproj` (modified, +8/-0)
```diff
@@ -108,6 +108,7 @@
 		E8FB3269B522A8923134AD9A /* TranscriptionNormalizationServiceTests.swift in Sources */ = {isa = PBXBuildFile; fileRef = 16CD1A34084E0761A8659612 /* TranscriptionNormalizationServiceTests.swift */; };
 		D4A100000000000000000001 /* RecorderTranscriptionBuffer.swift in Sources */ = {isa = PBXBuildFile; fileRef = D4A100000000000000000002 /* RecorderTranscriptionBuffer.swift */; };
 		D4A100000000000000000003 /* RecorderTranscriptionBufferTests.swift in Sources */ = {isa = PBXBuildFile; fileRef = D4A100000000000000000004 /* RecorderTranscriptionBufferTests.swift */; };
+		4212C7A7DA155D77AFA82B5D /* RecorderMicrophoneWatchdogTests.swift in Sources */ = {isa = PBXBuildFile; fileRef = D9F29F454C5C27E8F47FD18E /* RecorderMicrophoneWatchdogTests.swift */; };
 		F0A1B2C3D4E5F60718293A4B /* GeminiPlugin.swift in Sources */ = {isa = PBXBuildFile; fileRef = BB00000000000000000141 /* GeminiPlugin.swift */; };
 		4D49535452414C0000000001 /* MistralAIPlugin.swift in Sources */ = {isa = PBXBuildFile; fileRef = 4D49535452414C0000000002 /* MistralAIPlugin.swift */; };
 		4D49535452414C0000000012 /* MistralModelCatalog.swift in Sources */ = {isa = PBXBuildFile; fileRef = 4D49535452414C0000000013 /* MistralModelCatalog.swift */; };
@@ -689,6 +690,7 @@
 		AA00000000000000000339 /* it.json in Resources */ = {isa = PBXBuildFile; fileRef = BB00000000000000000339 /* it.json */; };
 		AA00000000000000000341 /* ja.json in Resources */ = {isa = PBXBuildFile; fileRef = BB00000000000000000341 /* ja.json */; };
 		AA00000000000000000250 /* AudioRecorderService.swift in Sources */ = {isa = PBXBuildFile; fileRef = BB00000000000000000238 /* AudioRecorderService.swift */; };
+		D54100AAE7639F94B5DF8733 /* RecorderMicrophoneWatchdog.swift in Sources */ = {isa = PBXBuildFile; fileRef = CBC0A01453559BC187745C43 /* RecorderMicrophoneWatchdog.swift */; };
 		50FAD27F3F99E35C5420D277 /* RecorderFolderStore.swift in Sources */ = {isa = PBXBuildFile; fileRef = 547CC3BB35A0FA398552A1BC /* RecorderFolderStore.swift */; };
 		AA00000000000000000251 /* AudioRecorderViewModel.swift in Sources */ = {isa = PBXBuildFile; fileRef = BB00000000000000000239 /* AudioRecorderViewModel.swift */; };
 		AA00000000000000000252 /* AudioRecorderView.swift in Sources */ = {isa = PBXBuildFile; fileRef = BB00000000000000000240 /* AudioRecorderView.swift */; };
@@ -1514,6 +1516,7 @@
 		206526FD5E41E23B077E3499 /* TranscriptionNormalizationService.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = TranscriptionNormalizationService.swift; sourceTree = "<group>"; };
 		D4A100000000000000000002 /* RecorderTranscriptionBuffer.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = RecorderTranscriptionBuffer.swift; sourceTree = "<group>"; };
 		BB00000000000000000238 /* AudioRecorderService.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = AudioRecorderService.swift; sourceTree = "<group>"; };
+		CBC0A01453559BC187745C43 /* RecorderMicrophoneWatchdog.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = RecorderMicrophoneWatchdog.swift; sourceTree = "<group>"; };
 		547CC3BB35A0FA398552A1BC /* RecorderFolderStore.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = RecorderFolderStore.swift; sourceTree = "<group>"; };
 		BB00000000000000000239 /* AudioRecorderViewModel.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = AudioRecorderViewModel.swift; sourceTree = "<group>"; };
 		BB00000000000000000240 /* AudioRecorderView.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = AudioRecorderView.swift; sourceTree = "<group>"; };
@@ -1562,6 +1565,7 @@
 		C10400000000000000000004 /* PermissionGuidePlacementTests.swift */ = {isa = PBXFileReference; includeInIndex = 1; lastKnownFileType = sourcecode.swift; path = PermissionGuidePlacementTests.swift; sourceTree = "<group>"; };
 		BB00000000000000000368 /* SelectableTextAccessibilityTests.swift */ = {isa = PBXFileReference; includeInIndex = 1; lastKnownFileType = sourcecode.swift; path = SelectableTextAccessibilityTests.swift; sourceTree = "<group>"; };
 		D4A100000000000000000004 /* RecorderTranscriptionBufferTests.swift */ = {isa = PBXFileReference; includeInIndex = 1; lastKnownFileType = sourcecode.swift; path = RecorderTranscriptionBufferTests.swift; sourceTree = "<group>"; };
+		D9F29F454C5C27E8F47FD18E /* RecorderMicrophoneWatchdogTests.swift */ = {isa = PBXFileReference; includeInIndex = 1; lastKnownFileType = sourcecode.swift; path = RecorderMicrophoneWatchdogTests.swift; sourceTree = "<group>"; };
 		91B4D7E2C5A809F1632E4B7F /* StreamingHandlerTests.swift */ = {isa = PBXFileReference; includeInIndex = 1; lastKnownFileType = sourcecode.swift; path = StreamingHandlerTests.swift; sourceTree = "<group>"; };
 		9A584149706C7567496E0101 /* XAIPluginTests.swift */ = {isa = PBXFileReference; includeInIndex = 1; lastKnow
```

**File**: `TypeWhisper/Services/AudioDeviceService.swift` (modified, +60/-4)
```diff
@@ -3890,6 +3890,9 @@ func settledInputFormat(
 protocol AudioInputDeviceDefaultControlling: AnyObject {
     func defaultInputDeviceID() -> AudioDeviceID?
     func setDefaultInputDeviceID(_ deviceID: AudioDeviceID) -> Bool
+    /// A device's UID, which unlike its ID survives a restart of `coreaudiod` (#2094).
+    func deviceUID(of deviceID: AudioDeviceID) -> String?
+    func deviceID(ofUID uid: String) -> AudioDeviceID?
 }
 
 final class CoreAudioInputDeviceDefaultController: AudioInputDeviceDefaultControlling {
@@ -3934,11 +3937,22 @@ final class CoreAudioInputDeviceDefaultController: AudioInputDeviceDefaultContro
         }
         return status == noErr
     }
+
+    func deviceUID(of deviceID: AudioDeviceID) -> String? {
+        AudioDeviceService.deviceUID(for: deviceID)
+    }
+
+    func deviceID(ofUID uid: String) -> AudioDeviceID? {
+        AudioDeviceService.audioDeviceID(fromUID: uid)
+    }
 }
 
 protocol AudioInputDeviceActivating: AnyObject {
     @discardableResult
     func activate(deviceID: AudioDeviceID, reason: String) -> Bool
+    /// Makes a held activation's input the default again after macOS moved the default
+    /// elsewhere or the input came back under a new ID. The last `restore` still undoes it.
+    func reactivate(deviceID: AudioDeviceID, reason: String) -> Bool
     func restore(reason: String)
 }
 
@@ -3957,8 +3971,10 @@ extension AudioInputDeviceActivating {
 
 final class AudioInputDeviceActivationGuard: AudioInputDeviceActivating, @unchecked Sendable {
     private struct Activation {
-        let deviceID: AudioDeviceID
-        let previousDeviceID: AudioDeviceID?
+        var deviceID: AudioDeviceID
+        var previousDeviceID: AudioDeviceID?
+        /// Finds the previous input again when it is listed under a new ID by the time of the restore.
+        var previousDeviceUID: String?
         var retainCount: Int
     }
 
@@ -3999,13 +4015,45 @@ final class AudioInputDeviceActivationGuard: AudioInputDeviceActivating, @unchec
             return false
         }
 
+        let previousDeviceUID = previousDeviceID.flatMap { controller.deviceUID(of: $0) }
         lock.withLock {
-            activation = Activation(deviceID: deviceID, previousDeviceID: previousDeviceID, retainCount: 1)
+            activation = Activation(
+                deviceID: deviceID,
+                previousDeviceID: previousDeviceID,
+                previousDeviceUID: previousDeviceUID,
+                retainCount: 1
+            )
         }
         deviceHelperLogger.info("Temporarily activated input device \(deviceID) for \(reason, privacy: .public)")
         return true
     }
 
+    func reactivate(deviceID: AudioDeviceID, reason: String) -> Bool {
+        guard lock.withLock({ activation != nil }) else {
+            return activate(deviceID: deviceID, reason: reason)
+        }
+
+        let replacedDeviceID = controller.defaultInputDeviceID()
+        var replacedDeviceUID: String?
+        if replacedDeviceID != deviceID {
+            replacedDeviceUID = replacedDeviceID.flatMap { controller.deviceUID(of: $0) }
+            guard controller.setDefaultInputDeviceID(deviceID) else { return false }
+            deviceHelperLogger.info("Activated input device \(deviceID) again for \(reason, privacy: .public)")
+        }
+        lock.withLock {
+            guard var currentActivation = activation else { return }
+            currentActivation.deviceID = deviceID
+            // The default was the input already when the activation began. Restoring now undoes
+            // this change instead.
+            if currentActivation.previousDeviceID == nil, replacedDeviceID != deviceID {
+                currentActivation.previousDeviceID = replacedDeviceID
+                currentActivation.previousDeviceUID = replacedDeviceUID
+            }
+            activation = currentActivation
+        }
+        return true
+    }
+
     func restore(reason: String) {
         lock.lock()
         guard var currentActivation = activation else {
@@ -4029,7 +4077,15 @@ final class AudioInputDeviceActivationGuard: AudioInputDeviceActivating, @unchec
             return
         }
 
-        if controller.setDefaultInputDeviceID(previousDeviceID) {
+        var restoredDeviceID = previousDeviceID
+        if let previousDeviceUID = currentActivation.previousDeviceUID {
+            guard let currentDeviceID = controller.deviceID(ofUID: previousDeviceUID) else {
+                deviceHelperLogger.info("Leaving default input unchanged after \(reason, privacy: .public) because the previous input is gone")
+                return
+            }
+            restoredDeviceID = currentDeviceID
+        }
+        if controller.setDefaultInputDeviceID(restoredDeviceID) {
             deviceHelperLogger.info("Restored default input device after \(reason, privacy: .public)")
         }
     }
```

**File**: `TypeWhisper/Services/AudioRecorderService.swift` (modified, +1074/-149)
```diff
@@ -627,13 +627,18 @@ final class AudioRecorderService: ObservableObject, @unchecked Sendable {
         /// When the microphone carried the user's own speech; empty unless
         /// microphone and system audio were both captured.
         var ownSpeech: [ClosedRange<TimeInterval>] = []
+        /// Frames of the mic file that repeated the audio of a frozen capture; the finished
+        /// recording has silence there.
+        var micSilencedFrameRanges: [Range<AVAudioFramePosition>] = []
     }
 
     @Published private(set) var isRecording = false
     @Published private(set) var duration: TimeInterval = 0
     @Published private(set) var micLevel: Float = 0
     @Published private(set) var systemLevel: Float = 0
     @Published private(set) var systemAudioWarningMessage: String?
+    /// The latest time the microphone track stopped updating in this recording.
+    @Published private(set) var microphoneIncident: RecorderMicrophoneIncident?
 
     /// Caps how often `micLevel`/`systemLevel` are actually published while
     /// recording. Audio buffers can arrive tens of times per second (mic
@@ -658,15 +663,37 @@ final class AudioRecorderService: ObservableObject, @unchecked Sendable {
     var stopRecordingOverride: ((_ outputURL: URL) async throws -> URL?)?
     var currentBufferOverride: (() -> [Float])?
     var hasMicrophonePermissionOverride: Bool?
-
-    private var audioEngine: AVAudioEngine?
-    private var micInputCaptureSession: AudioInputCaptureSession?
+    /// The clock of the microphone watchdog, in uptime nanoseconds, which stops while the Mac
+    /// sleeps. Tests move it by hand.
+    var microphoneWatchdogUptime: @Sendable () -> UInt64 = { DispatchTime.now().uptimeNanoseconds }
+    /// Looks up the current CoreAudio ID of an input by its UID.
+    var microphoneDeviceIDResolver: @Sendable (String) -> AudioDeviceID? = {
+        AudioDeviceService.audioDeviceID(fromUID: $0)
+    }
+    /// Tests run the watchdog's checks themselves.
+    var runsMicrophoneWatchdogTimer = true
+#if DEBUG
+    /// Runs between a buffer's mic file write and its transcription audio, so tests can restart
+    /// the capture in between.
+    var microphoneFileWriteHook: (@Sendable () -> Void)?
+#endif
+    /// Writes audio and silence into the mic file. Tests make it fail.
+    var microphoneFileWriter: @Sendable (_ buffer: AVAudioPCMBuffer, _ file: AVAudioFile) throws -> Void = {
+        try $1.write(from: $0)
+    }
+    /// Stands in for the frames a frozen capture's repeats left silenced when tests own the
+    /// capture through the overrides above.
+    var micSilencedFrameRangesOverride: [Range<AVAudioFramePosition>] = []
+
+    /// The running microphone capture, which the watchdog replaces when it stops updating.
+    private let micCaptureLock = OSAllocatedUnfairLock(uncheckedState: MicrophoneCaptureState())
+    private let micWatchdogQueue = DispatchQueue(label: "com.typewhisper.recorder-mic-watchdog", qos: .utility)
     private let micDefaultInputController: AudioInputDeviceDefaultControlling = CoreAudioInputDeviceDefaultController()
     private let micTransportResolver: AudioDeviceTransportResolving = CoreAudioDeviceTransportResolver()
     private let micBluetoothInputRouteStabilizer: BluetoothInputRouteStabilizing
     private let micInputCaptureFactory: AudioInputCaptureFactory
     private let micInputActivationGuard: AudioInputDeviceActivating
-    private let micFileLock = OSAllocatedUnfairLock<AVAudioFile?>(uncheckedState: nil)
+    private let micFileLock = OSAllocatedUnfairLock(uncheckedState: MicrophoneFileState())
     private var scStream: SCStream?
     private var streamOutput: SystemAudioStreamOutput?
     private var systemLevelSetter: SystemLevelSetter?
@@ -878,6 +905,9 @@ final class AudioRecorderService: ObservableObject, @unchecked Sendable {
         microphoneStartDate = nil
         systemAudioStartDate = nil
         resetSystemAudioMonitoring(systemAudioEnabled: systemAudioEnabled)
+        DispatchQueue.main.async { [weak self] in
+            self?.microphoneIncident = nil
+        }
 
         // Clear transcription buffer
         transcriptionBufferLock.withLock { $0.reset() }
@@ -940,6 +970,10 @@ final class AudioRecorderService: ObservableObject, @unchecked Sendable {
                 await rollbackFailedStart()
                 throw error
             }
+
+            if micEnabled {
+                startMicrophoneWatchdog()
+            }
         }
 
         // Start duration timer
@@ -983,15 +1017,14 @@ final class AudioRecorderService: ObservableObject, @unchecked Sendable {
 
         // Test overrides own their capture lifecycle. Production capture must be fully
         // stopped before any live-session or file finalization work begins.
-        if !usesFinalizationOverride, stoppedMicEnabled {
-            audioEngine?.inputNode.removeTap(onBus: 0)
-            audioEngine?.stop()
-            audioEngine = nil
-            // The HAL sess
```

**File**: `TypeWhisper/Services/RecorderMicrophoneWatchdog.swift` (added, +488/-0)
```diff
@@ -0,0 +1,488 @@
+import Accelerate
+@preconcurrency import AVFoundation
+import Foundation
+import UserNotifications
+import os
+
+private let logger = Logger(subsystem: Bundle.main.bundleIdentifier ?? "typewhisper-mac", category: "RecorderMicrophoneWatchdog")
+
+/// The Recorder's microphone track stopped updating during a recording (#1863).
+struct RecorderMicrophoneIncident: Equatable, Sendable {
+    enum Cause: Equatable, Sendable {
+        /// The capture kept delivering the same short piece of audio, as a frozen looping buffer does.
+        case repeatedAudio
+        /// The capture stopped delivering audio.
+        case noAudio
+    }
+
+    /// Counts the incidents of one recording, starting at 1.
+    let number: Int
+    let cause: Cause
+    /// Where the microphone track stopped updating, in seconds from the start of the recording.
+    let stoppedAt: TimeInterval
+    /// Where the restarted microphone records again; nil until it delivers audio.
+    var resumedAt: TimeInterval?
+    /// Restart attempts that failed so far; the Recorder keeps trying.
+    var failedRestarts = 0
+    /// The recording stopped before the microphone recorded again.
+    var recordingEnded = false
+
+    var warningMessage: String {
+        let stopped = Self.formattedPosition(stoppedAt)
+        let whatHappened: String = switch cause {
+        case .repeatedAudio:
+            localizedAppText(
+                "At \(stopped) in the recording, the microphone started repeating the same audio.",
+                de: "Ab \(stopped) in der Aufnahme hat das Mikrofon immer wieder dasselbe Audio geliefert.",
+                ja: "録音の\(stopped)の時点で、マイクが同じ音声を繰り返し始めました。",
+                zh: "录音进行到 \(stopped) 时，麦克风开始重复同一段音频。",
+                es: "En \(stopped) de la grabación, el micrófono empezó a repetir el mismo audio."
+            )
+        case .noAudio:
+            localizedAppText(
+                "At \(stopped) in the recording, the microphone stopped delivering audio.",
+                de: "Ab \(stopped) in der Aufnahme hat das Mikrofon kein Audio mehr geliefert.",
+                ja: "録音の\(stopped)の時点で、マイクから音声が届かなくなりました。",
+                zh: "录音进行到 \(stopped) 时，麦克风停止传送音频。",
+                es: "En \(stopped) de la grabación, el micrófono dejó de enviar audio."
+            )
+        }
+
+        let outcome: String
+        if let resumedAt {
+            let resumed = Self.formattedPosition(resumedAt)
+            outcome = localizedAppText(
+                "TypeWhisper restarted it at \(resumed); the microphone track is silent in between.",
+                de: "TypeWhisper hat es bei \(resumed) neu gestartet; dazwischen ist die Mikrofonspur still.",
+                ja: "TypeWhisperが\(resumed)にマイクを再起動しました。その間のマイクトラックは無音です。",
+                zh: "TypeWhisper 已在 \(resumed) 重新启动麦克风，其间的麦克风音轨为静音。",
+                es: "TypeWhisper lo reinició en \(resumed); la pista del micrófono queda en silencio entre ambos momentos."
+            )
+        } else if recordingEnded {
+            outcome = localizedAppText(
+                "The recording ended before TypeWhisper could restart it; the microphone track is silent from there.",
+                de: "Die Aufnahme endete, bevor TypeWhisper es neu starten konnte; ab dort ist die Mikrofonspur still.",
+                ja: "TypeWhisperがマイクを再起動する前に録音が終了しました。その時点以降のマイクトラックは無音です。",
+                zh: "录音在 TypeWhisper 重新启动麦克风之前结束，此后的麦克风音轨为静音。",
+                es: "La grabación terminó antes de que TypeWhisper pudiera reiniciarlo; desde ahí la pista del micrófono queda en silencio."
+            )
+        } else if failedRestarts > 0 {
+            outcome = localizedAppText(
+                "TypeWhisper could not restart it yet and keeps trying. Check the microphone.",
+                de: "TypeWhisper konnte es noch nicht neu starten und versucht es weiter. Prüfe das Mikrofon.",
+                ja: "TypeWhisperはまだマイクを再起動できず、再試行を続けています。マイクを確認してください。",
+                zh: "TypeWhisper 尚未能重新启动麦克风，正在继续尝试。请检查麦克风。",
+                es: "TypeWhisper todavía no pudo reiniciarlo y sigue intentándolo. Revisa el micrófono."
+            )
+        } else {
+            outcome = localizedAppText(
+                "TypeWhisper is restarting the microphone.",
+                de: "TypeWhisper startet das Mikrofon neu.",
+                ja: "TypeWhisperがマイクを再起動しています。",
+                zh: "TypeWhisper 正在重新启动麦克风。",
+                es: "TypeWhisper está reiniciando el micrófono."
+            )
+        }
+
+        var sentences = [whatHappened, outcome]
+        if number > 1 {
+            sentences.append(localizedAppText(
+                "This happened \(number) times in this recording.",
+                de: "In dieser Aufnahme ist das \(number)-mal passiert.",
+                ja: "この録音では\(number)回発生しました。",
+                zh: "此录音中已发生 \(number) 次。",
+                es: "Esto ha ocurrido \(number) veces en esta grabación."
+            ))
+  
```

**File**: `TypeWhisper/Services/RecorderTranscriptionBuffer.swift` (modified, +15/-0)
```diff
@@ -137,6 +137,21 @@ struct RecorderTranscriptionBuffer {
         systemSamples.append(contentsOf: samples)
     }
 
+    /// Stands in for the time a restarted microphone delivered nothing.
+    mutating func appendMicSilence(count: Int) {
+        guard count > 0 else { return }
+        micSamples.append(contentsOf: repeatElement(0, count: count))
+    }
+
+    /// Silences the microphone samples from `index` on, which repeated audio of a frozen capture.
+    mutating func silenceMic(from index: Int) {
+        let start = max(0, index)
+        guard start < micSamples.count else { return }
+        micSamples.withUnsafeMutableBufferPointer { samples in
+            UnsafeMutableBufferPointer(rebasing: samples[start...]).update(repeating: 0)
+        }
+    }
+
     func currentBuffer(
         micEnabled: Bool,
         systemAudioEnabled: Bool,
```

**File**: `TypeWhisper/ViewModels/AudioRecorderViewModel.swift` (modified, +51/-4)
```diff
@@ -490,6 +490,8 @@ final class AudioRecorderViewModel: ObservableObject {
     @Published var recordings: [RecordingItem] = []
     @Published var errorMessage: String?
     @Published var systemAudioWarningMessage: String?
+    /// Says where the microphone track stopped updating and whether it was restarted.
+    @Published var microphoneWarningMessage: String?
     @Published var partialText: String = ""
     /// The live preview runs, or a stopped recording's transcript is not saved yet.
     @Published var isTranscribing: Bool = false
@@ -609,6 +611,10 @@ final class AudioRecorderViewModel: ObservableObject {
     private let streamingHandler: StreamingHandler
     private let livePreviewStartObserver: (() -> Void)?
     private let accessibilityAnnouncementService: AccessibilityAnnouncementService?
+    private let microphoneIncidentNotifier: RecorderMicrophoneIncidentNotifying
+    /// The incident of this recording that was notified last, and whether it had been restarted
+    /// or the recording had ended by then.
+    private var notifiedMicrophoneIncident: (number: Int, settled: Bool)?
     private var cancellables = Set<AnyCancellable>()
     private var currentOutputURL: URL?
     private var activeCalendarMeetingHandle: CalendarMeetingRecordingHandle?
@@ -652,9 +658,11 @@ final class AudioRecorderViewModel: ObservableObject {
         recorderCompletionsLoader: RecorderCompletionsLoader? = nil,
         recordingFileTrasher: RecordingFileTrasher? = nil,
         livePreviewStartObserver: (() -> Void)? = nil,
-        accessibilityAnnouncementService: AccessibilityAnnouncementService? = nil
+        accessibilityAnnouncementService: AccessibilityAnnouncementService? = nil,
+        microphoneIncidentNotifier: RecorderMicrophoneIncidentNotifying? = nil
     ) {
         self.recorderService = recorderService
+        self.microphoneIncidentNotifier = microphoneIncidentNotifier ?? RecorderMicrophoneIncidentNotifier()
         self.audioDeviceService = audioDeviceService
         self.modelManager = modelManager
         self.dictionaryService = dictionaryService
@@ -807,6 +815,11 @@ final class AudioRecorderViewModel: ObservableObject {
             .sink { [weak self] value in self?.systemAudioWarningMessage = value }
             .store(in: &cancellables)
 
+        recorderService.$microphoneIncident
+            .receive(on: DispatchQueue.main)
+            .sink { [weak self] incident in self?.showMicrophoneIncident(incident) }
+            .store(in: &cancellables)
+
         // Recorder errors and warnings appear on the Recorder page, which VoiceOver
         // users rarely have in front of them while a recording runs. Duplicates are
         // removed before nil is dropped, so a message that was cleared in between
@@ -827,6 +840,14 @@ final class AudioRecorderViewModel: ObservableObject {
             }
             .store(in: &cancellables)
 
+        $microphoneWarningMessage
+            .removeDuplicates()
+            .compactMap { $0 }
+            .sink { [weak self] message in
+                self?.accessibilityAnnouncementService?.announceWarning(message, isUrgent: true)
+            }
+            .store(in: &cancellables)
+
         modelManager.objectWillChange
             .receive(on: DispatchQueue.main)
             .sink { [weak self] _ in
@@ -838,6 +859,25 @@ final class AudioRecorderViewModel: ObservableObject {
             .store(in: &cancellables)
     }
 
+    /// Shows where the microphone track stopped updating. The notification comes once the
+    /// restart worked or failed, and again when a failed restart works later or the recording
+    /// ends first.
+    func showMicrophoneIncident(_ incident: RecorderMicrophoneIncident?) {
+        // A new recording clears the warning itself.
+        guard let incident else { return }
+        microphoneWarningMessage = incident.warningMessage
+
+        let settled = incident.resumedAt != nil || incident.recordingEnded
+        guard settled || incident.failedRestarts > 0 else { return }
+        if let notified = notifiedMicrophoneIncident,
+           notified.number == incident.number,
+           notified.settled || !settled {
+            return
+        }
+        notifiedMicrophoneIncident = (incident.number, settled)
+        microphoneIncidentNotifier.notify(incident)
+    }
+
     func observePluginManager() {
         guard let pluginManager = PluginManager.shared else { return }
         pluginManager.objectWillChange
@@ -971,6 +1011,8 @@ final class AudioRecorderViewModel: ObservableObject {
 
         errorMessage = nil
         systemAudioWarningMessage = nil
+        microphoneWarningMessage = nil
+        notifiedMicrophoneIncident = nil
         partialText = ""
         // The preview is this recording's now, also while an earlier transcript is pending.
         recordingGeneration += 1
@@ -1141,8 +1183,11 @@ final class AudioRecorderViewModel: ObservableObject {
                 let engine = st
```

**File**: `TypeWhisper/Views/AudioRecorderView.swift` (modified, +20/-12)
```diff
@@ -120,18 +120,11 @@ struct AudioRecorderView: View {
                 }
 
                 if let warning = viewModel.systemAudioWarningMessage {
-                    Label(warning, systemImage: "speaker.slash")
-                        .foregroundStyle(.orange)
-                        .font(.callout)
-                        .accessibilityElement(children: .ignore)
-                        .accessibilityAddTraits(.isStaticText)
-                        .accessibilityLabel(localizedAppText(
-                            "Warning: \(warning)",
-                            de: "Warnung: \(warning)",
-                            ja: "警告: \(warning)",
-                            zh: "警告：\(warning)",
-                            es: "Advertencia: \(warning)"
-                        ))
+                    warningLabel(warning, systemImage: "speaker.slash")
+                }
+
+                if let warning = viewModel.microphoneWarningMessage {
+                    warningLabel(warning, systemImage: "mic.slash")
                 }
             }
 
@@ -422,6 +415,21 @@ struct AudioRecorderView: View {
         pluginManager.loadedPlugins.contains { $0.manifest.id == "com.typewhisper.livetranscript" && $0.isEnabled }
     }
 
+    private func warningLabel(_ warning: String, systemImage: String) -> some View {
+        Label(warning, systemImage: systemImage)
+            .foregroundStyle(.orange)
+            .font(.callout)
+            .accessibilityElement(children: .ignore)
+            .accessibilityAddTraits(.isStaticText)
+            .accessibilityLabel(localizedAppText(
+                "Warning: \(warning)",
+                de: "Warnung: \(warning)",
+                ja: "警告: \(warning)",
+                zh: "警告：\(warning)",
+                es: "Advertencia: \(warning)"
+            ))
+    }
+
     private func recorderSummaryRow(title: String, value: String) -> some View {
         HStack(spacing: 8) {
             Text(title)
```

**File**: `TypeWhisperTests/AudioEngineRecoverySupportTests.swift` (modified, +713/-1)
```diff
@@ -4,6 +4,7 @@ import AudioUnit
 import Combine
 import os
 import XCTest
+import os
 @testable import TypeWhisper
 
 private final class TestClock: @unchecked Sendable {
@@ -6303,6 +6304,677 @@ final class AudioRecorderServiceInputOnlyCaptureTests: XCTestCase {
         let micFile = try AVAudioFile(forReading: micURL)
         XCTAssertEqual(micFile.length, AVAudioFramePosition(frameCounts.reduce(0) { $0 + Int($1) }))
     }
+
+    /// #1863: a microphone that stops delivering is restarted, and the time it delivered nothing
+    /// stays in the mic track as silence, so the track keeps in step with the recording. The
+    /// restart finds the input under its new ID, as after a `coreaudiod` restart (#2094). Audio
+    /// the stalled capture hands over only when it stops was captured earlier, so the silence
+    /// runs from its end, not from when it arrived.
+    func testStalledMicrophoneIsRestartedAndItsGapIsSilent() async throws {
+        let format = try XCTUnwrap(AVAudioFormat(
+            commonFormat: .pcmFormatFloat32,
+            sampleRate: 48_000,
+            channels: 1,
+            interleaved: false
+        ))
+        let factory = HALBackedAudioInputCaptureFactory(format: format)
+        let recordingsDirectory = FileManager.default.temporaryDirectory
+            .appendingPathComponent("AudioRecorderServiceInputOnlyCaptureTests-\(UUID().uuidString)", isDirectory: true)
+        addTeardownBlock {
+            try? FileManager.default.removeItem(at: recordingsDirectory)
+        }
+        let service = AudioRecorderService(
+            inputActivationGuard: FakeAudioInputDeviceActivator(),
+            inputCaptureFactory: factory
+        )
+        service.recordingsDirectoryOverride = recordingsDirectory
+        service.hasMicrophonePermissionOverride = true
+        service.runsMicrophoneWatchdogTimer = false
+        let uptime = OSAllocatedUnfairLock<UInt64>(initialState: 1_000_000_000)
+        service.microphoneWatchdogUptime = { uptime.withLock { $0 } }
+
+        _ = try await service.startRecording(
+            micEnabled: true,
+            systemAudioEnabled: false,
+            format: .wav,
+            microphoneSelection: ResolvedRecordingInputSelection(
+                deviceUID: "usb-mic",
+                deviceID: AudioDeviceID(950),
+                deviceName: "USB Mic",
+                usesBluetoothTransport: false
+            )
+        )
+        factory.operations.renderDataHook = { buffers, frameCount in
+            fillRenderedChannels(buffers, with: [[Float](repeating: 0.25, count: Int(frameCount))])
+        }
+        for _ in 0..<4 {
+            XCTAssertEqual(factory.operations.invokeStoredCallback(frameCount: 480), noErr)
+        }
+
+        // Periodic delivery is disabled, so the capture looks as if it never delivered.
+        uptime.withLock { $0 += 7_000_000_000 }
+        service.microphoneDeviceIDResolver = { $0 == "usb-mic" ? AudioDeviceID(951) : nil }
+        service.testingCheckMicrophoneHealth()
+        XCTAssertEqual(factory.sessionCount, 2)
+        XCTAssertEqual(factory.deviceIDs, [950, 951])
+
+        // The restarted capture's audio arrives two seconds after the restart, 9 s into the
+        // recording. The first capture's 1,920 frames reached the file only at the restart, but
+        // were captured at the start.
+        uptime.withLock { $0 += 2_000_000_000 }
+        for _ in 0..<4 {
+            XCTAssertEqual(factory.operations.invokeStoredCallback(frameCount: 480), noErr)
+        }
+        let stopped = await service.stopCapture()
+        let micURL = try XCTUnwrap(stopped.micTempURL)
+        addTeardownBlock {
+            try? FileManager.default.removeItem(at: micURL)
+        }
+
+        let gapFrames = 9 * 48_000 - 1_920 - 480
+        let micFile = try AVAudioFile(forReading: micURL)
+        XCTAssertEqual(micFile.length, AVAudioFramePosition(1_920 + gapFrames + 1_920))
+        let buffer = try XCTUnwrap(AVAudioPCMBuffer(
+            pcmFormat: micFile.processingFormat,
+            frameCapacity: AVAudioFrameCount(micFile.length)
+        ))
+        try micFile.read(into: buffer)
+        guard buffer.frameLength == AVAudioFrameCount(1_920 + gapFrames + 1_920) else {
+            XCTFail("The mic file has \(buffer.frameLength) frames")
+            return
+        }
+        let samples = try XCTUnwrap(buffer.floatChannelData?[0])
+        XCTAssertEqual(samples[1_919], 0.25, accuracy: 0.001)
+        XCTAssertEqual(samples[1_920], 0)
+        XCTAssertEqual(samples[1_920 + gapFrames - 1], 0)
+        XCTAssertEqual(samples[1_920 + gapFrames], 0.25, accuracy: 0.001)
+
+        let incident = await MainActor.run { service.microphoneIncident }
+        XCTAssertEqual(incident?.cause, .noAudio)
+        XCTAssertEqual(incident?.stoppedAt, 0)
+        XCTAssertEqual(incident?.resumedAt ?? 0, Double(1_920 + gapFrames) / 48_000, accuracy: 0.001)
+    }
+
+    /// #1863: a capture that froze i
```

---

### Incident Patch 2: `d53bd06a` (2026-12-04)
**Commit Message**: (bug) Let a dictation fall back after a stalled LLM request times out instead of sending it again (#2099)

Context
Issue #1769: with Groq as the cleanup provider and Gemini as its fallback, a
dictation on a weak connection waited up to 54 s on the LLM step although the
transcript was ready after 1 s. The workflow request went out on a pooled
connection idle for 40 s, got a 200 header and no body, timed out after 30.5 s
(-1001), was sent again at once and finished 22.5 s later. Gemini, next in the
fallback list, never ran. That day's 28 dictations: LLM step p50 0.95 s,
p90 15 s, max 52.7 s.

The wait doubles in PluginHTTPClient: after any transient error on the shared
session it resets the session and sends the request once more, timeouts
included. PluginOpenAIChatHelper sends every chat completion through that path,
so the second attempt held the dictation for another full timeout before
PromptProcessingService could try the next provider or the post-processing
pipeline could insert the raw transcript.

Change
- PluginHTTPClient.dataFailingOverAfterTimeout (internal): like
  data(for:resourceTimeout:), but a request that timed out is not sent again.
  The stalled shared session is 

**File**: `TypeWhisperPluginSDK/Sources/TypeWhisperPluginSDK/HostServices.swift` (modified, +33/-2)
```diff
@@ -266,6 +266,26 @@ public enum PluginHTTPClient {
         )
     }
 
+    /// Like `data(for:resourceTimeout:)`, for a request the user waits on while the
+    /// caller has a fallback, such as the chat completion that cleans up a dictation.
+    /// After a timeout it is not sent again: the immediate retry doubled a wait that
+    /// had already reached the request's timeout, and the caller's next provider or
+    /// the unprocessed text answers sooner (#1769). The stalled pooled connection is
+    /// still dropped, and every other transient failure, such as a stale connection
+    /// lost at once, keeps the one immediate retry.
+    static func dataFailingOverAfterTimeout(
+        for request: URLRequest,
+        resourceTimeout: TimeInterval?
+    ) async throws -> (Data, URLResponse) {
+        try ensureNetworkAccessIsAllowed()
+        return try await dataWithRetries(
+            for: request,
+            policy: .default,
+            dedicatedConfiguration: dedicatedConfiguration(forResourceTimeout: resourceTimeout),
+            retriesAfterTimeout: false
+        )
+    }
+
     /// Uploads that may take longer than the shared session's 600 s get their own session.
     private static func dedicatedConfiguration(forResourceTimeout resourceTimeout: TimeInterval?) -> URLSessionConfiguration? {
         guard let resourceTimeout, resourceTimeout > longRunningResourceTimeout else { return nil }
@@ -396,7 +416,8 @@ public enum PluginHTTPClient {
         for request: URLRequest,
         policy: PluginHTTPRetryPolicy,
         dedicatedConfiguration: URLSessionConfiguration? = nil,
-        sendsOnce: Bool = false
+        sendsOnce: Bool = false,
+        retriesAfterTimeout: Bool = true
     ) async throws -> (Data, URLResponse) {
         let deadline = ContinuousClock.now + retrySchedulingBudget
         let method = request.httpMethod ?? "GET"
@@ -523,6 +544,11 @@ public enum PluginHTTPClient {
                     throw describingRejectedLargeUpload(error, request: request)
                 }
 
+                if !retriesAfterTimeout && code == .timedOut {
+                    logger.error("\(method) \(url) timed out after \(elapsed), not retrying so the caller can fall back: \(error.localizedDescription)")
+                    throw error
+                }
+
                 // Compatibility, and it applies under BOTH policies: one immediate
                 // retry after the reset, for ANY transient error. This is exactly what
                 // this client did before the ladder existed, and narrowing it would be
@@ -1920,7 +1946,12 @@ public struct PluginOpenAIChatHelper: Sendable {
         request.timeoutInterval = requestTimeout
         request.httpBody = try JSONSerialization.data(withJSONObject: requestBody)
 
-        let (data, response) = try await PluginHTTPClient.data(for: request, resourceTimeout: requestTimeout)
+        // A dictation waits on this reply and falls back to the next LLM provider or
+        // to its raw text, so a timeout ends the attempt instead of sending again.
+        let (data, response) = try await PluginHTTPClient.dataFailingOverAfterTimeout(
+            for: request,
+            resourceTimeout: requestTimeout
+        )
 
         guard let httpResponse = response as? HTTPURLResponse else {
             throw PluginChatError.networkError("Invalid response")
```

**File**: `TypeWhisperPluginSDK/Tests/TypeWhisperPluginSDKTests/PluginHTTPClientTests.swift` (modified, +58/-0)
```diff
@@ -442,6 +442,64 @@ final class PluginHTTPClientTests: XCTestCase {
         XCTAssertEqual(store.sessions.flatMap(\.requestedPaths), ["/transcribe", "/transcribe"])
     }
 
+    func testFailingOverAfterTimeoutDoesNotSendAgainAndDropsTheStalledSession() async throws {
+        // #1769: a cleanup request on a stalled connection timed out after 30 s and was
+        // sent again at once, so the dictation waited 54 s and the next provider never ran.
+        let store = MockHTTPSessionStore()
+        PluginHTTPClient.configureForTesting { _ in
+            if store.sessions.isEmpty {
+                return store.makeSession(outcomes: [.failure(URLError(.timedOut))])
+            }
+            return store.makeSession(outcomes: [.success(Self.okResponse())])
+        }
+        PluginHTTPClient.configureRetryForTesting(sleeper: { _ in })
+
+        do {
+            _ = try await PluginHTTPClient.dataFailingOverAfterTimeout(for: Self.request(path: "/chat"), resourceTimeout: 30)
+            XCTFail("a request that fails over must not be sent again after a timeout")
+        } catch {
+            XCTAssertEqual((error as? URLError)?.code, .timedOut)
+        }
+        XCTAssertEqual(store.sessions.flatMap(\.requestedPaths), ["/chat"])
+        XCTAssertTrue(store.sessions[0].didInvalidate, "the next request must not reuse the stalled connection")
+    }
+
+    func testFailingOverAfterTimeoutStillRetriesAStaleConnection() async throws {
+        let store = MockHTTPSessionStore()
+        PluginHTTPClient.configureForTesting { _ in
+            if store.sessions.isEmpty {
+                return store.makeSession(outcomes: [.failure(URLError(.networkConnectionLost))])
+            }
+            return store.makeSession(outcomes: [.success(Self.okResponse())])
+        }
+        PluginHTTPClient.configureRetryForTesting(sleeper: { _ in })
+
+        let (_, response) = try await PluginHTTPClient.dataFailingOverAfterTimeout(for: Self.request(path: "/chat"), resourceTimeout: 30)
+
+        XCTAssertEqual((response as? HTTPURLResponse)?.statusCode, 200)
+        XCTAssertEqual(store.sessions.flatMap(\.requestedPaths), ["/chat", "/chat"])
+    }
+
+    func testChatHelperDoesNotSendAgainAfterATimeout() async throws {
+        let store = MockHTTPSessionStore()
+        PluginHTTPClient.configureForTesting { _ in
+            if store.sessions.isEmpty {
+                return store.makeSession(outcomes: [.failure(URLError(.timedOut))])
+            }
+            return store.makeSession(outcomes: [.success(Self.okResponse())])
+        }
+        PluginHTTPClient.configureRetryForTesting(sleeper: { _ in })
+        let helper = PluginOpenAIChatHelper(baseURL: "https://example.test")
+
+        do {
+            _ = try await helper.process(apiKey: "test-key", model: "m", systemPrompt: "s", userText: "u")
+            XCTFail("a timed-out chat request must reach the caller's fallback, not be sent again")
+        } catch {
+            XCTAssertEqual((error as? URLError)?.code, .timedOut)
+        }
+        XCTAssertEqual(store.sessions.flatMap(\.requestedPaths), ["/v1/chat/completions"])
+    }
+
     func testTimeoutStillGetsTheCompatibilityImmediateRetry() async throws {
         // This asserted the OPPOSITE until CodeRabbit caught it. Narrowing the
         // immediate retry to stale-pool codes ALTERED pre-existing behaviour rather
```

**File**: `TypeWhisperTests/TypeWhisperIntegrationTests.swift` (modified, +33/-0)
```diff
@@ -339,6 +339,7 @@ final class TypeWhisperIntegrationTests: XCTestCase {
             case delayedResponse(String, milliseconds: Int)
             case rateLimit
             case networkFailure
+            case timedOut
             case apiFailure(String)
             case waitForCancellation
         }
@@ -462,6 +463,8 @@ final class TypeWhisperIntegrationTests: XCTestCase {
                 throw LLMError.providerError("HTTP 429 Too Many Requests")
             case .networkFailure:
                 throw URLError(.notConnectedToInternet)
+            case .timedOut:
+                throw URLError(.timedOut)
             case .apiFailure(let message):
                 throw LLMError.providerError(message)
             case .waitForCancellation:
@@ -18161,6 +18164,36 @@ final class TypeWhisperIntegrationTests: XCTestCase {
         XCTAssertEqual(fallback.processCallCount, 0)
     }
 
+    @MainActor
+    func testWorkflowWithoutProviderMovesToNextFallbackAfterTimeout() async throws {
+        let appSupportDirectory = try TestSupport.makeTemporaryDirectory()
+        defer { TestSupport.remove(appSupportDirectory) }
+        let isolatedDefaults = Self.makeEmptyLLMFallbackDefaults()
+        defer { isolatedDefaults.defaults.removePersistentDomain(forName: isolatedDefaults.suiteName) }
+
+        let stalled = MockLLMProviderPlugin()
+        stalled.configuredProviderId = "stalled-provider"
+        stalled.queuedProcessOutcomes = [.timedOut]
+        let next = MockLLMProviderPlugin()
+        next.configuredProviderId = "next-provider"
+        next.queuedProcessOutcomes = [.response("cleaned by next provider")]
+
+        Self.installLLMFallbackTestProviders([stalled, next], appSupportDirectory: appSupportDirectory)
+        let service = PromptProcessingService(userDefaults: isolatedDefaults.defaults)
+        service.addLLMFallback(providerId: stalled.providerId)
+        service.addLLMFallback(providerId: next.providerId)
+
+        let result = try await service.processWorkflow(
+            prompt: "Fix grammar",
+            text: "hello world",
+            behavior: WorkflowBehavior()
+        )
+
+        XCTAssertEqual(result, "cleaned by next provider")
+        XCTAssertEqual(stalled.processCallCount, 1)
+        XCTAssertEqual(next.processCallCount, 1)
+    }
+
     @MainActor
     func testPromptProcessingCancellationDoesNotStartNextFallbackAttempt() async throws {
         let appSupportDirectory = try TestSupport.makeTemporaryDirectory()
```

**File**: `docs/release-notes/unreleased.md` (modified, +1/-0)
```diff
@@ -9,6 +9,7 @@
 - Cerebras 1.1.0: A new Reasoning Effort setting picks how long a reasoning model thinks before it answers: Low, Medium or High for GPT-OSS 120B, and the levels Cerebras offers for Qwen 3.8, Kimi K3, Kimi K3.1 Pro, ZAI GLM 5.3 Flash and Gemma 4. Low answers faster and uses fewer tokens, which suits cleaning up dictations. Until a level is picked, requests keep Cerebras' default, Medium for GPT-OSS 120B. Workflows can pick their own level. Without a fetched model list, the model picker offers only GPT-OSS 120B. Cerebras deprecated Llama 3.1 8B, Qwen 3 235B Instruct and ZAI GLM 4.7: a model picked in the add-on settings switches from them to GPT-OSS 120B, and a model list fetched earlier no longer offers them. A workflow set to one of them reports the model as unavailable, so pick another model there.
 - Qwen3 ASR 1.3.0: **Import Model…** accepts Qwen3-ASR checkpoints in the native Transformers layout, such as the official `Qwen/Qwen3-ASR-1.7B-hf`. Importing one failed before, so these models had to be converted to MLX first. MLX conversions and Qwen's original checkpoints import as before.
 - OpenAI 1.5.0: Text-to-speech now runs through OpenAI's Realtime API with `gpt-realtime-2.1-mini`, because OpenAI shuts down `gpt-4o-mini-tts` and the other speech models on January 6, 2027. The model is told to read the text aloud word for word, and the voice instructions change only how it speaks. The Realtime API does not offer Fable, Nova and Onyx, so 10 voices remain. A saved one stays selected, shows as not available in the plugin settings and fails with a message to choose another voice instead of switching to one on its own. Without a fetched model list, prompts no longer offer GPT-4.1 Nano and o4-mini, which OpenAI shut down on October 23, 2026. From February 26, 2027, when OpenAI shuts them down, Whisper 1, GPT-4o Transcribe and GPT-4o Mini Transcribe leave the transcription model list and translation is no longer offered. A saved one then transcribes with GPT Transcribe, also in workflows saved with one, which show GPT Transcribe.
+- Workflows: When a cloud LLM provider stalls, a dictation no longer waits for the same request to be sent a second time. A request to Groq, Gemini, Cerebras, Fireworks, Vercel AI Gateway or an OpenAI Chat Completions model that timed out was sent again at once, so one stalled connection held the text for up to a minute and the next provider in the fallback list never ran. Now a workflow without a provider of its own, which uses the LLM fallback list, moves to the next provider after the first timeout. A workflow set to one provider has no next provider: it now inserts the unprocessed transcript after the first timeout, about 30 seconds, instead of waiting for the second attempt, which sometimes still returned cleaned text. With no provider left, the dictation inserts the unprocessed transcript as it does for other LLM errors. Providers that answer in time and connections that drop at once behave as before. (#1769)
 - Dictating into the agterm terminal no longer ends with "No text field detected" while the text arrives, and with **Preserve clipboard content** on, the text is no longer inserted twice. agterm now gets the paste that Terminal, iTerm2, Ghostty and the other built-in terminals get, and a terminal that shows the pasted text only once the shell echoes it no longer counts as a missed text field. A new **Terminal Apps** section in the Dictation settings adds other terminals, picked like the apps of a workflow.
 - Qwen3 ASR 1.2.0: The model list offers Rumble-2-Flash (8-bit), Reson8's open speech model in the Qwen3-ASR architecture, as a 0.7 GB download that runs on Macs with 8 GB of memory. In the TypeWhisper benchmark it made fewer errors than Qwen3 0.6B (6.8 % against 10.1 % WER on 38 suites), about as few as Qwen3 1.7B, and transcribed at 94 times real time, against 61 for Qwen3 0.6B and 30 for Qwen3 1.7B. It covers the same 30 languages and detects the language itself when none is set.
 - AssemblyAI 1.4.0 (requires TypeWhisper 1.9.0): AssemblyAI-STT-3.7 replaces Universal-3.5 Pro, which AssemblyAI deprecated when it released the new model on November 17, 2026. A saved Universal-3.5 Pro or Universal-3 Pro selection switches to it. The async API transcribes 32 languages with it instead of 18, at the same $0.21/h, and sends a language it does not support to Universal-2. Filler words stay out of the transcript, as with Universal-3.5 Pro; AssemblyAI-STT-3.7 would keep them by default. Live dictations stream to AssemblyAI-STT-3.7-Realtime-Agent at $0.45/h, the price of the Universal-3.5 Pro realtime model, which AssemblyAI retires on February 1, 2027. A new Live model setting offers AssemblyAI-STT-3.7-Realtime at $0.30/h instead: in our tests both wrote the same final text, but its live preview changed more while speaking and showed half words in German. Live dictations can be steered to all 32 languages. The Sync API runs Universal-3.6 Pro, to which AssemblyA
```

---

### Incident Patch 3: `8dae3562` (2026-12-04)
**Commit Message**: (bug) Find the selected microphone under its new device ID after coreaudiod restarts (#2095)

* (bug) Find the selected microphone under its new device ID after coreaudiod restarts

A coreaudiod restart gives every audio device a new ID. The recording
service now keeps the selected input's UID, translates it again when the
input can't be opened, and retries once under the new ID before anything
is reported or marked as not compatible. The device service listens for
kAudioHardwarePropertyServiceRestarted, registers its listeners again,
drops marks recorded under the old IDs and reads the devices again; the
dictation view model then releases inputs prepared on the old daemon.

Closes #2094

* (bug) Clear the Not compatible mark of a device listed under a new ID

handleDeviceChange applied the cached marks to the fresh device list before it removed the mark of a device listed under a new ID, so that device stayed "Not compatible" until the next refresh. It now filters the cache against the raw list first and applies the remaining marks once.

* (bug) Start the microphone test again once devices return after a coreaudiod restart

Right after a restart CoreAudio can list no devices, so 

**File**: `TypeWhisper/Services/AudioDeviceService.swift` (modified, +194/-9)
```diff
@@ -288,6 +288,8 @@ final class AudioDeviceService: ObservableObject, @unchecked Sendable {
 
     var hasMicrophonePermissionOverride: Bool?
     var audioDeviceIDResolverOverride: ((String) -> AudioDeviceID?)?
+    /// Replaces reading the input devices from CoreAudio, so tests never touch real hardware.
+    var inputDeviceListOverride: (() -> [AudioInputDevice])?
     var selectionValidationOverride: ((AudioDeviceID?) throws -> Void)?
     var startPreviewOverride: ((AudioDeviceID?) throws -> Void)?
     private let inputActivationGuard: AudioInputDeviceActivating
@@ -319,13 +321,28 @@ final class AudioDeviceService: ObservableObject, @unchecked Sendable {
 
     private var listenerBlock: AudioObjectPropertyListenerBlock?
     private var defaultInputListenerBlock: AudioObjectPropertyListenerBlock?
+    private var serviceRestartListenerBlock: AudioObjectPropertyListenerBlock?
     private var previewEngine: AVAudioEngine?
     private var previewInputCaptureSession: AudioInputCaptureSession?
     private var previewConfigChangeObserver: NSObjectProtocol?
     private let deviceChangeSubject = PassthroughSubject<Void, Never>()
     private let defaultInputChangeSubject = PassthroughSubject<Void, Never>()
+    private let audioServiceRestartSubject = PassthroughSubject<Void, Never>()
     private var cancellables = Set<AnyCancellable>()
     private var disconnectVerificationTask: Task<Void, Never>?
+    private var audioServiceRestartRefreshTask: Task<Void, Never>?
+    /// CoreAudio can list no devices for a few seconds after a restart, so the list is read
+    /// once more after this delay in case no device change notification follows. With nil,
+    /// only an explicit `handleAudioServiceRestartSettled()` call runs it (tests).
+    var audioServiceRestartSettleDelay: Duration? = .seconds(3)
+    /// Set when the microphone test was running at a restart. The delayed refresh then makes
+    /// sure it runs on the input that's selected once the device list is complete.
+    private var resumesPreviewAfterAudioServiceRestart = false
+    /// The input the last microphone test start used.
+    private var previewInputSelection: ResolvedRecordingInputSelection?
+    /// How often the delayed refresh runs again while a microphone test resumes after a restart.
+    private var audioServiceRestartSettleRetriesLeft = 0
+    private static let audioServiceRestartSettleRetries = 2
     private let previewLock = NSLock()
     private let previewRecoveryQueue = DispatchQueue(label: "com.typewhisper.preview-recovery", qos: .userInitiated)
     private let previewRecoveryCoordinator = AudioEngineRecoveryCoordinator()
@@ -465,6 +482,7 @@ final class AudioDeviceService: ObservableObject, @unchecked Sendable {
         if monitorDeviceChanges {
             installDeviceListener()
             installDefaultInputListener()
+            installServiceRestartListener()
         }
         if probeCompatibilities, let selectedDeviceUID {
             compatibilityCache[selectedDeviceUID] = .unknown
@@ -489,11 +507,18 @@ final class AudioDeviceService: ObservableObject, @unchecked Sendable {
 
     deinit {
         disconnectVerificationTask?.cancel()
+        audioServiceRestartRefreshTask?.cancel()
         removeDeviceListener()
         removeDefaultInputListener()
+        removeServiceRestartListener()
         stopPreview()
     }
 
+    /// Emits on the main queue after `coreaudiod` restarted and the input devices were read again.
+    var audioServiceRestarts: AnyPublisher<Void, Never> {
+        audioServiceRestartSubject.eraseToAnyPublisher()
+    }
+
     var inputDevicePriorityCandidates: [AudioInputDevice] {
         let prioritizedUIDs = Set(inputDevicePriorityList.map(\.uid))
         return inputDevices.filter { !prioritizedUIDs.contains($0.uid) }
@@ -744,6 +769,7 @@ final class AudioDeviceService: ObservableObject, @unchecked Sendable {
         }
 
         let resolvedInputSelection = resolvedRecordingInputSelection()
+        previewInputSelection = resolvedInputSelection
         let preferredDeviceID = resolvedInputSelection.deviceID
         if let selectionError = selectedInputDeviceError(for: resolvedInputSelection) {
             previewError = selectionError
@@ -890,6 +916,15 @@ final class AudioDeviceService: ObservableObject, @unchecked Sendable {
     }
 
     func stopPreview() {
+        stopPreview(keepingRestartResume: false)
+    }
+
+    /// An automatic teardown keeps a microphone test that a `coreaudiod` restart interrupted
+    /// scheduled for the delayed refresh. Only a stop by the user cancels it.
+    private func stopPreview(keepingRestartResume: Bool) {
+        if !keepingRestartResume {
+            resumesPreviewAfterAudioServiceRestart = false
+        }
         previewRecoveryCoordinator.transitionToIdle()
         removePreviewConfigurationObserver()
         let engine: AVAudioEngine? = previewLock.withLock {
@@ -1046,6 +1081,12 @@ final class AudioDeviceService: 
```

**File**: `TypeWhisper/Services/AudioRecordingService.swift` (modified, +77/-11)
```diff
@@ -667,6 +667,10 @@ final class AudioRecordingService: ObservableObject, @unchecked Sendable {
     var engineTeardownOverride: ((AVAudioEngine) -> Void)?
     /// Replaces binding an idle engine to its input device, so tests never touch real hardware.
     var pinnedInputDeviceBindingOverride: ((AudioDeviceID) throws -> Void)?
+    /// Looks up the current CoreAudio ID of an input by its UID.
+    var selectedInputDeviceIDResolver: (String) -> AudioDeviceID? = {
+        AudioDeviceService.audioDeviceID(fromUID: $0)
+    }
     /// Called on the main queue with the uptime at which the first audio buffer arrived.
     var onFirstRecordingAudioBuffer: ((UInt64) -> Void)?
 
@@ -677,6 +681,7 @@ final class AudioRecordingService: ObservableObject, @unchecked Sendable {
             let changed = configLock.withLock { () -> Bool in
                 guard _selectedDeviceID != newValue else { return false }
                 _selectedDeviceID = newValue
+                _selectedDeviceUID = nil
                 _selectedInputDeviceName = nil
                 return true
             }
@@ -710,6 +715,9 @@ final class AudioRecordingService: ObservableObject, @unchecked Sendable {
         set { microphoneGainLock.withLock { $0 = newValue } }
     }
     private var _selectedDeviceID: AudioDeviceID?
+    /// UID of the explicitly selected input, used to find its current ID when the configured
+    /// one stopped working, for example after a `coreaudiod` restart (#2094).
+    private var _selectedDeviceUID: String?
     private var _hasExplicitDeviceSelection = false
     private var _selectedInputDeviceUsesBluetoothTransport = false
     private var _selectedInputDeviceName: String?
@@ -1009,16 +1017,19 @@ final class AudioRecordingService: ObservableObject, @unchecked Sendable {
 
     func configureInputSelection(
         deviceID: AudioDeviceID?,
+        deviceUID: String? = nil,
         hasExplicitDeviceSelection: Bool,
         usesBluetoothTransport: Bool,
         deviceName: String? = nil
     ) {
         let changed = configLock.withLock { () -> Bool in
             let changed = _selectedDeviceID != deviceID
+                || _selectedDeviceUID != deviceUID
                 || _hasExplicitDeviceSelection != hasExplicitDeviceSelection
                 || _selectedInputDeviceUsesBluetoothTransport != usesBluetoothTransport
                 || _selectedInputDeviceName != deviceName
             _selectedDeviceID = deviceID
+            _selectedDeviceUID = deviceUID
             _hasExplicitDeviceSelection = hasExplicitDeviceSelection
             _selectedInputDeviceUsesBluetoothTransport = usesBluetoothTransport
             _selectedInputDeviceName = deviceName
@@ -1105,6 +1116,43 @@ final class AudioRecordingService: ObservableObject, @unchecked Sendable {
         }
     }
 
+    /// After a `coreaudiod` restart, prepared and armed inputs belong to the old daemon.
+    /// Releases them and prepares the input again (#2094).
+    func handleAudioServiceRestart() {
+        recordingStartQueue.async { [weak self] in
+            guard let self else { return }
+            self.prerollLifecycle.withLock { $0.resetFailures() }
+            self.invalidatePreparedRecordingInputs(reason: "audio-service-restarted")
+            self.performRecordingInputPreparationIfEligible()
+        }
+    }
+
+    /// Looks the explicitly selected input up by its UID again after `failedDeviceID` could
+    /// not be opened. A `coreaudiod` restart gives every device a new ID, and with the old one
+    /// the selected input failed until relaunch and was marked as not compatible (#2094).
+    /// Adopts and returns the new ID, or nil when the input still has the failed one.
+    private func adoptRefreshedSelectedInputDeviceID(afterFailureOf failedDeviceID: AudioDeviceID) -> AudioDeviceID? {
+        let selectedUID = configLock.withLock { () -> String? in
+            guard _hasExplicitDeviceSelection, _selectedDeviceID == failedDeviceID else { return nil }
+            return _selectedDeviceUID
+        }
+        guard let selectedUID,
+              let refreshedDeviceID = selectedInputDeviceIDResolver(selectedUID),
+              refreshedDeviceID != failedDeviceID else {
+            return nil
+        }
+        let adopted = configLock.withLock { () -> Bool in
+            guard _selectedDeviceUID == selectedUID, _selectedDeviceID == failedDeviceID else { return false }
+            _selectedDeviceID = refreshedDeviceID
+            return true
+        }
+        guard adopted else { return nil }
+        logger.warning(
+            "Selected input device \(failedDeviceID, privacy: .public) could not be opened; CoreAudio now lists it as device \(refreshedDeviceID, privacy: .public), retrying with that ID"
+        )
+        return refreshedDeviceID
+    }
+
     func handleSystemWake() {
         // Clears only the sleep reason: the screen may still be locked after waking, and the
         // unlock notific
```

**File**: `TypeWhisper/ViewModels/DictationViewModel.swift` (modified, +10/-0)
```diff
@@ -1889,6 +1889,14 @@ final class DictationViewModel: ObservableObject {
         }
         .store(in: &cancellables)
 
+        audioDeviceService.audioServiceRestarts
+            .sink { [weak self] in
+                guard let self else { return }
+                self.audioRecordingService.handleAudioServiceRestart()
+                self.refreshRecordingInputConfiguration()
+            }
+            .store(in: &cancellables)
+
         modelManager.$isDictationModelLoading
             .removeDuplicates()
             .sink { [weak self] isLoading in
@@ -2023,6 +2031,7 @@ final class DictationViewModel: ObservableObject {
         let resolvedInputSelection = audioDeviceService.resolvedRecordingInputSelection()
         audioRecordingService.configureInputSelection(
             deviceID: resolvedInputSelection.deviceID,
+            deviceUID: resolvedInputSelection.deviceUID,
             hasExplicitDeviceSelection: resolvedInputSelection.hasExplicitDeviceSelection,
             usesBluetoothTransport: resolvedInputSelection.usesBluetoothTransport,
             deviceName: resolvedInputSelection.deviceName
@@ -2285,6 +2294,7 @@ final class DictationViewModel: ObservableObject {
         let selectedInputUsesBluetooth = resolvedInputSelection.usesBluetoothTransport
         audioRecordingService.configureInputSelection(
             deviceID: resolvedInputSelection.deviceID,
+            deviceUID: resolvedInputSelection.deviceUID,
             hasExplicitDeviceSelection: resolvedInputSelection.hasExplicitDeviceSelection,
             usesBluetoothTransport: selectedInputUsesBluetooth,
             deviceName: resolvedInputSelection.deviceName
```

**File**: `TypeWhisperTests/AudioEngineRecoverySupportTests.swift` (modified, +541/-2)
```diff
@@ -1897,6 +1897,468 @@ final class AudioDeviceServiceCompatibilityTests: XCTestCase {
         XCTAssertFalse(selection.usesBluetoothTransport)
     }
 
+    func testCoreAudioRestartClearsNotCompatibleMarkAndPicksUpNewDeviceIDs() {
+        let staleDeviceID = AudioDeviceID(403)
+        let currentDeviceID = AudioDeviceID(139)
+        var listedDevices = [AudioInputDevice(deviceID: staleDeviceID, name: "Wave XLR", uid: "wave-xlr")]
+        let service = AudioDeviceService(
+            initialInputDevices: listedDevices,
+            monitorDeviceChanges: false,
+            probeCompatibilities: false,
+            transportResolver: FakeAudioDeviceTransportResolver(
+                transports: [
+                    staleDeviceID: kAudioDeviceTransportTypeUSB,
+                    currentDeviceID: kAudioDeviceTransportTypeUSB
+                ]
+            ),
+            defaultInputDeviceController: FakeAudioInputDeviceDefaultController(defaultInputDeviceID: nil)
+        )
+        service.inputDeviceListOverride = { listedDevices }
+        service.audioDeviceIDResolverOverride = { uid in listedDevices.first { $0.uid == uid }?.deviceID }
+        service.replaceInputDevicePriorityList([AudioInputDevicePriorityItem(uid: "wave-xlr", name: "Wave XLR")])
+        service.markRecordingInputSelectionCompatibility(
+            .incompatible(.engineStartFailed),
+            selection: service.resolvedRecordingInputSelection()
+        )
+        XCTAssertEqual(service.inputDevices.first?.compatibility, .incompatible(.engineStartFailed))
+
+        var restartNotifications = 0
+        let subscription = service.audioServiceRestarts.sink { restartNotifications += 1 }
+        defer { subscription.cancel() }
+        listedDevices = [AudioInputDevice(deviceID: currentDeviceID, name: "Wave XLR", uid: "wave-xlr")]
+
+        service.handleAudioServiceRestart()
+
+        XCTAssertEqual(restartNotifications, 1)
+        XCTAssertEqual(service.inputDevices, listedDevices)
+        XCTAssertEqual(service.resolvedRecordingInputSelection().deviceID, currentDeviceID)
+    }
+
+    func testDeviceListedUnderNewIDLosesItsNotCompatibleMark() {
+        let oldDeviceID = AudioDeviceID(404)
+        let newDeviceID = AudioDeviceID(140)
+        var listedDevices = [AudioInputDevice(deviceID: oldDeviceID, name: "Wave XLR", uid: "wave-xlr")]
+        let service = AudioDeviceService(
+            initialInputDevices: listedDevices,
+            monitorDeviceChanges: false,
+            probeCompatibilities: false,
+            transportResolver: FakeAudioDeviceTransportResolver(
+                transports: [
+                    oldDeviceID: kAudioDeviceTransportTypeUSB,
+                    newDeviceID: kAudioDeviceTransportTypeUSB
+                ]
+            ),
+            defaultInputDeviceController: FakeAudioInputDeviceDefaultController(defaultInputDeviceID: nil)
+        )
+        service.inputDeviceListOverride = { listedDevices }
+        service.audioDeviceIDResolverOverride = { uid in listedDevices.first { $0.uid == uid }?.deviceID }
+        service.replaceInputDevicePriorityList([AudioInputDevicePriorityItem(uid: "wave-xlr", name: "Wave XLR")])
+        service.markRecordingInputSelectionCompatibility(
+            .incompatible(.engineStartFailed),
+            selection: service.resolvedRecordingInputSelection()
+        )
+        XCTAssertEqual(service.inputDevices.first?.compatibility, .incompatible(.engineStartFailed))
+
+        // Replugged: the device list shows the microphone under a new ID, without a restart.
+        listedDevices[0] = AudioInputDevice(deviceID: newDeviceID, name: "Wave XLR", uid: "wave-xlr")
+        service.handleDeviceChange()
+
+        XCTAssertEqual(service.inputDevices.first?.deviceID, newDeviceID)
+        XCTAssertNotEqual(service.inputDevices.first?.compatibility, .incompatible(.engineStartFailed))
+    }
+
+    func testStartFailureUnderReplacedDeviceIDDoesNotMarkTheDevice() {
+        let staleDeviceID = AudioDeviceID(406)
+        let currentDeviceID = AudioDeviceID(142)
+        var listedDevices = [AudioInputDevice(deviceID: staleDeviceID, name: "Wave XLR", uid: "wave-xlr")]
+        let service = AudioDeviceService(
+            initialInputDevices: listedDevices,
+            monitorDeviceChanges: false,
+            probeCompatibilities: false,
+            transportResolver: FakeAudioDeviceTransportResolver(
+                transports: [
+                    staleDeviceID: kAudioDeviceTransportTypeUSB,
+                    currentDeviceID: kAudioDeviceTransportTypeUSB
+                ]
+            ),
+            defaultInputDeviceController: FakeAudioInputDeviceDefaultController(defaultInputDeviceID: nil)
+        )
+        service.inputDeviceListOverride = { listedDevices }
+        service.audioDeviceIDResolverOverride = { uid in listedDevices.first { $0.uid == uid }?.deviceID }
+        service.replaceInputDevicePriorityList([AudioInputDeviceP
```

#### Recent Merged Pull Requests:
- **PR #2112** (2026-12-05): (bug) Wait for a reloading model before the transcription deadline starts (@SeoFood)
- **PR #2109** (2026-12-05): (bug) Restore the clipboard 900 ms after a terminal paste instead of 900 ms after its verification (@SeoFood)
- **PR #2107** (2026-12-04): (feature) Add Qwen4 35B-A3B to the llama.cpp plugin (@SeoFood)
- **PR #2105** (2026-12-04): (bug) Show the auto-stop countdown in the chosen indicator instead of a bottom overlay (@SeoFood)
- **PR #2104** (2026-12-04): (feature) Show the Recorder's Stop button for the whole recording (@SeoFood)
- **PR #2099** (2026-12-04): (bug) Let a dictation fall back after a stalled LLM request times out instead of sending it again (@assanskiy)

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

## X. (bug) Restart the Recorder microphone when it freezes or stops mid-recording

**RULE**:
When implementing operations in `TypeWhisper.xcodeproj/project.pbxproj`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TypeWhisper/typewhisper-mac. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1ff68479`: (bug) Restart the Recorder microphone when it freezes or stops mid-recording. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `TypeWhisper.xcodeproj/project.pbxproj`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
		4212C7A7DA155D77AFA82B5D /* RecorderMicrophoneWatchdogTests.swift in Sources */ = {isa = PBXBuildFile; fileRef = D9F29F454C5C27E8F47FD18E /* RecorderMicrophoneWatchdogTests.swift */; };
		D54100AAE7639F94B5DF8733 /* RecorderMicrophoneWatchdog.swift in Sources */ = {isa = PBXBuildFile; fileRef = CBC0A01453559BC187745C43 /* RecorderMicrophoneWatchdog.swift */; };
		CBC0A01453559BC187745C43 /* RecorderMicrophoneWatchdog.swift */ = {isa = PBXFileReference; lastKnownFileType = sourcecode.swift; path = RecorderMicrophoneWatchdog.swift; sourceTree = "<group>"; };
		D9F29F454C5C27E8F47FD18E /* RecorderMicrophoneWatchdogTests.swift */ = {isa = PBXFileReference; includeInIndex = 1; lastKnownFileType = sourcecode.swift; path = RecorderMicrophoneWatchdogTests.swift; sourceTree = "<group>"; };
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1ff68479` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
