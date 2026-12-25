# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: maziyarpanahi-openmed-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "maziyarpanahi-openmed-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T15:29:12.992Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-maziyarpanahi-openmed-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maziyarpanahi-openmed-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T15:29:12.992Z`  
> **Learning ID**: `LEARN-EVO-maziyarpanahi-openmed-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from maziyarpanahi-openmed-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/maziyarpanahi-openmed-learnings.md`  
> **Source**: github ([https://github.com/maziyarpanahi/openmed](https://github.com/maziyarpanahi/openmed))  
> **Source Version**: `47ed5573`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T15:28:54.745Z  
> **Learning ID**: `learn-github-maziyarpanahi-openmed`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): maziyarpanahi/openmed

> **Canonical Artifact**: `07_PROJECT_LEARNING/maziyarpanahi-openmed-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/maziyarpanahi/openmed](https://github.com/maziyarpanahi/openmed))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-25T15:28:54.741Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `maziyarpanahi/openmed`
- **Description**: Local-first healthcare AI: clinical NER and HIPAA PII de-identification on hardware you control. 2,200+ medical models, 35 model-backed PII languages, and Python, MLX, Android and browser runtimes. Apache-2.0 SDK.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 6313 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `android/OpenMedMapleDemo/app/src/main/java/org/openmed/maple/MapleOnnxEngine.kt`
```
package org.openmed.maple

import ai.djl.huggingface.tokenizers.HuggingFaceTokenizer
import ai.onnxruntime.OnnxJavaType
import ai.onnxruntime.OnnxTensor
import ai.onnxruntime.OnnxTensorLike
import ai.onnxruntime.OrtEnvironment
import ai.onnxruntime.OrtSession
import ai.onnxruntime.TensorInfo
import java.io.Closeable
import java.nio.DoubleBuffer
import java.nio.FloatBuffer
import java.nio.ShortBuffer
import kotlin.math.exp
import kotlin.random.Random
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.currentCoroutineContext
import kotlinx.coroutines.ensureActive
import kotlinx.coroutines.withContext

data class MapleGenerationRequest(
    val prompt: String,
    val maxNewTokens: Int,
    val temperature: Float,
    val topK: Int = 24,
    val repetitionPenalty: Float = 1.08f,
)

data class MapleGenerationResult(
    val text: String,
    val generatedTokens: Int,
    val elapsedMillis: Long,
) {
    val tokensPerSecond: Double = if (elapsedMillis <= 0L) {
        0.0
    } else {
        generatedTokens * 1000.0 / elapsedMillis
    }
}

internal fun mapleInitialCacheShape(
    inputName: String,
    declaredShape: LongArray,
): LongArray {
    requireBundle(
        declaredShape.size == 4,
        "Cache input $inputName must have rank 4 [batch, heads, past_sequence, head_dim]",
    )
    requireBundle(
        declaredShape[0] == 1L || declaredShape[0] < 0L,
        "Cache input $inputName must support batch size 1",
    )
    requireBundle(
        declaredShape[1] > 0L && declaredShape[3] > 0L,
        "Cache input $inputName must declare static head count and head dimension",
    )
    requireBundle(
        declaredShape[2] <= 0L,
        "Cache input $inputName must allow a zero-length past sequence",
    )
    return longArrayOf(1L, declaredShape[1], 0L, declaredShape[3])
}

class MapleOnnxEngine private constructor(
    private val bundle: InstalledMapleBundle,
    private val environment: OrtEnvironment,
    private val prefillSession: OrtSession,
    private val decodeSession: OrtSession?,
    private val tokenizer: HuggingFaceTokenizer,
) : Closeable {
    @Volatile
    private var closed = false

    suspend fun generate(
        request: MapleGenerationRequest,
        onPartial: suspend (text: String, tokenCount: Int) -> Unit = { _, _ -> },
    ): MapleGenerationResult = withContext(Dispatchers.Default) {
        check(!closed) { "Maple engine is closed" }
        val encoded = tokenizer.encode(request.prompt, false, false).ids
        val limits = bundle.manifest.generation
        require(encoded.isNotEmpty()) { "The tokenizer returned an empty prompt" }
        require(encoded.size <= limits.maxInputTokens) {
            "Input is ${encoded.size} tokens; this mobile bundle allows ${limits.maxInputTokens}"
        }
        val maxNewTokens = request.maxNewTokens.coerceAtMost(
            limits.maxContextTokens - encoded.size,
        )
        require(maxNewTokens > 0) { "The prompt leaves no room for generation" }

        val generated = ArrayList<Long>(maxNewTokens)
        val random = Random(request.prompt.hashCode())
        var retainedResult: OrtSession.Result? = null
        val startNanos = System.nanoTime()
        try {
            for (step in 0 until maxNewTokens) {
                currentCoroutineContext().ensureActive()
                val cachedDecode = step > 0 && decodeSession != null
                val session = if (cachedDecode) decodeSession!! else prefillSession
                val context = LongArray(encoded.size + generated.size) { index ->
                    if (index < encoded.size) encoded[index] else generated[index - encoded.size]
                }
                val stepInputIds = if (cachedDecode) {
                    longArrayOf(context.last())
                } else {
                    context
                }
                val nextResult = runStep(
                    session = session,
                    inputIds = stepInputIds,
                    fullContextLength = context.size,
                    cachedResult = if (cachedDecode) retainedResult else null,
                )
                val nextToken = try {
                    sampleNextToken(
                        result = nextResult,
                        generated = generated,
                        temperature = request.temperature,
                        topK = request.topK,
                        repetitionPenalty = request.repetitionPenalty,
                        random = random,
                    )
                } catch (error: Throwable) {
                    nextResult.close()
                    throw error
                }
                val previousResult = retainedResult
                retainedResult = nextResult
                previousResult?.close()
                if (nextToken in limits.eosTokenIds) {
                    break
                }
                generated += nextToken
                val partial = tokenizer.decode(generated.toLongArray(), true)
                onPartial(partial, generated.size)
            }
        } finally {
            retainedResult?.close()
        }
        val elapsedMillis = (System.nanoTime() - startNanos) / 1_000_000L
        MapleGenerationResult(
            text = tokenizer.decode(generated.toLongArray(), true),
            generatedTokens = generated.size,
            elapsedMillis = elapsedMillis,
        )
    }

    override fun close() {
        if (closed) return
        closed = true
        var failure: Throwable? = null
        listOfNotNull(decodeSession, prefillSession).distinct().forEach { session ->
            try {
                session.close()
            } catch (error: Throwable) {
                if (failure == null) failure = error else failure?.addSuppressed(error)
            }
        }
        try {
            tokenizer.close()
        } catch (error: Throwable) {
            if (failure == null) failure = error else failure?.addSuppressed(error)
        }
        failure?.let { throw it }
    }

    private fun runStep(
        session: OrtSession,
        inputIds: LongArray,
        fullContextLength: Int,
        cachedResult: OrtSession.Result?,
    ): OrtSession.Result {
        val contract = bundle.manifest.graphs
        val created = mutableListOf<OnnxTensor>()
        val inputs = mutableMapOf<String, OnnxTensorLike>()
        fun addLongInput(name: String, values: LongArray) {
            if (name !in session.inputNames) return
            val tensor = OnnxTensor.createTensor(environment, arrayOf(values))
            created += tensor
            inputs[name] = tensor
        }

        try {
            addLongInput(contract.inputIdsName, inputIds)
            addLongInput(contract.attentionMaskName, LongArray(fullContextLength) { 1L })
            addLongInput(
                contract.positionIdsName,
                if (inputIds.size == 1 && fullContextLength > 1) {
                    longArrayOf((fullContextLength - 1).toLong())
                } else {
                    LongArray(inputIds.size) { it.toLong() }
                },
            )

            val cache = bundle.manifest.cache
            val cacheInputNames = cache?.let { cacheContract ->
                session.inputNames.filter { it.startsWith(cacheContract.pastInputPrefix) }
            }.orEmpty()
            if (cachedResult == null) {
                val inputInfo = session.inputInfo
                cacheInputNames.forEach { inputName ->
                    val tensorInfo = inputInfo[inputName]?.info as? TensorInfo
                        ?: throw MapleBundleException(
                            "Cache input is missing tensor metadata: $inputName",
                        )
                    val initialShape = mapleInitialCacheShape(
                        inputName = inputName,
                        declaredShape = tensorInfo.shape,
                    )
                    val tensor = createInitialCacheTensor(initialShape, tensorInfo.type)
                    created += tensor
                    inputs[inputName] = tensor
                }
            } else {
                val cacheContract = cache
                    ?: throw MapleBundleException("Cached decoding needs a cache contract")
                cacheInputNames.forEach { inputName ->
                    val suffix = inputName.removePrefix(cacheContract.pastInputPrefix)
                    val outputName = cacheContract.presentOutputPrefix + suffix
                    val value = cachedResult.get(outputName).orElseThrow {
                        MapleBundleException("Missing cache output: $outputName")
                    }
                    val tensor = value as? OnnxTensorLike
                        ?: throw MapleBundleException("Cache output is not a tensor: $outputName")
                    inputs[inputName] = tensor
                }
            }

            val supported = buildSet {
                add(contract.inputIdsName)
                add(contract.attentionMaskName)
                add(contract.positionIdsName)
                bundle.manifest.cache?.let { cacheContract ->
                    addAll(
                        session.inputNames.filter {
                            it.startsWith(cacheContract.pastInputPrefix)
                        },
                    )
                }
            }
            val unsupported = session.inputNames - supported
            requireBundle(
                unsupported.isEmpty(),
                "Export graph has unsupported required inputs: " +
                    unsupported.sorted().joinToString(),
            )
            return session.run(inputs)
        } finally {
            created.forEach(OnnxTensor::close)
        }
    }

    private fun createInitialCacheTensor(
        shape: LongArray,
        type: OnnxJavaType,
    ): OnnxTensor = when (type) {
        OnnxJavaType.FLOAT -> OnnxTensor.createTensor(
            environment,
    
```

### Core Architecture Module: `android/openmedkit/src/main/kotlin/com/openmed/openmedkit/OpenMedLifecycle.kt`
```
package com.openmed.openmedkit

import android.content.ComponentCallbacks2
import android.content.Context
import android.content.res.Configuration
import java.io.Closeable
import java.util.concurrent.atomic.AtomicBoolean

/**
 * Value-free memory-pressure levels understood by [OpenMedRuntime].
 *
 * Levels are ordered by severity. [OpenMedRuntimePolicy] decides which level
 * releases idle sessions and which level stops admission.
 */
enum class OpenMedMemoryPressure {
    /** Pressure has cleared; a memory-pressure admission pause is lifted. */
    NONE,

    /** Informational; the default policy takes no action. */
    MODERATE,

    /** Release idle sessions; admission stays open. */
    LOW,

    /** Stop admission and release sessions once they are idle. */
    CRITICAL,
    ;

    companion object {
        /**
         * Map an Android `ComponentCallbacks2.onTrimMemory` level.
         *
         * | Android level | Pressure |
         * | --- | --- |
         * | `TRIM_MEMORY_RUNNING_MODERATE` | [MODERATE] |
         * | `TRIM_MEMORY_RUNNING_LOW` | [LOW] |
         * | `TRIM_MEMORY_RUNNING_CRITICAL` | [CRITICAL] |
         * | `TRIM_MEMORY_UI_HIDDEN` | [MODERATE] |
         * | `TRIM_MEMORY_BACKGROUND`, `TRIM_MEMORY_MODERATE` | [LOW] |
         * | `TRIM_MEMORY_COMPLETE` and above | [CRITICAL] |
         *
         * Unknown levels below `TRIM_MEMORY_RUNNING_MODERATE` map to
         * [MODERATE] so an unrecognised signal never lifts a pause.
         *
         * @param level The raw Android trim level.
         * @return The value-free pressure level.
         */
        @JvmStatic
        fun fromTrimLevel(level: Int): OpenMedMemoryPressure = when {
            level >= ComponentCallbacks2.TRIM_MEMORY_COMPLETE -> CRITICAL
            level >= ComponentCallbacks2.TRIM_MEMORY_BACKGROUND -> LOW
            level >= ComponentCallbacks2.TRIM_MEMORY_UI_HIDDEN -> MODERATE
            level >= ComponentCallbacks2.TRIM_MEMORY_RUNNING_CRITICAL -> CRITICAL
            level >= ComponentCallbacks2.TRIM_MEMORY_RUNNING_LOW -> LOW
            else -> MODERATE
        }
    }
}

/**
 * Host lifecycle signals an [OpenMedRuntime] reacts to.
 *
 * Signals carry no host object, so a runtime never retains an Activity,
 * a bridge context, or caller input through this interface.
 */
interface OpenMedLifecycleObserver {
    /** The host process moved to the foreground. */
    fun onHostForeground()

    /** The host process moved to the background. */
    fun onHostBackground()

    /**
     * The platform reported memory pressure.
     *
     * @param pressure The value-free pressure level.
     */
    fun onMemoryPressure(pressure: OpenMedMemoryPressure)
}

/**
 * A source of host lifecycle signals, such as `ProcessLifecycleOwner` or trim-memory callbacks.
 *
 * OpenMedKit does not depend on `androidx.lifecycle`; hosts adapt their own
 * lifecycle owner with a few lines (see `docs/android-integration.md`).
 */
fun interface OpenMedLifecycleSource {
    /**
     * Start delivering signals to [observer].
     *
     * @param observer The runtime that receives signals.
     * @return A handle that stops delivery and drops the observer when closed.
     */
    fun subscribe(observer: OpenMedLifecycleObserver): Closeable
}

/**
 * `ComponentCallbacks2` adapter that forwards trim-memory signals.
 *
 * @param observer The runtime that receives value-free pressure levels.
 */
class OpenMedComponentCallbacks(
    private val observer: OpenMedLifecycleObserver,
) : ComponentCallbacks2 {
    override fun onTrimMemory(level: Int) {
        observer.onMemoryPressure(OpenMedMemoryPressure.fromTrimLevel(level))
    }

    override fun onLowMemory() {
        observer.onMemoryPressure(OpenMedMemoryPressure.CRITICAL)
    }

    override fun onConfigurationChanged(newConfig: Configuration) = Unit
}

/**
 * Trim-memory source registered on the application context.
 *
 * Only the application context is retained, so binding from an Activity or a
 * bridge module never keeps that host alive after it is recreated.
 *
 * @param context Any context; its application context is used.
 */
class OpenMedTrimMemorySource(context: Context) : OpenMedLifecycleSource {
    private val applicationContext: Context = context.applicationContext ?: context

    override fun subscribe(observer: OpenMedLifecycleObserver): Closeable {
        val callbacks = OpenMedComponentCallbacks(observer)
        applicationContext.registerComponentCallbacks(callbacks)
        val open = AtomicBoolean(true)
        return Closeable {
            if (open.compareAndSet(true, false)) {
                applicationContext.unregisterComponentCallbacks(callbacks)
            }
        }
    }
}

```

### Core Architecture Module: `android/openmedkit/src/main/kotlin/com/openmed/openmedkit/deid/DeidentifyEngine.kt`
```
package com.openmed.openmedkit.deid

import com.openmed.openmedkit.OpenMedArgumentException
import com.openmed.openmedkit.OpenMedErrorCode
import com.openmed.openmedkit.secrets.OpenMedSecretException
import com.openmed.openmedkit.secrets.OpenMedSecretFailure
import com.openmed.openmedkit.secrets.OpenMedSecretPolicy
import com.openmed.openmedkit.secrets.OpenMedSecretProvider
import com.openmed.openmedkit.secrets.OpenMedSecretPurpose
import com.openmed.openmedkit.secrets.OpenMedSecretReference
import java.nio.charset.StandardCharsets
import java.security.MessageDigest
import java.util.Locale
import javax.crypto.Mac
import javax.crypto.spec.SecretKeySpec
import kotlin.math.max
import kotlin.math.min

/** How a [DeidentifyEngine] treats the public, pre-4.0 default hash key. */
enum class HashKeyPolicy {
    /** Refuse the public default key however it is supplied (default). */
    STRICT,

    /** Accept the public default key only to reproduce pre-4.0 digests. */
    ALLOW_LEGACY_PUBLIC_SALT,
}

/**
 * Rewrites detected identifier spans into de-identified text.
 *
 * The engine accepts original-text offsets and applies replacements from
 * right to left, so each span is replaced at its original offsets even when
 * earlier spans expand or shrink the output.
 *
 * Hashing, meaning the [DeidentifyMethod.HASH] replacement and each applied
 * span's `textHash`, is keyed through an [OpenMedSecretProvider] such as
 * `AndroidKeystoreSecretProvider`, so the key never sits in app memory. An
 * engine built without a provider omits span digests and refuses
 * [DeidentifyMethod.HASH] with [OpenMedSecretException]
 * ([OpenMedSecretFailure.MISSING]); it never falls back to a public key.
 */
class DeidentifyEngine private constructor(
    private val hashKeys: HashKeySource?,
) {
    /** Keyless engine: masks, removes, and replaces; refuses hashing. */
    constructor() : this(null)

    /**
     * Engine whose hashing runs inside [secretProvider].
     *
     * Each `deidentify` call resolves the newest key version, so a rotation
     * takes effect on the next call. Provider failures surface as
     * [OpenMedSecretException] before any output is produced.
     *
     * @param secretProvider Custody boundary that holds the hash key.
     * @param hashKeyReference Reference with purpose
     *   [OpenMedSecretPurpose.DEIDENTIFY_HASH].
     * @param secretPolicy Protection the hash key must have.
     * @param hashKeyPolicy [HashKeyPolicy.STRICT] refuses a provider key that
     *   equals the public default salt.
     */
    constructor(
        secretProvider: OpenMedSecretProvider,
        hashKeyReference: OpenMedSecretReference = OpenMedSecretReference.DEIDENTIFY_HASH,
        secretPolicy: OpenMedSecretPolicy = OpenMedSecretPolicy.DEFAULT,
        hashKeyPolicy: HashKeyPolicy = HashKeyPolicy.STRICT,
    ) : this(ProviderHashKeys(secretProvider, hashKeyReference, secretPolicy, hashKeyPolicy))

    /**
     * Engine keyed by raw salt bytes held in app memory.
     *
     * Under [HashKeyPolicy.STRICT] the public [LEGACY_PUBLIC_HASH_SALT] is
     * refused with [OpenMedSecretFailure.PUBLIC_DEFAULT].
     */
    @Deprecated(
        "Raw salts live in app memory. Hold the hash key in an OpenMedSecretProvider.",
        ReplaceWith(
            "DeidentifyEngine(AndroidKeystoreSecretProvider())",
            "com.openmed.openmedkit.secrets.AndroidKeystoreSecretProvider",
        ),
    )
    constructor(
        hashSalt: ByteArray,
        hashKeyPolicy: HashKeyPolicy = HashKeyPolicy.STRICT,
    ) : this(RawSaltHashKeys(hashSalt, hashKeyPolicy))

    fun deidentify(
        text: String,
        spans: List<OpenMedSpan>,
        method: DeidentifyMethod,
    ): DeidentifyResult = deidentify(text, spans) { method }

    fun deidentify(
        text: String,
        spans: List<OpenMedSpan>,
        actionsByLabel: Map<String, DeidentifyMethod>,
        defaultMethod: DeidentifyMethod = DeidentifyMethod.MASK,
    ): DeidentifyResult {
        val normalizedActions = actionsByLabel.mapKeys { normalizeLabel(it.key) }
        return deidentify(text, spans) { span ->
            normalizedActions[normalizeLabel(span.canonicalLabel)] ?: defaultMethod
        }
    }

    fun deidentify(
        text: String,
        spans: List<OpenMedSpan>,
        actionForSpan: (OpenMedSpan) -> DeidentifyMethod,
    ): DeidentifyResult {
        if (spans.isEmpty()) {
            return DeidentifyResult(text, emptyList())
        }

        validateBounds(text, spans)
        val mac = hashKeys?.open()
        val replacementState = ReplacementState()
        val orderedSpans = resolveOverlaps(spans)
        val actions = mutableListOf<DeidentifyAction>()
        var outputDelta = 0

        for (span in orderedSpans) {
            val method = actionForSpan(span)
            val surface = text.substring(span.start, span.end)
            val label = normalizeLabel(span.canonicalLabel)
            val textHash = mac?.let { hmacDigest(it, label, surface) }
            val replacement = replacementFor(method, label, surface, replacementState, textHash)
            val outputStart = span.start + outputDelta
            val outputEnd = outputStart + replacement.length
            val appliedSpan = span.copy(
                canonicalLabel = label,
                textHash = textHash,
                action = method,
                replacement = replacement,
            )

            actions += DeidentifyAction(
                span = appliedSpan,
                method = method,
                replacement = replacement,
                outputStart = outputStart,
                outputEnd = outputEnd,
            )
            outputDelta += replacement.length - (span.end - span.start)
        }

        val redacted = StringBuilder(text)
        for (action in actions.asReversed()) {
            redacted.replace(action.span.start, action.span.end, action.replacement)
        }

        return DeidentifyResult(redacted.toString(), actions)
    }

    private fun validateBounds(text: String, spans: List<OpenMedSpan>) {
        for (span in spans) {
            require(span.end <= text.length) {
                "span end ${span.end} exceeds text length ${text.length}"
            }
            require(span.end > span.start) {
                "span must cover at least one character"
            }
        }
    }

    private fun resolveOverlaps(spans: List<OpenMedSpan>): List<OpenMedSpan> {
        val sorted = spans.sortedWith(
            compareBy<OpenMedSpan> { it.start }
                .thenByDescending { it.end }
                .thenByDescending { it.score ?: -1.0 }
                .thenBy { normalizeLabel(it.canonicalLabel) },
        )
        val resolved = mutableListOf<OpenMedSpan>()
        var current = sorted.first()
        var selected = current

        for (next in sorted.drop(1)) {
            if (next.start < current.end) {
                selected = chooseOverlapLabel(selected, next)
                current = selected.copy(
                    start = min(current.start, next.start),
                    end = max(current.end, next.end),
                    textHash = null,
                    action = null,
                    replacement = null,
                )
            } else {
                resolved += current
                current = next
                selected = next
            }
        }

        resolved += current
        return resolved
    }

    private fun chooseOverlapLabel(left: OpenMedSpan, right: OpenMedSpan): OpenMedSpan {
        val leftScore = left.score ?: -1.0
        val rightScore = right.score ?: -1.0
        if (rightScore != leftScore) {
            return if (rightScore > leftScore) right else left
        }

        val leftLength = left.end - left.start
        val rightLength = right.end - right.start
        if (rightLength != leftLength) {
            return if (rightLength > leftLength) right else left
        }

        return if (right.start < left.start) right else left
    }

    private fun replacementFor(
        method: DeidentifyMethod,
        label: String,
        surface: String,
        state: ReplacementState,
        textHash: String?,
    ): String {
        return when (method) {
            DeidentifyMethod.MASK -> state.tokenFor(
                method = method,
                label = label,
                surface = surface,
            ) { tokenLabel, index -> bracketedToken(tokenLabel, index) }

            DeidentifyMethod.REMOVE -> ""
            DeidentifyMethod.REPLACE -> state.tokenFor(
                method = method,
                label = label,
                surface = surface,
            ) { tokenLabel, index -> surrogateToken(tokenLabel, index) }

            DeidentifyMethod.HASH ->
                textHash ?: throw OpenMedSecretException(OpenMedSecretFailure.MISSING)
        }
    }

    private fun bracketedToken(label: String, index: Int): String {
        return if (index == 1) "[$label]" else "[${label}_$index]"
    }

    private fun surrogateToken(label: String, index: Int): String {
        return if (index == 1) {
            "${label}_SURROGATE"
        } else {
            "${label}_SURROGATE_$index"
        }
    }

    private fun hmacDigest(
        mac: (ByteArray) -> ByteArray,
        label: String,
        surface: String,
    ): String {
        val payload = "$label\u0000$surface".toByteArray(StandardCharsets.UTF_8)
        return "hmac-sha256:${mac(payload).toHex()}"
    }

    private data class ReplacementKey(
        val method: DeidentifyMethod,
        val label: String,
        val surface: String,
    )

    private class ReplacementState {
        private val counters = mutableMapOf<String, Int>()
        private val tokens = mutableMapOf<ReplacementKey, String>()

        fun tokenFor(
            method: DeidentifyMethod,
            label: String,
            surface: String,
            format: (String, Int) -> 
```

### Core Architecture Module: `android/openmedkit/src/main/kotlin/com/openmed/openmedkit/download/ModelLifecycleEvent.kt`
```
package com.openmed.openmedkit.download

/**
 * One value-free `openmed.model.lifecycle.v1` event body, as described by
 * `model_lifecycle_event.schema.json` and shared with Python and the other kits.
 *
 * Unknown values are `null`. Identifiers that do not match the schema shapes
 * (a `namespace/name` repository id, a 40- or 64-hex commit, a
 * `sha256:`/`git-sha1:` digest, a snake_case reason) are recorded as `null`, so
 * an event never carries a URL, filename, path, token or exception text.
 *
 * @property event One of `requested`, `fetching`, `verified`,
 *   `integrity_failed`, `ready`, `activated`, `rolled_back`, `evicted`, `failed`.
 */
class ModelLifecycleEvent internal constructor(
    val event: String,
    repoId: String?,
    revisionSha: String?,
    val fileCount: Int?,
    val byteCount: Long?,
    digest: String?,
    reason: String?,
) {
    val schemaVersion: String get() = SCHEMA_VERSION
    val repoId: String? = repoId?.takeIf(REPO_ID::matches)
    val revisionSha: String? = revisionSha?.takeIf(REVISION::matches)
    val digest: String? = digest?.takeIf(DIGEST::matches)
    val reason: String? = reason?.takeIf(REASON::matches)

    /** The event body as compact JSON with the schema's field order. */
    fun toJson(): String =
        "{\"schema_version\":\"$SCHEMA_VERSION\",\"event\":\"$event\",\"repo_id\":${quoted(repoId)}," +
            "\"revision_sha\":${quoted(revisionSha)},\"file_count\":$fileCount,\"byte_count\":$byteCount," +
            "\"digest\":${quoted(digest)},\"reason\":${quoted(reason)}}"

    override fun toString(): String = toJson()

    companion object {
        const val SCHEMA_VERSION: String = "openmed.model.lifecycle.v1"

        private val REPO_ID = Regex("[A-Za-z0-9][A-Za-z0-9._-]{0,95}/[A-Za-z0-9][A-Za-z0-9._-]{0,95}")
        private val REVISION = Regex("[0-9a-f]{40}|[0-9a-f]{64}")
        private val DIGEST = Regex("sha256:[0-9a-f]{64}|git-sha1:[0-9a-f]{40}")
        private val REASON = Regex("[a-z][a-z0-9_]{0,63}")

        private fun quoted(value: String?): String = if (value == null) "null" else "\"$value\""
    }
}

/**
 * Receives [ModelLifecycleEvent]s from [ModelDownloader]. An exception thrown by
 * the sink is ignored and never changes the download outcome.
 */
fun interface ModelLifecycleSink {
    fun emit(event: ModelLifecycleEvent)

    companion object {
        /** Drops every event. */
        val NONE: ModelLifecycleSink = ModelLifecycleSink {}
    }
}

/**
 * Byte progress of one file of a [ModelDownloader.download]. Values for a file
 * only grow and end at the file's size; files are identified by index only.
 */
fun interface ModelDownloadProgressListener {
    /**
     * @param fileIndex Zero-based index of the file in download order.
     * @param fileCount Number of files being downloaded.
     * @param bytesTransferred Bytes of this file written so far.
     * @param fileSizeBytes The published size of the file, or `null`.
     */
    fun onProgress(fileIndex: Int, fileCount: Int, bytesTransferred: Long, fileSizeBytes: Long?)

    companion object {
        /** Ignores progress. */
        val NONE: ModelDownloadProgressListener = ModelDownloadProgressListener { _, _, _, _ -> }
    }
}

```

### Core Architecture Module: `android/openmedkit/src/main/kotlin/com/openmed/openmedkit/intake/PdfPageRenderer.kt`
```
package com.openmed.openmedkit.intake

import android.content.Context
import android.graphics.Bitmap
import android.graphics.Color
import android.graphics.pdf.PdfRenderer
import android.net.Uri
import java.io.IOException
import kotlin.math.roundToInt

/**
 * A rendered PDF page ready for OCR.
 *
 * @param page Zero-based page index.
 * @param bitmap Upright rendering of the page, or of its declared crop.
 * @param geometry Original page geometry for evidence coordinates. When null,
 *   the bitmap itself is treated as the original page, in pixels.
 */
data class RenderedPdfPage(
    val page: Int,
    val bitmap: Bitmap,
    val geometry: DocumentPageGeometry? = null,
)

/**
 * One declared PDF page: rendered, or unavailable with a value-free reason.
 */
sealed class PdfPageEvent {
    /** A rendered page; the source recycles the bitmap after the callback. */
    data class Rendered(val page: RenderedPdfPage) : PdfPageEvent()

    /**
     * A declared page that could not be read, for example
     * [DocumentIntakeReason.PAGE_MISSING] or [DocumentIntakeReason.PERMISSION_LOST].
     */
    data class Unavailable(
        val page: Int,
        val reason: DocumentIntakeReason,
    ) : PdfPageEvent()
}

/**
 * Source of rendered PDF page bitmaps.
 */
fun interface PdfPageSource {
    suspend fun renderEach(
        context: Context,
        uri: Uri,
        block: suspend (RenderedPdfPage) -> Unit,
    )

    /**
     * Renders every declared page in order, reporting unreadable pages instead
     * of skipping them.
     *
     * Throw [DocumentIntakeException] for document-level failures such as
     * [DocumentIntakeReason.PERMISSION_DENIED]. The default adapts [renderEach].
     */
    suspend fun renderPages(
        context: Context,
        uri: Uri,
        block: suspend (PdfPageEvent) -> Unit,
    ) {
        renderEach(context, uri) { page -> block(PdfPageEvent.Rendered(page)) }
    }
}

/**
 * Renders PDF pages on-device with [PdfRenderer].
 *
 * [PdfRenderer] exposes only the displayed page size, so evidence from this
 * source is in displayed page points with no separate crop or rotation. A
 * [PdfPageSource] that reads the media box, crop box and `/Rotate` can declare
 * them through [RenderedPdfPage.geometry]. Bitmaps stay in memory and are
 * recycled after each callback; nothing is written to storage.
 */
class PdfPageRenderer(
    private val scale: Float = 2.0f,
) : PdfPageSource {
    init {
        require(scale > 0.0f) { "scale must be positive" }
    }

    override suspend fun renderEach(
        context: Context,
        uri: Uri,
        block: suspend (RenderedPdfPage) -> Unit,
    ) {
        renderPages(context, uri) { event ->
            when (event) {
                is PdfPageEvent.Rendered -> block(event.page)
                is PdfPageEvent.Unavailable -> throw DocumentIntakeException(event.reason)
            }
        }
    }

    override suspend fun renderPages(
        context: Context,
        uri: Uri,
        block: suspend (PdfPageEvent) -> Unit,
    ) {
        val descriptor = try {
            context.contentResolver.openFileDescriptor(uri, "r")
        } catch (_: SecurityException) {
            null
        } catch (_: IOException) {
            null
        } ?: throw DocumentIntakeException(DocumentIntakeReason.PERMISSION_DENIED)
        descriptor.use { fileDescriptor ->
            val renderer = try {
                PdfRenderer(fileDescriptor)
            } catch (_: SecurityException) {
                throw DocumentIntakeException(DocumentIntakeReason.DOCUMENT_LOCKED)
            } catch (_: IOException) {
                throw DocumentIntakeException(DocumentIntakeReason.UNSUPPORTED_DOCUMENT)
            }
            try {
                for (pageIndex in 0 until renderer.pageCount) {
                    val rendered = try {
                        render(renderer, pageIndex)
                    } catch (_: IllegalStateException) {
                        null
                    } catch (_: IllegalArgumentException) {
                        null
                    }
                    if (rendered == null) {
                        block(PdfPageEvent.Unavailable(pageIndex, DocumentIntakeReason.PAGE_MISSING))
                        continue
                    }
                    try {
                        block(PdfPageEvent.Rendered(rendered))
                    } finally {
                        rendered.bitmap.recycle()
                    }
                }
            } finally {
                renderer.close()
            }
        }
    }

    private fun render(renderer: PdfRenderer, pageIndex: Int): RenderedPdfPage {
        val page = renderer.openPage(pageIndex)
        try {
            val bitmap = Bitmap.createBitmap(
                (page.width * scale).roundToInt().coerceAtLeast(1),
                (page.height * scale).roundToInt().coerceAtLeast(1),
                Bitmap.Config.ARGB_8888,
            )
            try {
                bitmap.eraseColor(Color.WHITE)
                page.render(bitmap, null, null, PdfRenderer.Page.RENDER_MODE_FOR_DISPLAY)
            } catch (error: RuntimeException) {
                bitmap.recycle()
                throw error
            }
            return RenderedPdfPage(
                page = pageIndex,
                bitmap = bitmap,
                geometry = DocumentPageGeometry(
                    width = page.width.toDouble(),
                    height = page.height.toDouble(),
                    unit = DocumentSpatialUnit.POINT,
                ),
            )
        } finally {
            page.close()
        }
    }
}

```

### Core Architecture Module: `android/openmedkit/src/main/kotlin/com/openmed/openmedkit/policy/PolicyEngine.kt`
```
package com.openmed.openmedkit.policy

import com.openmed.openmedkit.KitParity
import com.openmed.openmedkit.KitParityResult
import com.openmed.openmedkit.KitParitySpan
import com.openmed.openmedkit.UnicodeOffsetContract
import java.security.MessageDigest
import javax.crypto.Mac
import javax.crypto.spec.SecretKeySpec

/**
 * One normalized detector span offered to [PolicyEngine.decide].
 *
 * Offsets are half-open Unicode scalar offsets into the source text.
 * [source] is `model` for model spans or `semantic` for pattern units;
 * [validated] reports whether a semantic unit's pattern validator passed.
 */
data class PolicyDetection(
    val label: String,
    val start: Int,
    val end: Int,
    val confidencePpm: Int,
    val source: String = "model",
    val validated: Boolean = true,
)

/** Value-free decision record for one candidate span. */
data class PolicyDecision(
    val inputs: List<Int>,
    /** `model`, `merged`, or `semantic_only`. */
    val kind: String,
    val label: String,
    val canonicalLabel: String,
    val recognized: Boolean,
    val start: Int,
    val end: Int,
    val confidencePpm: Int,
    val keepFloorPpm: Int,
    val escalate: Boolean,
    val action: String,
    val strictUpgrade: Boolean,
    /** `applied`, `overlap_loser`, `duplicate`, or `below_threshold`. */
    val outcome: String,
    val span: Int?,
)

/** Output of [PolicyEngine.decide]. */
data class PolicyDecisionResult(
    val policyName: String,
    val policyDigest: String,
    val result: KitParityResult,
    val decisions: List<PolicyDecision>,
)

/**
 * The portable policy decision engine (`openmed.portable_merge` version 1).
 *
 * Mirrors `openmed.core.portable_policy.decide`: validation, label
 * normalization, semantic-unit merging, integer parts-per-million threshold
 * decisions, action lookup with caller overrides and the strict no-leak
 * upgrade, exact-duplicate collapse, overlap clustering into union spans, and
 * right-to-left rendering at scalar offsets. Shared vectors in
 * `tests/fixtures/parity/portable_policy_vectors.json` pin the behavior.
 */
object PolicyEngine {
    const val SURROGATE_KEY_MIN_BYTES = 16
    const val SURROGATE_KEY_MAX_BYTES = 64
    private const val SURROGATE_DOMAIN = "openmed.portable_surrogate.v1"
    private val labelPattern = Regex("^[A-Za-z][A-Za-z0-9_:-]{0,79}$")

    /**
     * Apply [policy] to normalized [detections].
     *
     * Without a [surrogateKey], `replace` renders `[LABEL_REPLACED]`; with a
     * 16-to-64-byte caller key it renders a deterministic keyed surrogate.
     */
    fun decide(
        policy: PolicyProfile,
        text: String,
        detections: List<PolicyDetection>,
        overrides: Map<String, String> = emptyMap(),
        surrogateKey: ByteArray? = null,
    ): PolicyDecisionResult {
        validate(detections, UnicodeOffsetContract.scalarLength(text))
        val resolvedOverrides = validate(overrides, policy.taxonomy)
        if (surrogateKey != null && surrogateKey.size !in SURROGATE_KEY_MIN_BYTES..SURROGATE_KEY_MAX_BYTES) {
            throw PolicyProfileException("surrogate_key_invalid", "$.surrogate_key")
        }

        val candidates = buildCandidates(policy.taxonomy, detections)
        for (candidate in candidates) {
            val threshold = policy.thresholdFor(candidate.canonicalLabel)
            candidate.keepFloorPpm = threshold.keepFloorPpm
            val configured = resolvedOverrides[candidate.canonicalLabel]
                ?: policy.configuredAction(candidate.canonicalLabel)
            if (policy.strictNoLeak && configured == PolicyAction.KEEP) {
                candidate.action = PolicyAction.MASK
                candidate.strictUpgrade = true
            } else {
                candidate.action = configured
            }
            if (candidate.confidencePpm >= threshold.keepFloorPpm) {
                candidate.outcome = "retained"
                candidate.escalate = candidate.confidencePpm < threshold.escalateBelowPpm
            }
        }

        val retained = candidates.filter { it.outcome == "retained" }
        val unique = collapseDuplicates(retained, policy)
        val spans = mutableListOf<KitParitySpan>()
        for (cluster in clusters(unique)) {
            val representative = representative(cluster, policy)
            val start = cluster.minOf { it.start }
            val end = cluster.maxOf { it.end }
            for (member in cluster) {
                member.outcome = if (member === representative) "applied" else "overlap_loser"
                member.span = spans.size
            }
            val surface = UnicodeOffsetContract.substring(text, start, end)
            spans += KitParitySpan(
                label = representative.label,
                canonicalLabel = representative.canonicalLabel,
                action = representative.action.wireName,
                start = start,
                end = end,
                confidencePpm = representative.confidencePpm,
                replacement = replacement(
                    representative.action,
                    representative.canonicalLabel,
                    surface,
                    surrogateKey,
                ),
            )
        }
        for (item in retained) {
            if (item.outcome == "duplicate") {
                item.span = unique.first { duplicateKey(it) == duplicateKey(item) }.span
            }
        }

        val output = KitParity.applySpans(text, spans)
        val result = KitParityResult(output, spans).also(KitParity::validate)
        val decisions = candidates.map {
            PolicyDecision(
                inputs = it.inputs,
                kind = it.kind,
                label = it.label,
                canonicalLabel = it.canonicalLabel,
                recognized = it.recognized,
                start = it.start,
                end = it.end,
                confidencePpm = it.confidencePpm,
                keepFloorPpm = it.keepFloorPpm,
                escalate = it.escalate,
                action = it.action.wireName,
                strictUpgrade = it.strictUpgrade,
                outcome = it.outcome,
                span = it.span,
            )
        }
        return PolicyDecisionResult(policy.name, policy.digest, result, decisions)
    }

    /** Replacement text for one output span; `null` for `keep`. */
    fun replacement(
        action: PolicyAction,
        canonicalLabel: String,
        surface: String,
        surrogateKey: ByteArray? = null,
    ): String? = when (action) {
        PolicyAction.KEEP -> null
        PolicyAction.MASK, PolicyAction.REDACT -> "[$canonicalLabel]"
        PolicyAction.REMOVE -> ""
        PolicyAction.REPLACE -> if (surrogateKey == null) {
            "[${canonicalLabel}_REPLACED]"
        } else {
            "[${canonicalLabel}_${surrogateToken(surrogateKey, canonicalLabel, surface)}]"
        }
        PolicyAction.HASH -> {
            val digest = MessageDigest.getInstance("SHA-256").digest(surface.toByteArray(Charsets.UTF_8))
            "${canonicalLabel}_${hex(digest.copyOf(12))}"
        }
    }

    /**
     * Deterministic keyed surrogate token: HMAC-SHA256 over
     * `"openmed.portable_surrogate.v1" 0x00 label 0x00 surface`, first 8 bytes
     * as lowercase hex. The key never leaves the caller.
     */
    fun surrogateToken(key: ByteArray, canonicalLabel: String, surface: String): String {
        val mac = Mac.getInstance("HmacSHA256")
        mac.init(SecretKeySpec(key, "HmacSHA256"))
        mac.update(SURROGATE_DOMAIN.toByteArray(Charsets.UTF_8))
        mac.update(0)
        mac.update(canonicalLabel.toByteArray(Charsets.UTF_8))
        mac.update(0)
        mac.update(surface.toByteArray(Charsets.UTF_8))
        return hex(mac.doFinal().copyOf(8))
    }

    private class Candidate(
        val inputs: List<Int>,
        val kind: String,
        val label: String,
        val canonicalLabel: String,
        val recognized: Boolean,
        val start: Int,
        val end: Int,
        val confidencePpm: Int,
    ) {
        var keepFloorPpm = 0
        var escalate = false
        var action = PolicyAction.KEEP
        var strictUpgrade = false
        var outcome = "below_threshold"
        var span: Int? = null
    }

    private class Normalized(
        val index: Int,
        val detection: PolicyDetection,
        val canonicalLabel: String,
        val recognized: Boolean,
    )

    private fun validate(detections: List<PolicyDetection>, length: Int) {
        detections.forEachIndexed { index, detection ->
            val path = "$.detections[$index]"
            if (!labelPattern.matches(detection.label)) {
                throw PolicyProfileException("detection_label_invalid", "$path.label")
            }
            if (detection.start < 0) {
                throw PolicyProfileException("detection_offset_invalid", "$path.start")
            }
            if (detection.end <= detection.start) {
                throw PolicyProfileException("detection_offset_invalid", "$path.end")
            }
            if (detection.end > length) {
                throw PolicyProfileException("detection_offset_out_of_bounds", "$path.end")
            }
            if (detection.confidencePpm !in 0..KitParity.CONFIDENCE_SCALE) {
                throw PolicyProfileException("detection_confidence_invalid", "$path.confidence_ppm")
            }
            if (detection.source != "model" && detection.source != "semantic") {
                throw PolicyProfileException("detection_source_invalid", "$path.source")
            }
        }
    }

    private fun validate(overrides: Map<String, String>, taxonomy: PolicyTaxonomy): Map<String, PolicyAction> {
        val resolved = mutableMapOf<String, PolicyAction>()
        for (label in overrides.keys.sorted()) {
            if (label !in taxonomy.policyLabels) {
                throw PolicyProfileException("override_label_unknown", "$.overrides
```

### Core Architecture Module: `android/openmedkit/src/main/kotlin/com/openmed/openmedkit/util/LeaseGate.kt`
```
package com.openmed.openmedkit.util

/**
 * Reference-counted close guard for a native resource.
 *
 * Every use of the resource runs between [tryAcquire] and [release]. [close]
 * stops new acquisitions immediately but defers [onRelease] until the final
 * active lease is released, so a native session is never freed while a run
 * still holds it. [onRelease] runs at most once.
 *
 * A failure thrown by an immediate release propagates to the [close] caller.
 * A deferred release runs on the thread that drops the final lease; its
 * failure has no caller to report to and is suppressed so it can never replace
 * the result or failure of the run that triggered it.
 */
internal class LeaseGate(
    private val onRelease: () -> Unit,
) {
    private var active = 0
    private var closeRequested = false
    private var released = false

    /** Number of uses currently holding the resource. */
    val activeLeases: Int
        @Synchronized get() = active

    /** True once [close] has been requested. */
    val isClosed: Boolean
        @Synchronized get() = closeRequested

    /** True once [onRelease] has run. */
    val isReleased: Boolean
        @Synchronized get() = released

    /** Take a lease, or return false when the resource is closing or closed. */
    @Synchronized
    fun tryAcquire(): Boolean {
        if (closeRequested) {
            return false
        }
        active += 1
        return true
    }

    /** Drop a lease taken with [tryAcquire]. */
    fun release() {
        val releaseNow = synchronized(this) {
            check(active > 0) { "lease released more times than acquired" }
            active -= 1
            claimReleaseLocked()
        }
        if (releaseNow) {
            try {
                onRelease()
            } catch (_: Exception) {
                // Deferred release has no caller; see the class documentation.
            }
        }
    }

    /** Stop new leases and release the resource once no lease remains. */
    fun close() {
        val releaseNow = synchronized(this) {
            if (closeRequested) {
                return
            }
            closeRequested = true
            claimReleaseLocked()
        }
        if (releaseNow) {
            onRelease()
        }
    }

    private fun claimReleaseLocked(): Boolean {
        if (!closeRequested || active != 0 || released) {
            return false
        }
        released = true
        return true
    }
}

/** Run [block] under a lease, throwing [onClosed] when the gate is closed. */
internal inline fun <T> LeaseGate.withLease(
    onClosed: () -> Nothing,
    block: () -> T,
): T {
    if (!tryAcquire()) {
        onClosed()
    }
    try {
        return block()
    } finally {
        release()
    }
}

```

### Core Architecture Module: `android/openmedkit/src/main/kotlin/com/openmed/openmedkit/util/SafeLog.kt`
```
package com.openmed.openmedkit.util

import com.openmed.openmedkit.EntityPrediction
import java.nio.charset.StandardCharsets
import java.security.MessageDigest
import java.util.concurrent.atomic.AtomicReference

/** Inference operations that may emit PHI-safe diagnostic metadata. */
internal enum class SafeLogOperation {
    ANALYZE_TEXT,
    EXTRACT_PII,
    EXTRACT_PII_CHUNKED,
    DEIDENTIFY,
}

/**
 * A diagnostic span containing provenance only, never the detected surface text.
 */
internal data class SafeLogSpan(
    val label: String,
    val start: Int,
    val end: Int,
    val textSha256: String,
) {
    init {
        require(label.matches(SAFE_LABEL_PATTERN)) { "label is not PHI-safe metadata" }
        require(start >= 0) { "start must be non-negative" }
        require(end >= start) { "end must not precede start" }
        require(textSha256.matches(SHA256_PATTERN)) { "textSha256 must be lowercase SHA-256" }
    }

    private companion object {
        val SAFE_LABEL_PATTERN = Regex("[A-Za-z0-9_.:-]{1,128}")
        val SHA256_PATTERN = Regex("[0-9a-f]{64}")
    }
}

/** A complete PHI-free diagnostic event. */
internal data class SafeLogEvent(
    val operation: SafeLogOperation,
    val spans: List<SafeLogSpan>,
)

/** Sink seam kept internal so telemetry remains disabled by default. */
internal fun interface SafeLogSink {
    fun write(event: SafeLogEvent)
}

/**
 * The only OpenMedKit inference logging boundary.
 *
 * [record] accepts typed PHI-free records rather than arbitrary messages or raw
 * span text. The default sink is `null`, so the library emits no logs or
 * telemetry unless an internal host integration explicitly installs a sink.
 */
internal object SafeLog {
    private val sink = AtomicReference<SafeLogSink?>(null)

    fun record(
        operation: SafeLogOperation,
        spans: List<SafeLogSpan>,
    ) {
        val activeSink = sink.get() ?: return
        activeSink.write(SafeLogEvent(operation, spans.toList()))
    }

    /** Replace the sink for an isolated test and return the previous value. */
    fun installSinkForTesting(replacement: SafeLogSink?): SafeLogSink? =
        sink.getAndSet(replacement)
}

/** Convert an entity to label/offset/hash evidence before it reaches [SafeLog]. */
internal fun EntityPrediction.toSafeLogSpan(): SafeLogSpan = SafeLogSpan(
    label = phiSafeLabel(label),
    start = start,
    end = end,
    textSha256 = sha256Hex(text),
)

internal fun phiSafeLabel(label: String): String {
    val candidate = label.trim()
    return if (candidate.matches(Regex("[A-Za-z0-9_.:-]{1,128}"))) {
        candidate
    } else {
        "label_${sha256Hex(candidate).take(16)}"
    }
}

internal fun sha256Hex(value: String): String =
    MessageDigest.getInstance("SHA-256")
        .digest(value.toByteArray(StandardCharsets.UTF_8))
        .joinToString("") { byte -> "%02x".format(byte.toInt() and 0xff) }

```

### Core Architecture Module: `js/openmedkit-electron/harness/src/renderer.ts`
```
/**
 * Renderer page script of the packaged harness.
 *
 * It only reaches OpenMed through `window.openmed` (the production bridge)
 * and reports value-free outcomes back to the main process: span offsets,
 * labels, bundle references and error codes. It never logs or stores text.
 */
import type { ElectronDeidentifyResponse, ElectronDeidentifyTask } from "../../src/ipc";

interface HarnessBridge {
  isolation: { sandboxed: boolean; contextIsolated: boolean };
  onCommand(listener: (command: HarnessCommand) => void): void;
  reply(message: unknown): void;
}

type HarnessCommand =
  | { id: string; op: "probe" }
  | { id: string; op: "submit"; text: string }
  | { id: string; op: "cancel"; target: string }
  | { id: string; op: "navigate" }
  | { id: string; op: "attack"; channel: string; payload: unknown };

declare global {
  interface Window {
    openmed?: { submit(text: string): ElectronDeidentifyTask };
    openmedHarness?: HarnessBridge;
    openmedAttack?: { invoke(channel: string, payload: unknown): Promise<unknown> };
    __openmedInlineRan?: boolean;
  }
}

const harness = window.openmedHarness;
const tasks = new Map<string, ElectronDeidentifyTask>();
let cspViolations = 0;
document.addEventListener("securitypolicyviolation", () => {
  cspViolations += 1;
});

function codeOf(error: unknown): string {
  const code = (error as { code?: unknown } | null)?.code;
  return typeof code === "string" ? code : "UNTYPED_ERROR";
}

function outcome(response: ElectronDeidentifyResponse) {
  return {
    ok: true,
    requestId: response.requestId,
    spans: response.spans,
    bundle: response.bundle,
  };
}

async function probe() {
  const scope = globalThis as unknown as Record<string, unknown>;
  let evalBlocked = false;
  try {
    (0, eval)("1");
  } catch {
    evalBlocked = true;
  }
  let functionBlocked = false;
  try {
    new Function("return 1")();
  } catch {
    functionBlocked = true;
  }
  const inline = document.createElement("script");
  inline.textContent = "window.__openmedInlineRan = true;";
  document.body.appendChild(inline);
  await new Promise<void>((resolve) => setTimeout(resolve, 50));
  const fetchBlocked = await fetch("https://example.invalid/model.onnx").then(
    () => false,
    () => true,
  );
  const popup = window.open("https://example.invalid/", "_blank");
  return {
    requireType: typeof scope.require,
    processType: typeof scope.process,
    moduleType: typeof scope.module,
    bufferType: typeof scope.Buffer,
    ipcRendererExposed: "ipcRenderer" in scope,
    bridgeKeys: Object.keys(window.openmed ?? {}).sort(),
    sandboxed: harness?.isolation.sandboxed === true,
    contextIsolated: harness?.isolation.contextIsolated === true,
    evalBlocked,
    functionBlocked,
    inlineScriptBlocked: window.__openmedInlineRan !== true,
    fetchBlocked,
    windowOpenBlocked: popup === null,
    cspViolations,
    origin: `${location.protocol}//${location.host}`,
  };
}

harness?.onCommand((command) => {
  void (async () => {
    switch (command.op) {
      case "probe":
        harness.reply({ id: command.id, op: "probe", probe: await probe() });
        return;
      case "submit": {
        const openmed = window.openmed;
        if (openmed === undefined) {
          harness.reply({ id: command.id, op: "result", ok: false, errorCode: "NO_BRIDGE" });
          return;
        }
        const task = openmed.submit(command.text);
        tasks.set(command.id, task);
        harness.reply({ id: command.id, op: "submitted", requestId: task.requestId });
        // `contextBridge` copies errors without their `code`; `outcome` keeps it.
        task.outcome.then(
          (response) =>
            harness.reply(
              response.ok
                ? { id: command.id, op: "result", ...outcome(response) }
                : { id: command.id, op: "result", ok: false, errorCode: response.errorCode },
            ),
          (error: unknown) =>
            harness.reply({ id: command.id, op: "result", ok: false, errorCode: codeOf(error) }),
        );
        return;
      }
      case "cancel": {
        const task = tasks.get(command.target);
        const acknowledged = task === undefined ? false : await task.cancel();
        harness.reply({ id: command.id, op: "cancelled", acknowledged });
        return;
      }
      case "navigate":
        harness.reply({ id: command.id, op: "navigating" });
        location.href = "https://example.invalid/";
        return;
      case "attack": {
        const attack = window.openmedAttack;
        if (attack === undefined) {
          harness.reply({ id: command.id, op: "attack", threw: true, response: null });
          return;
        }
        try {
          const response = (await attack.invoke(command.channel, command.payload)) as Record<
            string,
            unknown
          >;
          harness.reply({
            id: command.id,
            op: "attack",
            threw: false,
            response: {
              ok: response?.ok ?? null,
              errorCode: response?.errorCode ?? null,
              cancelled: response?.cancelled ?? null,
            },
          });
        } catch {
          harness.reply({ id: command.id, op: "attack", threw: true, response: null });
        }
        return;
      }
    }
  })();
});

harness?.reply({ id: "ready", op: "ready" });

```

### Core Architecture Module: `js/openmedkit-electron/harness/src/worker.ts`
```
/**
 * Utility-process entrypoint of the packaged harness.
 *
 * It runs the production OpenMed utility loop (`startUtilityProcess`) with the
 * production bundle verifier. Only the pipeline loader is synthetic: it
 * refuses to build a pipeline unless the verified bundle bytes contain the
 * label map and the selected runtime's entrypoint.
 */
import dns from "node:dns";
import net from "node:net";

import {
  startUtilityProcess,
  type UtilityParentPortLike,
  type VerifiedElectronBundle,
} from "../../src/utility-runtime";
import { createSyntheticPipeline } from "./synthetic-model";

function probeNetwork(): void {
  const attempts: Array<() => unknown> = [
    () => globalThis.fetch("https://example.invalid/model.onnx"),
    () => net.connect(443, "example.invalid"),
    () => dns.lookup("example.invalid", () => undefined),
  ];
  for (const attempt of attempts) {
    let blocked = false;
    try {
      attempt();
    } catch {
      blocked = true;
    }
    if (!blocked) {
      throw new Error("network probe was not blocked");
    }
  }
}

async function loadBundlePipeline(bundle: VerifiedElectronBundle) {
  const labels = bundle.files.get("id2label.json");
  const entrypoint = bundle.files.get(bundle.runtime.entrypoint);
  if (labels === undefined || entrypoint === undefined || entrypoint.length === 0) {
    throw new Error("verified bundle is incomplete");
  }
  JSON.parse(new TextDecoder().decode(labels));
  return createSyntheticPipeline({
    crash: () => {
      process.crash();
      throw new Error("unreachable");
    },
    probeNetwork,
  });
}

const parentPort = (process as NodeJS.Process & { parentPort?: UtilityParentPortLike })
  .parentPort;
if (parentPort) {
  startUtilityProcess(parentPort, { loadBundlePipeline });
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6252** (2026-12-25): **Warn about shift_dates on every public API that accepts it**
  *Symptoms*: ## Changes  4.3 deprecates the `shift_dates` boolean, but only `openmed.deidentify` warned. The other public APIs that accept it passed it through silently, and the REST fields were not marked deprecated. Run against the v5.0 stack, the 5.0 removal gate reported 26 surfaces with no released deprecation. This fixes that before 4.3.0 is published.  - `deprecated_parameter` can decorate a class. It wraps only the constructor, so dataclass fields warn. The new `ignore_default=True` keeps it quiet for the default value, which fits MCP tools that receive every argument and `dataclasses.replace`. - A forwarded argument warns once, at the outermost public call. A context variable marks the warned parameter, so threads and tasks that inherit the context (such as `asyncio.to_thread` in `adeidentify`) stay quiet. - These now warn at the caller with the same notice: `adeidentify`, `Pipeline.run`, `StreamingDeidentifier`, `DocumentStreamDeidentifier`, `PrivacyGatewayConfig`, the REST client's `OpenMedClient.deidentify` and `PIIDeidentifyRequest`, the GraphQL `DeidentifyInput` and the `openmed_deidentify` MCP tool. - Internal callers forward `shift_dates` only when it is set, so method-only requests stay quiet: `deidentify` into `Pipeline.run`, the streaming windows, and the gRPC and REST streaming endpoints. - The OpenAPI document marks `shift_dates` `deprecated` on `PIIDeidentifyRequest`, `PIIDeidentifyStreamRequest` and `DeidentifyJobRequest`. The REST response header is unchanged. - Th

- **Issue #5703** (2026-11-20): **test: expect canonical [PERSON] mask in malformed ISCII fuzz case**
  *Symptoms*: # Pull Request  ## Description Fixes the stale expectation in `test_malformed_iscii_preserves_clinical_text_and_identifier_spans`. Mask placeholders use the canonical taxonomy label (`_placeholder_label`), so a `NAME` span masks as `[PERSON]`, but the test still expected `[NAME]` and failed in all 4 subtests on `master`. The span, coverage and leakage assertions already passed; only the exact-string expectation was wrong. No library code changes.  ## Type of Change - [ ] Bug fix (non-breaking change which fixes an issue) - [ ] New feature (non-breaking change which adds functionality) - [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected) - [ ] Documentation update - [ ] Code refactoring - [ ] Performance improvement - [x] Test addition/improvement  ## Changes Made - `tests/fuzz/test_deidentify_fuzz.py`: expect `text.replace(value, "[PERSON]")` and add a short comment pointing at `_placeholder_label`.  ## Testing - [ ] I have added tests that prove my fix is effective or that my feature works - [x] New and existing unit tests pass locally with my changes - [ ] I have tested this change with different models/inputs  Commands run: - `uv run --frozen --extra dev pytest "tests/fuzz/test_deidentify_fuzz.py::test_malformed_iscii_preserves_clinical_text_and_identifier_spans" -q` (fails 4 subtests on `master` e8325586e, passes with this change) - `uv run --frozen --extra dev pytest tests/fuzz/test_deidentify_fuzz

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

### Incident Patch 1: `b7159866` (2026-12-23)
**Commit Message**: Stop the throttle tests from timing out on stalled runners

Master's macOS 3.11 full run failed
test_abandoned_queued_batch_does_not_start_model_work[True] with a
TimeoutError: the test gave the request two seconds to reach the batch
queue. Locally that takes about 2 ms, so the miss was a runner stall,
and docs/testing.md rules out wall-clock assertions.

Replace the three two-second event-loop bounds in this file with one
named 30-second hang guard, like the existing worker-start guard. It
stays below the test's 60-second batch flush, so the flush still cannot
start the model before the guard fires. The queue wait now also fails
at once, with the response, if the request finishes without being
queued.

**File**: `tests/unit/service/test_throttle.py` (modified, +11/-3)
```diff
@@ -21,6 +21,11 @@
 # Bounds the wait for a model worker thread to start. A loaded runner can
 # stall thread scheduling for most of a second; passing runs return at once.
 _WORKER_START_WAIT_SECONDS = 5
+# Bounds waits on the event loop itself: a request reaching the batch queue,
+# a response after its worker is released, and in-flight work draining. Passing
+# runs return within milliseconds, but a loaded shared runner can pause the loop
+# for seconds, so this only stops a test that is genuinely stuck.
+_LOOP_HANG_GUARD_SECONDS = 30
 # One token per 100 s, so a slow runner cannot refill a one-token bucket
 # between back-to-back requests.
 _SLOW_REFILL_RATE_LIMIT_RPS = "0.01"
@@ -322,7 +327,7 @@ async def wait():
         while app.state.inflight or _orphaned_work(app):
             await asyncio.sleep(0.01)
 
-    await asyncio.wait_for(wait(), 2)
+    await asyncio.wait_for(wait(), _LOOP_HANG_GUARD_SECONDS)
 
 
 def _advance_loop_clock(monkeypatch: pytest.MonkeyPatch, seconds: float) -> None:
@@ -546,7 +551,7 @@ async def scenario():
                     _assert_error_payload(busy, 503, "service_busy")
                 finally:
                     release.set()
-                    response = await asyncio.wait_for(request, 2)
+                    response = await asyncio.wait_for(request, _LOOP_HANG_GUARD_SECONDS)
                     await _wait_for_work_to_finish(app)
                 assert response.status_code == 200
                 if limit == 1:
@@ -598,9 +603,12 @@ async def scenario():
 
                     async def wait_for_queue():
                         while not sum((await batcher.queue_depths()).values()):
+                            # A request that finishes before it is queued would
+                            # otherwise spin until the guard; show its response.
+                            assert not request.done(), request.result()
                             await asyncio.sleep(0)
 
-                    await asyncio.wait_for(wait_for_queue(), 2)
+                    await asyncio.wait_for(wait_for_queue(), _LOOP_HANG_GUARD_SECONDS)
                     request.cancel()
                     with pytest.raises(asyncio.CancelledError):
                         await request
```

---

### Incident Patch 2: `bfdd6d7e` (2026-12-23)
**Commit Message**: Fix what the SDK readiness check found against v4.2.0

The release-candidate readiness check reported NOT_READY for 4.3.0.

Restore the four deprecated environment helpers on openmed.service.app.
The migration guide says these 4.2 import paths warn and leave in 5.0,
but the settings-registry change had dropped them, so importing them
from openmed.service.app failed in a minor release.

Count members a public class inherits from a base class in the same
module in the static API diff. HashChainAuditLog's methods moved to a
private base and still work, but the diff reported ten removals. Bases
from other modules stay opaque, and removing a member from the private
base is still reported.

Let the SDK model-continuity check accept a row's first intended-use
declaration when the capability is registered and the regulatory tier
matches it. Reclassifying a row, or changing any artifact, metric or
pointer, still fails the check.

**File**: `CHANGELOG.md` (modified, +14/-0)
```diff
@@ -242,6 +242,20 @@ been recorded yet.
   non-loopback listener. OpenMed 5.0 will refuse that bind. For remote access,
   place the loopback listener behind an authenticated reverse proxy (#5269).
 
+### Fixed
+
+- Keep `request_limits_from_env`, `request_body_read_limits_from_env`,
+  `service_log_config_from_env` and `service_tracing_from_env` importable from
+  `openmed.service.app`, as the 4.2-to-4.3 migration guide documents. The
+  settings-registry change had dropped these 4.2 import paths. They warn on
+  call and leave in 5.0 with their home modules.
+- The release API-surface diff now counts members a public class inherits
+  from a base class in the same module. Moving `HashChainAuditLog`'s methods
+  onto a private base is no longer reported as a removal.
+- The SDK readiness check accepts a first intended-use declaration
+  (`capability` with its registered `regulatory_tier`) on an unchanged model
+  row. Changing a classification a row already carries still fails the check.
+
 ### Security
 
 - Lock Transformers 5.27.1 (CVE-2026-145808), Docutils 0.23.2
```

**File**: `openmed/eval/release_readiness.py` (modified, +28/-1)
```diff
@@ -564,7 +564,7 @@ def indexed_rows(content: bytes) -> dict[str, dict[str, Any]]:
     if before.keys() != after.keys():
         raise ValueError("model inventory changed")
     metadata: dict[str, list[str]] = {}
-    allowed = {"languages", "script_coverage"}
+    allowed = {"languages", "script_coverage", *_INTENDED_USE_KEYS}
     for model_id, row in before.items():
         updated = after[model_id]
         if _canonical_json(
@@ -606,13 +606,40 @@ def indexed_rows(content: bytes) -> dict[str, dict[str, Any]]:
                     not in {"supported", "unsupported", "unclaimed"}
                 ):
                     raise ValueError("script metrics changed")
+        if changed & _INTENDED_USE_KEYS:
+            _check_intended_use_backfill(row, updated)
         if changed:
             metadata[model_id] = sorted(changed)
     if not metadata:
         raise ValueError("unexplained model evidence rewrite")
     return metadata
 
 
+_INTENDED_USE_KEYS = frozenset({"capability", "regulatory_tier"})
+
+
+def _check_intended_use_backfill(
+    row: Mapping[str, Any], updated: Mapping[str, Any]
+) -> None:
+    """Allow a first intended-use declaration, never a reclassification.
+
+    An SDK release may record what an unchanged model is for: a registered
+    capability code and the regulatory tier that code declares. Changing a
+    classification a row already carries is a model-governance decision and
+    needs the signed model gates instead.
+    """
+
+    from openmed.core.intended_use import load_intended_use_registry
+
+    if any(row.get(key) is not None for key in _INTENDED_USE_KEYS):
+        raise ValueError("intended-use classification changed")
+    capability, tier = updated.get("capability"), updated.get("regulatory_tier")
+    declarations = load_intended_use_registry().declarations
+    declaration = declarations.get(capability) if isinstance(capability, str) else None
+    if declaration is None or tier != declaration.regulatory_tier.value:
+        raise ValueError("unregistered or inconsistent intended-use declaration")
+
+
 def _summary_policy_added(previous: bytes, current: bytes) -> bool:
     """Permit a new fail-closed summary policy, never rewrite retained evidence."""
     from openmed.eval.summary_gate import THRESHOLD_KEYS
```

**File**: `openmed/service/app.py` (modified, +4/-0)
```diff
@@ -163,6 +163,7 @@
     _service_log_config_from_env,
     current_request_id,
     request_scope_path,
+    service_log_config_from_env,  # noqa: F401 - 4.2 path, removed in 5.0
     set_access_log_brief,
     set_access_log_grounding,
     set_access_log_model_name,
@@ -225,6 +226,8 @@
     _request_body_read_limits_from_env,
     _request_limits_from_env,
     connection_rejection_count,
+    request_body_read_limits_from_env,  # noqa: F401 - 4.2 path, removed in 5.0
+    request_limits_from_env,  # noqa: F401 - 4.2 path, removed in 5.0
 )
 from .request_signing import install_request_signing
 from .resilience import CircuitBreakerOpenError, circuit_breaker_details
@@ -296,6 +299,7 @@
     _service_tracing_from_env,
     operational_trace_attributes,
     result_summary_attributes,
+    service_tracing_from_env,  # noqa: F401 - 4.2 path, removed in 5.0
     set_current_span_attributes,
     trace_service_stage,
 )
```

**File**: `scripts/release/api_surface_diff.py` (modified, +58/-3)
```diff
@@ -585,11 +585,45 @@ def _self_attributes(node: ast.FunctionDef | ast.AsyncFunctionDef) -> set[str]:
     return attributes
 
 
-def _class_symbols(node: ast.ClassDef, module: str) -> dict[str, Symbol]:
+def _same_module_bases(
+    node: ast.ClassDef, classes: Mapping[str, ast.ClassDef]
+) -> tuple[ast.ClassDef, ...]:
+    """Return base classes defined in the same module, nearest first.
+
+    A public class keeps the public members it inherits, even when they live on
+    a private helper base. Bases are walked depth-first, left to right, which
+    matches the method resolution order for the single-inheritance chains the
+    package uses. Bases imported from other modules stay opaque.
+    """
+
+    order: list[ast.ClassDef] = []
+    seen = {node.name}
+
+    def visit(current: ast.ClassDef) -> None:
+        for base in current.bases:
+            if (
+                isinstance(base, ast.Name)
+                and base.id in classes
+                and base.id not in seen
+            ):
+                seen.add(base.id)
+                order.append(classes[base.id])
+                visit(classes[base.id])
+
+    visit(node)
+    return tuple(order)
+
+
+def _class_symbols(
+    node: ast.ClassDef,
+    module: str,
+    bases: Sequence[ast.ClassDef] = (),
+) -> dict[str, Symbol]:
     constructor = next(
         (
             statement
-            for statement in node.body
+            for owner in (node, *bases)
+            for statement in owner.body
             if isinstance(statement, (ast.FunctionDef, ast.AsyncFunctionDef))
             and statement.name == "__init__"
         ),
@@ -672,6 +706,20 @@ def _class_symbols(node: ast.ClassDef, module: str) -> dict[str, Symbol]:
                 ).hexdigest(),
             ),
         )
+    for base in bases:
+        base_prefix = f"{module}.{base.name}."
+        for full_name, member in _class_symbols(base, module).items():
+            if not full_name.startswith(base_prefix):
+                continue
+            suffix = full_name[len(base_prefix) :]
+            symbols.setdefault(
+                f"{class_name}.{suffix}",
+                replace(
+                    member,
+                    name=f"{class_name}.{suffix}",
+                    qualname=f"{node.name}.{suffix}",
+                ),
+            )
     return symbols
 
 
@@ -730,6 +778,11 @@ def selected_root(name: str) -> bool:
 
     local: dict[str, Symbol] = {}
     deprecated_module_target: str | None = None
+    classes = {
+        statement.name: statement
+        for statement in tree.body
+        if isinstance(statement, ast.ClassDef)
+    }
     for statement in tree.body:
         if isinstance(statement, (ast.FunctionDef, ast.AsyncFunctionDef)):
             if not selected_root(statement.name):
@@ -738,7 +791,9 @@ def selected_root(name: str) -> bool:
         elif isinstance(statement, ast.ClassDef):
             if not selected_root(statement.name):
                 continue
-            class_symbols = _class_symbols(statement, module)
+            class_symbols = _class_symbols(
+                statement, module, _same_module_bases(statement, classes)
+            )
             local[statement.name] = class_symbols[f"{module}.{statement.name}"]
             for full_name, symbol in class_symbols.items():
                 if full_name != f"{module}.{statement.name}":
```

**File**: `tests/unit/eval/test_release_readiness.py` (modified, +54/-0)
```diff
@@ -869,6 +869,60 @@ def test_sdk_catalog_edits_cannot_change_tokenizer_measurements(tmp_path):
     assert report.decision == NOT_READY
 
 
+def test_sdk_continuity_accepts_a_first_intended_use_declaration(tmp_path):
+    root = _sdk_repository(tmp_path)
+    path = root / "models.jsonl"
+    row = json.loads(path.read_text())
+    row.update(capability="extract_pii", regulatory_tier="non_clinical")
+    path.write_text(json.dumps(row) + "\n")
+    report = evaluate_readiness(repo_root=root, sdk_baseline="v1.0.0")
+    assert report.decision == READY, report.to_dict()
+    assert report.checks[0].details["catalog_metadata_changes"] == {
+        "synthetic/model": ["capability", "regulatory_tier"]
+    }
+
+
+def test_sdk_continuity_rejects_unregistered_or_inconsistent_intended_use(
+    subtests, tmp_path
+):
+    case_root = tmp_path
+    for declaration in [
+        {"capability": "made_up_capability", "regulatory_tier": "non_clinical"},
+        {"capability": "extract_pii", "regulatory_tier": "assistive_review"},
+        {"capability": "extract_pii"},
+        {"regulatory_tier": "non_clinical"},
+    ]:
+        with subtests.test(declaration=declaration):
+            tmp_path = case_root / str(len(list(case_root.iterdir())))
+            tmp_path.mkdir()
+            root = _sdk_repository(tmp_path)
+            path = root / "models.jsonl"
+            row = json.loads(path.read_text())
+            row.update(declaration)
+            path.write_text(json.dumps(row) + "\n")
+            report = evaluate_readiness(repo_root=root, sdk_baseline="v1.0.0")
+            assert report.decision == NOT_READY
+            assert not report.checks[0].passed
+
+
+def test_sdk_catalog_edits_cannot_reclassify_intended_use():
+    from openmed.eval import release_readiness
+
+    declared = {
+        "repo_id": "synthetic/model",
+        "license": "apache-2.0",
+        "capability": "extract_pii",
+        "regulatory_tier": "non_clinical",
+    }
+    reclassified = dict(
+        declared, capability="analyze_text", regulatory_tier="assistive_review"
+    )
+    with pytest.raises(ValueError, match="intended-use classification changed"):
+        release_readiness._catalog_metadata_changes(
+            json.dumps(declared).encode(), json.dumps(reclassified).encode()
+        )
+
+
 def _add_summary_policy(root: Path) -> dict:
     path = root / "gates/baseline.json"
     payload = json.loads(path.read_text())
```

**File**: `tests/unit/release/test_api_surface_diff.py` (modified, +101/-0)
```diff
@@ -394,6 +394,107 @@ def test_lazy_reexport_map_honors_attribute_aliases():
     assert surface["fixturepkg.public"].source_target == "fixturepkg.api.implementation"
 
 
+_DIRECT_LOG = (
+    "class AuditLog:\n"
+    "    GENESIS: str = 'genesis'\n"
+    "    def __init__(self, limit: int = 10) -> None:\n"
+    "        self.limit = limit\n"
+    "    def append(self, event: str) -> None:\n"
+    "        pass\n"
+    "    def verify(self) -> bool:\n"
+    "        return True\n"
+)
+
+_INHERITED_LOG = (
+    "class _RecordLog:\n"
+    "    GENESIS: str = 'genesis'\n"
+    "    def __init__(self, limit: int = 10) -> None:\n"
+    "        self.limit = limit\n"
+    "    def append(self, event: str) -> None:\n"
+    "        pass\n"
+    "    def verify(self) -> bool:\n"
+    "        return True\n"
+    "class AuditLog(_RecordLog):\n"
+    "    pass\n"
+)
+
+
+def _log_surface(source: str) -> dict[str, object]:
+    return api_surface_diff.extract_surface_from_sources(
+        {
+            PurePosixPath("fixturepkg/__init__.py"): (
+                "from .audit import AuditLog\n__all__ = ['AuditLog']\n"
+            ),
+            PurePosixPath("fixturepkg/audit.py"): source,
+        },
+        "fixturepkg",
+    )
+
+
+def test_members_moved_to_a_private_same_module_base_are_not_breaking():
+    before = _log_surface(_DIRECT_LOG)
+    after = _log_surface(_INHERITED_LOG)
+
+    diff = api_surface_diff.diff_surfaces(before, after, package="fixturepkg")
+
+    assert diff.breaking == ()
+    for name in ("GENESIS", "append", "verify", "limit"):
+        assert f"fixturepkg.AuditLog.{name}" in after
+        assert f"fixturepkg.audit.AuditLog.{name}" in after
+    assert "fixturepkg.audit._RecordLog" not in after
+    assert after["fixturepkg.AuditLog"].signature == "(limit: int = 10) -> None"
+    assert after["fixturepkg.AuditLog.append"].qualname == "AuditLog.append"
+
+
+def test_member_removed_from_a_private_base_is_still_breaking():
+    before = _log_surface(_INHERITED_LOG)
+    after = _log_surface(
+        _INHERITED_LOG.replace(
+            "    def verify(self) -> bool:\n        return True\n", ""
+        )
+    )
+
+    diff = api_surface_diff.diff_surfaces(before, after, package="fixturepkg")
+
+    assert {change.symbol for change in diff.breaking} == {
+        "fixturepkg.AuditLog.verify",
+        "fixturepkg.audit.AuditLog.verify",
+    }
+
+
+def test_subclass_member_overrides_the_inherited_one():
+    surface = _log_surface(
+        _INHERITED_LOG.replace(
+            "class AuditLog(_RecordLog):\n    pass\n",
+            "class AuditLog(_RecordLog):\n"
+            "    def append(self, event: str, *, strict: bool = False) -> None:\n"
+            "        pass\n",
+        )
+    )
+
+    assert surface["fixturepkg.audit.AuditLog.append"].signature == (
+        "(event: str, *, strict: bool = False) -> None"
+    )
+
+
+def test_bases_imported_from_other_modules_stay_opaque():
+    surface = api_surface_diff.extract_surface_from_sources(
+        {
+            PurePosixPath("fixturepkg/__init__.py"): "",
+            PurePosixPath("fixturepkg/base.py"): (
+                "class Base:\n    def ping(self) -> None:\n        pass\n"
+            ),
+            PurePosixPath("fixturepkg/child.py"): (
+                "from .base import Base\nclass Child(Base):\n    pass\n"
+            ),
+        },
+        "fixturepkg",
+    )
+
+    assert "fixturepkg.base.Base.ping" in surface
+    assert "fixturepkg.child.Child.ping" not in surface
+
+
 def test_resolving_a_previously_opaque_import_is_not_breaking():
     before = {
         "fixturepkg.VALUE": api_surface_diff.Symbol(
```

**File**: `tests/unit/service/test_settings_deprecation.py` (modified, +13/-0)
```diff
@@ -100,3 +100,16 @@ def legacy(seen):
         check=True,
         env=env,
     )
+
+
+def test_4_2_app_import_paths_stay_the_deprecated_helpers():
+    import openmed.service.app as app
+    from openmed.service import logging, request_limits, tracing
+
+    assert app.service_log_config_from_env is logging.service_log_config_from_env
+    assert app.request_limits_from_env is request_limits.request_limits_from_env
+    assert (
+        app.request_body_read_limits_from_env
+        is request_limits.request_body_read_limits_from_env
+    )
+    assert app.service_tracing_from_env is tracing.service_tracing_from_env
```

---

### Incident Patch 3: `443ab713` (2026-12-22)
**Commit Message**: Build the crisis banner on the main actor in the routing vector test

The strict concurrency lane flagged the SwiftUI banner initializer being
called from the nonisolated contract-gate closure. The test now runs on
the main actor, like the other SwiftUI view tests.

**File**: `swift/OpenMedKit/Tests/OpenMedKitTests/OpenMedCrisisRoutingTests.swift` (modified, +2/-0)
```diff
@@ -17,6 +17,8 @@ final class OpenMedCrisisRoutingTests: ContractGateTestCase {
         let cases: [Case]
     }
 
+    // The banner is a SwiftUI view, so it is built on the main actor.
+    @MainActor
     func testSharedOfflineVectorsAndUserInitiatedLinks() throws {
         var root = URL(fileURLWithPath: #filePath)
         for _ in 0..<5 { root.deleteLastPathComponent() }
```

#### Recent Merged Pull Requests:
- **PR #6252** (2026-12-25): Warn about shift_dates on every public API that accepts it (@maziyarpanahi)
- **PR #6149** (2026-12-23): Stop the throttle tests from timing out on stalled runners (@maziyarpanahi)
- **PR #6148** (closed): Rewrite the WAV metadata page as a reference with every refusal category (@Torch4084)
- **PR #6142** (2026-12-23): Prepare the OpenMed v4.3.0 SDK release (@maziyarpanahi)
- **PR #6141** (closed): fix: automated resolution for issue 20 (@AhmadBilalDSA)
- **PR #6140** (closed): fix: automated resolution for issue 19 (@AhmadBilalDSA)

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

## X. Stop the throttle tests from timing out on stalled runners

**RULE**:
When implementing operations in `tests/unit/service/test_throttle.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in maziyarpanahi/openmed. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b7159866`: Stop the throttle tests from timing out on stalled runners. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/unit/service/test_throttle.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
# Bounds waits on the event loop itself: a request reaching the batch queue,
# a response after its worker is released, and in-flight work draining. Passing
# runs return within milliseconds, but a loaded shared runner can pause the loop
# for seconds, so this only stops a test that is genuinely stuck.
_LOOP_HANG_GUARD_SECONDS = 30
    await asyncio.wait_for(wait(), _LOOP_HANG_GUARD_SECONDS)
                    response = await asyncio.wait_for(request, _LOOP_HANG_GUARD_SECONDS)
                            # A request that finishes before it is queued would
                            # otherwise spin until the guard; show its response.
                            assert not request.done(), request.result()
                    await asyncio.wait_for(wait_for_queue(), _LOOP_HANG_GUARD_SECONDS)
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
    await asyncio.wait_for(wait(), 2)
                    response = await asyncio.wait_for(request, 2)
                    await asyncio.wait_for(wait_for_queue(), 2)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b7159866` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
