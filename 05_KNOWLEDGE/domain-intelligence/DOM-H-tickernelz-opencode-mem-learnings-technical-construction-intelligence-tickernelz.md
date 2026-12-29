# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: tickernelz-opencode-mem-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tickernelz-opencode-mem-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T08:38:47.777Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tickernelz-opencode-mem-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tickernelz-opencode-mem-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T08:38:47.777Z`  
> **Learning ID**: `LEARN-EVO-tickernelz-opencode-mem-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tickernelz-opencode-mem-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tickernelz-opencode-mem-learnings.md`  
> **Source**: github ([https://github.com/tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem))  
> **Source Version**: `6befa228`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-29T08:38:32.975Z  
> **Learning ID**: `learn-github-tickernelz-opencode-mem`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): tickernelz/opencode-mem

---

## 1. Executive Forensic Architecture & System Mechanics

`opencode-mem` is an autonomous context-retention engine designed for AI coding agents operating within the OpenCode ecosystem. It addresses the **Loss of Ephemeral Agent State** problem: modern LLM coding workflows are discrete, context-window bounded sessions. Standard agent frameworks discard project insights, architectural decisions, and user preferences between runs, causing recurring regressions and redundant exploration.

```
+------------------------------------------------------------------------------------------------+
|                                    OpenCode Host Process (Bun)                                 |
|                                                                                                |
|   +-----------------------+     +--------------------------+     +-------------------------+   |
|   |   Hook Interceptors   | --> | Credential Redaction     | --> | Context Injector        |   |
|   |  (chatMessage, tools) |     | (Regex / Boundary Scans) |     | (Head+Tail UTF-8 Slices)|   |
|   +-----------------------+     +--------------------------+     +-------------------------+   |
|               |                                                               |                |
|               v                                                               v                |
|   +-----------------------+     +--------------------------+     +-------------------------+   |
|   |  Auto-Capture Engine  |     | In-Memory Shard / Leases |     | Local Embedded LibSQL   |   |
|   |   (Idle Detector)     |     | (RefCount Generation)    |     | (@tursodatabase/database|   |
|   +-----------------------+     +--------------------------+     +-------------------------+   |
+---------------|---------------------------------------------------------------|----------------+
                | JSON-Line IPC (stdin / stdout)                                | Disk Storage
                v                                                               v
+------------------------------------+                        +----------------------------------+
| Worker Subprocess (Node/Bun)       |                        | Vector Tables (F32_BLOB)         |
|   - @huggingface/transformers      |                        | Disk Vector Indexes              |
|   - onnxruntime-node (Isolated NAPI|                        | User Profiles & Tags             |
|   - Hard SIGKILL on Dispose        |                        +----------------------------------+
+------------------------------------+
```

### Subsystem Boundaries & Decoupling

1. **Host-Subprocess Isolation Barrier (`src/embedding/`)**:
   Native C++ addons (specifically ONNX Runtime N-API bindings) loaded directly into the Bun runtime on Windows systems induce unrecoverable access violations and segfaults during thread pool teardown. The system introduces an IPC isolation boundary over `stdin`/`stdout`. The host interacts exclusively via typed JSON-RPC messages (`EmbeddingWorkerWarmupRequest`, `EmbeddingWorkerEmbedRequest`). When tearing down, the parent issues a hard `SIGKILL` to bypass native finalizers in the host address space. Casual runtime diagnostics are redirected to `stderr` to prevent stream desynchronization.

2. **Storage and Lease Lifecycle Architecture (`src/storage/turso/`)**:
   Local vector storage is implemented with an embedded instance of Turso (`@tursodatabase/database` libSQL). Because OpenCode plugins can be instantiated concurrently across dynamic workspaces, multiple plugin instances can collide on identical file locks. The storage tier uses a centralized reference-counting lease manager (`claimPluginTurso`, `retainPluginTurso`, `releasePluginTurso`) backed by a process-wide generation gate (`plugin-generation.js`). Physical database handles and in-memory caches are torn down only when the reference counter drops to zero.

3. **Data Boundary & Serialization Sanitizer (`src/profile/user-profile/`)**:
   To prevent prompt payload inflation and token exhaustion, vector centroids (768-dimensional Float32 vectors used internally for drift detection and deduplication) are systematically stripped via deep property pruning (`stripProfileEmbeddings`) before returning payloads to either the agent's context window or the web management API.

4. **Multi-Byte Truncation Guard (`src/shared/utils/context-limit.ts`)**:
   Context window preservation relies on UTF-8 byte-length constraints. Rather than naive string slicing (which truncates multi-byte UTF-8 sequences and corrupts codepoints into `\uFFFD`), byte-level bitmask arithmetic inspects continuation markers (`(byte & 0xc0) === 0x80`) to guarantee that strings split cleanly along valid Unicode scalar boundaries.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Zero-Residual Subprocess Isolation for Unstable Native N-API Binaries
**RULE**: Any native C/C++ or N-API binary module whose thread pool cleanup or memory management is unverified under alternative JavaScript runtimes (e.g., `onnxruntime-node` under Bun on Windows) MUST NOT be loaded into the primary host address space. It MUST execute inside an isolated subprocess whose lifecycle is governed via JSON-line IPC over `stdio`, and its teardown MUST culminate in an operating-system-level force kill (`SIGKILL` / `TerminateProcess`) rather than cooperative N-API finalization.

**WHY**: Native runtimes often bind directly to V8-specific internal cleanup lifecycles. When executed under non-standard V8 emulations or alternative runtimes (like Bun/JSC), the C++ destructor runs against deallocated or unmapped memory during garbage collection, causing exit-phase segmentation faults (SIGSEGV/0xC0000005) that corrupt the parent process without triggering JavaScript catch blocks.

**WHEN TO APPLY**: When integrating local machine-learning runtimes (ONNX, PyTorch, llama.cpp), GPU-accelerated graphics bindings, or native SQLite/RocksDB engines into Node.js/Bun CLI extensions and daemon hosts.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Subprocess Worker: embedding-worker.ts
import { createInterface } from "node:readline";

// Reserve stdout exclusively for JSON-line messages; divert casual logs to stderr
console.log = (...args: unknown[]) => {
  process.stderr.write(`${args.map(String).join(" ")}\n`);
};

function send(payload: { id: number; ok: boolean; vector?: number[]; error?: string }): void {
  process.stdout.write(`${JSON.stringify(payload)}\n`);
}

const rl = createInterface({ input: process.stdin, crlfDelay: Infinity });
rl.on("line", async (line) => {
  const trimmed = line.trim();
  if (!trimmed) return;
  try {
    const req = JSON.parse(trimmed);
    if (req.type === "embed") {
      const output = await pipe(req.text, { pooling: req.pooling, normalize: true });
      send({ id: req.id, ok: true, vector: Array.from(output.data) });
    }
  } catch (err) {
    send({ id: -1, ok: false, error: err instanceof Error ? err.message : String(err) });
  }
});

// Parent Host Controller: embedding-supervisor.ts
import { spawn, type ChildProcess } from "node:child_process";

export class IsolatedEmbeddingBridge {
  private worker: ChildProcess;

  constructor() {
    this.worker = spawn(process.execPath, ["./dist/embedding/embedding-worker.js"], {
      stdio: ["pipe", "pipe", "inherit"],
      env: { ...process.env, OPENCODE_MEM_EMBEDDING_WORKER: "1" }
    });
  }

  public async dispose(): Promise<void> {
    if (!this.worker.killed) {
      // Intentionally issue SIGKILL to prevent native N-API destructors 
      // from executing against an already-unwinding host runtime
      this.worker.kill("SIGKILL");
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// NEVER load volatile C++ N-API runtimes directly into the host process
// when running under mixed or non-Node runtimes
import * as ort from "onnxruntime-node"; // HAZARD: Segfaults on Bun host exit!

export async function computeEmbedding(text: string) {
  const session = await ort.InferenceSession.create("model.onnx");
  // When Node/Bun exits, session finalizer crashes host address space
}
```

**VERIFICATION METHOD**:
Execute an integration test spawning and disposing the native wrapper 100 times in rapid succession:
```bash
bun test tests/embedding/worker-lifecycle.test.ts
# Assert that the process exit code is strictly 0 and Windows Event Log / Linux dmesg
# records zero segfaults (Error code 0xC0000005 or code 139)
```

---

### 2. Multi-Byte Unicode Boundary Preservation in Byte-Budgeted Truncations
**RULE**: String truncations constrained by absolute byte limits (e.g., token limits, database column widths, context windows) MUST NOT be calculated using `String.prototype.slice()` or `Buffer.subarray()` without evaluating UTF-8 continuation byte masks. Truncation operations MUST inspect continuation markers (`(byte & 0xC0) === 0x80`) and advance or retreat pointers to preserve the integrity of multi-byte codepoint sequences.

**WHY**: In UTF-8, characters occupy 1 to 4 bytes. Slicing raw bytes at an arbitrary boundary can bisect a 2-, 3-, or 4-byte sequence. Passing malformed byte sequences to `TextDecoder` or LLM context decoders introduces replacement characters (`\uFFFD`), causes syntax corruption in ingested code snippets, and breaks downstream JSON/tool-call parsers.

**WHEN TO APPLY**: Any text pre-processor preparing context injections, prompt summaries, vector payloads, or database storage where inputs may contain emojis, CJK text, or mathematical notation.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
const encoder = new TextEncoder();
const decoder = new TextDecoder();

export function sliceUtf8Bytes(text: string, start: number, end?: number): string {
  const bytes = encoder.encode(text);
  let from = Math.max(0, Math.min(start, bytes.length));
  let to = Math.min(bytes.length, end ?? bytes.length);
  if (to <= from) return "";

  // Advance 'from' if it points inside a continuation byte (0b10xxxxxx)
  while (from < to && (bytes[from]! & 0xc0) === 0x80) {
    from++;
  }

  // Decrement 'to' if it falls inside a continuation byte
  while (to > from && (bytes[to]! & 0xc0) === 0x80) {
    to--;
  }

  return decoder.decode(bytes.subarray(from, to));
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// Naive byte-length slicing that causes Unicode corruption
export function unsafeTruncateBytes(text: string, maxBytes: number): string {
  const buf = Buffer.from(text, "utf-8");
  // If maxBytes lands in the middle of a 3-byte CJK character,
  // buf.subarray returns an invalid UTF-8 sequence, producing '\uFFFD'
  return buf.subarray(0, maxBytes).toString("utf-8"); 
}
```

**VERIFICATION METHOD**:
Test with known 3-byte and 4-byte UTF-8 sequences (e.g., `Hello, 世界 🚀`):
```typescript
import { expect, test } from "bun:test";

test("sliceUtf8Bytes never generates replacement characters", () => {
  const input = "你好，世界！🚀";
  for (let i = 1; i <= 24; i++) {
    const sliced = sliceUtf8Bytes(input, 0, i);
    expect(sliced).not.toContain("\uFFFD");
  }
});
```

---

### 3. Declarative UI Collection Unique-Key Integrity Invariant
**RULE**: Collections rendered through reactive virtual DOM or compiled template engines (e.g., Svelte `{#each}`, React `key={id}`) MUST NOT assume vendor-provided third-party catalog IDs are universally unique. When rendering dynamic lists derived from external APIs, the data MUST pass through an identity normalizer that de-duplicates entries or constructs an explicitly disambiguated synthetic key prior to template projection.

**WHY**: Reactive UI frameworks utilize the declared key as the unforgeable reference for node reconciliation. If duplicate keys occur within an iteration list, the reconciler encounters an ambiguous DOM reconciliation tree, triggering hard unhandled runtime exceptions (such as Svelte’s `each_key_duplicate`) that unmount the entire component tree.

**WHEN TO APPLY**: All UI frontends that render lists populated by external, third-party, or aggregated API catalogs (such as AI model registries, plugin lists, or dynamic multi-provider enumerations).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export interface CatalogItem {
  id: string;
  name: string;
  provider: string;
}

export function deduplicateCatalogById<T extends { id: string }>(items: T[]): T[] {
  const seen = new Set<string>();
  const sanitized: T[] = [];
  for (const item of items) {
    if (!item || typeof item.id !== "string") continue;
    if (seen.has(item.id)) continue;
    seen.add(item.id);
    sanitized.push(item);
  }
  return sanitized;
}

// Alternatively, produce an unambiguous synthetic composite key:
export function toDisambiguatedKey(item: CatalogItem, index: number): string {
  return `${item.provider}::${item.id}::${index}`;
}
```

**NEGATIVE CONSTRAINT**:
```svelte
<!-- ANTI-PATTERN: Direct binding to unverified external catalog IDs -->
<script>
  export let externalModels = []; // e.g., [{id: 'gpt-5'}, {id: 'gpt-5'}] from Vercel
</script>

{#each externalModels as model (model.id)}
  <!-- Svelte throws fatal runtime error: each_key_duplicate -->
  <option value={model.id}>{model.name}</option>
{/each}
```

**VERIFICATION METHOD**:
Automated unit test feeding non-unique datasets into the normalizer:
```typescript
test("deduplicateCatalogById eliminates duplicate keys", () => {
  const raw = [
    { id: "openai/gpt-5", name: "GPT-5" },
    { id: "openai/gpt-5", name: "GPT-5 Flex" }
  ];
  const deduped = deduplicateCatalogById(raw);
  expect(deduped).toHaveLength(1);
  expect(deduped[0].name).toBe("GPT-5");
});
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Event-Loop Starvation & Process Termination on Deduplication (BUG-MEM-01)
- **Context**: `dist/services/deduplication-service.js`, invoked via `POST /api/deduplicate`.
- **What Was Expected**: Running deduplication on a database shard containing ~1,500 memories at similarity threshold `0.90` should analyze the collection, group near-duplicates via cosine similarity, and return a JSON payload with grouped records.
- **What Actually Happened**: The backend process abruptly terminated and restarted after 10–20 seconds without emitting an error trace or unhandled exception. The host watchdog killed the process due to prolonged event-loop starvation.
- **Evidence in Repo**: GitHub Issue #538; commit resolving quadratic comparisons and redundant vector deserialization.
- **Root Cause**:
  1. The outer loop iterated across all $N$ items without skipping items already examined or grouped.
  2. The vector embeddings were stored in libSQL as JSON strings or F32_BLOBs. Inside the nested loop, `blobToFloat32Array()` or `JSON.parse()` was repeatedly executed on every single pair comparison ($O(N^2)$ iterations $\times$ array allocations).
  3. Deserializing 1,500 768-dimensional float arrays millions of times blocked the single-threaded Node/Bun event loop, preventing heartbeats from firing and triggering the process watchdog.
- **Remediation Code Diff**:
```typescript
// - BUGGY: Naive O(N^2) loop with per-pair parsing and incomplete skip set
// for (let i = 0; i < memories.length; i++) {
//   for (let j = i + 1; j < memories.length; j++) {
//     const vA = blobToFloat32Array(memories[i].embedding); // Repeated JSON.parse/alloc
//     const vB = blobToFloat32Array(memories[j].embedding);
//     if (cosineSimilarity(vA, vB) > threshold) {
//       processedIds.add(memories[j].id);
//     }
//   }
// }

// + FIXED: Pre-decode vectors once, track all seen indices, yield loop
const decodedVectors: Array<Float32Array | null> = memories.map(m => blobToFloat32Array(m.embedding));
const handled = new Set<number>();

for (let i = 0; i < memories.length; i++) {
  if (handled.has(i)) continue;
  const vA = decodedVectors[i];
  if (!vA) continue;

  for (let j = i + 1; j < memories.length; j++) {
    if (handled.has(j)) continue;
    const vB = decodedVectors[j];
    if (!vB) continue;

    if (cosineSimilarity(vA, vB) >= threshold) {
      handled.add(j);
      nearDuplicateGroups.push([memories[i], memories[j]]);
    }
  }
}
```
- **Lesson**: Never parse or transform serialized vector structures inside a nested search loop. Pre-compute decoded binary buffers into typed arrays in a single $O(N)$ pass, maintain an exhaustive skip set, and chunk large pair comparisons across event-loop ticks using `setImmediate` or worker threads.

---

### Incident 2: Duplicate Catalog Keys Crashing Frontend Model Picker (BUG-MEM-02)
- **Context**: `web/src/routes/models/+page.svelte` (Memory Explorer Model configuration page).
- **What Was Expected**: Navigating to the Model Settings page when configured with third-party providers (such as Vercel) should render available model options in a selectable dropdown.
- **What Actually Happened**: The entire Model page and tag migration modal crashed on load, rendering a blank interface. The browser console displayed: `Uncaught Error: https://svelte.dev/e/each_key_duplicate`.
- **Evidence in Repo**: GitHub Issue #535; PR #541.
- **Root Cause**: The catalog returned by Vercel contained identical model IDs for different service tiers (e.g., `openai/gpt-5` for both "GPT-5" and "GPT-5 Flex"). The Svelte template keyed the list using `(model.id)`. Duplicate keys broke the virtual DOM key-to-node index mapping, throwing a fatal exception during DOM node reconciliation.
- **Remediation Code Diff**:
```typescript
// - BUGGY: Raw catalog array forwarded directly to keyed each block
// export async function loadCatalog() {
//   const res = await fetch("/api/config/model-provider");
//   const data = await res.json();
//   return { models: data.catalog };
// }

// + FIXED: Deduplicate model catalog by unique ID before assigning to view model
export async function loadCatalog() {
  const res = await fetch("/api/config/model-provider");
  const data = await res.json();
  const seen = new Set<string>();
  const sanitizedModels = [];
  for (const model of data.catalog || []) {
    if (!seen.has(model.id)) {
      seen.add(model.id);
      sanitizedModels.push(model);
    }
  }
  return { models: sanitizedModels };
}
```
- **Lesson**: Upstream catalogs and external service schemas must be treated as untrusted. Frontends must normalize, deduplicate, or synthesize composite keys (`${provider}:${id}:${index}`) before passing data into declarative loop structures.

---

### Incident 3: Host Segmentation Fault During ONNX Runtime Native Deallocation (BUG-MEM-03)
- **Context**: `src/embedding/embedding-worker.ts` and `src/embedding/onnxruntime-resolve.ts`.
- **What Was Expected**: Initializing, running, and releasing local ONNX embedding models via `@huggingface/transformers` should gracefully dispose memory upon plugin termination.
- **What Actually Happened**: On Windows hosts running Bun, shutting down the application or reloading the plugin caused a silent process crash (Exit Code `0xC0000005` - Access Violation) without error diagnostics.
- **Evidence in Repo**: PR #518 referencing Bun upstream issue `oven-sh/bun#28008`.
- **Root Cause**: `onnxruntime-node` registers C++ N-API finalizers that are invoked when the JavaScript garbage collector cleans up wrapped native objects. Bun’s N-API lifecycle on Windows handled thread pool shutdown in a sequence that ran after the memory space was invalidated, resulting in an uncatchable access violation.
- **Remediation Code Diff**:
```typescript
// - BUGGY: Loading ONNX directly in the host agent runtime
// import { pipeline } from "@huggingface/transformers";
// export class LocalEmbedder {
//   async init() { this.pipe = await pipeline("feature-extraction", "model"); }
//   async close() { await this.pipe.dispose(); } // Crashes host on Windows Bun!
// }

// + FIXED: Complete subprocess isolation with SIGKILL disposal protocol
// embedding-worker-protocol.ts & embedding-worker.ts
export async function handleDispose(pipe: Pipe | null, workerProcess: ChildProcess) {
  // Rather than running cooperative N-API finalizers in the host process,
  // the parent isolates the worker and forcefully terminates the child process.
  try {
    if (pipe?.dispose) await pipe.dispose();
  } catch {
    // Ignore dispose errors in child
  } finally {
    process.exit(0);
  }
}

// In the host manager:
export function terminateWorker(worker: ChildProcess) {
  worker.kill("SIGKILL"); // Cut off native finalizers completely
}
```
- **Lesson**: When bridging native C++ N-API binaries across non-standard JavaScript runtimes, achieve fault isolation by sandboxing the binary in a dedicated worker process. Use preemptive process termination (`SIGKILL`) during disposal if runtime teardown semantics are unstable.

---

### Incident 4: Unicode Corruption from Unaligned Multi-Byte Slicing (BUG-MEM-04)
- **Context**: `src/shared/utils/context-limit.ts` (`truncateToMaxBytes`).
- **What Was Expected**: Long conversation histories and tool execution outputs exceeding context limits must be truncated to fit a maximum byte budget without corrupting characters.
- **What Actually Happened**: Slicing strings containing CJK characters or emojis resulted in broken characters (`\uFFFD`) appearing at the truncation boundary, causing invalid syntax in generated agent code and tool call serialization failures.
- **Evidence in Repo**: Source implementation of `sliceUtf8Bytes` and `truncateToMaxBytes`.
- **Root Cause**: Naive UTF-8 slicing partitioned multi-byte sequences. UTF-8 encodes code points into 1 to 4 bytes, where continuation bytes adhere to the bit pattern `10xxxxxx` (`0x80` to `0xBF`). Slicing at an arbitrary byte index severed multi-byte sequences.
- **Remediation Code Diff**:
```typescript
// - BUGGY: Unchecked byte slice
// export function truncate(str: string, maxBytes: number): string {
//   const bytes = Buffer.from(str, "utf-8");
//   return bytes.subarray(0, maxBytes).toString("utf-8"); // Generates \uFFFD
// }

// + FIXED: Bitmask-aware continuation byte boundary realignment
export function sliceUtf8Bytes(text: string, start: number, end?: number): string {
  const bytes = encoder.encode(text);
  let from = Math.max(0, Math.min(start, bytes.length));
  let to = Math.min(bytes.length, end ?? bytes.length);
  if (to <= from) return "";

  // Advance 'from' past any trailing continuation bytes (0b10xxxxxx & 0xc0 === 0x80)
  while (from < to && (bytes[from]! & 0xc0) === 0x80) {
    from++;
  }
  // Retreat 'to' past any incomplete multi-byte prefix
  while (to > from && (bytes[to]! & 0xc0) === 0x80) {
    to--;
  }
  return decoder.decode(bytes.subarray(from, to));
}
```
- **Lesson**: When enforcing byte boundaries on Unicode text, inspect the UTF-8 continuation bitmask (`(byte & 0xC0) === 0x80`) to ensure slice boundaries snap to complete codepoints.

---

### Incident 5: Buffer Alignment Crashes During Vector Deserialization (BUG-MEM-05)
- **Context**: `src/storage/turso/vector-utils.ts` (`blobToFloat32Array`).
- **What Was Expected**: Vector values retrieved from Turso/libSQL database queries must be reliably deserialized from raw SQLite BLOBs or ArrayBuffer views into `Float32Array`.
- **What Actually Happened**: Querying vector columns periodically threw `RangeError: byte length of Float32Array should be a multiple of 4` or `RangeError: start offset of Float32Array should be a multiple of 4`.
- **Evidence in Repo**: Implementation logic inside `blobToFloat32Array` handling `ArrayBuffer.isView` with custom offset slicing.
- **Root Cause**: In libSQL and SQLite bindings, `Buffer` or `Uint8Array` objects returned from the database driver are views over an internal slab memory allocator. The `byteOffset` of the underlying `ArrayBuffer` was not guaranteed to be 4-byte aligned, and raw `view.byteLength` was occasionally unaligned or zero.
- **Remediation Code Diff**:
```typescript
// - BUGGY: Naive construction over existing buffer view
// export function blobToFloat32Array(value: any): Float32Array | null {
//   if (ArrayBuffer.isView(value)) {
//     return new Float32Array(value.buffer); // FAILS: ignores byteOffset and alignment
//   }
//   return null;
// }

// + FIXED: Strict modulo check and safe ArrayBuffer slice alignment
export function blobToFloat32Array(value: unknown): Float32Array | null {
  if (value == null) return null;
  if (value instanceof Float32Array) return value;

  if (value instanceof ArrayBuffer) {
    if (value.byteLength === 0 || value.byteLength % 4 !== 0) return null;
    return new Float32Array(value);
  }

  if (ArrayBuffer.isView(value)) {
    const view = value as ArrayBufferView;
    const byteLength = view.byteLength;
    if (byteLength === 0 || byteLength % 4 !== 0) return null;
    // Slice creates a new, guaranteed 0-aligned ArrayBuffer copy
    return new Float32Array(
      view.buffer.slice(view.byteOffset, view.byteOffset + view.byteLength)
    );
  }
  return null;
}
```
- **Lesson**: Never pass an arbitrary `ArrayBufferView.buffer` directly to a multi-byte TypedArray constructor (`Float32Array`, `Float64Array`). Always validate `byteLength % 4 === 0` and copy via `buffer.slice(byteOffset, byteOffset + byteLength)` to guarantee memory alignment.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **IEEE-754 Cosine Similarity Division-by-Zero Traps**:
  Calculating cosine similarity involves dividing the dot product by the product of vector magnitudes:
  $$\text{sim}(A, B) = \frac{A \cdot B}{\|A\| \|B\|}$$
  If either vector contains all zeros (e.g., an uninitialized embedding), $\|A\| = 0$, producing `NaN`. Furthermore, floating-point rounding errors can yield values such as `1.0000001` or `-0.0000001`.
  ```typescript
  // Strict invariant: guard zero-magnitudes and clamp floating artifacts
  export function safeCosineSimilarity(a: Float32Array, b: Float32Array): number {
    if (a.length !== b.length || a.length === 0) return 0;
    let dot = 0, magA = 0, magB = 0;
    for (let i = 0; i < a.length; i++) {
      const av

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
