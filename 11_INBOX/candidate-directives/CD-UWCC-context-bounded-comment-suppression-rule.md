# Candidate Directive: [CD-UWCC] Context-Bounded Comment Suppression Rule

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
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Security and static analysis scanners MUST associate suppressions, ignores, and metadata overrides strictly to the topological AST node bounds using start-line and end-line boundaries calculated during parsing. Scanners MUST NOT evaluate suppressions via unbounded whole-file regex scanning or loose global string lookups.

**WHY**:
Global or unanchored comment matching introduces false negative security bypasses. A skip comment (`#checkov:skip=CKV_12:Testing`) placed inside a sandbox resource can inadvertently disable checks for subsequent production blocks if evaluated as a sticky line state or file-level flag. Explicit boundary checks `[start_line - 1 : end_line]` ensure that suppressions are applied only to their target nodes.

**WHEN TO APPLY**:
Static analysis parsers, linting systems, IaC evaluation engines, and AST transformers processing source code with inline ignore pragmas.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from __future__ import annotations
from typing import Any, Dict, List, Tuple
import re

COMMENT_SKIP_PATTERN = re.compile(r"checkov:skip=(?P<id>CKV_[A-Z0-9_]+)\s*(?:\[(?P<suppression_comment>.*?)\])?")

def create_resource_context(
    definition_raw: List[Tuple[int, str]], 
    resource_block: Dict[str, Any], 
    start_line_key: str = "start_line", 
    end_line_key: str = "end_line"
) -> Dict[str, Any]:
    """
    Safely captures AST slice using exact line anchors, avoiding off-by-one errors 
    and ensuring suppression leakage does not bleed into neighboring scopes.
    """
    if start_line_key not in resource_block or end_line_key not in resource_block:
        raise KeyError(f"Resource block lacks explicit AST line markers: {resource_block}")

    start_line: int = resource_block[start_line_key]
    end_line: int = resource_block[end_line_key]

    # Guard against invalid negative lines and inverted bounds
    if start_line < 1 or end_line < start_line or end_line > len(definition_raw):
        raise ValueError(f"Invalid AST boundary interval: [{start_line}, {end_line}] for length {len(definition_raw)}")

    # Isolate exact code slice (1-indexed source converted to 0-indexed slice)
    code_lines: List[Tuple[int, str]] = definition_raw[start_line - 1 : end_line]

    # Evaluate suppressions exclusively within the isolated boundary slice
    skipped_checks: Dict[str, str] = {}
    for line_num, line_content in code_lines:
        match = COMMENT_SKIP_PATTERN.search(line_content)
        if match:
            check_id = match.group("id")
            reason = match.group("suppression_comment") or "No justification provided"
            skipped_checks[check_id] = reason.strip()

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T08:32:07.739Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796113927739",
    "title": "Context-Bounded Comment Suppression Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bridgecrewio-checkov-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9f54072d6692b098f8b81679396aa5be33b41e0f6b686bf6f712bf0e1efd3827"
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
        "Harvested/verified timestamp recorded: 2026-12-01T08:32:07.739Z"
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
  "auth_token": "05eca2d2f630d1fc4ad15f291d46af21bcefe601baed58e0aa60cd66059e59c8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
