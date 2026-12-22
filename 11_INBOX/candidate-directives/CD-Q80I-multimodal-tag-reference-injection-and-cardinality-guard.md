# Candidate Directive: [CD-Q80I] Multimodal Tag Reference Injection and Cardinality Guard

<!-- PROVENANCE_START
{
  "source_repository": "hf-fastvideo-fasth3-omni-comfy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T09:17:33.906Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-fastvideo-fasth3-omni-comfy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-fastvideo-fasth3-omni-comfy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T09:17:33.906Z`  
> **Learning ID**: `LEARN-EVO-hf-fastvideo-fasth3-omni-comfy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Reference conditioning nodes parsing user-supplied prompts containing ordered multimodal tags (`<Picture N>`, `<Video N>`, `<Audio N>`) MUST enforce an exact, contiguous, 1-indexed cardinality match between parsed token markers and the attached input media tensor buffers. If tag indices do not match the input array index $N \in [1, \text{len}(\text{inputs})]$, or if unreferenced media exists, the node MUST fail during graph validation prior to dispatching model inference.

**WHY**:
Silent tag misalignment causes the vision-language encoder (Qwen3-VL-32B) to bind visual cross-attention keys to null positions or misassign identity attributes (e.g., character face references injected into video motion conditioning slots). Unreferenced buffers consume gigabytes of VRAM in cached attention keys without participating in generation, causing silent OOM on downstream sampling steps.

**WHEN TO APPLY**:
All multimodal reference-to-video / reference-to-image conditioning nodes parsing structured XML/HTML-like tokens in generation prompts.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import re
from typing import List, Any

class MultimodalReferenceValidationError(ValueError):
    """Raised when tag indices and media buffer arrays desynchronize."""
    pass

def validate_multimodal_references(
    prompt: str,
    pictures: List[Any],
    videos: List[Any],
    audios: List[Any]
) -> None:
    """
    Validates exact 1:1 bi-directional matching between ordered prompt tags
    and provided media tensor buffers.
    """
    tag_specs = [
        (r"<Picture\s+(\d+)>", pictures, "Picture"),
        (r"<Video\s+(\d+)>", videos, "Video"),
        (r"<Audio\s+(\d+)>", audios, "Audio")
    ]
    
    for pattern, buffer_list, name in tag_specs:
        matches = [int(m) for m in re.findall(pattern, prompt)]
        expected_count = len(buffer_list) if buffer_list is not None else 0
        
        # Invariant 1: If tags exist, buffer count must match
        if len(matches) != expected_count:
            raise MultimodalReferenceValidationError(
                f"Mismatch in {name} tags: Prompt contains {len(matches)} tags {matches}, "
                f"but received {expected_count} {name} input buffers."
            )
            
        # Invariant 2: Tags must be strictly 1-indexed and contiguous: [1, 2, ..., N]
        if expected_count > 0:
            sorted_indices = sorted(matches)
            expected_indices = list(range(1, expected_count + 1))

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T09:17:34.097Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797931054097",
    "title": "Multimodal Tag Reference Injection and Cardinality Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-fastvideo-fasth3-omni-comfy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e652dfc713859052eb92666b42bd85a5dd9c38298fe06888a7a0873b83ab20aa"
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
        "Harvested/verified timestamp recorded: 2026-12-22T09:17:34.097Z"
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
  "auth_token": "735db8f6976ad6005a64a6e349031cd549385a50c2603a5109ed8376946e7904"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
