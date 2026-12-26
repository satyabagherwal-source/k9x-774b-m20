# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: runanywhereai-runanywhere-sdks-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "runanywhereai-runanywhere-sdks-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T22:09:49.938Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-runanywhereai-runanywhere-sdks-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [runanywhereai-runanywhere-sdks-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T22:09:49.938Z`  
> **Learning ID**: `LEARN-EVO-runanywhereai-runanywhere-sdks-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), C (Market & Business Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from runanywhereai-runanywhere-sdks-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/runanywhereai-runanywhere-sdks-learnings.md`  
> **Source**: github ([https://github.com/RunanywhereAI/runanywhere-sdks](https://github.com/RunanywhereAI/runanywhere-sdks))  
> **Source Version**: `f12a6e8c`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T22:08:49.968Z  
> **Learning ID**: `learn-github-runanywhereai-runanywhere-sdks`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): RunanywhereAI/runanywhere-sdks

> **Canonical Artifact**: `07_PROJECT_LEARNING/runanywhereai-runanywhere-sdks-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/RunanywhereAI/runanywhere-sdks](https://github.com/RunanywhereAI/runanywhere-sdks))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-26T22:08:49.960Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `RunanywhereAI/runanywhere-sdks`
- **Description**: Production ready toolkit to run AI locally
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 10362 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `bindings/electron/example/src/renderer.ts`
```
/**
 * Renderer. One prompt box, one button, one streamed answer.
 *
 * Everything reaches the SDK through `window.runanywhere`, which the SDK's own
 * preload publishes. The page never loads the native addon and never sequences a
 * download or a load: naming the model is enough.
 */
import type { GenerationEvent, RunAnywhereApi } from '@runanywhere/electron';

/**
 * What the SDK's preload publishes, narrowed to what this app uses.
 *
 * The core members are FUNCTIONS rather than the facade's getters because
 * contextBridge clones what it exposes — a getter would be read once, before
 * `initialize()` had anything to report.
 */
interface RunAnywhereBridge {
  /** Brings up the native runtime and seeds the staged catalog into commons. */
  initialize(secureDir?: string, baseDir?: string): Promise<void>;
  /** This app's staged table, read back for its ids. */
  catalog(): Readonly<Record<string, unknown>>;
  llm: RunAnywhereApi['llm'];
}

declare global {
  interface Window {
    readonly runanywhere: RunAnywhereBridge;
  }
}

function element<T extends HTMLElement>(id: string): T {
  const found = document.getElementById(id);
  if (!found) throw new Error(`Missing #${id} in index.html`);
  return found as T;
}

const promptEl = element<HTMLTextAreaElement>('prompt');
const generateEl = element<HTMLButtonElement>('generate');
const statusEl = element<HTMLParagraphElement>('status');
const outputEl = element<HTMLPreElement>('output');

function setStatus(message: string): void {
  statusEl.textContent = message;
}

function describe(error: unknown): string {
  return error instanceof Error ? error.message : String(error);
}

/** The single row `src/catalog.ts` stages; the SDK fetches it on first use. */
function modelId(): string {
  const [id] = Object.keys(window.runanywhere.catalog());
  if (!id) throw new Error('the preload staged no catalog rows');
  return id;
}

function render(event: GenerationEvent): void {
  // Only the three arms this UI has something to say about; `started`, `usage`
  // and the tool arms are streamed too and simply need no rendering here.
  if (event.type === 'textDelta') {
    outputEl.textContent += event.text;
  } else if (event.type === 'completed') {
    setStatus(
      `Done — ${event.result.outputTokens} tokens at ${event.result.tokensPerSecond.toFixed(1)} tok/s.`
    );
  } else if (event.type === 'failed') {
    setStatus(`Generation failed: ${event.error.message}`);
  }
}

/** Stream one answer. The first run also downloads and loads the model. */
async function generate(): Promise<void> {
  const prompt = promptEl.value.trim();
  if (!prompt) return;

  generateEl.disabled = true;
  outputEl.textContent = '';
  setStatus('Generating (the first run downloads the model)…');

  try {
    const stream = window.runanywhere.llm.generateStream(prompt, {
      model: modelId(),
      maxOutputTokens: 128,
    });
    // contextBridge's structured clone drops symbol keys, so `for await` cannot
    // iterate a bridged stream. Drive `next()` by hand instead.
    for (;;) {
      const step = await stream.next();
      if (step.done) break;
      render(step.value);
    }
  } catch (error) {
    setStatus(`Generation failed: ${describe(error)}`);
  } finally {
    generateEl.disabled = false;
  }
}

generateEl.addEventListener('click', () => {
  void generate();
});

// `initialize()` waits for the MessagePort the main process brokers in, so there
// is nothing to sequence ahead of it.
window.runanywhere.initialize().then(
  () => {
    generateEl.disabled = false;
    setStatus('Ready.');
  },
  (error: unknown) => setStatus(`Startup failed: ${describe(error)}`)
);

```

### Core Architecture Module: `bindings/electron/src/backend/engines.ts`
```
// engines.ts — runtime engine-registry helpers for the thin-addon / core-alone path.
//
// Fat builds statically link backends into runanywhere_native.node; thin builds
// load librunanywhere_* via rac_registry_load_plugin. When thin + zero plugins,
// initialize() must still succeed, but ensure()/capability probes throw a typed
// SDKException (never a crash). B5 wires capabilities() fully; this module is
// the shared probe both paths use.

import type { UnavailablePlugin } from '../bridge';
import { SDKException } from '../errors';
import { InferenceFramework } from '../api/types';
import type { UnavailableCapability } from '../api/types';
import { BackendPluginId } from './plugin-registry';

/**
 * What is serving right now — all a routing decision needs.
 *
 * Kept separate from {@link EngineRegistrySnapshot} so the load-path guards
 * below depend only on this: whether a backend failed is irrelevant to "can I
 * load a model", and a guard that demanded the failure list too would force
 * every caller to fetch data it does not use.
 */
export interface RegisteredEngines {
  /** True when the .node was built with RAC_ELECTRON_THIN_ADDON. */
  readonly thinAddon: boolean;
  /** Engine names currently in commons' plugin registry (`listPlugins()`). */
  readonly pluginNames: readonly string[];
}

/** Snapshot used by capabilities probes: what serves, plus what failed. */
export interface EngineRegistrySnapshot extends RegisteredEngines {
  /**
   * Backends that tried to register and were refused
   * (`listUnavailablePlugins()`). Empty on a healthy build. Kept beside
   * `pluginNames` because "what is serving" and "what is broken" are two
   * halves of the same answer — without this half, a backend that failed to
   * load is indistinguishable from one the app never asked for.
   */
  readonly unavailablePlugins: readonly UnavailablePlugin[];
}

/**
 * Map registry / package ids to {@link InferenceFramework} values.
 * Unknown names are ignored (cloud/mlx shells, test plugins, …).
 */
export function frameworksFromPluginNames(
  names: readonly string[]
): readonly InferenceFramework[] {
  const out: InferenceFramework[] = [];
  const seen = new Set<InferenceFramework>();
  for (const raw of names) {
    const id = normalizePluginName(raw);
    const framework = frameworkForPluginId(id);
    if (framework === undefined || seen.has(framework)) continue;
    seen.add(framework);
    out.push(framework);
  }
  return out;
}

function normalizePluginName(name: string): string {
  const trimmed = name.trim().toLowerCase();
  // Accept "llamacpp", "runanywhere_llamacpp", "librunanywhere_llamacpp".
  const stripped = trimmed
    .replace(/^lib/, '')
    .replace(/^runanywhere_/, '');
  return stripped;
}

function frameworkForPluginId(id: string): InferenceFramework | undefined {
  switch (id) {
    case BackendPluginId.LlamaCPP:
    case 'llama.cpp':
    case 'llama_cpp':
      return InferenceFramework.LLAMA_CPP;
    case BackendPluginId.ONNX:
      return InferenceFramework.ONNX;
    case BackendPluginId.Sherpa:
    case 'sherpa-onnx':
      return InferenceFramework.SHERPA;
    // The engine's CMake target is rac_backend_qhexrt, so a registry that
    // reports the target stem rather than the plugin stem still maps here.
    case BackendPluginId.QHexRT:
    case 'rac_backend_qhexrt':
      return InferenceFramework.QHEXRT;
    // The engine's identity is `neurt`; the FRAMEWORK it executes is Core ML
    // (see `@runanywhere/electron-neurt`'s README) — same distinction as
    // qhexrt's target-stem alias above.
    case BackendPluginId.NeuRT:
    case 'rac_backend_neurt':
      return InferenceFramework.COREML;
    default:
      return undefined;
  }
}

/** Fat-addon default: all three engines are linked into the .node. */
export const FAT_ADDON_FRAMEWORKS: readonly InferenceFramework[] = [
  InferenceFramework.LLAMA_CPP,
  InferenceFramework.ONNX,
  InferenceFramework.SHERPA,
];

/**
 * {@link RegisteredEngines} plus the ledger, when the caller has it.
 *
 * The ledger is optional rather than required so the load-path guards keep
 * their narrower dependency: {@link EngineRegistrySnapshot} satisfies this
 * type, and a caller that only knows what is registered still gets an answer.
 */
type BackendQuery = RegisteredEngines & {
  readonly unavailablePlugins?: readonly UnavailablePlugin[];
};

/**
 * Backends this process can actually reach.
 *
 * Thin + empty registry → `[]` (core-alone). Fat starts from the compile-time
 * set, because a statically linked engine is a fact about the binary that is
 * true even before `initialize()` has populated the registry.
 *
 * Then the ledger subtracts. A statically linked backend can still be REFUSED
 * at registration (a stub build whose `capability_check` declines, an
 * unsupported machine) — and `UnavailablePlugin.path` is empty for exactly
 * that case, so there is no path to filter on, only the name. Without this
 * subtraction a refused engine is reported as both available (its modalities)
 * and unavailable (the ledger entry) in the same capability snapshot, which is
 * worse than either answer alone: an app that trusts `modalities` calls a
 * feature that cannot work.
 */
export function backendsForRegistry(snapshot: BackendQuery): readonly InferenceFramework[] {
  const base = snapshot.thinAddon
    ? frameworksFromPluginNames(snapshot.pluginNames)
    : FAT_ADDON_FRAMEWORKS;
  const refused = snapshot.unavailablePlugins;
  if (refused === undefined || refused.length === 0) return base;
  const refusedFrameworks = new Set(frameworksFromPluginNames(refused.map((p) => p.name)));
  if (refusedFrameworks.size === 0) return base;
  // The registry is the stronger witness. Commons drops a ledger entry the
  // moment the same name registers successfully
  // (`rac_plugin_availability_forget`), so a framework in BOTH lists is
  // serving — a stale entry must never retract a backend that answers.
  const serving = new Set(frameworksFromPluginNames(snapshot.pluginNames));
  return base.filter((framework) => !refusedFrameworks.has(framework) || serving.has(framework));
}

/**
 * `rac_result_t` values a refused backend actually comes back with, in the
 * words an app can show a user. Anything else falls back to the raw code —
 * better an unfamiliar number than a confident wrong explanation.
 */
const UNAVAILABLE_REASONS: ReadonlyMap<number, string> = new Map([
  // RAC_ERROR_CAPABILITY_UNSUPPORTED
  [
    -811,
    'the plugin declined registration (capability_check) — this build of the backend ' +
      'was compiled without its engine, or the hardware does not support it',
  ],
  // RAC_ERROR_PLUGIN_LOAD_FAILED
  [
    -820,
    'the plugin library could not be loaded (missing file, wrong architecture, or unresolved symbols)',
  ],
  // RAC_ERROR_ABI_VERSION_MISMATCH
  [-810, 'the plugin was built against a different plugin ABI than this SDK'],
  // RAC_ERROR_BACKEND_UNAVAILABLE
  [-604, 'the backend reported itself unavailable on this machine'],
]);

/**
 * Render commons' unavailability ledger as capability entries.
 *
 * This is what turns "speech silently does nothing" into "sherpa is
 * unavailable, and here is why" at the one place apps already look.
 */
export function unavailableCapabilities(
  plugins: readonly UnavailablePlugin[]
): UnavailableCapability[] {
  return plugins.map((plugin) => ({
    name: `backend:${plugin.name}`,
    reason:
      UNAVAILABLE_REASONS.get(plugin.status) ??
      `the plugin failed to register (rac_result_t ${plugin.status})`,
  }));
}

/** Typed failure when a thin core has no registered engines. */
export function noBackendEnginesException(): SDKException {
  return SDKException.noBackendEngines();
}

/**
 * Guard for model load / ensure paths.
 * Fat addons always pass. Thin addons with an empty registry throw
 * {@link noBackendEnginesException}.
 */
export function assertBackendEnginesRegistered(snapshot: RegisteredEngines): void {
  if (!snapshot.thinAddon) return;
  if (snapshot.pluginNames.length > 0) return;
  throw noBackendEnginesException();
}

```

### Core Architecture Module: `bindings/kotlin/modules/runanywhere-core-llamacpp/src/main/kotlin/com/runanywhere/sdk/llm/llamacpp/LlamaCPP.kt`
```
package com.runanywhere.sdk.llm.llamacpp

import com.runanywhere.sdk.infrastructure.logging.SDKLogger
import com.runanywhere.sdk.native.bridge.RunAnywhereBridge
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock

/**
 * LlamaCPP module for LLM text generation.
 *
 * Provides large language model capabilities using llama.cpp
 * with GGUF models and Metal/GPU acceleration.
 *
 * This is a thin wrapper that calls C++ backend registration.
 * All business logic is handled by the C++ commons layer.
 *
 * ## Registration
 *
 * ```kotlin
 * import com.runanywhere.sdk.llm.llamacpp.LlamaCPP
 *
 * // Register the backend (suspend, called once during SDK bootstrap)
 * LlamaCPP.register()
 * ```
 *
 * ## Usage
 *
 * LLM services are accessed through the main SDK APIs - the C++ backend handles
 * service creation and lifecycle internally:
 *
 * ```kotlin
 * // Generate text via public API
 * val response = RunAnywhere.generate("Hello!")
 *
 * // Stream text via public API
 * RunAnywhere.generateStream("Tell me a story").collect { event ->
 *     if (!event.is_final) print(event.token_)
 * }
 * ```
 *
 * Matches iOS LlamaCPP.swift exactly.
 */
object LlamaCPP {
    private val logger = SDKLogger.llamacpp

    // MARK: - Module Info

    /** Current version of the LlamaCPP Runtime module */
    const val version = "2.0.0"

    /** LlamaCPP library version (underlying C++ library) */
    const val llamaCppVersion = "runanywhere-v1.2.0.1"

    /** Human-readable module name (LlamaCPP). */
    const val moduleName: String = "LlamaCPP"

    // MARK: - Registration State

    @Volatile
    private var isRegistered = false
    private val registrationMutex = Mutex()
    private val registrationLock = Any()

    // MARK: - Registration

    /**
     * Register LlamaCPP backend with the C++ service registry.
     *
     * Mirrors iOS `LlamaCPP.register()`. The unified `rac_backend_llamacpp_register()`
     * registers a single vtable that exposes both LLM and VLM modality slots, so
     * there is no separate VLM registration step.
     * Suspend so that callers can await module bootstrap from a coroutine scope.
     */
    suspend fun register() {
        registrationMutex.withLock {
            registerInternal()
        }
    }

    /**
     * Unregister the LlamaCPP backend from C++ registry.
     */
    suspend fun unregister() {
        registrationMutex.withLock {
            if (!isRegistered) return

            unregisterNative()
            isRegistered = false
            logger.info("LlamaCPP backend unregistered")
        }
    }

    private fun registerInternal() {
        if (isRegistered) {
            logger.debug("LlamaCPP already registered, returning")
            return
        }

        logger.info("Registering LlamaCPP backend with C++ registry...")

        val result = registerNative()

        // Success or already registered is OK
        if (result != 0 && result != -4) { // RAC_ERROR_MODULE_ALREADY_REGISTERED = -4
            logger.error("LlamaCPP registration failed with code: $result")
            // Don't throw - registration failure shouldn't crash the app
            return
        }

        isRegistered = true
        logger.info("LlamaCPP backend registered successfully (covers both LLM and VLM)")
    }

    // `canHandle(modelId)` deleted per gaps/kotlin.md — mirrors
    // SWIFT-DUP-CANHANDLE. The C++ plugin router (`rac_router_*`) is the
    // only routing authority; Kotlin-side file-extension matching was never
    // called from the dispatch path and could drift from C++ format tables.

    // MARK: - Auto-Registration

    /**
     * Enable auto-registration for this module.
     * Access this property to trigger C++ backend registration.
     */
    val autoRegister: Unit by lazy {
        synchronized(registrationLock) {
            registerInternal()
        }
    }
}

private val logger = SDKLogger.llamacpp

/**
 * JVM/Android implementation of LlamaCPP native registration.
 *
 * Uses the self-contained LlamaCPPBridge to register the backend,
 * mirroring the Swift LlamaCPPBackend XCFramework architecture.
 *
 * The LlamaCPP module has its own JNI library (librac_backend_llamacpp_jni.so)
 * that provides backend registration, separate from the main commons JNI.
 */
internal fun LlamaCPP.registerNative(): Int {
    logger.debug("Ensuring commons JNI is loaded for service registry")
    // Ensure commons JNI is loaded first (provides service registry)
    RunAnywhereBridge.ensureNativeLibraryLoaded()

    logger.debug("Loading dedicated LlamaCPP JNI library")
    // Load and use the dedicated LlamaCPP JNI
    if (!LlamaCPPBridge.ensureNativeLibraryLoaded()) {
        logger.error("Failed to load LlamaCPP native library")
        throw UnsatisfiedLinkError("Failed to load LlamaCPP native library")
    }

    logger.debug("Calling native register")
    val result = LlamaCPPBridge.nativeRegister()
    logger.debug("Native register returned: $result")
    return result
}

/**
 * JVM/Android implementation of LlamaCPP native unregistration.
 */
internal fun LlamaCPP.unregisterNative(): Int {
    logger.debug("Calling native unregister")
    val result = LlamaCPPBridge.nativeUnregister()
    logger.debug("Native unregister returned: $result")
    return result
}

```

### Core Architecture Module: `bindings/kotlin/modules/runanywhere-core-llamacpp/src/main/kotlin/com/runanywhere/sdk/llm/llamacpp/LlamaCPPBridge.kt`
```
/*
 * Copyright 2026 RunAnywhere SDK
 * SPDX-License-Identifier: Apache-2.0
 *
 * LlamaCPP Native Bridge
 *
 * Self-contained JNI bridge for the LlamaCPP backend module.
 * This mirrors the Swift LlamaCPPBackend XCFramework architecture.
 *
 * The native library (librac_backend_llamacpp_jni.so) contains:
 * - rac_backend_llamacpp_register()
 * - rac_backend_llamacpp_unregister()
 */

package com.runanywhere.sdk.llm.llamacpp

import com.runanywhere.sdk.infrastructure.logging.SDKLogger

/**
 * Native bridge for LlamaCPP backend registration.
 *
 * This object handles loading the LlamaCPP-specific JNI library and provides
 * JNI methods for backend registration with the C++ service registry.
 *
 * Architecture:
 * - librac_backend_llamacpp_jni.so - LlamaCPP JNI (this bridge)
 * - Links to librac_backend_llamacpp.so - LlamaCPP C++ backend
 * - Links to librac_commons.so - Commons library with service registry
 */
internal object LlamaCPPBridge {
    private val logger = SDKLogger.llamacpp

    @Volatile
    private var nativeLibraryLoaded = false

    private val loadLock = Any()

    /**
     * Ensure the LlamaCPP JNI library is loaded.
     *
     * Loads librac_backend_llamacpp_jni.so and its dependencies:
     * - librac_backend_llamacpp.so (LlamaCPP C++ backend)
     * - librac_commons.so (commons library - must be loaded first)
     * - librunanywhere_llamacpp.so (from runanywhere-core)
     *
     * @return true if loaded successfully, false otherwise
     */
    fun ensureNativeLibraryLoaded(): Boolean {
        if (nativeLibraryLoaded) return true

        synchronized(loadLock) {
            if (nativeLibraryLoaded) return true

            logger.info("Loading LlamaCPP native library...")

            try {
                // The main SDK's librunanywhere_jni.so must be loaded first
                // (provides librac_commons.so with service registry).
                // The LlamaCPP JNI provides backend registration functions.
                System.loadLibrary("rac_backend_llamacpp_jni")
                nativeLibraryLoaded = true
                logger.info("LlamaCPP native library loaded successfully")
                return true
            } catch (e: UnsatisfiedLinkError) {
                logger.error("Failed to load LlamaCPP native library: ${e.message}", throwable = e)
                return false
            } catch (e: Exception) {
                logger.error("Unexpected error loading LlamaCPP native library: ${e.message}", throwable = e)
                return false
            }
        }
    }

    /**
     * Check if the native library is loaded.
     */
    val isLoaded: Boolean
        get() = nativeLibraryLoaded

    // ==========================================================================
    // JNI Methods
    // ==========================================================================

    /**
     * Register the LlamaCPP backend with the C++ service registry.
     *
     * @return 0 (RAC_SUCCESS) on success, error code on failure
     */
    @JvmStatic
    external fun nativeRegister(): Int

    /**
     * Unregister the LlamaCPP backend from the C++ service registry.
     *
     * @return 0 (RAC_SUCCESS) on success, error code on failure
     */
    @JvmStatic
    external fun nativeUnregister(): Int
}

```

### Core Architecture Module: `bindings/kotlin/modules/runanywhere-core-onnx/src/main/kotlin/com/runanywhere/sdk/core/onnx/ONNX.kt`
```
package com.runanywhere.sdk.core.onnx

import com.runanywhere.sdk.infrastructure.logging.SDKLogger
import com.runanywhere.sdk.native.bridge.RunAnywhereBridge
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock

/**
 * ONNX Runtime module for embedding services.
 *
 * Provides text-embedding capabilities using ONNX Runtime with models like
 * all-MiniLM. Speech primitives (STT/TTS/VAD) are served by the sherpa module.
 *
 * This is a thin wrapper that calls C++ backend registration.
 * All business logic is handled by the C++ commons layer.
 *
 * ## Registration
 *
 * ```kotlin
 * import com.runanywhere.sdk.core.onnx.ONNX
 *
 * // Register the backend (suspend, called once during SDK bootstrap)
 * ONNX.register()
 * ```
 *
 * ## Usage
 *
 * Services are accessed through the main SDK APIs - the C++ backend handles
 * service creation and lifecycle internally:
 *
 * ```kotlin
 * // Embeddings via public API
 * val embedding = RunAnywhere.embed(text, modelId = "all-minilm-l6-v2")
 * ```
 *
 * Matches iOS ONNX.swift exactly.
 */
object ONNX {
    private val logger = SDKLogger.onnx

    // MARK: - Module Info

    /** Current version of the ONNX Runtime module */
    const val version = "2.0.0"

    /** ONNX Runtime library version (underlying C library) */
    const val onnxRuntimeVersion = "1.28.0"

    /** Human-readable module name (ONNX). */
    const val moduleName: String = "ONNX"

    // MARK: - Registration State

    @Volatile
    private var isRegistered = false

    @Volatile
    private var isSherpaRegistered = false
    private val registrationMutex = Mutex()
    private val registrationLock = Any()

    // MARK: - Registration

    /**
     * Register ONNX backend with the C++ service registry.
     *
     * Calls `rac_backend_onnx_register()` to register the ONNX embedding
     * provider with the C++ commons layer. Suspend so that callers can
     * await module bootstrap from a coroutine scope.
     */
    suspend fun register() {
        registrationMutex.withLock {
            registerInternal()
        }
    }

    /**
     * Unregister the ONNX backend from C++ registry.
     */
    suspend fun unregister() {
        registrationMutex.withLock {
            if (!isRegistered) return

            if (isSherpaRegistered) {
                unregisterSherpaNative()
                isSherpaRegistered = false
                logger.info("Sherpa backend unregistered")
            }

            if (isRegistered) {
                unregisterNative()
                isRegistered = false
                logger.info("ONNX backend unregistered")
            }
        }
    }

    private fun registerInternal() {
        if (isRegistered) {
            logger.debug("ONNX already registered, returning")
            return
        }

        logger.info("Registering ONNX backend with C++ registry...")

        val result = registerNative()

        // Success or already registered is OK
        if (result != 0 && result != -4) { // RAC_ERROR_MODULE_ALREADY_REGISTERED = -4
            logger.error("ONNX registration failed with code: $result")
            // Don't throw - registration failure shouldn't crash the app
            return
        }

        isRegistered = true
        logger.info("ONNX backend registered successfully (embeddings)")
    }

    internal fun markSherpaRegistered() {
        isSherpaRegistered = true
    }

    // `canHandleSTT` / `canHandleTTS` / `canHandleVAD` deleted per
    // gaps/kotlin.md — mirrors SWIFT-DUP-CANHANDLE. The C++ plugin router
    // (`rac_router_*` / `rac_plugin_route`) is the only routing authority;
    // Kotlin-side substring matching was never called from the dispatch path.

    // MARK: - Auto-Registration

    /**
     * Enable auto-registration for this module.
     * Access this property to trigger C++ backend registration.
     */
    val autoRegister: Unit by lazy {
        synchronized(registrationLock) {
            registerInternal()
        }
    }
}

private val logger = SDKLogger.onnx

/**
 * JVM/Android implementation of ONNX native registration.
 *
 * Uses the self-contained ONNXBridge to register the backend,
 * mirroring the Swift ONNXBackend XCFramework architecture.
 *
 * The ONNX module has its own JNI library (librac_backend_onnx_jni.so)
 * that provides backend registration, separate from the main commons JNI.
 */
internal fun ONNX.registerNative(): Int {
    logger.debug("Ensuring commons JNI is loaded for service registry")
    // Ensure commons JNI is loaded first (provides service registry)
    RunAnywhereBridge.ensureNativeLibraryLoaded()

    logger.debug("Loading ONNX JNI library")
    // Load and use the dedicated ONNX JNI
    if (!ONNXBridge.ensureNativeLibraryLoaded()) {
        logger.error("Failed to load ONNX native library")
        throw UnsatisfiedLinkError("Failed to load ONNX native library")
    }

    logger.debug("Calling native ONNX register")
    val result = ONNXBridge.nativeRegister()
    logger.debug("Native ONNX register returned: $result")

    if (ONNXBridge.isSherpaLoaded) {
        val sherpaResult = ONNXBridge.nativeRegisterSherpa()
        if (sherpaResult == 0 || sherpaResult == -4) {
            ONNX.markSherpaRegistered()
            logger.info("Sherpa backend registered successfully")
        } else {
            logger.warning("Sherpa registration returned code: $sherpaResult")
        }
    } else {
        logger.info("Sherpa backend library not packaged; continuing with ONNX backend only")
    }
    return result
}

/**
 * JVM/Android implementation of ONNX native unregistration.
 */
internal fun ONNX.unregisterNative(): Int {
    logger.debug("Calling native ONNX unregister")
    val result = ONNXBridge.nativeUnregister()
    logger.debug("Native ONNX unregister returned: $result")
    return result
}

internal fun ONNX.unregisterSherpaNative(): Int {
    logger.debug("Calling native Sherpa unregister")
    val result = ONNXBridge.nativeUnregisterSherpa()
    logger.debug("Native Sherpa unregister returned: $result")
    return result
}

```

### Core Architecture Module: `bindings/kotlin/modules/runanywhere-core-onnx/src/main/kotlin/com/runanywhere/sdk/core/onnx/ONNXAndroidInit.kt`
```
/*
 * Copyright 2026 RunAnywhere SDK
 * SPDX-License-Identifier: Apache-2.0
 *
 * Android-specific initialization for ONNX module.
 */

package com.runanywhere.sdk.core.onnx

import android.content.Context
import android.util.Log
import java.lang.ref.WeakReference

/**
 * Android-specific initialization for ONNX module.
 *
 * Usage:
 * ```kotlin
 * AndroidPlatformContext.initialize(this)
 * ONNXAndroid.initialize(this)
 * ONNX.register()
 * ```
 */
object ONNXAndroid {
    private const val TAG = "ONNXAndroid"

    @Volatile
    private var contextRef: WeakReference<Context>? = null

    @Volatile
    private var isInitialized = false

    /**
     * Initialize the ONNX Android module.
     *
     * @param context Application context
     */
    @JvmStatic
    fun initialize(context: Context) {
        if (isInitialized) {
            Log.d(TAG, "ONNXAndroid already initialized")
            return
        }

        Log.i(TAG, "Initializing ONNX Android module")

        contextRef = WeakReference(context.applicationContext)
        isInitialized = true
        Log.i(TAG, "ONNX Android module initialized")
    }

    @JvmStatic
    fun getContext(): Context? = contextRef?.get()

    @JvmStatic
    fun isInitialized(): Boolean = isInitialized
}

```

### Core Architecture Module: `bindings/kotlin/modules/runanywhere-core-onnx/src/main/kotlin/com/runanywhere/sdk/core/onnx/ONNXBridge.kt`
```
/*
 * Copyright 2026 RunAnywhere SDK
 * SPDX-License-Identifier: Apache-2.0
 *
 * ONNX Native Bridge
 *
 * Self-contained JNI bridge for the ONNX backend module.
 * This mirrors the Swift ONNXBackend XCFramework architecture.
 *
 * The native library (librac_backend_onnx_jni.so) contains:
 * - rac_backend_onnx_register()
 * - rac_backend_onnx_unregister()
 */

package com.runanywhere.sdk.core.onnx

import com.runanywhere.sdk.infrastructure.logging.SDKLogger

/**
 * Native bridge for ONNX backend registration.
 *
 * This object handles loading the ONNX-specific JNI library and provides
 * JNI methods for backend registration with the C++ service registry.
 *
 * Architecture:
 * - librac_backend_onnx_jni.so - ONNX JNI (this bridge)
 * - Links to librac_backend_onnx.so - ONNX C++ backend (STT, TTS, VAD)
 * - Links to librac_commons.so - Commons library with service registry
 */
internal object ONNXBridge {
    private val logger = SDKLogger.onnx

    @Volatile
    private var nativeLibraryLoaded = false

    @Volatile
    private var sherpaLibraryLoaded = false

    private val loadLock = Any()

    /**
     * Ensure the ONNX JNI library is loaded.
     *
     * Loads librac_backend_onnx_jni.so and its dependencies:
     * - librac_backend_onnx.so (ONNX C++ backend)
     * - librac_commons.so (commons library - must be loaded first)
     * - libonnxruntime.so
     * - libsherpa-onnx-c-api.so
     *
     * @return true if loaded successfully, false otherwise
     */
    fun ensureNativeLibraryLoaded(): Boolean {
        if (nativeLibraryLoaded) return true

        synchronized(loadLock) {
            if (nativeLibraryLoaded) return true

            logger.info("Loading ONNX native library...")

            try {
                // The main SDK's librunanywhere_jni.so must be loaded first
                // (provides librac_commons.so with service registry).
                // The ONNX JNI provides backend registration functions.
                System.loadLibrary("rac_backend_onnx_jni")
                // B-RN-10-001 / B-FL-10-001: explicitly load librac_backend_sherpa.so so its
                // ELF __attribute__((constructor)) auto-registers Sherpa STT/TTS/VAD
                // primitives with the unified plugin registry. Without this load,
                // `rac_plugin_route(STT/TTS/VAD)` returns -423 even though the .so ships
                // in the APK. Wrapped in try/catch so non-Sherpa builds aren't blocked.
                try {
                    System.loadLibrary("rac_backend_sherpa")
                    sherpaLibraryLoaded = true
                    logger.info("rac_backend_sherpa loaded; Sherpa autoregister fired")
                } catch (e: UnsatisfiedLinkError) {
                    sherpaLibraryLoaded = false
                    logger.warning("rac_backend_sherpa not present: ${e.message}")
                }
                nativeLibraryLoaded = true
                logger.info("ONNX native library loaded successfully")
                return true
            } catch (e: UnsatisfiedLinkError) {
                logger.error("Failed to load ONNX native library: ${e.message}", throwable = e)
                return false
            } catch (e: Exception) {
                logger.error("Unexpected error loading ONNX native library: ${e.message}", throwable = e)
                return false
            }
        }
    }

    /**
     * Check if the native library is loaded.
     */
    val isLoaded: Boolean
        get() = nativeLibraryLoaded

    val isSherpaLoaded: Boolean
        get() = sherpaLibraryLoaded

    // ==========================================================================
    // JNI Methods
    // ==========================================================================

    /**
     * Register the ONNX backend with the C++ service registry.
     * This registers all ONNX services: STT, TTS, VAD.
     *
     * @return 0 (RAC_SUCCESS) on success, error code on failure
     */
    @JvmStatic
    external fun nativeRegister(): Int

    @JvmStatic
    external fun nativeRegisterSherpa(): Int

    /**
     * Unregister the ONNX backend from the C++ service registry.
     *
     * @return 0 (RAC_SUCCESS) on success, error code on failure
     */
    @JvmStatic
    external fun nativeUnregister(): Int

    @JvmStatic
    external fun nativeUnregisterSherpa(): Int
}

```

### Core Architecture Module: `bindings/kotlin/modules/runanywhere-core-qhexrt/src/main/kotlin/com/runanywhere/sdk/npu/qhexrt/QHexRT.kt`
```
package com.runanywhere.sdk.npu.qhexrt

import ai.runanywhere.proto.v1.ErrorCode
import ai.runanywhere.proto.v1.HexagonArch
import ai.runanywhere.proto.v1.NpuCapability
import com.runanywhere.sdk.infrastructure.logging.SDKLogger
import com.runanywhere.sdk.native.bridge.RunAnywhereBridge
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock

// RunAnywhereBridge doesn't expose this one; derived the same way as its
// RAC_ERROR_* constants (signed C ABI value = negated proto-enum magnitude).
private val RAC_ERROR_BACKEND_UNAVAILABLE = -ErrorCode.ERROR_CODE_BACKEND_UNAVAILABLE.value
private val RAC_ERROR_CAPABILITY_UNSUPPORTED = -ErrorCode.ERROR_CODE_CAPABILITY_UNSUPPORTED.value
private val RAC_ERROR_PLUGIN_BUSY = -ErrorCode.ERROR_CODE_PLUGIN_BUSY.value

/**
 * QHexRT module — RunAnywhere's Qualcomm Hexagon NPU backend.
 *
 * Runs prebuilt QNN context binaries on Snapdragon V75/V79/V81 NPUs, serving
 * LLM, VLM, STT, TTS, embeddings, and diffusion through the standard SDK APIs
 * once registered. A thin wrapper over C++ backend registration; all inference
 * lives in the C++ commons layer.
 *
 * ## Pre-flight
 * ```kotlin
 * val npu = QHexRT.probeNpu()
 * if (!npu.supported) { /* warn; fall back to CPU engines */ }
 * ```
 *
 * ## Registration
 * ```kotlin
 * QHexRT.register()   // once during bootstrap, on a supported device
 * ```
 */
object QHexRT {
    private val logger = SDKLogger("QHexRT")

    /** Current version of the QHexRT module, as reported by the native bridge. */
    val version: String
        get() {
            RunAnywhereBridge.ensureNativeLibraryLoaded()
            return if (QHexRTBridge.ensureNativeLibraryLoaded()) {
                QHexRTBridge.nativeGetVersion()
            } else {
                "unknown"
            }
        }

    /** Human-readable module name. */
    const val moduleName: String = "QHexRT"

    /** Whether the QHexRT backend has registered successfully. */
    @Volatile
    var isRegistered = false
        private set
    private val registrationMutex = Mutex()
    private val registrationLock = Any()

    /**
     * Probe the device's Hexagon NPU without loading QNN. Safe to call on any
     * device; returns the all-default [NpuCapability] (unknown arch,
     * `supported = false`) on unsupported/unknown parts or probe
     * failure.
     */
    fun probeNpu(): NpuCapability {
        RunAnywhereBridge.ensureNativeLibraryLoaded()
        if (!QHexRTBridge.ensureNativeLibraryLoaded()) {
            logger.info("QHexRT native library unavailable; reporting unsupported NPU")
            return NpuCapability()
        }
        return try {
            NpuCapability.ADAPTER.decode(QHexRTBridge.nativeProbeNpuProto())
        } catch (e: Exception) {
            logger.error("Failed to decode NPU probe proto: ${e.message}", throwable = e)
            NpuCapability()
        }
    }

    /**
     * Return whether [arch] is supported by this QHexRT build.
     *
     * The support boundary is owned by `librac_backend_qhexrt.so`; Kotlin
     * forwards the generated protobuf enum value without duplicating the
     * V75/V79/V81 set.
     */
    fun isArchitectureSupported(arch: HexagonArch): Boolean {
        RunAnywhereBridge.ensureNativeLibraryLoaded()
        if (!QHexRTBridge.ensureNativeLibraryLoaded()) return false
        return QHexRTBridge.nativeArchIsSupported(arch.value)
    }

    /**
     * Register the QHexRT backend with the C++ plugin registry. Suspend so
     * callers can await module bootstrap from a coroutine scope. Safe to call on
     * unsupported devices — registration is rejected and the app falls back to
     * CPU engines.
     */
    suspend fun register() {
        registrationMutex.withLock { registerInternal() }
    }

    /**
     * Unregister the QHexRT backend from the C++ registry.
     *
     * Calls native even when [isRegistered] is false: a rejected registration
     * (unsupported device) still installs the bundle policy, and only the
     * native unregister removes it. The native call is safe to repeat.
     */
    suspend fun unregister() {
        registrationMutex.withLock {
            when (val result = unregisterNative()) {
                RunAnywhereBridge.RAC_SUCCESS,
                RunAnywhereBridge.RAC_ERROR_MODULE_NOT_FOUND,
                -> {
                    if (isRegistered) logger.info("QHexRT backend unregistered")
                    isRegistered = false
                }
                // Native library never loaded, so nothing was installed.
                RAC_ERROR_BACKEND_UNAVAILABLE -> {
                    isRegistered = false
                }
                RAC_ERROR_PLUGIN_BUSY -> {
                    logger.warning(
                        "QHexRT backend still leased by a loaded model; unload it and retry unregistration",
                    )
                }
                else -> {
                    logger.warning("QHexRT unregistration failed with code: $result")
                }
            }
        }
    }

    private fun registerInternal() {
        if (isRegistered) {
            logger.debug("QHexRT already registered, returning")
            return
        }
        logger.info("Registering QHexRT backend with C++ registry...")
        when (val result = registerNative()) {
            RunAnywhereBridge.RAC_SUCCESS,
            RunAnywhereBridge.RAC_ERROR_MODULE_ALREADY_REGISTERED,
            -> {
                isRegistered = true
                logger.info("QHexRT backend registered successfully (LLM/VLM/STT/TTS/embed/diffusion)")
            }
            RAC_ERROR_BACKEND_UNAVAILABLE,
            RAC_ERROR_CAPABILITY_UNSUPPORTED,
            -> {
                logger.info("QHexRT not registered: no supported Hexagon NPU on this device")
            }
            else -> {
                logger.error("QHexRT registration failed with code: $result")
            }
        }
    }

    /**
     * Enable auto-registration. Access this property to trigger C++ backend
     * registration once.
     */
    val autoRegister: Unit by lazy {
        synchronized(registrationLock) { registerInternal() }
    }
}

private val logger = SDKLogger("QHexRT")

internal fun QHexRT.registerNative(): Int {
    RunAnywhereBridge.ensureNativeLibraryLoaded()
    val skelDirectory = QHexRTSkelInstaller.installIfAvailable()
    if (!QHexRTBridge.ensureNativeLibraryLoaded()) {
        logger.info("QHexRT native library unavailable; skipping backend registration")
        return RAC_ERROR_BACKEND_UNAVAILABLE
    }
    QHexRTBridge.nativeSetSkelDirectory(skelDirectory)
    return QHexRTBridge.nativeRegister()
}

internal fun QHexRT.unregisterNative(): Int =
    if (QHexRTBridge.ensureNativeLibraryLoaded()) {
        QHexRTBridge.nativeUnregister()
    } else {
        RAC_ERROR_BACKEND_UNAVAILABLE
    }

```

