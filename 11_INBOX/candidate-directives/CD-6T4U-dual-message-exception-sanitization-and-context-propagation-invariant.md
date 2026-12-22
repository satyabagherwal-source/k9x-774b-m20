# Candidate Directive: [CD-6T4U] Dual-Message Exception Sanitization and Context Propagation Invariant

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
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ontos-ai-knowhere-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T08:06:28.974Z`  
> **Learning ID**: `LEARN-EVO-ontos-ai-knowhere-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T08:06:29.117Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797926789117",
    "title": "Dual-Message Exception Sanitization and Context Propagation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ontos-ai-knowhere-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d3d7f335ff08cf6a100737a0cefda84fe71536f490c0cf1027cd716dd551e3aa"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-22T08:06:29.117Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "b5363bdd9cca315eb04c8cbfcd5b7db419ee2dd710a0959aa7a6d36abfdaecbc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
