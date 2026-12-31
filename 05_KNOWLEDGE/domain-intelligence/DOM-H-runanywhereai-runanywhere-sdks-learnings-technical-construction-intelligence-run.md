# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: runanywhereai-runanywhere-sdks-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "runanywhereai-runanywhere-sdks-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T01:39:17.811Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-runanywhereai-runanywhere-sdks-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [runanywhereai-runanywhere-sdks-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T01:39:17.811Z`  
> **Learning ID**: `LEARN-EVO-runanywhereai-runanywhere-sdks-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from runanywhereai-runanywhere-sdks-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/runanywhereai-runanywhere-sdks-learnings.md`  
> **Source**: github ([https://github.com/RunanywhereAI/runanywhere-sdks](https://github.com/RunanywhereAI/runanywhere-sdks))  
> **Source Version**: `24152334`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T01:39:07.338Z  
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
> **Harvest Timestamp**: 2026-12-31T01:39:07.333Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `RunanywhereAI/runanywhere-sdks`
- **Description**: Production ready toolkit to run AI locally
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 10361 stars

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
            if (!isRegistered && !isSherpaRegistered) return

            if (isSherpaRegistered) {
                val sherpaResult = unregisterSherpaNative()
                if (sherpaResult == RunAnywhereBridge.RAC_SUCCESS ||
                    sherpaResult == RunAnywhereBridge.RAC_ERROR_MODULE_NOT_FOUND
                ) {
                    isSherpaRegistered = false
                    logger.info("Sherpa backend unregistered")
                } else if (sherpaResult == RunAnywhereBridge.RAC_ERROR_PLUGIN_BUSY) {
                    logger.warning(
                        "Sherpa backend still leased by a loaded model; unload it and retry unregistration",
                    )
                } else {
                    logger.warning("Sherpa unregistration failed with code: $sherpaResult")
                }
            }

            if (isRegistered) {
                val result = unregisterNative()
                if (result == RunAnywhereBridge.RAC_SUCCESS ||
                    result == RunAnywhereBridge.RAC_ERROR_MODULE_NOT_FOUND
                ) {
                    isRegistered = false
                    logger.info("ONNX backend unregistered")
                } else if (result == RunAnywhereBridge.RAC_ERROR_PLUGIN_BUSY) {
                    logger.warning(
                        "ONNX backend still leased by a loaded model; unload it and retry unregistration",
                    )
                } else {
                    logger.warning("ONNX unregistration failed with code: $result")
                }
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
- **Issue #1683** (2026-12-28): **Swift live RAG Solutions test waits for rag.query, but retrieve emits rag.search**
  *Symptoms*: Follow-up from #1654 by @antcybersec — thanks again for that PR!  ## What `testRagSolutionRunsAgainstLiveSessionWhenModelsAreAvailable` waits for a completion event whose operation id is `rag.query` (`bindings/swift/Tests/RunAnywhereTests/SolutionsSurfaceTests.swift:204`). Since #1654 the Solutions retrieve step runs a retrieval-only search, so that event now carries `rag.search`. Nothing else in the pipeline emits `rag.query`, so the test times out after 120 seconds.  ## Why it matters The test is skipped unless `RAG_TEST_EMBED_MODEL`, `RAG_TEST_EMBED_VOCAB` and `RAG_TEST_LLM_MODEL` are set, so CI stays green and only someone running it with real models sees the failure. It is the Swift check that a Solutions RAG config reaches a live session.  ## Suggested approach - Change the guard to `event.operationID == "rag.search"`. The event kind `.ragQueryCompleted` stays the same. - Update the comment above it (lines 197-200), which still says RetrieveNode calls `rac_rag_query_proto`. - Keep the subscription after the direct `session.search` call, because that call publishes `rag.search` too.  ## Done when - [ ] The test passes with the three model paths set. - [ ] The comment describes the retrieval-only search.  Not blocking #1654. @antcybersec, you know this code well now — you're welcome to take this one if you're interested. <!-- oss-pr-review-merge v1 kind=followup-issue head=1b12047 pr=1654 t=9b6db1745c --> 

- **Issue #1658** (2026-12-28): **Forced tool choice fails once max_tool_calls is used up and tools stay available**
  *Symptoms*: Follow-up from #1482 by @howe8943-afk — thanks again for that PR!  ## What When the call budget is used up, the follow-up prompt correctly leaves the tools out (`tool_calling_session.cpp:1138-1141`). The grammar check for the same turn still reads the original `keep_tools_available` setting (`tool_calling_session.cpp:747-749`). With a REQUIRED or SPECIFIC tool choice, the grammar therefore forces one more call, and the budget check rejects it. The run loop has the same mismatch (`tool_calling_run_loop.cpp:629-632` and `890-892`). This was already the case before #1482.  ## Why it matters The request ends with "model requested another tool after max_tool_calls was reached", even though every requested tool ran successfully, and the user never gets the final answer. The public Web options always set `keepToolsAvailable: true`, so from reading the code, a `required` or `forced` tool choice can hit this there on engines that apply the grammar.  ## Suggested approach - Work out once per turn whether another call is still allowed: `keep_tools_available` is on and the budget is not used up. - Use that value for both the follow-up prompt and `tool_grammar_constrained_this_turn`, in the session and in the run loop. - Decide whether a forced choice should keep forcing calls after the first one, or only apply until one call has been made.  ## Done when - [ ] With REQUIRED or SPECIFIC, `keep_tools_available=true` and the budget used up, the next generation has no tool grammar and the req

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

### Incident Patch 1: `24152334` (2026-12-29)
**Commit Message**: fix(release): last fixes before 0.21.0 (#1749)

* ci(ios): configure the iOS slices with Ninja

Each configure probe went through xcodebuild, about 25 minutes per run for the two slices.

* fix(react-native): cancel a RAG query only while its own stream is running

The native cancel stops whichever query is running, so closing a refused or finished stream could stop another one.

* fix(rag): order equal BM25 scores by chunk id

Equal scores came back in hash-map order, so the top_k cut could differ between runs.

* fix(flutter): keep the MLX state when dispose cannot unregister the runtime

* ci(ios): reuse compiled native code between swift-spm runs

The job compiles llama.cpp, protobuf and Abseil three times on every push.

* fix(llamacpp): report a failed batch allocation in the decision engine

The arrays from llama_batch_init were written to without a null check.

* fix(swift): keep the cloud registration flag in step with the native call

register() set its flag before calling into commons and unregister() cleared
it after, each outside the lock. Two threads could leave the flag saying
registered while the native backend was gone. Both now make the native call
while holding t

**File**: `.github/actions/setup-toolchain/action.yml` (modified, +16/-0)
```diff
@@ -35,6 +35,16 @@ runs:
         grep -E '^[A-Z_][A-Z0-9_]*=' "$VERSIONS_FILE"
         echo "::endgroup::"
 
+    # Git waits forever on a clone that crawls, which has used up a job's whole
+    # time limit during the CMake configure step. Below 50 kB/s for a minute git
+    # now gives up, and FetchContent's own retry starts a new clone.
+    - name: Give up on stalled git downloads
+      shell: bash
+      run: |
+        set -euo pipefail
+        echo "GIT_HTTP_LOW_SPEED_LIMIT=50000" >> "$GITHUB_ENV"
+        echo "GIT_HTTP_LOW_SPEED_TIME=60" >> "$GITHUB_ENV"
+
     - name: Validate platform selector
       shell: bash
       env:
@@ -71,6 +81,12 @@ runs:
           exit 1
         fi
 
+    # The iOS CMake presets use the Ninja generator.
+    - name: Install Ninja (iOS)
+      if: inputs.platform == 'ios'
+      shell: bash
+      run: brew install ninja
+
     - name: Setup JDK (Android/SDK)
       if: inputs.platform == 'android' || inputs.platform == 'java'
       uses: actions/setup-java@v5
```

**File**: `.github/workflows/pr-build.yml` (modified, +28/-1)
```diff
@@ -428,6 +428,17 @@ jobs:
         run: bash core/scripts/ios/download-onnx.sh
       - name: Download vendored Sherpa-ONNX (iOS xcframework)
         run: bash core/scripts/ios/download-sherpa-onnx.sh
+      # One entry per set of pinned versions, written by main only, so it stays
+      # small. ccache still hashes every input, so nothing stale is ever linked.
+      - name: Install ccache
+        run: brew install ccache
+      - name: Restore compiled native dependencies
+        id: ccache
+        uses: actions/cache/restore@v4
+        with:
+          path: ${{ runner.temp }}/ccache
+          key: ccache-apple-${{ hashFiles('core/VERSIONS', 'dependencies/versions.json') }}
+          restore-keys: ccache-apple-
       - name: Build pinned Sherpa/ONNX static inventory (macOS arm64)
         run: bash core/scripts/macos/download-sherpa-onnx.sh
       - name: Build XCFramework
@@ -438,7 +449,23 @@ jobs:
           # package COMPILES and LINKS, not that ANE inference works. The script otherwise refuses
           # to package a stub, so opt in explicitly — this artifact is never shipped.
           RAC_ALLOW_NEURT_STUB: "1"
-        run: ./bindings/swift/scripts/build-core-xcframework.sh
+          CMAKE_C_COMPILER_LAUNCHER: ccache
+          CMAKE_CXX_COMPILER_LAUNCHER: ccache
+          CMAKE_OBJC_COMPILER_LAUNCHER: ccache
+          CMAKE_OBJCXX_COMPILER_LAUNCHER: ccache
+          CCACHE_DIR: ${{ runner.temp }}/ccache
+          CCACHE_COMPILERCHECK: content
+          CCACHE_MAXSIZE: 500M
+        run: |
+          set -euo pipefail
+          ./bindings/swift/scripts/build-core-xcframework.sh
+          ccache --show-stats
+      - name: Save compiled native dependencies
+        if: github.ref == 'refs/heads/main' && steps.ccache.outputs.cache-hit != 'true'
+        uses: actions/cache/save@v4
+        with:
+          path: ${{ runner.temp }}/ccache
+          key: ${{ steps.ccache.outputs.cache-primary-key }}
       - name: Build all Swift products and run tests
         env:
           RUNANYWHERE_USE_LOCAL_NATIVES: "1"
```

**File**: `CMakeLists.txt` (modified, +6/-4)
```diff
@@ -52,8 +52,7 @@ project(runanywhere
 #             OBJC enabled, the Makefiles/Ninja generators have no Objective-C
 #             language and fall back to compiling .m as Objective-C++ (clang++
 #             -std=c++17), which rejects those conversions and breaks the Metal
-#             build. (The Xcode generator used for the iOS presets maps .m->OBJC
-#             natively, which is why device builds were unaffected.)
+#             build.
 # `enable_language` inside a subdirectory doesn't populate the CMAKE_OBJC*_*
 # toolchain variables the generator needs — it must run before subdirectories.
 if(APPLE)
@@ -191,9 +190,10 @@ list(APPEND CMAKE_MODULE_PATH
 )
 
 # Shared cmake/ helper modules. The includes are OPTIONAL so a missing
-# helper degrades gracefully rather than failing configure.
+# helper degrades gracefully rather than failing configure. The sanitizer one is
+# required: skipping it would leave a sanitizer build running without one.
 include(platform   OPTIONAL)   # rac_detect_platform()
-include(sanitizers OPTIONAL)   # rac_apply_sanitizer()
+include(sanitizers)            # rac_enable_sanitizer()
 include(plugins    OPTIONAL)   # rac_add_engine_plugin() / rac_force_load()
 include(protobuf   OPTIONAL)   # RAC_HAVE_PROTOBUF / RAC_ABSL_LIBS
 
@@ -223,6 +223,8 @@ if(WIN32)
     add_compile_definitions(_USE_MATH_DEFINES)
 endif()
 
+rac_enable_sanitizer()
+
 # =============================================================================
 # Subdirectories
 # =============================================================================
```

**File**: `CMakePresets.json` (modified, +6/-2)
```diff
@@ -9,7 +9,9 @@
             "generator": "Ninja",
             "binaryDir": "${sourceDir}/build/${presetName}",
             "cacheVariables": {
-                "CMAKE_EXPORT_COMPILE_COMMANDS": "ON"
+                "CMAKE_EXPORT_COMPILE_COMMANDS": "ON",
+                "CMAKE_EP_GIT_CLONE_RETRY_COUNT": "4",
+                "CMAKE_EP_GIT_CLONE_RETRY_DELAY": "20"
             }
         },
         {
@@ -273,9 +275,11 @@
         {
             "name": "ios-device",
             "displayName": "iOS arm64 device (cross-compile)",
-            "generator": "Xcode",
+            "generator": "Ninja",
             "binaryDir": "${sourceDir}/build/${presetName}",
             "cacheVariables": {
+                "CMAKE_EP_GIT_CLONE_RETRY_COUNT": "4",
+                "CMAKE_EP_GIT_CLONE_RETRY_DELAY": "20",
                 "CMAKE_SYSTEM_NAME": "iOS",
                 "CMAKE_OSX_ARCHITECTURES": "arm64",
                 "CMAKE_OSX_DEPLOYMENT_TARGET": "17.5",
```

**File**: `bindings/flutter/packages/runanywhere/.pubignore` (added, +4/-0)
```diff
@@ -0,0 +1,4 @@
+# The repository does not track the generated bindings, but the package does not compile without them.
+# `package-sdk.sh` generates them first and then checks that they are in the published file list.
+!lib/generated/
+!android/src/main/kotlin/com/runanywhere/sdk/generated/
```

**File**: `bindings/flutter/packages/runanywhere/android/proguard-rules.pro` (modified, +31/-0)
```diff
@@ -6,3 +6,34 @@
 
 # Keep RunAnywhere plugin classes
 -keep class ai.runanywhere.sdk.** { *; }
+
+# okhttp_transport_adapter.cpp resolves this exact transport class, methods,
+# response types, and backing fields with FindClass/GetStaticMethodID/GetFieldID.
+-keep,allowoptimization class com.runanywhere.sdk.httptransport.OkHttpHttpTransport {
+    public static com.runanywhere.sdk.httptransport.OkHttpHttpTransport$HttpResponse executeRequest(java.lang.String, java.lang.String, java.lang.String[], byte[], long, boolean);
+    public static com.runanywhere.sdk.httptransport.OkHttpHttpTransport$StreamResponse executeStreamingRequest(java.lang.String, java.lang.String, java.lang.String[], byte[], long, long, long, boolean);
+    public static com.runanywhere.sdk.httptransport.OkHttpHttpTransport$StreamResponse executeResumeRequest(java.lang.String, java.lang.String, java.lang.String[], byte[], long, long, long, long, boolean);
+    private static native boolean deliverChunkNative(long, long, byte[], int, long, long);
+}
+
+-keep,allowoptimization class com.runanywhere.sdk.httptransport.OkHttpHttpTransport$HttpResponse {
+    int statusCode;
+    java.lang.String[] headers;
+    byte[] bodyBytes;
+    java.lang.String errorMessage;
+    boolean cancelled;
+}
+
+-keep,allowoptimization class com.runanywhere.sdk.httptransport.OkHttpHttpTransport$StreamResponse {
+    int statusCode;
+    java.lang.String[] headers;
+    java.lang.String errorMessage;
+    boolean cancelled;
+}
+
+# These exact native declarations bind to exported long-form JNI symbols in
+# commons' okhttp_transport_adapter.cpp.
+-keep,allowoptimization class com.runanywhere.sdk.native.bridge.RunAnywhereBridge {
+    public static native int racHttpTransportRegisterOkHttp();
+    public static native int racHttpTransportUnregisterOkHttp();
+}
```

**File**: `bindings/flutter/packages/runanywhere_mlx/lib/mlx.dart` (modified, +4/-1)
```diff
@@ -90,8 +90,11 @@ abstract final class MLX {
   }
 
   /// Releases Dart-side binding state after unregistering the runtime.
+  ///
+  /// Keeps that state when the runtime cannot be unregistered, because it is
+  /// still in use.
   static Future<void> dispose() async {
-    await unregister();
+    if (!await unregister()) return;
     _bindings = null;
     _isRegistered = false;
   }
```

**File**: `bindings/flutter/scripts/package-sdk.sh` (modified, +44/-18)
```diff
@@ -70,6 +70,22 @@ echo ">> Flutter SDK packaging (mode=${RAC_BUILD_MODE})"
 # all resolve to nothing.
 "${REPO_ROOT}/idl/codegen/ensure_generated.sh" --only dart
 
+# The same two trees, relative to packages/runanywhere. The repository ignores them, and pub
+# leaves out ignored files unless the package's .pubignore names them.
+GENERATED_TREES=(
+    lib/generated
+    android/src/main/kotlin/com/runanywhere/sdk/generated
+)
+
+# Fails unless every generated file is in the file list `pub publish --dry-run` printed.
+validate_generated_files_published() {
+    local listing="$1" file
+    while IFS= read -r file; do
+        grep -Fq "── $(basename "$file") (" "$listing" || \
+            validation_failure "$file would be missing from the published package"
+    done < <(find "${GENERATED_TREES[@]}" -type f)
+}
+
 QHEXRT_ROOT="$FLUTTER_ROOT/packages/runanywhere_qhexrt"
 
 # A public packaging run must not inherit private binaries from a prior local
@@ -504,24 +520,29 @@ validate_public_remote_binary_contract() {
         package_manifest="$pkg_dir/ios/$pkg/Package.swift"
         cmp -s "$REPO_ROOT/LICENSE" "$pkg_dir/LICENSE" || { echo "ERROR: $pkg must ship the canonical RunAnywhere LICENSE" >&2; exit 1; }
         grep -Fq "s.license          = { :type => 'RunAnywhere License', :file => '../LICENSE' }" "$podspec" || { echo "ERROR: $pkg podspec has incorrect license metadata" >&2; exit 1; }
-        if [ "$pkg" = "runanywhere_mlx" ]; then
-            [ -f "$pkg_dir/.pubignore" ] || { echo "ERROR: runanywhere_mlx requires its reviewed generated-payload .pubignore" >&2; exit 1; }
-            expected_pubignore="$(printf '%s\n' \
-                '.dart_tool/' \
-                '.flutter-plugins' \
-                '.flutter-plugins-dependencies' \
-                'build/' \
-                '*.iml' \
-                'ios/runanywhere_mlx/Frameworks/' \
-                'ios/runanywhere_mlx/Resources/' \
-                'ios/runanywhere_mlx/ThirdPartyNotices/')"
+        expected_pubignore=""
+        case "$pkg" in
+            runanywhere)
+                expected_pubignore="$(printf '!%s/\n' "${GENERATED_TREES[@]}")"
+                ;;
+            runanywhere_mlx)
+                expected_pubignore="$(printf '%s\n' \
+                    '.dart_tool/' \
+                    '.flutter-plugins' \
+                    '.flutter-plugins-dependencies' \
+                    'build/' \
+                    '*.iml' \
+                    'ios/runanywhere_mlx/Frameworks/' \
+                    'ios/runanywhere_mlx/Resources/' \
+                    'ios/runanywhere_mlx/ThirdPartyNotices/')"
+                ;;
+        esac
+        actual_pubignore=""
+        if [ -e "$pkg_dir/.pubignore" ]; then
             actual_pubignore="$(sed -E '/^[[:space:]]*(#|$)/d' "$pkg_dir/.pubignore")"
-            if [ "$actual_pubignore" != "$expected_pubignore" ]; then
-                echo "ERROR: runanywhere_mlx .pubignore drifted from the reviewed generated-payload contract" >&2
-                exit 1
-            fi
-        elif [ -e "$pkg_dir/.pubignore" ]; then
-            echo "ERROR: $pkg .pubignore would override the remote-binary publish contract" >&2
+        fi
+        if [ "$actual_pubignore" != "$expected_pubignore" ]; then
+            echo "ERROR: $pkg .pubignore differs from the reviewed publish contract" >&2
             exit 1
         fi
 
@@ -663,9 +684,14 @@ for pkg_dir in "$FLUTTER_ROOT/packages"/*/; do
         if ! flutter pub get; then
             validation_failure "pub get failed for $pkg"
         fi
-        if ! flutter pub publish --dry-run; then
+        publish_listing="$(mktemp)"
+        trap 'rm -f "$publish_listing"' EXIT
+        if ! flutter pub publish --dry-run 2>&1 | tee "$publish_listing"; then
             validation_failure "pub publish dry-run failed for $pkg"
         fi
+        if [ "$pkg" = "runanywhere" ]; then
+            validate_generated_files_published "$publish_listing"
+        fi
     )
 done
 
```

---

### Incident Patch 2: `b0f9f06c` (2026-12-28)
**Commit Message**: fix(rag): track pending and committed content hash reservations (#1619)

* fix(rag): track pending and committed content hash reservations

* test(rag): cover pending hash wait/retry, exception cleanup, and clear race

* fix(rag): roll back vector and bm25 writes if bm25 batch insert throws

* fix(rag): avoid decrementing bm25 total_chunks on partial rollback

**File**: `core/src/features/rag/bm25_index.cpp` (modified, +1/-1)
```diff
@@ -165,8 +165,8 @@ void BM25Index::remove_chunk(const std::string& chunk_id) {
     if (len_it != chunk_lengths_.end()) {
         total_length_ -= len_it->second;
         chunk_lengths_.erase(len_it);
+        --total_chunks_;
     }
-    --total_chunks_;
 
     avg_chunk_length_ = (total_chunks_ > 0) ? static_cast<double>(total_length_) /
                                                   static_cast<double>(total_chunks_)
```

**File**: `core/src/features/rag/rag_backend.cpp` (modified, +20/-9)
```diff
@@ -435,27 +435,38 @@ bool RAGBackend::add_document(const std::string& text, const nlohmann::json& met
         doc_chunks.push_back(std::move(chunk));
     }
 
+    std::vector<std::pair<std::string, std::string>> bm25_chunks;
+    if (bm25_index_ && !doc_chunks.empty()) {
+        bm25_chunks.reserve(doc_chunks.size());
+        for (const auto& chunk : doc_chunks) {
+            bm25_chunks.emplace_back(chunk.id, chunk.text);
+        }
+    }
+
     if (!doc_chunks.empty() && !vector_store_->add_chunks_batch(doc_chunks)) {
         LOGE("Failed to add chunks batch to vector store");
         set_error(out_error, "The document index rejected this document's passages.");
         return false;
     }
 
+    if (bm25_index_ && !bm25_chunks.empty()) {
+        try {
+            bm25_index_->add_chunks_batch(bm25_chunks);
+        } catch (...) {
+            for (const auto& chunk : doc_chunks) {
+                bm25_index_->remove_chunk(chunk.id);
+                vector_store_->remove_chunk(chunk.id);
+            }
+            throw;
+        }
+    }
+
     auto& entry = existing->second;
     entry.chunk_ids = std::move(chunk_ids);
     entry.in_flight = false;
     reservation_guard.dismiss();
     ingest_cv_.notify_all();
 
-    if (bm25_index_ && !doc_chunks.empty()) {
-        std::vector<std::pair<std::string, std::string>> bm25_chunks;
-        bm25_chunks.reserve(doc_chunks.size());
-        for (const auto& chunk : doc_chunks) {
-            bm25_chunks.emplace_back(chunk.id, chunk.text);
-        }
-        bm25_index_->add_chunks_batch(bm25_chunks);
-    }
-
     LOGI("Successfully added %zu chunks from document", doc_chunks.size());
     return true;
 }
```

**File**: `core/tests/test_advanced_modality_proto_abi.cpp` (modified, +181/-0)
```diff
@@ -13,6 +13,7 @@
 #include <fstream>
 #include <limits>
 #include <map>
+#include <stdexcept>
 #include <string>
 #include <thread>
 #include <vector>
@@ -103,6 +104,9 @@ std::atomic<int> g_dummy_llm_post_cancel_result{RAC_ERROR_CANCELLED};
 std::atomic<int> g_dummy_llm_consumer_stop_result{RAC_ERROR_CANCELLED};
 std::atomic<bool> g_dummy_llm_callback_after_consumer_stop{false};
 std::atomic<bool> g_dummy_embeddings_block{false};
+std::atomic<bool> g_dummy_embeddings_block_batch{false};
+std::atomic<int> g_dummy_embeddings_fail_count{0};
+std::atomic<bool> g_dummy_embeddings_throw_once{false};
 // What RAG said the texts of its last embed and embed_batch calls are for.
 std::atomic<int32_t> g_dummy_embed_input_type{-1};
 std::atomic<int32_t> g_dummy_embed_batch_input_type{-1};
@@ -474,6 +478,10 @@ rac_result_t dummy_embeddings_embed(void* impl, const char* text,
             std::this_thread::sleep_for(std::chrono::milliseconds(1));
         }
     }
+    if (g_dummy_embeddings_fail_count.load(std::memory_order_acquire) > 0) {
+        g_dummy_embeddings_fail_count.fetch_sub(1, std::memory_order_acq_rel);
+        return RAC_ERROR_PROCESSING_FAILED;
+    }
     if (text && g_dummy_capture_rag_text.load(std::memory_order_acquire)) {
         g_dummy_embeddings_last_texts.emplace_back(text);
     }
@@ -487,6 +495,19 @@ rac_result_t dummy_embeddings_embed_batch(void* impl, const char* const* texts,
     auto* embeddings = static_cast<DummyEmbeddings*>(impl);
     g_dummy_embed_batch_input_type = options != nullptr ? options->input_type : -1;
     embeddings->embed_count += static_cast<int>(count);
+    if (g_dummy_embeddings_block_batch.exchange(false, std::memory_order_acq_rel)) {
+        g_dummy_embeddings_started.store(true, std::memory_order_release);
+        while (!g_dummy_embeddings_release.load(std::memory_order_acquire)) {
+            std::this_thread::sleep_for(std::chrono::milliseconds(1));
+        }
+    }
+    if (g_dummy_embeddings_throw_once.exchange(false, std::memory_order_acq_rel)) {
+        throw std::runtime_error("simulated embedding exception");
+    }
+    if (g_dummy_embeddings_fail_count.load(std::memory_order_acquire) > 0) {
+        g_dummy_embeddings_fail_count.fetch_sub(1, std::memory_order_acq_rel);
+        return RAC_ERROR_PROCESSING_FAILED;
+    }
     if (g_dummy_capture_rag_text.load(std::memory_order_acquire)) {
         for (size_t i = 0; i < count; ++i) {
             if (texts && texts[i]) {
@@ -2365,6 +2386,165 @@ int test_rag_missing_embedding_model_id_fails() {
     return 0;
 }
 
+int test_rag_dedup_reservation_lifecycle() {
+    g_dummy_embedding_output_dimension = 3;
+    g_dummy_embedding_reported_dimension = 0;
+
+    rac_embeddings_service_ops_t embedding_ops = make_embedding_ops();
+    rac_engine_vtable_t onnx = make_vtable("onnx", nullptr, &embedding_ops, nullptr);
+    (void)rac_plugin_unregister("onnx");
+    CHECK(rac_plugin_register(&onnx) == RAC_SUCCESS,
+          "register onnx plugin for dedup reservation lifecycle test");
+
+    auto root = temp_root("rag-dedup-reservation");
+    auto embedding_path = root / "mock-embeddings.onnx";
+    write_file(embedding_path, "ONNXembed");
+    std::string embedding_path_str = embedding_path.string();
+
+    rac_model_info_t embedding_model{};
+    embedding_model.id = const_cast<char*>("rag.embedding.dedup-reservation");
+    embedding_model.name = const_cast<char*>("RAG Dedup Reservation Embedding");
+    embedding_model.category = RAC_MODEL_CATEGORY_EMBEDDING;
+    embedding_model.format = RAC_MODEL_FORMAT_ONNX;
+    embedding_model.framework = RAC_FRAMEWORK_ONNX;
+    embedding_model.local_path = const_cast<char*>(embedding_path_str.c_str());
+    CHECK(rac_register_model(&embedding_model) == RAC_SUCCESS,
+          "RAG dedup reservation embedding model registers");
+
+    runanywhere::v1::RAGConfiguration config;
+    config.set_embedding_model_id("rag.embedding.dedup-reservation");
+    config.set_embedding_dimension(3);
+    config.set_top_k(4);
+    config.set_score_threshold(0.0f);
+    config.set_chunk_size(256);
+    config.set_chunk_overlap(0);
+    std::vector<uint8_t> config_bytes;
+    CHECK(serialize(config, &config_bytes), "dedup reservation RAGConfiguration serializes");
+
+    rac_handle_t session = nullptr;
+    CHECK(rac_rag_session_create_proto(config_bytes.data(), config_bytes.size(), &session) ==
+                  RAC_SUCCESS &&
+              session != nullptr,
+          "dedup reservation RAG session creates");
+
+    auto ingest_doc = [&](const std::string& id, const std::string& text,
+                          runanywhere::v1::RAGStatistics* out_stats) -> rac_result_t {
+        runanywhere::v1::RAGDocument doc;
+        doc.set_id(id);
+        doc.set_text(text);
+        std::vector<uint8_t> doc_bytes;
+        serialize(doc, &doc_bytes);
+        rac_proto_buffer_t out;
+        rac_proto_buffer_init(&out);
+        const rac_result_t rc =
+            rac_rag_ingest_pro
```

---

### Incident Patch 3: `490e1c93` (2026-12-28)
**Commit Message**: fix(llm): publish a failed event when a structured-output schema is rejected (#1642)

* fix(llm): publish a failed event when a structured-output schema is rejected

The one-shot, streaming and from-context paths published the generation
started event and then returned without a failed event when the schema did
not compile. Publish the failed event with the compile message, and send
the terminal error event with that message on the streaming path.

Fixes #1614

* fix(llm): drop stale error details from the rejected-schema stream event

The terminal event copies the thread's last error details. Clear them first,
so that a rejected schema does not carry the details of an earlier failure.
The test now also checks the order of the started and failed events.

**File**: `core/src/features/llm/llm_module.cpp` (modified, +27/-11)
```diff
@@ -1473,6 +1473,15 @@ void publish_generation_event(GenerationEventKind kind, const char* prompt, cons
     (void)publish_sdk_event(event);
 }
 
+// Ends a request whose structured-output schema was rejected. STARTED is
+// already out at that point, so it needs a matching FAILED event.
+void fail_rejected_schema(rac::llm::LifecycleLlmRef* ref, const std::string& prompt,
+                          const std::string& error) {
+    publish_generation_event(runanywhere::v1::GENERATION_EVENT_KIND_FAILED, prompt.c_str(), nullptr,
+                             nullptr, error.c_str(), ref->model_id, 0, 0, 0, ref->framework_name);
+    rac::llm::release_lifecycle_llm(ref);
+}
+
 // Best-effort context-length lookup for the handle-less proto path (the
 // component path reads it from config; here we query the engine ops vtable).
 int32_t lifecycle_context_length(const rac::llm::LifecycleLlmRef& ref) {
@@ -1897,7 +1906,8 @@ struct ProtoStreamContext {
 void dispatch_stream_event(ProtoStreamContext* ctx, const char* token, bool is_final,
                            TokenKind kind, const char* finish_reason, const char* error_message,
                            const LLMGenerationResult* result = nullptr,
-                           const runanywhere::v1::ToolCall* tool_call = nullptr) {
+                           const runanywhere::v1::ToolCall* tool_call = nullptr,
+                           rac_result_t error_code = RAC_SUCCESS) {
     if (!ctx || !ctx->callback) {
         return;
     }
@@ -1908,6 +1918,7 @@ void dispatch_stream_event(ProtoStreamContext* ctx, const char* token, bool is_f
     params.kind = static_cast<int>(kind);
     params.finish_reason = finish_reason;
     params.error_message = error_message;
+    params.error_code = error_code;
     params.request_id = ctx->request_id.empty() ? nullptr : ctx->request_id.c_str();
     params.conversation_id = ctx->conversation_id.empty() ? nullptr : ctx->conversation_id.c_str();
     params.completion_tokens_generated = ctx->token_count;
@@ -2079,7 +2090,7 @@ void flush_pending_stream_text(ProtoStreamContext* ctx) {
 }
 
 void dispatch_terminal_once(ProtoStreamContext* ctx, const char* finish_reason,
-                            const char* error_message) {
+                            const char* error_message, rac_result_t error_code = RAC_SUCCESS) {
     if (!ctx || ctx->terminal_sent) {
         return;
     }
@@ -2201,13 +2212,14 @@ void dispatch_terminal_once(ProtoStreamContext* ctx, const char* finish_reason,
         static_cast<runanywhere::v1::FinishReason>(rac::llm::finish_reason_from_string(
             (finish_reason != nullptr) && finish_reason[0] != '\0' ? finish_reason : "stop")));
     if ((error_message != nullptr) && error_message[0] != '\0') {
-        rac::foundation::populate_sdk_error(final_result.mutable_error(),
-                                            RAC_ERROR_GENERATION_FAILED);
+        rac::foundation::populate_sdk_error(
+            final_result.mutable_error(),
+            error_code != RAC_SUCCESS ? error_code : RAC_ERROR_GENERATION_FAILED);
         final_result.mutable_error()->set_message(error_message);
     }
 
     dispatch_stream_event(ctx, "", true, runanywhere::v1::TOKEN_KIND_ANSWER, finish_reason,
-                          error_message, &final_result);
+                          error_message, &final_result, /*tool_call=*/nullptr, error_code);
 }
 
 rac_bool_t stream_token_callback(const char* token, rac_bool_t is_final, const char* finish_reason,
@@ -2338,7 +2350,7 @@ rac_result_t rac_llm_generate_proto(const uint8_t* request_proto_bytes, size_t r
         options_from_request(request, system_prompt, stop_storage, stop_ptrs, grammar_storage,
                              history_storage, history_ptrs, &structured_error);
     if (!structured_error.empty()) {
-        rac::llm::release_lifecycle_llm(&ref);
+        fail_rejected_schema(&ref, prompt, structured_error);
         return rac_proto_buffer_set_error(out_result, RAC_ERROR_INVALID_ARGUMENT,
                                           structured_error.c_str());
     }
@@ -2556,10 +2568,6 @@ rac_result_t rac_llm_generate_stream_proto(const uint8_t* request_proto_bytes,
     rac_llm_options_t options =
         options_from_request(request, system_prompt, stop_storage, stop_ptrs, grammar_storage,
                              history_storage, history_ptrs, &structured_error);
-    if (!structured_error.empty()) {
-        rac::llm::release_lifecycle_llm(&ref);
-        return RAC_ERROR_INVALID_ARGUMENT;
-    }
     options.streaming_enabled = RAC_TRUE;
 
     ProtoStreamContext ctx;
@@ -2573,6 +2581,14 @@ rac_result_t rac_llm_generate_stream_proto(const uint8_t* request_proto_bytes,
                         request.options().reasoning().include_in_output();
     ctx.request_id = request.request_id();
     ctx.conversation_id = request.conversation_id();
+    if (!structured_error.empty()) {
+        // The terminal event copies the thread's last err
```

**File**: `core/tests/test_llm_proto_service.cpp` (modified, +86/-0)
```diff
@@ -793,6 +793,91 @@ int test_structured_stream_proto_reports_removed() {
     return 0;
 }
 
+// Collects the generation lifecycle events published while a request runs.
+struct CapturedGenerationEvents {
+    std::vector<runanywhere::v1::GenerationEventKind> kinds;
+    std::string failed_error;
+};
+
+void generation_event_callback(const uint8_t* bytes, size_t size, void* user_data) {
+    auto* capture = static_cast<CapturedGenerationEvents*>(user_data);
+    runanywhere::v1::SDKEvent event;
+    if (!event.ParseFromArray(bytes, static_cast<int>(size)) || !event.has_generation()) {
+        return;
+    }
+    capture->kinds.push_back(event.generation().kind());
+    if (event.generation().kind() == runanywhere::v1::GENERATION_EVENT_KIND_FAILED) {
+        capture->failed_error = event.generation().error();
+    }
+}
+
+int test_rejected_schema_publishes_failed(rac_model_registry_handle_t registry) {
+    const std::string schema = "{\"type\": \"object\"";
+    runanywhere::v1::LLMGenerateRequest request;
+    request.set_request_id("rejected-schema");
+    auto* message = request.add_messages();
+    message->set_role(runanywhere::v1::MESSAGE_ROLE_USER);
+    message->set_content("answer as json");
+    request.mutable_options()->mutable_structured_output()->set_schema(schema);
+    std::vector<uint8_t> bytes;
+    CHECK(serialize(request, &bytes), "rejected-schema request serializes");
+
+    const std::vector<runanywhere::v1::GenerationEventKind> started_then_failed = {
+        runanywhere::v1::GENERATION_EVENT_KIND_STARTED,
+        runanywhere::v1::GENERATION_EVENT_KIND_FAILED};
+    std::string compile_error;
+    using UnaryFn = rac_result_t (*)(const uint8_t*, size_t, rac_proto_buffer_t*);
+    const UnaryFn unary_paths[] = {rac_llm_generate_proto, rac_llm_generate_from_context_proto};
+    for (const UnaryFn generate : unary_paths) {
+        CHECK(load_mock_model(registry), "mock lifecycle LLM loads for a rejected schema");
+        CapturedGenerationEvents events;
+        const uint64_t subscription = rac_sdk_event_subscribe(generation_event_callback, &events);
+        rac_proto_buffer_t out;
+        rac_proto_buffer_init(&out);
+        const rac_result_t rc = generate(bytes.data(), bytes.size(), &out);
+        rac_sdk_event_unsubscribe(subscription);
+        CHECK(rc == RAC_ERROR_INVALID_ARGUMENT, "rejected schema returns invalid argument");
+        compile_error = out.error_message != nullptr ? out.error_message : "";
+        CHECK(!compile_error.empty(), "rejected schema returns the compile message");
+        CHECK(events.kinds == started_then_failed,
+              "rejected schema ends the started event with one failed event");
+        CHECK(events.failed_error == compile_error, "failed event carries the compile message");
+        rac_proto_buffer_free(&out);
+        cleanup_environment();
+    }
+
+    CHECK(load_mock_model(registry), "mock lifecycle LLM loads for a rejected stream schema");
+    CapturedGenerationEvents events;
+    const uint64_t subscription = rac_sdk_event_subscribe(generation_event_callback, &events);
+    CapturedStream capture;
+    rac_error_set_details("details of an earlier failure");
+    const rac_result_t rc =
+        rac_llm_generate_stream_proto(bytes.data(), bytes.size(), stream_callback, &capture);
+    rac_sdk_event_unsubscribe(subscription);
+    CHECK(rc == RAC_ERROR_INVALID_ARGUMENT, "rejected stream schema returns invalid argument");
+    CHECK(events.kinds == started_then_failed,
+          "rejected stream schema ends the started event with one failed event");
+    CHECK(events.failed_error == compile_error,
+          "failed event of the stream carries the compile message");
+    runanywhere::v1::LLMStreamEvent terminal;
+    CHECK(capture.events.size() == 1 &&
+              terminal.ParseFromArray(capture.events[0].data(),
+                                      static_cast<int>(capture.events[0].size())),
+          "rejected stream schema emits only the terminal event");
+    CHECK(terminal.event_kind() == runanywhere::v1::LLM_STREAM_EVENT_KIND_ERROR,
+          "rejected stream schema ends with an error event");
+    CHECK(terminal.error().message() == compile_error,
+          "stream error event carries the compile message");
+    CHECK(terminal.error().c_abi_code() == RAC_ERROR_INVALID_ARGUMENT,
+          "stream error event carries the returned error code");
+    CHECK(terminal.error().nested_message().empty() &&
+              terminal.result().error().nested_message().empty(),
+          "stream error event carries no details of an earlier failure");
+    CHECK(terminal.request_id() == "rejected-schema", "stream error event keeps the request id");
+    cleanup_environment();
+    return 0;
+}
+
 int test_cancel_stream(rac_model_registry_handle_t registry) {
     CHECK(load_mock_model(registry), "mock lifecycle LLM loads for cancel");
     {
@@ -867,6 +952,7 @@ int main() {
         test_hidden_thinking_counts_toward_len
```

#### Recent Merged Pull Requests:
- **PR #1749** (2026-12-29): fix(release): last fixes before 0.21.0 (@sanchitmonga22)
- **PR #1745** (closed): fix(llm): relax forced tool-choice grammar after the first call (@howe8943-afk)
- **PR #1741** (closed): fix(lifecycle): reject repeat NPU loads served by another engine (@howe8943-afk)
- **PR #1739** (closed): fix(llm): skip grammar compile in validation-only prompt prep (@howe8943-afk)
- **PR #1685** (2026-12-28): test(swift): wait for rag.search in the live RAG Solutions test (@antcybersec)
- **PR #1682** (2026-12-28): fix(web): serialize rag.* calls in ONNX backend worker (@bhushan4work)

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

## X. release): last fixes before 0.21.0

**RULE**:
When implementing operations in `.github/actions/setup-toolchain/action.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in RunanywhereAI/runanywhere-sdks. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `24152334`: release): last fixes before 0.21.0. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/actions/setup-toolchain/action.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    # Git waits forever on a clone that crawls, which has used up a job's whole
    # time limit during the CMake configure step. Below 50 kB/s for a minute git
    # now gives up, and FetchContent's own retry starts a new clone.
    - name: Give up on stalled git downloads
      shell: bash
      run: |
        set -euo pipefail
        echo "GIT_HTTP_LOW_SPEED_LIMIT=50000" >> "$GITHUB_ENV"
        echo "GIT_HTTP_LOW_SPEED_TIME=60" >> "$GITHUB_ENV"

    # The iOS CMake presets use the Ninja generator.
    - name: Install Ninja (iOS)
      if: inputs.platform == 'ios'
      shell: bash
      run: brew install ninja

```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `24152334` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