### Core Architecture Module: `bindings/kotlin/modules/runanywhere-core-qhexrt/src/main/kotlin/com/runanywhere/sdk/npu/qhexrt/QHexRTBridge.kt`
```
/*
 * Copyright 2026 RunAnywhere SDK
 * SPDX-License-Identifier: Apache-2.0
 *
 * QHexRT Native Bridge
 *
 * Self-contained JNI bridge for the QHexRT (Qualcomm Hexagon NPU)
 * backend module. The native library (librac_backend_qhexrt_jni.so) exposes:
 * - rac_backend_qhexrt_register() / rac_backend_qhexrt_unregister()
 * - rac_qhexrt_probe_proto() (pre-flight Hexagon arch detection)
 * - QHexRT-owned architecture support checks
 */

package com.runanywhere.sdk.npu.qhexrt

import com.runanywhere.sdk.infrastructure.logging.SDKLogger

/**
 * Native bridge for QHexRT backend registration + NPU capability probe.
 *
 * Architecture:
 * - librac_backend_qhexrt_jni.so  - QHexRT JNI (this bridge)
 * - links librac_backend_qhexrt.so - QHexRT C++ engine (QNN runtime baked in)
 * - links librac_commons.so        - commons (plugin registry + npu probe)
 */
internal object QHexRTBridge {
    private val logger = SDKLogger("QHexRT")

    @Volatile
    private var nativeLibraryLoaded = false

    private val loadLock = Any()

    /**
     * Ensure the QHexRT JNI library is loaded. librac_commons.so (via the main
     * SDK's librunanywhere_jni.so) must already be loaded so the registry +
     * npu-probe symbols resolve.
     *
     * @return true if loaded successfully, false otherwise
     */
    fun ensureNativeLibraryLoaded(): Boolean {
        if (nativeLibraryLoaded) return true

        synchronized(loadLock) {
            if (nativeLibraryLoaded) return true

            logger.info("Loading QHexRT native library...")
            try {
                System.loadLibrary("rac_backend_qhexrt_jni")
                nativeLibraryLoaded = true
                logger.info("QHexRT native library loaded successfully")
                return true
            } catch (e: UnsatisfiedLinkError) {
                logger.error("Failed to load QHexRT native library: ${e.message}", throwable = e)
                return false
            } catch (e: Exception) {
                logger.error("Unexpected error loading QHexRT native library: ${e.message}", throwable = e)
                return false
            }
        }
    }

    /** Whether the native library is loaded. */
    val isLoaded: Boolean
        get() = nativeLibraryLoaded

    // ==========================================================================
    // JNI Methods
    // ==========================================================================

    /** Register the QHexRT backend with the C++ plugin registry. 0 = success. */
    @JvmStatic
    external fun nativeRegister(): Int

    /** Unregister the QHexRT backend. 0 = success. */
    @JvmStatic
    external fun nativeUnregister(): Int

    /**
     * Pre-flight Hexagon NPU probe. Returns serialized
     * `runanywhere.v1.NpuCapability` proto bytes (decode with the generated
     * Wire adapter); empty on failure, which decodes to the all-default
     * (unknown/unsupported) capability. Works on any device (no QNN load),
     * including parts outside the validated V75/V79/V81 set.
     */
    @JvmStatic
    external fun nativeProbeNpuProto(): ByteArray

    /** True when [arch] is in QHexRT's native device-validated support set. */
    @JvmStatic
    external fun nativeArchIsSupported(arch: Int): Boolean

    /** QHexRT module version string (RAC_QHEXRT_VERSION baked into the JNI lib). */
    @JvmStatic
    external fun nativeGetVersion(): String

    /** App-private directory containing extracted QNN DSP skel libraries. */
    @JvmStatic
    external fun nativeSetSkelDirectory(path: String?)
}

```

