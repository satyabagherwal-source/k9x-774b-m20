# Candidate Directive: [CD-SJW8] Guarded Multi-Index Line Number Normalization Across Homogeneous Formats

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
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When extracting line-bounded context slices for diagnostics and suppression verification from unified parsers handling both JSON and YAML, code-slicing logic MUST explicitly adjust for the parser-specific top-level delimiter offsets and strip consecutive comment banners from boundary limits.

**WHY**:
JSON parsers index the opening structural delimiter (`{`) as line 0 or 1, whereas YAML loaders begin indexing keys directly or treat document markers (`---`) and preceding block comments as belonging to the first key's token range. Failure to adjust offsets creates off-by-one errors in snippet extraction, resulting in misplaced suppression comments (`#checkov:skip`), misattributed blame, or `IndexError` crashes on files with leading blank lines or full-file comment headers.

**WHEN TO APPLY**:
Any diagnostic generator or linters extracting source code line windows from raw text buffers based on parser-reported start/end line coordinates.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Tuple, Dict, Any
from checkov.common.models.consts import YAML_COMMENT_MARK

def calculate_context_lines(
    definitions_raw: List[Tuple[int, str]],
    raw_start_line: int,
    raw_end_line: int
) -> Tuple[int, int, List[Tuple[int, str]]]:
    """
    Normalizes parser token offsets into precise source code slices,
    neutralizing leading/trailing comments and JSON bracket displacement.
    """
    total_lines = len(definitions_raw)
    if total_lines == 0:
        return 0, 0, []

    start_line = max(1, raw_start_line)
    end_line = min(total_lines, raw_end_line)

    # Detect if file format starts as JSON
    first_line_index = 0
    while first_line_index < total_lines and not definitions_raw[first_line_index][1].strip():
        first_line_index += 1

    if first_line_index < total_lines and definitions_raw[first_line_index][1].strip().startswith("{"):
        start_line += 1
        end_line += 1

    # Adjust boundary for preceding comments
    while start_line > 1:
        prev_line_text = definitions_raw[start_line - 2][1].strip()
        if not prev_line_text or prev_line_text.startswith(YAML_COMMENT_MARK):
            start_line -= 1
        else:
            break

    # Adjust boundary for trailing comments encroaching on boundary end
    while end_line > start_line:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T12:38:40.567Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798115920567",
    "title": "Guarded Multi-Index Line Number Normalization Across Homogeneous Formats",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bridgecrewio-checkov-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0a0b0f0eda4e90bc41ce7f8dea1befd6f84ab2a622a14efc13c8ee339c6b9d68"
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
        "Harvested/verified timestamp recorded: 2026-12-24T12:38:40.567Z"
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
  "auth_token": "fe1e0ef4fa6597a58a378157910b5053025fca31a3a004e0faec62a708272bc6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
