# Candidate Directive: [CD-SJW7] Invariant Separation of AST Node Encodings from Semantic Value Checks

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T12:38:40.562Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798115920562",
    "title": "Invariant Separation of AST Node Encodings from Semantic Value Checks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bridgecrewio-checkov-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ece75cd945e5c36577a2df079488672d2477bec137070e579162b24342b4b586"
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
        "Harvested/verified timestamp recorded: 2026-12-24T12:38:40.563Z"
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
  "auth_token": "c5a9c1563122e42cc3a63073b42f52afd5e61cba69d3f03dfd162b31f87bc28a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