### Core Architecture Module: `bindings/kotlin/modules/runanywhere-core-qhexrt/src/main/kotlin/com/runanywhere/sdk/npu/qhexrt/QHexRTSkelInstaller.kt`
```
package com.runanywhere.sdk.npu.qhexrt

import android.os.Build
import com.runanywhere.sdk.foundation.security.AndroidPlatformContext
import com.runanywhere.sdk.infrastructure.logging.SDKLogger
import java.io.File

internal object QHexRTSkelInstaller {
    private const val ASSET_ROOT = "runanywhere/qhexrt/skels"
    private const val ABI_ARM64 = "arm64-v8a"

    private val logger = SDKLogger("QHexRT")
    private val lock = Any()

    @Volatile
    private var installedPath: String? = null

    fun installIfAvailable(): String? {
        if (!AndroidPlatformContext.isInitialized()) {
            logger.warning("AndroidPlatformContext is not initialized; QHexRT skels are not installed")
            return null
        }
        if (Build.SUPPORTED_ABIS.none { it == ABI_ARM64 }) {
            return null
        }

        synchronized(lock) {
            installedPath?.let { path ->
                if (File(path).containsSkel()) {
                    return path
                }
            }

            val context = AndroidPlatformContext.applicationContext
            val assetDir = "$ASSET_ROOT/$ABI_ARM64"
            val skelNames =
                context.assets
                    .list(assetDir)
                    ?.filter {
                        (it.startsWith("libQnnHtpV") && it.endsWith("Skel.so")) ||
                            it == "libQnnBonsaiBitnet.so" ||
                            // Bonsai fully-on-NPU 1-bit decoder FastRPC skel: the cDSP
                            // resolves it by name via ADSP_LIBRARY_PATH, so it must be
                            // installed into the skel dir alongside the QNN skels.
                            it == "librun_main_on_hexagon_skel.so"
                    }.orEmpty()
                    .sorted()
            if (skelNames.isEmpty()) {
                logger.warning("QHexRT DSP skel assets missing at $assetDir")
                return null
            }

            val outputDir =
                File(
                    context.codeCacheDir,
                    "runanywhere/qhexrt/skels/${context.applicationInfoVersionKey()}/$ABI_ARM64",
                )
            if (!outputDir.exists() && !outputDir.mkdirs()) {
                logger.warning("Unable to create QHexRT skel directory: ${outputDir.absolutePath}")
                return null
            }

            for (name in skelNames) {
                val assetPath = "$assetDir/$name"
                val output = File(outputDir, name)
                context.assets.open(assetPath).use { input ->
                    val expectedBytes = input.available().toLong()
                    if (output.isFile && output.length() == expectedBytes) {
                        return@use
                    }
                    val tmp = File(outputDir, "$name.tmp")
                    tmp.outputStream().use { input.copyTo(it) }
                    if (output.exists() && !output.delete()) {
                        logger.warning("Unable to replace QHexRT skel: ${output.absolutePath}")
                    }
                    if (!tmp.renameTo(output)) {
                        tmp.copyTo(output, overwrite = true)
                        tmp.delete()
                    }
                }
            }

            return outputDir.absolutePath.also {
                installedPath = it
                logger.info("QHexRT DSP skels installed to $it")
            }
        }
    }

    private fun File.containsSkel(): Boolean =
        isDirectory &&
            listFiles()?.any {
                it.name.startsWith("libQnnHtpV") && it.name.endsWith("Skel.so")
            } == true

    private fun android.content.Context.applicationInfoVersionKey(): String =
        runCatching {
            val packageInfo = packageManager.getPackageInfo(packageName, 0)
            "${packageInfo.safeVersionCode()}-${packageInfo.lastUpdateTime}"
        }.getOrElse {
            "current"
        }

    @Suppress("DEPRECATION")
    private fun android.content.pm.PackageInfo.safeVersionCode(): Long =
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.P) {
            longVersionCode
        } else {
            versionCode.toLong()
        }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1466** (2026-12-26): **Shared streamFactory iterator does not close cleanly on return()**
  *Symptoms*: Follow-up from #1357 by @Deepthanush1337 — thanks again for that PR!  ## What `streamFactory` in `bindings/proto-ts/src/streams/_streamFactory.ts` has a cancellation problem similar to the one #1357 fixed. Its `return()` (line 71) only calls `cancel()`. It does not mark the iterator as closed, clear `queue`, or settle a pending `next()`.  As a result, a later `next()` (line 60) can still return a buffered message. With an empty queue, it returns a promise that may never settle. The React Native transport shows why: `detach()` in `bindings/react-native/packages/core/src/Adapters/HandleStreamAdapter.ts:167` removes the subscriber without calling `onDone`.  ## Why it matters The generated voice agent stream wrapper is built on this function, and both the Web and React Native voice agent adapters use it. Cancelling from outside the reading loop, such as from a Stop button, can leave the reader waiting forever.  ## Suggested approach - In `return()`, set `done`, clear `queue`, and resolve any pending `next()` with `done: true`. - Ignore messages and errors that arrive after the close. - Add regression tests with a fake transport in `bindings/proto-ts/tests/`. The `npm test` script there, added in #1352, already runs in PR CI.  The file is hand-written, so it can be edited directly and code generation will not overwrite it.  ## Done when - [ ] A `next()` that is pending when `return()` is called resolves with `done: true`. - [ ] Buffered messages are not delivered after `return()`.

- **Issue #1465** (2026-12-26): **React Native EventBus delivers buffered events after iterator return()**
  *Symptoms*: Follow-up from #1357 by @Deepthanush1337 — thanks again for that PR!  ## What #1357 fixed this for the Web EventBus. The React Native EventBus has its own iterator with the same problem. In `bindings/react-native/packages/core/src/Public/Events/EventBus.ts:307`, `return()` closes the iterator and unsubscribes but does not clear `queue`. `next()` (line 293) checks the queue before `isClosed`, so an event buffered before the close is still returned with `done: false`.  The iterator also keeps a single `resolver` (line 269). A second concurrent `next()` overwrites the first one, which then never settles.  ## Why it matters Code that has stopped listening can still receive an old event, and with #1357 merged, Web and React Native behave differently for the same API.  ## Suggested approach - Smallest fix: clear `queue` in `return()`, check `isClosed` first in `next()`, and keep a list of waiters instead of one `resolver`. - Alternative: reuse `iterableFromSubscription` from `@runanywhere/proto-ts/streams/push`. It subscribes on the first `next()`, while the current code subscribes when the iterator is created, so check first whether any caller relies on receiving events from before its first read.  ## Done when - [ ] After `return()`, `next()` always resolves with `done: true`, even if events were buffered. - [ ] Two concurrent `next()` calls both settle, in order. - [ ] Regression tests cover both cases.  Not blocking #1357. @Deepthanush1337, you know this code well now — you're 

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

### Incident Patch 1: `b5c04891` (2026-12-26)
**Commit Message**: fix(react-native): serialize commons log level sync and handle rejections (#1328)

* fix(react-native): serialize commons log level sync and handle rejections

The commons log level sink called `void nativeModule.loggerSetMinLevel(level)`
inside a synchronous try/catch, so:

1. A rejected call was never handled and surfaced as an unhandled promise
   rejection instead of the intended non-fatal failure.
2. Calls were not ordered. Nitro runs each one on a shared thread pool with
   no completion ordering, so setLogLevel(DEBUG) followed by
   setLogLevel(ERROR) could leave commons at DEBUG while JS reports ERROR.

LoggingManager now serializes async sink results: at most one native call is
in flight, changes made meanwhile collapse to the latest, and that one is sent
when the in-flight call settles. Every result is handled, so rejections stay
non-fatal and later changes still go through. Synchronous sinks are still
called immediately, as before.

The sink in RunAnywhere.initialize now returns the native promise, and the
separate direct loggerSetMinLevel call after it (which could race a level
change made during init) is replaced by awaiting whenCommonsLogLevelSynced().

Adds LoggingCo

**File**: `bindings/react-native/packages/core/src/Foundation/Logging/Services/LoggingManager.ts` (modified, +104/-9)
```diff
@@ -15,17 +15,118 @@ import {
 } from '../Models/LoggingConfiguration';
 import { SDKEnvironment } from '@runanywhere/proto-ts/model_types';
 
