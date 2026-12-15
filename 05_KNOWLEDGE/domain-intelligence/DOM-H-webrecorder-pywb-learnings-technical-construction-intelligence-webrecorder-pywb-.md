# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: webrecorder-pywb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "webrecorder-pywb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T10:14:45.051Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-webrecorder-pywb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [webrecorder-pywb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T10:14:45.051Z`  
> **Learning ID**: `LEARN-EVO-webrecorder-pywb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from webrecorder-pywb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/webrecorder-pywb-learnings.md`  
> **Source**: github ([https://github.com/webrecorder/pywb](https://github.com/webrecorder/pywb))  
> **Source Version**: `c67763d2`  
> **License**: GPL-3.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-15T10:13:33.073Z  
> **Learning ID**: `learn-github-webrecorder-pywb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): webrecorder/pywb

---

## 1. Executive Forensic Architecture & System Mechanics

`pywb` (Python Wayback) is a high-performance, deterministic web archiving replay engine, capture framework, and CDX/WARC index server. Its core mandate is to ingest standardized web archive containers (ISO 28500 WARC and legacy ARC files), index them into searchable format structures (CDX, CDXJ, and ZipNum cluster formats), and serve historic web captures to modern web browsers with absolute fidelity—re-anchoring network requests, script executions, DOM references, and temporal boundaries.

```
                          +-------------------------------------------------+
                          |           Client Browser Execution Context      |
                          |  +-------------------------------------------+  |
                          |  | Outer Frame / Controller (loadWabac.js)   |  |
                          |  +---------------------+---------------------+  |
                          |                        | postMessage (Hash/Nav) |
                          |  +---------------------v---------------------+  |
                          |  | Inner Sandbox Frame (wombat.js / workers)  |  |
                          |  | Client APIs Proxied: fetch, XHR, WS, Cache|  |
                          |  +---------------------+---------------------+  |
                          +------------------------|------------------------+
                                                   | HTTP(S) Replay Requests
                                                   v
+-----------------------------------------------------------------------------------------+
| pywb Core Gateway Engine (WSGI via Gevent / uWSGI)                                      |
|                                                                                         |
|  [RequestURIWSGIHandler] -> Preserves raw unmodified URI strings (bypassing WSGI de-esc)|
|             |                                                                           |
|             v                                                                           |
|  [UrlRewriter / ContentRewriter]                                                        |
|     +-- HTML / CSS Parser & URL Re-baser (mod tags: mp_, cs_, js_, id_)                 |
|     +-- JS / Web Worker Rewriter (JSWorkerRewriter injects wombat bootstrap)            |
|             |                                                                           |
|             v                                                                           |
|  [WARCServer & Aggregator Core]                                                         |
|     |                                                                                   |
|     +---> [FuzzyMatcher & CDXQuery Engine]                                              |
|     |        +-- Pre-filter Scan Limiter (cdx_scan_limit prevents unbounded seeks)      |
|     |        +-- SURT Canonicalizer (calc_search_range string increment bounds)         |
|     |                                                                                   |
|     +---> [Storage & Index Subsystem]                                                   |
|              +-- binsearch.py (O(log N) block search on sorted CDX, 8KiB buffer cap)    |
|              +-- ZipNum Block Reader (compressed 3000-line CDX chunk retrieval)         |
|              +-- WARC Record Streamer (zero-copy payload decoders, amf_decoder.py)       |
+-----------------------------------------------------------------------------------------+
```

### Architectural Subsystems and Decoupling Invariants

1. **WARC Record Retrieval and Binary Search Subsystem (`pywb/utils/binsearch.py`, `pywb/warcserver/index/`)**:
   Indexes are maintained as sorted, space-delimited CDX/CDXJ flat files or multi-tiered ZipNum (zindex) archives. Lookups bypass database engines in favor of binary search (`binsearch_offset` and `binsearch`), seeking fixed 8 KiB blocks directly across disk volumes.
2. **URL Canonicalization Engine (`pywb/utils/canonicalize.py`)**:
   Translates raw URLs into SURT (Sort-friendly URI Tracking) format (e.g., `http://example.com/path` becomes `com,example)/path`). Range bounds for queries (`exact`, `prefix`, `host`, `domain`) are mathematically bounded by mutating string ASCII values (e.g., incrementing the last ASCII byte: `'h'` -> `'i'`, `'/'` -> `'0'`).
3. **Stream-Level Content Rewriter Subsystem (`pywb/rewrite/`)**:
   Parses HTML, CSS, JavaScript, and WebAssembly payloads on the wire. Inserts replay prefixes (`<coll>/<timestamp><modifier>_/`) into dynamic resource locators. Modifiers dictate rewriting rules: `mp_` (HTML document replay), `cs_` (CSS context), `js_` (script context), `id_` (identity/raw payload without rewriting), and `wkrf_` (service/web worker scopes).
4. **Client-Side Virtual DOM & Sandbox Runtime (`wombat.js`, `loadWabac.js`, `wombatWorkers.js`)**:
   Executes directly in the user agent. Overrides JavaScript built-in prototypes: `window.fetch`, `XMLHttpRequest.prototype.open`, `WebSocket`, `EventSource`, `self.importScripts`, and `CacheStorage`. It captures outgoing network traffic at the runtime API layer, re-routing historical requests back into the `pywb` gateway while preserving `window.location` transparency through JavaScript `Proxy` objects.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Pre-Filter Boundary Enclosure for Sorted Index Scans
**RULE**:
When evaluating queries against sorted or indexed key-value collections that apply secondary post-filters, the query executor MUST enforce an absolute physical scan boundary (`scan_limit`) at the raw iterator ingestion layer, completely independent of the client's output limit (`limit`).

**WHY**:
If post-filtering logic discards candidates downstream (e.g., matching a URL prefix that shares 5,000,000 keys but filters on an infrequent parameter), a query with `limit=10` will force the iterator to evaluate millions of disk blocks or index lines. This triggers algorithmic denial-of-service, CPU spikes, and page cache thrashing. The iteration MUST abort when `scanned == scan_limit`, regardless of whether zero filtered results have been matched.

**WHEN TO APPLY**:
Apply to all search engines, database cursor adapters, log parsers, and CDX/LSM-tree index iterators where queries combine prefix ranges with post-retrieval predicates (e.g., regex filters, MIME matchers, fuzzy param checks).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import logging
from typing import Iterator, TypeVar, Optional, Any

T = TypeVar('T')
logger = logging.getLogger(__name__)

def bounded_index_scan(
    source_iter: Iterator[T],
    scan_limit: Optional[int],
    query_context: Any
) -> Iterator[T]:
    """
    Consumes at most `scan_limit` raw records from the underlying sorted source.
    Prevents unbounded disk seeks when downstream predicates reject most keys.
    """
    if scan_limit is None or scan_limit <= 0:
        yield from source_iter
        return

    for scanned, record in enumerate(source_iter):
        if scanned >= scan_limit:
            logger.warning(
                "Scan aborted at safety boundary: limit=%d, ctx=%s",
                scan_limit,
                query_context
            )
            return
        yield record
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Post-filter limit without pre-filter scan cap
def unsafe_query(index_iter, filter_fn, client_limit=100):
    matched = []
    # If filter_fn returns False for 2 million records, the loop keeps running,
    # holding the connection open and blocking worker greenlets/threads!
    for record in index_iter:
        if filter_fn(record):
            matched.append(record)
            if len(matched) >= client_limit:
                break
    return matched
```

**VERIFICATION METHOD**:
Inject a mock source containing $N$ records ($N = 100,000$) where zero items satisfy the post-filter condition. Execute a query with `scan_limit = 50`. Assert via spy/mock that the source iterator advances exactly $50 + 1$ times and returns an empty set in $<5\text{ ms}$.

---

### 2. Character-Set Normalization Invariant for Metadata-Driven Stream Decoders
**RULE**:
All character set identifiers extracted from untrusted or user-controlled content streams (e.g., HTTP `Content-Type`, HTML `<meta charset="...">`, XML declarations) MUST be stripped of whitespace, lowercased, and mapped through a canonical encoding registry BEFORE initializing any text decoder or parser.

**WHY**:
Encodings in metadata are case-insensitive by standard (`UTF-8`, `utf-8`, `Utf-8`). If an exact string match is attempted against lowercase dispatch tables (e.g., checking `if charset == 'utf-8':`), non-canonical inputs fall through to fallback encodings (e.g., `ISO-8859-1` or `latin-1`). This causes double-encoding corruption during string re-serialization, breaking non-ASCII resource links, CSS asset paths, and DOM text nodes.

**WHEN TO APPLY**:
Apply in all network proxy filters, content-rewriting middleboxes, web scraping parsers, and web gateways that decode bytes to strings for dynamic transformation and re-encode back to the network.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import codecs
import re

CHARSET_REGEX = re.compile(
    rb'<meta[^>]+charset=[\'"]?([a-zA-Z0-9_-]+)[\'"]?', 
    re.IGNORECASE
)

def extract_and_normalize_charset(raw_buffer: bytes) -> str:
    """
    Extracts charset declaration and normalizes to standard lowercase codec name.
    Guarantees no fall-through to default fallback due to casing or padding.
    """
    match = CHARSET_REGEX.search(raw_buffer)
    if not match:
        return 'utf-8'

    raw_charset = match.group(1).decode('ascii', errors='ignore').strip().lower()
    
    # Validate against Python's codec registry to prevent arbitrary injection
    try:
        resolved = codecs.lookup(raw_charset).name
        return resolved
    except LookupError:
        return 'utf-8'
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Direct usage of raw extracted metadata string
def unsafe_extract_charset(buff: bytes) -> str:
    m = CHARSET_REGEX.search(buff)
    if m:
        # Fails when given b'UTF-8' if subsequent checks test `if cs == "utf-8"`!
        return m.group(1).decode('ascii')
    return 'iso-8859-1'
```

**VERIFICATION METHOD**:
Execute parameterized unit tests passing byte sequences with variations: `<meta charset="UTF-8">`, `<meta charset='utf-8' >`, and `<meta charset="  Utf-8  ">`. Assert that the returned codec is uniformly `'utf-8'`.

---

### 3. Bidirectional Asymmetric Hash-State Synchronization Barrier
**RULE**:
When an outer controller window manages an inner sandboxed browsing context (iframe) displaying rewritten or historical captures, state updates for URL fragment identifiers (`#hash`) MUST be synchronized bidirectionally through an explicit last-known-value echo cancellation barrier.

**WHY**:
Setting `window.location.hash` in the parent triggers the parent's `hashchange` listener, which posts a message to the child frame. If the child updates its hash and notifies the parent, an uncontrolled, ping-pong infinite loop of `hashchange` events will saturate the browser UI thread and lock up the JS event loop unless the receiving end guards against echoing its own state.

**WHEN TO APPLY**:
Applies to any dual-frame web application, micro-frontend architecture, Web Worker state-reflection controller, or replay portal where the top window URL bar must mirror the internal navigation state of an embedded frame.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
class BidirectionalHashSynchronizer {
  constructor(iframeElement) {
    this.iframe = iframeElement;
    this.lastSynchronizedHash = window.location.hash;
    this.initListeners();
  }

  initListeners() {
    // 1. Inward Propagation: Window -> Iframe
    window.addEventListener('hashchange', () => {
      const currentOuterHash = window.location.hash;
      // Echo Barrier: Avoid cycling if this change was triggered by the iframe
      if (currentOuterHash === this.lastSynchronizedHash) {
        return;
      }
      this.lastSynchronizedHash = currentOuterHash;
      this.iframe.contentWindow.postMessage(
        { wb_type: 'outer_hashchange', hash: currentOuterHash },
        '*'
      );
    });

    // 2. Outward Propagation: Iframe -> Window
    window.addEventListener('message', (event) => {
      const data = event.data;
      if (!data || data.wb_type !== 'hashchange') {
        return;
      }
      this.lastSynchronizedHash = data.hash;
      if (window.location.hash !== data.hash) {
        // Mutate outer browser URL without triggering infinite inward loop
        window.location.hash = data.hash;
      }
    });
  }
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Naive event echo without state tracking
window.addEventListener('hashchange', () => {
  // Unconditionally posts inward on every parent hash mutation
  iframe.contentWindow.postMessage({ hash: window.location.hash }, '*');
});
window.addEventListener('message', (event) => {
  // Child notifies parent, setting parent hash, which triggers inward listener!
  window.location.hash = event.data.hash;
});
```

**VERIFICATION METHOD**:
Deploy a Playwright browser test. Inject `#initial` into the parent window. Within the iframe, programmatically execute `location.hash = '#inner1'`. Assert via `window.evaluate` that parent URL updates to `#inner1` within 100ms, and verify that the count of dispatched `hashchange` events in both frames equals exactly 1.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Double-Encoding of Non-ASCII CSS URLs Under Uppercase Meta Charset (BUG-PYWB-01)
- **Context**: `pywb/rewrite/content_rewriter.py`, method `extract_html_charset`
- **What Was Expected**: Pages declaring `<meta charset="UTF-8">` should decode the HTML stream as UTF-8, correctly parse CSS rules containing non-ASCII resource URLs (e.g., `http://example.com/š.png`), and rewrite the URL target preserving percent-encoded bytes.
- **What Actually Happened**: The extracted charset string was not normalized or lowercased. The string `'UTF-8'` failed the equality check against the known rewriter encoding table. The rewriter fell back to decoding the stream as `iso-8859-1`. The byte sequences for `š` were mis-decoded as separate latin-1 characters, and subsequent URL rewriting percent-encoded the corrupted characters into double-encoded strings (e.g., `%C5%A1` became `%C3%85%C2%A1`), resulting in 404 replay errors.
- **Evidence in Repo**: Commit `9982d330`, issue #582, PR #1106. Tests added in `pywb/rewrite/test/test_content_rewriter.py`.
- **Root Cause**: `m.group(1)` returned the raw string from the HTML buffer without `.strip().lower()`. While `Content-Type` headers had normalization, the HTML `<meta>` parser lacked it.
- **Remediation Code Diff**:
```python
--- a/pywb/rewrite/content_rewriter.py
+++ b/pywb/rewrite/content_rewriter.py
@@ -224,7 +224,7 @@ def extract_html_charset(self, buff):
         m = self.CHARSET_REGEX.search(buff)
         if m:
             charset = m.group(1)
-            charset = to_native_str(charset)
+            charset = to_native_str(charset).strip().lower()
 
         return charset
```
- **Lesson**: Parsing extraction points from heterogeneous sources (HTTP headers vs. in-band HTML meta tags) must converge on identical sanitization pipelines before dispatching to codecs.

---

### Incident 2: Denial of Service via Unbounded Index Scans During Fuzzy Matching (BUG-PYWB-02)
- **Context**: `pywb/warcserver/index/cdxops.py`, `fuzzymatcher.py`, `query.py`
- **What Was Expected**: When a client performs a fuzzy lookup on a URL prefix with millions of captures, the index scanner must terminate promptly if secondary filters match few or zero captures.
- **What Actually Happened**: ZipNum index scanning iterated through all index lines in the prefix range trying to fulfill `limit=100`. When no capture satisfied the fuzzy lookup filter, the engine scanned tens of millions of records across disk, driving CPU to 100% and exhausting greenlet workers.
- **Evidence in Repo**: Commit `c67763d2`, PR #1113. Added test suite `pywb/warcserver/index/test/test_fuzzy_scan_limit.py`.
- **Root Cause**: The CDX processing pipeline only enforced `cdx_limit` *after* applying query filters. It lacked an upstream `cdx_scan_limit` iterator wrapper to cap raw captures read from disk before filtration.
- **Remediation Code Diff**:
```python
--- a/pywb/warcserver/index/cdxops.py
+++ b/pywb/warcserver/index/cdxops.py
@@ -70,6 +70,10 @@ def cdx_to_json(cdx_iter, fields):
 
 def process_cdx(cdx_iter, query):
+    scan_limit = query.scan_limit
+    if scan_limit:
+        cdx_iter = cdx_scan_limit(cdx_iter, scan_limit, query)
+
     if query.resolve_revisits:
         cdx_iter = cdx_resolve_revisits(cdx_iter)
@@ -184,6 +188,22 @@ def cdx_limit(cdx_iter, limit):
     return (cdx for cdx, _ in zip(cdx_iter, range(limit)))
+
+def cdx_scan_limit(cdx_iter, scan_limit, query):
+    for scanned, cdx in enumerate(cdx_iter):
+        if scanned == scan_limit:
+            logger.warning('Index query stopped after reading %d captures: url=%s',
+                           scan_limit, query.url)
+            return
+        yield cdx
```
- **Lesson**: Never apply query-limiting predicates solely at the pipeline egress; enforce a maximum bounding filter at the pipeline ingress to protect the system against sparse search spaces.

---

### Incident 3: Truncation of URL Fragments in Client-Side Replay Navigation (BUG-PYWB-03)
- **Context**: `pywb/static/loadWabac.js`, `pywb/vueui/src/index.js`, `pywb/templates/frame_insert.html`
- **What Was Expected**: Navigating to an archived URL containing a hash fragment (e.g., `http://localhost:8080/coll/20260101/http://example.com/page.html#section-2`) must preserve the fragment `#section-2` in the top window and pass it to the sandboxed replay frame.
- **What Actually Happened**: Fragment identifiers are never transmitted over HTTP to the server. When pywb rendered the UI and initialized `WabacReplay`, it initialized the iframe URL with `{{ url }}`. The client-side Vue UI router and iframe bootstrap discarded `window.location.hash`, causing anchor links to fail and SPA state inside the replay context to reset to root.
- **Evidence in Repo**: Commit `d8c6d144`, PR #1107. Browser tests in `tests/browser/test_replay.py` and `tests/browser/test_ui.py`.
- **Root Cause**: Client UI transition handlers constructed URLs via string concatenation `this.prefix + snapshot.id + "/" + snapshot.url`, ignoring both `window.location.hash` and parsed client-side URL fragment state.
- **Remediation Code Diff**:
```javascript
--- a/pywb/vueui/src/index.js
+++ b/pywb/vueui/src/index.js
@@ -68,6 +68,9 @@ class CDXLoader {
     }
+    const hashIndex = url.indexOf("#");
+    this.urlHash = hashIndex >= 0 ? url.substring(hashIndex) : "";
 
     config.logoImg = this.staticPrefix + "/" + (!!this.logoUrl ? this.logoUrl : "pywb-logo-sm.png");
@@ -172,7 +175,8 @@ class CDXLoader {
   loadSnapshot(snapshot, reloadIFrame=true) {
     if (!this.isReplay) {
-      window.location.href = this.prefix + snapshot.id + "/" + snapshot.url;
+      const hash = snapshot.url.includes("#") ? "" : (this.urlHash || window.location.hash);
+      window.location.href = this.prefix + snapshot.id + "/" + snapshot.url + hash;
     } else if (window.cframe) {
```
- **Lesson**: In hybrid server/client-routed architectures, hash fragments are strictly client-resident; template-based servers cannot reconstruct them without explicit DOM-level preservation during initial bootstrap.

---

### Incident 4: Global Namespace and FHS Filesystem Pollution in Wheel Packaging (BUG-PYWB-04)
- **Context**: Packaging root: `setup.py`, `MANIFEST.in`
- **What Was Expected**: Executing `pip install pywb` should install Python packages namespaced strictly under `pywb` in the active environment's `site-packages`, without emitting root directories.
- **What Actually Happened**: `pip install pywb` deposited `sample_archive/` into `$PREFIX/sample_archive` (which resolves to `/usr/local/sample_archive` on POSIX systems), violating the Filesystem Hierarchy Standard (FHS). It also installed the internal test directory as a global, top-level `tests` package in `site-packages`, causing collisions with other Python libraries.
- **Evidence in Repo**: Issue #1029.
- **Root Cause**: `setup.py` contained unconstrained `find_packages()` or loose `data_files` directives that treated repository root testing directories and sample data as distribution targets instead of package-internal data.
- **Remediation Pattern**:
```python
# setup.py correction invariant
setup(
    name='pywb',
    packages=find_packages(exclude=['tests', 'tests.*', 'sample_archive', 'sample_archive.*']),
    package_data={
        'pywb': ['rules.yaml', 'templates/*', 'static/*']
    },
    include_package_data=True,
    # REMOVED: data_files=[('sample_archive', ...)]
)
```
- **Lesson**: Distributions must never expose test harnesses or root fixtures as installable targets; package scanners must enforce strict exclusion filters on `tests*`.

---

### Incident 5: False Error Mapping on Non-404 Archived Error Responses (BUG-PYWB-05)
- **Context**: `pywb` client-side replay proxy coordination (`client_side_replay: true`)
- **What Was Expected**: When replaying an archived HTTP 403 Forbidden, 401 Unauthorized, or 500 Internal Server Error, the replay engine should render the archived error page exactly as it appeared on the live web.
- **What Actually Happened**: The client-side replay service worker interceptor evaluated any non-2xx status code returned by the replay backend as a network failure, triggering the browser fallback page: "Live page could not be loaded", masking the archived payload.
- **Evidence in Repo**: Issue #999.
- **Root Cause**: Upstream client-side interception layer (`wabac.js` / `liveproxy.ts`) coupled HTTP transport errors with HTTP protocol status codes. An archived 403 response was treated as an infrastructure-level fetch error rather than a valid archived capture.
- **Remediation Pattern**:
```typescript
// Architectural invariant in Service Worker fetch interceptor
async function handleReplayResponse(response: Response): Promise<Response> {
  // If the archive successfully returned a record (even if status is 403 or 500),
  // it is a VALID historical document, NOT an infrastructure failure.
  if (response.headers.has('WARC-Target-URI') || response.headers.has('X-Archive-Orig-Status')) {
    return response;
  }
  if (!response.ok && response.status === 404) {
    return renderFallbackLiveProxy(response);
  }
  return response;
}
```
- **Lesson**: Replay gateways must differentiate transport-level faults (failure to reach the archive store) from application-level payloads (archived error pages captured from the origin).

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Operator Precedence and Substring Index Checks (`pywb/static/vue/vueui.js`)**:
  ```javascript
  // INVARIANT: Bitwise NOT or explicit >= 0 boundary checks
  const hashIndex = url.indexOf("#");
  this.urlHash = hashIndex >= 0 ? url.substring(hashIndex) : "";
  ```
  *Hazard*: In JavaScript, `if (url.indexOf("#"))` evaluates to `false` when `#` is at index `0` (the start of the string), because `0` is falsy. This causes URL fragments to be omitted when relative paths begin with `#`. The check MUST explicitly test `>= 0` or `!== -1`.
- **String Boolean Coercion (`pywb/utils/format.py`)**:
  ```python
  def to_bool(val):
      if not val:
          return False
      if isinstance(val, str):
          return val.lower() not in ('0', 'false', 'f', 'off')
      else:
          return bool(val)
  ```
  *Hazard*: Python evaluates `bool("False")` and `bool("0")` to `True`. When parsing query parameters or YAML configuration flags, standard Python truthiness causes inverted boolean logic. Explicit negative tuple mapping is mandatory.
- **Lexicographical End-Range Boundary Mutation (`pywb/utils/canonicalize.py`)**:
  ```python
  def inc_last_char(x):
      return x[0:-1] + chr(ord(x[-1]) + 1)
  ```
  *Hazard*: Computing binary search bounds over sorted ASCII strings requires an exclusive upper bound. `inc_last_char("com,example)/path/")` yields `"com,example)/path0"` because `ord('/')` is 47 and `ord('0')` is 48. If an implementation naively appends high bytes (like `\xff`), character collation in specific database collations (or UTF-8 multi-byte encodings) corrupts index seeking.

### 2. Infinite Loop & Recursion Guards
- **Streaming AMF Object Expansion Guard (`pywb/utils/amf_decoder.py`)**:
  ```python
  MAX_DEPTH = 256
  MAX_EXPANDED_VALUES = 100000

  def read_value(self):
      self.stream.depth += 1
      try:
          if self.stream.depth > MAX_DEPTH:
              raise AMFError('Maximum nesting depth exceeded')
          # ... reader invocation
      finally:
          self.stream.depth -= 1
  ```
  *Termination Proof*: Binary serialization formats like AMF0/AMF3 allow cyclic graph references via reference tables (`self.refs`). Without depth-tracking `try...finally` guards and absolute reference ceilings, cyclic object graphs cause infinite recursion and `RecursionError` crashes in the host Python process.
- **Binary Streaming Chunk Splitter (`pywb/static/queryWorker.js`)**:
  ```javascript
  while (true) {
    idx = offset >= chunkLen ? -1 : chunk.indexOf(newLine, offset);
    if (idx !== -1 && idx < chunkLen) {
      maybeCDXRecord = chunk.slice(lastMatch, idx + 1);
      offset = idx + 1;
      lastMatch = offset;
    } else {
      if (lastMatch < chunkLen) {
        bufferedPreviousChunk = chunk.slice(lastMatch);
      }
      break;
    }
  }
  ```
  *Proof of Invariant Termination*: In every iteration of the loop where a match occurs, `offset` advances to `idx + 1`. Because `idx >= offset`, `offset` strictly increases monotonically:
  $$\text{offset}_{k+1} \ge \text{offset}_k + 1$$
  Once `offset >= chunkLen`, `idx` evaluates to `-1`, executing the `break` branch. Buffer underrun or infinite loops on trailing partial chunks are mathematically impossible.

### 3. UI & UX Micro-Mechanics
- **Double Fetch and Memory Leak Prevention (`pywb/static/autoFetchWorker.js`)**:
  ```javascript
  var MaxRunningFetches = 15;
  var seen = {};
  var queue = [];
  var runningFetches = 0;

  function queueOrFetch(toBeFetched) {
    var url = typeof toBeFetched === 'object' ? toBeFetched.url : toBeFetched;
    if (!url || url.indexOf(DataURLPrefix) === 0 || seen[url] != null) {
      return;
    }
    seen[url] = true;
    if (runningFetches >= MaxRunningFetches) {
      queue.push(toBeFetched);
      return;
    }
    fetchURL(toBeFetched);
  }
  ```
  *Invariant*: Concurrent DOM node parsing can fire thousands of image/asset requests simultaneously. The web worker enforces a concurrency throttle ($N=15$), skips data URLs (`data:`), and utilizes a deduplication hash (`seen`). This protects the browser main thread from starvation and limits open socket pool exhaustion.
- **CSS Regex URL Extraction Trap**:
  In `pywb/static/autoFetchWorker.js`:
  ```javascript
  var STYLE_REGEX = /(url\s*\(\s*[\"\']*)([^)'\"]+)([\"\']*\

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
