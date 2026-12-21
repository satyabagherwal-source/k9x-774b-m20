# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: aio-libs-aiohttp-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "aio-libs-aiohttp-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T12:02:44.099Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aio-libs-aiohttp-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aio-libs-aiohttp-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T12:02:44.099Z`  
> **Learning ID**: `LEARN-EVO-aio-libs-aiohttp-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 78%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from aio-libs-aiohttp-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/aio-libs-aiohttp-learnings.md`  
> **Source**: github ([https://github.com/aio-libs/aiohttp](https://github.com/aio-libs/aiohttp))  
> **Source Version**: `511f6675`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-21T12:02:00.796Z  
> **Learning ID**: `learn-github-aio-libs-aiohttp`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): aio-libs/aiohttp

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core System Mission & Engineering Scope
`aiohttp` is an asynchronous HTTP client and server framework written for Python's `asyncio` ecosystem, underpinned by dual-engine acceleration (pure Python reference implementations alongside compiled C/Cython speedups). It solves the problem of high-concurrency, low-latency asynchronous I/O across HTTP/1.0, HTTP/1.1, WebSocket (RFC 6455), multipart streaming, and chunked encoding pipelines without blocking the single-threaded OS event loop.

### 1.2 Boundary Decomposition & Subsystem Topography
The system isolates responsibility into clearly delineated operational tiers:
- **Transport & Protocol Driver (`aiohttp/base_protocol.py`, `aiohttp/web_protocol.py`)**: Subclasses `asyncio.Protocol`. Mediates raw socket transport events (`data_received`, `connection_lost`, `pause_writing`, `resume_writing`). It maintains low-water/high-water transport flow control to prevent memory bloat during massive stream ingest.
- **Parsing Tier (`aiohttp/http_parser.py`, `aiohttp/_websocket/reader_c.pyx`, `aiohttp/_websocket/reader_py.py`)**: Uses `llhttp` (C) and Cython state machines for zero-copy or minimal-copy slicing of HTTP headers and WebSocket frames. Operates in re-entrant chunk phases: `READ_HEADER`, `READ_PAYLOAD_LENGTH`, `READ_PAYLOAD_MASK`, and `READ_PAYLOAD`.
- **Payload & Stream Flow Control (`aiohttp/streams.py`, `aiohttp/_websocket/reader_py.py`)**: `StreamReader` and `WebSocketDataQueue` act as async queues coupled to transport backpressure. When queued message size exceeds `limit * 2`, the reader triggers `protocol.pause_reading()`. Unpausing is amortized: the queue must drain below `limit // 2` (low-water mark) before `protocol.resume_reading()` is invoked.
- **Decompression Subsystem (`aiohttp/compression_utils.py`)**: Manages multi-member compressed streams (gzip, deflate, zstd, brotli). Provides synchronous-to-asynchronous delegation: payloads under `MAX_SYNC_CHUNK_SIZE` (4096 bytes) decompress directly on the event loop; payloads exceeding it offload to an `Executor` pool to prevent event-loop microtask starvation.
- **Worker & Supervisor Lifecycle (`aiohttp/worker.py`)**: Implements Gunicorn worker processes (`GunicornWebWorker`, `GunicornUVLoopWebWorker`). It decouples master fork initialization from async loop startup (`init_process` creates a new loop post-fork; `run()` holds `self.booted = False` until `SockSite.start()` binds), intercepting signals via loop signal handlers while neutralizing default POSIX `SIGCHLD` overrides.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Safe Arithmetic Limit Re-Balancing for Dynamic Protocol Bounds
**RULE**:
When validating an incoming data stream's combined size against a dynamically adjustable upper bound where components are represented as signed or architecture-dependent integers (e.g., C `Py_ssize_t` or signed 32/64-bit integers), you **MUST NOT** perform addition of the constituent parts prior to comparison (`A + B + C >= Limit`). You **MUST** check existing consumed buffers first (`A >= Limit`), and then evaluate incoming deltas against the remaining headroom via subtraction (`B >= Limit - A`).

**WHY**:
On 32-bit platforms or architectures where chunk lengths approach maximum addressable memory boundaries (`sys.maxsize`, `2**31 - 1`), computing `frame_len + unread_bytes + len(partial)` can overflow the underlying integer type into negative numbers or trigger an arithmetic overflow exception before the threshold guard runs. Re-balancing the equation to `incoming >= limit - consumed` mathematically eliminates overflow and underflow vulnerabilities.

**WHEN TO APPLY**:
Apply in any transport-level framing reader (WebSockets, HTTP/2 frames, gRPC, custom binary protocols) where limits can be mutated mid-stream or mid-frame while previous fragments remain buffered in memory.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
def set_max_msg_size(self, max_msg_size: int) -> None:
    self._max_msg_size = max_msg_size
    if not max_msg_size or self._exc is not None:
        return

    # Invariant Guard 1: Validate buffered segments independently
    consumed = len(self._partial)
    if consumed >= self._max_msg_size:
        self._set_msg_size_error(consumed)
        return

    # Invariant Guard 2: If inside an in-flight frame, calculate remaining headroom
    # Prevents integer overflow: incoming >= (Limit - Consumed)
    if self._state in {READ_PAYLOAD_MASK, READ_PAYLOAD} and self._frame_opcode in {
        OP_CODE_TEXT,
        OP_CODE_BINARY,
        OP_CODE_CONTINUATION,
    }:
        incoming = self._frame_payload_len + self._payload_bytes_to_read
        if incoming >= (self._max_msg_size - consumed):
            self._set_msg_size_error(incoming + consumed)
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL DEFECT: Addition can exceed INT_MAX / Py_ssize_t Max or overflow
# on 32-bit systems, causing bypass or unexpected crashes.
def set_max_msg_size_flawed(self, max_msg_size: int) -> None:
    self._max_msg_size = max_msg_size
    # DANGEROUS: frame_payload_len + payload_bytes_to_read + len(_partial)
    # wraps to negative or crashes when frame_payload_len is sys.maxsize
    msg_size = self._frame_payload_len + self._payload_bytes_to_read + len(self._partial)
    if msg_size >= self._max_msg_size:
        self._set_msg_size_error(msg_size)
```

**VERIFICATION METHOD**:
Inject a frame header advertising `sys.maxsize` payload length following a non-empty partial buffer. Verify that an immediate `MESSAGE_TOO_BIG` error is raised without arithmetic overflow, integer truncation, or memory allocation:
```python
def test_overflow_protection(parser, queue):
    parser._feed_data(build_frame(b"a", WSMsgType.TEXT, is_fin=False))
    # Send frame header claiming sys.maxsize continuation bytes
    parser._feed_data(PACK_LEN3(0x80 | WSMsgType.CONTINUATION, 127, sys.maxsize))
    parser.set_max_msg_size(256)
    exc = queue.exception()
    assert isinstance(exc, WebSocketError)
    assert exc.code == WSCloseCode.MESSAGE_TOO_BIG
```

---

### 2. Credit-Exhaustion Protection for Segmented/Multi-Member Decompression
**RULE**:
When decompressing unbounded streams that support concatenated independent archive members or frames (e.g., concatenated gzip/deflate, multi-frame zstandard RFC 8878), the decompressor **MUST** implement a cost-credit amortization system that bounds the minimum byte size per member, and it **MUST** process trailing unused bytes using a progressively doubling window rather than re-slicing entire buffer remnants on every boundary.

**WHY**:
Malicious compressed streams can concatenate thousands of tiny 20-to-30 byte valid compression members ("gzip bombs" / "member bombs"). Because each boundary transitions `eof=True`, creates a brand new decompressor instance, and copies trailing data into `unused_data`, feeding the whole remaining buffer into each fresh instance causes $O(N^2)$ quadratic memory copying and CPU exhaustion.

**WHEN TO APPLY**:
Any stream decompression pipeline supporting multi-member gzip/deflate or multi-frame zstd decoding over non-trusted client connections.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
class ConcatDecompressionHandler:
    MEMBER_WINDOW_MIN = 64
    MEMBER_WINDOW_MAX = 65536
    MEMBER_COST = 32
    MAX_DECOMPRESS_MEMBERS = 1024
    MAX_MEMBER_CREDIT = MAX_DECOMPRESS_MEMBERS * MEMBER_COST

    def __init__(self):
        self._member_credit = self.MAX_MEMBER_CREDIT
        self._member_input: int | None = None
        self._decompressor = self._new_decompressor()

    def _start_member(self, unread_bytes: int) -> None:
        credit = self.MAX_MEMBER_CREDIT
        if self._member_input is not None:
            # Credit back actual payload consumed by previous member
            credit = min(credit, self._member_credit + self._member_input - unread_bytes)
        credit -= self.MEMBER_COST
        if credit < 0:
            raise TooManyMembersError("Compressed stream has too many small members")
        self._member_credit = credit
        self._member_input = unread_bytes
        self._decompressor = self._new_decompressor()

    def decompress_members(self, remaining: memoryview, max_length: int) -> bytes:
        pos = 0
        window = self.MEMBER_WINDOW_MIN
        parts = []
        while pos < len(remaining):
            if self._decompressor.eof:
                self._start_member(len(remaining) - pos)
                window = self.MEMBER_WINDOW_MIN  # Reset window on member transition
            end = min(pos + window, len(remaining))
            chunk = self._decompressor.decompress(remaining[pos:end])
            if chunk:
                parts.append(chunk)
            pos = end
            window = min(window * 2, self.MEMBER_WINDOW_MAX)
        return b"".join(parts)
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL SECURITY FLAW: $O(N^2)$ quadratic copying and unconstrained member allocation
def decompress_members_naive(decompressor, raw_bytes):
    while raw_bytes:
        chunk = decompressor.decompress(raw_bytes)
        if decompressor.eof:
            # Passing raw_bytes directly copies entire tail buffer repeatedly
            raw_bytes = decompressor.unused_data
            decompressor = zlib.decompressobj()  # Unbounded instance creation
```

**VERIFICATION METHOD**:
Synthesize a payload containing 2,000 concatenated valid 10-byte gzip streams. Assert that decompression halts with `TooManyMembersError` well before allocating 2,000 internal decompressors or quadratic CPU spikes.

---

### 3. Protocol Factory Tear-Down Decoupling in Cooperative Event Loops
**RULE**:
In event-loop protocol drivers managing concurrent request processing tasks, callbacks executing state cleanup during disconnection (`connection_lost`) **MUST NOT** mutate factory callables or dependency references to `None` if an in-flight consumer task can wake in the same event-loop tick. The consumer loop **MUST** verify connection validity immediately after awaiting an internal waiter queue before accessing any teardown-sensitive dependencies.

**WHY**:
In Python `asyncio` (and similar cooperative loops), `transport.data_received()` appends an item to a queue and marks a waiter future as resolved. If the remote peer drops connection immediately after, `connection_lost()` is scheduled and can execute in the *exact same loop iteration* before the worker task resumes from `await waiter`. If `connection_lost()` eagerly sets `self._request_factory = None`, the worker task wakes, pops the pending message, calls `self._request_factory(...)`, and crashes with `TypeError: 'NoneType' object is not callable`, logging unhandled exceptions.

**WHEN TO APPLY**:
Any event-loop protocol implementation maintaining an independent worker task that pulls parsed messages from a protocol buffer via futures.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
async def start(self) -> None:
    while not self._force_close:
        while not self._messages:
            if self._force_close:
                return
            await self._waiter  # Woken by data_received or connection_lost

        # Invariant Guard: connection_lost may have executed while we awaited
        if self._force_close or self._request_factory is None:
            return

        message = self._messages.popleft()
        # Safe execution: factory guaranteed callable
        request = self._request_factory(message)
        await self.handle_request(request)
```

**NEGATIVE CONSTRAINT**:
```python
# RACE DEFECT: Only checking force_close at top of while loop
async def start_defective(self) -> None:
    while not self._force_close:
        if not self._messages:
            await self._waiter
        # If connection_lost ran during await, _force_close is True
        # and _request_factory is None, but code proceeds to call it!
        message = self._messages.popleft()
        request = self._request_factory(message)  # CRASH: TypeError
```

**VERIFICATION METHOD**:
Mock an asyncio transport that queues a complete request in `data_received()`, immediately triggers `connection_lost()`, and then allows the event loop to yield to the running request task. Assert that the request task cleanly terminates without throwing `TypeError`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Mid-Frame WebSocket Limit Integer Underflow/Overflow (BUG-AIOHTTP-01)
- **Context**: `aiohttp/_websocket/reader_py.py` and `reader_c.pyx` within the WebSocket framing parser.
- **What Was Expected**: Calling `WebSocketResponse.set_max_msg_size(new_limit)` dynamically during reception of a multi-fragment or continuation WebSocket frame should abort the connection with `WSCloseCode.MESSAGE_TOO_BIG` if the accumulated frame size exceeds the new limit.
- **What Actually Happened**: When receiving a continuation frame advertising a payload length of `sys.maxsize`, calling `set_max_msg_size` computed `self._frame_payload_len + self._payload_bytes_to_read + len(self._partial)`. In Cython or on 32-bit platforms, this addition overflowed `Py_ssize_t`, wrapping the sum to negative values or causing an unhandled arithmetic exception, bypassing the size limit.
- **Evidence in Repo**: Commit `e7bcb615`, PR `#14837`, files `aiohttp/_websocket/reader_py.py`, `tests/test_websocket_parser.py`.
- **Root Cause**: Unsafe left-hand addition of two untrusted integer parameters without verifying if their sum exceeds the representation bounds of `Py_ssize_t` or integer registers.
- **Remediation Code Diff**:
```python
<<<<
-        msg_size = (
-            self._frame_payload_len + self._payload_bytes_to_read + len(self._partial)
-        )
-        self._check_msg_size(msg_size)
====
+        # The frame length fits in Py_ssize_t, but adding earlier fragments
+        # can overflow. Check them first to avoid unsigned underflow on 32-bit.
+        if len(self._partial) >= self._max_msg_size or (
+            self._frame_payload_len + self._payload_bytes_to_read
+            >= self._max_msg_size - len(self._partial)
+        ):
+            self._set_msg_size_error(
+                self._frame_payload_len
+                + int(self._payload_bytes_to_read)
+                + len(self._partial)
+            )
>>>>
```
- **Lesson**: Never sum components of an untrusted incoming length check before comparing to a threshold; always subtract safe buffered quantities from the limit to test incoming deltas.

---

### Incident 2: TOCTOU Protocol Factory Nullification in Concurrent `connection_lost` (BUG-AIOHTTP-02)
- **Context**: `aiohttp/web_protocol.py` inside `RequestHandler.start()` loop.
- **What Was Expected**: When a connection is severed, the connection task terminates without logging unhandled exceptions.
- **What Actually Happened**: `Task exception was never retrieved ... TypeError: 'NoneType' object is not callable` logged to server standard error. `RequestHandler.start()` was awaiting `self._waiter`. `data_received()` added a message and resolved the waiter. In the same tick, `connection_lost()` ran, setting `self._request_factory = None`. `start()` resumed, bypassed the loop boundary check, popped the message, and tried invoking `self._request_factory()`.
- **Evidence in Repo**: Issue `#14000`, file `aiohttp/web_protocol.py`.
- **Root Cause**: Asymmetric teardown timing. A state boolean (`_force_close`) was checked only at the loop header rather than immediately after yielding execution to the event loop via `await self._waiter`.
- **Remediation Code Diff**:
```python
<<<<
         while not self._force_close:
             while not self._messages:
                 await self._waiter
             message = self._messages.popleft()
             request = self._request_factory(message)
====
         while not self._force_close:
             while not self._messages:
                 await self._waiter
                 if self._force_close:
                     return
             if self._request_factory is None:
                 return
             message = self._messages.popleft()
             request = self._request_factory(message)
>>>>
```
- **Lesson**: Any mutable callback reference cleared in a transport callback (`connection_lost`) must be verified for non-nullness immediately following any point where the coroutine yielded control to the event loop.

---

### Incident 3: Outgoing WebSocket Control Frame Protocol Violation & Close Code Validation (BUG-AIOHTTP-03)
- **Context**: `aiohttp/_websocket/writer.py`, `helpers.py`, `client_ws.py`, `web_ws.py`.
- **What Was Expected**: Conformance with RFC 6455 §5.5 (control frame payloads must not exceed 125 bytes; close status codes take 2 bytes, leaving max 123 bytes for close reason; close codes must be RFC-compliant).
- **What Actually Happened**: Malformed outgoing frames or invalid close codes (such as `code=999` or payloads > 125 bytes) were silently framed and transmitted to the remote peer, causing the remote endpoint to crash or drop connection with a `PROTOCOL_ERROR`. Furthermore, running strict validations on every production write frame degraded throughput.
- **Evidence in Repo**: Commit `55a2b770`, PR `#14876`, Issue `#14167`.
- **Root Cause**: Absence of outgoing control frame payload size and close code checks. Close code `1006` (`ABNORMAL_CLOSURE`) was not filtered from allowed application close codes.
- **Remediation Code Diff**:
```python
<<<<
 def validate_close_args(code: int, message: bytes | str) -> None:
-    pass
====
+# ABNORMAL_CLOSURE is used internally, should never be accepted from a client.
+ALLOWED_CLOSE_CODES = {int(i) for i in WSCloseCode} - {
+    int(WSCloseCode.ABNORMAL_CLOSURE)
+}
+
+def validate_close_args(code: int, message: bytes | str) -> None:
+    """Validate a close frame before starting the closing handshake."""
+    if isinstance(message, str):
+        message = message.encode("utf-8")
+    if len(message) > 123:
+        raise ValueError("Close reason cannot be larger than 123 bytes")
+    try:
+        validate_close(code, message)
+    except WebSocketError as exc:
+        raise ValueError(str(exc)) from exc
>>>>
```
- **Lesson**: Differentiate protocol validation costs: gate structural frame constraint checks behind a `DEBUG` runtime flag in hot write paths so development environments fail fast without penalizing production I/O loops.

---

### Incident 4: Quadratic Memory Blowup in Concatenated Decompression Streams (BUG-AIOHTTP-04)
- **Context**: `aiohttp/compression_utils.py` in `ConcatDecompressionHandler`.
- **What Was Expected**: Decompressing streams with multi-member gzip/deflate archives should run in linear $O(N)$ time and memory relative to input length.
- **What Actually Happened**: An attacker sending an HTTP payload with thousands of miniature gzip members caused Python's `zlib.decompressobj` to terminate each member, leaving the remainder of the buffer in `unused_data`. The handler re-fed the entire unconsumed tail back into each subsequent decompressor, creating an $O(N^2)$ data-copying loop and allocating thousands of decompressor C structs.
- **Evidence in Repo**: Source implementation of `ConcatDecompressionHandler`, `MEMBER_WINDOW_MIN`, `MEMBER_COST`, and `MAX_MEMBER_CREDIT`.
- **Root Cause**: Feeding the entire tail of `unused_data` into newly instantiated decompressors at member boundaries, compounded by lack of accounting for the allocation overhead of member transitions.
- **Remediation Code Diff**:
```python
<<<<
-        # Naive approach feeds all remaining data directly
-        while self._decompressor.unused_data:
-            self._decompressor = self._new_decompressor()
-            res.append(self._decompressor.decompress(self._decompressor.unused_data))
====
+        # Exponential windowing + member credit amortization
+        window = MEMBER_WINDOW_MIN
+        while pos < len(remaining):
+            if self._decompressor.eof:
+                self._start_member(len(remaining) - pos)
+                window = MEMBER_WINDOW_MIN
+            end = min(pos + window, len(remaining))
+            chunk = self._decompressor.decompress(remaining[pos:end], budget)
+            pos = end
+            window = min(window * 2, MEMBER_WINDOW_MAX)
>>>>
```
- **Lesson**: When bridging streaming protocols across member boundaries, clamp the feed window using exponential backoff (e.g. 64B up to 64KB) and debit an allocation credit against the stream to abort high-density micro-members.

---

### Incident 5: Monolithic Import Overhead Degrading CLI Tooling Startup (BUG-AIOHTTP-05)
- **Context**: `aiohttp/__init__.py`.
- **What Was Expected**: Importing `aiohttp` to use client utilities (`ClientSession`) should complete in tens of milliseconds.
- **What Actually Happened**: Importing `aiohttp` unconditionally imported `aiohttp.worker`, which imported `gunicorn`. On many environments, loading `gunicorn` dragged in heavy legacy WSGI dependencies and regex compilation, adding >100ms of CPU latency to short-lived Python scripts.
- **Evidence in Repo**: `aiohttp/__init__.py`, `__getattr__` and `__dir__` hooks.
- **Root Cause**: Eager module imports of optional integration subsystems inside top-level package namespace.
- **Remediation Code Diff**:
```python
<<<<
-from .worker import GunicornUVLoopWebWorker, GunicornWebWorker
====
+if TYPE_CHECKING:
+    from .worker import GunicornUVLoopWebWorker, GunicornWebWorker
+
+def __getattr__(name: str) -> object:
+    global GunicornUVLoopWebWorker, GunicornWebWorker
+    if name in ("GunicornUVLoopWebWorker", "GunicornWebWorker"):
+        try:
+            from .worker import GunicornUVLoopWebWorker as guv, GunicornWebWorker as gw
+        except ImportError:
+            return None
+        GunicornUVLoopWebWorker = guv
+        GunicornWebWorker = gw
+        return guv if name == "GunicornUVLoopWebWorker" else gw
+    raise AttributeError(f"module {__name__} has no attribute {name}")
>>>>
```
- **Lesson**: Leverage PEP 562 module-level `__getattr__` to defer imports of heavy server or supervisor dependencies until actual symbol dereference.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Morsel Attribute Shadowing Trap**: In Python’s `http.cookies.Morsel`, dictionary lookup maps attribute names (`path`, `domain`, `secure`), not cookie names. If a cookie key is literally named `"path"`, writing `cookie["path"]` returns the `Path` attribute instead of the cookie’s value. `aiohttp/_cookie_helpers.py` avoids this by never indexing the morsel directly; it restores state by passing raw key-value-coded tuples via `mrsl_val.__setstate__({"key": key, "value": unquoted, "coded_value": value})`.
- **Bitwise Mask Slicing vs Loop Translation**: In `aiohttp/_websocket/helpers.py`, masking bytes in pure Python without Cython is done via an LRU-cached 256x256 byte translation matrix (`_xor_table`). Instead of looping index by index (`data[i] ^= mask[i % 4]`), it uses slice step assignments:
  ```python
  data[::4] = data[::4].translate(a)
  data[1::4] = data[1::4].translate(b)
  data[2::4] = data[2::4].translate(c)
  data[3::4] = data[3::4].translate(d)
  ```
  This moves the loop from Python bytecode interpretation into C-level `bytearray.translate`.
- **Falsy 0 vs None Guard in Limits**: When setting integer message size bounds:
  ```python
  # BUG: if limit is 0 (unlimited), `if not limit:` correctly triggers,
  # but if checking valid length where 0 is legitimate:
  if max_length != self._unlimited:  # Explicit identity check vs boolean falsy
  ```
  `zlib` uses `0` to denote unlimited output length, whereas `zstd` uses `-1`. Handlers must never check `if max_length:` but explicitly compare against `self._unlimited`.

### 2. Infinite Loop & Recursion Guards
- **Garbage Collected Parser Stalling**: When the `WebSocketDataQueue` hits its high-water limit (`self._size > self._limit`), the parser is paused and parks a `weakref.ref(self)` on the queue. If a user drops the reference to the reader while the queue is full, the weak reference resolves to `None`. The drain logic explicitly detects this:
  ```python
  if (reader := self._stalled_reader()) is not None:
      reader.feed_data(b"")
  else:
      self._stalled_reader = None
      ws_logger.warning(STALLED_READER_COLLECTED)
      if self._exception is None:
          self.set_exception(RuntimeError(STALLED_READER_COLLECTED))
  ```
  This halts reader leaks and informs waiting consumers rather than leaving tasks permanently hung waiting for data.
- **Decompressor Output Drain Loop Termination**: In `ConcatDecompressionHandler`, decompressing with a fixed output budget `max_length` can produce chunks that exactly exhaust the budget. The loop termination invariant states:
  ```python
  budget = max_length - produced
  if budget <= 0:
      self._pending_unused_data = bytes(remaining[pos:])
      break
  ```
  Any unconsumed trailing bytes are stored in `_pending_unused_data` and re-injected on the next call before reading the network socket again.

### 3. UI, Client & Transport Micro-Mechanics
- **Amortized Backpressure Hysteresis (Watermarks)**: When streaming large payloads over WebSockets or HTTP chunks:
  - High-water mark: `self._limit = limit * 2`.
  

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
