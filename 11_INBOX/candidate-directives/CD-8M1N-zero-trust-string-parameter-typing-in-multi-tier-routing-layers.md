# Candidate Directive: [CD-8M1N] Zero-Trust String Parameter Typing in Multi-Tier Routing Layers

<!-- PROVENANCE_START
{
  "source_repository": "doobidoo/mcp-memory-service",
  "source_url": "https://github.com/doobidoo/mcp-memory-service",
  "source_version": "4132641b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-06T09:05:08.507Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-doobidoo-mcp-memory-service",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service) (Revision: `4132641b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-06T09:05:08.507Z`  
> **Learning ID**: `learn-github-doobidoo-mcp-memory-service`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:05:08.505Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796547908505",
    "title": "Zero-Trust String Parameter Typing in Multi-Tier Routing Layers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "doobidoo/mcp-memory-service",
    "source_uri": "https://github.com/doobidoo/mcp-memory-service",
    "source_version": "HEAD",
    "content_hash": "4b6abadc1516b3ca813a5d4c1f7924a762cd80c974e76a044c7b67ccadb039ab"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:05:08.505Z"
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
  "auth_token": "4e2adf0657c37d7624095fd73506eb7ff332ffb208a750641df56f988249a6ba"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
