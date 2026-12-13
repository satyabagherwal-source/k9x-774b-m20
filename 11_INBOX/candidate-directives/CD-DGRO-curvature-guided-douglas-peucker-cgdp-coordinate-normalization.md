# Candidate Directive: [CD-DGRO] Curvature-Guided Douglas-Peucker (CGDP) Coordinate Normalization

<!-- PROVENANCE_START
{
  "source_repository": "hf-xingchen-agi-teleocr-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T09:34:36.127Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xingchen-agi-teleocr-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xingchen-agi-teleocr-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T09:34:36.127Z`  
> **Learning ID**: `LEARN-EVO-hf-xingchen-agi-teleocr-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
Polygon boundary detection tokens for camera-captured, warped documents MUST be normalized to a static absolute integer lattice (e.g., $[0, 1000]$) and MUST pass through curvature-constrained simplification prior to sequence serialization. Invariant polygon point counts per text line MUST NOT exceed a predefined threshold ($K \le 16$) to prevent autoregressive sequence exhaustion.

**WHY**:
Camera-captured document parsing requires handling warped page surfaces. When models emit raw non-simplified polygon contours around curved text lines, visual noise causes point sequence explosions (emitting hundreds of coordinate pairs per line). Because bounding boxes are serialized as discrete tokens (`<|box_start|>(x1,y1)...<|box_end|>`), coordinate token sequences consume the LLM context budget, degrading OCR throughput and triggering attention degradation over multi-column documents.

**WHEN TO APPLY**:
Document parsing systems generating polygon masks, contour bounding boxes, and perspective-corrected spatial coordinates.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import numpy as np
from typing import List, Tuple

def cgdp_simplify_polygon(
    points: List[Tuple[int, int]], 
    epsilon_base: float = 2.0, 
    curvature_weight: float = 0.5,
    max_points: int = 16
) -> List[Tuple[int, int]]:
    """
    Curvature-Guided Douglas-Peucker (CGDP) polygon simplification.
    Maintains structural fidelity of curved text lines while enforcing
    an upper bound on serialized token length.
    """
    if len(points) <= 4:
        return points

    pts = np.array(points, dtype=np.float32)

    def compute_local_curvature(p_prev, p_curr, p_next):
        v1 = p_curr - p_prev
        v2 = p_next - p_curr
        norm1 = np.linalg.norm(v1)
        norm2 = np.linalg.norm(v2)
        if norm1 < 1e-6 or norm2 < 1e-6:
            return 0.0
        cos_theta = np.dot(v1, v2) / (norm1 * norm2)
        return 1.0 - np.clip(cos_theta, -1.0, 1.0)

    def rdp_recursive(pt_list: np.ndarray, eps: float) -> np.ndarray:
        dmax = 0.0
        index = 0
        start, end = pt_list[0], pt_list[-1]
        line_vec = end - start
        line_len = np.linalg.norm(line_vec)
        
        for i in range(1, len(pt_list) - 1):
            if line_len < 1e-6:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:34:36.324Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797154476324",
    "title": "Curvature-Guided Douglas-Peucker (CGDP) Coordinate Normalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xingchen-agi-teleocr-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d3524f175bbeb4399f5da109c97890a0a6a082dc470c6e696461de88ae7975db"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:34:36.324Z"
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
  "auth_token": "85eea45e9eee4bd2690206f50bc07d40055870230900040fd0f6be6424b39f89"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
