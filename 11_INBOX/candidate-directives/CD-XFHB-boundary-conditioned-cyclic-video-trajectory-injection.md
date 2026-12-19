# Candidate Directive: [CD-XFHB] Boundary-Conditioned Cyclic Video Trajectory Injection

<!-- PROVENANCE_START
{
  "source_repository": "hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T15:36:04.303Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-pablodawson-minimax-h3-360-orbit-lora-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T15:36:04.303Z`  
> **Learning ID**: `LEARN-EVO-hf-pablodawson-minimax-h3-360-orbit-lora-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When fine-tuning a diffusion video model for closed-loop motion using identical first and last keyframe conditioning ($I_0 = I_T$), you **MUST** inject a non-zero trajectory momentum prior via Low-Rank Adaptation (LoRA) or temporal position bias to prevent the model from collapsing into the trivial zero-velocity ground state.

**WHY**:
Video diffusion transformers conditioned on identical boundary latents minimize temporal variation loss $\mathcal{L}_{temp} = \|\mathbf{Z}_t - \mathbf{Z}_{t-1}\|_2^2$ by outputting static frames. Without explicitly skewing the attention distributions to penalize stationary latents between $t=1$ and $t=T-1$, the sampling trajectory remains inside the base model's static potential well.

**WHEN TO APPLY**:
- First-and-last-frame to video (FLF2V / FL2VA) generation pipelines.
- Looping video synthesis, 3D asset inspection loops, and game-engine turntable animations.
- Models conditioned on terminal visual constraints using tools such as `ai-toolkit`, Diffusers, or custom DiT implementations.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict, Any

class BoundaryConditionedCyclicScheduler:
    """
    Guarantees boundary keyframe replication while enforcing 
    cyclic trajectory bias during latent initialization.
    """
    def __init__(self, num_frames: int, device: torch.device, dtype: torch.dtype):
        if num_frames < 3:
            raise ValueError(f"num_frames must be >= 3 for cyclic interpolation, got {num_frames}")
        self.num_frames = num_frames
        self.device = device
        self.dtype = dtype

    def prepare_cyclic_latents(
        self, 
        anchor_latent: torch.Tensor, 
        generator: torch.Generator
    ) -> torch.Tensor:
        """
        anchor_latent: Tensor of shape (B, C, 1, H, W) representing I_0
        Returns: Initial noise tensor (B, C, T, H, W) with exact boundary pinning.
        """
        b, c, _, h, w = anchor_latent.shape
        # Initialize full trajectory noise
        latents = torch.randn(
            (b, c, self.num_frames, h, w), 
            generator=generator, 
            device=self.device, 
            dtype=self.dtype
        )
        
        # Enforce exact identity boundary invariants
        latents[:, :, 0:1, :, :] = anchor_latent.clone()

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T15:36:04.506Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797694564506",
    "title": "Boundary-Conditioned Cyclic Video Trajectory Injection",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5eee7d1aa81d6bb990243d82995b3a9076e51afe6339910135cc5baf5c8b4fc8"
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
        "Harvested/verified timestamp recorded: 2026-12-19T15:36:04.507Z"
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
  "auth_token": "8522c193c5ba13589ed36b23fb5648a70f4debb5ae30a6e6458eb30b8b241722"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
