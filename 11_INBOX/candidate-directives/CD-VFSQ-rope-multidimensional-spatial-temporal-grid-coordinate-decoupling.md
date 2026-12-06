# Candidate Directive: [CD-VFSQ] RoPE Multidimensional Spatial-Temporal Grid Coordinate Decoupling

<!-- PROVENANCE_START
{
  "source_repository": "hf-black-forest-labs-flux-3-image-klein-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:26:54.131Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-black-forest-labs-flux-3-image-klein-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-black-forest-labs-flux-3-image-klein-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:26:54.131Z`  
> **Learning ID**: `LEARN-EVO-hf-black-forest-labs-flux-3-image-klein-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When constructing Rotary Position Embeddings for 3D/Multimodal diffusion blocks, the coordinate tensor MUST explicitly assign independent, disjoint frequency bands to each distinct manifold dimension ($T$, $H$, $W$) and MUST NOT interleave or broadcast flattened spatial indices across non-spatial axes without explicit Cartesian grid product expansion.

**WHY**:
Collapsing spatial height and width into a flattened 1D sequence before RoPE computation destroys the 2D spatial locality of visual patches. In multi-image pipelines, flattening across image boundaries without explicit coordinate offsets causes cross-image positional bleeding, corrupting attention maps and causing spatial distortion or severe hallucination artifacts.

**WHEN TO APPLY**:
Applies to any Vision Transformer (ViT) or Multimodal Transformer (MMDiT) operating on 2D images, video (3D), or multiple concurrent reference images.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def create_3d_rope_grid(
    spatial_height: int,
    spatial_width: int,
    num_frames_or_images: int,
    head_dim: int,
    theta: float = 10000.0,
    device: torch.device = torch.device("cpu")
) -> torch.Tensor:
    """
    Constructs disjoint 3D RoPE frequencies for (T, H, W) manifolds.
    head_dim must be divisible by 6 (2 components each for T, H, W).
    """
    if head_dim % 6 != 0:
        raise ValueError(f"head_dim ({head_dim}) must be divisible by 6 for 3D RoPE decomposition.")

    dim_per_axis = head_dim // 3
    
    # Frequency bands for each axis: [dim_per_axis // 2]
    freq_bands = 1.0 / (theta ** (torch.arange(0, dim_per_axis, 2, dtype=torch.float32, device=device) / dim_per_axis))
    
    # Generate discrete coordinate axes
    grid_t = torch.arange(num_frames_or_images, dtype=torch.float32, device=device)
    grid_h = torch.arange(spatial_height, dtype=torch.float32, device=device)
    grid_w = torch.arange(spatial_width, dtype=torch.float32, device=device)
    
    # Cartesian product meshgrid: shape [T, H, W]
    mesh_t, mesh_h, mesh_w = torch.meshgrid(grid_t, grid_h, grid_w, indexing="ij")
    
    # Outer product with frequency bands
    freqs_t = torch.outer(mesh_t.flatten(), freq_bands)  # [N, dim//6]
    freqs_h = torch.outer(mesh_h.flatten(), freq_bands)  # [N, dim//6]
    freqs_w = torch.outer(mesh_w.flatten(), freq_bands)  # [N, dim//6]
    
    # Concatenate along feature dimension -> [N, dim // 2]
    freqs_combined = torch.cat([freqs_t, freqs_h, freqs_w], dim=-1)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:26:54.266Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796545614266",
    "title": "RoPE Multidimensional Spatial-Temporal Grid Coordinate Decoupling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux-3-image-klein-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "073ce589d89bb2419e436fbeede982e44d83ac3a7ed7ca571188780225bdecf4"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:26:54.266Z"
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
  "auth_token": "301f8cf6d609ab16d481107544c24343949de95254d14bf5df679e6301d1a931"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
