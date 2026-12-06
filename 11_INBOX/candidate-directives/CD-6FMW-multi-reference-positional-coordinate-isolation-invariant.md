# Candidate Directive: [CD-6FMW] Multi-Reference Positional Coordinate Isolation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-black-forest-labs-flux-3-image-klein-comfy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T09:31:26.392Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-black-forest-labs-flux-3-image-klein-comfy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-black-forest-labs-flux-3-image-klein-comfy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T09:31:26.392Z`  
> **Learning ID**: `LEARN-EVO-hf-black-forest-labs-flux-3-image-klein-comfy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When packing multiple conditioning latents (e.g., 3-image reference conditioning in FLUX) into a single 1D/2D attention sequence, the system MUST NOT concatenate sequence tokens along the spatial dimension without explicitly offsetting the Rotary Position Embedding (RoPE) index tensors along an independent coordinate axis. All image tokens from reference sources MUST possess disjoint positional coordinate grids.

**WHY**:
FLUX computes self-attention and cross-attention using 3D/2D RoPE frequencies. If multiple reference images are concatenated without assigning distinct coordinate IDs or coordinate offsets, tokens at identical $(x, y)$ coordinates in Reference Image 1, Reference Image 2, Reference Image 3, and the Base Latent will receive identical frequency modulation. This causes the attention matrix to collapse: the model conflates spatial features across distinct images, resulting in visual ghosting, feature bleed, cross-image artifacts, and loss of structural coherence.

**WHEN TO APPLY**:
In any multi-image conditioning, Inpainting/Outpainting, ControlNet reference, or multi-latent injection pipeline inside diffusion transformers (DiT).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def build_flux_multi_image_rope_coords(
    base_hw: Tuple[int, int],
    ref_hws: list[Tuple[int, int]],
    device: torch.device
) -> torch.Tensor:
    """
    Constructs a structurally disjoint RoPE coordinate grid for 1 target image + N reference images.
    Returns: Tensor of shape (Total_Tokens, 3) representing [time/image_id, row, col].
    """
    all_coords = []
    
    # 0 index assigned to target generation latent
    target_h, target_w = base_hw
    target_grid_h = torch.arange(target_h, device=device)
    target_grid_w = torch.arange(target_w, device=device)
    mesh_h, mesh_w = torch.meshgrid(target_grid_h, target_grid_w, indexing="ij")
    img_idx_0 = torch.zeros_like(mesh_h)
    
    # Stack [img_idx, y, x]
    target_coords = torch.stack([img_idx_0, mesh_h, mesh_w], dim=-1).reshape(-1, 3)
    all_coords.append(target_coords)
    
    # Indices 1..N assigned to reference conditioning images
    for idx, (ref_h, ref_w) in enumerate(ref_hws, start=1):
        ref_grid_h = torch.arange(ref_h, device=device)
        ref_grid_w = torch.arange(ref_w, device=device)
        r_mesh_h, r_mesh_w = torch.meshgrid(ref_grid_h, ref_grid_w, indexing="ij")
        img_idx_n = torch.full_like(r_mesh_h, fill_value=idx)
        ref_coords = torch.stack([img_idx_n, r_mesh_h, r_mesh_w], dim=-1).reshape(-1, 3)
        all_coords.append(ref_coords)
        
    return torch.cat(all_coords, dim=0)
```

**NEGATIVE CONSTRAINT**:
```python

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:31:26.504Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796549486503",
    "title": "Multi-Reference Positional Coordinate Isolation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux-3-image-klein-comfy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1e9e2729f972562fa488ae500400ed45da6e69634c9cb4d7e59bd7c87e2c6731"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:31:26.504Z"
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
  "auth_token": "05b3d60d2e4539c07aac90a923d0a0bac7daa5ccc9d468db6883a37dd3ed4dda"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
