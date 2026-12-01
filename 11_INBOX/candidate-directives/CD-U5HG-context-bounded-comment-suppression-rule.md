# Candidate Directive: [CD-U5HG] Context-Bounded Comment Suppression Rule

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

    return {
        "start_line": start_line,
        "end_line": end_line,
        "code_lines": code_lines,
        "skipped_checks": skipped_checks,
    }
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Whole-file regex or sticky suppression flags that bleed across resources
def collect_suppressions_leaky(file_content: str, current_check_id: str) -> bool:
    # BUG: If any line in the file has a skip pragma, all resources match
    if f"#checkov:skip={current_check_id}" in file_content:
        return True
    return False
```

**VERIFICATION METHOD**:
Verify using boundary collision unit tests:
```python
def test_suppression_isolation_between_adjacent_resources():
    raw_lines = [
        (1, "resource \"aws_s3_bucket\" \"vuln\" {\n"),
        (2, "  bucket = \"insecure-bucket\"\n"),
        (3, "}\n"),
        (4, "resource \"aws_s3_bucket\" \"skipped\" {\n"),
        (5, "  # checkov:skip=CKV_AWS_18:Temporary test\n"),
        (6, "  bucket = \"secure-bucket\"\n"),
        (7, "}\n"),
    ]
    vuln_block = {"start_line": 1, "end_line": 3}
    skipped_block = {"start_line": 4, "end_line": 7}

    ctx_vuln = create_resource_context(raw_lines, vuln_block)
    ctx_skipped = create_resource_context(raw_lines, skipped_block)

    assert "CKV_AWS_18" not in ctx_vuln["skipped_checks"], "Suppression leaked backward into prior resource!"
    assert "CKV_AWS_18" in ctx_skipped["skipped_checks"], "Suppression not detected in target resource!"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T08:31:32.930Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796113892930",
    "title": "Context-Bounded Comment Suppression Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bridgecrewio/checkov",
    "source_uri": "https://github.com/bridgecrewio/checkov",
    "source_version": "HEAD",
    "content_hash": "0726e6ed35a769af4bdd4f888cc0cd036f89d6388f0661ea3dbe5421ac1da1f0"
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
        "Harvested/verified timestamp recorded: 2026-12-01T08:31:32.930Z"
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
  "auth_token": "d8d820a21d257946a83e7d27788ae63a40bd5f306d9645a1cac20da37826b826"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
