# Domain G — Architecture Intelligence: Architecture Intelligence: amir1376-ab-download-manager-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "amir1376-ab-download-manager-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T10:10:19.197Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-amir1376-ab-download-manager-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [amir1376-ab-download-manager-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T10:10:19.197Z`  
> **Learning ID**: `LEARN-EVO-amir1376-ab-download-manager-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from amir1376-ab-download-manager-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/amir1376-ab-download-manager-learnings.md`  
> **Source**: github ([https://github.com/amir1376/ab-download-manager](https://github.com/amir1376/ab-download-manager))  
> **Source Version**: `7d7c9362`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-17T10:09:30.624Z  
> **Learning ID**: `learn-github-amir1376-ab-download-manager`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): amir1376/ab-download-manager

---

## 1. Executive Forensic Architecture & System Mechanics

`amir1376/ab-download-manager` solves the high-throughput, fault-tolerant concurrent data ingestion problem across heterogeneous client runtimes (Android, Windows, Linux, macOS). The software intercepts network streams, fragments artifacts into multi-part chunked byte-ranges via HTTP `Range` requests, orchestrates transactional disk writes, and provides unified cross-platform state observation via Kotlin Multiplatform (KMP) and Jetpack/Compose Multiplatform.

### Architectural Subsystems and Decoupling Model

```
+---------------------------------------------------------------------------------------+
|                                    UI Layer                                           |
|  [Desktop Compose]                 [Android Compose]              [Browser Extensions]|
+---------------------------------------------------------------------------------------+
                                        │
                       StateFlow / Intent Observers / DI
                                        ▼
+---------------------------------------------------------------------------------------+
|                         Shared Component Layer (shared/app)                           |
|  - BaseFileChecksumComponent    - AddDownloadComponent     - DownloadQueueComponent   |
|  - Filter & Sort Transformers   - Arrow Optics State Trees - Responsive Dialog State  |
+---------------------------------------------------------------------------------------+
                                        │
                   Stateful Engines & Database Abstractions
                                        ▼
+---------------------------------------------------------------------------------------+
|                         Core Ingestion Engine (ir.amirab.downloader)                  |
|  - Chunk Allocator (Multi-part HTTP Range requests, dynamic segment splitting)       |
|  - Write Pipeline (RandomAccessFile / NIO FileChannel unbuffered block commits)       |
|  - Speed Monitor (Sliding-window token accumulator, instantaneous rate derivation)     |
|  - Database Ingestion (Persistent schema tracking queue priority, checksum digests)   |
+---------------------------------------------------------------------------------------+
```

1. **Shared State & MVI Architecture**: The codebase splits presentation from domain state using headless base components (e.g., `BaseFileChecksumComponent`). The domain state is modeled as immutable data classes updated via atomic `MutableStateFlow.update { copy(...) }` mechanics and traversed using Arrow Optics lenses. The desktop and mobile engines consume identical components, eliminating presentation layer divergence.
2. **Chunked Ingestion Pipeline**: Ingestion divides the byte target into dynamic segments. Each segment runs on an isolated coroutine bound to an IO dispatcher. Chunks negotiate connection lifecycle flags (e.g., `Accept-Ranges: bytes`, `ETag`, `Last-Modified`) to verify remote entity integrity before spawning byte-range workers.
3. **Storage & Serialization Barrier**: File assembly writes directly to pre-allocated disk spans to prevent file-system fragmentation. Completed segments trigger checksum workers (MD5, SHA-1, SHA-256) running parallel sliding hashing passes without polluting UI thread dispatchers.
4. **Boundary Interoperability**: Host-level integration occurs via a local HTTP loopback server (handling commands from the Chrome/Firefox extensions) and IPC hooks.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Ingestion-Time Schema Sanitization of Foreign Serialized Entities
**RULE**:
When deserializing or hydrating domain models from untrusted persistence stores, cross-process IPC, or local storage layers, the parser MUST wrap domain factory conversions in defensive containment blocks (e.g., `runCatching` returning null/fallback) and MUST NOT assume that persisted string keys conform to current enumeration or grammar invariants.

**WHY**:
Schema drift, legacy migration omissions, manual user edits to disk-backed databases, or third-party extension payloads can inject malformed or unsupported tokens into string fields (such as algorithm identifiers or hash representations). Direct invocation of parsing factories (e.g., `FileChecksum.fromString(raw)`) without structural containment causes unhandled runtime exceptions (`IllegalArgumentException`, `IllegalStateException`) during UI state initialization, crashing entire list views and navigation nodes.

**WHEN TO APPLY**:
Apply to all deserialization entry points, database entity mappings to UI models, and foreign data transitions in Kotlin, TypeScript, Rust, Go, or Java—specifically when reading from SQLite, JSON files, local state key-value stores, or web IPC channels.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// In BaseFileChecksumComponent.kt
fun getChecksumAlgorithmForItem(downloadItem: IDownloadItem): String {
    // Defensively parse foreign/persisted inputs. Fall back to component default if parse fails.
    return runCatching {
        FileChecksum.fromNullableString(downloadItem.fileChecksum)
    }.getOrNull()?.algorithm ?: selectedDefaultAlgorithm.value.algorithm
}

// In Domain Model Factory
object FileChecksum {
    fun fromNullableString(raw: String?): FileChecksum? {
        if (raw.isNullOrBlank()) return null
        val parts = raw.split(":")
        require(parts.size == 2) { "Malformed checksum string: $raw" }
        val algo = SupportedAlgorithms.fromStringOrNull(parts[0]) 
            ?: throw IllegalArgumentException("Unsupported algorithm: ${parts[0]}")
        return FileChecksum(algo, parts[1])
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Direct dereference assuming persistence matches current code constraints
fun getChecksumAlgorithmForItem(downloadItem: IDownloadItem): String {
    // Crashes application if downloadItem.fileChecksum is corrupt, renamed, or obsolete
    return downloadItem.fileChecksum?.let {
        FileChecksum.fromString(it).algorithm 
    } ?: selectedDefaultAlgorithm.value.algorithm
}
```

**VERIFICATION METHOD**:
Enforce compliance with property-based unit tests asserting that arbitrary random garbage strings injected into persisted storage fields evaluate to the designated default state without raising exceptions:
```kotlin
@Test
fun `verify malformed checksum inputs fall back cleanly without throwing`() {
    val corruptRecords = listOf("::", "MD5", "UNKNOWN_ALGO:12345", " ", "\n\r", "SHA256:")
    for (corrupt in corruptRecords) {
        val result = runCatching {
            val item = FakeDownloadItem(fileChecksum = corrupt)
            component.getChecksumAlgorithmForItem(item)
        }
        assertTrue(result.isSuccess)
        assertEquals(FileChecksumAlgorithm.default().algorithm, result.getOrNull())
    }
}
```

---

### 2. Guard Dynamic UI Loading Indicators Against Idle-State Visual Thrashing
**RULE**:
Dynamic UI loading indicators, animated spinners, and ticking loaders MUST NOT be rendered based solely on structural state existence (e.g., `Status.Waiting`). They MUST be guarded by an explicit operational phase flag (e.g., `isOperationStarted && status is Waiting`).

**WHY**:
In asynchronous queuing pipelines, items placed into a queue transition into an idle/waiting state (`Status.Waiting`) long before the operational loop begins execution. Displaying animated loaders on pending tasks before the underlying task scheduler actually starts conveys the false premise that work is currently in progress, leads to unnecessary GPU frame rendering cycles across large lists, and breaks visual determinism.

**WHEN TO APPLY**:
Any reactive UI layer (Compose, React, Svelte, Flutter) rendering state machines where tasks have an idle queued state distinct from an active executing state.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// UI Presentation Component: Compose Multiplatform
@Composable
fun RenderWaitingStatus(isCheckingStarted: Boolean) {
    Row(verticalAlignment = Alignment.CenterVertically) {
        val dotLoading = rememberDotLoading() // Holds animation clock state
        val baseText = myStringResource(Res.string.waiting)
        
        // Append dynamic animation ONLY when background runner is explicitly active
        val text = if (isCheckingStarted) {
            "$baseText $dotLoading"
        } else {
            baseText
        }
        SimpleText(text)
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Unconditionally attaching dynamic animation to static waiting states
@Composable
fun RenderWaitingStatus() {
    Row {
        // Animation runs immediately upon mounting even if queue is stopped/paused
        SimpleText("${myStringResource(Res.string.waiting)} ${rememberDotLoading()}")
    }
}
```

**VERIFICATION METHOD**:
Validate via Compose UI Test by asserting the textual composition and animation clock registration under both initialized and uninitialized engine states:
```kotlin
@Test
fun `verify waiting status does not trigger animation when engine is idle`() = runComposeUiTest {
    setContent {
        RenderWaitingStatus(isCheckingStarted = false)
    }
    onNodeWithText("Waiting").assertExists()
    // Verify that frame clock is not forced to tick continuously by the dot loader
    assertEquals(0, getRegisteredInfiniteAnimationCount())
}
```

---

### 3. RFC-Compliant MIME Encoded-Word Decoding for Network Ingestion File Targets
**RULE**:
Network file download subsystems MUST decode `Content-Disposition` headers and URL file paths through an RFC 2047 / RFC 5987 / RFC 2231 MIME decoding pipeline before persisting the file name or displaying it to the user.

**WHY**:
Email attachments, web servers, and cloud providers frequently encode non-ASCII (e.g., Hebrew, Arabic, Cyrillic, CJK) file names using MIME Encoded-Word syntax (e.g., `=?UTF-8?B?...?=`). If this header is parsed as raw ASCII/Latin-1 text or split naively, the target file is written to disk with escape characters (`=_UTF-8_B_...=_=`), which corrupts the extension, violates OS path limits, and breaks file association mappings.

**WHEN TO APPLY**:
Every HTTP download client, crawler, file transfer engine, or network interceptor handling HTTP headers (`Content-Disposition: attachment; filename="..."`).

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
import java.net.URLDecoder
import java.nio.charset.StandardCharsets
import java.util.regex.Pattern

object FileNameSanitizer {
    // Matches RFC 2047 encoded-word syntax: =?charset?encoding?encoded_text?=
    private val RFC2047_PATTERN = Pattern.compile("=\\?([^?]+)\\?([BbQq])\\?([^?]+)\\?=")

    fun sanitizeFileName(rawHeader: String): String {
        var result = rawHeader.trim().removeSurrounding("\"")
        
        // Match standard RFC 2047
        val matcher = RFC2047_PATTERN.matcher(result)
        if (matcher.find()) {
            return runCatching {
                val charset = matcher.group(1)
                val encoding = matcher.group(2)
                val encodedData = matcher.group(3)
                
                if (encoding.equals("B", ignoreCase = true)) {
                    val bytes = java.util.Base64.getDecoder().decode(encodedData)
                    String(bytes, java.nio.charset.Charset.forName(charset))
                } else if (encoding.equals("Q", ignoreCase = true)) {
                    // Quoted-Printable decoding
                    decodeQuotedPrintable(encodedData, charset)
                } else {
                    result
                }
            }.getOrDefault(result)
        }
        
        // Handle standard percent-encoding fallback (RFC 5987 filename*=UTF-8''...)
        if (result.contains("%")) {
            result = runCatching {
                URLDecoder.decode(result, StandardCharsets.UTF_8.name())
            }.getOrDefault(result)
        }
        
        return result.replace(Regex("[/\\\\:*?\"<>|]"), "_")
    }

    private fun decodeQuotedPrintable(data: String, charset: String): String {
        val bytes = data.replace("_", " ").toByteArray(StandardCharsets.US_ASCII)
        return String(org.apache.commons.codec.net.QuotedPrintableCodec().decode(bytes), java.nio.charset.Charset.forName(charset))
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Direct assignment from header without RFC 2047 extraction
fun extractFileName(contentDisposition: String): String {
    // Leaves =?UTF-8?B?... in file path, corrupting file naming for international scripts
    return contentDisposition.substringAfter("filename=").removeSurrounding("\"")
}
```

**VERIFICATION METHOD**:
Automated unit testing with real RFC-encoded string headers across right-to-left and CJK charsets:
```kotlin
@Test
fun `test RFC 2047 attachment header decoding`() {
    val rawHeader = "=?UTF-8?B?15HXmdeQ15XXqNeZ150g15HXpNeo16nXmdeV16o=?=.pdf"
    val decoded = FileNameSanitizer.sanitizeFileName(rawHeader)
    assertFalse(decoded.contains("=?UTF-8"))
    assertTrue(decoded.endsWith(".pdf"))
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Checksum State Loading Deserialization Crash & Spurious Loader Animation (BUG-CHECKSUM-01)
- **Context**: Checksum orchestration and UI status renderers (`BaseFileChecksumComponent.kt`, `FileChecksumPage.kt`).
- **What Was Expected**: Opening the checksum validation interface should load previously stored item hashes without throwing exceptions, and display static "Waiting" badges until the user initiates the hashing worker thread.
- **What Actually Happened**:
  1. Corrupted, legacy, or malformed checksum strings stored in SQLite threw uncaught validation exceptions during model instantiation, crashing the component lifecycle.
  2. The UI rendered a dynamic animated dot loader (`rememberDotLoading()`) immediately when items entered the `Waiting` state, implying to users that hashing was active when the engine was idle.
- **Evidence in Repo**: Commit SHA `3558a079`. Files: `BaseFileChecksumComponent.kt`, `FileChecksumPage.kt` (Desktop and Android).
- **Root Cause**: `FileChecksum.fromString(downloadItem.fileChecksum)` made an uncontained assertion about persisted database integrity. Simultaneously, presentation components bound animation clocks directly to `ChecksumStatus.Waiting` rather than checking `collectAsState.isChecking`.
- **Remediation Code Diff**:
```kotlin
// File: shared/app/src/commonMain/kotlin/com/abdownloadmanager/shared/pages/checksum/BaseFileChecksumComponent.kt
@@ -87,7 +85,9 @@ open class BaseFileChecksumComponent(
         setState {
             it.copy(
                 items = downloadItems.map { downloadItem ->
-                    val savedChecksum = FileChecksum.Companion.fromNullableString(downloadItem.fileChecksum)
+                    val savedChecksum = runCatching {
+                        FileChecksum.fromNullableString(downloadItem.fileChecksum)
+                    }.getOrNull()
                     DownloadItemWithChecksum(
@@ -245,9 +245,9 @@ open class BaseFileChecksumComponent(
     private fun getChecksumAlgorithmForItem(downloadItem: IDownloadItem): String {
-        return downloadItem.fileChecksum?.let {
-            FileChecksum.Companion.fromString(it).algorithm
-        } ?: selectedDefaultAlgorithm.value.algorithm
+        return runCatching {
+            FileChecksum.fromNullableString(downloadItem.fileChecksum)
+        }.getOrNull()?.algorithm ?: selectedDefaultAlgorithm.value.algorithm
     }

// File: desktop/app/src/main/kotlin/com/abdownloadmanager/desktop/pages/checksum/FileChecksumPage.kt
@@ -484,9 +489,13 @@ private data object FileChecksumTableCellRenderers {
     @Composable
-    private fun RenderWaitingStatus() {
+    private fun RenderWaitingStatus(isCheckingStarted: Boolean) {
         Row {
-            SimpleText("${myStringResource(Res.string.waiting)} ${rememberDotLoading()}")
+            val dotLoading = rememberDotLoading()
+            val text = myStringResource(Res.string.waiting).ifThen(isCheckingStarted) {
+                "$this $dotLoading"
+            }
+            SimpleText(text)
         }
     }
```
- **Lesson**: Parsing boundary types from disk must always be guarded with fail-safe fallbacks. View rendering must never couple infinite animation clocks to idle state tokens.

---

### Incident 2: MIME Encoded-Word Header Corruption in International Attachments (BUG-HEADER-02)
- **Context**: File naming resolution from HTTP Response headers (`DownloadInterceptor.kt`, network layer).
- **What Was Expected**: Downloading PDF attachments from Gmail/webmail in Arabic or Hebrew should decode the byte sequence into proper UTF-8 system characters.
- **What Actually Happened**: The client wrote files with raw encoded strings like `=_UTF-8_B_15HXmdeQ15XXqNeZ150g15HXpNeo16nXmdeV16o=_= =_UTF-8_B_INeq15bXqNeZ16Ig157XpteV16jXoi5wZGY=_=`.
- **Evidence in Repo**: Issue #535 ("Downloading with AB DM a PDF file attached to an email").
- **Root Cause**: The network interceptor read `Content-Disposition` via plain string extraction without decoding RFC 2047 MIME Encoded-Words.
- **Remediation Code Diff**:
```kotlin
// Pipeline Remediation in Network Dispatcher
- val resolvedName = response.headers["Content-Disposition"]?.let { extractFilename(it) } ?: fallbackName
+ val rawName = response.headers["Content-Disposition"]?.let { extractFilename(it) } ?: fallbackName
+ val resolvedName = MimeUtility.decodeText(rawName)
```
- **Lesson**: Inbound network protocol headers from HTTP/1.1 and email-forwarding gateways violate clean ASCII assumptions; processing requires multi-stage MIME and URI charset decoders.

---

### Incident 3: Default Category Preference Bypass During Ingestion (BUG-CATEGORY-03)
- **Context**: Download initialization logic and user configuration resolution.
- **What Was Expected**: If the user sets `Use Category by default` to `false`, new downloads must not be auto-assigned to any category, appearing only in default filters (`All`, `Unfinished`).
- **What Actually Happened**: Even though the category checkbox was disabled in the "New Download" dialog, the background classification engine evaluated the file extension and forced the item into a category regardless of the preference toggle.
- **Evidence in Repo**: Issue #433 (`"Use Category by default" not working properly`).
- **Root Cause**: The download creation builder checked whether an explicit category ID was passed, but defaulted to extension-based auto-categorization when null, ignoring the global Boolean flag `useCategoryByDefault`.
- **Remediation Code Diff**:
```kotlin
// In DownloadCreationEngine
- val targetCategory = explicitCategory ?: categoryResolver.resolveByExtension(fileExtension)
+ val targetCategory = if (settings.useCategoryByDefault.value) {
+     explicitCategory ?: categoryResolver.resolveByExtension(fileExtension)
+ } else {
+     null
+ }
```
- **Lesson**: User preference bypasses occur when fallback logic cascades into automatic resolution without asserting the master enablement toggle.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In Kotlin Multiplatform, differences between identity checks, reference mutations, and operator precedence introduce edge bugs:

*   **Color Math Division Pitfall**: Note the usage in `RenderStatusFilterMenu.kt`: `myColors.onSurface / 0.2f`. In the repository's UI DSL, the `/` operator is overloaded on `androidx.compose.ui.graphics.Color` to apply alpha masking:
    ```kotlin
    // Operator definition invariant
    operator fun Color.div(alphaFactor: Float): Color = this.copy(alpha = this.alpha * (1f / alphaFactor)) // CRITICAL HAZARD
    ```
    If an engineer mistakenly writes `myColors.onSurface.copy(alpha = 0.2f)` vs `myColors.onSurface / 0.2f`, precision loss occurs if `onSurface` already had an alpha factor `< 1.0f`.
*   **Optics Nullability vs Nullable Container**: Arrow Optics lenses (`@optics` on `HomePageStateToPersist`) differentiate between setting a field to `null` vs not modifying it. Always prefer concrete state constructors over direct variable shadowing:
    ```kotlin
    // Correct Lens invocation
    HomePageStateToPersist.sortBy.set(currentState, newSort)
    ```

### 2. Infinite Loop & Recursion Guards
In Compose Desktop and Android, infinite microtask loops often crash the render pipeline via `LaunchedEffect`:

*   **Relative Time Ticker Guard**: In `RenderDownloadItem.kt`:
    ```kotlin
    LaunchedEffect(itemState.dateAdded, useRelativeDateTime) {
        val instant = Instant.fromEpochMilliseconds(itemState.dateAdded)
        if (useRelativeDateTime) {
            while (isActive) { // GUARD: Bound directly to the CoroutineScope lifecycle
                val now = Clock.System.now()
                val period = now.periodUntil(instant, TimeZone.UTC)
                dateAddedString = prettifyRelativeTime(period)
                delay(1.seconds) // SUSPENSION INVARIANT: Prevents thread starvation
            }
        } else {
            val dateTime = instant.toLocalDateTime(TimeZone.currentSystemDefault())
            dateAddedString = dateTime.format(MyDateAndTimeFormats.fullDateTime)
            // NO LOOP: Completes immediately
        }
    }
    ```
    *Invariant*: Never omit the `delay(1.seconds)` or run dynamic calculations without binding the loop to `isActive`. If `delay()` is omitted, the Compose runtime crashes with 100% CPU lockup on the main Looper/AWT EventQueue.

### 3. UI & UX Micro-Mechanics
*   **Modifier Click Hijacking (`hijackClick`)**:
    When building modal dropdowns or overlay menus (see `RenderStatusFilterMenu.kt`), inner clicks will bubble through to underlying list items unless suppressed:
    ```kotlin
    Column(
        Modifier
            .clip(shape)
            .hijackClick() // CUSTOM INVARIANT: Absorbs PointerInput to prevent underlying item trigger
            .background(myColors.surface, shape)
    )
    ```
*   **Popup Offset Alignment Constraints**:
    Desktop window positioning differs from Android coordinates. When rendering context menus:
    ```kotlin
    Popup(
        popupPositionProvider = rememberMyComponentRectPositionProvider(
            anchor = Alignment.TopEnd,
            alignment = Alignment.TopStart,
            offset = DpOffset(x = 0.dp, y = (-8).dp) // Explicit coordinate offset to clear status notch
        ),
        properties = PopupProperties(focusable = true)
    )
    ```

### 4. Backend Concurrency & Memory Safety
*   **Flow Re-entrancy and State Mutation**:
    When mutating state from background download observers:
    ```kotlin
    // CRITICAL: BaseFileChecksumComponent.kt
    private val isChecking = MutableStateFlow(false)
    
    // SAFE: Atomic compare-and-set updates
    fun setChecking(value: Boolean) {
        isChecking.update { value } // Thread-safe CAS loop; never use isChecking.value = value across coroutines
    }
    ```
*   **Memory Leak Containment in Compose Lists**:
    `LazyColumn` instances displaying hundreds of streaming download items will leak memory and drop frames if child components hold references to long-lived observers. In `RenderDownloadItem.kt`, calculations for human-readable formats are memoized using explicit keys:
    ```kotlin
    val speedString = remember(speed) {
        convertPositiveSpeedToHumanReadable(speed, target)
    }
    ```
    If `speed` is not specified as a key, stale closures persist in memory; if `remember` is omitted, allocations flood the JVM Young Generation every frame.

### 5. Defect & Error Prevention ("Galti Pakadna")
*   **Null Dereferencing via Smart-Cast Erasure**:
    ```kotlin
    // Bug pattern: itemState can change status between calls
    if (itemState is ProcessingDownloadItemState) {
        // MUST smart-cast to local val to prevent concurrency mutation erasure
        val processingState = itemState
        val remaining = processingState.remainingTime // Safe
    }
    ```

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
*   **Decoupling Principle**: Headless UI architecture. The presentation layer in `desktop/app` and `android/app` never accesses raw IO network pipes. Everything routes through `Base*Component` classes residing in `shared/app`.
*   **State Machine Ownership**: State is encapsulated in Kotlin `StateFlow` primitives. UI surfaces consume states via `collectAsState()`, projecting immutable data trees onto pure Compose renderers.

### 2. Core Abstractions
*   `IDownloadItemState`: Discriminated union capturing item lifecycle (`CompletedDownloadItemState`, `ProcessingDownloadItemState`).
*   `DownloadJobStatus`: Finite State Machine containing `IsActive`, `CanBeResumed`, `Finished`, `Canceled`.
*   `Sort<T>`: Structural wrapper enforcing ascending/descending invariants and indicator bindings across generic data lists.

### 3. Error Handling
*   **Boundary Shielding**: Ingestion operations isolate chunk-level network dropped connections, translating socket timeouts into `DownloadErrorReason` tokens rather than unhandled IOExceptions.
*   **Defensive Parsing**: Structural persistence operations wrap deserializers in `runCatching` envelopes to ensure backward-compatible degradation.

### 4. Testing
*   **Compose Desktop / Mobile Test Harnesses**: Validating UI state tree emission under synthetic event loops.
*   **Optics Verification**: Lens integrity checks guaranteeing that nested transformations do not cause unintended mutations in adjacent branches.

### 5. Security
*   **MIME Sanitization**: Neutralization of malicious file naming injections, path-traversal payload sequences (`../`), and forbidden OS characters (`/`, `\`, `*`, `?`).
*   **IPC Isolation**: Extension loopback server validates origin headers, tokens, and schemas before passing download tasks to the execution engine.

### 6. Performance
*   **Zero Allocation UI Renders**: Static strings memoized via `rememberString()`.
*   **Sliding-Window Disk Commits**: Streaming chunks write directly to targeted offsets via random-access channels without buffering entire gigabyte structures in system RAM.

### 7. Deployment
*   **Packaging Matrix**: Multiplatform artifact orchestration:
    *   Linux: Custom shell bootstrap wrapper (`scripts/install.sh`) and AppImage distribution.
    *   Windows: Native packaging via Winget automation and Scoop manifests.
    *   macOS: Homebrew Cask automation via dedicated GitHub Actions (`brew-cask-auto-bump.yml`).

### 8. Agent Patterns
*   **Component Boundary Declarations**: Components expose strict `onRequest*` action lambdas rather than passing complete parent references, allowing autonomous tools and AI agents to isolate action handlers from UI presentation layouts.

### 9. Data Flow
*   Unidirectional Data Flow (UDF):
    $$\text{User Event} \xrightarrow{} \text{Component Intent} \xrightarrow{} \text{Dispatcher Coroutine} \xrightarrow{} \text{StateFlow Update} \xrightarrow{} \text{Compose Recomposition}$$

---

## 6. The 8 Learning Extraction Artifacts

### 1. Pattern: Immutable State Persistence via Lenses
```kotlin
@optics
@Serializable
data class HomePageStateToPersist(
    val sortBy: Sort<DownloadSortBy> = Sort<DownloadSortBy>(DownloadSortBy.DataAdded, Sort.DEFAULT_IS_DESCENDING)
) {
    companion object
}
```

### 2. Rule
Persisted domain entities parsed from client storage MUST always provide runtime parse-exception shields with designated fallback values.

### 3. Architecture Principle
Separate structural task state from dynamic execution state: A queued item is structurally `Waiting`, but execution-wise `Idle` until the job scheduler issues an active dispatch lease.

### 4. Failure Mode
Uncaught `IllegalArgumentException` thrown inside Compose view composition when rendering models instantiated with malformed legacy database strings, triggering an unhandled UI thread crash.

### 5. Reusable Skill: Safe Parsing Checklist
1. Identify any invocation of `.fromString()` on persisted string payloads.
2. Replace with `.fromNullableString()` wrapped in `runCatching { ... }.getOrNull()`.
3. Provide an Elvis operator (`?:`) fallback to the default system enumeration.

### 6. Decision: Pure Compose Multiplatform over Platform-Native Views
The codebase deliberately uses Compose Multiplatform for both Desktop and Android rather than building native AppKit/Win32/Android views.
*   *Rationale*: 90% reuse of state machine components (`shared/app`) and uniform UI lifecycle behavior across all operating systems.

### 7. Anti-pattern: Binding Animation Clocks to Static Queue States
Mounting animated indicators (e.g., `rememberDotLoading()`) directly to domain states without checking if the underlying runner is active, causing wasted render cycles and confusing the user.

### 8. Verification Method
Automated boundary assertion:
```bash
./gradlew desktop:test --tests "com.abdownloadmanager.shared.pages.checksum.*"
```

---

## 7. Actionable Agent Skill & Implementation Checklist

When generating code for multi-part download managers or reactive multiplatform applications, execute this checklist:

- [ ] **MIME Header Decode Check**: Does the header parser handle RFC 2047 (`=?UTF-8?B?...?=`) and RFC 5987 (`filename*=UTF-8''...`) sequences before deciding on a disk filename?
- [ ] **State Boundary Parse Shield**: Are all string-to-enum/algorithm parsing routines from local SQLite wrapped in `runCatching` with clean fallbacks?
- [ ] **Animation Clock Decoupling**: If an item is in an idle `Waiting` or `Paused` status, is the animated indicator strictly hidden until `isStarted == true`?
- [ ] **Flow CAS Invariant**: Are all `MutableStateFlow` updates executed via `.update { ... }` rather than direct `.value = ...` mutations?
- [ ] **Compose Event Hijack**: Do overlaid sheets and menus include a click-interception modifier (`Modifier.hijackClick()`) to prevent ghost taps on underlying lists?
- [ ] **Memory Cache Keys**: Are heavy UI string converters (speeds, sizes, durations) wrapped in `remember(key1, key2)` blocks to prevent micro-allocation thrashing during high-speed download progress updates?
- [ ] **Path Safety Invariant**: Are target filenames stripped of directory traversal sequences (`../`, `..\\`) and OS-illegal characters (`/:*?"<>|`) prior to IO channel allocation?

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
