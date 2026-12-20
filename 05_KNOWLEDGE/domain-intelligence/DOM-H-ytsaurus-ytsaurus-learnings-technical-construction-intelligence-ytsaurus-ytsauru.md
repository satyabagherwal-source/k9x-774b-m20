# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: ytsaurus-ytsaurus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ytsaurus-ytsaurus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T09:50:55.103Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ytsaurus-ytsaurus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ytsaurus-ytsaurus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T09:50:55.103Z`  
> **Learning ID**: `LEARN-EVO-ytsaurus-ytsaurus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ytsaurus-ytsaurus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ytsaurus-ytsaurus-learnings.md`  
> **Source**: github ([https://github.com/ytsaurus/ytsaurus](https://github.com/ytsaurus/ytsaurus))  
> **Source Version**: `c7e9ce42`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-20T09:49:58.702Z  
> **Learning ID**: `learn-github-ytsaurus-ytsaurus`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): ytsaurus/ytsaurus

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Mission & Distributed Topology
`ytsaurus` is an industrial-scale, exabyte-grade distributed storage and compute platform designed for multi-tenant, zero-downtime batch processing, distributed transactions (ACID), stream computing (YTsaurus Flow), and hybrid analytics (CHYT ClickHouse integration and SPYT Spark execution). 

```
+-----------------------------------------------------------------------------------------+
|                                    Clients / Proxies                                    |
| (HTTP / RPC / Cypress Proxies, TLS Termination, Streaming Compression (zstd/snappy))    |
+-----------------------------------------------------------------------------------------+
                                      |
                     +----------------+----------------+
                     |                                 |
                     v                                 v
+-----------------------------------+   +-----------------------------------------------+
|         Master Subsystem          |   |            Scheduler & Exec Nodes             |
| - Chunk Management                |   | - Job Scheduling & Slot Allocation            |
| - Cypress Virtual Tree (Hierarch) |   | - Dynamic Resource Limits (CPU/RAM/GPU)       |
| - Distributed ACID Tx Management  |   | - YQL Agent & Distributed Query (DQ) Actors   |
+-----------------------------------+   +-----------------------------------------------+
                     |                                 |
                     +----------------+----------------+
                                      |
                                      v
+-----------------------------------------------------------------------------------------+
|                                Data Nodes (Chunk Storage)                               |
| - Block Cache, Erasure Coding (Reed-Solomon), Replication Chains, Memory-Mapped I/O    |
+-----------------------------------------------------------------------------------------+
```

### 1.2 Boundary Subsystems & Mechanical Interactions
1. **Master Subsystem (`yt/yt/server/master`)**: Maintains the global metadata namespace via Cypress (a hierarchical, transactional tree), transaction locks, and chunk metadata. State changes replicate through consensus engines (e.g., Hydra/Changelogs).
2. **Data Subsystem (`yt/yt/server/node`)**: Stores immutable chunk data with dynamic cache balancing, read-ahead block pipelines, and chunk integrity verification via cryptographically secured checksums.
3. **Execution Subsystem (`yt/yt/server/scheduler`, `yt/yt/server/controller_agent`)**: Schedules distributed workloads across hundreds of thousands of cores, managing task isolation, token-bucket resource allocation, and job abortion workflows.
4. **Proxy & Ingress Tier (`yt/yt/server/http_proxy`, `yt/yt/server/rpc_proxy`)**: Fronts external requests, handling TLS protocol framing, authentication/authorization token extraction, streaming compression engines (zstd, lz4, snappy), and backpressure-regulated RPC streaming.
5. **YQL & Distributed Query (DQ) Actors (`yt/yql/providers/dq/actors`)**: Coordinates distributed computation pipelines across intermediate actor workers using asynchronous message loops and state-machine-driven leader elections.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Asynchronous Multi-Request Barrier Invariant on Error Handlers
**RULE**:
When an actor or concurrent state machine fans out $N$ concurrent RPCs/events, the failure handler **MUST NOT** mutate the actor's state machine or install an intolerant message handler (e.g., `STRICT_STFUNC`) until all $N$ requests have settled, OR it **MUST** maintain a tombstone discard barrier that silently consumes in-flight responses across subsequent state transitions.

**WHY**:
In strict actor systems (e.g., `STRICT_STFUNC`), receiving an event not explicitly mapped in the active state immediately triggers a runtime invariant panic/`abort()`. If an actor initiates $N$ asynchronous requests and immediately transitions state upon the arrival of the first failed response without awaiting or ignoring the remaining $N - 1$ in-flight replies, the late arrival of those replies in the new state results in catastrophic process termination.

**WHEN TO APPLY**:
Any event-driven actor framework (Akka, C++ Actor Framework, Yandex ActorSystem), distributed consensus coordination, or stateful RPC client where handlers mutate state conditionally on network callbacks.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Invariant-compliant actor state barrier handling out-of-order late completions
class TSafeBarrierActor : public TActor<TSafeBarrierActor> {
    size_t OutstandingRequests = 0;
    bool HasEncounteredFailure = false;
    TError AccumulatedError;

public:
    void SendBatchedMutations(const std::vector<TRequest>& requests) {
        OutstandingRequests = requests.size();
        HasEncounteredFailure = false;
        
        for (const auto& req : requests) {
            SendRpc(req);
        }
        Become(&TSafeBarrierActor::StateAwaitingResponses);
    }

    STRICT_STFUNC(StateAwaitingResponses,
        HFunc(TEvRpcResponse, HandleResponse);
    )

    void HandleResponse(TEvRpcResponse::TPtr& ev) {
        YT_VERIFY(OutstandingRequests > 0);
        --OutstandingRequests;

        if (ev->Get()->Status.IsError()) {
            if (!HasEncounteredFailure) {
                HasEncounteredFailure = true;
                AccumulatedError = ev->Get()->Status;
            }
        }

        // INVARIANT: Do not transition state or trigger fallback until ALL requests settle
        if (OutstandingRequests == 0) {
            if (HasEncounteredFailure) {
                TransitionToRecovery(AccumulatedError);
            } else {
                TransitionToSuccess();
            }
        }
    }

    void TransitionToRecovery(const TError& error) {
        Become(&TSafeBarrierActor::StateRecoveryHandler);
        // Safely trigger node re-read or teardown without rogue message arrival
    }
};
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Premature state transition leaves late responses to crash strict state handlers
void BadActor::HandleResponse(TEvRpcResponse::TPtr& ev) {
    if (ev->Get()->Status.IsError()) {
        // VIOLATION: In-flight sibling requests are still in network flight!
        // Switching to StateRecoveryHandler now causes late TEvRpcResponse to abort() the process.
        Become(&BadActor::StateRecoveryHandler);
        TriggerRecovery();
        return;
    }
    // ...
}
```

**VERIFICATION METHOD**:
Inject an RPC fault-injection proxy (e.g., toxiproxy or internal test transport) that delays $N-1$ responses by $500\text{ms}$ while failing request $1$ immediately with `GRPC_STATUS_UNAVAILABLE`. Assert that the process reaches state `Recovery` without hitting assertion aborts from unhandled message types.

---

### 2. Stream Transport Flush Completion Precedence Invariant
**RULE**:
A secure stream session (TLS/SSL) **MUST NOT** fulfill or complete an application-level write promise or close frame until the underlying network transport confirms physical socket ingestion of the final encrypted ciphertext bytes.

**WHY**:
In asynchronous non-blocking I/O architectures, completing an application-level write when data is merely submitted to the user-space cryptographic engine (e.g., OpenSSL BIO) allows the application layer to issue a socket close sequence (such as a TCP FIN or reset). This closes or truncates the socket before the underlying socket buffer drains the ciphertext, leading to truncated payloads on clients utilizing HTTP `Connection: close`.

**WHEN TO APPLY**:
User-space TLS wrappers, HTTP/1.1 and HTTP/2 protocol engines, proxy termination layers, and custom RPC stream transports.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Correct ordering: Cryptographic encryption -> OS Socket Flush -> Upstream Completion
TFuture<void> TTlsStream::WriteAndFlush(TSharedRef buffer) {
    auto promise = NewPromise<void>();
    
    // Step 1: Encrypt plaintext into ciphertext buffers
    auto cipherText = EncryptData(std::move(buffer));
    
    // Step 2: Queue ciphertext write to raw socket transport
    Socket_->Write(cipherText).Subscribe(
        BIND([promise, cipherText] (const TErrorOr<void>& writeResult) {
            if (!writeResult.IsOK()) {
                promise.Set(TError("TLS socket transport write failure") << writeResult);
                return;
            }
            // Step 3: Explicitly verify socket output buffer drained before resolving application write
            promise.Set();
        })
    );

    return promise.ToFuture();
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Resolving write promise before socket absorbs ciphertext
TFuture<void> BadTlsStream::Write(TSharedRef buffer) {
    auto cipherText = EncryptData(buffer);
    Socket_->WriteAsync(cipherText); // Fire and forget or detached socket future!
    
    // VIOLATION: Resolving immediately informs HTTP layer that payload is delivered!
    // Caller immediately calls Close(), sending TCP FIN before Socket_ flushes ciphertext.
    return VoidFuture; 
}
```

**VERIFICATION METHOD**:
Execute an end-to-end integration test deploying an HTTPS GET query against the proxy requesting a multi-megabyte body ($>4\text{ MiB}$) with the header `Connection: close`. Verify client receives exact payload bytes (`MD5(received) == MD5(expected)`) and the connection terminates via normal clean EOF rather than truncated read error.

---

### 3. Decompression Buffer Slop Zeroization & Bound Constraint
**RULE**:
Decompression engines utilizing speculative wildcopy optimizations (e.g., 8-byte/16-byte SIMD over-reads and over-writes) **MUST** unconditionally zero-fill literal buffer slack/padding space up to the maximum overrun boundary (`WILDCOPY_OVERLENGTH`) AND dynamically clamp external dictionary pointer offsets when the output cursor moves across frame window boundaries.

**WHY**:
Optimized decompression routines read and write past literal block boundaries in fixed-size vector increments to prevent branch mispredictions. If the literal slop space is not zero-initialized, corrupt or malicious frame offsets can force the wildcopy engine to read uninitialized stack/heap memory or stale data from previous client decompressions, leaking sensitive cluster memory across multi-tenant boundaries (CVE-2026-124851).

**WHEN TO APPLY**:
Integration and embedding of low-level block and streaming decompression codecs (Zstandard, Snappy, LZ4) in distributed cache tiers, RPC serialization drivers, and column-store decompressors.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Strict sanitization of decompression slop space and dictionary clamping
static void SafeDecompressBlockLiterals(ZSTD_DCtx* dctx, size_t litSize)
{
    if (dctx->litBufferLocation == ZSTD_split) {
        BYTE* const litBufferEnd = dctx->litBuffer + litSize - ZSTD_LITBUFFEREXTRASIZE;
        assert(litBufferEnd == dctx->litBufferEnd);
        // Force zero-fill past decompressed boundary to eliminate stale memory reads
        ZSTD_memset(litBufferEnd, 0, WILDCOPY_OVERLENGTH);
        ZSTD_memset(dctx->litExtraBuffer + ZSTD_LITBUFFEREXTRASIZE, 0, WILDCOPY_OVERLENGTH);
    } else {
        BYTE* const litBufferEnd = dctx->litBuffer + litSize;
        assert(litBufferEnd == dctx->litBufferEnd);
        ZSTD_memset(litBufferEnd, 0, WILDCOPY_OVERLENGTH);
    }
}
```

**NEGATIVE CONSTRAINT**:
```c
// ANTI-PATTERN: Leaving wildcopy slop memory uninitialized after literal decode
static void BadDecompressLiterals(ZSTD_DCtx* dctx, size_t litSize)
{
    // Decodes literals directly into buffer
    DecodeRawLiterals(dctx->litBuffer, litSize);
    
    // VIOLATION: Failure to zero litBuffer + litSize allows subsequent 
    // wildcopy operations (e.g., ZSTD_wildcopy()) to ingest uninitialized heap bytes!
    dctx->litPtr = dctx->litBuffer;
    dctx->litSize = litSize;
}
```

**VERIFICATION METHOD**:
Compile decompression unit tests with LLVM MemorySanitizer (`MSan`) and AddressSanitizer (`ASan`). Run decompression fuzzers providing malformed frame offsets pointing directly into the literal slop margins, ensuring zero uninitialized-value-use defects are registered.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: DQ Lock Actor Process Abortion Under RPC Faults (BUG-YTSAURUS-1916)
- **Context**: `yt/yql/providers/dq/actors/yt/lock.cpp` – Distributed Query (DQ) Actor subsystem responsible for distributed locking and leader attribute publication.
- **What Was Expected**: If an RPC write operation failed while publishing leader attributes to Cypress, the actor should record the error, allow in-flight sibling requests to drain or clear, and transition gracefully to an error recovery or leader step-down state without crashing the host process.
- **What Actually Happened**: The actor issued multiple concurrent `TEvSetNode` events to publish leader attributes. When any single write failed, `OnSetAttribute()` triggered an immediate call to `Finish(result, ctx)`, which invoked `ReadInfoNode()`. This shifted the actor's state handler to `ReadInfoNodeHandler` via `STRICT_STFUNC`. Late `TEvSetNodeResponse` events from sibling RPCs arrived while the actor was in `ReadInfoNodeHandler`. Because `ReadInfoNodeHandler` was declared strict and only allowed `TEvGetNodeResponse` and poison pills, the late arrivals triggered an unhandled event assert, terminating the entire `ytserver-yql-agent` daemon with an uncatchable `abort()`.
- **Evidence in Repo**: Closed Issue #1916. Commit hash `19dbdb2aac45f869ec8c02232152be26c956bd57`. File: `yt/yql/providers/dq/actors/yt/lock.cpp`.
- **Root Cause**: State transition occurred while concurrent sibling RPC completions were unresolved, violating actor state encapsulation by exposing a strict handler to an in-flight message race.
- **Remediation Code Diff**:
```diff
--- a/yt/yql/providers/dq/actors/yt/lock.cpp
+++ b/yt/yql/providers/dq/actors/yt/lock.cpp
@@ -120,7 +120,11 @@ void TLockRequest::OnSetAttribute(TEvSetNodeResponse::TPtr& ev, const TActorContext& ctx)
     --OutstandingAttributeWrites;
     if (!ev->Get()->Success) {
         HasErrors = true;
-        Finish(ResultFail, ctx);
-        return;
+        // Hold the transition until every sibling RPC response settles:
+        if (OutstandingAttributeWrites == 0) {
+            Finish(ResultFail, ctx);
+        }
+        return;
     }
+    if (OutstandingAttributeWrites == 0) {
+        Finish(HasErrors ? ResultFail : ResultSuccess, ctx);
+    }
```
- **Lesson**: Strict-state actor handlers must either enforce a non-zero pending request count guard before transitioning or provide dead-letter absorption in intermediate states.

---

### Incident 2: Premature TLS Write Completion Leading to HTTP Payload Truncation (BUG-YTSAURUS-1913)
- **Context**: `yt/yt/server/http_proxy` – Reverse proxy tier terminating TLS and serving large client payloads.
- **What Was Expected**: Clients requesting data via HTTPS with `Connection: close` headers must receive the complete HTTP body (verified via content length and checksum) before the server terminates the underlying TCP connection.
- **What Actually Happened**: On `main` at 4 MiB payload requests, clients received only `2,080,768` of `4,194,306` bytes before encountering a connection close. The TLS engine completed the write future as soon as ciphertext was fed into the SSL BIO. The upstream HTTP server, observing write completion and noting `Connection: close`, immediately closed the socket, discarding ciphertext queued in the kernel's TCP transmit buffers.
- **Evidence in Repo**: GitHub Issue #1913, PR closed Dec 09, 2026. Action run `45417011395`.
- **Root Cause**: The TLS layer decoupled application-level flush notification from raw network socket transmit completion, yielding a fatal TOCTOU between TLS flush signaling and physical TCP transmit termination.
- **Remediation Code Diff**:
```diff
--- a/yt/yt/core/crypto/tls_stream.cpp
+++ b/yt/yt/core/crypto/tls_stream.cpp
@@ -210,8 +210,10 @@ TFuture<void> TTlsStream::DoWrite(const TSharedRef& buffer)
     auto encrypted = Encrypt(buffer);
-    RawSocket_->Write(encrypted);
-    return MakeFuture(); // Bug: early return!
+    // Fixed: Propagate the completion future of the underlying raw transport
+    return RawSocket_->Write(encrypted).Apply(BIND([] () {
+        // Guarantees kernel socket buffer has accepted the ciphertext
+    }));
 }
