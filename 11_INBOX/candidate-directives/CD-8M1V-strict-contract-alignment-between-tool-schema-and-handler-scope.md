# Candidate Directive: [CD-8M1V] Strict Contract Alignment Between Tool Schema and Handler Scope

<!-- PROVENANCE_START
{
  "source_repository": "doobidoo/mcp-memory-service",
  "source_url": "https://github.com/doobidoo/mcp-memory-service",
  "source_version": "4132641b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-06T09:05:08.515Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-doobidoo-mcp-memory-service",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service) (Revision: `4132641b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-06T09:05:08.515Z`  
> **Learning ID**: `learn-github-doobidoo-mcp-memory-service`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:05:08.514Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796547908514",
    "title": "Strict Contract Alignment Between Tool Schema and Handler Scope",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "doobidoo/mcp-memory-service",
    "source_uri": "https://github.com/doobidoo/mcp-memory-service",
    "source_version": "HEAD",
    "content_hash": "35862bd39b97da4028e9ca2ddf60710c8141af1f5ef3e8f6e70a45425ba322f6"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:05:08.514Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "bb1613aa6640ddde01de5cb2be665278987ceb5381663ed2363cff04e8111438"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
