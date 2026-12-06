# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: doobidoo-mcp-memory-service-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "doobidoo-mcp-memory-service-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T09:07:30.198Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-doobidoo-mcp-memory-service-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo-mcp-memory-service-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T09:07:30.198Z`  
> **Learning ID**: `LEARN-EVO-doobidoo-mcp-memory-service-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 78%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from doobidoo-mcp-memory-service-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/doobidoo-mcp-memory-service-learnings.md`  
> **Source**: github ([https://github.com/doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service))  
> **Source Version**: `4132641b`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-06T09:05:04.565Z  
> **Learning ID**: `learn-github-doobidoo-mcp-memory-service`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): doobidoo/mcp-memory-service

---

## 1. Executive Forensic Architecture & System Mechanics

`mcp-memory-service` resolves state loss and context fragmentation across stateless LLM interactions and multi-agent pipelines (LangGraph, CrewAI, AutoGen, Claude Desktop, Claude Code). LLM agent interactions run without durable state, causing repetitive re-prompting, lost architectural decisions, and context-window exhaustion.

The system provides persistent storage through a dual-interface architecture:
1. **MCP (Model Context Protocol) Transport Layer**: Runs via stdio or Server-Sent Events (SSE)/JSON-RPC 2.0. Enables in-agent tool calling (`store_memory`, `retrieve_memory`, `memory_bootstrap_profile`).
2. **REST API Transport Layer**: A FastAPI-powered HTTP surface with Bearer and `X-API-Key` authentication, OAuth 2.0 with Dynamic Client Registration (DCR), and OpenAPI-validated endpoints.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        AI Client / Agent Surface                       │
│     (Claude Code Hooks, Claude Desktop, CrewAI, LangGraph, AutoGen)    │
└───────────────────┬────────────────────────────────┬───────────────────┘
                    │ stdio / JSON-RPC               │ HTTP / JSON
                    ▼                                ▼
┌─────────────────────────────────────┐  ┌───────────────────────────────┐
│          MCP Server Layer           │  │      REST API (FastAPI)       │
│ - Tool Registry & Annotations       │  │ - Router Enpoints (/api/...)  │
│ - Protocol Serializer / Transport   │  │ - Pydantic Query Validators   │
│ - JSON-RPC Method Dispatcher        │  │ - Bearer / X-API-Key Auth     │
└───────────────────┬─────────────────┘  └───────────────┬───────────────┘
                    │                                    │
                    └─────────────────┬──────────────────┘
                                      │ Internal Method Calls
                                      ▼
┌────────────────────────────────────────────────────────────────────────┐
│                      Core MemoryService Subsystem                      │
│ - Partition Router & Store Scoping ("default", "all", workspace)       │
│ - Natural Language / Semantic Query Parser                             │
│ - Context Shift & Topic Evolution Analyzers                            │
│ - Autonomous Background Consolidation Engine (DBSCAN / Simple)         │
│ - Deduplication & Content Hash Verification                            │
└───────────────────┬────────────────────────────────┬───────────────────┘
                    │                                │
                    ▼                                ▼
┌─────────────────────────────────────┐  ┌───────────────────────────────┐
│     Vector / Storage Abstraction    │  │    Inference & Ranking Core   │
│ - sqlite-vec (Local vector SQLite)  │  │ - ONNX Runtime / Transformers │
│ - ChromaDB (Distributed / Client)   │  │ - Sentence-Transformers Embed │
│ - Cloudflare Vectorize / D1 (Cloud) │  │ - Quality Ranker / Evaluator  │
└─────────────────────────────────────┘  └───────────────────────────────┘
```

The system architecture decouples storage, extraction, and embedding interfaces:
- **Vector and Document Storage Layer**: Backed by `sqlite-vec` (zero-external-dependency local embeddings), ChromaDB, or Cloudflare Vectorize/D1. All backends conform to a unified storage ABC (`storage/base.py`) enforcing transactional boundaries, hash uniqueness, and vector dimension consistency.
- **Client-Side Automation Engine (Claude Code Hooks)**: A modular Node.js automation pipeline injected into agent lifecycles via hooks:
  - `session-start`: Inspects Git repository state, project metadata, and tags to load relevant past memories into the prompt context (enforcing strict slot budgets: Git context, recency, and reserved tags).
  - `auto-capture`: Inspects JSONL conversational transcripts following tool executions (`PostToolUse`: `Edit`, `Write`, `Bash`), categorizing content into architectural decisions, bug fixes, or learnings while ignoring raw tool payloads.
  - `mid-conversation`: Monitors conversational turns using tiered latency-aware detectors, triggering memory retrieval upon topic shifts.
  - `session-end-harvest`: Extracts structured knowledge at session termination and submits asynchronous quality scoring queries without blocking process exit.
- **Autonomous Consolidation & Graph Engine**: Periodically executes background clustering (via `scikit-learn` DBSCAN or lightweight heuristic clustering) to merge redundant episodic memories into consolidated semantic knowledge nodes, discarding obsolete operational traces.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Zero-Trust String Parameter Typing in Multi-Tier Routing Layers
**RULE**:
String parameters routed across API and database boundary layers that operate as semantic switches (e.g., set logic, match modes, status filters) MUST NOT be declared as open string types (`str`, `Optional[str]`, `string`) or fallback to default behavior on unmatched values. They MUST be declared as closed literal unions (`Literal["any", "all"]`, `enum.Enum`) at the serialization/validation layer and accompanied by an explicit rejection branch (`else: raise ValueError(...)`) prior to query dispatch.

**WHY**:
When an interface accepts open strings and evaluates only one explicit value (e.g., `if tag_match == "all": ... else: ...`), any unvalidated input (such as uppercase `ALL`, typos like `and`, or URL encodings) silently falls through to the alternate branch. In retrieval systems, this causes the endpoint to execute a set union (`OR`) when the client explicitly requested an intersection (`AND`). This leaks irrelevant or incorrect context into agent prompts without raising a visible error.

**WHEN TO APPLY**:
Apply to all REST query parameters, MCP tool input schemas, CLI arguments, and storage method signatures that branch internal execution paths.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Literal
from fastapi import APIRouter, Query, HTTPException, status

router = APIRouter()

# 1. Closed literal validation at the edge protocol boundary
@router.get("/api/memories")
async def list_memories(
    tags: list[str] = Query(default_factory=list),
    tag_match: Literal["any", "all"] = Query(
        default="any",
        description="Filter mode: 'any' for union (OR), 'all' for intersection (AND)"
    )
):
    return await execute_tag_query(tags=tags, mode=tag_match)

# 2. Storage layer guard enforcing total match exhaustiveness
async def execute_tag_query(tags: list[str], mode: Literal["any", "all"]) -> list[dict]:
    if mode == "all":
        # Strict intersection logic
        query = "SELECT * FROM memories WHERE id IN (SELECT memory_id FROM tags WHERE tag IN (...) GROUP BY memory_id HAVING COUNT(DISTINCT tag) = ?)"
        return await db.fetch_all(query, len(tags))
    elif mode == "any":
        # Union logic
        query = "SELECT DISTINCT m.* FROM memories m JOIN tags t ON m.id = t.memory_id WHERE t.tag IN (...)"
        return await db.fetch_all(query)
    else:
        # Exhaustive validation shield against dynamic bypass
        raise ValueError(f"Unsupported tag_match mode: {mode!r}. Must be 'any' or 'all'.")
```

**NEGATIVE CONSTRAINT**:
```python
# DEFECTIVE PATTERN: Open string parameter with non-exhaustive fallback
@router.get("/api/memories")
async def list_memories_bad(
    tags: list[str] = Query(default_factory=list),
    tag_match: str = Query("any")  # DANGER: Permits "ALL", "and", "invalid"
):
    # DANGER: If client passes "ALL", equality check fails and silently executes union logic!
    if tag_match == "all":
        return await fetch_intersection(tags)
    else:
        return await fetch_union(tags)
```

**VERIFICATION METHOD**:
Enforce parameter validation via parameterized integration tests that check invalid inputs against the contract:
```python
import pytest
from fastapi.testclient import TestClient

@pytest.mark.parametrize("invalid_match", ["ALL", "and", "or", "", "null", "all; DROP TABLE"])
def test_enforce_tag_match_rejection(client: TestClient, invalid_match: str):
    response = client.get("/api/memories", params={"tags": "arch,db", "tag_match": invalid_match})
    assert response.status_code == 422, f"Failed to reject invalid match mode: {invalid_match}"
    error_detail = response.json()["detail"]
    assert any("tag_match" in str(loc) for loc in [e["loc"] for e in error_detail])
```

---

### 2. Configuration Placeholder Exclusion & Pre-Flight Token Sanitization
**RULE**:
Templates, distribution configurations, and default settings files MUST NOT ship human-readable mock strings (e.g., `"auto-detect"`, `"YOUR_API_KEY"`, `"placeholder"`) as functional configuration properties. Unconfigured authentication parameters MUST be initialized as empty strings (`""`) or `null`. Furthermore, transport client interceptors MUST evaluate authentication tokens against structural emptiness (`!token || token.trim() === ''`) prior to injecting authentication headers (`Authorization`, `X-API-Key`).

**WHY**:
Defaulting credentials to strings like `"auto-detect"` leads client networking layers to extract the literal string and construct active authorization headers (e.g., `Authorization: Bearer auto-detect`). When interacting with permissive or anonymously accessible servers, a missing credential allows access, whereas an invalid, non-empty credential causes an authentication rejection (HTTP 401). Synthetic placeholders also inhibit environmental fallback chains (such as falling back to `process.env.MCP_API_KEY`).

**WHEN TO APPLY**:
Apply to configuration templates, JSON/YAML schemas, bootstrapping scripts, and HTTP client interceptors across all ecosystems.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Complete production-grade HTTP authorization header constructor
function buildAuthHeaders(configuredKey, envKey) {
    const headers = {};
    
    // Resolve token: prioritize explicit config, fall back to environment variable
    const rawToken = (configuredKey && configuredKey.trim() !== '') 
        ? configuredKey 
        : (envKey && envKey.trim() !== '' ? envKey : null);

    // Structural guard: Reject mock tokens and ensure strictly valid format
    const FORBIDDEN_PLACEHOLDERS = new Set(['auto-detect', 'placeholder', 'your_api_key', 'test-key']);
    
    if (rawToken && !FORBIDDEN_PLACEHOLDERS.has(rawToken.toLowerCase())) {
        headers['Authorization'] = `Bearer ${rawToken.trim()}`;
        headers['X-API-Key'] = rawToken.trim();
    }
    
    return headers;
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// DEFECTIVE PATTERN: Config ships placeholder; interceptor blindly attaches it
// config.json: { "apiKey": "auto-detect" }
function makeRequest(config, payload) {
    const headers = { 'Content-Type': 'application/json' };
    
    // DANGER: Sends "Bearer auto-detect" to the server, breaking anonymous fallbacks
    if (config.apiKey) {
        headers['Authorization'] = `Bearer ${config.apiKey}`;
    }
    return fetch('/api/endpoint', { headers, body: payload });
}
```

**VERIFICATION METHOD**:
Execute continuous static verification across configuration templates and runtime defaults:
```javascript
const assert = require('assert');
const fs = require('fs');
const path = require('path');

test('configuration defaults must contain empty auth tokens', () => {
    const configPaths = ['config.json', 'config.template.json'];
    for (const relPath of configPaths) {
        const raw = fs.readFileSync(path.resolve(__dirname, relPath), 'utf8');
        const parsed = JSON.parse(raw);
        const apiKey = parsed.memoryService?.http?.apiKey;
        assert.strictEqual(
            apiKey, 
            '', 
            `Security assertion failed: ${relPath} contains active/placeholder key "${apiKey}"`
        );
    }
});
```

---

### 3. Strict Contract Alignment Between Tool Schema and Handler Scope
**RULE**:
MCP tools, OpenAPI endpoints, and JSON-RPC dispatchers MUST NOT expose parameters in their public interface schemas that are ignored by internal handler implementations. If an engine does not parse, filter, or store a declared parameter, that parameter MUST be pruned from the input schema or rejected via schema validation.

**WHY**:
Exposing unused parameters (e.g., `project_id`) creates false contract assumptions. An LLM agent reading the tool definition assumes the backend isolates memories by that parameter. Because the handler silently drops the argument, multi-tenant or multi-project memories end up written to or read from the global partition. This causes cross-project context pollution while appearing to function correctly.

**WHEN TO APPLY**:
Apply to all MCP tool definitions (`ToolDef`), JSON-RPC handlers, OpenAI function schemas, and internal orchestration routing functions.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import inspect
from typing import Callable, Any
from pydantic import BaseModel

class ToolRegistry:
    def __init__(self):
        self._tools: dict[str, tuple[BaseModel, Callable]] = {}

    def register(self, schema: type[BaseModel], handler: Callable):
        # Introspect handler signature to enforce parameter consumption parity
        sig = inspect.signature(handler)
        handler_params = set(sig.parameters.keys())
        schema_fields = set(schema.model_fields.keys())

        # Unhandled schema declarations must fail system initialization
        unhandled = schema_fields - handler_params
        if unhandled:
            raise RuntimeError(
                f"Schema-Handler Contract Violation for '{handler.__name__}': "
                f"Schema declares parameters {unhandled} which are not accepted by the handler!"
            )
            
        self._tools[handler.__name__] = (schema, handler)

# Verified Registration
class BootstrapProfileInput(BaseModel):
    agent_ids: list[str]
    task_summary: str
    max_tokens: int

# The handler must mirror schema fields
async def handle_get_bootstrap_profile(
    agent_ids: list[str], 
    task_summary: str, 
    max_tokens: int
) -> dict[str, Any]:
    return {"status": "ok", "profile": f"Profile for {agent_ids}"}
```

**NEGATIVE CONSTRAINT**:
```python
# DEFECTIVE PATTERN: Declaring public parameters with no operational backing
MEMORY_BOOTSTRAP_TOOL = {
    "name": "memory_bootstrap_profile",
    "parameters": {
        "properties": {
            "agent_ids": {"type": "array"},
            "project_id": {"type": "string", "description": "Isolates profile by project"} # GHOST PARAMETER
        }
    }
}

# The handler completely ignores project_id:
async def handle_bootstrap(agent_ids: list[str], **kwargs):
    # project_id is ignored, causing global context leaks
    return await query_global_profile(agent_ids)
```

**VERIFICATION METHOD**:
Implement schema contract verification via unit tests:
```python
def test_tool_registry_schemas_match_handler_signatures():
    from mcp_memory_service.tools.registry import get_registered_tools
    
    for tool_name, (schema, handler) in get_registered_tools().items():
        handler_args = set(inspect.signature(handler).parameters.keys())
        schema_args = set(schema.model_fields.keys())
        
        diff = schema_args - handler_args
        assert not diff, f"Tool '{tool_name}' declares unhandled properties: {diff}"
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Silent Union Fallback on Malformed Tag Filter Parameters (BUG-API-01)
- **Context**: REST API Query Processing (`src/mcp_memory_service/web/api/memories.py`)
- **What Was Expected**: Passing `GET /api/memories?tag=infra,db&tag_match=ALL` should return only memories associated with *both* tags (intersection). If an invalid or unparseable mode is supplied, the server should reject the request with HTTP 422.
- **What Actually Happened**: The system returned memories matching *either* tag (union) with an HTTP 200 OK. The storage layer evaluated only `if tag_match == "all": ... else: ...`. Input strings like `"ALL"`, `"and"`, or `"all "` evaluated to the `else` branch, falling back to union mode without warning.
- **Evidence in Repo**: Commit `d7682e3f`, Issue `#2203`, PR `#2204`.
- **Root Cause**: The API query parameter was typed as an open string (`Optional[str] = Query("any")`). Case mismatches or invalid tokens were not caught at the boundary, triggering the fallback branch in the database adapter.
- **Remediation Code Diff**:
```diff
--- a/src/mcp_memory_service/web/api/memories.py
+++ b/src/mcp_memory_service/web/api/memories.py
@@ -410,7 +410,7 @@ async def list_memories(
     page_size: int = Query(10, ge=1, le=100, description="Number of memories per page"),
     tag: Optional[str] = Query(None, description="Filter by tag"),
     memory_type: Optional[str] = Query(None, description="Filter by memory type"),
-    tag_match: Optional[str] = Query("any", description="Tag matching mode: 'any' (OR) or 'all' (AND)"),
+    tag_match: Literal["any", "all"] = Query("any", description="Tag matching mode: 'any' (OR) or 'all' (AND)"),
     store: str = Query("default", description="Target store partition (default: 'default'). Use 'all' for every store."),
     memory_service: MemoryService = Depends(get_memory_service),
     user: AuthenticationResult = Depends(require_store_read)
```
- **Lesson**: Do not use open string types for branch selectors. Use `typing.Literal` or `Enum` types to ensure validation failure at the HTTP transport boundary before execution continues.

---

### Incident 2: Bogus Authorization Bearer Rejection via Mock Token Shipping (BUG-HOOK-02)
- **Context**: Claude Code Automation Hooks Configuration (`claude-hooks/config.json`, `claude-hooks/core/session-end-harvest.js`)
- **What Was Expected**: Fresh installations of the client hooks interacting with an unauthenticated, locally hosted memory service should execute session harvests cleanly via anonymous access or local defaults.
- **What Actually Happened**: The service rejected post-session evaluation requests with HTTP 401 Unauthorized. The hook scripts read `"apiKey": "auto-detect"` from the template configuration and attached `Authorization: Bearer auto-detect` and `X-API-Key: auto-detect` to the request. The backend rejected the unrecognized token, even though unauthenticated access was permitted.
- **Evidence in Repo**: Commit `ae833798`, Issue `#2205`.
- **Root Cause**: Configuration templates used the literal string `"auto-detect"` as an intended signal for the installer script. Downstream hook scripts did not parse this sentinel value and treated it as a valid token, while also blocking environment variable fallback checks.
- **Remediation Code Diff**:
```diff
--- a/claude-hooks/config.json
+++ b/claude-hooks/config.json
@@ -12,7 +12,7 @@
     "fallbackEnabled": false,
     "http": {
       "endpoint": "http://127.0.0.1:8000",
-      "apiKey": "auto-detect",
+      "apiKey": "",
       "healthCheckTimeout": 3000,
       "useDetailedHealthCheck": true
     },
--- a/claude-hooks/config.template.json
+++ b/claude-hooks/config.template.json
@@ -5,7 +5,7 @@
     "fallbackEnabled": false,
     "http": {
       "endpoint": "https://your-server:8443",
-      "apiKey": "auto-detect",
+      "apiKey": "",
       "healthCheckTimeout": 3000,
       "useDetailedHealthCheck": true
     },
```
- **Lesson**: Sentinel flags must never overlap with valid data domains. Unconfigured credentials must be stored as empty strings or `null`.

---

### Incident 3: Ghost Parameter Contract Decoupling in Memory Profiling (BUG-SCHEMA-03)
- **Context**: Tool Schema Registry & Implementation (`src/mcp_memory_service/tools/registry.py`)
- **What Was Expected**: The tool definition for `memory_bootstrap_profile` exposed a `project_id` parameter to isolate profiling memories by project. Clients providing this argument expected project-isolated output.
- **What Actually Happened**: The handler implementation discarded `project_id`. The profile aggregated memories globally across the entire database, mixing credentials, keys, and architectural summaries across project boundaries.
- **Evidence in Repo**: Issue `#2163`, PR `#2164`.
- **Root Cause**: The schema was updated with speculative properties ahead of the backend implementation. The tool handler extracted only select keys and discarded unfamiliar arguments without verification.
- **Remediation Code Diff**:
```diff
--- a/src/mcp_memory_service/tools/registry.py
+++ b/src/mcp_memory_service/tools/registry.py
@@ -1347,9 +1347,6 @@ TOOL_DEFINITIONS = [
             "properties": {
                 "agent_ids": {
                     "type": "array",
                     "items": {"type": "string"},
                     "description": "Unique identifiers of the agents to profile"
                 },
-                "project_id": {
-                    "type": "string",
-                    "description": "Optional project scope identifier"
-                },
                 "task_summary": {
```
- **Lesson**: Do not publish speculative interfaces. If an argument is unhandled, it must not be present in public tool definitions.

---

### Incident 4: Arbitrary Remote Code Execution via Deserialization in Protocol Parsing (BUG-SEC-04)
- **Context**: MCP Network Payload Parser (`claude-hooks/core/topic-change.js`, `claude-hooks/core/memory-retrieval.js`)
- **What Was Expected**: Node.js client hooks querying the Python MCP server needed to parse stringified Python dictionary representations returned inside tool response envelopes.
- **What Actually Happened**: The hook processed responses containing Python representations (such as single-quoted dict keys, `True`, `False`, `None`) by feeding the text directly into JavaScript's `eval()`. A compromised or spoofed server response could execute arbitrary shell commands inside the client runtime.
- **Evidence in Repo**: Refactored in `topic-change.js` and `memory-retrieval.js`.
- **Root Cause**: Handling differences between Python literal serialization (`str(dict)`) and JSON formatting via `eval()` instead of structural parsing.
- **Remediation Code Diff**:
```diff
--- a/claude-hooks/core/topic-change.js
+++ b/claude-hooks/core/topic-change.js
@@ -118,7 +118,12 @@ function parseMemoryResults(result) {
             const resultsMatch = text.match(/'results':\s*(\[[\\s\\S]*?\])/);
             if (resultsMatch) {
-                // INSECURE: eval(resultsMatch[1]);
+                // Convert Python stringified literal safely into valid JSON
+                const sanitized = resultsMatch[1]
+                    .replace(/'/g, '"')
+                    .replace(/\bTrue\b/g, 'true')
+                    .replace(/\bFalse\b/g, 'false')
+                    .replace(/\bNone\b/g, 'null');
+                return JSON.parse(sanitized);
             }
         }
```
- **Lesson**: Never use dynamic execution (`eval()`, `exec()`, `vm.runInContext()`) to parse network payloads. Normalize data formats through strict deterministic sanitizers or require JSON compliance at the wire protocol layer.

---

### Incident 5: Transcript Scanning Desynchronization on Rapid Agent Prompting (BUG-HOOK-05)
- **Context**: Agent Transcript Hook Scanner (`claude-hooks/core/auto-capture-hook.js`)
- **What Was Expected**: At the end of a tool execution turn, the post-tool hook should identify the current assistant turn and pair it with the corresponding user prompt.
- **What Actually Happened**: If a user submitted a follow-up query before the post-tool hook finished reading the JSONL transcript file, independent scans from the end of the file paired the current assistant response with the newly appended user query ($Q_{n+1} + A_n$), storing misleading context pairs.
- **Evidence in Repo**: Commit review `claude-hooks/core/auto-capture-hook.js: parseTranscript()`.
- **Root Cause**: Scanning for the last user message and the last assistant message using independent, unlinked loops traversing backwards from the end of the transcript.
- **Remediation Code Diff**:
```diff
--- a/claude-hooks/core/auto-capture-hook.js
+++ b/claude-hooks/core/auto-capture-hook.js
@@ -95,24 +95,23 @@ async function parseTranscript(transcriptPath) {
         // Find target assistant turn first
         let assistantIndex = -1;
         let lastAssistant = null;
         for (let i = transcript.length - 1; i >= 0; i--) {
             const msg = transcript[i];
             const role = msg.message?.role || msg.role || msg.type;
             if (role === 'assistant') {
                 const text = extractTextContent(msg.message?.content ?? msg.content);
                 if (text) {
                     lastAssistant = text;
                     assistantIndex = i;
                     break;
                 }
             }
         }
 
+        // Bound user search to indices preceding the targeted assistant turn
         let lastUser = null;
-        for (let i = transcript.length - 1; i >= 0; i--) {
+        if (assistantIndex > 0) {
+            for (let i = assistantIndex - 1; i >= 0; i--) {
                 const msg = transcript[i];
                 const role = msg.message?.role || msg.role || msg.type;
                 if (role !== 'user') continue;
```
- **Lesson**: State reconstruction across append-only event logs must anchor dependent lookups relative to the target entity's index, rather than using unlinked global scans.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Deep Immutability vs. Shallow Object Clones**:
  In `claude-hooks/core/session-start.js`, system profile configurations inherit from a base template. Using shallow mutations (`Object.assign()`, `{ ...config }`) mutates nested HTTP or MCP option dictionaries in place.
  ```javascript
  // DANGEROUS: Nested dictionary mutated globally
  const activeConfig = { ...baseConfig };
  activeConfig.http.apiKey = "custom"; // Alters baseConfig.http.apiKey!

  // SAFE: Strict recursive clone invariant
  const activeConfig = structuredClone(baseConfig);
  activeConfig.http.apiKey = "custom";
  ```
- **The Falsy Zero Hazard in Token Budgets and Latency Profiles**:
  Numeric budget evaluation across `memory_bootstrap_profile` and performance managers encounters edge cases when values are set to `0` (e.g., `max_tokens = 0` to disable output, or `timeoutMs = 0` for immediate evaluation). Using truthy evaluation (`cfg.timeoutMs || 5000`) silently replaces `0` with the default value.
  ```javascript
  // DANGEROUS: Evaluates 0 as falsy, overriding intentional zeros
  const timeout = cfg.timeoutMs || DEFAULT_TIMEOUT_MS;

  // SAFE: Type-explicit numeric verification
  const timeout = Number.isFinite(cfg.timeoutMs) ? cfg.timeoutMs : DEFAULT_TIMEOUT_MS;
  ```

### 2. Infinite Loop & Recursion Guards
- **Transcript Ingestion File Pointers & JSONL Boundaries**:
  Reading streaming transcripts (`parseTranscript` in `auto-capture-hook.js`) without explicit line termination boundaries can trigger unbounded loops on incomplete file flushes.
  ```javascript
  // SAFE: Protected parsing loop with finite termination bounds
  const MAX_LINES_TO_PARSE = 2000;
  let linesProcessed = 0;

  for (const line of content.split(/\r?\n/)) {
      if (++linesProcessed > MAX_LINES_TO_PARSE) {
          console.warn("[auto-capture] Reached max transcript parsing threshold, truncating");
          break;
      }
      const trimmed = line.trim();
      if (!trimmed) continue;
      // Protected deserialization avoids crashing the agent loop on malformed lines
      try {
          const entry = JSON.parse(trimmed);
          transcript.push(entry);
      } catch {
          continue; // Discard partial or corrupted write buffers
      }
  }
  ```
- **Cyclic Node Traversals in Graph Auto-Consolidation**:
  Consolidating related memories via semantic links can enter infinite loops if cyclic graph relationships are created (e.g., Memory A $\rightarrow$ derives $\rightarrow$ Memory B $\rightarrow$ derives $\rightarrow$ Memory A). The consolidation engine enforces depth limits and tracks visited sets:
  ```python
  def traverse_knowledge_lineage(start_hash: str, graph: dict[str, list[str]], max_depth: int = 10) -> set[str]:
      visited: set[str] = set()
      stack: list[tuple[str, int]] = [(start_hash, 0)]
      
      while stack:
          curr_hash, depth = stack.pop()
          if curr_hash in visited:
              continue
          if depth > max_depth:
              continue
          visited.add(curr_hash)
          for neighbor in graph.get(curr_hash, []):
              if neighbor not in visited:
                  stack.append((neighbor, depth + 1))
      return visited
  ```

### 3. UI & UX Micro-Mechanics
- **Terminal Stdio Deserialization Starvation**:
  When communicating over stdio MCP hooks (`readStdin` in `auto-capture-hook.js` and `permission-request.js`), agent orchestrators may hold the input pipe open without closing it (`stdin.on('end')` never fires), or close it immediately without writing.
  ```javascript
  // SAFE: Guarded stdio stream reader with deterministic timeout races
  async function readStdinSafe(timeoutMs = 1000) {
      return new Promise((resolve, reject) => {
          let buffer = '';
          let timer = null;

          const onReadable = () => {
              let chunk;
              while ((chunk = process.stdin.read()) !== null) {
                  buffer += chunk;
              }
          };

          const onEnd = () => {
              cleanup();
              resolve(buffer);
          };

          const onError = (err) => {
              cleanup();
              reject(err);
          };

          const cleanup = () => {
              if (timer) clearTimeout(timer);
              process.stdin.removeListener('readable', onReadable);
              process.stdin.removeListener('end', onEnd);
              process.stdin.removeListener('error', onError);
          };

          process.stdin.setEncoding('utf8');
          process.stdin.on('readable', onReadable);
          process.stdin.on('end', onEnd);
          process.stdin.on('error', onError);

          timer = setTimeout(() => {
              cleanup();
              // Fail open with empty object to prevent blocking the agent process
              resolve(buffer.length > 0 ? buffer : '{}');
          }, timeoutMs);
      });
  }
  ```

### 4. Backend Concurrency & Memory Safety
- **TOCTOU Race Condition in File-Flag Multi-Process Initialization**:
  Multiple concurrent agent sub-processes may execute `session-end-harvest.js` simultaneously. Checking whether the first-run marker exists before creating it introduces a race condition where multiple processes attempt creation:
  ```javascript
  // DANGEROUS: Time-of-check to time-of-use vulnerability
  if (!fs.existsSync(flagPath)) {
      // Preemption here allows a second process to also observe non-existence
      fs.writeFileSync(flagPath, new Date().toISOString());
      runFirstHarvestSetup();
  }

  // SAFE: Atomic file creation invariant using POSIX exclusive write flags
  async function claimFirstRunLock(flagPath) {
      try {
          // 'wx' flag causes open to fail if the path already exists
          const handle = await fs.open(flagPath, 'wx');
          await handle.writeFile(new Date().toISOString() + '\n', 'utf8');
          await handle.close();
          return true; // Lock claimed successfully
      } catch (err) {
          if (err.code === 'EEXIST') {
              return false; // Already claimed by a concurrent worker
          }
          throw err;
      }
  }
  ```

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Punctuation Stripping in Natural Language Transcript Chunking**:
  Naively splitting transcripts on punctuation (`content.split(/[.!?]+/`) breaks on version numbers (e.g., `v13.2.2`), file extensions (`sqlite-vec.db`), and abbreviations (`e.g.`, `i.e.`), corrupting extracted memory sentences.
  ```javascript
  // DANGEROUS: Splits version strings and technical identifiers
  const sentences = content.split(/[.!?]+/);

  // SAFE: Boundary-aware natural sentence tokenizer
  function tokenizeSentencesSafe(text) {
      // Split on punctuation only when followed by whitespace and a capital letter
      return text
          .split(/(?<=[.!?])\s+(?=[A-Z0-9])/g)
          .map(s => s.trim())
          .filter(s => s.length >= 20);
  }
  ```

---

## 5. The 9 Deep Learning Dimensions

### Dimension 1: Architecture
The architecture cleanly decouples the transport layer, domain coordinator, and storage targets:
- **Decoupled Transports**: The core `MemoryService` does not know whether an invocation originated from an HTTP route, an MCP JSON-RPC tool call, or a CLI command.
- **Store Partitioning**: The service implements partition isolation (`store: str = "default"`). The system isolates developer operational notes, project architectures, and shared libraries by scoping queries to specific sub-partitions, while supporting cross-partition searches (`store="all"`).
- **Asynchronous Dual-Phase Lifecycle**: Real-time read/write paths maintain $\approx 5\text{ ms}$ latencies by bypassing heavy natural language processing. Semantic clustering, contradiction resolution, and ranking execute in decoupled background scheduler processes (`APScheduler`).

### Dimension 2: Core Abstractions
- `MemoryService`: Domain orchestrator coordinating ingestion, partitioning, contextual search, and consolidation.
- `BaseStorage`: Abstract Base Class defining synchronous and asynchronous contracts for backends (`sqlite-

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