-export type CommonsLogLevelSink = (level: LogLevel) => void;
+/**
+ * Receives C-ABI minimum log level changes. May return a promise (the Nitro
+ * `loggerSetMinLevel` call does); if it does, updates are serialized.
+ */
+export type CommonsLogLevelSink = (level: LogLevel) => void | Promise<void>;
 let _commonsLogLevelSink: CommonsLogLevelSink | null = null;
 
+// Serialization state for async sinks. Nitro runs each `loggerSetMinLevel`
+// on a shared thread pool with no completion ordering, so concurrent calls
+// could land out of order. At most one call is in flight; changes made in
+// the meantime collapse into `_queuedCommonsLevel`, and only the latest is
+// sent once the in-flight call settles, so commons always ends at the last
+// level the app set.
+//
+// The queue is shared across sink replacement on purpose: the sink is only
+// replaced when the SDK re-initializes, and every sink writes the same native
+// logger, so a new sink's first call waits for an older call still in flight
+// rather than racing it (which could leave commons at the stale level).
+let _inFlightCommonsSync: Promise<void> | null = null;
+let _queuedCommonsLevel: LogLevel | null = null;
+
+function isPromiseLike(value: unknown): value is PromiseLike<void> {
+  return (
+    typeof value === 'object' &&
+    value !== null &&
+    typeof (value as { then?: unknown }).then === 'function'
+  );
+}
+
+/** Describe a thrown value without throwing (e.g. `Object.create(null)` breaks `String()`). */
+function describeFailure(error: unknown): string {
+  try {
+    return error instanceof Error ? error.message : String(error);
+  } catch {
+    return Object.prototype.toString.call(error);
+  }
+}
+
+/**
+ * Native logger failures are non-fatal, but leave a trace so a stale commons
+ * level can be diagnosed. Never throws: it runs inside the sync chain, where a
+ * throw would skip the cleanup and stall every queued update.
+ */
+function reportCommonsSyncFailure(error: unknown): void {
+  try {
+    LoggingManager.shared.log(
+      LogLevel.LOG_LEVEL_WARNING,
+      'Logging',
+      `Commons log level sync failed: ${describeFailure(error)}`
+    );
+  } catch {
+    // Diagnostics must not break the queue.
+  }
+}
+
+function sendCommonsLogLevel(level: LogLevel): void {
+  const sink = _commonsLogLevelSink;
+  if (!sink) return;
+  if (_inFlightCommonsSync) {
+    _queuedCommonsLevel = level;
+    return;
+  }
+  let result: void | Promise<void>;
+  try {
+    result = sink(level);
+  } catch (error) {
+    reportCommonsSyncFailure(error);
+    return;
+  }
+  if (!isPromiseLike(result)) return;
+  _inFlightCommonsSync = Promise.resolve(result)
+    .then(
+      () => undefined,
+      // Handled here so a rejection never surfaces as an unhandled promise
+      // rejection, and the queue keeps moving.
+      reportCommonsSyncFailure
+    )
+    .then(finishCommonsSync, finishCommonsSync);
+}
+
+/** Clear the in-flight call and send the latest queued level, if any. Runs whether or not the call failed. */
+function finishCommonsSync(): void {
+  _inFlightCommonsSync = null;
+  const next = _queuedCommonsLevel;
+  _queuedCommonsLevel = null;
+  if (next !== null) sendCommonsLogLevel(next);
+}
+
 /** Register a sink that receives C-ABI minimum log level changes. */
 export function setCommonsLogLevelSink(sink: CommonsLogLevelSink | null): void {
   _commonsLogLevelSink = sink;
+  _queuedCommonsLevel = null;
   if (sink) {
-    sink(LoggingManager.shared.configuration.minLogLevel);
+    sendCommonsLogLevel(LoggingManager.shared.configuration.minLogLevel);
   }
 }
 
