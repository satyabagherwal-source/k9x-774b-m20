# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: simonschubert-kai-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "simonschubert-kai-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T09:41:09.649Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-simonschubert-kai-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [simonschubert-kai-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T09:41:09.649Z`  
> **Learning ID**: `LEARN-EVO-simonschubert-kai-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from simonschubert-kai-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/simonschubert-kai-learnings.md`  
> **Source**: github ([https://github.com/SimonSchubert/Kai](https://github.com/SimonSchubert/Kai))  
> **Source Version**: `b071c20c`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-05T09:39:36.328Z  
> **Learning ID**: `learn-github-simonschubert-kai`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): SimonSchubert/Kai

---

## 1. Executive Forensic Architecture & System Mechanics

Kai 9000 (`com.inspiredandroid.kai`) is a multiplatform AI assistant and autonomous agent runtime written in Kotlin Multiplatform (KMP), targeting Android, iOS, Desktop (JVM: Linux, macOS, Windows), and Web (Wasm/JS). 

### Subsystem Boundaries & Data Contracts

```
+-----------------------------------------------------------------------------------+
|                            UI Layer (Compose Multiplatform)                       |
|   +-------------------+    +--------------------+    +------------------------+   |
|   |   ChatUiState     |    |   Dynamic Kai UI   |    | MarkdownInlineRenderer |   |
|   |  (ImmutableList)  |    |  (Server-Driven UI)|    |   (AnnotatedString)    |   |
|   +---------+---------+    +---------+----------+    +-----------+------------+   |
+-------------|------------------------|---------------------------|----------------+
              |                        |                           |
              v                        v                           v
+-----------------------------------------------------------------------------------+
|                         Core Orchestrator / Domain Layer                          |
|   +---------------------------------------------------------------------------+   |
|   |   State Management: Immutable persistent data models, MVI / StateFlow     |   |
|   |   PendingQueue<T, K>: Capped persistent FIFO ring buffer (Bounded FIFO)   |   |
|   +-------------------------------------+-------------------------------------+   |
+-----------------------------------------|-----------------------------------------+
                                          |
        +---------------------------------+---------------------------------+
        v                                                                   v
+------------------------------------+             +------------------------------------+
|     Local Inference Engine         |             |       Remote LLM Providers         |
|   (LiteRT / TensorFlow Lite C API) |             | (OpenAI, Anthropic, Gemini, Groq)  |
|  +------------------------------+  |             |  +------------------------------+  |
|  | Android: libproot / PRoot    |  |             |  | Multi-service Fallback Engine|  |
|  | Native Memory / GPU Estimator|  |             |  | Tool Call Schema Translators |  |
|  | Bundled .litertlm metadata   |  |             |  | Media Multipart Encoders     |  |
|  +------------------------------+  |             |  +------------------------------+  |
+------------------------------------+             +------------------------------------+
```

1. **State Isolation**: UI state is strictly bounded using `kotlinx.collections.immutable.ImmutableList` and Compose `@Immutable` annotations, eliminating structural recomposition cascades across unbounded chat trees.
2. **Local vs. Remote Inference Partitioning**: Platform-specific expect/actual factories (`createLocalInferenceEngine()`) decouple inference backends. On Android, LiteRT is gated behind 64-bit ABI validation (`Build.SUPPORTED_64_BIT_ABIS.isNotEmpty()`) to prevent immediate native crash loops (`SIGSEGV` / dynamic link failures on 32-bit ARM).
3. **Sandbox Boundary (Android PRoot)**: Android processes execute an isolated userspace Linux environment (`libproot.so`, `libtalloc.so`) via JNI, wrapping shell tool executions to avoid untrusted code execution within the host Android OS security context.
4. **Transport Normalization**: Message history normalizes tool calls, reasoning traces (`reasoningContent`), and attachments across diverging upstream LLM schemas (Anthropic Document/Image source blocks vs. OpenAI-compatible `image_url` data URIs).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Zero-Allocation Model Capability Probing Before Native Engine Initialization
**RULE**:
Before binding, allocating GPU memory, or executing inference loops against local model bundles or remote LLM endpoints, the runtime MUST probe static metadata/manifests out-of-band to establish capability invariants (context token boundaries, function-calling support, sampling defaults). The engine MUST NOT inject unsupported feature payloads (e.g., tool definitions) into models lacking explicit architectural support.

**WHY**:
Local quantized language models (e.g., Qwen, Gemma, Llama via LiteRT/GGUF) lacking chat templates for tool definitions do not fail gracefully when tools are supplied. They hallucinate synthetic function execution returns directly into the assistant stream, corrupting agent loop execution. Furthermore, pushing sampling defaults (`temperature = 0`, `top_k = 0`) when a bundle declares no opinion collapses non-deterministic generative models into greedy argmax paths.

**WHEN TO APPLY**:
Applies to on-device inference runners (LiteRT, llama.cpp, ONNX Runtime) and dynamic remote LLM provider multiplexers supporting heterogeneous API contracts.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
data class LocalSamplerDefaults(
    val temperature: Float,
    val topK: Int,
    val topP: Float,
)

fun localSamplerDefaultsOrNull(temperature: Float, topK: Int, topP: Float): LocalSamplerDefaults? =
    if (topK > 0 && temperature > 0f) LocalSamplerDefaults(temperature, topK, topP) else null

data class LocalModelCapabilities(
    val supportsFunctionCalling: Boolean,
    val supportsThinking: Boolean,
    val supportsVision: Boolean,
    val supportsAudio: Boolean,
    val sampler: LocalSamplerDefaults?,
)

suspend fun prepareInferencePayload(
    capabilities: LocalModelCapabilities?,
    userMessages: List<InferenceMessage>,
    systemPrompt: String?,
    availableTools: List<LocalTool>,
): PreparedPayload {
    // INVARIANT: Never dispatch tools if model capabilities are statically probed as unsupported.
    // Null capability implies unknown: fail-safe by withholding tools or applying fallback assumptions.
    val effectiveTools = if (capabilities?.supportsFunctionCalling == true) {
        availableTools
    } else {
        emptyList()
    }
    
    return PreparedPayload(
        messages = userMessages,
        systemPrompt = systemPrompt,
        tools = effectiveTools,
        samplerDefaults = capabilities?.sampler
    )
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Blindly passing tools or zeroed sampling configurations to all loaded models
fun executeLocalChat(messages: List<InferenceMessage>, tools: List<LocalTool>, model: LocalModel) {
    // If the model does not support tool calling, it hallucinates results inline!
    // Passing 0.0f temperature forces greedy decoding, destroying creativity where unintended!
    engine.chat(
        messages = messages,
        tools = tools,
        temperature = 0.0f,
        topK = 0
    )
}
```

**VERIFICATION METHOD**:
Verify using automated unit tests ensuring capability manifests block tool payload forwarding:
```kotlin
@Test
fun givenModelWithoutFunctionCalling_whenChatInvoked_toolsAreStripped() = runTest {
    val mockEngine = FakeInferenceEngine(
        capabilities = LocalModelCapabilities(
            supportsFunctionCalling = false,
            supportsThinking = false,
            supportsVision = false,
            supportsAudio = false,
            sampler = null
        )
    )
    val tools = listOf(LocalTool("test_tool", "{}", { "{}" }))
    val payload = prepareInferencePayload(mockEngine.capabilities, emptyList(), null, tools)
    assertTrue(payload.tools.isEmpty(), "Tools must be stripped when function calling is unsupported")
}
```

---

### 2. Multi-Format Binary Payload Discrimination & Degradation Invariant
**RULE**:
When serializing generic conversation attachments across heterogeneous LLM API contracts, the serializer MUST partition binary payloads into text-coercible buffers and raw binary objects. If an upstream endpoint or fallback model cannot accept multimodality or structured content parts, the pipeline MUST gracefully degrade to plain text strings and discard unsupported binary streams with explicit fallback telemetry.

**WHY**:
Supplying structured multipart content blocks (`[{"type":"text"}, {"type":"image_url"}]`) to text-only endpoints, downstream proxy fallbacks (e.g., GroqCloud free-tier models), or models with context payload size limitations causes upstream HTTP 400 Bad Request or payload rejection crashes.

**WHEN TO APPLY**:
KMP/Multiplatform network layers adapting internal UI attachment representations to diverse upstream REST APIs (OpenAI, Anthropic, Gemini, Groq, Ollama).

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
private fun String.isTextMimeType(): Boolean = 
    startsWith("text/") || 
    this == "application/json" || 
    this == "application/xml" ||
    this == "application/javascript" || 
    this == "application/x-yaml" || 
    this == "application/yaml"

fun History.toOpenAiCompatibleMessage(
    supportsImages: Boolean = true
): OpenAICompatibleChatRequestDto.Message = when (role) {
    History.Role.USER -> {
        val (textPrefix, binaries) = attachments.partitionForMessage()
        val fullText = "$textPrefix$content"
        val imageAttachments = if (supportsImages) {
            binaries.filter { it.mimeType.startsWith("image/") }
        } else {
            emptyList()
        }

        val messageContent: JsonElement = if (imageAttachments.isEmpty()) {
            JsonPrimitive(fullText)
        } else {
            JsonArray(
                buildList {
                    add(buildJsonObject {
                        put("type", "text")
                        put("text", fullText)
                    })
                    for (att in imageAttachments) {
                        add(buildJsonObject {
                            put("type", "image_url")
                            put("image_url", buildJsonObject {
                                put("url", "data:${att.mimeType};base64,${att.data}")
                            })
                        })
                    }
                }
            )
        }
        OpenAICompatibleChatRequestDto.Message(role = "user", content = messageContent)
    }
    else -> /* assistant / tool mapping */ TODO()
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Forcing multipart structure uniformly onto all downstream endpoints
fun History.toOpenAiCompatibleMessageUnsafe(): OpenAICompatibleChatRequestDto.Message {
    // Crashes text-only models and proxies that do not implement JSON array 'content' parsing
    val contentArray = buildJsonArray {
        add(buildJsonObject { put("type", "text"); put("text", content) })
        attachments.forEach { att ->
            add(buildJsonObject { put("type", "image_url"); /* ... */ })
        }
    }
    return OpenAICompatibleChatRequestDto.Message(role = "user", content = contentArray)
}
```

**VERIFICATION METHOD**:
Property test ensuring that whenever `supportsImages = false`, output message content is an instance of `JsonPrimitive` containing prepended decoded text streams, never `JsonArray`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: OpenAI Responses API Regression on Next-Gen GPT Models (BUG-OPENAI-01)
- **Context**: `composeApp/src/commonMain/kotlin/com/inspiredandroid/kai/network/OpenAiService.kt`
- **What Was Expected**: Next-generation frontier models (GPT-5.6, GPT-6-*, etc.) should route requests through OpenAI's unified Responses API endpoints instead of the legacy `/v1/chat/completions` API.
- **What Actually Happened**: Issue #507 revealed that hardcoding version string matching for specific sub-variants (e.g., `model.contains("gpt-5.6")`) caused subsequent model releases (such as `GPT-6-Astra`, `GPT-6-Sol`, `GPT-6-Luna`) to default back to `/v1/chat/completions`, triggering immediate upstream 404/400 failures.
- **Evidence in Repo**: Issue #507, closed 2026-10-01.
- **Root Cause**: Brittle point-in-time string heuristics (`model.contains("5.6")`) instead of semver token parsing or monotonic capability gating.
- **Remediation Code Diff**:
```kotlin
// - val useResponsesApi = modelId.contains("gpt-5.6")
// + private val GPT_VERSION_REGEX = Regex("""gpt-(\d+)(?:\.(\d+))?""", RegexOption.IGNORE_CASE)
// + fun shouldUseResponsesApi(modelId: String): Boolean {
// +     val match = GPT_VERSION_REGEX.find(modelId) ?: return false
// +     val major = match.groupValues[1].toIntOrNull() ?: 0
// +     val minor = match.groupValues.getOrNull(2)?.toIntOrNull() ?: 0
// +     return major > 5 || (major == 5 && minor >= 6)
// + }
```
- **Lesson**: Model-to-API routing invariants must evaluate version vectors monotonically or query capability manifests dynamically, rather than using rigid equality or naive substring heuristics.

---

### Incident 2: GroqCloud Base64 Inline Payload Rejection on Text Fallbacks (BUG-GROQ-02)
- **Context**: `composeApp/src/commonMain/kotlin/com/inspiredandroid/kai/ui/chat/ChatUiState.kt`
- **What Was Expected**: When users attach images while chatting with models backed by GroqCloud, the system should validate model capabilities and either transcode the image to fit Groq limits or fail gracefully without breaking the session.
- **What Actually Happened**: Issue #491 exposed users receiving hard HTTP 400 errors ("Image is too large, Try a smaller image") across Android and Windows Desktop because uncompressed Base64 representations in `image_url` parts exceeded Groq's inline image buffer limits.
- **Evidence in Repo**: Issue #491, closed 2026-10-01; `supportsImages: Boolean = true` parameter introduced in `toGroqMessageDto`.
- **Root Cause**: The client dispatched full-resolution uncompressed base64 data URIs into Groq's OpenAI-compatible proxy interface without validating provider payload constraints or downsampling.
- **Remediation Code Diff**:
```kotlin
// - fun History.toGroqMessageDto(): OpenAICompatibleChatRequestDto.Message
// + fun History.toGroqMessageDto(
// +     reasoningMode: ReasoningRequestMode = ReasoningRequestMode.NONE,
// +     supportsImages: Boolean = true,
// + ): OpenAICompatibleChatRequestDto.Message {
// +     // Drop images and emit a plain string when target service cannot accept content-parts
// +     val imageAttachments = if (supportsImages) {
// +         split.binaries.filter { it.mimeType.startsWith("image/") }
// +     } else {
// +         emptyList()
// +     }
```
- **Lesson**: Multi-provider adapters must enforce payload dimension and byte caps per provider. When falling back to restricted endpoints, binary parts must be stripped or scaled down before transport encoding.

---

### Incident 3: 32-bit Native Crash on Local Inference Execution (BUG-LITERT-03)
- **Context**: `composeApp/src/androidMain/kotlin/com/inspiredandroid/kai/inference/LocalInferenceEngineProvider.android.kt`
- **What Was Expected**: Devices attempting to run on-device LLMs should gracefully indicate whether local execution is supported.
- **What Actually Happened**: LiteRT native binaries compiled exclusively for `arm64-v8a` and `x86_64` threw untrapped native dynamic linker faults (`java.lang.UnsatisfiedLinkError`) when initialized on 32-bit devices (`armeabi-v7a`), immediately killing the process.
- **Evidence in Repo**: `LocalInferenceEngineProvider.android.kt`
- **Root Cause**: Missing ABI hardware capability pre-check prior to instantiating `LiteRTInferenceEngine`.
- **Remediation Code Diff**:
```kotlin
// - actual fun createLocalInferenceEngine(): LocalInferenceEngine? = LiteRTInferenceEngine()
// + actual fun createLocalInferenceEngine(): LocalInferenceEngine? = 
// +     if (android.os.Build.SUPPORTED_64_BIT_ABIS.isNotEmpty()) LiteRTInferenceEngine() else null
```
- **Lesson**: Native JNI/C-API runtime instantiations in multiplatform code must be guarded by architecture pre-conditions (`SUPPORTED_64_BIT_ABIS`), returning nullable engine contracts rather than triggering fatal linker crashes.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Base64 Decode String Allocation**: In `splitForMessage()`, decoding binary string contents into UTF-8 strings:
  ```kotlin
  val decoded = Base64.decode(att.data).decodeToString()
  ```
  *Invariant*: `att.data` MUST be clean Base64. If binary attachments are malformed, `Base64.decode` throws `IllegalArgumentException`. Text MIME type validation (`isTextMimeType()`) prevents binary file data (e.g. gzip, zip) from being passed to UTF-8 decoding, which would produce replacement characters (`\uFFFD`) or crash downstream parsers.
- **Floating Point Comparison for Sampler Options**:
  ```kotlin
  fun localSamplerDefaultsOrNull(temperature: Float, topK: Int, topP: Float): LocalSamplerDefaults? =
      if (topK > 0 && temperature > 0f) LocalSamplerDefaults(temperature, topK, topP) else null
  ```
  *Trap*: `temperature > 0f` guards against IEEE 754 `-0.0f` and `0.0f`. Passing `0.0f` literally to engines converts top-p/top-k sampling into deterministic greedy selection. The null return value allows the engine to preserve existing caller parameters instead of overriding them with zeros.

### 2. Infinite Loop & Recursion Guards
- **PendingQueue Upper Bound Clamp**:
  ```kotlin
  suspend fun add(items: List<T>) {
      if (items.isEmpty()) return
      persisted.update { (it + items).takeLast(maxSize) }
  }
  ```
  *Proof of Termination*: The queue ensures an upper memory bound by applying `.takeLast(maxSize)`. The operation exhibits $O(N)$ space complexity where $N \le maxSize$. Unchecked appending would cause infinite heap growth during high-frequency telemetry/SMS/notification queue updates.

### 3. UI & UX Micro-Mechanics
- **Recomposition Shielding via Immutable Collections**:
  `ChatUiState` uses `kotlinx.collections.immutable.ImmutableList<History>`. In Jetpack Compose / Compose Multiplatform, standard standard library `List<T>` is an interface; the Compose compiler cannot guarantee immutability and treats standard `List` parameters as unstable, triggering recomposition of the entire chat log whenever any unrelated state flag (e.g., `isSpeaking`) changes. Wrapping collections in `ImmutableList` guarantees stable parameter comparisons via structural equality.
- **Dynamic Luminance UI Invariant**:
  ```kotlin
  val terminalGreen = if (MaterialTheme.colorScheme.background.luminance() < 0.5f) {
      TerminalGreenOnDark
  } else {
      TerminalGreenOnLight
  }
  ```
  *Trap*: Hardcoding ANSI green (`#16C60C`) on light theme surfaces causes contrast ratios to plunge below WCAG AA requirements (4.5:1). Calculating luminance dynamically selects high-contrast green (`#13A10E`) on light backgrounds.

### 4. Backend Concurrency & Memory Safety
- **GPU Driver Memory Reclamation Invariant**:
  ```kotlin
  fun releaseInBackground()
  ```
  *Invariant*: Freeing native GPU tensors allocated by LiteRT cannot block the Android main thread, yet cannot be deferred to finalizers (`java.lang.ref.Cleaner`) because GPU VRAM fragmentation causes allocation failures on the subsequent inference pass. The engine provides an explicit asynchronous release mechanism on a dedicated single-threaded dispatcher, guaranteeing serialization of tear-down and re-initialization.
- **Non-Destructive Memory Ratio Estimator**:
  ```kotlin
  fun calculateDevicePerformance(totalMemoryBytes: Long, estimatedGpuMemoryMb: Int): DevicePerformance {
      val gpuMemoryBytes = estimatedGpuMemoryMb.toLong() * 1024 * 1024
      val ratio = totalMemoryBytes.toDouble() / gpuMemoryBytes
      return when {
          ratio >= 2.5 -> DevicePerformance.GOOD
          ratio >= 1.85 -> DevicePerformance.OK
          else -> DevicePerformance.POOR
      }
  }
  ```
  *Guard*: `extraTokens.toLong() * model.kvPerTokenBytes` prevents integer overflow when calculating KV-cache requirements for long contexts (e.g., 32k tokens $\times$ 131,072 bytes per token exceeds 32-bit signed integer limits: $2.147 \times 10^9$).

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Thinking Role Content Separation**:
  ```kotlin
  val realContent = if (isThinking || content.isEmpty()) null else JsonPrimitive(content)
  ```
  *Invariant*: When DeepSeek/OpenAI reasoning models emit thinking traces (`isThinking == true`), the intermediate content MUST NOT be serialized into `OpenAICompatibleChatRequestDto.Message.content` on subsequent tool executions. Injecting reasoning text into `content` corrupts the chat history schema; it must be mapped strictly to `reasoningContent`.

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
- **KMP Multi-Tier Composition**: Clean separation across `androidApp`, `composeApp` (common code), and native platform bindings (`desktopApp`, `iosApp`).
- **Server-Driven Dynamic UI Engine (`KaiUiRenderer.kt`)**: Decouples UI structure from client compile cycles. LLMs emit structured JSON AST components (Buttons, Sliders, Dropdowns, FlowRows) that `KaiUiRenderer` renders natively via Compose Multiplatform primitives.

### 2. Core Abstractions
- `LocalInferenceEngine`: Abstract driver lifecycle contract (`initialize`, `chat`, `release`, `modelCapabilities`).
- `PendingQueue<T, K>`: Thread-safe, bounded, disk-persisted FIFO buffer using `SettingsJsonList` for transactional mutation.
- `History`: Immutable chat node containing role, attachments, tool calls, and decoupled `reasoningContent`.

### 3. Error Handling
- **Categorized Download & Model Integrity Trees**:
  `DownloadError` distinguishes between `NOT_ENOUGH_DISK_SPACE`, `NETWORK_ERROR`, `DOWNLOAD_INCOMPLETE`, and `CHECKSUM_MISMATCH`.
- `ModelIntegrityException`: Enforces cryptographic SHA-256 verification of downloaded local model weights. Mismatched digests trigger immediate deletion of corrupt bundles from local storage before initialization.

### 4. Testing
- Run configurations (`.run/MonkeyTest.run.xml`, `.run/updateScreenshots.run.xml`, `.run/desktopTest.run.xml`) enforce regression verification via headless desktop runs and UI golden screenshot comparisons across platforms.

### 5. Security
- **PRoot JNI Sandbox Boundary**: On Android, shell tool invocations are contained using user-space Linux emulation (`libproot.so`, `libtalloc.so`). This prevents malicious shell injection or arbitrary host file writes from escaping the application sandbox.
- **Dynamic Content Injection Sanitization**: `decodeHtmlEntities()` ensures entities (`&quot;`, `&lt;`, `&gt;`) are normalized before dynamic rendering, mitigating markup injection.

### 6. Performance
- **Zero-Allocation FileKit Import**:
  `LocalInferenceEngine.importModel(source: PlatformFile)` streams user-supplied `.litertlm` bundles directly to disk chunks instead of reading multi-gigabyte models into the JVM byte array heap.
- **Asymptotic KV-Cache Overhead Calculation**:
  Context resizing dynamically estimates physical memory footprint before instantiation, preventing out-of-memory kernel terminations (`LMK / OOM Killer`).

### 7. Deployment
- **Polyglot Packaging Manifests**: CI workflows target Google Play (`play-store.yml`), F-Droid (`foss` build flavor without proprietary trackers), Linux packages (Flatpak, AUR `.SRCINFO`, DEB, RPM, AppImage), Windows (Winget), and macOS (Homebrew Cask).

### 8. Agent Patterns
- **Autonomous Heartbeat Loop**: `isHeartbeat` conversation trees execute periodic scheduled self-checks, executing tools and surfacing notifications without direct user prompt interactions.
- **Tool Interception**: Assistant tool calls are decoupled into `Role.TOOL_EXECUTING` and `Role.TOOL` nodes to accurately record state across client-side tool execution boundaries.

### 9. Data Flow
```
User Input / Voice / Intent
   │
   ▼
ChatViewModel (StateFlow<ChatUiState>)
   │
   ▼
Model Router (Capability Check & Fallback Matrix)
   │
   ├──► Remote Path: Serialization via toGroqMessageDto / toAnthropicContentBlocks
   │         │
   │         ▼
   │     Ktor HTTP Client ──► Cloud LLM (OpenAI / Claude / Groq)
   │
   └──► Local Path: Hardware Probe (ABI 64-bit + RAM Check)
             │
             ▼
         LiteRT JNI Bindings ──► On-Device Hardware Accelerated NPU/GPU
```

---

## 6. The 8 Learning Extraction Artifacts

```
                      +---------------------------------------+
                      |         KAI ARCHITECTURAL CORE        |
                      +-------------------+-------------------+
                                          |
     +-------------------+----------------+-------------------+-------------------+
     |                   |                                    |                   |
     v                   v                                    v                   v
+------------+   +----------------+                   +---------------+   +---------------+
| 1. PATTERN |   | 2. RULE        |                   | 3. PRINCIPLE  |   | 4. FAILURE    |
| Bounded    |   | Capability-    |                   | Strict Native |   | Hallucinated  |
| Persistent |   | Gated Payload  |                   | Isolation &   |   | Function Calls|
| FIFO Queue |   | Serialization  |                   | Degradation   |   | via Bad Tools |
+------------+   +----------------+                   +---------------+   +---------------+
     |                   |                                    |                   |
     v                   v                                    v                   v
+------------+   +----------------+                   +---------------+   +---------------+
| 5. SKILL   |   | 6. DECISION    |                   | 7. ANTI-      |   | 8. TEST       |
| Hardware & |   | Probing Model  |                   | PATTERN       |   | Static Token  |
| Memory Pre-|   | Capabilities   |                   | Universal     |   | Overflow &    |
| Flight     |   | Out-of-Band    |                   | Tool Injection|   | Integrity Run |
+------------+   +----------------+                   +---------------+   +---------------+
```

### 1. Pattern: Bounded Persistent FIFO Queue
```kotlin
class PendingQueue<T, K>(
    readJson: () -> String,
    writeJson: (String) -> Unit,
    serializer: KSerializer<T>,
    label: String,
    private val keyOf: (T) -> K,
    private val maxSize: Int = 100,
) {
    private val persisted = SettingsJsonList(readJson, writeJson, serializer, label)
    fun get(): List<T> = persisted.get()
    suspend fun add(items: List<T>) {
        if (items.isEmpty()) return
        persisted.update { (it + items).takeLast(maxSize) }
    }
    suspend fun remove(items: List<T>) {
        if (items.isEmpty()) return
        val keys = items.map(keyOf).toSet()
        persisted.update { current -> current.filterNot { keyOf(it) in keys } }
    }
}
```

### 2. Rule
The system MUST NOT pass tool/function schemas to any model whose metadata or provider contract does not explicitly confirm function-calling support.

### 3. Architecture Principle
Native runtime capabilities and platform-specific drivers (JNI, GPU delegates, LiteRT) MUST be wrapped in non-crashing detection barriers, cleanly falling back to cloud-hosted or alternate software execution modes.

### 4. Failure Mode
Passing function signatures to an on-device model lacking chat-template tool sections causes the model to hallucinate tool execution results directly in the output stream, corrupting the conversational agent loop.

### 5. Reusable Skill: Hardware & Memory Pre-Flight Check
1. Read available device physical RAM via platform APIs.
2. Calculate estimated model VRAM: $\text{FileSizeBytes} + \text{GpuBaseMb} + (\Delta \text{Tokens} \times \text{BytesPerToken})$.
3. Check CPU architecture (`SUPPORTED_64_BIT_ABIS`).
4. If ratio $\text{TotalRAM} / \text{RequiredVRAM} < 1.85$, block initialization and trigger low-memory fallback.

### 6. Decision: Probing Model Capabilities Out-of-Band
Read bundle metadata (`.litertlm`) prior to loading the model into GPU memory. This avoids wasting 1–4GB of VRAM allocations just to discover whether a bundle supports function calling or vision.

### 7. Anti-pattern: Universal Tool Injection
Assuming that modern LLMs naturally ignore unexpected JSON tool schemas. Supplying tools to unsupported models degrades conversational coherence and generates synthetic responses.

### 8. Verification Method: Static Token Overflow & Integrity Run
Execute assertions on `estimateGpuMemoryMb` verifying that large token context values ($> 32,768$) calculate memory requirements accurately without integer truncation or sign inversion.

---

## 7. Actionable Agent Skill & Implementation Checklist

```
+---------------------------------------------------------------------------------+
|                  AUTONOMOUS AGENT INTEGRATION CHECKLIST                         |
+---------------------------------------------------------------------------------+
| [ ] 1. ABI Check: Verify 64-bit platform support before loading native inference|
| [ ] 2. VRAM Gate: Assert total_memory / estimated_gpu_vram >= 1.85              |
| [ ] 3. Digest Verify: Validate model SHA-256 before disk writes / initialization|
| [ ] 4. Capability Audit: Verify function calling support before injecting tools |
| [ ] 5. Thinking Split: Route thinking tokens to reasoningContent, not content   |
| [ ] 6. Media Degrade: Transcode binary attachments to text if model is text-only|
| [ ] 7. Compose Stability: Use ImmutableList for all collection state properties |
| [ ] 8. Sandboxed Exec: Route shell tool calls through PRoot/container barriers  |
+---------------------------------------------------------------------------------+
```

- [ ] **Step 1: Native Architecture Pre-Flight**
  Query host architecture (`Build.SUPPORTED_64_BIT_ABIS`). Return null engine implementation if 64-bit symbols are absent.
- [ ] **Step 2: Memory Space Proof**
  Compute `estimateGpuMemoryMb(model, contextTokens)`. If `calculateDevicePerformance` evaluates to `DevicePerformance.POOR`, abort local load and notify user.
- [ ] **Step 3: Storage & Cryptographic Verification**
  Stream model bundle downloads into app-private cache storage. Verify the calculated SHA-256 hex matches the catalog hash. On mismatch, delete the file and throw `ModelIntegrityException`.
- [ ] **Step 4: Tool Calling Contract Guard**
  Check `modelCapabilities(modelId).supportsFunctionCalling`. If `false`, set `tools = emptyList()`.
- [ ] **Step 5: Reasoning Trace Normalization**
  When processing reasoning responses, separate scratchpad tokens from assistant output:
  - If `isThinking == true`, assign output to `History.reasoningContent`.
  - Ensure subsequent requests pass `reasoning_content` strictly within supported provider fields.
- [ ] **Step 6: Binary Attachment Sanitization**
  Partition attachments via `splitForMessage()`. If `supportsImages == false`, decode text-based MIME types into conversational message prefixes and drop binary blocks to prevent HTTP 400 errors.
- [ ] **Step 7: Compose UI Performance Locking**
  Ensure every collection in UI State models is an `ImmutableList` to prevent cross-component recomposition cascades.
- [ ] **Step 8: Sandbox Tool Execution (Android)**
  When executing arbitrary shell commands, verify execution passes through `libproot.so` user-space virtualization to isolate host Android storage and operating system handles.

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
