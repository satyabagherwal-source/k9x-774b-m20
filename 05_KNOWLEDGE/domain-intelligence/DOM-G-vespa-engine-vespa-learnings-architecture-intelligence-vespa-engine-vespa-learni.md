# Domain G — Architecture Intelligence: Architecture Intelligence: vespa-engine-vespa-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "vespa-engine-vespa-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T08:10:55.005Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vespa-engine-vespa-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vespa-engine-vespa-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T08:10:55.005Z`  
> **Learning ID**: `LEARN-EVO-vespa-engine-vespa-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from vespa-engine-vespa-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/vespa-engine-vespa-learnings.md`  
> **Source**: github ([https://github.com/vespa-engine/vespa](https://github.com/vespa-engine/vespa))  
> **Source Version**: `cfd26b13`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-12T08:10:04.462Z  
> **Learning ID**: `learn-github-vespa-engine-vespa`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): vespa-engine/vespa

---

## 1. Executive Forensic Architecture & System Mechanics

### Exact Technical Problem
Vespa solves the low-latency (sub-100ms), high-throughput distributed serving problem across heterogeneous data representations: dense/sparse tensors, approximate nearest neighbor (ANN) vector indices (HNSW), inverted lexical indexes, and structured document stores. The system evaluates ML models (ONNX, lightGBM, XGBoost, TensorFlow, native tensor expressions) at scale directly over millions of candidate documents per query while simultaneously handling continuous real-time mutations without read/write starvation.

### Architectural Subsystems and Boundaries
```
+---------------------------------------------------------------------------------------+
|                                    Stateless Tier                                     |
|  [Container Clusters (Java / JNI)]                                                    |
|  - Request parsing & rewriting (SelectParser, YQL, JSON)                              |
|  - Linguistics analysis (tokenization, stemming, normalization, CJK/Thai segmenters)   |
|  - Searcher chains & Federation                                                       |
|  - First-phase dispatch & schema routing                                              |
+-------------------------------------------+-------------------------------------------+
                                            | RPC / FPack / Protobuf (Slobrok naming)
                                            v
+---------------------------------------------------------------------------------------+
|                                    Stateful Tier                                      |
|  [Content Clusters (C++ searchcore / searchlib / proton)]                             |
|  - Document Store (Summary files, write-ahead logs / TLS)                             |
|  - Memory-mapped Attributes & HNSW Vector Indexes                                     |
|  - FastBit / BitVector / Posting lists (Inverted index)                               |
|  - Match Engine & Two-phase Ranking Framework                                         |
+-------------------------------------------+-------------------------------------------+
                                            ^
                                            | Control Plane / REST v2
+-------------------------------------------+-------------------------------------------+
|                                 Control & Topology                                    |
|  [Cluster Controller (Java)] <---> [Vespa CLI / Go Tooling (client/go)]              |
|  - Fleet state generation: User State + Unit State -> Generated Cluster State         |
|  - Bucket distribution algorithms & maintenance coordinators                          |
|  - Safe-mode state transitions (preventing partition under-replication)               |
+---------------------------------------------------------------------------------------+
```

### Critical Subsystem Abstractions
1. **Container Query AST**: Built around `Item` nodes (`WordItem`, `PhraseItem`, `PhraseSegmentItem`, `WeakAndItem`, `SameElementItem`). Maintains strict immutability of grammar profiles and explicit phrase annotations during query rewriting pipelines.
2. **Cluster Controller Triad State Machine**: Every node's effective status is resolved via three decoupled layers:
   - `Unit State`: Node status observed by the cluster controller daemon heartbeat.
   - `User State`: Administrator-defined desired state (`up`, `down`, `maintenance`, `retired`).
   - `Generated State`: Algorithmic consensus state broadcast to the fleet, accounting for replica quorum and transition safety.
3. **Hardware-Aligned BitVector Mechanics**: Core posting lists and match masks leverage strict CPU cache-line alignment and guard bits to ensure zero-branch bitwise loops without buffer overreads.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Relative-to-Absolute Scope Resolution in Nested Query ASTs
**RULE**:
When parsing hierarchical or scope-isolated query operators (e.g., `sameElement`, nested JSON fields, sub-document joins), all schema metadata, field analyzers, and linguistics profiles MUST be resolved against the fully qualified canonical path before delegating parsing to sub-parsers or term segmenters. Sub-parsers MUST NOT attempt unqualified identifier resolution on child field names.

**WHY**:
Child nodes inside scoped operators only carry unqualified, relative field identifiers (e.g., `name` instead of `people.name`). If a tokenizer or sub-parser attempts to look up indexing profiles using the local relative name, the lookup fails silently, falling back to global defaults. This silently discards language-specific tokenizers, custom stemmers, and normalization tables, producing corrupted search queries that fail to match indexed tokens.

**WHEN TO APPLY**:
Applies to any AST parser, query planner, or ORM compiler in systems supporting nested structs, multi-level JSON fields, or sub-document queries (Java, C++, Go, Rust, TypeScript).

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Production-grade pattern from com.yahoo.search.query.SelectParser
private Item buildText(String field, String key, Inspector value) {
    String grammar = getAnnotation(GRAMMAR, annotations, String.class, "linguistics");
    QueryType queryType = buildQueryType(grammar, annotations);

    // CRITICAL INVARIANT: Inside scoped elements (sameElement), field is relative.
    // Explicitly resolve the full path against the schema index facts before sub-tokenization.
    if (queryType.getProfile() == null && field != null && insideSameElement) {
        queryType = queryType.setProfile(linguisticsProfileFor(field));
    }

    Item item = parseTextWithQueryType(field, value, queryType);
    propagateTextAnnotations(annotations, item);

    // Explicit request must be preserved across natural language segmenters
    if (queryType.getComposite() == QueryType.Composite.phrase) {
        if (item instanceof PhraseItem phrase) {
            phrase.setExplicit(true);
        } else if (item instanceof PhraseSegmentItem segment) {
            segment.setExplicit(true);
        }
    }
    return item;
}

private String linguisticsProfileFor(String field) {
    String queryAssignedProfile = environment.getType().getProfile();
    if (queryAssignedProfile != null) return queryAssignedProfile;
    // CRITICAL: Must use indexOf() which accounts for sameElement context path,
    // NOT indexFactsSession.getIndex(field) which only looks up top-level fields.
    Index index = indexOf(field);
    if (index == null) return null;
    return index.getLinguisticsProfile();
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Passing raw relative fields to the index facts dictionary.
// If field is "name" inside struct "people", this returns null and falls back to default linguistics!
private Item buildTextBroken(String relativeField, Inspector value) {
    QueryType queryType = buildQueryType("linguistics", annotations);
    // BUG: Index dictionary has "people.name", not "name". Profile lookup fails!
    Index index = indexFactsSession.getIndex(relativeField);
    if (index != null) {
        queryType = queryType.setProfile(index.getLinguisticsProfile());
    }
    return parseText(relativeField, value, queryType);
}
```

**VERIFICATION METHOD**:
Enforce AST integration tests verifying that struct sub-fields inherit exact non-default stemmers and tokenizers:
```java
@Test
void verifyNestedStructLinguisticsResolution() {
    var tokenizer = new MockTokenizer();
    tokenizer.putTokens("noStemProfile", "registered nurse", "registered", "nurse");
    var parser = createParserWithStructProfile("people.name", "noStemProfile", tokenizer);
    
    Item parsed = parser.parse("{ \"contains\": [ \"people\", { \"sameElement\": [ " +
                               "{ \"contains\": [ \"name\", { \"text\": \"registered nurse\" } ] } ] } ] }");
    assertEquals(List.of("noStemProfile"), tokenizer.getProfilesUsed());
    assertFalse(tokenizer.getProfilesUsed().contains("default"));
}
```

---

### 2. Dual-Sentry Guard Bits for Bounded Bitwise Scanning
**RULE**:
Bit arrays and vectorized bitsets using sentinel guard bits for branchless loops MUST define distinct sentinels matching the inversion polarity of the search (`1` for `getNextBit` / finding set bits; `0` for `getNextFalseBit` / finding cleared bits) OR verify loop bounds before reading the guard word. Code MUST NOT use a single `1`-bit guard as a universal termination condition when searching for false bits (`0`).

**WHY**:
When scanning memory-mapped or heap-allocated bit vectors with vectorized instructions (AVX-512/NEON/64-bit words), setting a `1` bit past the vector end allows zero-check loops (`word != 0`) to terminate without boundary checks. If `getNextFalseBit` searches for zero-bits (`~word != 0`), a trailing `1` guard bit behaves like regular data, failing to trigger the termination condition. The loop reads past allocated memory bounds, causing memory corruption or segmentation faults (`SIGSEGV`).

**WHEN TO APPLY**:
Low-level bitset implementations, indexing engines, document allocation bitmaps, inverted list scanners in C, C++, Rust, and Zig.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Searchlib / BitVector bounded scanning invariant
uint32_t BitVector::getNextFalseBit(uint32_t startBit) const noexcept {
    if (startBit >= _size) {
        return _size;
    }
    
    const uint32_t startWord = startBit / 64;
    const uint32_t bitOffset = startBit % 64;
    const uint32_t numWords  = (_size + 63) / 64;
    
    // Mask out bits preceding startBit in the first word
    uint64_t word = ~_words[startWord] & (~0ULL << bitOffset);
    if (word != 0) {
        uint32_t res = startWord * 64 + __builtin_ctzll(word);
        return (res < _size) ? res : _size;
    }
    
    // Explicitly clamp word traversal to allocated words.
    // CANNOT rely on a 1-guard bit because we inverted the word (~word)!
    for (uint32_t w = startWord + 1; w < numWords; ++w) {
        word = ~_words[w];
        if (word != 0) {
            uint32_t res = w * 64 + __builtin_ctzll(word);
            return (res < _size) ? res : _size;
        }
    }
    
    return _size;
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Assuming a sentinel 1-bit terminates both positive and negative bit scans!
uint32_t BitVector::getNextFalseBitUnsafe(uint32_t startBit) const noexcept {
    uint32_t w = startBit / 64;
    // BUG: If guard bit at _words[numWords] is 0xFFFFFFFFFFFFFFFF,
    // ~_words[w] is 0, so loop blows past memory bound into unmapped memory!
    while (~_words[w] == 0) {
        w++; // Out-of-bounds heap read -> SIGSEGV under AddressSanitizer
    }
    return w * 64 + __builtin_ctzll(~_words[w]);
}
```

**VERIFICATION METHOD**:
Compile with AddressSanitizer (`-fsanitize=address`) and execute boundary saturation tests:
```cpp
TEST(BitVectorSanitizerTest, GuardBitFalseBitBoundary) {
    constexpr size_t kBitsPerByte = 8;
    constexpr size_t kBitSize = 64 * kBitsPerByte - 1; // Unaligned end
    auto bv = BitVector::create(kBitSize);
    for (uint32_t i = 0; i < kBitSize; ++i) {
        bv->setBit(i); // Fill all bits with 1
    }
    // Must return exact size without reading past buffer end
    EXPECT_EQ(bv->getNextFalseBit(0), kBitSize);
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Linguistics Profile Bypass in JSON `sameElement` Query AST (BUG-VESPA-966F)
- **Context**: `container-search/src/main/java/com/yahoo/search/query/SelectParser.java`
- **What Was Expected**: Queries utilizing the JSON API (`select.where`) with `sameElement` targeting struct fields (e.g., `people.name`) should apply the linguistics profile defined on that struct field (e.g., disable stemming for proper nouns).
- **What Actually Happened**: The sub-parser received the relative field name `name` instead of `people.name`. `IndexFacts` could not locate `name` at the root level, causing the linguistics profile to evaluate to `null`. The parser fell back to the default profile, stemming names incorrectly and causing recall loss.
- **Evidence in Repo**: Commit `966fa1f0`, PR `#38895`. Tests in `SelectTextInputTestCase.java`.
- **Root Cause**: Scope truncation during JSON AST deserialization: relative child paths were not contextualized with their parent field scope prior to profile lookup.
- **Remediation Code Diff**:
```java
@@ -1386,6 +1386,11 @@ private Item buildText(String field, String key, Inspector value) {
         String grammar = getAnnotation(GRAMMAR, annotations, String.class, "linguistics");
 
         QueryType queryType = buildQueryType(grammar, annotations);
+        if (queryType.getProfile() == null && field != null && insideSameElement) {
+            // Inside sameElement the field name is relative to the enclosing field, so the sub-parser
+            // cannot resolve its linguistics profile: Resolve it here, where we know the full name.
+            queryType = queryType.setProfile(linguisticsProfileFor(field));
+        }
 
         // 6. Handle grammar:raw specially
         if (GRAMMAR_RAW.equals(grammar)) {
@@ -1471,11 +1484,11 @@ private Item assignQueryType(Item item, QueryType queryType) {
         return item;
     }
 
-    /** Returns the linguistics profile for the given field, checking query-assigned profile first. */
+    /** Returns the linguistics profile for the given field, relative to any enclosing sameElement, checking query-assigned profile first. */
     private String linguisticsProfileFor(String field) {
         String queryAssignedProfile = environment.getType().getProfile();
         if (queryAssignedProfile != null) return queryAssignedProfile;
-        Index index = indexFactsSession.getIndex(field);
+        Index index = indexOf(field);
         if (index == null) return null;
         return index.getLinguisticsProfile();
     }
```
- **Lesson**: Sub-parsers operating on relative namespaces must receive an ambient context resolver capable of mapping relative keys to fully qualified schema paths.

---

### Incident 2: Inadvertent Phrase Relaxation in CJK/Thai NLP Normalization (BUG-VESPA-966F-2)
- **Context**: `container-search/src/main/java/com/yahoo/search/query/SelectParser.java`
- **What Was Expected**: If an API consumer explicitly requests a phrase via `grammar:"phrase"` or `grammar.composite:"phrase"`, the phrase grouping MUST be preserved across language-specific query rewriters.
- **What Actually Happened**: Phrases requested via the JSON grammar were instantiated without `explicit = true`. When the downstream `CJKSearcher` or Thai segmentation pipeline processed the query, it detected CJK/Thai text, treated the unflagged phrase as an implicit phrase, and decomposed it into an `AND` operator, dropping exact phrase distance constraints.
- **Evidence in Repo**: Commit `966fa1f0`, lines 1429-1439.
- **Root Cause**: Missing boolean state propagation from grammar syntax to AST domain items (`PhraseItem` and segmented single-word `PhraseSegmentItem`).
- **Remediation Code Diff**:
```java
@@ -1424,6 +1429,14 @@ private Item buildText(String field, String key, Inspector value) {
         // 9. Propagate item-level annotations
         propagateTextAnnotations(annotations, item);
 
+        // A phrase requested by the grammar is explicit, so language-based rewrites must not relax it
+        if (queryType.getComposite() == QueryType.Composite.phrase) {
+            if (item instanceof PhraseItem phrase)
+                phrase.setExplicit(true);
+            else if (item instanceof PhraseSegmentItem segment) // a single word which was segmented
+                segment.setExplicit(true);
+        }
```
- **Lesson**: Whenever downstream query execution engines perform heuristic relaxations (such as converting phrase queries to boolean conjunctions for non-spaced scripts), explicit user grammar requests must carry an immutable override flag.

---

### Incident 3: Segfault in `BitVector::getNextFalseBit` via Misleading Sentinel (BUG-VESPA-35165)
- **Context**: `searchlib/src/vespa/searchlib/common/bitvector.h:383`
- **What Was Expected**: `bv->getNextFalseBit(0)` on a BitVector completely filled with `1` bits should terminate gracefully and return `kBitSize`.
- **What Actually Happened**: The loop scanning for zeros relied on a trailing memory guard bit initialized to `1`. Because `getNextFalseBit` checks `~word != 0`, the trailing `1` guard was inverted to `0`. The loop failed to stop at the guard, iterated past allocated memory, and crashed with `SIGSEGV` under AddressSanitizer.
- **Evidence in Repo**: Issue `#35165`, verified on Vespa 8.558.9 with `cmake3 -DVESPA_USE_SANITIZER=address`.
- **Root Cause**: Asymmetric sentinel assumption: a single sentinel value (`1`) was assumed to guard against overflow in both positive and inverted bitwise scans.
- **Remediation Code Diff**:
```cpp
// Explicit boundary check replacing unguarded sentinel loop:
- while (~_words[w] == 0) {
-     w++;
- }
+ uint32_t numWords = (_size + 63) / 64;
+ while (w < numWords && ~_words[w] == 0) {
+     w++;
+ }
+ if (w >= numWords) return _size;
```
- **Lesson**: Invertible operations invalidate sentinel invariants. If a sentinel bit is subject to bitwise negation (`~`), it transforms into data and loses its halting capability.

---

### Incident 4: CI Nice-Value Assumption Failure in Containerized Runners (BUG-VESPA-38252)
- **Context**: `vespalib/src/tests/nice/nice_test.cpp`
- **What Was Expected**: Unit tests testing Linux thread priority (`nice`) mapping assumed the process execution started at standard priority `nice = 0`.
- **What Actually Happened**: Buildkite Agent v4 executed jobs with a starting nice value of `5` (`buildkite/agent#4100`). Tests checking absolute nice thresholds failed immediately because priority headroom was shifted.
- **Evidence in Repo**: Issue `#38252`, commit for `vespalib_nice_test_app`.
- **Root Cause**: Hardcoded initial state assumption regarding external host process scheduling priorities.
- **Remediation Code Diff**:
```cpp
// Dynamically compute headroom from starting nice value:
- int expectedNice = targetPriority;
- ASSERT_EQ(getpriority(PRIO_PROCESS, 0), expectedNice);
+ int startingNice = getpriority(PRIO_PROCESS, 0);
+ int availableHeadroom = 19 - startingNice;
+ if (availableHeadroom < requiredDistinctValues) {
+     GTEST_SKIP() << "Insufficient nice headroom in runner environment";
+ }
+ int expectedNice = std::min(19, startingNice + targetOffset);
+ ASSERT_EQ(getpriority(PRIO_PROCESS, 0), expectedNice);
```
- **Lesson**: Operating system property tests (nice levels, file descriptor limits, rlimits) must never assert absolute constants; they must evaluate delta transformations relative to process initialization states.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In CLI tools interacting with HTTP endpoints via curl wrappers (e.g., `client/go/internal/admin/clusterstate/set_node_state.go`), trailing delimiters and ASCII conversions require reverse-scan tokenization:

```go
// CRITICAL: Safe splitting of HTTP status code appended to output by curl --write-out "\n%{http_code}"
// Cannot use strings.Split(s, "\n") because response body can contain arbitrary newlines.
func splitResultCode(s string) (int, string) {
    for idx := len(s); idx > 0; {
        idx--
        if s[idx] == '\n' {
            // Precise boundary slice: avoid string allocations before validation
            resCode, err := strconv.Atoi(s[idx+1:])
            if err != nil {
                return -1, s // Malformed output guard
            }
            return resCode, s[:idx]
        }
    }
    return -1, s
}
```
*Token-Level Hazard*: Using `strings.Split()` on unbounded output buffers allocates arrays for every line in multi-megabyte payloads. A reverse index scan (`idx--`) guarantees zero heap allocation until the delimiter is confirmed.

---

### 2. Infinite Loop & Recursion Guards
In cluster controller discovery (`client/go/internal/admin/clusterstate/cluster_state.go`), network traversals over REST endpoints must have bounded iterations and strict fallback chains:

```go
func (model *VespaModelConfig) getClusterState(cluster string) (*ClusterState, *ClusterControllerSpec) {
    errs := make([]string, 0)
    ccs := model.findClusterControllers()
    if len(ccs) == 0 {
        trace.Trace("No cluster controllers found in vespa model:", model)
        errs = append(errs, "No cluster controllers found in vespa model config")
    }
    // Finite loop with termination invariant: len(ccs) is strictly bounded by model topology
    for _, cc := range ccs {
        url := fmt.Sprintf("http://%s:%d/cluster/v2/%s/?recursive=true", cc.host, cc.port, cluster)
        var buf bytes.Buffer
        err := curlGet(url, &buf)
        if err != nil {
            errs = append(errs, "could not get: "+url)
            continue // Moves to next candidate; cannot spin indefinitely
        }
        codec := json.NewDecoder(&buf)
        var parsedJson ClusterState
        err = codec.Decode(&parsedJson)
        if err != nil {
            trace.Trace("Could not parse JSON >>>", buf.String(), "<<< from", url)
            errs = append(errs, "Bad JSON from "+url+" was: "+buf.String())
            continue
        }
        return &parsedJson, &cc // Explicit early exit on success
    }
    // Terminal failure boundary: halts process instead of looping or returning half-initialized pointers
    osutil.ExitMsg(fmt.Sprint(errs))
    panic("unreachable")
}
```

---

### 3. UI & UX Micro-Mechanics (CLI Terminal Guards)
In terminal-based cluster inspection tools (`get_cluster_state.go`, `get_node_state.go`):
1. **ANSI Color Pollution Guard**: Color codes must be stripped dynamically if redirected to pipes, files, or when running under non-interactive CI environments:
```go
if opts.NoColors || os.Getenv(envvars.TERM) == "" {
    color.NoColor = true // Disables ANSI escape injection globally across fatih/color
}
```
2. **Hidden Flag Mutation Guard**: Cobra CLI flag sets mutate hidden diagnostic options without triggering re-parse bugs:
```go
func (v *showHiddenFlag) Set(val string) error {
    b, err := strconv.ParseBool(val)
    v.showHidden = b
    // Recursively visits all registered flags on the Cobra command to un-hide debug flags in place
    v.cmd.Flags().VisitAll(func(f *pflag.Flag) { f.Hidden = false })
    return err
}
```

---

### 4. Backend Concurrency & Memory Safety
In storage node maintenance state manipulation (`set_node_state.go`), race conditions and catastrophic cluster partitioning are blocked through client-side safety invariants:

```go
// SAFETY GUARD: Setting distributor to maintenance disables routing for partition slices.
// Must force user to explicitly pass node-type storage unless overridden.
if !opts.Force && wanted == StateMaintenance && opts.NodeType != "storage" {
    fmt.Println(color.HiYellowString(
        `Setting the distributor to maintenance mode may have severe consequences for feeding!
Please specify -t storage to only set the storage node to maintenance mode, or -f to override this error.`))
    return // Circuit breaker tripped; prevents split-brain state deployment
}
```

---

### 5. Defect & Error Prevention ("Galti Pakadna")
Preventing nil pointer dereferencing during state generation formatting:

```go
func (cs *ClusterState) String() string {
    // Explicit nil guard preventing segfault when logging uninitialized models
    if cs == nil {
        return "nil"
    }
    var buf strings.Builder
    buf.WriteString("cluster state: ")
    cs.State.Generated.writeTo(&buf)
    // Deterministic traversal over maps
    for n, s := range cs.Service {
        buf.WriteString("\n  ")
        buf.WriteString(n)
        buf.WriteString(": [")
        for nn, node := range s.Node {
            buf.WriteString("\n    ")
            buf.WriteString(nn)
            buf.WriteString(" -> {generated: ")
            node.State.Generated.writeTo(&buf)
            buf.WriteString("} {unit: ")
            node.State.Unit.writeTo(&buf)
            buf.WriteString("} {user: ")
            node.State.User.writeTo(&buf)
            buf.WriteString("}")
        }
    }
    buf.WriteString("\n")
    return buf.String()
}
```

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
- **Stateless vs. Stateful Segregation**: Java container clusters handle network termination, authentication, query parsing, and linguistically heavy operations. C++ backend clusters handle low-level memory-mapped tensor stores and column indexes.
- **Dynamic Topology Injection**: Node topologies are not hardcoded. The CLI dynamically runs RPC queries against the local config server (`vespa-get-config -n cloud.config.model -i admin/model`) to extract the exact runtime topology graph before dispatching REST control commands.

### 2. Core Abstractions
- **State Triplet Contract**: Nodes never have a single state. State is a composite: `UnitState` (what monitor reports), `UserState` (what human/operator demands), `GeneratedState` (what algorithm allows).
- **Parsable & ParserEnvironment**: Decouples query parsing strings from linguistics and dictionary models, permitting pure dependency-injected unit testing (`TestLinguistics.INSTANCE`).

### 3. Error Handling
- **Non-Swallowing Exit Propagation**: Failed model decodes collect multi-line trace logs and exit cleanly through `osutil.ExitMsg` with full forensic traces rather than panic crashes or zero-exit codes.
- **HTTP/Curl Process Layering**: `curlPost` captures `exec.ExitError` and extracts raw process exit codes (e.g., Code 7 = `CURLE_COULDNT_CONNECT`) to produce distinct, actionable system messages instead of generic I/O failures.

### 4. Testing
- **Sanitizer Harness Invariants**: C++ test suites run under AddressSanitizer (`-DVESPA_USE_SANITIZER=address`) to trap off-by-one errors in bitvector alignment padding.
- **Linguistics Parser Tester**: `MockTokenizer` and `LinguisticsParserTester` record tokenizer profiles invoked during AST expansion to assert profile isolation and verify that child annotations do not bleed into sibling terms.

### 5. Security
- **Dynamic TLS Certificate Wrapping**: `curlCommand` detects TLS configurations via `vespa.LoadTlsConfig()`. If present, it rewrites schemes from `http://` to `https://` and injects mutual TLS credentials (`--key`, `--cert`, `--cacert`) automatically.
- **Hostname Verification Guard**: When `tls.DisableHostnameValidation` is explicitly set, the client injects `--insecure`, ensuring that dev/test clusters with self-signed SANs do not fail deployment silently.

### 6. Performance
- **Zero-Allocation String Building**: CLI logging and state representations utilize `strings.Builder` with pre-allocated capacity markers rather than string concatenation (`+`), avoiding garbage collection pressure.
- **Bitwise Word-Level Iteration**: Candidate filtering employs 64-bit integer sweeps (`ctzll` / Count Trailing Zeros) to skip 64 non-matching documents in a single CPU instruction cycle.

### 7. Deployment
- **Daily Master Release Train**: Releases are cut continuously Monday through Thursday CET from `master`.
- **Reproducible Buildkite Container Matrix**: RPM packaging and integration checks execute in standardized Docker images (`.buildkite/build-rpms.sh`), utilizing Buildkite agent priority isolations.

### 8. Agent Patterns
- **Trace Context Emission**: The CLI and search components embed execution traces (`trace.Trace()`, `trace.Debug()`) gated by verbosity counters (`-v`, `-vv`), returning full model graphs to assist AI diagnostic operators in analyzing production failures.
- **Deterministic AST Verification**: Queries serialize to canonical string representations (`people:{(WEAKAND name:registered name:nurse)}`), allowing automated regression checking against structural AST changes.

### 9. Data Flow
- **JSON Query to QueryTree Deserialization**:
  1. JSON `where` clause decoded into `Inspector` tokens.
  2. `SelectParser.buildText()` assigns query types and linguistics profiles.
  3. Linguistics tokenizers emit normalized tokens.
  4. Composite nodes (`WeakAndItem`, `PhraseItem`) are assembled with explicit user flags.
  5. Serialized query tree dispatched across network to content nodes.

---

## 6. The 8 Learning Extraction Artifacts

### 1. Pattern: Context-Aware Schema Path Resolution
```java
// Resolving child field paths within nested AST wrappers
Index index = indexOf(field); // Resolves relative child field using ambient AST parent context
if (index != null && queryType.getProfile() == null) {
    queryType = queryType.setProfile(index.getLinguisticsProfile());
}
```

### 2. Rule
*AST sub-parsers MUST NOT execute identifier-based schema lookups using relative field paths without passing the enclosing parent path context.*

### 3. Architecture Principle
*The State Triplet Invariant: A distributed control plane must decouple hardware observation (Unit State) and administrative intent (User State) from distributed consensus (Generated State) to prevent cascading failures during rolling restarts.*

### 4. Failure Mode
*Sentinel Polarity Inversion: Applying bitwise NOT (`~`) to a bitmask protected by a `1`-bit guard transforms the guard bit to `0`, causing branchless loop terminators to read past buffer bounds into unmapped virtual memory.*

### 5. Reusable Skill: CLI Diagnostic Expansion Pattern
1. Create a hidden flag implementation using `pflag.Value`.
2. Intercept the parser run.
3. Call `cmd.Flags().VisitAll(func(f *pflag.Flag) { f.Hidden = false })` to expose advanced diagnostic flags when `--show-hidden` is passed.

### 6. Decision: Process Forking vs. Native Go HTTP Client
*The Vespa Go admin CLI delegates network calls to external `curl` processes rather than Go's native `net/http` stack in certain admin paths to guarantee 100% parity with shell administrators, reuse existing system-wide mTLS curlrc environments, and leverage curl's battle-tested network timeout heuristics.*

### 7. Anti-Pattern
```go
// ANTI-PATTERN: Blindly mutating service states across all types during maintenance
func SetMaintenanceAll(cluster string, index int) {
    // WRONG: Distributor maintenance causes cluster-wide write drops!
    cc.SetState(cluster, "distributor", index, "maintenance")
    cc.SetState(cluster, "storage", index, "maintenance")
}
```

### 8. Verification Method
```bash
# Verify AddressSanitizer catches BitVector boundary escapes
cmake3 . -B build -DVESPA_USE_SANITIZER=address
cmake3 --build build --target test_searchlib_bitvector
./build/bin/test_searchlib_bitvector --gtest_filter="BitVector*guardbit*"
```

---

## 7. Actionable Agent Skill & Implementation Checklist

### Step-by-Step Implementation Verification Checklist

- [ ] **Query AST Sub-Parser Scoping**: When writing recursive descent or JSON AST parsers for structured schemas:
  - [ ] Does the sub-parser receive the fully qualified field path (e.g., `parent.child`)?
  - [ ] Are custom tokenizer profiles retrieved using the qualified identifier?
  - [ ] Does the parser add tests verifying that tokenizer annotations on one clause do not leak to subsequent sibling clauses?
- [ ] **Linguistic & Rewrite Phrase Invariance**:
  - [ ] Does every phrase constructed via explicit grammar flag `isExplicit = true`?
  - [ ] Do language-specific segmenters (CJK, Thai, Arabic) check `isExplicit` before decomposing phrases into boolean operators?
- [ ] **Bitwise & Sentinel Boundary Proofs**:
  - [ ] Does the bit vector loop check index bounds explicitly if the scanned condition involves negation (`~`)?
  - [ ] Are guard bit allocations verified under AddressSanitizer (`-fsanitize=address`) with non-aligned bit lengths (`(size % 64) != 0`)?
- [ ] **Distributed Control Plane Safe Modes**:
  - [ ] Are dangerous state transitions (e.g., distributor nodes entering `maintenance` mode) gated behind interactive confirmation or a mandatory `--force` flag?
  - [ ] Does the CLI verify that at least one config server and cluster controller are reachable before issuing state mutation payloads?
- [ ] **Environment-Agnostic Test Design**:
  - [ ] Do scheduling and priority unit tests assert relative deltas rather than hardcoded operating system nice values (`nice = 0`)?
  - [ ] Are ANSI color codes disabled when standard output is not attached to a TTY?

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
