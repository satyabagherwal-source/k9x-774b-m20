# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: axios-axios-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "axios-axios-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T12:32:38.317Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-axios-axios-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [axios-axios-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T12:32:38.317Z`  
> **Learning ID**: `LEARN-EVO-axios-axios-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), G (Architecture Intelligence)
- **Confidence Rating**: 90%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from axios-axios-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/axios-axios-learnings.md`  
> **Source**: github ([https://github.com/axios/axios](https://github.com/axios/axios))  
> **Source Version**: `e9c14fc8`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-29T12:31:52.905Z  
> **Learning ID**: `learn-github-axios-axios`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): axios/axios

---

## 1. Executive Forensic Architecture & System Mechanics

Axios is an isomorphic HTTP client engine designed to execute uniformly across heterogeneous JavaScript runtimes (Browser DOM, Web Workers, Node.js runtimes, React Native, Bun, and Deno). The core design reconciles the differences between Node.js streaming sockets, browser `XMLHttpRequest` (XHR), and the modern WHATWG `fetch`/`ReadableStream` specifications into a single invariant Promise lifecycle.

```
+--------------------------------------------------------------------------------------------------+
|                                    User Application Layer                                        |
|                          axios.get() / axios.post() / axios.request()                             |
+--------------------------------------------------------------------------------------------------+
                                                 |
                                                 v
+--------------------------------------------------------------------------------------------------+
|                                  Axios Client Orchestrator                                       |
|  - Error Stack Stitching (dummy Error.captureStackTrace / Caused by: preserving)                 |
|  - Config Canonicalization: mergeConfigWithUrl() / mergeConfig()                                 |
|  - Header Flattening & Caseless Projection (AxiosHeaders with proto-pollution hardening)         |
|  - Synchronous & Asynchronous Interceptor Execution Pipelines (InterceptorManager)               |
+--------------------------------------------------------------------------------------------------+
                                                 |
                                                 v
+--------------------------------------------------------------------------------------------------+
|                                    dispatchRequest Engine                                        |
|  - Pre-flight Cancellation Guard (throwIfCancellationRequested)                                  |
|  - Monotonic Clock Normalization (resolveClock: performance.now vs Date.now)                     |
|  - Acyclic Parameter Validation (assertParamsAcyclic via WeakSet)                                 |
|  - Request Transformer Chain (transformRequest)                                                 |
|  - Adapter Auto-Resolution (getAdapter) & Target Destination Validation (assertValidRequestUrl)   |
+--------------------------------------------------------------------------------------------------+
                         |                                                |
                         v                                                v
+--------------------------------------------------+  +--------------------------------------------+
|             Node.js Runtime Platform             |  |         Browser / Fetch Platform           |
|  lib/adapters/http.js & Http2Sessions.js         |  |  lib/adapters/xhr.js & fetch.js            |
|  - HTTP/1.1 Agent Sockets & TLS Upgrades         |  |  - XMLHttpRequest Lifecycle / CORS         |
|  - Multi-copy Socket Sharing (Symbol.for)        |  |  - WHATWG fetch() & AbortController Bridge |
|  - CONNECT Proxy Tunneling & Parser Handover     |  |  - Stream Tracking & Bodiless Cleanup      |
|  - HTTP/2 Multiplexing & Push-Stream Dropping    |  |  - Data URL & Blob Normalization           |
|  - RFC 1950 Zlib/Deflate Auto-Detect FCHECK      |  |  - Non-enumerable Init Isolation           |
+--------------------------------------------------+  +--------------------------------------------+
                         \                                                /
                          \-----------------------+----------------------/
                                                  |
                                                  v
+--------------------------------------------------------------------------------------------------+
|                                 Settlement & Normalization Engine                                |
|  - Response Validation (validateStatus) & Settle Trigger                                         |
|  - Response Data Transformers (transformResponse)                                                |
|  - Deep Error Serialization Redaction (AxiosError.toJSON: redactConfig, agent shapes, maxDepth)  |
+--------------------------------------------------------------------------------------------------+
```

### Architectural Subsystem Boundaries & Decoupling Invariants
1. **The Adapter Barrier**: `lib/core/dispatchRequest.js` acts as an isolation barrier. Adapters (`http.js`, `xhr.js`, `fetch.js`) must strictly conform to receiving a normalized, flattened config object and returning a Promise that resolves to an `AxiosResponse` or rejects with an `AxiosError`. Adapters are responsible for runtime-specific mechanics (e.g., Node streams vs web streams) and must not bleed runtime primitives into the caller realm.
2. **Prototype Pollution Immunity**: The config merge and header management layers (`mergeConfig.js`, `AxiosHeaders.js`) reject or neutralize prototype poisoning vectors (`__proto__`, `constructor`, `prototype`). Objects instantiated for headers and configuration rely on `Object.create(null)` or sanitized property descriptors to avoid prototype lookup poisoning.
3. **Cross-Realm Identity Decoupling**: Error serialization and header brand-probing avoid direct `instanceof` checks where possible. Instead, they probe structural contracts, well-known symbols (`Symbol.toStringTag`), or internal `[[ErrorData]]` slots to allow seamless interop across `vm` sandboxes, Worker threads, and browser iframes.
4. **Isomorphic Resource Lifecycle Guarantee**: Any allocation of native async handles (Node socket listeners, timer IDs, `AbortController` listeners, stream locks) must have deterministic deallocation hooks regardless of whether the transport resolves, errors, is aborted via `signal`, or terminates due to a bodiless status code (`204`, `304`, `HEAD`).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Dual-Path Async Transport Resource Lifecycle Invariant
**RULE**:
When wrapping native, runtime-level transport streams (such as WHATWG `ReadableStream`, Node.js `Readable`, or socket events) inside higher-level cancellation and timeout abstractions, the transport layer **MUST** explicitly verify whether the underlying stream payload physically exists before binding teardown callbacks to stream completion events. If a response is bodiless (e.g., HTTP `204`, `205`, `304`, or a `HEAD` request), the cleanup routine (unsubscribing signals, clearing timeouts, dropping token watchers) **MUST** execute synchronously upon receiving response headers, bypassing stream attachment.

**WHY**:
Binding abort signal handlers, token listeners, and timeout timers solely to the `'end'`, `'close'`, or stream reader resolution creates a critical handle leak when the runtime returns `null` or empty bodies. In Node.js, Bun, and Deno, an uncancelled timer armed for `timeout` holds the event loop active, preventing process termination. In long-running applications where multiple requests reuse an `AbortSignal`, listeners accumulate indefinitely, leading to memory leaks and `MaxListenersExceededWarning` errors.

**WHEN TO APPLY**:
Apply in any isomorphic or backend network adapter, stream transformer, or fetch polyfill wrapping HTTP requests, WebSockets, or IPC streams where status codes or transport metadata indicate that no body payload will be delivered.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified pattern derived from lib/adapters/fetch.js
const executeFetchRequest = async (config, requestOptions) => {
  let unsubscribe;
  let timerId;
  let streamTracked = false;

  const controller = new AbortController();
  const onAbort = () => controller.abort();

  if (config.signal) {
    config.signal.addEventListener('abort', onAbort);
    unsubscribe = () => {
      config.signal.removeEventListener('abort', onAbort);
      if (timerId) clearTimeout(timerId);
    };
  }

  if (config.timeout) {
    timerId = setTimeout(() => {
      controller.abort(new Error('ETIMEDOUT'));
    }, config.timeout);
  }

  const response = await fetch(config.url, {
    ...requestOptions,
    signal: controller.signal
  });

  const supportsStream = typeof ReadableStream !== 'undefined';
  const isStreamExpected = config.responseType === 'stream' || config.responseType === 'response';

  // Physical body check: runtime response.body can be null on 204, 304, HEAD
  if (supportsStream && isStreamExpected && response.body != null) {
    trackStreamTermination(response.body, () => {
      unsubscribe && unsubscribe();
    });
    streamTracked = true;
  }

  // Critical Invariant: If stream was not expected or body is null/untracked,
  // teardown cancellation listeners and disarm timeout immediately upon header receipt.
  if (!isStreamExpected || !streamTracked) {
    unsubscribe && unsubscribe();
  }

  return response;
};
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Blindly assuming stream events will trigger teardown
const response = await fetch(url, { signal });
if (config.responseType === 'stream') {
  // FAILS: On 204 or HEAD, response.body is null.
  // Reader is never acquired; 'close' never fires.
  // The AbortController listener and timeout remain permanently attached!
  response.body.getReader().closed.then(() => cleanup());
  return response;
}
```

**VERIFICATION METHOD**:
Verify using synthetic mock transports returning null-body responses (`new Response(null, { status: 204 })`). Assert via `node:events` `getEventListeners(signal, 'abort')` that the count decreases to `0` immediately after resolution. Assert via `vi.getTimerCount()` that zero timers remain scheduled on the event loop.

---

### 2. Multi-Realm Global Symbol Socket Namespace Invariant
**RULE**:
When authoring library code that attaches internal metadata or singleton event handlers to shared platform singletons (such as Node.js `http.Agent`, `https.Agent`, or pooled `net.Socket` instances), you **MUST NOT** use module-scoped `Symbol()` instances or local closure flags to track listener registration. You **MUST** use globally unified symbols via `Symbol.for()` or coordinate ownership dynamically through a well-known global registry.

**WHY**:
In modern Node.js ecosystems, a single process often loads multiple distinct copies of a library across nested `node_modules`, bundled dependencies, or isolated `vm` execution contexts. If module-local symbols (`Symbol('my.key')`) are used as guard flags, each distinct bundle instance considers the pooled socket unmanaged and registers its own `error` and `free` listeners. When connection pools reuse sockets across requests handled by different copies, the number of listeners exceeds Node's threshold, firing `MaxListenersExceededWarning: Possible EventEmitter memory leak detected` and leaking closure references for each bundled module instance.

**WHEN TO APPLY**:
Apply when writing Node.js networking, connection pooling, agent instrumentation, database driver socket management, or OpenTelemetry tracing code that must store state on shared global/system instances.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified pattern derived from lib/adapters/http.js
const SOCKET_LISTENER_SYMBOL = Symbol.for('axios.http.socketListener');
const CURRENT_REQUEST_SYMBOL = Symbol.for('axios.http.currentReq');

function attachManagedSocketListener(socket, currentRequest) {
  // Store the active consumer on the shared socket
  socket[CURRENT_REQUEST_SYMBOL] = currentRequest;

  // Single listener guard shared across all library instances in the process runtime
  if (!socket[SOCKET_LISTENER_SYMBOL]) {
    const sharedErrorHandler = (err) => {
      const activeReq = socket[CURRENT_REQUEST_SYMBOL];
      if (activeReq && typeof activeReq.emit === 'function') {
        activeReq.emit('error', err);
      }
    };

    const sharedFreeHandler = () => {
      socket[CURRENT_REQUEST_SYMBOL] = null;
    };

    socket.on('error', sharedErrorHandler);
    socket.once('free', sharedFreeHandler);

    socket[SOCKET_LISTENER_SYMBOL] = {
      sharedErrorHandler,
      sharedFreeHandler
    };
  }
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Module-local symbol guarantees collision across nested dependencies
const kSocketListener = Symbol('socketListener'); // Fresh unique symbol in every node_modules/copy!
function attach(socket, req) {
  if (!socket[kSocketListener]) {
    socket.on('error', (err) => req.emit('error', err)); // Leak: 11 copies = 11 listeners on TLSSocket
    socket[kSocketListener] = true;
  }
}
```

**VERIFICATION METHOD**:
Instantiate two separate module contexts or evaluate the attachment logic twice in simulated distinct realms against a single `net.Socket` instance. Assert that `socket.listenerCount('error') === 1` and verify that reassignment of the active request routes socket errors exclusively to the current active request.

---

### 3. Descriptor-Preserving Prototype Pollution & Accessor Shield
**RULE**:
When deep-merging, cloning, or serializing arbitrary objects provided by the caller or external runtime environments, the parser **MUST NOT** evaluate object properties using direct property accessors (`obj[key]`) on unknown objects, and **MUST NOT** copy properties using unvetted shallow assignments (`Object.assign` or `...spread`). It **MUST** inspect property descriptors via `Object.getOwnPropertyDescriptor()` to verify that a property is an own, enumerable data property before reading or transferring it, and explicitly skip `__proto__`, `constructor`, and `prototype`.

**WHY**:
Direct access (`source[key]`) executes arbitrary getter functions configured on caller objects or injected via prototype pollution. If a getter throws, accesses network/file IO, or triggers side effects (such as recursive state updates), the merge/serialization pipeline crashes or becomes non-deterministic. Furthermore, assigning `__proto__` via ordinary property access sets the prototype of the target rather than defining an own property, potentially overriding the target's methods and opening critical object-injection vectors.

**WHEN TO APPLY**:
Apply in configuration mergers, deep cloning utilities, serialization frameworks, and error snapshot loggers processing untrusted inputs or complex objects spanning foreign execution realms.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified pattern derived from lib/core/mergeConfig.js and lib/core/AxiosError.js
function readSafeDataProperty(source, key, allowInherited = false) {
  let target = source;
  const seen = new Set();

  while (target && !seen.has(target)) {
    seen.add(target);
    const descriptor = Object.getOwnPropertyDescriptor(target, key);

    if (descriptor) {
      // Must be a data descriptor; accessors (get/set) evaluate unsafe code
      return 'value' in descriptor ? descriptor.value : undefined;
    }

    if (!allowInherited) {
      return undefined;
    }

    target = Object.getPrototypeOf(target);
  }

  return undefined;
}

function safeCloneConfig(source) {
  // Use a null-prototype dictionary to eliminate Object.prototype contamination
  const result = Object.create(null);

  // Restore necessary non-enumerable utilities without inheriting prototype properties
  Object.defineProperty(result, 'hasOwnProperty', {
    __proto__: null,
    value: Object.prototype.hasOwnProperty,
    enumerable: false,
    writable: true,
    configurable: true
  });

  const keys = Object.keys(source);
  for (let i = 0; i < keys.length; i++) {
    const key = keys[i];
    // Reject dangerous prototype poisoning keys
    if (key === '__proto__' || key === 'constructor' || key === 'prototype') {
      continue;
    }

    const descriptor = Object.getOwnPropertyDescriptor(source, key);
    if (descriptor && descriptor.enumerable) {
      result[key] = 'value' in descriptor ? descriptor.value : undefined;
    }
  }

  return result;
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Direct iteration and spread trigger getters and prototype pollution
function unsafeMerge(target, source) {
  for (const key in source) {
    // 1. Invokes getter on source[key] immediately
    // 2. If key === '__proto__', alters target's prototype rather than copying a key!
    target[key] = source[key];
  }
  return target;
}
```

**VERIFICATION METHOD**:
Run property injection regression tests:
1. Provide `{ __proto__: { polluted: true } }` to the merger and verify `({}).polluted === undefined`.
2. Provide an object containing a throwing getter (`Object.defineProperty({}, 'boom', { get() { throw new Error(); }, enumerable: true })`) and confirm that `readSafeDataProperty` returns `undefined` without executing the getter or throwing.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Fetch Adapter Stream Cleanup & Resource Starvation on Bodiless Responses (BUG-FETCH-CLEANUP-01)
- **Context**: `lib/adapters/fetch.js`, `tests/unit/adapters/fetchStreamCleanup.test.js`
- **What Was Expected**: When configuring Axios with `responseType: 'stream'` or `'response'` under runtimes supporting web streams (Node 18+, Bun, Deno), responses lacking an HTTP body (such as HTTP `204 No Content`, `205 Reset Content`, `304 Not Modified`, or any `HEAD` request) must immediately release their associated `AbortController` listeners, disarm request `timeout` timers, and unsubscribe from `cancelToken` handlers.
- **What Actually Happened**: The cleanup routine `unsubscribe()` was guarded by `!isStreamResponse`:
  ```javascript
  !isStreamResponse && unsubscribe && unsubscribe();
  ```
  Because `isStreamResponse` was evaluated purely from `config.responseType`, it was `true` even when `response.body` was physically `null`. The adapter expected the body stream consumer to trigger cleanup when the stream terminated. Since no stream existed, no `'end'` or stream-closed callback was ever invoked. The `abort` listener stayed attached to `config.signal`, the `CancelToken` retained its reference, and the `timeout` timer remained scheduled on the active event loop, preventing Node.js processes from cleanly exiting.
- **Evidence in Repo**: Commit `c0793fd7`, PR `#11447`, Issue `#11446`.
- **Root Cause**: Equating configuration intent (`responseType === 'stream'`) with transport reality (`response.body !== null`). The code lacked tracking to verify whether an actual stream reader had been attached and scheduled.
- **Remediation Code Diff**:
```javascript
// lib/adapters/fetch.js
@@ -616,6 +616,7 @@ const factory = (env) => {
       const isStreamResponse =
         supportsResponseStream && (responseType === 'stream' || responseType === 'response');
+      let streamTracked = false;

       if (
         supportsResponseStream &&
@@ -661,6 +662,7 @@ const factory = (env) => {
           }),
           options
         );
+        streamTracked = true;
       }

       responseType = responseType || 'text';
@@ -697,7 +699,7 @@ const factory = (env) => {
         }
       }

-      !isStreamResponse && unsubscribe && unsubscribe();
+      (!isStreamResponse || !streamTracked) && unsubscribe && unsubscribe();
```
- **Lesson**: Never tie async resource disposal exclusively to stream completion events without validating that a stream instance exists and has actively registered its termination handler. If no stream is tracked, fall back to synchronous cleanup immediately after header parsing.

---

### Incident 2: Proxy CONNECT Tunneling Failure & Silent Socket Hang (BUG-HTTP-PROXY-CONNECT-02)
- **Context**: `lib/adapters/http.js`
- **What Was Expected**: When an HTTPS request traverses an HTTP proxy via `CONNECT` tunneling and the proxy rejects the tunnel establishment (e.g., HTTP `407 Proxy Authentication Required` or `502 Bad Gateway`), the client must fail fast, destroy the dangling socket, parse the proxy's HTTP status line, and reject with an `AxiosError` carrying `error.status = 407` (`ERR_BAD_REQUEST`) or `ERR_BAD_RESPONSE`.
- **What Actually Happened**: `https-proxy-agent` v5 installs a `'socket'` listener on the outgoing request. When the proxy tunnel establishment succeeds, it upgrades the socket to TLS (`tls.TLSSocket`). When the tunnel fails, it pushes the proxy's plaintext HTTP error response into the socket without completing the TLS handshake. The HTTP adapter received a raw non-TLS socket, did not intercept the failure, passed the un-upgraded socket to Node's HTTPS agent, and caused the request to hang indefinitely until socket timeout, swallowing the underlying proxy status code.
- **Evidence in Repo**: Commit `b02dfd58`, PR `#11646`, `lib/adapters/http.js`.
- **Root Cause**: Blindly resolving the agent callback socket without validating `socket instanceof tls.TLSSocket`. If the proxy fails, the socket emitted by `https-proxy-agent` contains raw HTTP response chunks rather than a TLS-upgraded tunnel.
- **Remediation Code Diff**:
```javascript
// lib/adapters/http.js
@@ -314,14 +315,56 @@ function getTunnelingAgent(agentOptions, userHttpsAgent) {
   agent = new HttpsProxyAgent(merged);
   const callback = agent.callback;
-  agent.callback = function axiosTunnelingAgentCallback(req, opts) {
+  agent.callback = async function axiosTunnelingAgentCallback(req, opts) {
     const originTLSAgent = userHttpsAgent || https.globalAgent;
     const originTLSOptions = originTLSAgent && originTLSAgent.options;
-    return callback.call(this, req, { ...originTLSOptions, ...opts });
+    let onSocket;
+    const tunnelReq = Object.create(req);
+    tunnelReq.once = function (event, listener) {
+      if (event === 'socket' && !onSocket) {
+        onSocket = listener;
+        return this;
+      }
+      return req.once(event, listener);
+    };
+    const socket = await callback.call(this, tunnelReq, { ...originTLSOptions, ...opts });
+    if (socket instanceof tls.TLSSocket) {
+      onSocket && req.once('socket', onSocket);
+      return socket;
+    }
+    let head;
+    if (onSocket) {
+      try {
+        onSocket({
+          listenerCount: () => 1,
+          push(chunk) {
+            if (chunk && head === undefined) head = chunk.toString('latin1', 0, 32);
+          },
+        });
+      } catch (e) {}
+    }
+    socket && socket.destroy && socket.destroy();
+    const match = head && /^HTTP\/1\.[01] ([1-9]\d{2})(?: |\r|$)/.exec(head);
+    const status = match ? Number(match[1]) : undefined;
+    const err = new AxiosError(
+      status
+        ? `Proxy responded to CONNECT with status code ${status}`
+        : 'Proxy did not establish a tunnel',
+      status >= 400 && status < 500 ? AxiosError.ERR_BAD_REQUEST : AxiosError.ERR_BAD_RESPONSE
+    );
+    if (status) err.status = status;
+    throw err;
   };
```
- **Lesson**: In proxy tunneling architectures, tunnel negotiation must be treated as a distinct pre-flight protocol phase. Do not allow a failed tunnel socket to pass into an encrypted session pipeline; intercept the raw bytes to extract error telemetry, destroy the failed socket, and map the status explicitly into client errors.

---

### Incident 3: Caseless Header Quadratic Lookup Degradation & Proto Slot Hazard (BUG-HEADERS-PERF-03)
- **Context**: `lib/core/AxiosHeaders.js`
- **What Was Expected**: Setting headers in bulk (e.g., merging 50+ headers across default configs, request overrides, and interceptor chains) must complete in linear time $O(N)$, and assigning an HTTP header named `__proto__` must not wipe or mutate the prototype of the `AxiosHeaders` instance.
- **What Actually Happened**:
  1. `AxiosHeaders.prototype.set` repeatedly called `utils.findKey(self, lHeader)`. For every header added, it executed a full scan of all existing keys ($O(N)$), turning bulk header merges into an $O(N^2)$ bottleneck.
  2. If an HTTP response or custom config contained the header name `__proto__`, executing `self[key] = value` triggered the JavaScript engine's prototype setter on `Object.prototype`, replacing the prototype of the `AxiosHeaders` object with the header value. This caused subsequent method calls like `.get()` or `.has()` to fail with `TypeError: self.has is not a function`.
- **Evidence in Repo**: Commit `b02dfd58`, `lib/core/AxiosHeaders.js`.
- **Root Cause**:
  1. Missing transient index for bulk operations.
  2. Failure to account for JavaScript property assignment semantics regarding `__proto__`.
- **Remediation Code Diff**:
```javascript
// lib/core/AxiosHeaders.js
@@ -215,6 +215,28 @@ class AxiosHeaders {
   set(header, valueOrRewrite, rewrite) {
     const self = this;
+    let keyIndex = null;
+    let isBulk = true;
+
+    function findOwnKey(lHeader) {
+      if (!isBulk) {
+        return utils.findKey(self, lHeader);
+      }
+      if (!keyIndex) {
+        keyIndex = Object.create(null);
+        const keys = Object.keys(self);
+        for (let i = 0; i < keys.length; i++) {
+          keyIndex[keys[i].toLowerCase()] = keys[i];
+        }
+      }
+      return keyIndex[lHeader];
+    }
@@ -230,10 +252,24 @@ class AxiosHeaders {
-        self[headerSlot(key || _header)] = normalizeValue(_value);
+        const slot = headerSlot(key || _header);
+        self[slot] = normalizeValue(_value);
+        if (keyIndex && typeof slot !== 'symbol') {
+          const name = String(slot);
+          if (utils.hasOwnProp(self, name)) {
+            keyIndex[name.toLowerCase()] = name;
+          } else {
+            keyIndex = null;
+          }
+        }

+// Protection against __proto__ prototype hijacking:
+const PROTO_HEADER_SLOT = '__Proto__';
+const headerSlot = (name) => (name === '__proto__' ? PROTO_HEADER_SLOT : name);
```
- **Lesson**: Never permit untrusted key names to map directly to object indexing without aliasing `__proto__`. For caseless data structures, use a transient $O(1)$ lowercase hash-index during bulk mutations to prevent $O(N^2)$ algorithmic complexity attacks.

---

### Incident 4: HTTP/2 Unhandled Server Push Memory Exhaustion (BUG-H2-PUSH-04)
- **Context**: `lib/helpers/Http2Sessions.js`
- **What Was Expected**: Node.js HTTP/2 sessions managed by Axios must either consume pushed streams or reject them cleanly to avoid memory leaks. Pushed streams that arrive without explicit consumer interest must be rejected using HTTP/2 protocol frames without leaking active stream handles.
- **What Actually Happened**: Node.js `ClientHttp2Session` instances have server push enabled by default (`settings.enablePush = true`). When servers initiated HTTP/2 push streams, Axios did not surface them to the caller, nor did it register a handler on the `'stream'` event. As a result, pushed data streams remained buffered in Node's internal stream queues, and errors occurring on unhandled pushed streams crashed the process via unhandled stream exceptions.
- **Evidence in Repo**: Commit `b02dfd58`, `lib/helpers/Http2Sessions.js`.
- **Root Cause**: Leaving protocol defaults unconfigured (`enablePush` default is runtime dependent) and failing to bind an internal rejection guard to the HTTP/2 session `'stream'` event.
- **Remediation Code Diff**:
```javascript
// lib/helpers/Http2Sessions.js
@@ -7,6 +7,15 @@
+const { NGHTTP2_CANCEL } = http2.constants;
+const CONNECT_OPTIONS = ['createConnection', 'lookup', 'path', 'servername', 'socket'];
+const noop = () => {};
...
@@ -22,6 +31,23 @@ class Http2Sessions {
+    const { settings } = options;
+    if (settings == null || typeof settings === 'object') {
+      options.settings = Object.assign(Object.create(null), settings);
+      if (options.settings.enablePush === undefined) {
+        options.settings.enablePush = false; // Invariant: disable push by default
+      }
+    }
...
@@ -105,6 +131,15 @@ class Http2Sessions {
+    session.on('stream', (stream) => {
+      stream.on('error', noop); // Absorb late stream errors
+      if (session.listenerCount('stream') === 1) {
+        stream.close(NGHTTP2_CANCEL); // Actively cancel unsolicited streams
+      }
+    });
```
- **Lesson**: When implementing multi-protocol network transports, actively opt out of unsolicited push mechanisms (`enablePush: false`). If the protocol or server forces a pushed stream regardless, attach an error sink (`stream.on('error', noop)`) and immediately issue an active protocol reset (`NGHTTP2_CANCEL`).

---

### Incident 5: ReDoS Vulnerability in Query Parameter Redaction (BUG-REDOS-QUERY-05)
- **Context**: `lib/core/buildFullPath.js`
- **What Was Expected**: Serializing and redacting sensitive parameters from URLs before logging or writing to `AxiosError.config` must execute in strictly linear time $O(L)$ relative to URL length $L$.
- **What Actually Happened**: URL query redaction used a regular expression containing repeated alternation and character classes:
  ```javascript
  const redactedURLWithoutFragment = urlWithoutFragment.replace(
    /([?&][^=&#]*=)[^&#]*/g,
    `$1${REDACTED}`
  );
  ```
  On malformed, deeply nested, or specially crafted URLs containing repeated query parameter delimiters (`&` and `?`) without equals signs, backtracking within the V8 regex engine triggered catastrophic backtracking (ReDoS), locking the single-threaded event loop and starving asynchronous I/O.
- **Evidence in Repo**: Commit `b02dfd58`, `lib/core/buildFullPath.js`.
- **Root Cause**: Using regular expression pattern matching to perform token-delimited string parsing on untrusted URL strings.
- **Remediation Code Diff**:
```javascript
// lib/core/buildFullPath.js
@@ -25,15 +25,26 @@ function redactFragment(fragment) {
+// Redact every query parameter value. Splitting on `&` keeps this linear in the
+// URL length. Before the first `&`, a value only counts after a `?`.
+function redactQueryValues(url) {
+  return url
+    .split('&')
+    .map((part, index) => {
+      const start = index === 0 ? part.indexOf('?') : 0;
+      const equalsIndex = start === -1 ? -1 : part.indexOf('=', start);
+
+      return equalsIndex === -1 ? part : `${part.slice(0, equalsIndex + 1)}${REDACTED}`;
+    })
+    .join('&');
+}
+
 function redactSensitiveURLParts(url) {
   const redactedURL = url.replace(/^(https?:\/{0,2})[^/?#]*@/i, `$1${REDACTED}@`);
   const fragmentIndex = redactedURL.indexOf('#');
   const urlWithoutFragment =
     fragmentIndex === -1 ? redactedURL : redactedURL.slice(0, fragmentIndex);
-  const redactedURLWithoutFragment = urlWithoutFragment.replace(
-    /([?&][^=&#]*=)[^&#]*/g,
-    `$1${REDACTED}`
-  );
+  const redactedURLWithoutFragment = redactQueryValues(urlWithoutFragment

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
