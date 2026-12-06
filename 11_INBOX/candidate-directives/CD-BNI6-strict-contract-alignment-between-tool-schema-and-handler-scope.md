# Candidate Directive: [CD-BNI6] Strict Contract Alignment Between Tool Schema and Handler Scope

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
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo-mcp-memory-service-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T09:07:30.198Z`  
> **Learning ID**: `LEARN-EVO-doobidoo-mcp-memory-service-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:07:30.365Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796548050365",
    "title": "Strict Contract Alignment Between Tool Schema and Handler Scope",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "doobidoo-mcp-memory-service-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d0154b97ba1d9cd5c5e13578b38455bac639c6336fa353268fb7c947b9160023"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:07:30.365Z"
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
  "auth_token": "5dc2c1d06b48f4d4f524ffb3b2459ad1fa425c8ee9fb4dedfd32425b1bd5fb3c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
