# Candidate Directive: [CD-GQA3] Causal Latent Temporal Padding Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-ifm-pan2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T09:43:49.332Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ifm-pan2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ifm-pan2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T09:43:49.332Z`  
> **Learning ID**: `LEARN-EVO-hf-ifm-pan2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing 3D Spatio-Temporal Convolutions or Video Transformer Caches across sequential temporal chunks, the system **MUST** enforce asymmetric causal temporal padding `(padding_time_left > 0, padding_time_right == 0)`. The temporal receptive field of frame $t$ **MUST NOT** ingest latent representations from frame $t+k$ ($k > 0$).

**WHY**:
In world simulation and counterfactual rollouts, non-causal temporal padding causes future state predictions to leak backward into prior frames. This produces visual ghosting, retroactive state distortion (where an object moves before the action timestamp), and breaks the Markovian premise required for simulative reasoning.

**WHEN TO APPLY**:
Apply to all 3D VAE architectures (e.g., Wan 2.2 VAE), video diffusion temporal self-attention blocks, and KV caching mechanisms operating on continuous video stream decoders.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class CausalConv3d(nn.Module):
    """
    Enforces strict temporal causality: receptive field covers t' <= t.
    Guarantees no future temporal leakage during video latent processing.
    """
    def __init__(self, in_channels: int, out_channels: int, kernel_size: tuple[int, int, int], **kwargs):
        super().__init__()
        self.k_t, self.k_h, self.k_w = kernel_size
        # Temporal padding: (k_t - 1) on left, 0 on right
        # Spatial padding: symmetric ((k_h - 1) // 2, (k_w - 1) // 2)
        self.pad_temporal = (0, 0, 0, 0, self.k_t - 1, 0)
        self.pad_spatial_h = (self.k_h - 1) // 2
        self.pad_spatial_w = (self.k_w - 1) // 2
        
        self.conv = nn.Conv3d(
            in_channels=in_channels,
            out_channels=out_channels,
            kernel_size=kernel_size,
            padding=0,
            **kwargs
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Expected tensor shape: (B, C, T, H, W)
        assert x.ndim == 5, f"Input must be 5D tensor (B, C, T, H, W), got {x.ndim}D"
        
        # Explicit causal asymmetric padding: (W_left, W_right, H_top, H_bottom, T_front, T_back)
        padded_x = F.pad(
            x, 
            (self.pad_spatial_w, self.pad_spatial_w, 
             self.pad_spatial_h, self.pad_spatial_h, 
             self.k_t - 1, 0), 
            mode='replicate'
        )

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T09:43:49.512Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797500629512",
    "title": "Causal Latent Temporal Padding Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ifm-pan2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f5dcd74307b3a9ee529b86e5df6a59b58f347077b13d3fccfd7d6e32fb2ad3bd"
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
        "Harvested/verified timestamp recorded: 2026-12-17T09:43:49.513Z"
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
  "auth_token": "eb7287915b3db6487583e232ea4ae010b0f9a4470aa88000aee5fc58b8d2a0f9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
