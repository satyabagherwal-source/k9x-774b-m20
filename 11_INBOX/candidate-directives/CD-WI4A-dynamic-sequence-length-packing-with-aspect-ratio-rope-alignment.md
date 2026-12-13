# Candidate Directive: [CD-WI4A] Dynamic Sequence Length Packing with Aspect Ratio RoPE Alignment

<!-- PROVENANCE_START
{
  "source_repository": "hf-qwen-qwen-image-2.1-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T09:49:20.493Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-qwen-qwen-image-2.1-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-qwen-qwen-image-2.1-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T09:49:20.493Z`  
> **Learning ID**: `LEARN-EVO-hf-qwen-qwen-image-2.1-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When dispatching variable-sized reference images (up to 10 images) into a single-stream DiT alongside variable-length prompt tokens, the model **MUST** construct a 3D coordinate positional grid: `(token_type_id, temporal/slot_id, spatial_coordinate_y_x)`. The self-attention block **MUST NOT** flatten multi-image inputs into a uniform 1D positional index.

**WHY**:
Flattening multiple images into a naive 1D sequence breaks spatial locality. Cross-image attention collapses, resulting in feature entanglement (e.g., identity features from reference image 1 bleed into reference image 3). Furthermore, aspect-ratio mismatch between target output and reference images induces non-linear distortion (stretching/squishing) unless RoPE coordinates reflect exact normalized 2D spatial frequency coordinates.

**WHEN TO APPLY**:
Multi-image conditioning pipelines, reference-guided inpainting, and any architecture processing heterogeneous aspect ratio images in a single transformer context.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def build_multimodal_rope_coords(
    seq_lens: list[int],
    grid_sizes: list[Tuple[int, int]],
    device: torch.device
) -> torch.Tensor:
    """
    Constructs a 3D RoPE index tensor for a batch of mixed text and multi-image tokens.
    
    Args:
        seq_lens: Length of text prefix tokens.
        grid_sizes: List of (height_patches, width_patches) for each reference & target image.
    Returns:
        Tensor of shape [Total_Tokens, 3] representing (modality_slot, y_coord, x_coord).
    """
    coords = []
    
    # 1. Text Tokens: Slot 0, spatial coords are zeroed
    text_len = seq_lens[0]
    text_coords = torch.zeros((text_len, 3), dtype=torch.long, device=device)
    coords.append(text_coords)
    
    # 2. Reference and Target Images: Discrete slots >= 1
    for slot_idx, (h_patches, w_patches) in enumerate(grid_sizes, start=1):
        y_grid, x_grid = torch.meshgrid(
            torch.arange(h_patches, device=device),
            torch.arange(w_patches, device=device),
            indexing="ij"
        )
        flat_y = y_grid.flatten()
        flat_x = x_grid.flatten()
        slot = torch.full_like(flat_y, slot_idx)
        
        # Shape: [h_patches * w_patches, 3]
        img_coords = torch.stack([slot, flat_y, flat_x], dim=-1)
        coords.append(img_coords)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:49:24.538Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797155364538",
    "title": "Dynamic Sequence Length Packing with Aspect Ratio RoPE Alignment",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-qwen-qwen-image-2.1-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "aac7a51f48aa493d014fd8013edd049aa20da1f98557f7687eec9e12f4961770"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:49:24.538Z"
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
  "auth_token": "a737a319e2a530bf8e452faf1154f7f9b5438233d7143d807a9d30f8e000ab70"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
