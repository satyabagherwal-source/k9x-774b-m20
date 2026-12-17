# Candidate Directive: [CD-31ZA] Monotonic Ordered-Index Interval Intersect Rule

<!-- PROVENANCE_START
{
  "source_repository": "doobidoo-mcp-memory-service-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T08:09:12.436Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-doobidoo-mcp-memory-service-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo-mcp-memory-service-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T08:09:12.436Z`  
> **Learning ID**: `LEARN-EVO-doobidoo-mcp-memory-service-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing text streams to extract syntax tokens (e.g., Markdown section headers, regex tags) while masking out protected ranges (e.g., code fences, raw string literals), you MUST NOT execute nested linear searches ($O(N \times M)$) across the raw spans. Instead, you MUST compute the non-overlapping exclusion spans upfront in text-order and maintain a monotonically advancing exclusion pointer in a single linear pass ($O(N + M)$).

**WHY**:
Running a nested scan where every identified boundary match iterates over every exclusion range results in quadratic performance degradation on moderately sized documents. In `chunker.py`, checking 8,000 headers against fences took 6.7 seconds with nested iteration. A monotonic single-pass pointer reduced the ingestion time to 0.03 seconds (a 223x speedup) while eliminating Denial of Service (ReDoS / algorithmic starvation) risks on large documents.

**WHEN TO APPLY**:
Any text-processing engine, code parser, AST scanner, markdown chunker, or log sanitizer where discrete target tokens must be ignored if they fall within dynamic exclusion boundaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import re
from typing import List, Tuple

def extract_tokens_outside_exclusion_spans(
    text: str,
    target_regex: re.Pattern,
    exclusion_regex: re.Pattern
) -> List[re.Match]:
    """
    Extract target matches guaranteed not to fall within any exclusion spans,
    using a monotonic linear sweep. Invariant: Both targets and exclusions are in text order.
    """
    # 1. Collect non-overlapping exclusion ranges in strict ascending text order
    exclusion_spans: List[Tuple[int, int]] = []
    for match in exclusion_regex.finditer(text):
        exclusion_spans.append((match.start(), match.end()))

    valid_matches: List[re.Match] = []
    exclusion_index = 0
    num_exclusions = len(exclusion_spans)

    # 2. Iterate targets and advance exclusion pointer monotonically
    for match in target_regex.finditer(text):
        m_start = match.start()

        # Advance pointer past all exclusion spans that ended before this match start
        while exclusion_index < num_exclusions and exclusion_spans[exclusion_index][1] <= m_start:
            exclusion_index += 1

        # Check if the current match starts inside an active exclusion span
        if exclusion_index < num_exclusions and exclusion_spans[exclusion_index][0] <= m_start:
            # Token falls inside the masked span; reject
            continue

        valid_matches.append(match)

    return valid_matches
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:09:12.644Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797494952644",
    "title": "Monotonic Ordered-Index Interval Intersect Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "doobidoo-mcp-memory-service-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "42fe027490086477ec3600868a50ed3a6d4d8a8ea926c1a8ade147ce80b8ba7a"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:09:12.645Z"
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
  "auth_token": "9fb5057ee08102dc2e36e871e38615dc41a0d82ae2f6524ddc2efb7f5be2c184"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
