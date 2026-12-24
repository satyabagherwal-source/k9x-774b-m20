# Candidate Directive: [CD-PDF2] Defensive Polymorphic Container Unwrapping in Static AST Walkers

<!-- PROVENANCE_START
{
  "source_repository": "bridgecrewio/checkov",
  "source_url": "https://github.com/bridgecrewio/checkov",
  "source_version": "7604c6bc",
  "license": "Apache-2.0",
  "timestamp": "2026-12-24T12:36:12.206Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bridgecrewio-checkov",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bridgecrewio/checkov](https://github.com/bridgecrewio/checkov) (Revision: `7604c6bc`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-24T12:36:12.206Z`  
> **Learning ID**: `learn-github-bridgecrewio-checkov`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

@pytest.mark.parametrize("payload,expected", [
    ({"key": ["target"]}, "target"),
    ({"key": "target"}, "target"),
    ({"key": []}, None),
    ({}, None),
    ({"key": None}, None),
])
def test_unwrap_scalar_invariants(payload, expected):
    assert unwrap_scalar(payload, "key") == expected
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T12:36:12.206Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798115772206",
    "title": "Defensive Polymorphic Container Unwrapping in Static AST Walkers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bridgecrewio/checkov",
    "source_uri": "https://github.com/bridgecrewio/checkov",
    "source_version": "HEAD",
    "content_hash": "1fc1911a8384cea6cf8f3b719e9f5c9b09af501da887874251eb2c6f813b020a"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-24T12:36:12.206Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "d4b97eee69e4c83a0903ef20ac11a3cfaefabe78c1e4e673ac18a71c25c59ef8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
