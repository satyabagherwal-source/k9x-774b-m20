# Candidate Directive: [CD-UWCD] Deep Structural Schema Filter Decoupling Rule

<!-- PROVENANCE_START
{
  "source_repository": "bridgecrewio-checkov-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T08:32:07.591Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-bridgecrewio-checkov-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bridgecrewio-checkov-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T08:32:07.591Z`  
> **Learning ID**: `LEARN-EVO-bridgecrewio-checkov-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T08:32:07.740Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796113927740",
    "title": "Deep Structural Schema Filter Decoupling Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bridgecrewio-checkov-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "dd74c825005191dbc4133c7532aaa4f6a2f08441d76b6bd14fd58440d53f9207"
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
        "Harvested/verified timestamp recorded: 2026-12-01T08:32:07.740Z"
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
  "auth_token": "a3a070a60164f2ab19ffd0ee445732eb9a867d643df6d5d45fb313230fdc8c6f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
