# Candidate Directive: [CD-6OA5] Dual-Message Exception Sanitization and Context Propagation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "Ontos-AI/knowhere",
  "source_url": "https://github.com/Ontos-AI/knowhere",
  "source_version": "323e132d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T08:06:22.829Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ontos-ai-knowhere",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere) (Revision: `323e132d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T08:06:22.829Z`  
> **Learning ID**: `learn-github-ontos-ai-knowhere`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T08:06:22.828Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797926782828",
    "title": "Dual-Message Exception Sanitization and Context Propagation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Ontos-AI/knowhere",
    "source_uri": "https://github.com/Ontos-AI/knowhere",
    "source_version": "HEAD",
    "content_hash": "1a6683ba03b3896220bbad233b20676e1c53c083a04f51236c66f1794010e7a7"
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
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-22T08:06:22.828Z"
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
  "auth_token": "29e505a223309f17b59d0acd0af3bd3959832e282e642c735c7575d8b2b8f3e7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
