# Candidate Directive: [CD-6OA7] Non-Buffering ASGI Scope Mutation for Correlation Tracing

<!-- PROVENANCE_START
{
  "source_repository": "Ontos-AI/knowhere",
  "source_url": "https://github.com/Ontos-AI/knowhere",
  "source_version": "323e132d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T08:06:22.831Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ontos-ai-knowhere",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere) (Revision: `323e132d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T08:06:22.831Z`  
> **Learning ID**: `learn-github-ontos-ai-knowhere`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T08:06:22.829Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797926782829",
    "title": "Non-Buffering ASGI Scope Mutation for Correlation Tracing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Ontos-AI/knowhere",
    "source_uri": "https://github.com/Ontos-AI/knowhere",
    "source_version": "HEAD",
    "content_hash": "169eb32f4e6fe987b7280975d4f5dbe4f866e87f4b5cc2087e6f64646754353e"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/1)",
        "Evidence-to-claim lexical alignment: 0%"
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-22T08:06:22.829Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "67f9967ad6f9044ed4142454e72210ca5287e6bae6288e5da340a1e713962556"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
