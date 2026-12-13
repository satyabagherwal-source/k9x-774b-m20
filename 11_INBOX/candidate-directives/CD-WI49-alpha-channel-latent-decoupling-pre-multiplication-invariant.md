# Candidate Directive: [CD-WI49] Alpha Channel Latent Decoupling & Pre-multiplication Invariant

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
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When generating or editing transparent (RGBA) imagery using latent diffusion models, the pipeline **MUST NOT** decode the RGB channels and Alpha channel using decoupled, independent reconstruction losses without an explicit pre-multiplication alpha constraint. The pipeline **MUST** enforce straight alpha processing during latent denoising and execute strict unpremultiplication before exporting to standard image backends (e.g., Pillow/PNG).

**WHY**:
If the diffusion network predicts pre-multiplied RGB values while the VAE decodes un-premultiplied straight alpha (or vice-versa), background latent leakage causes "black halo" or "white fringe" edge artifacts around semi-transparent subject boundaries. Furthermore, direct linear interpolation in latent space across transparent pixels causes chromatic aberration because transparent pixels ($A=0$) retain arbitrary, undefined RGB latent values that bleed during spatial convolution.

**WHEN TO APPLY**:
In all RGBA diffusion pipelines, transparent layer extraction pipelines, and masked inpainting/editing decoders where alpha channels are co-generated with color channels.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def sanitize_and_export_rgba(
    decoded_tensor: torch.Tensor,
    alpha_threshold: float = 1e-4
) -> torch.Tensor:
    """
    Enforces straight alpha invariant and prevents chromatic bleeding in fully transparent zones.
    
    Args:
        decoded_tensor: Tensor of shape [B, 4, H, W] normalized in range [-1.0, 1.0] or [0.0, 1.0].
    Returns:
        Tensor of shape [B, 4, H, W] clamped in [0.0, 1.0] with zeroed RGB on pure transparent regions.
    """
    # 1. Normalize from [-1.0, 1.0] to [0.0, 1.0]
    if decoded_tensor.min() < 0.0:
        tensor = (decoded_tensor + 1.0) / 2.0
    else:
        tensor = decoded_tensor.clone()
        
    tensor = torch.clamp(tensor, 0.0, 1.0)
    
    rgb = tensor[:, :3, :, :]
    alpha = tensor[:, 3:4, :, :]
    
    # 2. Strict straight alpha verification:
    # Zero out color components where alpha falls below numeric epsilon
    # This prevents dirty RGB latent noise from displaying under transparent compositing
    fully_transparent_mask = (alpha < alpha_threshold)
    rgb = torch.where(fully_transparent_mask.expand_as(rgb), torch.zeros_like(rgb), rgb)
    
    # 3. Concatenate clean straight RGBA
    clean_rgba = torch.cat([rgb, alpha], dim=1)
    
    # Convert to standard 8-bit layout: [B, H, W, 4]
    uint8_rgba = (clean_rgba * 255.0).round().to(torch.uint8).permute(0, 2, 3, 1)
    return uint8_rgba
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:49:24.536Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797155364536",
    "title": "Alpha Channel Latent Decoupling & Pre-multiplication Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-qwen-qwen-image-2.1-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7fe7f4e4bec3d19fcd02e7726afa69f08656eea32aa4cb6dd8c97dbf558d7be0"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:49:24.537Z"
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
  "auth_token": "bced33d6699aa83115151d1cdeebd41a319103d0e40f0aac263313ca173c7b37"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
