# Candidate Directive: [CD-Z6GM] Continuous Micro-Conditioning Coordinate Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-stabilityai-stable-diffusion-xl-base-1.0-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:55:29.992Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-stabilityai-stable-diffusion-xl-base-1.0-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-stabilityai-stable-diffusion-xl-base-1.0-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:55:29.992Z`  
> **Learning ID**: `LEARN-EVO-hf-stabilityai-stable-diffusion-xl-base-1.0-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When generating time-step embedding additions for multi-resolution conditioned diffusion models, spatial coordinate inputs (`original_size`, `crop_coords`, `target_size`) MUST be validated as non-negative integer tuples and converted into 2D sinusoidal embeddings with continuous frequency grids before linear projection. Zero-padding or implicit dimension truncating MUST NOT be permitted.

**WHY**:
SDXL conditions directly on image geometry to synthesize images across diverse aspect ratios without distortion. If `crop_coords` or `original_size` are omitted, passed as unnormalized floats, or mapped with misaligned sinusoidal frequencies, the UNet's time-step projection layer receives out-of-distribution conditioning vectors. This manifests as warped subject anatomy, unwanted edge cropping, and hallucinated visual artifacts.

**WHEN TO APPLY**:
Any continuous spatial-aware or resolution-conditioned generative network.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import math
import torch

def get_sinusoidal_coordinate_embedding(
    coordinates: torch.Tensor,
    embedding_dim: int = 256,
    max_period: float = 10000.0
) -> torch.Tensor:
    """
    Computes 1D sinusoidal positional embeddings for spatial coordinates.
    Input: [B, N_coords]
    Output: [B, N_coords * embedding_dim]
    """
    assert embedding_dim % 2 == 0, "Embedding dim must be even for sin/cos split"
    half_dim = embedding_dim // 2
    
    # Calculate exponential decay frequencies
    exponent = -math.log(max_period) * torch.arange(
        start=0, end=half_dim, dtype=torch.float32, device=coordinates.device
    ) / half_dim
    freqs = torch.exp(exponent)
    
    # Outer product: [B, N_coords, 1] * [1, 1, half_dim] -> [B, N_coords, half_dim]
    args = coordinates.unsqueeze(-1).float() * freqs.unsqueeze(0).unsqueeze(0)
    sin_embed = torch.sin(args)
    cos_embed = torch.cos(args)
    
    # Shape: [B, N_coords, embedding_dim]
    embed = torch.cat([sin_embed, cos_embed], dim=-1)
    # Flatten to [B, N_coords * embedding_dim]
    return embed.view(coordinates.shape[0], -1)

def build_sdxl_micro_conditioning(
    original_size: Tuple[int, int],
    crop_coords: Tuple[int, int],
    target_size: Tuple[int, int],
    batch_size: int,
    device: torch.device

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:55:30.165Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797152130165",
    "title": "Continuous Micro-Conditioning Coordinate Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-stabilityai-stable-diffusion-xl-base-1.0-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "819132efbaaf0e46c63312b70019757aacf8c97bd8a462499f51c773bf410eeb"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:55:30.165Z"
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
  "auth_token": "f51f1f6f9d083bd7bd75c6c0932f10b3db57ffbd551f25d88a0e3b2fc1934775"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
