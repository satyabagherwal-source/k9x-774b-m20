# Candidate Directive: [CD-218J] FL2VA Identical Keyframe Kinetic Activation Rule

<!-- PROVENANCE_START
{
  "source_repository": "hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T08:25:07.073Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-pablodawson-minimax-h3-360-orbit-lora-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T08:25:07.073Z`  
> **Learning ID**: `LEARN-EVO-hf-pablodawson-minimax-h3-360-orbit-lora-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When conditioning an Image-to-Video Diffusion Transformer on identical boundary latents ($\mathbf{z}_0 = \mathbf{z}_N$) to synthesize closed-loop camera trajectories, the architecture MUST explicitly inject non-zero directional camera priors (via adapter weights or positional/pose embeddings) to override temporal identity collapse. It MUST NOT rely on text prompting alone to break the static interpolation equilibrium.

**WHY**:
Diffusion training objectives reward minimal reconstruction error. When $\mathbf{z}_0 = \mathbf{z}_N$, the global minimum of the denoising loss function without a spatial-temporal trajectory prior collapses to a trivial static solution:
$$\forall t \in (0, N), \quad \hat{\mathbf{\epsilon}}_\theta(\mathbf{z}_t, t) \approx 0$$
Text prompts alone cannot overcome the overwhelming attention score bias between identical keyframes at temporal self-attention layers without rank-adapted weights that redirect attention query/key projections into rotational phase shifts.

**WHEN TO APPLY**:
Apply in any video generation pipeline (DiT, UNet, FL2VA, Ref2VA) where loopable camera paths (orbits, fly-throughs, continuous cycles) are generated using identical start and end conditions.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Tuple

class FL2VAOrbitConditioner(nn.Module):
    """
    Enforces non-degenerate temporal trajectory injection for identical 
    first-last frame conditioning in Diffusion Transformers.
    """
    def __init__(self, latent_dim: int, num_frames: int):
        super().__init__()
        self.latent_dim = latent_dim
        self.num_frames = num_frames
        # Angular trajectory phase embedding to break temporal identity collapse
        self.trajectory_phase = nn.Parameter(
            torch.sin(torch.linspace(0, 2 * torch.pi, steps=num_frames).unsqueeze(1))
        )
        self.adapter_proj = nn.Linear(1, latent_dim)

    def prepare_boundary_latents(
        self, 
        anchor_frame: torch.Tensor
    ) -> Tuple[torch.Tensor, torch.Tensor]:
        """
        Validates and conditions boundary latents ensuring strict invariant integrity.
        """
        if anchor_frame.ndim != 4:
            raise ValueError(f"Expected anchor_frame (B, C, H, W), got shape {anchor_frame.shape}")
        
        # Deep clone to prevent shallow-copy in-place mutation between boundaries
        z_start = anchor_frame.clone()
        z_end = anchor_frame.clone()
        
        # Invariant check: Start and End must be identical in numerical representation
        assert torch.allclose(z_start, z_end, atol=1e-6), "Boundary conditioning drift detected."
        return z_start, z_end

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T08:25:07.263Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798359907263",
    "title": "FL2VA Identical Keyframe Kinetic Activation Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a1bfbacd48c0766f9e361fe6f528124f89dfdd6352f15e1f8c502f45cc7eaacb"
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
        "Harvested/verified timestamp recorded: 2026-12-27T08:25:07.264Z"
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
  "auth_token": "c7066eaa01cec1502f8913d95d0a26c07be5d400acd6355e3f0346b88eb8efe4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
