# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: maotoumao-musicfree-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "maotoumao-musicfree-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T18:49:49.207Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-maotoumao-musicfree-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maotoumao-musicfree-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T18:49:49.207Z`  
> **Learning ID**: `LEARN-EVO-maotoumao-musicfree-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), I (Content & Information Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from maotoumao-musicfree-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/maotoumao-musicfree-learnings.md`  
> **Source**: github ([https://github.com/maotoumao/MusicFree](https://github.com/maotoumao/MusicFree))  
> **Source Version**: `c7ba2797`  
> **License**: AGPL-3.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-30T18:49:01.254Z  
> **Learning ID**: `learn-github-maotoumao-musicfree`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): maotoumao/MusicFree

---

## 1. Executive Forensic Architecture & System Mechanics

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                             REACT NATIVE UI LAYER                                │
│        React 19.3.0 | Jotai v3 | FlashList | Reanimated 4.8 | React-Query        │
└───────────────┬───────────────────────────────────────────┬──────────────────────┘
                │ NativeAudioEngineSpec (Codegen)           │ NativeDownloadEngineSpec
                ▼                                           ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                          TURBOMODULE MARSHALING BRIDGE                           │
│  - LatestOnlyMailbox Progress Throttle             - Numeric Guarding & Paths    │
│  - Double-to-Int Floor Bounds Verification         - Maintenance Executor Offload│
└───────────────┬───────────────────────────────────────────┬──────────────────────┘
                │                                           │
                ▼                                           ▼
┌──────────────────────────────────────────────┐ ┌─────────────────────────────────┐
│           AUDIO SUBSYSTEM (Kotlin)           │ │       DOWNLOAD ENGINE (Kotlin)  │
│  - AudioEngine (Process Singleton)           │ │  - OkHttpClient + Range Stream │
│  - Media3 ExoPlayer + MediaLibrarySession    │ │  - CAS State Phase Machine      │
│  - Keep-Alive Controller (Service Pinning)   │ │  - Atomic Rename / Overwrite    │
│  - WakeLock Bridge Compensation              │ │  - ReservedPaths & Capacity Sem │
└───────────────┬──────────────────────────────┘ └────────────────┬────────────────┘
                │ FxRenderersFactory                              │ JNI Call
                ▼                                                 ▼
┌──────────────────────────────────────────────┐ ┌─────────────────────────────────┐
│           AUDIO DSP / FX PIPELINE            │ │       C++ TAGLIB METADATA       │
│  - Custom AudioSink Processing Hook          │ │  - FdGuard RAII Management      │
│  - API 35+ LoudnessCodecController Bypass    │ │  - Direct In-Memory UTF-8 Maps  │
│  - Float Output Suppression (PCM Normalizer) │ │  - Zero-Copy Cover Extraction   │
└──────────────────────────────────────────────┘ └─────────────────────────────────┘
```

### Core Architecture Decoupling
MusicFree separates audio player orchestration from content delivery and parsing. The core application maintains zero built-in music scraping or platform-specific extraction code. Instead, it defines strict data primitives (`MusicItem`, `AudioItem`, `SlotItem`) and delegates stream URL resolution to an external, sandboxed plugin runtime.

The native core is split into four decoupled pillars:
1. **Audio Execution Core (`AudioEngine.kt`)**: A process-level Kotlin singleton encapsulating AndroidX Media3 (ExoPlayer) and `MediaLibrarySession`. It controls a dual-slot buffer (`current` and `next`), handling asynchronous source resolution callbacks to the JavaScript runtime without blocking audio playback.
2. **Audio Tag Modification Engine (`TagEngine.cpp`)**: A native C++ layer leveraging TagLib via raw file descriptors (`fd`) passed through JNI. It enforces strict RAII resource control to prevent file descriptor leaks across cross-compilation targets (Android NDK, Apple toolchains).
3. **Atomic Download Subsystem (`DownloadEngine.kt`)**: A multi-worker, resumable HTTP download manager utilizing atomic compare-and-swap (CAS) transitions. It isolates download file states (`.part` files) from UI re-renders and guards against filesystem race conditions (TOCTOU) during media tagging and publishing.
4. **AppWidget Presentation Plane (`WidgetRenderer.kt`)**: A reactive layout planner that renders RemoteViews across Android versions (Android 12+ breakpoint-based `SizeF` mappings vs. pre-12 conservative bounds), neutralizing visual layout jumps through static height preservation and space-filling blank tokens (`BLANK_LINE`).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Two-Phase Asynchronous Bridge Semaphore with Occurrence Tracking (`slotId` Invariant)
**RULE**:
When an asynchronous native subsystem relies on an external runtime (such as JavaScript, Lua, or WebAssembly) to resolve streaming media resources or mutate volatile state, every task boundary MUST be tagged with a strictly monotonic generation identifier (`slotId` / `occurrenceId`). The native engine MUST reject late-arriving responses whose generation token does not match the live slot, and it MUST NOT invalidate pending tasks on simple metadata updates when the persistent resource identity (`cacheKey`) remains unmodified.

**WHY**:
Network latency variations across asynchronous bridge boundaries create race conditions where a previous media track’s resolution callback finishes *after* the user has already skipped to the next track. Without monotonic generation tagging, the late resolution overrides the new item, loading the incorrect audio stream. Furthermore, blindly canceling pending resolutions upon metadata updates (such as updating artist tags or cover art) causes unnecessary network re-fetches and audio dropouts.

**WHEN TO APPLY**:
Cross-runtime asynchronous delegations (React Native TurboModules, Flutter Platform Channels, Tauri IPC, WebAssembly bridge calls) involving long-running network resolutions and rapid user state transitions.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified in AudioEngine.kt
@Volatile private var slots: List<SlotItem> = emptyList()
private val pending = ConcurrentHashMap<Int, PendingResolve>()
private val requestSeq = AtomicInteger(0)

fun resolveSourceAsync(slot: SlotItem): ResolvedSource? {
    val reqId = requestSeq.incrementAndGet()
    val latch = CountDownLatch(1)
    val pendingResolve = PendingResolve(slot.cacheKey)
    pending[reqId] = pendingResolve

    // Dispatch resolution to JS runtime across bridge
    listener?.onResolveSource(reqId, slot)

    try {
        val resolved = latch.await(15, TimeUnit.SECONDS)
        if (!resolved) throw ResolveException("Timeout waiting for source", slot)
    } finally {
        pending.remove(reqId)
    }

    // Invariant: Verify the slot still exists in the active slots by cacheKey
    val currentSlots = slots
    val isStillValid = currentSlots.any { it.cacheKey == slot.cacheKey && it.slotId == slot.slotId }
    if (!isStillValid) {
        throw CancelledResolveException("Slot became stale during resolution")
    }

    return pendingResolve.result ?: throw ResolveException("Empty resolution", slot)
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Blindly accepting resolution by requestId or cacheKey alone
fun provideSource(requestId: Int, url: String) {
    val req = pending.remove(requestId)
    // BAD: Assumes whatever was resolving still belongs to the active audio pipeline
    player.setMediaItem(MediaItem.fromUri(url)) 
}
```

**VERIFICATION METHOD**:
Execute an automated concurrency test that fires `setAudio(SongA, slotId=1)` followed immediately (<10ms) by `setAudio(SongB, slotId=2)`. Simulate a slow response (500ms) for `SongA` and a fast response (50ms) for `SongB`. Assert that `SongA`'s resolution payload is dropped with `CancelledResolveException` and `SongB` plays without interruption.

---

### 2. Atomic Phase CAS with Worker Quiescence Guard (`Pausing` vs `Paused` Invariant)
**RULE**:
Any multithreaded task management state machine handling file I/O MUST differentiate between a "pausing requested" state and a "worker fully quiescent" state. State transitions MUST proceed through an atomic `Phase` state machine via Compare-And-Swap (CAS), and resume operations MUST be rejected until the active worker thread exits and confirms the `Paused` state.

**WHY**:
If a resume operation starts immediately after a user issues a pause command while the background HTTP/disk worker is still flushing bytes, two concurrent workers will write to the same `.part` file simultaneously. This causes `IOException: File locked`, byte corruption, invalid HTTP range offsets, and broken downloads.

**WHEN TO APPLY**:
Thread-pool file downloaders, background disk persistence workers, database replication pipelines, and audio recording state machines.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified in DownloadEngine.kt
private sealed interface Phase {
    object Active : Phase
    object Pausing : Phase // Worker cancellation requested, worker still unwinding
    object Paused : Phase  // Worker exited run loop; fully quiescent
    object Finalizing : Phase
    data class Done(val outcome: Outcome) : Phase
}

class DownloadTask(...) {
    val phase = AtomicReference<Phase>(Phase.Active)
    @Volatile var call: Call? = null

    fun requestPause(): Boolean {
        // Only Active can transition to Pausing
        if (phase.compareAndSet(Phase.Active, Phase.Pausing)) {
            call?.cancel() // Break network socket read
            return true
        }
        return false
    }

    fun workerExecutionLoop() {
        try {
            // Worker reading stream...
        } finally {
            // Invariant: Atomically transition Pausing -> Paused upon true worker exit
            if (phase.compareAndSet(Phase.Pausing, Phase.Paused)) {
                listener?.onPaused(taskId, attemptId)
            }
        }
    }

    fun resume(newAttemptId: Int, newUrl: String): Boolean {
        // Invariant: STRICTLY forbid resume unless the worker is verifiably Paused
        if (!phase.compareAndSet(Phase.Paused, Phase.Active)) {
            return false // Reject resume; worker is still Pausing or already Finalizing
        }
        this.attemptId = newAttemptId
        this.url = newUrl
        dispatchWorker()
        return true
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Single boolean pause flag with immediate resume capability
class NaiveDownloadTask {
    @Volatile var isPaused = false
    fun pause() {
        isPaused = true
        call?.cancel()
    }
    fun resume() {
        isPaused = false
        // CRITICAL BUG: Previous thread might still be inside OkHttp stream reader,
        // resulting in dual-write byte interleaving on partFile.
        threadPool.execute { doDownload() }
    }
}
```

**VERIFICATION METHOD**:
Implement a stress test invoking `task.pause()` immediately followed by `task.resume()` in alternating threads at 1ms intervals during an active 100MB download. Assert that no two execution threads ever hold open file descriptors or active network streams to the same target `.part` file at any given timestamp.

---

### 3. RAII File Descriptor Delegation Handshake (`FdGuard` Takeover Invariant)
**RULE**:
When transferring an OS file descriptor from a cross-platform boundary (such as Java/JNI or POSIX system calls) into a C++ streaming library (such as TagLib `FileStream`), the receiving function MUST hold the descriptor in an RAII cleanup guard until the stream object explicitly confirms ownership and valid open state (`isOpen() == true`). The guard MUST be released if and only if stream initialization succeeds.

**WHY**:
If `TagLib::FileStream` fails to allocate memory, encounters an invalid format, or throws an unhandled exception before taking complete ownership of the file descriptor via `fdopen()`, the underlying file descriptor remains open in the host process table. In mobile environments where users batch-scan local media libraries, this leaks hundreds of descriptors, exhausting the Linux process table (`EMFILE: Too many open files`) and crashing the application.

**WHEN TO APPLY**:
All C/C++ native integrations (JNI, NAPI, Rust FFI) accepting raw OS resources (`fd`, `HANDLE`, raw pointers) for handoff to third-party parsing libraries.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified in cpp/taglib-engine/TagEngine.cpp
namespace {
void closeFd(int fd) {
#ifdef _WIN32
    _close(fd);
#else
    ::close(fd);
#endif
}

class FdGuard {
public:
    explicit FdGuard(int fd) : fd_(fd) {}
    ~FdGuard() {
        if (fd_ >= 0) {
            closeFd(fd_);
        }
    }
    void release() { fd_ = -1; }
    FdGuard(const FdGuard&) = delete;
    FdGuard& operator=(const FdGuard&) = delete;
private:
    int fd_;
};
} // namespace

ReadResult readTags(int fd) {
    ReadResult r;
    FdGuard guard(fd); // Guard armed immediately upon entry

    // TagLib FileStream attempts to fdopen and manage lifecycle
    TagLib::FileStream stream(fd, /*openReadOnly*/ true);
    if (!stream.isOpen()) {
        r.err = ErrorCode::NotOpen;
        return r; // guard destructor closes fd safely
    }

    // Handshake successful: TagLib's ~FileStream will call fclose()
    guard.release(); 

    TagLib::FileRef f(&stream);
    if (f.isNull()) {
        r.err = ErrorCode::Unsupported;
        return r; // stream destructor safely closes fd
    }
    
    // Tag parsing proceeds...
    return r;
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Assuming constructor success without RAII fallback
ReadResult readTagsUnsafe(int fd) {
    ReadResult r;
    // CRITICAL LEAK: If TagLib::FileStream throws or fails inside constructor before
    // taking ownership, fd is never closed and leaks permanently in the OS.
    TagLib::FileStream stream(fd, true);
    if (!stream.isOpen()) {
        // Developer forgets close(fd) here or exceptions bypass this line
        r.err = ErrorCode::NotOpen;
        return r;
    }
    // ...
}
```

**VERIFICATION METHOD**:
Execute an automated test harness passing invalid/corrupted file descriptors or non-audio file descriptors into `readTags(fd)`. Query `/proc/self/fd/` on Linux/Android before and after 10,000 iterations to verify that the open file descriptor count remains constant.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Hardcoded Source String vs Dynamic Translation in Cover/Selection UI (BUG-I18N-01)
- **Context**: Subsystem: React Native UI Widgets (`CoverStage.tsx`, `NowPlayingPanes.tsx`, `MediaRow.tsx`, `MusicSelectionScreen.tsx`).
- **What Was Expected**: When switching the application interface language to English or Traditional Chinese, local audio file source tags should dynamically display localized text (e.g., "Local" in English, "本機" in Traditional Chinese, "本地" in Simplified Chinese).
- **What Actually Happened**: The platform tag for local songs remained hardcoded to the Chinese string "本地" even when the app was set to English or Traditional Chinese.
- **Evidence in Repo**: Commit `c7ba2797` ("fix(i18n): 本地歌曲来源标签跟随语言显示 (#806)").
- **Root Cause**: The UI components rendered the raw backend property `item.platform` directly inside the `<Tag label={platform} />` component. For local songs, the platform identifier was seeded as the literal Chinese string `"本地"`, bypassing the i18n localization translation hook `useT()`.
- **Remediation Code Diff**:
```tsx
// src/pages/musicDetail/components/CoverStage.tsx
+ import { useT } from '@/i18n';
+ import { sourceLabel } from '@/widgets/sourceLabel';

  export const CoverStage = memo(function CoverStageBase({
      platform,
      maxSize,
  }: CoverStageProps) {
+     const t = useT();
+     const source = platform && sourceLabel(platform, t);
      // ...
-     {platform ? (
+     {source ? (
          <Tag
-             label={platform}
+             label={source}
              tone="cover"
-             accessibilityLabel={platform}
+             accessibilityLabel={source}
              style={styles.platform}
          />
      ) : null}
```
- **Lesson**: Data model entity identifiers (like `item.platform`) must never be mapped directly to user-facing labels. They must pass through a localization mapping transformer `sourceLabel(platform, t)` at the presentation boundary.

---

### Incident 2: Media3 API 35+ `LoudnessCodecController` Codec Leak Crash (BUG-MEDIA3-02)
- **Context**: Subsystem: Native Audio DSP Renderer (`android/app/src/main/java/fun/upup/musicfree/audio/fx/FxRenderersFactory.kt`).
- **What Was Expected**: ExoPlayer track transitions on Android 15 (API 35+) should switch audio tracks cleanly without breaking the audio decoding pipeline.
- **What Actually Happened**: On certain Android 15 devices, switching tracks threw an `IllegalArgumentException` in platform `removeMediaCodec`. The internal ExoPlayer playback thread crashed and stalled, leaking the hardware media codec until the app was force-killed.
- **Evidence in Repo**: Identified in `FxRenderersFactory.kt` referencing internal crash fix #763.
- **Root Cause**: Media3 version 1.5+ automatically enables `LoudnessCodecController` by default on API level 35+. During rapid track teardown and codec reconfiguration, the framework fails to coordinate codec deregistration with the loudness controller, throwing an unhandled `IllegalArgumentException`.
- **Remediation Code Diff**:
```kotlin
// FxRenderersFactory.kt
override fun buildAudioRenderers(
    context: Context,
    extensionRendererMode: Int,
    mediaCodecSelector: MediaCodecSelector,
    enableDecoderFallback: Boolean,
    audioSink: AudioSink,
    eventHandler: Handler,
    eventListener: AudioRendererEventListener,
    out: ArrayList<Renderer>,
) {
    super.buildAudioRenderers(
        context, extensionRendererMode, mediaCodecSelector, enableDecoderFallback,
        audioSink, eventHandler, eventListener, out,
    )
    // Find default MediaCodecAudioRenderer and replace with an instance where
    // loudnessCodecController is explicitly forced to null
    val index = out.indexOfFirst { it is MediaCodecAudioRenderer }
    if (index < 0) return
    out[index] = MediaCodecAudioRenderer(
        context, codecAdapterFactory, mediaCodecSelector, enableDecoderFallback,
        eventHandler, eventListener, audioSink, /* loudnessCodecController = */ null,
    )
}
```
- **Lesson**: Do not blindly accept default renderer decorators in modern Media3 implementations on new Android API boundaries. Explicitly override factory methods to pass `null` to unstable platform controllers if hardware codec lifecycle leaks are detected.

---

### Incident 3: Float Audio Output Custom Processing Pipeline Bypass (BUG-DSP-03)
- **Context**: Subsystem: Native Audio Processing Chain (`FxRenderersFactory.kt`).
- **What Was Expected**: Custom audio equalizers, reverbs, and DSP effects should process high-resolution audio streams (24-bit/32-bit float audio).
- **What Actually Happened**: When high-precision audio input was played, ExoPlayer completely bypassed the custom audio processor pipeline, outputting unprocessed audio directly to the hardware sink.
- **Evidence in Repo**: Comment and configuration in `FxRenderersFactory.kt`.
- **Root Cause**: In Media3 1.10.x, enabling `enableFloatOutput(true)` on `DefaultAudioSink` causes the sink to short-circuit any custom `AudioProcessor` array whenever the input format does not strictly conform to standard 16-bit integer PCM.
- **Remediation Code Diff**:
```kotlin
// FxRenderersFactory.kt
override fun buildAudioSink(
    context: Context,
    enableFloatOutput: Boolean,
    enableAudioOutputPlaybackParams: Boolean,
): AudioSink {
    val builder = DefaultAudioSink.Builder(context)
        // INVARIANT: Float output must remain disabled to prevent Media3
        // from skipping the custom audio processing chain on high-bitrate files
        .setEnableFloatOutput(false)
        .setEnableAudioOutputPlaybackParameters(enableAudioOutputPlaybackParams)

    AudioFx.newProcessor()?.let { builder.setAudioProcessors(arrayOf(it)) }
    return FxAttachTrackingSink(builder.build().also(AudioOutputSwitch::attach))
}
```
- **Lesson**: High-bitrate audio pipelines must enforce 16-bit/standard PCM downsampling prior to entering custom audio processor chains if the underlying audio platform bypasses sinks on floating-point channel configurations.

---

### Incident 4: Background Service Termination & Stale Self-Start Intent during Playback Transition (BUG-SVC-04)
- **Context**: Subsystem: Android Foreground Service Lifecycle (`AudioEngine.kt`).
- **What Was Expected**: When playback transitions from pause to play while the application is backgrounded, the playback notification must remain visible and active.
- **What Actually Happened**: On aggressive OEM Android builds (e.g., Huawei EMUI, Xiaomi HyperOS), the notification abruptly disappeared when transitioning from pause to play in the background ("pause has notification, play has none").
- **Evidence in Repo**: `AudioEngine.kt` keep-alive controller implementation.
- **Root Cause**: `MediaLibrarySession` is managed by a bound service (`MediaSessionService`). In pause mode, the service drops out of the foreground state. If no controller remains actively bound within the process, the OS kills the service. When playback resumes, the self-start intent creates a new service instance with a different UID/hash, causing the OS to treat the notification as stale and withdraw it immediately.
- **Remediation Code Diff**:
```kotlin
// AudioEngine.kt
private var keepAliveController: ListenableFuture<MediaController>? = null
private var keepAliveReleasing = false

fun ensureServiceBound() {
    if (keepAliveController != null || appContext == null) return
    val sessionToken = SessionToken(appContext!!, ComponentName(appContext!!, MusicFreeAudioService::class.java))
    keepAliveController = MediaController.Builder(appContext!!, sessionToken)
        .setListener(keepAliveControllerListener)
        .buildAsync()
}

private val keepAliveControllerListener = object : MediaController.Listener {
    override fun onDisconnected(controller: MediaController) {
        keepAliveController = null
        // Auto-heal: If service was killed by OS while engine is active, immediately rebind
        if (!keepAliveReleasing && player != null) {
            ensureServiceBound()
        }
    }
}
```
- **Lesson**: Bound Android media services must have an in-process `MediaController` pinning their lifecycle across pause/play transitions to prevent the operating system from terminating the background host.

---

### Incident 5: Number Truncation & Unsafe Path Traversal Injection via Bridge (BUG-SEC-05)
- **Context**: Subsystem: React Native Bridge Boundary (`NativeDownloadEngineModule.kt`).
- **What Was Expected**: Download requests with invalid numeric identifiers or relative traversal paths (`../../`) must be rejected at the boundary.
- **What Actually Happened**: `request.getInt("attemptId")` in React Native's bridge silently converts double values to integer via truncation, allowing malformed payload execution. Furthermore, unsanitized strings in `destDir`, `stagingKey`, or `finalName` risked arbitrary file overwrites.
- **Evidence in Repo**: `NativeDownloadEngineModule.kt` validation logic.
- **Root Cause**: React Native represents all JavaScript numbers as `Double` across the bridge. Using `getInt()` directly performs an unchecked C-style cast that discards fractions, masking payload corruption and bypassing security validations.
- **Remediation Code Diff**:
```kotlin
// NativeDownloadEngineModule.kt
// Reject silent truncation: Verify double is finite, non-negative, and strictly integer
val attemptIdRaw = request.getDouble("attemptId")
if (!attemptIdRaw.isFinite() || attemptIdRaw < 0.0 ||
    attemptIdRaw > Int.MAX_VALUE.toDouble() || attemptIdRaw != kotlin.math.floor(attemptIdRaw)
) {
    return promise.reject("invalidRequest", "attemptId must be a non-negative integer")
}
val attemptId = attemptIdRaw.toInt()

if (!File(destDir).isAbsolute) {
    return promise.reject("invalidRequest", "destDir must be absolute")
}
if (!isSafeName(taskId) || !isSafeName(stagingKey) || !isSafeName(finalName)) {
    return promise.reject("invalidRequest", "unsafe file name")
}
```
- **Lesson**: Never trust bridge deserialization primitives. Floating-point numbers crossing foreign function interfaces must undergo strict mathematical verification (`floor(x) == x`, bounds checking) prior to casting.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Bridge Number Parsing Invariant**: JavaScript numbers arriving through React Native's `ReadableMap` are IEEE-754 64-bit floats. Calling `map.getInt(k)` performs a silent truncate: `1.999` becomes `1`. Every integer parameter MUST be extracted using `map.getDouble(k)` followed by:
  ```kotlin
  if (!raw.isFinite() || raw < 0.0 || raw > Int.MAX_VALUE.toDouble() || raw != kotlin.math.floor(raw)) {
      throw IllegalArgumentException("Invalid integer token")
  }
  ```
- **Falsy Conversion vs. Layout Preserving Empty Tokens**: In UI widgets (`WidgetRenderer.kt`), setting an empty string `""` on a `RemoteViews` TextView collapses the view hierarchy on Android, triggering visual vertical displacement during track changes. The code enforces an explicit non-collapsing whitespace constant:
  ```kotlin
  private const val BLANK_LINE = " "
  v.setTextViewText(R.id.title, title.ifEmpty { BLANK_LINE })
  v.setTextViewText(R.id.subtitle, secondLine.ifEmpty { BLANK_LINE })
  ```
- **Safe Boolean Querying in TurboModule Maps**: Querying optional booleans in `ReadableMap` must avoid implicit default falsy evaluation:
  ```kotlin
  val cacheByKey = !source.hasKey("cacheByKey") || source.isNull("cacheByKey") || source.getBoolean("cacheByKey")
  ```

### 2. Infinite Loop & Recursion Guards
- **Suffix Collision Cap**: In `DownloadEngine.kt`, resolving filesystem conflicts via renaming uses a strict linear probe bounded by `MAX_RENAME_SUFFIX`:
  ```kotlin
  private const val MAX_RENAME_SUFFIX = 9999
  // Probe loop
  var suffix = 1
  while (suffix <= MAX_RENAME_SUFFIX) {
      val candidate = File(destDir, "$baseName ($suffix).$ext")
      if (!candidate.exists() && reservedPaths.putIfAbsent(candidate.absolutePath, task) == null) {
          return candidate
      }
      suffix++
  }
  throw TargetExistsException("Suffix search space exhausted")
  ```
- **Integer Overflow Guard in Message Mailboxes**: In `LatestOnlyMailbox`, tracking delivery IDs across continuous progress intervals prevents integer overflow from hitting sign-inversion traps:
  ```kotlin
  private fun deliver(value: T): Delivery<T> {
      nextId = if (nextId == Int.MAX_VALUE) 1 else nextId + 1
      return Delivery(nextId, value).also { inFlight = it }
  }
  ```
- **JS Async Resolution Deadlock Shield**: The native thread waiting for the JS bridge to supply an audio URL must never block indefinitely. In `AudioEngine.kt`:
  ```kotlin
  val resolved = pendingResolve.latch.await(15, TimeUnit.SECONDS)
  if (!resolved) {
      throw ResolveException("Audio source resolution timed out",

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
