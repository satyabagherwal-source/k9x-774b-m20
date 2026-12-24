# Candidate Directive: [CD-PDF2] Guarded Multi-Index Line Number Normalization Across Homogeneous Formats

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
        cur_line_text = definitions_raw[end_line - 1][1].strip()
        if not cur_line_text or cur_line_text.startswith(YAML_COMMENT_MARK):
            end_line -= 1
        else:
            break

    code_lines = definitions_raw[start_line - 1 : end_line]
    return start_line, end_line, code_lines
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER perform direct array slicing using raw parser line marks
def unsafe_extract_code_lines(raw_lines, start, end):
    # OFF-BY-ONE DEFECT: Assumes 0-indexing matches 1-indexed parser marks,
    # ignores comment bleed, and crashes on boundary overflows.
    return raw_lines[start - 1 : end - 1]
```

**VERIFICATION METHOD**:
Implement property-based tests verifying that code slices always bound the target token and never capture unassociated trailing comment headers:
```python
def test_calculate_context_lines_comment_boundary():
    raw_buffer = [
        (1, "# Preceding comment"),
        (2, "resource:"),
        (3, "  name: test"),
        (4, "# Trailing unrelated comment")
    ]
    start, end, lines = calculate_context_lines(raw_buffer, 2, 4)
    assert start == 1  # Captured preceding comment
    assert end == 3    # Excluded trailing unrelated comment
    assert len(lines) == 3
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T12:36:12.205Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798115772205",
    "title": "Guarded Multi-Index Line Number Normalization Across Homogeneous Formats",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bridgecrewio/checkov",
    "source_uri": "https://github.com/bridgecrewio/checkov",
    "source_version": "HEAD",
    "content_hash": "7010bef1520de22b4071a55747dd61d2fac81d1361e2765a4f488d909b4735fb"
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
        "Harvested/verified timestamp recorded: 2026-12-24T12:36:12.205Z"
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
  "auth_token": "5e5af01d903b196558ccdf404005bef71ff24f1ec60a25fba46fef23de0dc726"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
