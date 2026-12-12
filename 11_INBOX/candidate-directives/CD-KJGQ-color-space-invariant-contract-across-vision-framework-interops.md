# Candidate Directive: [CD-KJGQ] Color-Space Invariant Contract Across Vision Framework Interops

<!-- PROVENANCE_START
{
  "source_repository": "hf-bingsu-adetailer-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T08:28:26.927Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-bingsu-adetailer-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-bingsu-adetailer-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T08:28:26.927Z`  
> **Learning ID**: `LEARN-EVO-hf-bingsu-adetailer-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When bridging image buffers between Hugging Face/PIL (`RGB`), OpenCV (`BGR`), and PyTorch/Ultralytics (`RGB float32/CHW`), the ingestion and export logic MUST enforce explicit, deterministic channel transposition and memory layout contiguity checks at the exact boundary. Vision pipelines MUST NOT rely on implicit framework color channel assumptions or pass non-contiguous sliced arrays into native C++ extensions.

**WHY**:
Ultralytics' internal plotting and OpenCV functions default to C-order interleaved BGR (`HWC`), whereas PIL expects RGB (`HWC`) and Torch engines expect contiguous planar RGB (`BCHW`). Feeding a BGR NumPy array directly to PIL or downstream diffusion latent encoders causes channel swapping (red/blue channel inversion), resulting in severe chrominance corruption, ruined latent VAE encoding, and silent failure of perceptual losses without throwing an explicit runtime exception. Furthermore, passing non-contiguous memory slices to PyTorch Tensor conversion (`torch.from_numpy`) triggers undefined behavior or immediate tensor instantiation errors.

**WHEN TO APPLY**:
Apply in any Python/C++ computer vision pipeline where input frames traverse across OpenCV, PIL, Hugging Face Hub, Torchvision, or Ultralytics inference modules.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import cv2
import numpy as np
import torch
from PIL import Image
from ultralytics.engine.results import Results

def normalize_and_convert_cv2_to_pil(plotted_bgr_array: np.ndarray) -> Image.Image:
    """Safely transposes OpenCV BGR arrays to contiguous PIL RGB images."""
    if not isinstance(plotted_bgr_array, np.ndarray):
        raise TypeError(f"Expected np.ndarray, got {type(plotted_bgr_array)}")
    
    # Invariant: Must possess 3 color channels
    if plotted_bgr_array.ndim != 3 or plotted_bgr_array.shape[2] != 3:
        raise ValueError(f"Expected 3-channel image (H, W, 3), got shape {plotted_bgr_array.shape}")

    # Enforce memory contiguity prior to color conversion to avoid striding corruption
    contiguous_bgr = np.ascontiguousarray(plotted_bgr_array)
    rgb_array = cv2.cvtColor(contiguous_bgr, cv2.COLOR_BGR2RGB)
    
    return Image.fromarray(rgb_array)

def safe_extract_detection_crops(
    image: Image.Image, 
    results: Results, 
    confidence_threshold: float = 0.3
) -> list[dict]:
    """Extracts bounding box crops with boundary clamping and channel safety."""
    img_array = np.array(image.convert("RGB"))
    height, width, _ = img_array.shape
    crops = []

    boxes = results.boxes
    if boxes is None or len(boxes) == 0:
        return crops

    for i in range(len(boxes)):
        conf = float(boxes.conf[i].item())
        if conf < confidence_threshold:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:28:27.142Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797064107141",
    "title": "Color-Space Invariant Contract Across Vision Framework Interops",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-bingsu-adetailer-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a11431862a4f19d93191bb57bb9677c53bbb75b0ab26ba97ade3fbed440234c8"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:28:27.142Z"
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
  "auth_token": "f7f62052b3ee79cd048a1096ee8a44554f47dff4711e5f4acc1e3ebd63a0f089"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
