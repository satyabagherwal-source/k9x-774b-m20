# Candidate Directive: [CD-PDF1] Invariant Separation of AST Node Encodings from Semantic Value Checks

<!-- PROVENANCE_START
{
  "source_repository": "bridgecrewio/checkov",
  "source_url": "https://github.com/bridgecrewio/checkov",
  "source_version": "7604c6bc",
  "license": "Apache-2.0",
  "timestamp": "2026-12-24T12:36:12.205Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bridgecrewio-checkov",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bridgecrewio/checkov](https://github.com/bridgecrewio/checkov) (Revision: `7604c6bc`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-24T12:36:12.205Z`  
> **Learning ID**: `learn-github-bridgecrewio-checkov`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing structured configurations (YAML, JSON, HCL) for static policy evaluation, evaluators MUST NEVER perform raw identity or string equality checks against wrapped AST node representations without normalizing them to underlying domain primitives, while preserving token positions (`START_LINE`, `END_LINE`) strictly in a sidecar context.

**WHY**:
Parsers that enrich standard mappings and lists with source code metadata (such as custom `DictNode`, `StrNode`, or PyYAML mark carriers) cause equality comparisons (`node == "Disabled"`, `isinstance(node, str)`) to fail unpredictably when code changes pass through serialization or string transformation passes. Conversely, mutating or stripping node metadata from the parsed tree prevents downstream scanners from extracting accurate source code snippets and evaluating `#checkov:skip` directives.

**WHEN TO APPLY**:
Static analysis frameworks, config validators, schema transfilers, and compiler front-ends where parser nodes carry telemetry (file offsets, comments, byte boundaries) alongside domain values.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Any, Tuple, Dict, List, Optional
from checkov.common.parsers.node import StrNode, DictNode

def get_entity_value_as_string(value: Any) -> str:
    """
    Normalizes complex AST nodes, intrinsic functions, or primitive wrappers
    down to deterministic primitive string values while preserving original 
    underlying AST structures in the AST container.
    """
    if value is None:
        return ""
    if isinstance(value, (str, StrNode)):
        return str(value)
    if isinstance(value, dict):
        # Resolve single-key intrinsic templates (e.g., CloudFormation !Join / !Ref)
        try:
            function_name, func_args = next(iter(value.items()))
        except StopIteration:
            return ""
        if "Join" in function_name and isinstance(func_args, list) and len(func_args) == 2:
            delimiter = str(func_args[0])
            components = [get_entity_value_as_string(item) for item in func_args[1]]
            return delimiter.join(components)
        if isinstance(func_args, list) and len(func_args) > 0:
            return get_entity_value_as_string(func_args[0])
        return get_entity_value_as_string(func_args)
    if isinstance(value, (int, float, bool)):
        return str(value)
    return str(value)
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER directly compare an AST node wrapper against literal primitives
# or rely on implicit casting when dictionaries contain template nodes.
def unsafe_evaluate(resource_conf: dict):
    # CRASH/BUG RISK: If 'ftpsState' is a StrNode with line marks or an intrinsic dict:
    # 1. Equality check might fail if types override __eq__ in unexpected ways
    # 2. Breaks completely if 'ftpsState' is expressed as an expression or variable lookup
    if resource_conf["properties"]["siteConfig"]["ftpsState"] == "Disabled":
        return True
    return False
```

**VERIFICATION METHOD**:
Enforce AST node invariance via type-enforcing unit tests combining YAML/JSON parsed payloads:
```python
def test_ast_node_string_normalization():
    wrapped_str = StrNode("Disabled", start_mark=10, end_mark=10)
    assert get_entity_value_as_string(wrapped_str) == "Disabled"
    assert type(get_entity_value_as_string(wrapped_str)) is str
    
    intrinsic_dict = {"Fn::Join": ["-", [StrNode("prod"), StrNode("app")]]}
    assert get_entity_value_as_string(intrinsic_dict) == "prod-app"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T12:36:12.202Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798115772202",
    "title": "Invariant Separation of AST Node Encodings from Semantic Value Checks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bridgecrewio/checkov",
    "source_uri": "https://github.com/bridgecrewio/checkov",
    "source_version": "HEAD",
    "content_hash": "fb09e9eb0b2eccbe3d5acea4c2d397b1c07c3e8791990a7e882c3b6ec2f49301"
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
        "Harvested/verified timestamp recorded: 2026-12-24T12:36:12.202Z"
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
  "auth_token": "da5abb893573c6c3c2547dead1f03c20af9340991556e832bdcb58e632fdc720"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
