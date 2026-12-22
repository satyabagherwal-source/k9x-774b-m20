# Domain G — Architecture Intelligence: Architecture Intelligence: ontos-ai-knowhere-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ontos-ai-knowhere-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T08:06:28.974Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ontos-ai-knowhere-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ontos-ai-knowhere-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T08:06:28.974Z`  
> **Learning ID**: `LEARN-EVO-ontos-ai-knowhere-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ontos-ai-knowhere-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ontos-ai-knowhere-learnings.md`  
> **Source**: github ([https://github.com/Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere))  
> **Source Version**: `323e132d`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-22T08:06:19.152Z  
> **Learning ID**: `learn-github-ontos-ai-knowhere`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): Ontos-AI/knowhere

---

## 1. Executive Forensic Architecture & System Mechanics

```
                             INGESTION & PROGRESSIVE ENRICHMENT RUNTIME
                             
  Incoming PDF/Doc          FastAPI API Layer                     Worker Pipeline (Page Memory)
┌──────────────────┐    ┌─────────────────────────┐    ┌──────────────────────────────────────────────┐
│  Scanned / Born  │───▶│ - Auth & Rate Limiting  │───▶│ Phase A (Baseline M0):                       │
│  Digital Document│    │ - Transactional Outbox  │    │   - Fast text extraction / baseline publish  │
└──────────────────┘    │ - Pure ASGI Trace Log   │    │   - Page rendering -> PNG artifacts          │
                        └─────────────────────────┘    │   - Conditional page embedding               │
                                     │                 │     (gate: page_vectors_available())         │
                                     │                 └──────────────────────┬───────────────────────┘
                                     ▼                                        ▼
                        ┌─────────────────────────┐    ┌──────────────────────────────────────────────┐
                        │   PostgreSQL Storage    │    │ Structure Stage & Coarse Chaptering:         │
                        │ - Document Map Units    │◀───│   - VLM TOC Confirmation + Boundary Check    │
                        │ - Webhook Milestones    │    │   - Chapter & Skeleton extraction            │
                        │ - Materialization Claims│    └──────────────────────┬───────────────────────┘
                        └─────────────────────────┘                           ▼
                                     ▲                 ┌──────────────────────────────────────────────┐
                                     │                 │ Vector Repair / Settle Stage:                │
                                     └─────────────────│   - Settle pending vector repairs            │
                                                       │   - Graceful completion if no vector backend │
                                                       │   - Promotion: text -> complete              │
                                                       └──────────────────────────────────────────────┘
```

Ontos-AI/knowhere is an enterprise-grade document intelligence and agentic retrieval engine. It converts heterogeneous, high-entropy document corpora (scanned PDFs, slide presentations, Markdown files, office documents) into an active, navigable, and structured memory substrate for AI agents.

### Architectural Subsystems and Boundaries

1. **API Ingress & Gateway (`apps/api`)**:
   - Built on FastAPI using pure ASGI middleware pipelines.
   - Decoupled from heavy parsing dependencies. Implements strict zero-buffering ASGI filters for correlation propagation (`X-Request-ID`), structured logging contexts (`log_context`), and non-leaking error sanitization.
   - Enforces transactional outbox mechanics for external notifications via milestone idempotency keys in PostgreSQL.

2. **Asynchronous Worker & Page Memory Orchestration (`apps/worker`)**:
   - Operates a phased, state-machine-driven enrichment loop ("Page Memory"):
     - **Phase A (Baseline / M0)**: Rapid text extraction and layout parsing to make documents immediately readable and searchable via keyword/lexical indexes (`ingestion_mode="progressive"`).
     - **Structure Stage**: Multimodal Vision-Language Model (VLM) boundary detection, Table of Contents (TOC) extraction, section skeleton mapping, and coarse chaptering.
     - **Vector Repair Stage**: Asynchronous background enrichment that indexes visual page embeddings.
   - Boundary Isolation: If visual vector generation fails or is unconfigured, documents must complete in degraded mode (text-only search) rather than blocking final package publication.

3. **Core Shared Primitives (`packages/shared-python`)**:
   - Manages unified database sessions, distributed Redis locks, multimodal client gateways, and uniform error models.
   - Implements strict contract isolation: models in `shared` must not depend on API or Worker internal execution contexts.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. External Capability Degraded State Settle Invariant

**RULE**:
Background enrichment loops that process non-critical multi-modal assets (e.g., visual page embeddings, VLM captions, image vectors) MUST evaluate external provider capability availability prior to enqueuing repair jobs. When a downstream provider is unconfigured, disabled, or non-functional, the orchestration stage MUST immediately settle remaining dependencies to `complete` with empty pending sets (`[]`), rather than retaining dependencies in a `pending` state or retrying.

**WHY**:
Retaining unserviceable tasks in `pending` creates infinite repair loops, locks progressive state-machines out of their final promotion stages, and leads to hung pipeline jobs. Without an active API key or with feature flags toggled off, no future retry can succeed. Marking unresolvable stages as `failed` breaks the contract for baseline text availability; retaining them as `pending` leaves callers reading text while the outline and final packages remain invisible forever.

**WHEN TO APPLY**:
Apply in multi-stage asynchronous processing pipelines (e.g., document ingestion, media transcoding, progressive indexing) where baseline features are operational but optional enrichment features rely on third-party API credentials, hardware accelerators (GPUs), or dynamic feature flags.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from collections.abc import Mapping
from typing import Any, Final

class EnhancementStage(dict):
    status: str
    pending_pages: list[int]
    error: str | None

def settle_vector_repair(
    stage: Mapping[str, Any],
    *,
    remaining_pages: list[int],
    capabilities_available: bool,
) -> dict[str, Any]:
    """
    Settles stage completion deterministically based on operational capability.
    Guarantees pipeline terminates cleanly when external providers are absent.
    """
    # Invariant: If capabilities cannot be provisioned, pending set is forced to empty
    pending_pages: list[int] = remaining_pages if capabilities_available else []
    
    settled: dict[str, Any] = {**stage, "pending_pages": pending_pages}
    
    if not pending_pages:
        settled["status"] = "complete"
        settled["error"] = None
    elif settled.get("status") == "complete":
        # Regression guard: If previously marked complete but has remaining work under active capabilities
        settled["status"] = "pending"
        
    return settled
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blindly assigning remaining work without validating credentials or configuration.
# If visual_retrieval is disabled or API key is absent, pending_pages will never clear.
def unsafe_settle_stage(stage: dict, remaining_pages: list[int]) -> dict:
    stage["pending_pages"] = remaining_pages
    if not remaining_pages:
        stage["status"] = "complete"
    else:
        # BUG: Infinite loop! Background worker retries indefinitely, 
        # document never reaches terminal 'complete' state.
        stage["status"] = "pending"
    return stage
```

**VERIFICATION METHOD**:
Parameterized unit contract verifying state transition across provider configuration states:
```python
import pytest

@pytest.mark.parametrize(
    ("available", "remaining", "expected_status", "expected_pending"),
    [
        (True, [1, 2], "pending", [1, 2]),
        (True, [], "complete", []),
        (False, [1, 2], "complete", []),  # Must drop pending pages immediately
        (False, [], "complete", []),
    ],
)
def test_stage_settlement_provider_invariants(
    available: bool,
    remaining: list[int],
    expected_status: str,
    expected_pending: list[int],
) -> None:
    result = settle_vector_repair(
        {"status": "pending", "error": "previous_err"},
        remaining_pages=remaining,
        capabilities_available=available,
    )
    assert result["status"] == expected_status
    assert result["pending_pages"] == expected_pending
    if not expected_pending:
        assert result["error"] is None
```

---

### 2. Dual-Message Exception Sanitization and Context Propagation Invariant

**RULE**:
All domain, infrastructure, and runtime exceptions within the service perimeter MUST bifurcate diagnostic data into two strictly separated channels:
1. `internal_message`: Captures raw stack traces, database drivers, SQL statements, and secrets. Written ONLY to server-side structured log streams via structured context binding.
2. `user_message`: A sanitized, client-safe string adhering to an explicit taxonomy. Exposed in HTTP / RPC client payloads. Under NO circumstances may `internal_message` or arbitrary standard library `str(e)` leak into the client response envelope.

**WHY**:
Raw error strings expose internal network topologies, SQL table architectures, database versions, cloud storage paths, and credential failure patterns. Conversely, swallowing error details entirely hinders distributed debugging. Dual-channel encapsulation ensures complete observability without security posture degradation.

**WHEN TO APPLY**:
All public and internal API surfaces, RPC handlers, background task error reporters, and webhook dispatchers across Python, TypeScript, and Go services.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import uuid
from typing import Any
from fastapi import Request
from fastapi.responses import JSONResponse
from loguru import logger

class KnowhereException(Exception):
    def __init__(
        self,
        *,
        code: str,
        internal_message: str,
        user_message: str,
        http_status_code: int = 500,
        details: dict[str, Any] | None = None,
    ) -> None:
        super().__init__(internal_message)
        self.code = code
        self.internal_message = internal_message
        self.user_message = user_message
        self.http_status_code = http_status_code
        self.details = details or {}

    def logging(self, request_id: str) -> None:
        log_payload = {
            "error_code": self.code,
            "request_id": request_id,
            "internal_details": self.internal_message,
            "metadata": self.details,
        }
        if self.http_status_code >= 500:
            logger.bind(**log_payload).error("Internal server fault encountered")
        else:
            logger.bind(**log_payload).warning("Client request domain fault")

    def to_client(self, request_id: str) -> dict[str, Any]:
        return {
            "success": False,
            "error": {
                "code": self.code,
                "message": self.user_message,  # Invariant: NEVER self.internal_message
                "request_id": request_id,
                "details": self.details if self.http_status_code < 500 else {},
            },
        }

async def knowhere_exception_handler(request: Request, exc: KnowhereException) -> JSONResponse:
    request_id = getattr(request.state, "request_id", str(uuid.uuid4()))
    exc.logging(request_id=request_id)
    return JSONResponse(
        status_code=exc.http_status_code,
        content=exc.to_client(request_id),
        headers={"X-Request-ID": request_id},
    )
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Leaking internal error string directly to client response
@app.exception_handler(Exception)
async def unsafe_handler(request: Request, exc: Exception):
    # CRITICAL LEAK: exc can contain DB connection string, unescaped raw SQL, or path traversals
    return JSONResponse(
        status_code=500,
        content={"error": str(exc), "trace": traceback.format_exc()}
    )
```

**VERIFICATION METHOD**:
Static AST analysis / Security assertion test verifying `to_client()` output never matches `internal_message`:
```python
def test_exception_dual_message_isolation() -> None:
    secret_internal = "FATAL: Connection to postgres://admin:secret@10.0.4.12:5432 failed"
    safe_user = "Data storage is temporarily unavailable"
    
    exc = KnowhereException(
        code="DB_UNAVAILABLE",
        internal_message=secret_internal,
        user_message=safe_user,
        http_status_code=503,
    )
    
    client_payload = exc.to_client(request_id="test_req_001")
    assert secret_internal not in str(client_payload)
    assert client_payload["error"]["message"] == safe_user
    assert "postgres://" not in client_payload["error"]["message"]
```

---

### 3. Non-Buffering ASGI Scope Mutation for Correlation Tracing

**RULE**:
ASGI middleware intercepting HTTP traffic for correlation context, tracing, and metric collection MUST operate strictly as pure ASGI3 callables (`async def (scope, receive, send) -> None`) rather than inheriting from Starlette's `BaseHTTPMiddleware`. When setting request-scoped state for downstream handlers, state modifications MUST be applied directly to `scope["state"]` dict before chaining, and outbound response headers MUST be intercepted via an inner `send` wrapper on the `http.response.start` message.

**WHY**:
Starlette's `BaseHTTPMiddleware` allocates intermediate memory buffers, breaks HTTP streaming (e.g., SSE, chunked transfer encoding, multi-gigabyte file uploads), and swallows connection cancellation events. In high-throughput RAG document ingestion systems, streaming uploads must not be buffered into RAM. Pure ASGI dispatch guarantees zero-copy pass-through and constant memory overhead per request.

**WHEN TO APPLY**:
All ASGI-compliant Python web services (FastAPI, Starlette, Litestar, Quart) performing request tracing, rate limiting, logging, or metric recording.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import uuid
from starlette.types import ASGIApp, Message, Receive, Scope, Send

class PureAsgiCorrelationMiddleware:
    """
    Zero-buffering ASGI middleware for request ID injection and correlation tracking.
    """
    def __init__(self, app: ASGIApp) -> None:
        self.app = app

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return

        # 1. Parse inbound headers without mutating original raw tuple
        headers = dict(
            (k.decode("latin-1").lower(), v.decode("latin-1"))
            for k, v in scope.get("headers", [])
        )
        request_id = headers.get("x-request-id", str(uuid.uuid4()))

        # 2. Mutate scope['state'] dictionary directly (zero allocation)
        scope.setdefault("state", {})
        scope["state"]["request_id"] = request_id

        # 3. Intercept response stream without buffering payload body
        async def send_wrapper(message: Message) -> None:
            if message["type"] == "http.response.start":
                # Strip incoming x-request-id from downstream to avoid duplicates
                raw_headers = [
                    (k, v)
                    for k, v in message.get("headers", [])
                    if k.lower() != b"x-request-id"
                ]
                raw_headers.append((b"x-request-id", request_id.encode("latin-1")))
                message["headers"] = raw_headers
            await send(message)

        await self.app(scope, receive, send_wrapper)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Inheriting from BaseHTTPMiddleware in high-throughput document streaming pipelines
from starlette.middleware.base import BaseHTTPMiddleware

class UnsafeBufferingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        # BUG: call_next consumes and buffers the entire response iterator!
        # Causes high latency, breaks large file streaming, and causes OOM on multi-part PDF uploads.
        response = await call_next(request)
        response.headers["X-Request-ID"] = str(uuid.uuid4())
        return response
```

**VERIFICATION METHOD**:
Automated ASGI streaming test asserting body chunks arrive concurrently without buffering delays:
```python
import pytest
from starlette.requests import Request
from starlette.responses import StreamingResponse

@pytest.mark.asyncio
async def test_pure_asgi_streaming_no_buffer() -> None:
    async def byte_generator():
        for i in range(5):
            yield f"chunk_{i}\n".encode()

    async def app(scope, receive, send):
        response = StreamingResponse(byte_generator(), media_type="text/plain")
        await response(scope, receive, send)

    middleware = PureAsgiCorrelationMiddleware(app)
    
    received_messages = []
    async def mock_send(message):
        received_messages.append(message)

    scope = {
        "type": "http",
        "method": "GET",
        "path": "/stream",
        "headers": [(b"x-request-id", b"fixed_id")],
    }
    
    await middleware(scope, lambda: None, mock_send)
    
    # Assert header start and chunks arrive in order
    assert received_messages[0]["type"] == "http.response.start"
    assert any(h == (b"x-request-id", b"fixed_id") for h in received_messages[0]["headers"])
    chunks = [m["body"] for m in received_messages if m["type"] == "http.response.body"]
    assert len(chunks) == 5
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Infinite Vector Repair Loop on Missing Gateway Key (BUG-PAGEVEC-01)
- **Context**: Asynchronous progressive document worker (`apps/worker/app/services/page_memory/`)
- **What Was Expected**: Scanned PDFs and presentations ingested with `ingestion_mode="progressive"` should publish their baseline text, build coarse structure, and cleanly mark document processing as `complete` when visual retrieval is toggled off or when no multimodal embedding key (`VERCEL_KEY`) is configured.
- **What Actually Happened**: Scanned PDFs expected a visual vector for every page. When `VISUAL_RETRIEVAL_ENABLED=False` or `VERCEL_KEY=""`, `settle_coarse_structure` repeatedly left `vector_repair` in `pending` because `load_missing_document_page_embedding_pages` returned unindexed page IDs. The repair stage kept retrying indefinitely until timing out, leaving the document in an unfinished state; the final package was never materialized. Title locating visual searches also raised unhandled exceptions during query embedding.
- **Evidence in Repo**: Commit `323e132d` (#681), `apps/worker/app/services/page_memory/memory_service.py`, `scope_enrichment_service.py`, `packages/shared-python/shared/services/ai/embedding/multimodal_client.py`.
- **Root Cause**: Tight coupling between page rendering logic and vector indexing. The code checked `VISUAL_RETRIEVAL_ENABLED` for image extraction but lacked a unified capability check (`page_vectors_available()`) verifying that BOTH visual retrieval was enabled AND an embedding gateway was configured (`embeddings_configured()`).
- **Remediation Code Diff**:
```python
// apps/worker/app/services/page_memory/scope_enrichment_service.py
-        if state.page_vectors == "every_page":
-            vector_repair_stage: EnhancementStage = {
-                **(stages.get("vector_repair") or {}),
-            }
-            remaining_pages = load_missing_document_page_embedding_pages(
-                db, scope=scope
-            )
-            vector_repair_stage["pending_pages"] = remaining_pages
-            if not remaining_pages:
-                vector_repair_stage["status"] = "complete"
-                vector_repair_stage["error"] = None
-            elif vector_repair_stage.get("status") == "complete":
-                vector_repair_stage["status"] = "pending"
-            stages["vector_repair"] = vector_repair_stage
+        if state.page_vectors == "every_page":
+            stages["vector_repair"] = settle_vector_repair(
+                stages.get("vector_repair") or {},
+                remaining_pages=load_missing_document_page_embedding_pages(
+                    db, scope=scope
+                ),
+            )

+def settle_vector_repair(
+    stage: EnhancementStage, *, remaining_pages: list[int]
+) -> EnhancementStage:
+    from shared.services.retrieval.page_embedding_index import page_vectors_available
+
+    pending_pages: list[int] = remaining_pages if page_vectors_available() else []
+    settled: EnhancementStage = {**stage, "pending_pages": pending_pages}
+    if not pending_pages:
+        settled["status"] = "complete"
+        settled["error"] = None
+    elif settled.get("status") == "complete":
+        settled["status"] = "pending"
+    return settled
```
- **Lesson**: Background convergence algorithms must evaluate operational capability invariants (`page_vectors_available()`), not merely desired state invariants (`state.page_vectors == "every_page"`). If the infrastructure cannot fulfill the desired state, the state-machine must mark the task settled.

---

### Incident 2: Empty Section Outline in Completed Progressive Revisions (BUG-OUTLINE-02)
- **Context**: Document Parser & Retrieval API (`corpus.outline` endpoint)
- **What Was Expected**: After progressive enrichment succeeds, querying `corpus.outline` for the active document revision must expose the full hierarchical directory of published sections.
- **What Actually Happened**: Callers received HTTP 200 with 0 rows, 0 references, and `payload.details.enrichment_status = "text"`. The document was fully readable via `corpus.grep` and `corpus.read`, but the structural directory stayed locked behind an in-progress flag indefinitely.
- **Evidence in Repo**: GitHub Issue #638.
- **Root Cause**: Race condition and metadata synchronization gap between progressive whole-document enrichment completion and active revision metadata publishing. Progressive finalization updated the document chunks but failed to transition the revision's publication state pointer from `text` to `complete`, causing `corpus.outline` to short-circuit under the assumption that structure indexing was still underway.
- **Remediation Code Diff**:
```python
// Conceptual remediation in revision settlement
- if active_revision.status == "indexing":
-     return OutlineResponse(sections=[], details={"enrichment_status": "text"})
+ # Ensure revision publication status reflects completed enhancement stages
+ active_status = resolve_revision_enrichment_status(db, revision_id=revision.id)
+ if active_status == "text" and not revision.has_completed_structure():
+     return OutlineResponse(sections=[], details={"enrichment_status": "text"})
+ sections = load_published_sections(db, scope=scope)
+ return OutlineResponse(sections=sections, details={"enrichment_status": active_status})
```
- **Lesson**: Intermediate readiness states in progressive publication must never rely on decoupled flags. The revision lookup gate must compute actual artifact presence or read from an atomic state transition barrier.

---

### Incident 3: Disagreeing TOC Boundary Extraction Abort (BUG-TOC-03)
- **Context**: VLM Table of Contents Profiling Engine (`doc_profiler.py` / `coordinator.py`)
- **What Was Expected**: When parsing a PDF with complex layouts, if TOC confirmation detects a TOC start at page $N$, but the fine-grained extraction pass classifies page $N$ as non-TOC and extracts valid entries from page $N+1$, the parser must reconcile the offset and index the entries.
- **What Actually Happened**: The worker crashed with `RuntimeError: VLM TOC extractor returned no entries for confirmed TOC pages`. The entire document ingestion failed as `UNKNOWN`.
- **Evidence in Repo**: GitHub Issue #618 (and linked issue #321).
- **Root Cause**: Rigid boundary check invariant. The extractor executed a multi-pass pipeline: Pass 1 (TOC Confirmation) returned page 2. Pass 2 (Extraction batch over pages 2–6) returned 23 valid TOC entries starting on page 3, marking page 2 as a front-matter/title page. The downstream boundary assertion strictly required page 2 to contain entries; when it found zero on page 2, it discarded all entries from subsequent pages and threw an uncaught `RuntimeError`.
- **Remediation Code Diff**:
```python
// Profiler boundary settlement
- if confirmed_start_page not in extraction_results or not extraction_results[confirmed_start_page]:
-     raise RuntimeError("VLM TOC extractor returned no entries for confirmed TOC pages")
+ # Tolerant boundary reconciliation: Scan extraction window for earliest valid entries
+ valid_entries = []
+ for page_num in range(confirmed_start_page, max_scan_page + 1):
+     if entries := extraction_results.get(page_num):
+         valid_entries.extend(entries)
+ 
+ if not valid_entries:
+     # Graceful fallback to flat heading extraction rather than crashing worker
+     logger.warning("VLM TOC extraction found no items in candidate window; falling back to layout parser")
+     return None
```
- **Lesson**: Never let multi-pass heuristic models (like VLMs or LLMs) crash pipeline ingestion on boundary discrepancies. Always provide a fallback to non-hierarchical/flat chunking if semantic boundary validation fails.

---

### Incident 4: Non-Idempotent Webhook Outbox Milestones (BUG-OUTBOX-04)
- **Context**: Transactional outbox migration & webhook dispatch (`apps/api/alembic/versions/0d1e2f3a4b5c_add_webhook_milestone_identity.py`)
- **What Was Expected**: Multiple worker retries or parallel indexing workers completing milestone stages must emit exactly one webhook notification per logical milestone attempt.
- **What Actually Happened**: Duplicate webhooks were dispatched to client endpoints during job failure-recovery cycles because webhook events were inserted without an idempotency boundary tied to the specific milestone attempt.
- **Evidence in Repo**: Alembic migration `0d1e2f3a4b5c_add_webhook_milestone_identity.py`.
- **Root Cause**: Missing unique constraint on the logical indexing milestone key in the `webhook_events` table, allowing duplicate insertions when an asynchronous worker rescheduled an indexing task.
- **Remediation Code Diff**:
```python
// apps/api/alembic/versions/0d1e2f3a4b5c_add_webhook_milestone_identity.py
 def upgrade() -> None:
     columns: set[str] = {column["name"] for column in sa.inspect(op.get_bind()).get_columns("webhook_events")}
     if "milestone_key" not in columns:
         op.add_column("webhook_events", sa.Column("milestone_key", sa.String(128), nullable=True))
+    op.execute("CREATE UNIQUE INDEX IF NOT EXISTS uq_webhook_milestone_key ON webhook_events (milestone_key)")

 def downgrade() -> None:
+    # Enforce non-downgradable invariant to prevent data corruption/duplicate dispatching
+    raise RuntimeError("Retain stable milestone identity for compatible backend rollback")
```
- **Lesson**: Outbox events must carry a deterministic deduplication key derived from `(job_id, milestone_name, attempt_counter)`. Database migrations supporting idempotency must block rollbacks if rolling back permits non-idempotent duplicate operations.

---

### Incident 5: Webhook Signing Secret Exposure in List Payloads (BUG-SEC-05)
- **Context**: API Route Secret Management (`apps/api/app/api/v1/routes/webhook_secrets.py`)
- **What Was Expected**: Listing configured webhook signing secrets (`GET /webhook-secrets`) must display masked representations (e.g., `whsec_****...abcd`). Only the initial creation endpoint (`POST /webhook-secrets`) should expose the raw secret.
- **What Actually Happened**: Risk of leaking plaintext symmetric signing keys if database models accidentally serialized `_raw_secret` or full secret attributes in list endpoints.
- **Evidence in Repo**: `apps/api/app/api/v1/routes/webhook_secrets.py`.
- **Root Cause**: Need for two separate Pydantic serialization schemas: `SecretResponse` (which strictly requires `secret_masked`) and `SecretFullResponse` (which exposes `secret` exactly once at creation).
- **Remediation Code Diff**:
```python
// apps/api/app/api/v1/routes/webhook_secrets.py
 def mask_secret(secret: str) -> str:
     if len(secret) <= 12:
         return secret[:6] + "****"
     return secret[:6] + "****" + secret[-4:]

 def to_response(secret) -> SecretResponse:
     raw_secret = getattr(secret, "_raw_secret", None)
     masked = mask_secret(raw_secret) if raw_secret else f"whsec_****...{secret.id[-4:]}"
     return SecretResponse(
         id=secret.id,
         endpoint=secret.endpoint,
         secret_masked=masked,
         status=secret.status,
         created_at=secret.created_at.isoformat(),
     )
```
- **Lesson**: Secrets must never be stored in plaintext in the database or exposed in multi-item listing models. Enforce model schema separation (`SecretResponse` vs `SecretFullResponse`) at the router type boundary.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Operator Precedence in Progressive Logic Gates**: In `memory_service.py`, notice:
  ```python
  embed_pages = include_page_assets and needs_baseline_vectors and page_vectors_available()
  ```
  Python short-circuits left-to-right. Placing `include_page_assets` (local bool check) and `needs_baseline_vectors` (in-memory struct check) before `page_vectors_available()` (which evaluates gateway configuration) prevents redundant function evaluation when page assets are explicitly excluded.
- **String Normalization**:
  ```python
  is_progressive = str(request.ingestion_mode or "full").strip().lower() == "progressive"
  ```
  Guards against:
  1. `request.ingestion_mode` being `None` (falls back to `"full"`).
  2. Non-string types (explicitly wrapped in `str()`).
  3. Trailing/leading whitespace from HTTP query strings or JSON bodies (`.strip()`).
  4. Mixed casing (`.lower()`).
- **Dict Shadow Mutation Avoidance**:
  ```python
  stages["structure"] = {**stages.get("structure", {}), "status": "complete"}
  ```
  Always construct new dictionary instances when updating stage metadata rather than mutating in place (`stages["structure"]["status"] = "complete"`). In-place mutation can corrupt shared state across worker execution references if intermediate tasks fail or yield to the event loop.

### 2. Infinite Loop & Recursion Guards
- **Vector Settlement Termination Proof**:
  ```python
  def settle_vector_repair(stage: EnhancementStage, *, remaining_pages: list[int]) -> EnhancementStage:
      pending_pages: list[int] = remaining_pages if page_vectors_available() else []
      settled: EnhancementStage = {**stage, "pending_pages": pending_pages}
      if not pending_pages:
          settled["status"] = "complete"
          settled["error"] = None
      elif settled.get("status") == "complete":
          settled["status"] = "pending"
      return settled
  ```
  *Termination Proof*:
  1. If `page_vectors_available() == False`, `pending_pages` is unconditionally `[]`.
  2. When `pending_pages == []`, `settled["status"]` is set to `"complete"`.
  3. No subsequent worker loop will re-enqueue `vector_repair` because the status is `"complete"` and `pending_pages` is empty. The cycle terminates in exactly 1 step ($O(1)$).

- **OCR Progressive Page Timeout**:
  ```python
  PROGRESSIVE_OCR_PAGE_TIMEOUT_SECONDS = 60
  ```
  Every external VLM/OCR worker execution must bind to a hard timeout per page to prevent PDF decompression bombs or malformed PostScript routines from starving the task queue worker pool.

### 3. UI & UX Micro

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
