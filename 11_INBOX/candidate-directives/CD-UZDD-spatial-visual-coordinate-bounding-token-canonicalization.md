# Candidate Directive: [CD-UZDD] Spatial-Visual Coordinate Bounding Token Canonicalization

<!-- PROVENANCE_START
{
  "source_repository": "hf-radixark-daisyrose-27b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:17:33.688Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-radixark-daisyrose-27b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-radixark-daisyrose-27b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:17:33.688Z`  
> **Learning ID**: `LEARN-EVO-hf-radixark-daisyrose-27b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Multimodal tokenizers parsing bounding boxes and grounded references (`<|object_ref_start|>`, `<|object_ref_end|>`, `<|box_start|>`, `<|box_end|>`) **MUST** treat coordinate parsing as an atomic structural grammar. The parser **MUST NOT** permit raw text string manipulation on bounding coordinates without validating numerical normalization within $[0, 1000)$ or $[0, 1)$ coordinate space bounded by the structural enclosure tokens.

**WHY**:
DaisyRose-27B relies on explicit structural tokens (`248047`, `248048`, `248049`) for visual grounding. Unstructured extraction of bounding box coordinates via naive regex or whitespace splitting breaks down when reinforcement-learned models emit edge-case sub-tokens or negative/overflow coordinate values during complex reasoning rollouts.

**WHEN TO APPLY**:
- Visual reasoning pipelines, grounding agents, UI automation frameworks interacting with vision-language models.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import re
from typing import List, Dict, Any, Optional

class GroundedVisualParser:
    OBJECT_REF_START = "<|object_ref_start|>"
    OBJECT_REF_END = "<|object_ref_end|>"
    BOX_START = "<|box_start|>"
    BOX_END = "<|box_end|>"

    # Matches: <|object_ref_start|>label<|object_ref_end|><|box_start|>(y1,x1),(y2,x2)<|box_end|>
    PATTERN = re.compile(
        re.escape(OBJECT_REF_START) +
        r"(.*?)" +
        re.escape(OBJECT_REF_END) +
        re.escape(BOX_START) +
        r"\s*\(?\s*(\d+)\s*,\s*(\d+)\s*\)?\s*,\s*\(?\s*(\d+)\s*,\s*(\d+)\s*\)?" +
        re.escape(BOX_END)
    )

    @classmethod
    def extract_grounding_annotations(cls, text: str) -> List[Dict[str, Any]]:
        annotations = []
        for match in cls.PATTERN.finditer(text):
            label = match.group(1).strip()
            y1, x1, y2, x2 = map(int, match.groups()[1:])

            # Verify coordinate invariants: [0, 1000] canonical spatial box
            for coord, name in zip((y1, x1, y2, x2), ('y1', 'x1', 'y2', 'x2')):
                if not (0 <= coord <= 1000):
                    raise ValueError(f"Coordinate invariant violated: {name}={coord} outside [0, 1000]")

            if y1 >= y2 or x1 >= x2:
                # Degenerate or inverted bounding box: drop or flag
                continue

            annotations.append({
                "label": label,
                "bbox": [y1, x1, y2, x2],

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:17:33.841Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804253841",
    "title": "Spatial-Visual Coordinate Bounding Token Canonicalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-radixark-daisyrose-27b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5d3ed8882c2970411b8846d33927bbf81a92e5afd58c30c6bd247654fe02b28a"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:17:33.841Z"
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
  "auth_token": "38f45bb34c44a44228c16964cc443e872c4c81fb344415c69ff41a6f19282363"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