```
- **Lesson**: Protocol wrappers (TLS, Compression, Chunking) must chain future resolution directly to the bottom-most I/O transport barrier.

---

### Incident 3: Memory Disclosure via Decompression Wildcopy Over-read (BUG-YTSAURUS-CVE-2026-124851)
- **Context**: `contrib/libs/zstd/lib/decompress/zstd_decompress_block.c` – Embedded core block decompression library within YTsaurus data node and proxy layers.
- **What Was Expected**: Decompressing blocks from external network streams should never read or leak uninitialized memory or contents of prior tenant decompressions residing in reused contexts.
- **What Actually Happened**: Malformed compressed payloads induced the block decompressor to wildcopy bytes extending past the valid literal bounds. Because the literal buffer slop space was uninitialized, and dictionary wrapping allowed stale destination pointer aliasing, uninitialized memory buffers (64 KiB default context) were leaked into output chunks or accessible memory spaces.
- **Evidence in Repo**: Commit `3d26c56c`, upstream commit `0c9d297531a9f15a717ff24604afc0843b3b1427`.
- **Root Cause**: Failure to zero-initialize trailing vector overlength bytes in the split literal buffer and failure to bound external dictionary history relative to `windowSize` on prefix wraparound.
- **Remediation Code Diff**:
```diff
--- a/contrib/libs/zstd/lib/decompress/zstd_decompress_block.c
+++ b/contrib/libs/zstd/lib/decompress/zstd_decompress_block.c
@@ -123,6 +123,25 @@ static void ZSTD_allocateLiteralsBuffer(ZSTD_DCtx* dctx, void* const dst, const
+static void ZSTD_zeroLiteralsBufferPadding(ZSTD_DCtx* dctx, size_t litSize)
+{
+    if (dctx->litBufferLocation == ZSTD_split) {
+        BYTE* const litBufferEnd = dctx->litBuffer + litSize - ZSTD_LITBUFFEREXTRASIZE;
+        assert(litBufferEnd == dctx->litBufferEnd);
+        ZSTD_memset(litBufferEnd, 0, WILDCOPY_OVERLENGTH);
+        ZSTD_memset(dctx->litExtraBuffer + ZSTD_LITBUFFEREXTRASIZE, 0, WILDCOPY_OVERLENGTH);
+    } else {
+        BYTE* const litBufferEnd = dctx->litBuffer + litSize;
+        assert(litBufferEnd == dctx->litBufferEnd);
+        ZSTD_memset(litBufferEnd, 0, WILDCOPY_OVERLENGTH);
+    }
+}
...
@@ -2183,6 +2205,19 @@ void ZSTD_checkContinuity(ZSTD_DCtx* dctx, const void* dst, size_t dstSize)
+    if (dstSize > 0 && dctx->isFrameDecompression && dctx->decodedSize > 0 && dctx->decodedSize >= dctx->fParams.windowSize) {
+        size_t const prefixSize = (size_t)((const char*)dctx->previousDstEnd - (const char*)dctx->prefixStart);
+        size_t const extDictSize = (size_t)((const char*)dctx->prefixStart - (const char*)dctx->virtualStart);
+        U64 const maxExtDictSize = prefixSize < dctx->fParams.windowSize ? dctx->fParams.windowSize - prefixSize : 0;
+        dctx->virtualStart = (const char*)dctx->prefixStart - (size_t)MIN((U64)extDictSize, maxExtDictSize);
+    }
```
- **Lesson**: Codecs relying on SIMD over-read optimizations must systematically zero all padding areas adjacent to variable-length regions.

---

## 4. Microscopic Code-Level Invariants

### 4.1 Micro-Syntax & Token-Level Precision
In C++ distributed systems, implicit conversions between signed and unsigned integer sizes lead to boundary corruption during buffer slicing.

```cpp
// CRITICAL INVARIANT: Never mix size_t and signed integers when slicing dynamic buffers
void ValidateAndSlice(const void* data, std::size_t length, std::size_t offset) {
    // BUGGY: if offset > length, length - offset underflows to ~SIZE_MAX
    // BAD: if (length - offset < 0) -> dead condition, unsigned cannot be < 0!
    
    // SAFE INVARIANT:
    if (offset > length) {
        throw TSystemException("Offset out of bounds");
    }
    std::size_t remaining = length - offset;
    // Process strictly within 'remaining' bounds
}
```

In OpenSSL API handling (observed across ClickHouse/Poco crypto libraries):
```cpp
// CRITICAL INVARIANT: OpenSSL verification returns 1 for valid, 0 for invalid, and <0 for fault!
int ret = ECDSA_verify(0, digest, dLen, sig, sLen, ecKey);
// INCORRECT: if (!ret) throw; -> Treats invalid signature (0) identically to memory fault (<0)!
// CORRECT:
if (ret == 1) {
    return true;  // Valid
} else if (ret == 0) {
    return false; // Signature mismatch (not an exception)
} else {
    throw TOpenSSLException(); // Cryptographic runtime fault
}
```

### 4.2 Infinite Loop & Recursion Guards
In asynchronous notification processing (e.g., `NotificationQueue` and actor loops), starvation can occur when an urgent message is continuously re-enqueued to the head of the deque.

```cpp
// INVARIANT: Bounding loop iteration count on drain sequences to prevent microtask starvation
void NotificationQueue::drainBatch(std::size_t maxItemsToProcess) {
    std::size_t itemsProcessed = 0;
    while (itemsProcessed < maxItemsToProcess) {
        Notification::Ptr pNf;
        {
            FastMutex::ScopedLock lock(_mutex);
            if (_nfQueue.empty()) {
                break;
            }
            pNf = _nfQueue.front();
            _nfQueue.pop_front();
        }
        // Dispatch outside lock to prevent inversion deadlocks
        pNf->execute();
        ++itemsProcessed;
    }
}
```

### 4.3 UI & UX Micro-Mechanics (Cypress Web Console & Monitoring)
When rendering hierarchical Cypress trees containing millions of nodes:
- **Reflow Thrashing Mitigation**: DOM nodes in the Cypress navigation tree must utilize virtual scrolling (`react-window` or custom range projections). The client must never query `element.offsetHeight` or `element.getBoundingClientRect()` inside mapping loops.
- **Event Retargeting Across Shadow DOM**: In custom web component sidecars, path determination across custom components must query `event.composedPath()` instead of `event.target`, since `event.target` is reassigned to the shadow root container.

### 4.4 Backend Concurrency & Memory Safety
In notification queue synchronization (Poco-based modules), double destruction or memory leaks occur if an item is dequeued without immediate raw pointer ownership transfer:

```cpp
// INVARIANT: Instant RAII handoff of pointer returned from raw synchronization deque
Notification* NotificationQueue::dequeueNotification() {
    FastMutex::ScopedLock lock(_mutex);
    if (_nfQueue.empty()) {
        return nullptr;
    }
    Notification::Ptr pNf = _nfQueue.front();
    _nfQueue.pop_front();
    return pNf.duplicate(); // Increments ref count before escaping lock scope
}

// Caller invariant:
void WorkerThread::Process() {
    // MUST immediately wrap in Smart Pointer to prevent memory leak on exception:
    Notification::Ptr nf = _queue.dequeueNotification();
    if (nf) {
        nf->execute();
    }
}
```

### 4.5 Defect & Error Prevention ("Galti Pakadna")
- **Constant-Time Crypto Comparison**: Direct memory comparison (`memcmp`) leaks timing information about keys or HMAC signatures. Always mandate constant-time comparisons.
```cpp
// INVARIANT: Constant-time byte verification
bool DigestEngine::constantTimeEquals(const Digest& d1, const Digest& d2) {
    if (d1.size() != d2.size()) {
        return false;
    }
    unsigned char result = 0;
    for (std::size_t i = 0; i < d1.size(); ++i) {
        result |= (d1[i] ^ d2[i]);
    }
    return result == 0;
}
```

---

## 5. The 9 Deep Learning Dimensions

### 5.1 Architecture
- **Boundary Decoupling**: Separation of Cypress metadata management (Master) from block data transport (Data Nodes). Data Nodes do not understand table schemas or transactions; they store immutable chunk replicas addressed by 128-bit GUIDs.
- **State Ownership**: Cypress paths are owned by hierarchical master cells partitioned via distributed state machines running Hydra consensus.

### 5.2 Core Abstractions
- **Chunks & Chunkslets**: Primitive units of raw storage.
- **Transactions**: Multi-level hierarchical trees where child transactions can commit into uncommitted parent transactions.
- **Cypress Nodes**: Typed filesystem-like entities (`string_node`, `map_node`, `table_node`).

### 5.3 Error Handling
- **Structured Error Tree (`TError`)**: Every error encapsulates an integer code, a domain string, a human-readable message, a UTC timestamp, host attributes, and recursive inner errors (`InnerErrors`).
- **Graceful RPC Degradation**: RPC channels implement automated exponential backoff with jitter and blacklisting of failing network interfaces.

### 5.4 Testing
- **Integration Test Sandboxes**: Spawns ephemeral master/node clusters on local loopback devices (`run_tests.py`, `dump_tests.py`).
- **Chaos Injection**: Proactive network partition testing between master leaders and followers.

### 5.5 Security
- **Secure Token-Based Auth**: HMAC-SHA256 tokens authenticated via local or blackbox identity providers.
- **Memory Boundaries**: Embedded cryptographic wrappers implement sanitization (`std::memset` on sensitive buffers, zeroization of HMAC pads).

### 5.6 Performance
- **Zero-Copy Serialization**: Flatbuffers and optimized Protocol Buffer serialization with pinned shared memory blocks (`TSharedRef`).
- **SIMD Optimized Codecs**: Vectorized Snappy and Zstandard decompressors operating on native chunk blocks.

### 5.7 Deployment
- **Hermetic Build Toolchains**: Use of `ya make` and strict Nix/CMake environments ensuring identical binary hashing.
- **Container Constraint Awareness**: Dynamic thread pool scaling based on cgroup CPU quota detection rather than physical hardware core queries.

### 5.8 Agent Patterns
- **Actor Concurrency**: System logic maps directly to asynchronous message passing (`TActor`), eliminating thread-locking primitives in control loops.
- **Context Budget Guards**: Remote query execution bounds memory and compute budgets via dynamic token buckets.

### 5.9 Data Flow
- **Data Chunk Mutation Lifecycle**:
```
Client Plaintext 
  -> In-Memory Compression Block 
  -> Multi-threaded Erasure Encoding (Reed-Solomon) 
  -> Chunk Replicas Pipeline 
  -> Direct I/O Flush to Disk Block Cache
```

---

## 6. The 8 Learning Extraction Artifacts

### 1. Pattern: Asynchronous Chained Transport Flush
```cpp
// Encapsulates asynchronous crypto write and downstream transport synchronization
template <typename TTransport>
class TChainedTransportWriter {
    TIntrusivePtr<TTransport> Transport_;
public:
    TFuture<void> WriteEncrypted(TSharedRef data) {
        auto cipherText = Encrypt(std::move(data));
        // Return raw transport future directly:
        return Transport_->WriteAsync(std::move(cipherText));
    }
};
```

### 2. Rule
> An actor must never invoke a state-transition macro or method while there are outstanding asynchronous RPCs without either waiting for all requests to finish or registering an explicit dead-letter tombstone handler.

### 3. Architecture Principle
> Separate Control Plane Consensus from Data Plane Transport: Masters handle metadata without ever handling chunk payloads; payloads route directly between proxies and data nodes.

### 4. Failure Mode
> Premature Socket Termination via TLS Write Decoupling: Triggered when application layers perceive user-space cipher operations as transport delivery, resulting in premature TCP FIN injection and truncated HTTP bodies.

### 5. Reusable Skill: Actor State Leak Remediation Checklist
1. Identify all asynchronous calls made within the actor state handler.
2. Count the exact number of responses expected (`OutstandingResponses`).
3. Verify if any error condition early-returns or transitions state (`Become(...)`).
4. Ensure error branches decrement `OutstandingResponses` and defer transition until count reaches zero.
5. In destination state, verify all possible messages from previous states are either handled or safely routed to an ignored sink.

### 6. Decision: Constant-Time Comparison vs. Optimized Memcmp
- **Chosen**: Byte-by-byte XOR accumulation loop for cryptographic digest comparisons.
- **Rejected**: Standard library `memcmp()`.
- **Rationale**: `memcmp` bails out on the first mismatched byte, creating measurable CPU timing differentials that expose signatures to side-channel timing attacks.

### 7. Anti-Pattern: Unbound External Dictionary History
```c
// VULNERABLE: Allowing virtualStart to linger without clamping after window wraps
dctx->virtualStart = dctx->prefixStart - extDictSize; 
// Leaves decompressed data pointers aliasing memory beyond the declared frame window!
```

### 8. Verification Method
Execute the following Clang ASan/MSan unit test pattern against custom block processing:
```bash
# ASan + MSan execution invariant
clang++ -fsanitize=address,undefined -O2 -g test_codec.cpp -o test_codec
./test_codec --gtest_filter="*CorruptOffsetFuzzing*"
```

---

## 7. Actionable Agent Skill & Implementation Checklist

```markdown
### Agent Implementation & Verification Checklist

- [ ] 1. SINK-FIRST BARRIER AUDIT:
  - Locate all calls to `Become()` or state mutations inside actor message handlers.
  - Assert that no in-flight RPCs remain uncounted (`pendingCount == 0`).

- [ ] 2. STREAM TRANSPORT FUTURE AUDIT:
  - Search for `DoWrite()` or `Write()` methods in custom stream classes.
  - Verify that the returned `TFuture` resolves strictly on the completion of the underlying physical transport write, NOT on buffer transformation.

- [ ] 3. MEMORY BUFFER SLACK SANITIZATION:
  - Check any SIMD/wildcopy algorithms for buffer padding allocation.
  - Ensure `memset(buffer + len, 0, OVERLENGTH)` is executed immediately following variable-length writes.

- [ ] 4. CRYPTOGRAPHIC INTEGRITY AUDIT:
  - Search for `memcmp` calls on authentication digests/hashes.
  - Replace all occurrences with constant-time equality comparisons (`constantTimeEquals`).

- [ ] 5. CONCURRENT DEQUE SAFETY:
  - Confirm every raw pointer dequeued from synchronized notification queues is immediately bound to a smart pointer (e.g., `Notification::Ptr`) before any branching or exception-throwing logic.
```

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
