# Candidate Directive: [CD-SJW8] Defensive Polymorphic Container Unwrapping in Static AST Walkers

<!-- PROVENANCE_START
{
  "source_repository": "bridgecrewio-checkov-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T12:38:40.341Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-bridgecrewio-checkov-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bridgecrewio-checkov-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T12:38:40.341Z`  
> **Learning ID**: `LEARN-EVO-bridgecrewio-checkov-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain L

## Original Learning Payload (100% Preserved)
**RULE**:
When navigating dictionary and sequence hierarchies generated from IaC configuration blocks, inspectors MUST defensively coerce list-wrapped singleton properties before evaluating scalar conditions, while guaranteeing safe fallbacks when target keys contain nested blocks instead of terminal values.

**WHY**:
IaC engines such as Terraform HCL decoders unpack repeated attributes, dynamic blocks, or single-attribute declarations into lists of scalars or lists of dictionaries (e.g., `conf['database_version'][0]`). If an evaluator assumes an attribute is always a bare primitive or unconditionally assumes a non-empty list, it raises `IndexError` or `KeyError` on valid edge configurations, or misses compliant resources completely.

**WHEN TO APPLY**:
Static scanners, HCL parser adapters, and YAML structure decoders traversing heterogeneous dictionaries where properties can be represented either as raw literals or singleton arrays.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Any, Mapping

def unwrap_scalar(container: Mapping[str, Any], key: str, default: Any = None) -> Any:
    """
    Safely retrieves and unwraps a property that may be stored directly 
    as a scalar or wrapped inside a single-element list.
    """
    if not isinstance(container, Mapping):
        return default
    
    val = container.get(key)
    if val is None:
        return default
    
    if isinstance(val, (list, tuple)):
        if len(val) == 0:
            return default
        return val[0]
        
    return val
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER assume list representation without checking length and type
def unsafe_check_ssl_mode(conf):
    # CRASH HAZARD: If ip_configuration is empty, or ssl_mode is missing,
    # or database_version is empty list, this throws IndexError or KeyError.
    db_ver = conf["database_version"][0]
    ssl = conf["settings"][0]["ip_configuration"][0]["ssl_mode"][0]
    return ssl == "ENCRYPTED_ONLY"
```

**VERIFICATION METHOD**:
Execute parameterized unit tests passing empty containers, scalar values, singletons, and missing keys:
```python
import pytest

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T12:38:40.568Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798115920568",
    "title": "Defensive Polymorphic Container Unwrapping in Static AST Walkers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bridgecrewio-checkov-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2726a72916cfaf69420ef7bdeb84653c69e2ae1ecc378d9a793e2a4b95a5ff6a"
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
        "Harvested/verified timestamp recorded: 2026-12-24T12:38:40.568Z"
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
  "auth_token": "a1b47c11daea867755ee3a3ec008c7fc5f4ac5310b99b672c93ef9086ab78c6c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
