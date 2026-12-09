# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: oracle-devrel/oracle-ai-developer-hub Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "oracle-devrel/oracle-ai-developer-hub",
  "source_url": "https://github.com/oracle-devrel/oracle-ai-developer-hub",
  "source_version": "5ea8ccdc",
  "license": "PERMISSIVE_OPEN_SOURCE",
  "timestamp": "2026-12-09T08:15:53.072Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-oracle-devrel-oracle-ai-developer-hub",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oracle-devrel/oracle-ai-developer-hub](https://github.com/oracle-devrel/oracle-ai-developer-hub) (Revision: `5ea8ccdc`).  
> **License**: PERMISSIVE_OPEN_SOURCE | **Timestamp**: `2026-12-09T08:15:53.072Z`  
> **Learning ID**: `learn-github-oracle-devrel-oracle-ai-developer-hub`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), B (Product Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from oracle-devrel/oracle-ai-developer-hub:

# Project Learning Record (Full-Spectrum Forensic Harvest): oracle-devrel/oracle-ai-developer-hub

---

## 1. Executive Forensic Architecture & System Mechanics

`oracle-devrel/oracle-ai-developer-hub` serves as the enterprise reference architecture monorepo for integrating Oracle AI Database (23ai/26ai) capabilities—specifically native Vector Search (`VECTOR`), JSON Relational Duality Views, Oracle Graph, In-Database Machine Learning, and Oracle REST Data Services (ORDS)—with modern autonomous AI agent patterns (LangChain, LangGraph, Anthropic Tool-Use API, Ollama, and custom iterative loops).

```
+----------------------------------------------------------------------------------------------------+
|                                    PRESENTATION & CLIENT TIERS                                     |
|  React 18 / Next.js Generative UI          FastAPI Appbooks / Devtools        Terminal / SSE Visual |
+----------------------------------------------------------------------------------------------------+
                                      |                                   |
                      HTTP / SSE Streams (Async / REST)         WebSocket / JSON-RPC
                                      v                                   v
+----------------------------------------------------------------------------------------------------+
|                                      AGENT ORCHESTRATION LAYER                                     |
|  - Tool Dynamic Pruning (Catalog + Semantic Registry + Essential Tool Mask)                        |
|  - Iterative Refinement Engines (Generator -> Critic -> Score Gate [0.0-1.0] -> Refiner)          |
|  - Hard Budget Caps (Turn Counters <= 10, Token Limiters, Loop Termination Invariants)             |
+----------------------------------------------------------------------------------------------------+
                                      |                                   |
                     Pydantic Serialization / Deserialization   RFC 7807 Exception Handlers
                                      v                                   v
+----------------------------------------------------------------------------------------------------+
|                                      DATA ACCESS & POOLING LAYER                                   |
|  - python-oracledb Driver (Thin Mode / Thick Mode with cwallet.sso)                                |
|  - Connection Pooling (min=2, max=10, POOL_GETMODE_WAIT, wait_timeout=30s)                          |
|  - LOB Stream Type Handlers (CLOB -> LONG, BLOB -> LONG_RAW, JSON -> str)                          |
|  - Two-Stage Retrieval Pipeline: Over-fetch Top-200 -> Set Dedup -> TF-IDF Lexical Reranker        |
+----------------------------------------------------------------------------------------------------+
                                      |                                   |
                              Native Oracle SQL / Vector Engine / JSON Engine
                                      v                                   v
+----------------------------------------------------------------------------------------------------+
|                                 ORACLE AI DATABASE 23ai / 26ai CORE                                |
|  - VECTOR Columns & Distance Ops (<-> Cosine, <=> Dot, <#> L2)                                    |
|  - JSON Relational Duality Views (ACID Relational tables exposed as lockable JSON documents)        |
|  - Optimistic Concurrency Control (ETags / JSON checksum checks)                                    |
+----------------------------------------------------------------------------------------------------+
```

### Architectural Subsystems and Domain Primitives

1. **JSON Relational Duality Views (`apps/FitTracker/src/fittrack/core/database.py`)**:
   Exposes relational schema hierarchies as fully serializable JSON document abstractions. Mutation queries utilize SQL/JSON path expressions (`JSON_VALUE(data, '$.id') = :id_value`) while preserving underlying ACID integrity, foreign keys, and relational triggers.
2. **Dynamic Tool Retrieval & Execution Harness (`apps/appbooks/agent_harness_palo_stack/backend/core/agent.py`)**:
   Solves LLM context bloat by refusing to dump static toolsets into the system prompt. Instead, it retrieves top-$k$ domain-specific tool descriptors via semantic search over tool metadata, merges them with an immutable `ESSENTIAL` list (`run_sql`, `search_memory`, `recall_workflow`), constructs JSON schemas dynamically, and governs execution through a 10-turn guard loop with a guaranteed single-pass synthesis termination fallback.
3. **Two-Stage Hybrid Lexical/Vector Deduplicating Search (`apps/vecdb/product_recommendation/backend/main.py`)**:
   Executes vector similarity search against Oracle Vector DB, aggressively over-fetching ($k_{\text{internal}} = 200$), applies whitespace-normalized composite-key entity deduplication, eliminates the active anchor entity, and applies an in-process TF-IDF vectorizer + cosine dot-product reranker ($S_{\text{final}} = 0.6 \cdot S_{\text{vector}} + 0.4 \cdot S_{\text{lexical}}$) before truncating to user $k$.
4. **Deterministic LOB/JSON Database Interceptor Pipeline (`apps/FitTracker/src/fittrack/core/database.py`)**:
   Standardizes unbuffered Oracle database cursors via an `outputtypehandler` protocol. Translates Oracle CLOBs directly to `oracledb.DB_TYPE_LONG`, BLOBs to `oracledb.DB_TYPE_LONG_RAW`, and JSON types to `str`, mitigating runtime LOB locator leaks and unbounded memory references.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Two-Stage Retrieval Over-Fetch and Lexical Reranking Invariant
**RULE**:
When building hybrid vector-lexical search pipelines or post-retrieval deduplication filters over embedding indices, the system **MUST NOT** fetch only the target count $k$ from the vector store. The system **MUST** query an over-fetched pool of candidates $k_{\text{fetch}} = \min(\max(k \cdot 5, 50), 200)$, perform composite semantic deduplication and entity exclusion on the over-fetched pool, calculate normalized lexical rank scores using TF-IDF or BM25, compute a bounded composite score ($S = \alpha \cdot S_{\text{vector}} + \beta \cdot S_{\text{lexical}}$), and slice to $k$ only at the terminal exit boundary.

**WHY**:
Pure vector search suffers from semantic drift, high recall of identical catalog clones (duplicates with distinct IDs), and exclusion truncation. If an exclusion filter (e.g., omitting the currently viewed product) or a deduplication filter is applied *after* retrieving exactly $k$ items, the final result set shrinks below $k$, starving the consumer UI. Furthermore, pure dense embeddings fail on exact keyword or sku matches; without an over-fetched candidate pool re-scored via lexical analysis, keyword precision drops significantly.

**WHEN TO APPLY**:
Any RAG search, recommendation engine, or e-commerce catalog retrieval layer integrating vector databases (Oracle Vector DB, pgvector, Pinecone, Milvus) with client-side attribute filtering and reranking.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Any, Dict, List, Optional, Set, Tuple
from pydantic import BaseModel
from sklearn.feature_extraction.text import TfidfVectorizer


class SearchResult(BaseModel):
    id: str
    score: float
    ranking_score: Optional[float] = None
    title: str
    description: str
    category: str
    price: float


def query_hybrid_bounded(
    client: Any,
    query_vector: List[float],
    top_k: int,
    min_price: float,
    max_price: float,
    excluded_id: Optional[str] = None,
    rerank_text: Optional[str] = None,
) -> List[SearchResult]:
    # Invariant: Calculate over-fetch envelope to prevent post-filter starvation
    fetch_k = 200 if rerank_text else min(max(top_k * 5, 50), 200)

    raw_matches = client.query_vectors(vector=query_vector, limit=fetch_k)
    results = [SearchResult(**m) for m in raw_matches]

    bounded: List[SearchResult] = []
    seen_entities: Set[Tuple[str, str, str, float]] = set()

    def entity_key(item: SearchResult) -> Tuple[str, str, str, float]:
        # Casefold and collapse arbitrary whitespace sequences
        norm_title = " ".join(item.title.casefold().split())
        norm_desc = " ".join(item.description.casefold().split())
        norm_cat = " ".join(item.category.casefold().split())
        return (norm_title, norm_desc, norm_cat, item.price)

    for item in results:
        if not (min_price <= item.price <= max_price):
            continue
        if excluded_id and item.id == excluded_id:
            continue

        key = entity_key(item)
        if key in seen_entities:
            continue
        seen_entities.add(key)
        bounded.append(item)

        if not rerank_text and len(bounded) >= top_k:
            break

    if rerank_text and bounded:
        # Lexical fusion: Double weight on title by token prepending
        corpus = [f"{item.title} {item.title} {item.description}" for item in bounded]
        try:
            vectorizer = TfidfVectorizer(stop_words="english", ngram_range=(1, 2), sublinear_tf=True)
            matrix = vectorizer.fit_transform(corpus + [rerank_text])
            lexical_scores = (matrix[:-1] @ matrix[-1].T).toarray().ravel()

            if any(score > 0 for score in lexical_scores):
                bounded = [
                    item.model_copy(
                        update={"ranking_score": round(0.6 * item.score + 0.4 * float(lex), 4)}
                    )
                    for item, lex in zip(bounded, lexical_scores)
                ]
                bounded.sort(key=lambda x: x.ranking_score or 0.0, reverse=True)
        except ValueError:
            # Vectorizer vocabulary empty (e.g., query contains only stop words)
            pass

    return bounded[:top_k]
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Direct k retrieval followed by post-filtering and no lexical fusion.
# Results in empty or underpopulated UI if matches match exclusion or deduplication filters.
def query_vector_buggy(client, query_vector, top_k, excluded_id):
    results = client.query_vectors(vector=query_vector, limit=top_k)  # STARVATION RISK!
    filtered = [r for r in results if r["id"] != excluded_id]
    return filtered  # Returns < top_k items to the caller
```

**VERIFICATION METHOD**:
Property-based unit test generating 20 mock vector returns where 10 items share identical normalized entity keys and 1 item matches `excluded_id`. Assert that calling `query_hybrid_bounded(..., top_k=10)` returns exactly 10 distinct non-excluded results when sufficient candidates exist in the vector index.

---

### 2. Client-Side Race-Condition Invalidation Guard for Async Streams
**RULE**:
When an asynchronous web client (React/Vue/Svelte) issues fetch or stream requests driven by user input (search input, filters, tabs, or selections), the component **MUST** maintain an incremental reference counter (`useRef(0)`) or `AbortController`. The local state **MUST NOT** be updated if the request's captured tick counter does not match the active mutable ref pointer upon completion.

**WHY**:
Network latency is non-deterministic. If a user types "A", triggering request #1 (taking 800ms), and then quickly types "AB", triggering request #2 (taking 200ms), request #2 finishes first and renders "AB" results. When request #1 finally completes at 800ms, it clobbers the state with stale results for "A", leaving the UI out-of-sync with the input box.

**WHEN TO APPLY**:
All async search bars, filter panels, recommendation cards, and tab-switched queries where new network dispatches supersede earlier pending queries.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { useState, useRef } from 'react';

export function useGuardedSearch<T>(fetchFn: (query: string) => Promise<T[]>) {
  const [data, setData] = useState<T[]>([]);
  const [isLoading, setIsLoading] = useState<boolean>(false);
  const [error, setError] = useState<string | null>(null);
  const requestId = useRef<number>(0);

  const executeSearch = async (query: string): Promise<void> => {
    // Increment reference monotonically on every new invocation
    const currentRequest = ++requestId.current;
    setIsLoading(true);
    setError(null);

    try {
      const results = await fetchFn(query);
      // Hard Boundary: Drop payload if a newer request was dispatched in the interim
      if (currentRequest === requestId.current) {
        setData(results);
      }
    } catch (err: unknown) {
      if (currentRequest === requestId.current) {
        setData([]);
        setError(err instanceof Error ? err.message : 'Unknown communication failure');
      }
    } finally {
      if (currentRequest === requestId.current) {
        setIsLoading(false);
      }
    }
  };

  return { data, isLoading, error, executeSearch };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Blind async resolution.
// Race conditions will arbitrarily overwrite recent queries with slow, stale responses.
const handleSearch = async (query: string) => {
  setIsLoading(true);
  const res = await api.search(query);
  setData(res.data); // CRITICAL RACE: Zero check whether 'query' is still current!
  setIsLoading(false);
};
```

**VERIFICATION METHOD**:
Implement a Playwright or Vitest mock test introducing an artificial 50ms delay for request #1 and a 10ms delay for request #2. Assert that after both promises resolve, `data` exclusively contains the payload of request #2.

---

### 3. Oracle LOB Driver Output Handler Invariant
**RULE**:
When initializing an enterprise connection pool or client connection via `python-oracledb`, the application **MUST** register an explicit `outputtypehandler` interceptor on the connection or cursor to convert `DB_TYPE_CLOB` to `DB_TYPE_LONG`, `DB_TYPE_BLOB` to `DB_TYPE_LONG_RAW`, and `DB_TYPE_JSON` to native strings. Furthermore, reading code **MUST NOT** assume LOBs return pure strings without an explicit `hasattr(val, "read")` safety fallback.

**WHY**:
Default Oracle drivers return LOB locators (pointers to the database temporary tablespace) instead of in-memory byte/string sequences. If an unbuffered cursor is closed or released back to the connection pool before `.read()` is evaluated, the pointer becomes invalid, raising `oracledb.InterfaceError: LOB locator is invalid`. Conversely, holding thousands of unread LOB locators open exhausts Oracle server temporary tablespaces and blocks thread garbage collection.

**WHEN TO APPLY**:
Every Python backend communicating with Oracle Database 19c/21c/23ai/26ai using `python-oracledb`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from collections.abc import Generator
from contextlib import contextmanager
from typing import Any
import oracledb


def oracle_lob_interceptor(cursor: oracledb.Cursor, metadata: Any) -> Any:
    """Intersects output column mapping, coercing locators directly to memory primitives."""
    if metadata.type_code is oracledb.DB_TYPE_CLOB:
        return cursor.var(oracledb.DB_TYPE_LONG, arraysize=cursor.arraysize)
    if metadata.type_code is oracledb.DB_TYPE_BLOB:
        return cursor.var(oracledb.DB_TYPE_LONG_RAW, arraysize=cursor.arraysize)
    if metadata.type_code is oracledb.DB_TYPE_JSON:
        return cursor.var(str, arraysize=cursor.arraysize)


@contextmanager
def acquire_safe_connection(
    pool: oracledb.ConnectionPool,
) -> Generator[oracledb.Connection, None, None]:
    connection = pool.acquire()
    connection.outputtypehandler = oracle_lob_interceptor
    try:
        yield connection
    finally:
        pool.release(connection)


def unpack_column_value(value: Any) -> Any:
    """Secondary defense-in-depth: unpack unexpected locators or binary buffers."""
    if hasattr(value, "read"):
        content = value.read()
        if isinstance(content, bytes):
            return content.decode("utf-8")
        return content
    return value
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Naked query on Oracle connection pool without outputtypehandler.
# Yields raw LOB locator; fails immediately after cursor context exit.
with pool.acquire() as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT large_payload_clob FROM system_events")
        row = cur.fetchone()
        lob_locator = row[0]
# Outside cursor block:
data = lob_locator.read()  # CRASH: oracledb.DatabaseError / DPI-1040: LOB was closed!
```

**VERIFICATION METHOD**:
Integration test executing `SELECT TO_CLOB('test_data') FROM DUAL`. Assert `isinstance(result, str)` is `True` directly from `cursor.fetchone()[0]` without invoking `.read()`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Post-Filter Result Starvation & Missing Deduplication in Vector Recommendations (BUG-VECDB-01)
- **Context**: Product vector recommendation backend (`apps/vecdb/product_recommendation/backend/main.py`).
- **What Was Expected**: Querying recommendations for a product should return $k$ relevant, diverse items, excluding the seed product itself, without duplicate listings.
- **What Actually Happened**: The backend requested exactly `top_k` items from the Oracle Vector DB. When the seed product or internal duplicates were removed in Python, the result set shrank below `top_k`. If the user set a price filter, recommendations collapsed to 0–2 items.
- **Evidence in Repo**: Commit `5ea8ccdc`, PR #463.
- **Root Cause**: The query engine executed top-$k$ at the vector level before applying application-level constraints (seed exclusion, price boundaries, entity title deduplication).
- **Remediation Code Diff**:
```python
@@ -248,3 +250,5 @@
-            top_k=top_k,
+            top_k=200 if rerank_text else min(max(top_k * 5, 50), 200),
@@ -262,7 +266,17 @@
+    def product_key(item: SearchResult) -> tuple:
+        return (" ".join(item.title.casefold().split()),
+                " ".join(item.description.casefold().split()),
+                " ".join(item.category.casefold().split()), item.price)
+
+    excluded = _as_search_result(excluded_product) if excluded_product else None
+    excluded_key = product_key(excluded) if excluded and excluded.title else None
     for item in results:
         if item.price < min_price or item.price > max_price:
             continue
+        key = product_key(item)
+        if (excluded and item.id == excluded.id) or key == excluded_key or key in seen:
+            continue
+        seen.add(key)
         bounded.append(item)
```
- **Lesson**: Vector queries with application-level exclusion or deduplication must always over-fetch by an order of magnitude, apply deduplication, and truncate to $k$ downstream.

---

### Incident 2: Inverted Semantic Drift in Lexical Search & Category Parameter Parsing Crash (BUG-VECDB-02)
- **Context**: Category filter deserialization and vector-only relevance degradation in `apps/vecdb/product_recommendation/backend/main.py`.
- **What Was Expected**: Passing array filters like `["Shoes", "Boots"]` from modern frontend frameworks or single-category string parameters should parse cleanly without raising HTTP 500 exceptions.
- **What Actually Happened**: The frontend sent URL query strings such as `categories=["Shoes"]`. The backend split on comma without parsing JSON delimiters, resulting in malformed strings like `'["Shoes"'` that failed SQL lookup matches.
- **Evidence in Repo**: Commit `5ea8ccdc`, modifications to `_parse_categories_param`.
- **Root Cause**: Implicit assumption that multi-value HTTP GET parameters are always simple comma-separated lists (`term1,term2`) without handling bracketed JSON serialization payloads (`["term1","term2"]`).
- **Remediation Code Diff**:
```python
@@ -298,2 +346,14 @@
 def _parse_categories_param(value: Optional[str]) -> List[str]:
     if not value:
         return []
+    if value.lstrip().startswith('['):
+        try:
+            parsed = json.loads(value)
+        except (json.JSONDecodeError, TypeError):
+            raise HTTPException(status_code=400, detail='Invalid categories filter')
+        if not isinstance(parsed, list) or not all(isinstance(part, str) for part in parsed):
+            raise HTTPException(status_code=400, detail='Invalid categories filter')
+        return [part.strip() for part in parsed if part.strip()]
+    if value.strip() in _load_categories_from_file():
+        return [value.strip()]
     return [part.strip() for part in value.split(",") if part.strip()]
```
- **Lesson**: Query parameter deserializers must explicitly inspect leading syntax tokens (such as `[`) to branch safely between JSON wire format and delimiter-separated format.

---

### Incident 3: React Search Client Race Condition & DOM Object URL Memory Leaks (BUG-FE-01)
- **Context**: Search bar and application orchestration in `apps/vecdb/product_recommendation/frontend/src/App.tsx` and `SearchBar.tsx`.
- **What Was Expected**: Rapid typing or uploading an image should display recommendations corresponding strictly to the latest query; preview blobs must not exhaust client browser memory.
- **What Actually Happened**: Fast consecutive keystrokes caused out-of-order response resolutions where previous slow requests overwrote the latest results. Selecting an image search generated non-revoked object URLs, causing browser tab memory bloat. Additionally, re-uploading the exact same image failed to fire the `onChange` event.
- **Evidence in Repo**: Commit `5ea8ccdc`, frontend diffs in `App.tsx` and `SearchBar.tsx`.
- **Root Cause**: Unsynchronized raw `fetch`/`axios` promises resolving out of order, missing `URL.revokeObjectURL(url)` in `useEffect` cleanup handlers, and failure to reset `fileInput.value = ''`.
- **Remediation Code Diff**:
```typescript
// App.tsx
+  const requestId = useRef(0);
...
+  const currentRequest = ++requestId.current;
   try {
     const response = await fetch(`${API_BASE_URL}/vector-search`, ...);
     const data = await response.json();
+    if (currentRequest === requestId.current) setDisplayProducts(data);
   } finally {
+    if (currentRequest === requestId.current) setIsLoading(false);
   }

// SearchBar.tsx
+  useEffect(() => {
+    if (!imageFile) {
+      setPreviewUrl(null);
+      return;
+    }
+    const url = URL.createObjectURL(imageFile);
+    setPreviewUrl(url);
+    return () => URL.revokeObjectURL(url);
+  }, [imageFile]);
...
   const handleFileInputChange = (e: React.ChangeEvent<HTMLInputElement>) => {
     const file = e.target.files?.[0];
     if (file) {
       handleImageUpload(file);
     }
+    e.currentTarget.value = '';
   };
```
- **Lesson**: Any file input accepting consecutive identical files must clear its DOM element value on change, all object URLs must be cleaned up via `useEffect` returns, and async dispatches require monotonic reference counters.

---

### Incident 4: Agent Tool Execution Loop Starvation and Incomplete Terminal Synthesis (BUG-AGENT-01)
- **Context**: ReAct-style agent orchestration loop in `apps/appbooks/agent_harness_palo_stack/backend/core/agent.py`.
- **What Was Expected**: If an agent utilizes multiple database tools, it should synthesize an answer for the user upon exhausting its tool budget.
- **What Actually Happened**: If the agent reached turn 10 without naturally terminating, the loop terminated with an empty payload or hanging tool result, failing to render a final synthesis to the user.
- **Evidence in Repo**: Implementation in `backend/core/agent.py` lines 96–122.
- **Root Cause**: A `for _ in range(10):` loop that exited when `resp.stop_reason != "tool_use"` provided no fallback when the 10-turn limit was reached under `tool_use`.
- **Remediation Code Diff**:
```python
@@ -109,2 +109,14 @@
         messages.append({"role": "user", "content": results})
+    else:
+        # Reached the tool-iteration budget without a natural finish — force one clean
+        # synthesis call (no tools) so the user always gets a final answer, not just the
+        # intermediate thinking. messages already ends with the latest tool results.
+        resp = await asyncio.to_thread(
+            client.messages.create,
+            model=settings.model,
+            max_tokens=settings.max_tokens,
+            system=system,
+            messages=messages,
+        )
+        ftext = text_of(resp)
+        if ftext.strip():
+            yield {"type": "delta", "text": ftext}
```
- **Lesson**: Bounded agent loops must leverage `for-else` semantics: if the iteration cap is exhausted without a natural model exit, the harness must trigger an un-tooled forced synthesis pass.

---

### Incident 5: Autonomous Refinement Loop Score Regex Ingestion Failure (BUG-AGENT-02)
- **Context**: Score evaluation parsing in `apps/agent-reasoning/src/agent_reasoning/agents/refinement_loop.py`.
- **What Was Expected**: The Critic LLM outputs `SCORE: 0.85` or `0.85`, which must be converted into a float comparison against `score_threshold = 0.9`.
- **What Actually Happened**: Small models (e.g., `gemma3:270m`) produced variable output formats like `Score: 1`, `SCORE:0.8`, or embedded the number into text without headers, causing regex misses and raising unhandled exceptions or defaulting to high scores prematurely.
- **Evidence in Repo**: `apps/agent-reasoning/src/agent_reasoning/agents/refinement_loop.py` lines 185–205.
- **Root Cause**: Strict regex patterns (`SCORE:\s*...`) failed against smaller quantized LLM outputs.
- **Remediation Code Diff**:
```python
 def _extract_score(self, critique: str) -> float:
     """Extract numeric score from critique response."""
     # Primary pattern: "SCORE: X.X"
     match = re.search(r"SCORE:\s*(0?\.\d+|1\.0|1|0)", critique, re.IGNORECASE)
     if match:
         try:
             return float(match.group(1))
         except ValueError:
             pass

     # Fallback: look for any isolated decimal number in the stream
     match = re.search(r"\b(0\.\d+|1\.0)\b", critique)
     if match:
         try:
             return float(match.group(1))
         except ValueError:
             pass

     # Default to low score if parsing fails to avoid false-positive early loop exit
     return 0.5
```
- **Lesson**: Parsing critical control flow thresholds from LLM output requires layered regex fallbacks and a fail-safe conservative default that preserves the loop invariant.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
* **Implicit Falsy vs Explicit Bounded Price Checks**:
  In `apps/vecdb/product_recommendation/backend/main.py`, filtering price requires boundary checks rather than boolean truthiness:
  ```python
  # HAZARDOUS:
  if not item.price: # Treats $0.00 (free item) as falsy and bypasses checks!
      continue

  # PRECISE INVARIANT:
  if item.price < min_price or item.price > max_price:
      continue
  ```
* **Whitespace Normalization Invariant**:
  Comparing product metadata cannot rely on raw `.strip()` because internal irregular whitespace or casing creates distinct tokens:
  ```python
  # INVARIANT: Casefold combined with token splitting and joining collapses \t, \n, and multiple spaces
  norm_title = " ".join(item.title.casefold().split())
  ```
* **Pydantic Immutability Copying**:
  Modifying Pydantic models must never mutate attributes in-place. Use `.model_copy(update={...})` to maintain immutable records:
  ```python
  ranked = [
      item.model_copy(update={'ranking_score': round(0.6 * item.score + 0.4 * float(lexical), 4)})
      for item, lexical in zip(results, lexical_scores)
  ]
  ```

### 2. Infinite Loop & Recursion Guards
* **Refinement Loop Termination Proof**:
  In `apps/agent

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
