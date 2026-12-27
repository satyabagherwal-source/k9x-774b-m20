# Candidate Directive: [CD-E9UH] Spatial-to-Sequence Positional Embedding Dynamic Resampling Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-google-vit-base-patch16-224-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T16:30:31.573Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-google-vit-base-patch16-224-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-google-vit-base-patch16-224-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T16:30:31.573Z`  
> **Learning ID**: `LEARN-EVO-hf-google-vit-base-patch16-224-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When ingesting non-canonical image spatial dimensions $(H_{\text{new}}, W_{\text{new}}) \neq (H_{\text{base}}, W_{\text{base}})$ into a vision transformer with fixed absolute positional embeddings, the system **MUST NOT** directly slice, truncate, or zero-pad the positional embedding tensor. The system **MUST** isolate the $[CLS]$ token positional embedding, reshape the remaining $N$ spatial embeddings into a 2D grid $(H/P, W/P)$, apply 2D bicubic spatial interpolation with `align_corners=False`, flatten the interpolated grid back into a sequence, and re-concatenate the untouched $[CLS]$ embedding.

**WHY**:
Positional embeddings encode topological 2D spatial correlations. Truncating or padding breaks spatial frequency alignment and ruins attention weight geometries across all self-attention layers, dropping Top-1 accuracy to near 0%. Direct 1D interpolation ignores the spatial grid topology, causing diagonal shearing artifacts across the attention heads.

**WHEN TO APPLY**:
In any Vision Transformer inference or fine-tuning pipeline where dynamic image resolutions ($H \neq 224$ or $W \neq 224$) bypass upstream static cropping.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import math
import torch
import torch.nn.functional as F

def resample_abs_pos_embed(
    pos_embed: torch.Tensor,
    new_grid_size: tuple[int, int],
    num_prefix_tokens: int = 1,
    interpolation_mode: str = "bicubic",
) -> torch.Tensor:
    """
    Interpolates pos_embed tensor from (1, N_old + prefix, D) to (1, N_new + prefix, D).
    pos_embed: Shape (1, N + num_prefix_tokens, D)
    new_grid_size: Tuple (H_patches, W_patches)
    """
    assert pos_embed.ndim == 3, f"Expected 3D tensor, got {pos_embed.ndim}D"
    num_pos_tokens = pos_embed.shape[1] - num_prefix_tokens
    embedding_dim = pos_embed.shape[2]
    
    # 1. Isolate prefix (e.g., [CLS]) tokens from spatial tokens
    prefix_tokens = pos_embed[:, :num_prefix_tokens, :]
    spatial_tokens = pos_embed[:, num_prefix_tokens:, :]
    
    # 2. Determine base 2D spatial grid dimensions
    old_grid_h = int(math.sqrt(num_pos_tokens))
    old_grid_w = num_pos_tokens // old_grid_h
    assert old_grid_h * old_grid_w == num_pos_tokens, "Spatial tokens must form a valid rectangular grid"
    
    new_grid_h, new_grid_w = new_grid_size
    if old_grid_h == new_grid_h and old_grid_w == new_grid_w:
        return pos_embed

    # 3. Permute to (B, D, H, W) for 2D spatial interpolation
    spatial_tokens = spatial_tokens.reshape(1, old_grid_h, old_grid_w, embedding_dim)
    spatial_tokens = spatial_tokens.permute(0, 3, 1, 2)  # (1, D, H_old, W_old)
    
    # 4. Interpolate using continuous 2D coordinates without corner bias
    interpolated_spatial = F.interpolate(

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T16:30:31.766Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798389031765",
    "title": "Spatial-to-Sequence Positional Embedding Dynamic Resampling Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-google-vit-base-patch16-224-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "80b86b564770d582a89407b738c3d9549214b0436b57990a4e462bd036d8aca8"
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
        "Harvested/verified timestamp recorded: 2026-12-27T16:30:31.766Z"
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
  "auth_token": "df5e6ad0565db3fad8d6aa65c5109ba9c2e1bd3797c0d387f872f6340ceba071"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
