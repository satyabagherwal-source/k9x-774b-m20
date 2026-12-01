# Candidate Directive: [CD-U5HH] Deep Structural Schema Filter Decoupling Rule

<!-- PROVENANCE_START
{
  "source_repository": "bridgecrewio/checkov",
  "source_url": "https://github.com/bridgecrewio/checkov",
  "source_version": "f77bbb86",
  "license": "Apache-2.0",
  "timestamp": "2026-12-01T08:31:32.933Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bridgecrewio-checkov",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bridgecrewio/checkov](https://github.com/bridgecrewio/checkov) (Revision: `f77bbb86`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-01T08:31:32.933Z`  
> **Learning ID**: `learn-github-bridgecrewio-checkov`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
Static analysis ingest gates MUST NOT drop, skip, or reject parsing of structured definitions based on strict, non-exhaustive schema validators that reject unmodeled fields, unless the schema failure prevents AST generation. Unknown attributes MUST be preserved in an open catch-all map (`additionalProperties: true`).

**WHY**:
Upstream cloud providers and schema specifications (e.g., GitHub Actions, AWS CloudFormation specs) continuously release new syntax directives (e.g., GitHub introducing `run-name` or changing workflow trigger parameters). If a static analyzer uses strict parsing schemas, encountering an unmodeled but valid property will cause the engine to reject the entire file. Consequently, security scanners miss vulnerabilities in unscanned files, giving developers a false sense of security.

**WHEN TO APPLY**:
Parsers, validators, deserializers, and schema assertion stages for third-party file formats, CI/CD specs, and cloud templates.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Any, Dict
from pydantic import BaseModel, ConfigDict, Field

class LooseSchemaEntity(BaseModel):
    # Enforce known security-relevant fields with high fidelity
    name: str = Field(..., description="Entity name identifier")
    permissions: Dict[str, Any] = Field(default_factory=dict)
    
    # CRITICAL: Preserve unknown, forward-compatible schema constructs
    model_config = ConfigDict(
        extra="allow",
        arbitrary_types_allowed=True,
    )

def safe_parse_definition(raw_payload: Dict[str, Any]) -> LooseSchemaEntity:
    """
    Parses and extracts required fields without dropping definitions 
    that include newly released cloud or platform keywords.
    """
    return LooseSchemaEntity.model_validate(raw_payload)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Strict closed schemas that crash or discard files on novel properties
from pydantic import BaseModel, ConfigDict

class StrictSchemaEntity(BaseModel):
    name: str
    # 'extra="forbid"' drops valid files if platforms introduce fields (e.g. 'run-name')
    model_config = ConfigDict(extra="forbid")
```

**VERIFICATION METHOD**:
Fuzz ingestion pathways with unmodeled keys:
```python
def test_schema_ingest_novel_properties():
    incoming_ast = {
        "name": "deploy-workflow",
        "run-name": "Workflow run by dynamic actor", # Novel field
        "permissions": {"contents": "read"}
    }
    entity = safe_parse_definition(incoming_ast)
    assert entity.name == "deploy-workflow"
    assert getattr(entity, "run-name") == "Workflow run by dynamic actor"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T08:31:32.933Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796113892933",
    "title": "Deep Structural Schema Filter Decoupling Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bridgecrewio/checkov",
    "source_uri": "https://github.com/bridgecrewio/checkov",
    "source_version": "HEAD",
    "content_hash": "d7863560d43e8096482e9ea10dc374aba64b7d9f5b46d8e80759cce55f176ed3"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Harvested/verified timestamp recorded: 2026-12-01T08:31:32.933Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "df85273a94c7b53d2c4549ab181bc69a57ec693b15c9eb2d4ad9c06fc665035a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
