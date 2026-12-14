# Candidate Directive: [CD-G0OJ] Zero-VAE Coordinate-Preserving Multi-Task Conditioning Boundary

<!-- PROVENANCE_START
{
  "source_repository": "hf-speridlabs-iris-3b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T10:48:14.535Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-speridlabs-iris-3b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-speridlabs-iris-3b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T10:48:14.535Z`  
> **Learning ID**: `LEARN-EVO-hf-speridlabs-iris-3b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When adapting a generative pixel-space diffusion/flow backbone to inverse dense downstream tasks (depth estimation, deblurring, super-resolution), the task conditioner MUST NOT pass features through spatial pooling or downsampling layers that destroy high-frequency spatial coordinate matrices. Task conditioning MUST enter via input-level pixel concatenation or zero-initialized additive coordinate convolutions preserving 1:1 pixel grid alignment.

**WHY**:
Latent models lose spatial alignment because pooling operations discard exact pixel boundaries. In pixel-space models, concatenating degraded images (for restoration) or feeding input directly alongside learned positional grids preserves absolute spatial coordinate alignment, enabling sub-pixel edge estimation. Introducing bottlenecked downsamplers destroys the core advantage of the pixel-space foundation prior.

**WHEN TO APPLY**:
In all multi-task vision learner heads attached to non-latent flow backbones for dense prediction tasks.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class DensePixelConditioningAdapter(nn.Module):
    """
    Direct Pixel Preservation Adapter: Combines noisy target and dense condition
    without destructive spatial stride or pooling.
    """
    def __init__(self, in_channels: int = 3, condition_channels: int = 3, patch_size: int = 2, hidden_dim: int = 1536):
        super().__init__()
        self.patch_size = patch_size
        combined_in = (in_channels + condition_channels) * (patch_size ** 2)
        
        # Linear projection of concatenated patches directly preserving spatial coordinates
        self.patch_embed = nn.Linear(combined_in, hidden_dim)
        
    def forward(self, x_noisy: torch.Tensor, condition: torch.Tensor) -> torch.Tensor:
        # Assert identical spatial resolution
        assert x_noisy.shape == condition.shape, (
            f"Spatial mismatch: x_noisy {x_noisy.shape} vs condition {condition.shape}"
        )
        B, C, H, W = x_noisy.shape
        p = self.patch_size
        
        # Concatenate along channel dimension at native pixel resolution
        x_concat = torch.cat([x_noisy, condition], dim=1) # [B, 6, H, W]
        
        # Rearrange to non-overlapping patches without spatial pooling
        # [B, 6, H/p, p, W/p, p] -> [B, (H/p)*(W/p), 6*p*p]
        x_patches = x_concat.unfold(2, p, p).unfold(3, p, p)
        x_patches = x_patches.permute(0, 2, 3, 1, 4, 5).contiguous()
        x_patches = x_patches.view(B, (H // p) * (W // p), -1)
        
        # Project directly into transformer embedding space
        return self.patch_embed(x_patches)
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:48:14.706Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797245294706",
    "title": "Zero-VAE Coordinate-Preserving Multi-Task Conditioning Boundary",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-speridlabs-iris-3b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4bf1a5542d7f5fe8d4d89bc9fba7c97d1157671dc37f9b1829c6d84887bd6526"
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:48:14.706Z"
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
  "auth_token": "78386c8e5893fc5be7ed2b132e659627783907712872f7a887100504513563e8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
