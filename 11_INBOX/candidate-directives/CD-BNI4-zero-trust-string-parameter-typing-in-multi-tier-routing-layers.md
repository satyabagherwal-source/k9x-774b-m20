# Candidate Directive: [CD-BNI4] Zero-Trust String Parameter Typing in Multi-Tier Routing Layers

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
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:07:30.363Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796548050363",
    "title": "Zero-Trust String Parameter Typing in Multi-Tier Routing Layers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "doobidoo-mcp-memory-service-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "737fb15623898998d88f52c6e92f379ffe20cb9fe868dcd62e0b280dbbcfc353"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:07:30.363Z"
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
  "auth_token": "058a2037fc96afe5a425870604d22ad8f9bfb95a2771a8af712978b243b2d453"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
