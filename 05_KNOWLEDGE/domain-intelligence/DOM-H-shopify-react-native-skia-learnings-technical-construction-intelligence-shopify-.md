# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: shopify-react-native-skia-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "shopify-react-native-skia-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T10:35:55.644Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-shopify-react-native-skia-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [shopify-react-native-skia-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T10:35:55.644Z`  
> **Learning ID**: `LEARN-EVO-shopify-react-native-skia-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from shopify-react-native-skia-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/shopify-react-native-skia-learnings.md`  
> **Source**: github ([https://github.com/Shopify/react-native-skia](https://github.com/Shopify/react-native-skia))  
> **Source Version**: `8fae13fa`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-20T10:35:12.258Z  
> **Learning ID**: `learn-github-wcandillon-react-native-skia`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): wcandillon/react-native-skia

---

## 1. Executive Forensic Architecture & System Mechanics

### Core Mission & Domain Problem
`react-native-skia` integrates Google’s Skia 2D graphic library into React Native across iOS, Android, macOS, Web (CanvasKit/WASM), and desktop environments. The modern iteration (v3) migrates from legacy single-threaded OpenGL/Metal rasterization (Ganesh) to Skia's **Graphite** GPU architecture backed by **Dawn (WebGPU)**. It solves three critical cross-platform rendering challenges:
1. **Zero-Copy Cross-Context Sharing**: Direct resource interchange between Skia 2D surfaces, 3D WebGPU pipelines (e.g., Three.js), and machine learning tensor buffers on the same physical GPU device and texture targets.
2. **Deterministic Multi-Threaded Rendering**: Decoupling React Native’s JavaScript engine thread (Hermes/JSC), the UI main thread, and hardware presentation scheduling without inducing frame drops, JSI thread contention, or Android Application Not Responding (ANR) watchdog aborts.
3. **Platform-Native Vsync Synchronization**: Binding OS-level vertical sync primitives (`CADisplayLink` via Apple `CFRunLoop`, and `AChoreographer` via Android `ALooper`/`eventfd`) directly inside a dedicated, non-blocking C++ presentation worker thread.

```
+-----------------------------------------------------------------------------------------+
|                                JAVASCRIPT / TYPESCRIPT LAYER                           |
|  - React Declarative Virtual Canvas (Fiber Reconciliation / React Native Reanimated)   |
|  - JSI Bindings (Skia C++ Host Objects: SkImage, SkPath, SkSurface, SkParagraph)       |
+--------------------------------------------+--------------------------------------------+
                                             | JSI Direct In-Process Calls
                                             v
+-----------------------------------------------------------------------------------------+
|                                C++ JSI / DISPATCH ENGINE                                |
|  - CustomPropertyManager (Skottie / Lottie property dynamic interceptor)                |
|  - RNSkWorker (Detached background thread: single-job queue for asset decoding)        |
+--------------------------------------------+--------------------------------------------+
                                             | Tasks / Surface Lifecycle
                                             v
+-----------------------------------------------------------------------------------------+
|                           rnsurface::RenderThread (C++ PRESENTATION)                    |
|  - Apple: Dedicated CFRunLoop with CADisplayLink & QOS_CLASS_USER_INTERACTIVE           |
|  - Android: ALooper with AChoreographer & eventfd wakeup (PRIO_PROCESS -4)              |
|  - Bounded Timeout postAndWait: ANR shield & _heldUp state machine                      |
+--------------------------------------------+--------------------------------------------+
                                             | Draw Calls / Commands
                                             v
+-----------------------------------------------------------------------------------------+
|                                 GPU GRAPHITE & DAWN LAYER                               |
|  - Dawn Native Context: Vulkan (Android) / Metal (Apple) / WebGPU (Browser)             |
|  - Color Depth Management: Apple RGBA16Float vs Android RGB10A2Unorm (Banding Guard)   |
|  - Surface State Machine: kNone -> kNoDevice -> kCannotPresent -> kReady                |
+-----------------------------------------------------------------------------------------+
```

### Subsystem Boundaries & Decoupling Invariants
1. **Presentation Separation (`rnsurface::RenderThread`)**: The React Native UI thread never blocks on GPU commands. The library creates an explicit presentation thread per process. Any surface teardown event (e.g., Android `surfaceDestroyed`) communicates via a bounded wait (`postAndWait`). If GPU shader pipeline compilation stalls the thread beyond the threshold, the calling thread does not deadlock: it marks the presentation pipeline as `_heldUp` and immediately yields.
2. **Decoded Resource Isolation (`RNSkia::RNSkWorker`)**: CPU-heavy decoding tasks (decoding animated WebP/GIF/PNG frames) run on an isolated single-threaded task queue (`RNSkWorker`). This protects JS thread framerates from thread-pool explosion and concurrent allocation spikes.
3. **Context Virtualization on Web (`SharedWebGLContext`)**: Browsers impose strict limits on active hardware contexts (typically 16 in Chromium). `react-native-skia` on Web routes all declarative `<Canvas />` instances through a single global CanvasKit WebGL context.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Bounded Cross-Thread Wait with Cascading Timeout Bypass
**RULE**:
When a thread running critical platform lifecycle callbacks (such as UI threads or OS-mediated surface destruction hooks) must synchronize synchronously with a GPU/presentation worker thread, it **MUST NOT** use an unbounded `wait()`, and **MUST NOT** execute redundant waits once a timeout occurs. The caller **MUST** execute a bounded wait (`postAndWait(bound)`) that flags an atomic state variable (`_heldUp`) on timeout. Subsequent sync requests **MUST** bypass waiting immediately and queue asynchronously until the worker catches up and resets the flag.

**WHY**:
On platforms like Android, `surfaceDestroyed()` runs on the main thread and demands surface destruction. However, GPU pipeline compilation (e.g., Vulkan pipeline creation in Dawn/Graphite) can take hundreds of milliseconds. If multiple canvases unmount concurrently while the render thread is compiling shaders, executing individual 50ms waits for each canvas cascades into an aggregate delay exceeding 5000ms, triggering an Android ANR crash.

**WHEN TO APPLY**:
Any cross-thread synchronization pattern where an operating-system UI thread must block on an asynchronous graphics or I/O worker thread.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Pattern derived from packages/skia/cpp/rnsurface/RenderThread.h
#include <atomic>
#include <chrono>
#include <condition_variable>
#include <functional>
#include <memory>
#include <mutex>

class SafeRenderSync {
public:
  bool postAndWait(std::function<void()> task, std::chrono::nanoseconds bound) {
    if (isCurrent()) {
      post(std::move(task));
      return false; // Prevent self-deadlock
    }
    // Fast-path bypass: if already held up, drop synchronous wait immediately
    if (_heldUp.load(std::memory_order_acquire)) {
      post(std::move(task));
      return false;
    }

    struct WaitState {
      std::mutex mtx;
      std::condition_variable cv;
      bool done{false};
      std::atomic<bool> settled{false};
    };

    auto wait = std::make_shared<WaitState>();
    post([this, wait, task = std::move(task)]() {
      // If caller already timed out and settled, this task clears the held-up mark
      if (wait->settled.exchange(true, std::memory_order_acq_rel)) {
        _heldUp.store(false, std::memory_order_release);
      }
      task();
      {
        std::lock_guard<std::mutex> lock(wait->mtx);
        wait->done = true;
      }
      wait->cv.notify_all();
    });

    std::unique_lock<std::mutex> lock(wait->mtx);
    const bool ran = wait->cv.wait_for(lock, bound, [&]() { return wait->done; });
    if (ran) {
      return true;
    }

    // Mark held-up to shield following canvases from ANR
    _heldUp.store(true, std::memory_order_release);
    if (wait->settled.exchange(true, std::memory_order_acq_rel)) {
      // Race check: task completed during timeout handling
      _heldUp.store(false, std::memory_order_release);
    }
    return false;
  }

  void post(std::function<void()> task);
  bool isCurrent() const;

private:
  std::atomic<bool> _heldUp{false};
};
```

**NEGATIVE CONSTRAINT**:
```cpp
// CRITICAL DEFECT: Unbounded or naive linear waiting on GPU thread
void onSurfaceDestroyedBad(std::function<void()> cleanupTask) {
  // ANTI-PATTERN: If GPU worker is locked compiling shaders, main thread
  // hangs forever -> OS kills app via Watchdog / ANR.
  std::mutex m;
  std::condition_variable cv;
  bool done = false;
  
  worker.post([&]() {
    cleanupTask();
    std::lock_guard<std::mutex> lock(m);
    done = true;
    cv.notify_one();
  });
  
  std::unique_lock<std::mutex> lock(m);
  cv.wait(lock, [&]() { return done; }); // FATAL DEADLOCK RISK
}
```

**VERIFICATION METHOD**:
Run unit tests simulating a slow worker (e.g., sleep 200ms) with multiple concurrent calls to `postAndWait(..., 50ms)`. Assert that the first invocation times out after 50ms, while subsequent calls return immediately (`false`), resulting in an aggregate blocking time strictly under 60ms across all callers.

---

### 2. High-Bit-Depth Display Buffer Quantization Prevention
**RULE**:
When rendering high bit-depth Wide Gamut SDR or HDR graphics across hybrid mobile platforms, you **MUST NOT** use a 16-bit floating-point buffer (`RGBA16Float`) on Android. You **MUST** branch texture formats by OS: use `RGBA16Float` with extended sRGB color spaces on Apple platforms, and use packed 10-bit integer format `RGB10A2Unorm` (`kRGBA_1010102_SkColorType`) on Android.

**WHY**:
Android's system compositor (`SurfaceFlinger`) quantizes SDR `float16` buffers during display composition passes, destroying gradients and introducing visible banding artifacts. In contrast, `RGBA_1010102` hardware buffers retain full 10-bit precision throughout composition and enable direct scanout to 10-bit display panels without quantization.

**WHEN TO APPLY**:
Any native graphics engine targeting Android and iOS rendering high-dynamic-range, smooth gradients, or P3 Wide Gamut color profiles via Dawn, Vulkan, or Metal.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Pattern derived from packages/skia/cpp/rnskia/RNDawnUtils.h
#include "include/core/SkColorType.h"
#include "webgpu/webgpu_cpp.h"

#ifdef __APPLE__
static const SkColorType HighBitDepthColorType = kRGBA_F16_SkColorType;
static const wgpu::TextureFormat HighBitDepthTextureFormat = wgpu::TextureFormat::RGBA16Float;
#else
// Android SurfaceFlinger preserves 10-bit unorm without quantizing
static const SkColorType HighBitDepthColorType = kRGBA_1010102_SkColorType;
static const wgpu::TextureFormat HighBitDepthTextureFormat = wgpu::TextureFormat::RGB10A2Unorm;
#endif

inline wgpu::TextureFormat resolveTextureFormat(SkColorType colorType) {
  switch (colorType) {
    case kBGRA_8888_SkColorType:
      return wgpu::TextureFormat::BGRA8Unorm;
    case kRGBA_8888_SkColorType:
      return wgpu::TextureFormat::RGBA8Unorm;
    case kRGBA_F16_SkColorType:
      return wgpu::TextureFormat::RGBA16Float;
    case kRGBA_1010102_SkColorType:
      return wgpu::TextureFormat::RGB10A2Unorm;
    default:
#ifdef __APPLE__
      return wgpu::TextureFormat::BGRA8Unorm;
#else
      return wgpu::TextureFormat::RGBA8Unorm;
#endif
  }
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Uniformly selecting RGBA16Float across all mobile targets
static const wgpu::TextureFormat HighBitDepthFormat = wgpu::TextureFormat::RGBA16Float;
// Result on Android: SurfaceFlinger drops color precision during composition,
// causing extreme banding in low-contrast gradients.
```

**VERIFICATION METHOD**:
Automated GPU pipeline inspector test verifying `VkFormat` on Android devices: assert that the swapchain surface format is `VK_FORMAT_A2R10G10B10_UNORM_PACK32` when high bit depth is requested.

---

### 3. Static Worker / Logging Process-Lifetime Leakage
**RULE**:
Background worker loops and native logging aggregators that run continuously for the entire application lifecycle **MUST** be allocated on the heap via `new` and explicitly detached or leaked. They **MUST NOT** rely on C++ standard static destruction (`static RNSkWorker instance;`).

**WHY**:
During application termination on POSIX/Android/Darwin, the runtime executes static destructors in arbitrary order. If a static background worker tries to join its thread in its destructor, but other interdependent subsystems (allocators, condition variables, logging primitives) have already been torn down, the process deadlocks on exit or crashes with a segmentation violation (`SEGV_MAPERR`).

**WHEN TO APPLY**:
C++ singleton background worker threads, thread pools, and crash/warning ring buffers across shared dynamic libraries (`.so` / `.dylib`).

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Pattern derived from packages/skia/cpp/rnskia/RNSkWorker.h and RNDawnUtils.h
class RNSkWorker {
public:
  static RNSkWorker &getInstance() {
    // Intentionally leaked: process termination reclaims memory cleanly,
    // avoiding static destructor join hangs on app exit.
    static auto *instance = new RNSkWorker();
    return *instance;
  }

  RNSkWorker(const RNSkWorker &) = delete;
  RNSkWorker &operator=(const RNSkWorker &) = delete;

private:
  RNSkWorker() {
    std::thread([this]() { run(); }).detach();
  }

  void run() {
    // Thread loop
  }
};
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Automatic static destruction joining background thread
class BadWorker {
public:
  static BadWorker &getInstance() {
    static BadWorker instance; // Invokes ~BadWorker() at exit
    return instance;
  }
  ~BadWorker() {
    _running = false;
    _cv.notify_all();
    if (_thread.joinable()) {
      _thread.join(); // FATAL: Deadlocks on OS shutdown if dependencies are dead
    }
  }
};
```

**VERIFICATION METHOD**:
Run address sanitizer / thread sanitizer regression tests with rapid `exit(0)` calls immediately after dispatching tasks to `RNSkWorker`. Confirm no aborts or deadlock timeouts during process shutdown.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Animated Image Dynamic Duration Desynchronization & Dropped Final Frames (BUG-SKIA-01)
- **Context**: `packages/skia/src/external/reanimated/useAnimatedImageValue.ts`
- **What Was Expected**: Multi-frame animated images (GIF/WebP) must display every frame for its distinct, encoded duration. For non-repeating animations, playback must halt on the final frame without crashing, decoding past boundaries, or looping back.
- **What Actually Happened**: The hook calculated `frameDuration` once during initial render (`const frameDuration = animatedImage?.currentFrameDuration() || DEFAULT_FRAME_DURATION;`). This caused variable-framerate GIFs to render with uniform pacing, ignored zero-duration fallback frames, and continuously attempted to decode frames beyond the final index, causing dropped frames or rapid resets.
- **Evidence in Repo**: Commit `8fae13fa`, PR `#4619`, test specification `useAnimatedImageValue.spec.tsx`.
- **Root Cause**: The calculation of frame duration was hoisted outside the Reanimated `useFrameCallback` closure, failing to re-evaluate `animatedImage.currentFrameDuration()` after each `decodeNextFrame()` mutation. Additionally, non-repeating animations return negative frame durations (`-1`) on completion, which were not guarded before invoking next-frame decodes.
- **Remediation Code Diff**:
```typescript
// packages/skia/src/external/reanimated/useAnimatedImageValue.ts
-  const frameDuration =
-    animatedImage?.currentFrameDuration() || DEFAULT_FRAME_DURATION;
 
   Rea.useFrameCallback((frameInfo: FrameInfo) => {
     if (!animatedImage) {
       currentFrame.value = null;
       return;
     }
-    if (isPaused.value && lastTimestamp.value !== -1) {
+    // The first frame is decoded with the image: there is nothing to wait for.
+    const isFirstFrame = lastTimestamp.value === -1;
+    if (isPaused.value && !isFirstFrame) {
       return;
     }
     const { timestamp } = frameInfo;
+    if (!isFirstFrame) {
+      // Each frame has its own duration, negative once the animation is over
+      const frameDuration = animatedImage.currentFrameDuration();
+      const elapsed = timestamp - lastTimestamp.value;
+      if (
+        frameDuration < 0 ||
+        elapsed < (frameDuration || DEFAULT_FRAME_DURATION)
+      ) {
+        return;
+      }
+      animatedImage.decodeNextFrame();
+    }
-    const elapsed = timestamp - lastTimestamp.value;
-    if (elapsed < frameDuration) {
-      return;
-    }
-    animatedImage.decodeNextFrame();
     const oldFrame = currentFrame.value;
     currentFrame.value = animatedImage.getCurrentFrame();
     if (oldFrame) {
```
- **Lesson**: Animated sequence consumers must query frame metadata dynamically from the active decoded buffer inside the frame loop. When an asset codec signals completion via sentinel values (`< 0`), the pipeline must halt progression immediately.

---

### Incident 2: Host SIGSEGV on Null Pointer Dereference in `SkImage` Wrapper (BUG-SKIA-02)
- **Context**: `packages/skia/cpp/api/JsiSkImage.h` & `packages/skia/cpp/api/JsiSkSurface.h`
- **What Was Expected**: Methods on `SkImage` (such as `width()`, `height()`, or `readPixels()`) invoked on a null image instance (e.g., `Skia.Image.MakeNull()` or out-of-bounds surface snapshot `surface.makeImageSnapshot(bounds)`) must return fallback defaults (0/null) or throw a catchable JavaScript exception.
- **What Actually Happened**: On Android/iOS, calling `Skia.Image.MakeNull().width()` crashed the application with a fatal segmentation fault:
  `Fatal signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x20 in tid 22449 (mqt_js)`.
- **Evidence in Repo**: Issue `#4553`, Commit fixing null check references in `JsiSkSurface.h#L153-L154` and `Image.ts#L122-L127`.
- **Root Cause**: The C++ JSI host object `JsiSkImage` held a null `sk_sp<SkImage>` pointer. Member method bindings like `width()` invoked `fImage->width()` directly without performing a null check on the underlying smart pointer.
- **Remediation Code Diff**:
```cpp
// packages/skia/cpp/api/JsiSkImage.h
JSI_PROPERTY_GET(width) {
-  return jsi::Value(fImage->width());
+  if (!fImage) {
+    return jsi::Value(0);
+  }
+  return jsi::Value(fImage->width());
}

JSI_HOST_FUNCTION(readPixels) {
+  if (!fImage) {
+    return jsi::Value::null();
+  }
  // Safe extraction of raster/GPU pixels
  ...
}
```
- **Lesson**: JSI C++ host wrappers must never assume the backing native reference (`sk_sp<T>`) is non-null. Null checks must guard every JSI property getter and host function invocation.

---

### Incident 3: Test Failure Obfuscation in Native C++ Test Harness (BUG-SKIA-03)
- **Context**: `packages/skia/cpp-tests/RedrawRequestTest.cpp`, `IdleTaskScheduleTest.cpp`
- **What Was Expected**: Native test runners must emit individual, uniquely identifiable failure descriptions for each discrete assertion to allow continuous integration to isolate regressions instantly.
- **What Actually Happened**: A single assertion message (`FAIL: the request posts a redraw`) was shared across seven distinct assertion points and five iterative test runs. When a check failed, the CI logs gave no line number or contextual clue as to which invariant was violated.
- **Evidence in Repo**: Issue `#4554`.
- **Root Cause**: The test assertion utility `expect(bool condition, const char *what)` printed only a generic user-provided string without stringifying the condition or recording `__LINE__` and `__FILE__`.
- **Remediation Code Diff**:
```cpp
// packages/skia/cpp-tests/HostTestUtils.h
- void expect(bool condition, const char *what) {
-   if (!condition) {
-     std::fprintf(stderr, "FAIL: %s\n", what);
-     failures++;
-   }
- }

+ #define EXPECT(condition, msg) \
+   do { \
+     if (!(condition)) { \
+       std::fprintf(stderr, "FAIL [%s:%d]: (%s) - %s\n", __FILE__, __LINE__, #condition, msg); \
+       failures++; \
+     } \
+   } while (0)
```
- **Lesson**: Native C++ test frameworks must capture source line coordinates (`__LINE__`) and assertion tokens (`#condition`) via preprocessor macros to prevent ambiguous failure reporting in CI environments.

---

### Incident 4: Three.js WebGPU Renderer Memory Leak via Singleton Listeners (BUG-SKIA-04)
- **Context**: `apps/example/src/Examples/WebGPU/components/makeWebGPURenderer.ts`
- **What Was Expected**: Calling `dispose()` on a `THREE.WebGPURenderer` within a dynamic unmounting component must allow V8/Hermes garbage collection to reclaim both the JS renderer instance and the underlying WebGPU hardware resources.
- **What Actually Happened**: Memory usage continuously climbed across component mount/unmount cycles. The entire Three.js scene graph, renderer backend, and GPU device wrappers were permanently retained in memory.
- **Evidence in Repo**: Issue `#445` (react-native-webgpu), `makeWebGPURenderer.ts#L25-L48`.
- **Root Cause**:
  1. Invoking `setAnimationLoop(null)` stops the execution callback, but leaves the internal `requestAnimationFrame` loop active inside Three.js, permanently rooting the closure.
  2. Three's internal `RenderObjects.dispose()` drops its chain maps without unregistering disposal listeners attached to the shared, module-level `QuadMesh` singleton geometry. The stale closures pinned the disposed renderer's backend.
- **Remediation Code Diff**:
```typescript
// apps/example/src/Examples/WebGPU/components/makeWebGPURenderer.ts
export const disposeWebGPURenderer = (renderer: THREE.WebGPURenderer) => {
-  renderer.dispose();
+  renderer.setAnimationLoop(null);
+  renderer.dispose();
+  // Explicitly purge leaked event listeners on module-singleton QuadMesh
+  // eslint-disable-next-line @typescript-eslint/no-explicit-any
+  const quad = new (THREE as any).QuadMesh();
+  const targets = [
+    quad.geometry,
+    quad.geometry.index,
+    ...Object.values(quad.geometry.attributes),
+  ];
+  for (const target of targets) {
+    if (target && target._listeners) {
+      target._listeners = {};
+    }
+  }
};
```
- **Lesson**: Disposing of graphics library renderers requires explicitly auditing and severing event listener graphs bound to static singletons or module-level shared geometry caches.

---

### Incident 5: Unnamed Lottie Node Null Pointer Crash in Property Interception (BUG-SKIA-05)
- **Context**: `packages/skia/cpp/api/third_party/SkottieUtils.cpp`
- **What Was Expected**: When parsing complex Adobe After Effects / Lottie animation trees with Skottie, nodes lacking explicit names (`"nm"` attribute) must be safely skipped by the property inspector.
- **What Actually Happened**: Encountering an unnamed animation node resulted in a native null pointer crash inside `SkStrStartsWith` or `std::string` constructors during property traversal.
- **Evidence in Repo**: `SkottieUtils.cpp#L125-L135`.
- **Root Cause**: `onEnterNode`, `onLeavingNode`, and `acceptKey` accepted a `const char node_name[]` parameter directly from Skottie. When a node lacked an `"nm"` key, Skottie passed `nullptr`. Passing `nullptr` to `std::string(name)` or `SkStrStartsWith(name, ...)` invokes undefined behavior and triggers memory crashes.
- **Remediation Code Diff**:
```cpp
// packages/skia/cpp/api/third_party/SkottieUtils.cpp
std::string CustomPropertyManager::acceptKey(const char *name,
                                             const char *suffix) const {
-  if (!SkStrStartsWith(name, fPrefix.c_str())) {
-    return std::string();
-  }
+  // Unnamed Lottie nodes (no "nm") arrive as nullptr; skip them like a
+  // prefix mismatch instead of passing null to SkStrStartsWith/std::string.
+  if (name == nullptr || !SkStrStartsWith(name, fPrefix.c_str())) {
+    return std::string();
+  }

   return fMode == Mode::kCollapseProperties ? std::string(name)
                                             : fCurrentNode + suffix;
}
```
- **Lesson**: Never assume string pointers passed from third-party AST or node visitors are non-null. Always check for `nullptr` prior to invoking string manipulation functions or standard string constructors.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Null-Terminated String Views (`wgpu::StringView`)**:
  In Dawn/WebGPU C++ APIs, a `wgpu::StringView` uses a sentinel length `wgpu::kStrlen` to designate standard null-terminated C-strings. Constructing a `std::string_view` directly from `view.data` with `view.length` when length is `wgpu::kStrlen` results in reading gigabytes of unmapped memory.
  ```cpp
  // INCORRECT
  std::string bad(view.data, view.length); // Crashes if view.length == wgpu::kStrlen

  // VERIFIED INVARIANT: packages/skia/cpp/rnskia/RNDawnUtils.h
  inline std::string toString(wgpu::StringView view) {
    return std::string(std::string_view(view)); // Correctly handles wgpu::kStrlen
  }
  ```
- **Implicit Falsy Frame Durations (`0` vs `undefined`)**:
  In GIF formats, frame duration can legally be specified as `0ms`. In JavaScript:
  `elapsed < (frameDuration || DEFAULT_FRAME_DURATION)`
  If `frameDuration` is `0`, `0 || DEFAULT_FRAME_DURATION` evaluates to `DEFAULT_FRAME_DURATION` (e.g., 60ms), incorrectly stretching 0ms frames. The check must be:
  `frameDuration !== undefined && frameDuration > 0 ? frameDuration : DEFAULT_FRAME_DURATION`.

---

### 2. Infinite Loop & Recursion Guards
- **Lottie Property Path Stack Maintenance**:
  `CustomPropertyManager::PropertyInterceptor` maintains the current node breadcrumb path during AST recursion via `onEnterNode` and `onLeavingNode`. Unbalanced string pops cause buffer underflows or infinite path concatenation.
  ```cpp
  void onLeavingNode(const char node_name[], PropertyObserver::NodeType) override {
    if (node_name == nullptr) return;
    auto length = strlen(node_name);
    // Boundary check ensures we never substr out of range
    fMgr->fCurrentNode = fMgr->fCurrentNode.length() > length
        ? fMgr->fCurrentNode.substr(0, fMgr->fCurrentNode.length() - length - 1)
        : "";
  }
  ```
- **CFRunLoop and ALooper Teardown Invariant**:
  When shutting down `RenderThread`, setting `_stopping.store(true)` is insufficient to terminate the loop if it is waiting on an empty queue. The thread will hang indefinitely. Teardown must set the flag and immediately signal the waking mechanism (`wake()` via `CFRunLoopWakeUp` or `eventfd_write`).

---

### 3. UI & UX Micro-Mechanics
- **Web Context Churn Past Browser Caps**:
  Browsers limit WebGL contexts to 16. To prevent context churn when mounting and unmounting canvases:
  1. A single shared context (`peekSharedWebGLContext`) handles all active drawings.
  2. Canvas mount operations must attach to the shared context rather than initializing new context instances.
  3. When an OS GPU reset occurs, the context fires `webglcontextlost`. The application must cache the `WEBGL_lose_context` extension while healthy; querying `getExtension()` on an already-lost context returns `null`, preventing context restoration.

---

### 4. Backend Concurrency & Memory Safety
- **CoreFoundation Autorelease Pool Per Loop Turn**:
  On Apple platforms, background presentation threads do not have an automatic `NSAutoreleasePool` managed by `NSApplication`/`UIApplication`. Every turn of `CFRunLoopRunInMode` and every execution of a run loop source callback leaks autoreleased Objective-C objects if an explicit pool is not managed:
  ```cpp
  // packages/skia/cpp/rnsurface/RenderThread.h
  context.perform = [](void *info) {
    auto *self = static_cast<RenderThread *>(info);
    void *pool = objc_autoreleasePoolPush();
    self->drain();
    objc_autoreleasePoolPop(pool);
  };
  ```

---

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Bounded Error Ring Buffers**:
  Native logging callbacks from drivers (like Dawn's `onInstanceLog`) can emit

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