+/**
+ * Resolves once the commons log level updates pending at the time of the call
+ * have settled: the in-flight call, then the one queued behind it. Settled
+ * does not mean applied: a failed update is logged as a warning and not
+ * retried. Never rejects.
+ *
+ * Bounded to those two calls so an app that keeps changing the level cannot
+ * hold up SDK startup or teardown.
+ */
+export async function whenCommonsLogLevelSynced(): Promise<void> {
+  if (!_inFlightCommonsSync) return;
+  await _inFlightCommonsSync;
+  await _inFlightCommonsSync;
+}
+
 export interface LogEntry {
   level: LogLevel;
   category: string;
@@ -130,13 +231,7 @@ export class LoggingManager {
   }
 
   private syncCommonsLogLevel(level: LogLevel): void {
-    if (_commonsLogLevelSink) {
-      try {
-        _commonsLogLevelSink(level);
-      } catch {
-        // Sink call failed
-      }
-    }
+    sendCommonsLogLevel(level);
   }
 
   public addDestination(destination: LogDestination): void {
```

**File**: `bindings/react-native/packages/core/src/Foundation/Logging/index.ts` (modified, +1/-0)
```diff
@@ -15,6 +15,7 @@ export {
 export {
   LoggingManager,
   setCommonsLogLevelSink,
+  whenCommonsLogLevelSynced,
   type CommonsLogLevelSink,
   type LogDestination,
   type LogEntry,
```

**File**: `bindings/react-native/packages/core/src/Public/RunAnywhere.ts` (modified, +9/-14)
```diff
@@ -15,6 +15,7 @@ import {
   LoggingManager,
   LogLevel,
   setCommonsLogLevelSink,
+  whenCommonsLogLevelSynced,
 } from '../Foundation/Logging';
 import { SDKConstants } from '../Foundation/Constants/SDKConstants';
 import {
@@ -341,22 +342,16 @@ async function initializeCore(options: InitializeOptions): Promise<void> {
         }
 
         LoggingManager.shared.applyEnvironmentConfiguration(environment);
+        // Return the native promise so LoggingManager can serialize level
+        // updates (last change wins, in order) and absorb rejections; a throw
+        // here is also caught there, since native logger failure is non-fatal.
         setCommonsLogLevelSink((lvl: LogLevel) => {
-          if (isNativeModuleAvailable()) {
-            try {
-              const nativeModule = requireNativeModule();
-              void nativeModule.loggerSetMinLevel(lvl);
-            } catch {
-              // Native logger setup failure is non-fatal
-            }
-          }
+          if (!isNativeModuleAvailable()) return;
+          return requireNativeModule().loggerSetMinLevel(lvl);
         });
-
-        try {
-          await native.loggerSetMinLevel(LoggingManager.shared.configuration.minLogLevel);
-        } catch {
-          // Native logger setup failure is non-fatal
-        }
+        // Registering the sink pushes the current level through the same
+        // queue; wait for it rather than issuing a second, unordered call.
+        await whenCommonsLogLevelSynced();
 
         requireCurrentLifecycle(generation, 'initialization');
         initState = markCoreInitialized(initState, initParams);
```

**File**: `bindings/react-native/packages/core/tests/unit/LoggingCommonsSync.test.ts` (added, +324/-0)
```diff
@@ -0,0 +1,324 @@
+import { LoggingConfiguration } from '@runanywhere/proto-ts/logging';
+import { LogLevel } from '../../src/Foundation/Logging/Models/LogLevel';
+import {
+  type LogDestination,
+  type LogEntry,
+  LoggingManager,
+  setCommonsLogLevelSink,
+  whenCommonsLogLevelSynced,
+} from '../../src/Foundation/Logging/Services/LoggingManager';
+
+interface PendingCall {
+  level: LogLevel;
+  resolve: () => void;
+  reject: (error: unknown) => void;
+}
+
+/**
+ * Stands in for `loggerSetMinLevel` on the Nitro thread pool: every call
+ * returns a promise the test settles by hand, and the level only lands in
+ * "commons" when that promise resolves. Calls that were allowed to run at the
+ * same time could therefore finish in any order.
+ */
+function fakeNativeLogger() {
+  const state = { commonsLevel: null as LogLevel | null };
+  const calls: PendingCall[] = [];
+  const sink = jest.fn(
+    (level: LogLevel) =>
+      new Promise<void>((resolve, reject) => {
+        calls.push({
+          level,
+          resolve: () => {
+            state.commonsLevel = level;
+            resolve();
+          },
+          reject,
+        });
+      })
+  );
+  return { sink, calls, state };
+}
+
+/**
+ * Collect log entries in memory and silence the console destination, so a
+ * test can assert what LoggingManager recorded. afterEach's configure()
+ * restores the console destination.
+ */
+function captureLogs(): { entries: LogEntry[]; stop: () => void } {
+  const entries: LogEntry[] = [];
+  const destination: LogDestination = {
+    identifier: 'test-capture',
+    isAvailable: true,
+    write: (entry) => entries.push(entry),
+    flush: () => undefined,
+  };
+  LoggingManager.shared.setLocalLoggingEnabled(false);
+  LoggingManager.shared.addDestination(destination);
+  return {
+    entries,
+    stop: () => LoggingManager.shared.removeDestination(destination),
+  };
+}
+
+/** Let queued promise callbacks run. */
+function flush(): Promise<void> {
+  return new Promise((resolve) => setImmediate(resolve));
+}
+
+describe('Commons log level sync (React Native)', () => {
+  let previousConfig: LoggingConfiguration;
+
+  beforeEach(() => {
+    previousConfig = { ...LoggingManager.shared.configuration };
+    LoggingManager.shared.setMinLogLevel(LogLevel.LOG_LEVEL_INFO);
+  });
+
+  afterEach(async () => {
+    setCommonsLogLevelSink(null);
+    await whenCommonsLogLevelSynced();
+    LoggingManager.shared.configure(previousConfig);
+  });
+
+  /** Register the fake and settle the push of the current level that registration triggers. */
+  async function registerFake() {
+    const native = fakeNativeLogger();
+    setCommonsLogLevelSink(native.sink);
+    native.calls[0].resolve();
+    await whenCommonsLogLevelSynced();
+    native.calls.length = 0;
+    native.sink.mockClear();
+    return native;
+  }
+
+  test('two rapid changes leave commons at the later level', async () => {
+    const native = await registerFake();
+
+    LoggingManager.shared.setMinLogLevel(LogLevel.LOG_LEVEL_DEBUG);
+    LoggingManager.shared.setMinLogLevel(LogLevel.LOG_LEVEL_ERROR);
+
+    // The second change waits for the first instead of racing it.
+    expect(native.calls.map((c) => c.level)).toEqual([
+      LogLevel.LOG_LEVEL_DEBUG,
+    ]);
+
+    native.calls[0].resolve();
+    await flush();
+    expect(native.calls.map((c) => c.level)).toEqual([
+      LogLevel.LOG_LEVEL_DEBUG,
+      LogLevel.LOG_LEVEL_ERROR,
+    ]);
+
+    native.calls[1].resolve();
+    await whenCommonsLogLevelSynced();
+    expect(native.state.commonsLevel).toBe(LogLevel.LOG_LEVEL_ERROR);
+    expect(LoggingManager.shared.configuration.minLogLevel).toBe(
+      LogLevel.LOG_LEVEL_ERROR
+    );
+  });
+
+  test('a burst of changes sends only the latest after the in-flight call', async () => {
+    const native = await registerFake();
+
+    LoggingManager.shared.setMinLogLevel(LogLevel.LOG_LEVEL_DEBUG);
+    LoggingManager.shared.setMinLogLevel(LogLevel.LOG_LEVEL_INFO);
+    LoggingManager.shared.setMinLogLevel(LogLevel.LOG_LEVEL_WARNING);
+    LoggingManager.shared.configure(
+      LoggingConfiguration.fromPartial({
+        enableLocalLogging: true,
+        minLogLevel: LogLevel.LOG_LEVEL_FATAL,
+      })
+    );
+
+    native.calls[0].resolve();
+    await flush();
+    native.calls[1].resolve();
+    await whenCommonsLogLevelSynced();
+
+    expect(native.calls.map((c) => c.level)).toEqual([
+      LogLevel.LOG_LEVEL_DEBUG,
+      LogLevel.LOG_LEVEL_FATAL,
+    ]);
+    expect(native.state.commonsLevel).toBe(LogLevel.LOG_LEVEL_FATAL);
+  });
+
+  test('a rejected native call is handled: logged as a warning, never rethrown', async () => {
+    const logs = captureLogs();
+    try {
+      const sink = jest.fn(() =>
+        Promise.reject(new Error('native logger unavailable'))
+      );
+      setCommonsLogLevelSink(sink);
+      LoggingManager.shared.setMinLogLevel(LogLevel.LOG_LEVEL_WARNING);
+
+      // Resolves (does not reject) o
```

---

### Incident Patch 2: `3b672e8d` (2026-12-26)
**Commit Message**: feat(llamacpp): support Muse Glimmer and fix empty Gemma 4 follow-ups (#1458)

* chore(deps): update llama.cpp to the stable v1.2.0 release

Pin the fork at runanywhere-v1.2.0.1: upstream v1.2.0 plus the Metal
residency gate, GLiNER on DeBERTa-v3 and pplx-decider joint conversion.
Maple, Clef and the decision head now come from upstream.

- Score decisions through upstream's pool-span API. The CMake probe looked
  for a call the pinned fork no longer had and silently built the engine
  without Clef. A missing API now fails the build instead.
- Compile the new mtmd core sources and the vendored wuffs image decoder.
- Set the prompt length passed to mtmd_tokenize. It was uninitialized, so
  image prompts could be cut short or corrupted.

* fix(llamacpp): let git check out llama.cpp's long web UI paths on Windows

* feat(llamacpp): support chat templates the old API does not know

llama_chat_apply_template matches a fixed list of templates, so a model with any
other template got a plain "user: ..." prompt and its reply markup was lost.
Gemma 4 returned an empty reply to every follow-up message because of this. For
those models, render the prompt and parse the reply with llama.cpp's ow

**File**: `CMakeLists.txt` (modified, +23/-0)
```diff
@@ -341,6 +341,29 @@ if(RAC_BUILD_TESTS)
         target_compile_features(test_plugin_entry_llamacpp PRIVATE cxx_std_17)
         add_test(NAME plugin_entry_llamacpp_tests COMMAND test_plugin_entry_llamacpp)
     endif()
+    # llama.cpp engine units that need no weights: they run on the vocab-only and
+    # chat-template files that ship in the pinned llama.cpp source.
+    if(RAC_BACKEND_LLAMACPP AND TARGET rac_backend_llamacpp)
+        FetchContent_GetProperties(llamacpp SOURCE_DIR _rac_llamacpp_source_dir)
+        function(rac_add_llamacpp_unit_test name)
+            add_executable(test_${name} engines/llamacpp/tests/test_${name}.cpp ${ARGN})
+            target_include_directories(test_${name} PRIVATE
+                ${CMAKE_CURRENT_SOURCE_DIR}/engines/llamacpp
+                ${CMAKE_CURRENT_SOURCE_DIR}/core/src
+                ${_rac_llamacpp_source_dir}/src
+                ${_rac_llamacpp_source_dir}/vendor
+            )
+            target_compile_definitions(test_${name} PRIVATE
+                "RAC_LLAMACPP_MODELS_DIR=\"${_rac_llamacpp_source_dir}/models\"")
+            target_link_libraries(test_${name} PRIVATE rac_commons llama llama-common)
+            if(COMMAND rac_link_archive_deps)
+                rac_link_archive_deps(test_${name})
+            endif()
+            target_compile_features(test_${name} PRIVATE cxx_std_20)
+            add_test(NAME ${name}_tests COMMAND test_${name})
+        endfunction()
+        rac_add_llamacpp_unit_test(llamacpp_chat_format engines/llamacpp/chat_format.cpp)
+    endif()
     # Reranking primitive (RAC_PRIMITIVE_RERANK, ABI v8) contract test. Backend-
     # neutral: it registers an in-test fake rerank engine, so it needs only
     # rac_commons + the protobuf runtime (no llama.cpp / ONNX linkage).
```

**File**: `bindings/python/runanywhere/catalog.py` (modified, +20/-0)
```diff
@@ -271,6 +271,16 @@ def _hnpu(repo: str, files: list[str], primary: str, type_: ModelType, label: st
         True,
         revision="e7caca5d835a3901a8e0d63e94009429bafafdfc",
     ),
+    # Text only: llama.cpp v1.2.0 cannot load this release's image projector.
+    "muse-glimmer-1.5-30b": _llm(
+        "meta-models/Muse-Glimmer-1.5-30B-GGUF",
+        "Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf",
+        "Muse Glimmer 1.5 30B (needs 17 GB of free memory)",
+        "30B",
+        14959,
+        True,
+        revision="916bf4e6737f6e99751310a7d4c569f21da516aa",
+    ),
     # ---- VLMs (GGUF + mmproj, llama.cpp mtmd) ----
     "smolvlm-256m": _vlm(
         "ggml-org/SmolVLM-256M-Instruct-GGUF",
@@ -333,6 +343,16 @@ def _hnpu(repo: str, files: list[str], primary: str, type_: ModelType, label: st
         1513,
         revision="36fc16bc95133424921bcc3da009e83b2f23ffb5",
     ),
+    "muse-glimmer-30b": _vlm(
+        "meta-models/Muse-Glimmer-30B-GGUF",
+        "Muse-Glimmer-30B-KQuant-17GB-Q4_K_M.gguf",
+        "mmproj-Muse-Glimmer-30B-Q4_K_M.gguf",
+        "Muse Glimmer 30B (needs 20 GB of free memory)",
+        "30B",
+        17316,
+        True,
+        revision="b44f1072cf75e918a1b82a3a17b45c4389b076e7",
+    ),
     # ---- Embeddings (ONNX) ----
     "minilm": CatalogEntry(
         type="embedder",
```

**File**: `engines/AGENTS.md` (modified, +14/-0)
```diff
@@ -175,6 +175,20 @@ Include via the `engines/` dir on the include path, e.g.
 
 ---
 
+## Chat templates in `llamacpp`
+
+`llama_chat_apply_template` only recognises a fixed list of templates. Models with
+any other template (Muse Glimmer, Inkling 2, Gemma 4) go through
+`engines/llamacpp/chat_format.{h,cpp}`: llama.cpp's own chat code renders the
+prompt and parses the reply, and the engine returns the SDK's usual text, with
+thinking in `<think>`. Tools are not passed to llama.cpp: commons describes them in
+the prompt and reads the `<tool_call>` text the model writes. Templates the old
+function knows keep the old path. A template with its own `enable_thinking` switch keeps its
+own default unless the caller turns thinking off. To support a new template, add its file to
+`engines/llamacpp/tests/test_llamacpp_chat_format.cpp`; it needs no weights.
+
+---
+
 ## The engine↔runtime relationship
 
 This is the single most-misunderstood part of the architecture (see
```

**File**: `engines/llamacpp/CMakeLists.txt` (modified, +2/-0)
```diff
@@ -283,9 +283,11 @@ set(LLAMACPP_BACKEND_SOURCES
     # See decision_prompt.h for the span construction.
     rac_decision_llamacpp.cpp
     d1_decision.cpp
+    chat_format.cpp
 )
 
 set(LLAMACPP_BACKEND_HEADERS
+    chat_format.h
     llamacpp_backend.h
     llamacpp_logging.h
     llamacpp_stop_helpers.h
```

**File**: `engines/llamacpp/chat_format.cpp` (added, +208/-0)
```diff
@@ -0,0 +1,208 @@
+#include "chat_format.h"
+
+#include <exception>
+#include <string_view>
+#include <utility>
+
+#include "features/common/utf8_stream_boundary.h"
+#include "rac/core/rac_logger.h"
+
+namespace runanywhere {
+namespace llamacpp_internal {
+
+namespace {
+
+constexpr const char* kLogCategory = "LLM.LlamaCpp.Chat";
+
+bool known_to_llama_chat_apply_template(const char* source) {
+    const llama_chat_message probe{"user", "x"};
+    try {
+        return llama_chat_apply_template(source, &probe, 1, true, nullptr, 0) >= 0;
+    } catch (const std::exception&) {
+        return false;
+    }
+}
+
+/** Same test llama.cpp's own parsers use to see whether a template can turn thinking off. */
+bool has_thinking_switch(std::string_view source) {
+    return source.find("enable_thinking") != std::string_view::npos;
+}
+
+common_chat_msg to_common(const ChatMessage& message) {
+    common_chat_msg out;
+    out.role = message.role;
+    if (message.media_marker.empty()) {
+        out.content = message.content;
+        return out;
+    }
+    common_chat_msg_content_part media;
+    media.type = "media_marker";
+    media.text = message.media_marker;
+    common_chat_msg_content_part text;
+    text.type = "text";
+    text.text = message.content;
+    out.content_parts = {std::move(media), std::move(text)};
+    return out;
+}
+
+/** Commons finds thinking and tool calls by their tags in the reply text. Reasoning that
+ *  quotes one must not close its own block or run a call it only drafted, as Muse Glimmer
+ *  does. `</think>` becomes `</think >`: what was already streamed stays a prefix. */
+std::string without_reply_tags(std::string reasoning) {
+    for (const std::string_view tag :
+         {"<think>", "</think>", "<thinking>", "</thinking>", "<tool_call>", "</tool_call>",
+          "<|tool_call_start|>", "<|tool_call_end|>"}) {
+        for (size_t at = reasoning.find(tag); at != std::string::npos;
+             at = reasoning.find(tag, at + tag.size())) {
+            reasoning.insert(at + tag.size() - 1, 1, ' ');
+        }
+    }
+    return reasoning;
+}
+
+}  // namespace
+
+ChatExchange::ChatExchange(const common_chat_templates* templates, const llama_vocab* vocab,
+                           const common_chat_templates_inputs& inputs)
+    : session_(templates, vocab, inputs),
+      // A direct answer starts after an empty reasoning block that is already in the prompt.
+      reasoning_sent_(session_.msg().reasoning_content.size()),
+      content_sent_(session_.msg().content.size()) {}
+
+std::vector<llama_token> ChatExchange::tokenize(const llama_vocab* vocab,
+                                                bool starts_context) const {
+    std::vector<llama_token> tokens;
+    if (starts_context && llama_vocab_get_add_bos(vocab)) {
+        tokens.push_back(llama_vocab_bos(vocab));
+    }
+    for (const auto& part : session_.prompt().parts) {
+        const auto piece = common_tokenize(vocab, part.text, /*add_special=*/false,
+                                           /*parse_special=*/!part.is_input());
+        tokens.insert(tokens.end(), piece.begin(), piece.end());
+    }
+    if (starts_context && llama_vocab_get_add_eos(vocab)) {
+        tokens.push_back(llama_vocab_eos(vocab));
+    }
+    return tokens;
+}
+
+std::string ChatExchange::new_text(const common_chat_msg& message) {
+    std::string out;
+    const std::string reasoning = without_reply_tags(message.reasoning_content);
+    if (reasoning.size() > reasoning_sent_) {
+        if (!thinking_open_) {
+            out += "<think>";
+            thinking_open_ = true;
+        }
+        out += reasoning.substr(reasoning_sent_);
+        reasoning_sent_ = reasoning.size();
+    }
+    if (message.content.size() > content_sent_) {
+        if (thinking_open_) {
+            out += "</think>";
+            thinking_open_ = false;
+        }
+        out += message.content.substr(content_sent_);
+        content_sent_ = message.content.size();
+    }
+    return out;
+}
+
+std::string ChatExchange::feed(const std::string& piece, llama_token token) {
+    pending_.append(piece, token);
+    if (rac::tokens::incomplete_utf8_tail(pending_.text) > 0) {
+        return {};
+    }
+    const common_chat_input chunk = std::exchange(pending_, {});
+    try {
+        return new_text(session_.feed(chunk));
+    } catch (const std::exception& e) {
+        // The session keeps the raw text, so a later token can still complete the message.
+        RAC_LOG_DEBUG(kLogCategory, "partial reply did not parse: %s", e.what());
+        return {};
+    }
+}
+
+std::string ChatExchange::finish() {
+    std::string out;
+    try {
+        out = new_text(session_.finish(std::exchange(pending_, {})));
+    } catch (const std::exception& e) {
+        // Normal when max_tokens cut the reply; everything that parsed was already returned.
+        RAC_LOG_DEBUG(kLogCategory, "reply ended early: %s", e.what());
+    }
+    if (thinking_ope
```

**File**: `engines/llamacpp/chat_format.h` (added, +105/-0)
```diff
@@ -0,0 +1,105 @@
+#ifndef RUNANYWHERE_LLAMACPP_CHAT_FORMAT_H
+#define RUNANYWHERE_LLAMACPP_CHAT_FORMAT_H
+
+/**
+ * Chat formats that llama_chat_apply_template does not know.
+ *
+ * That function matches a fixed list of older templates. Newer models (Muse
+ * Glimmer, Inkling 2) ship a Jinja template and answer in their own message
+ * markup, so they need the template rendered and the reply parsed. llama.cpp's
+ * `common` library does both; this unit turns its result into the text the rest
+ * of the SDK already reads:
+ *
+ *   <think>reasoning</think>answer
+ *
+ * Tools are not passed to llama.cpp. Commons describes them in the prompt, and the
+ * `<tool_call>` text the model writes is part of the answer.
+ *
+ * Nothing here needs a context or weights, so the tests run on template text.
+ */
+
+#include "chat.h"
+#include "common.h"
+
+#include <llama.h>
+
+#include <cstddef>
+#include <memory>
+#include <string>
+#include <vector>
+
+namespace runanywhere {
+namespace llamacpp_internal {
+
+struct ChatMessage {
+    std::string role;
+    std::string content;
+    // Placed before the content when the message carries an image.
+    std::string media_marker;
+};
+
+/** One request: the prompt to run, and the reply parser that belongs to it. */
+class ChatExchange {
+   public:
+    ChatExchange(const common_chat_templates* templates, const llama_vocab* vocab,
+                 const common_chat_templates_inputs& inputs);
+
+    std::string prompt() const { return session_.prompt().str(); }
+
+    /**
+     * Tokens of prompt(). Turn markers count as control tokens only where the template
+     * wrote them, so a marker typed by the user stays plain text.
+     *
+     * @param starts_context Add the vocabulary's BOS and EOS, as for a new context.
+     */
+    std::vector<llama_token> tokenize(const llama_vocab* vocab, bool starts_context) const;
+
+    /** Extra stop strings the template asks for. */
+    const std::vector<std::string>& stops() const { return session_.additional_stops(); }
+
+    /** Add one raw token (special tokens rendered). Returns the new SDK text, often empty. */
+    std::string feed(const std::string& piece, llama_token token);
+
+    /** End of generation. Returns whatever is left. */
+    std::string finish();
+
+   private:
+    std::string new_text(const common_chat_msg& message);
+
+    common_chat_session session_;
+    common_chat_input pending_;  // holds a character split across tokens
+    std::size_t reasoning_sent_ = 0;
+    std::size_t content_sent_ = 0;
+    bool thinking_open_ = false;
+};
+
+class ChatFormat {
+   public:
+    /** Null when the model has no template, or llama_chat_apply_template can handle it. */
+    static std::unique_ptr<ChatFormat> for_model(const llama_model* model);
+
+    /** Same rule on template text alone. */
+    static std::unique_ptr<ChatFormat> for_template(const std::string& source);
+
+    /**
+     * @param direct_answer Skip the reasoning phase and start in the answer. Needed when the
+     *        caller turned thinking off, and when a grammar constrains the output: the grammar
+     *        describes the answer, not the model's own markup around it.
+     * @return Null when the template rejects the messages.
+     */
+    std::unique_ptr<ChatExchange> start(const std::vector<ChatMessage>& messages,
+                                        bool direct_answer) const;
+
+   private:
+    ChatFormat(common_chat_templates_ptr templates, const llama_vocab* vocab,
+               bool has_thinking_switch);
+
+    common_chat_templates_ptr templates_;
+    const llama_vocab* vocab_;
+    bool has_thinking_switch_;
+};
+
+}  // namespace llamacpp_internal
+}  // namespace runanywhere
+
+#endif  // RUNANYWHERE_LLAMACPP_CHAT_FORMAT_H
```

**File**: `engines/llamacpp/llamacpp_backend.cpp` (modified, +80/-15)
```diff
@@ -37,6 +37,7 @@ static void rac_batch_add(llama_batch& batch, llama_token id, llama_pos pos,
 #include <fstream>
 #include <optional>
 #include <string>
+#include <string_view>
 #include <sys/stat.h>
 #include <vector>
 
@@ -650,6 +651,7 @@ bool LlamaCppTextGeneration::load_model(const std::string& model_path,
     llama_sampler_chain_add(sampler_, llama_sampler_init_greedy());
 
     cached_prompt_tokens_.clear();
+    chat_format_ = llamacpp_internal::ChatFormat::for_model(model_);
     model_loaded_ = true;
     RAC_LOG_INFO("LLM.LlamaCpp", "Model loaded successfully: context_size=%d", context_size_);
 
@@ -688,6 +690,9 @@ bool LlamaCppTextGeneration::unload_model_internal() {
         context_ = nullptr;
     }
 
+    chat_exchange_.reset();
+    chat_format_.reset();
+
     if (model_) {
         llama_model_free(model_);
         model_ = nullptr;
@@ -712,6 +717,7 @@ std::string LlamaCppTextGeneration::build_prompt(const TextGenerationRequest& re
     // (both callers build the prompt immediately before run_decode_loop, under
     // the same mutex).
     prompt_used_fallback_format_ = false;
+    chat_exchange_.reset();
 
     if (!request.messages.empty()) {
         messages = request.messages;
@@ -724,10 +730,12 @@ std::string LlamaCppTextGeneration::build_prompt(const TextGenerationRequest& re
         // multi-turn Gemma prompt falls through to the single-user-message path
         // below, which collapses the whole conversation into one turn — the model
         // then answers as if it had no history.
-        if (request.prompt.find("<|im_start|>") != std::string::npos ||
-            request.prompt.find("<|begin_of_text|>") != std::string::npos ||
-            request.prompt.find("<start_of_turn>") != std::string::npos ||
-            request.prompt.find("[INST]") != std::string::npos) {
+        //
+        // None of these belong to a ChatFormat template, so there they are user text.
+        if (!chat_format_ && (request.prompt.find("<|im_start|>") != std::string::npos ||
+                              request.prompt.find("<|begin_of_text|>") != std::string::npos ||
+                              request.prompt.find("<start_of_turn>") != std::string::npos ||
+                              request.prompt.find("[INST]") != std::string::npos)) {
             RAC_LOG_INFO("LLM.LlamaCpp",
                          "Prompt already contains chat template tokens, using as-is (len=%zu)",
                          request.prompt.length());
@@ -740,8 +748,47 @@ std::string LlamaCppTextGeneration::build_prompt(const TextGenerationRequest& re
         return "";
     }
 
-    std::string formatted = apply_chat_template(messages, request.system_prompt, true);
-    return formatted;
+    if (chat_format_) {
+        std::string prompt = start_chat_exchange(messages, request);
+        if (!prompt.empty()) {
+            return prompt;
+        }
+    }
+    return apply_chat_template(messages, request.system_prompt, true);
+}
+
+std::vector<llama_token>
+LlamaCppTextGeneration::tokenize_prompt(const std::string& prompt) const {
+    return chat_exchange_ ? chat_exchange_->tokenize(llama_model_get_vocab(model_), true)
+                          : common_tokenize(context_, prompt, true, true);
+}
+
+std::string LlamaCppTextGeneration::start_chat_exchange(
+    const std::vector<std::pair<std::string, std::string>>& messages,
+    const TextGenerationRequest& request) {
+    std::vector<llamacpp_internal::ChatMessage> chat;
+    chat.reserve(messages.size() + 1);
+    if (!request.system_prompt.empty()) {
+        chat.push_back({"system", request.system_prompt, {}});
+    }
+    for (const auto& [role, content] : messages) {
+        std::string role_lower = role;
+        std::transform(role_lower.begin(), role_lower.end(), role_lower.begin(), ::tolower);
+        chat.push_back({std::move(role_lower), content, {}});
+    }
+    if (request.disable_thinking) {
+        // Commons prepends Qwen's control token for every thinking model. These
+        // formats turn thinking off in the prompt itself and would read it as text.
+        // Typed by a user, the line asks for the same thing.
+        constexpr std::string_view kNoThink = "/no_think\n";
+        std::string& last = chat.back().content;
+        if (last.starts_with(kNoThink)) {
+            last.erase(0, kNoThink.size());
+        }
+    }
+    chat_exchange_ =
+        chat_format_->start(chat, request.disable_thinking || !request.grammar.empty());
+    return chat_exchange_ ? chat_exchange_->prompt() : std::string();
 }
 
 /**
@@ -946,12 +993,16 @@ int LlamaCppTextGeneration::run_decode_loop(llama_sampler* sampler, llama_batch&
     // only. Without them the model writes the next turn and it is rendered and
     // spoken as if it were the answer.
     const std::vector<std::string>* stops = &kBuiltinStopSequences;
-    std::vector<std::string> stops_with_fallback;
+    std::vector<std::string> request_stops;
     if (prompt_used_fallback
```

**File**: `engines/llamacpp/llamacpp_backend.h` (modified, +16/-0)
```diff
@@ -9,11 +9,14 @@
  * (rac_llm_llamacpp.cpp).
  */
 
+#include "chat_format.h"
+
 #include <llama.h>
 
 #include <atomic>
 #include <cstdint>
 #include <functional>
+#include <memory>
 #include <mutex>
 #include <nlohmann/json.hpp>
 #include <string>
@@ -46,6 +49,7 @@ struct TextGenerationRequest {
     int64_t seed = 0;     // 0 = LLAMA_DEFAULT_SEED
     int n_threads = 0;    // 0 = backend default (model-load thread count)
     std::string grammar;  // GBNF rule text; empty = unconstrained
+    bool disable_thinking = false;
     std::vector<std::string> stop_sequences;
 };
 
@@ -216,6 +220,12 @@ class LlamaCppTextGeneration {
     std::string
     apply_chat_template(const std::vector<std::pair<std::string, std::string>>& messages,
                         const std::string& system_prompt, bool add_assistant_token);
+    // Tokens for a new context, from the prompt build_prompt() just returned.
+    std::vector<llama_token> tokenize_prompt(const std::string& prompt) const;
+    // Prompt from chat_format_; empty when the template rejects the messages.
+    std::string
+    start_chat_exchange(const std::vector<std::pair<std::string, std::string>>& messages,
+                        const TextGenerationRequest& request);
     // Plain "role: content" prompt used when llama.cpp cannot apply the GGUF's
     // chat template. Sets prompt_used_fallback_format_ — see the definition.
     std::string plain_text_fallback_prompt(const std::vector<llama_chat_message>& chat_messages,
@@ -248,6 +258,12 @@ class LlamaCppTextGeneration {
     // run_decode_loop, all under mutex_ within one generate call.
     bool prompt_used_fallback_format_ = false;
 
+    // Set at load for models whose chat template llama_chat_apply_template does
+    // not know. chat_exchange_ belongs to the prompt build_prompt last made and
+    // is null when that prompt did not come from chat_format_.
+    std::unique_ptr<llamacpp_internal::ChatFormat> chat_format_;
+    std::unique_ptr<llamacpp_internal::ChatExchange> chat_exchange_;
+
     // Cached sampler parameters — skip rebuild when unchanged
     float cached_temperature_ = -1.0f;
     float cached_top_p_ = -1.0f;
```

---

### Incident Patch 3: `6fda0208` (2026-12-26)
**Commit Message**: fix(cmake): fail CppDesktopKit when RAC_PLUGIN_API_VERSION cannot be parsed (#878) (#1340)

* fix(cmake): fail CppDesktopKit when RAC_PLUGIN_API_VERSION cannot be parsed (#878)

CppDesktopKit.cmake fell back to ABI 9 when the regex found nothing (the
header is at 14u), and because REGEX REPLACE returns its input unchanged
on a miss, a malformed define line passed through verbatim as the
version. Either value would ship in share/runanywhere/PLUGIN_API_VERSION
and RunAnywhereConfig.

Parse with REGEX MATCH and a capture group, and stop the configure with
FATAL_ERROR on a miss, matching engines/neurt/CMakeLists.txt.

* fix(cmake): anchor the RAC_PLUGIN_API_VERSION match at both ends

The unanchored match accepted a prefix of the value, so `0x0e` exported 0
and `14oops` exported 14. Anchor it so only whitespace or a comment may
follow the number (and allow a CR from a CRLF checkout). Two matching
defines now also fail instead of picking one.

* cmake: require a single RAC_PLUGIN_API_VERSION define

file(STRINGS) returns every matching line as a list, so a second define
was joined onto the first with ';' and, when the first carried a //
comment, swallowed by it. Require exactly one matc

**File**: `cmake/CppDesktopKit.cmake` (modified, +21/-5)
```diff
@@ -131,11 +131,27 @@ endif()
 
 # Plugin ABI from the public header, not a stale comment.
 set(_abi_header "${RAC_SOURCE_DIR}/core/include/rac/plugin/rac_plugin_entry.h")
-file(STRINGS "${_abi_header}" _abi_line REGEX "#define[ \t]+RAC_PLUGIN_API_VERSION")
-string(REGEX REPLACE ".*[^0-9]([0-9]+)u?.*" "\\1" RAC_PLUGIN_API_VERSION "${_abi_line}")
-if(NOT RAC_PLUGIN_API_VERSION)
-    set(RAC_PLUGIN_API_VERSION "9")
-endif()
+file(STRINGS "${_abi_header}" _abi_line REGEX "#[ \t]*define[ \t]+RAC_PLUGIN_API_VERSION[ \t]")
+# Exactly one define: file(STRINGS) returns a list, and a second define would
+# otherwise be joined onto the first with `;` and could hide inside its comment.
+list(LENGTH _abi_line _abi_count)
+# REGEX MATCH, not REPLACE: REPLACE hands back its input unchanged on a miss,
+# which would let a malformed line through as the "version". The match is
+# anchored at both ends (only whitespace or one comment may follow the value; a
+# block comment ends at its first `*/`), so `0x0e` or `14oops` fail rather than
+# export a truncated prefix. A parse failure stops the configure, like
+# engines/neurt/CMakeLists.txt: a guessed number would ship in
+# share/runanywhere/PLUGIN_API_VERSION and RunAnywhereConfig.
+set(_abi_match "")
+if(_abi_count EQUAL 1)
+    string(REGEX MATCH
+           "^[ \t]*#[ \t]*define[ \t]+RAC_PLUGIN_API_VERSION[ \t]+([0-9]+)[uU]?[ \t\r]*(//.*|/\\*([^*]|\\*+[^*/])*\\*+/)?[ \t\r]*$"
+           _abi_match "${_abi_line}")
+endif()
+if(NOT _abi_match)
+    message(FATAL_ERROR "Could not read RAC_PLUGIN_API_VERSION from ${_abi_header}")
+endif()
+set(RAC_PLUGIN_API_VERSION "${CMAKE_MATCH_1}")
 
 set(_kit_depends rac_commons)
 foreach(_t IN ITEMS
```

#### Recent Merged Pull Requests:
- **PR #1489** (2026-12-26): chore(deps): combine seven dependency updates and five model additions (@sanchitmonga22)
- **PR #1480** (2026-12-26): fix(react-native): preserve EventBus read order and discard buffered events on close (@Deepthanush1337)
- **PR #1478** (2026-12-26): fix(proto-ts): close streamFactory iterators on return (@Deepthanush1337)
- **PR #1476** (closed): feat(python): add Inkling 2 Mini to the model catalog (@sanchitmonga22)
- **PR #1475** (closed): feat(catalog): add NVIDIA Nemotron 3 and 3.5 chat models (@sanchitmonga22)
- **PR #1474** (closed): feat(python): add Gemma 3, Gemma 3n and Gemma 4 to the model catalog (@sanchitmonga22)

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

## X. react-native): serialize commons log level sync and handle rejections

**RULE**:
When implementing operations in `bindings/react-native/packages/core/src/Foundation/Logging/Services/LoggingManager.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in RunanywhereAI/runanywhere-sdks. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b5c04891`: react-native): serialize commons log level sync and handle rejections. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `bindings/react-native/packages/core/src/Foundation/Logging/Services/LoggingManager.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
/**
 * Receives C-ABI minimum log level changes. May return a promise (the Nitro
 * `loggerSetMinLevel` call does); if it does, updates are serialized.
 */
export type CommonsLogLevelSink = (level: LogLevel) => void | Promise<void>;
// Serialization state for async sinks. Nitro runs each `loggerSetMinLevel`
// on a shared thread pool with no completion ordering, so concurrent calls
// could land out of order. At most one call is in flight; changes made in
// the meantime collapse into `_queuedCommonsLevel`, and only the latest is
// sent once the in-flight call settles, so commons always ends at the last
// level the app set.
//
// The queue is shared across sink replacement on purpose: the sink is only
// replaced when the SDK re-initializes, and every sink writes the same native
// logger, so a new sink's first call waits for an older call still in flight
// rather than racing it (which could leave commons at the stale level).
let _inFlightCommonsSync: Promise<void> | null = null;
let _queuedCommonsLevel: LogLevel | null = null;

function isPromiseLike(value: unknown): value is PromiseLike<void> {
  return (
    typeof value === 'object' &&
    value !== null &&
    typeof (value
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
export type CommonsLogLevelSink = (level: LogLevel) => void;
    sink(LoggingManager.shared.configuration.minLogLevel);
    if (_commonsLogLevelSink) {
      try {
        _commonsLogLevelSink(level);
      } catch {
        // Sink call failed
      }
    }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b5c04891` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
