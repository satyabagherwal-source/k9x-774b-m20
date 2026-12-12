# Candidate Directive: [CD-KJGS] Mask Dimension Alignment and Non-Empty Alpha Contraction Rule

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
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When generating segmentation masks from YOLO `-seg` models for inpainting compositing, the extraction pipeline MUST explicitly resize the output mask tensor (`Results.masks.data`) to match the exact `(height, width)` of the source input image using bilinear or nearest-neighbor interpolation, and MUST reject or clamp masks that have zero bounding area or degenerate coordinate hulls before passing them to the latent diffusion mask blender.

**WHY**:
YOLOv8 instance segmentation heads output prototype masks at a lower resolution (typically $160 \times 160$ pixels for a $640 \times 640$ input, downsampled by a factor of 4). `results.masks.data` yields raw tensor masks in this downsampled grid unless explicitly rescaled via `results.masks.xy`. If the raw downsampled mask is directly applied to the original full-resolution image ($1024 \times 1024$ or $512 \times 512$), spatial aliasing occurs, the mask boundaries misalign by hundreds of pixels, and non-empty masks with near-zero confidence induce division-by-zero or shape mismatch crashes in tensor blending pipelines:
$$\text{Canvas}_{\text{final}} = \text{Crop}_{\text{inpaint}} \odot \text{Mask} + \text{Canvas}_{\text{orig}} \odot (1 - \text{Mask})$$

**WHEN TO APPLY**:
In all semantic and instance segmentation masking pipelines feeding into diffusion inpainting models (ADetailer, ControlNet Inpaint, Differential Diffusion).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import numpy as np
import torch
import torch.nn.functional as F

def extract_aligned_binary_mask(
    results, 
    target_shape: tuple[int, int], # (height, width)
    mask_index: int = 0,
    threshold: float = 0.5
) -> np.ndarray:
    """Extracts, upsamples, and binarizes an instance mask to match target dimensions."""
    if results.masks is None or len(results.masks) <= mask_index:
        # Return empty mask with exact canvas dimensions
        return np.zeros(target_shape, dtype=np.uint8)

    # Raw tensor shape: (N, H_proto, W_proto)
    raw_mask = results.masks.data[mask_index].unsqueeze(0).unsqueeze(0) # (1, 1, H_p, W_p)
    target_h, target_w = target_shape

    # Bilinear upsample directly to the exact target resolution
    upsampled_mask = F.interpolate(
        raw_mask,
        size=(target_h, target_w),
        mode="bilinear",
        align_corners=False
    ).squeeze() # (H_orig, W_orig)

    # Thresholding to binary uint8 mask
    binary_mask = (upsampled_mask > threshold).to(torch.uint8).cpu().numpy() * 255
    
    # Degenerate hull invariant check
    if np.sum(binary_mask) == 0:
        return np.zeros(target_shape, dtype=np.uint8)
        
    return binary_mask
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:28:27.147Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797064107147",
    "title": "Mask Dimension Alignment and Non-Empty Alpha Contraction Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-bingsu-adetailer-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "bf01fc5eacae8d5d9457602022fcc7a52b33ecbcfd21deae9e2122aadad7189e"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:28:27.147Z"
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
  "auth_token": "c344bf58797f76b0b67509765ac083d6575f7529aad8a068fd58cd56e33a4038"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
