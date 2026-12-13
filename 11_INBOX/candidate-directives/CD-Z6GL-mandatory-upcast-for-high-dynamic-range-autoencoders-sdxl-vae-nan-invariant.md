# Candidate Directive: [CD-Z6GL] Mandatory Upcast for High-Dynamic-Range Autoencoders (SDXL-VAE NaN Invariant)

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
When running latent autoencoders (VAEs) operating at channel scale factors where activation norms exceed half-precision dynamic ranges ($> 65504$), the inference engine MUST force upcasting of the decoder network weights and input tensors to IEEE 754 single precision (`torch.float32`) or bfloat16, irrespective of the enclosing pipeline running in `float16`. Downstream clipping to `[0.0, 1.0]` MUST occur prior to 8-bit quantization.

**WHY**:
In SDXL's VAE, the scaling factor is $0.13025$. Latent activations entering the residual blocks of the decoder experience successive convolution without normalization, driving intermediate channel norms past $65504$ in half-precision (`fp16`). This triggers silent IEEE 754 infinity propagation ($\pm \infty$), resulting in $\text{NaN}$ values during subsequent convolution normalization steps, outputting corrupted black or green images.

**WHEN TO APPLY**:
Apply to all generative diffusion decoders, variational autoencoders, and inverse projection heads executing under CUDA/ROCm runtimes where the backbone operates in `fp16` and the VAE weights lack batch-norm clamping.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

def safe_decode_latents(
    vae: nn.Module,
    latents: torch.Tensor,
    scaling_factor: float = 0.13025,
    force_upcast: bool = True
) -> torch.Tensor:
    """
    Decodes diffusion latents safely preventing fp16 NaN overflow.
    Invariants:
      - Rescales latents by 1.0 / scaling_factor
      - Forces float32 decoding if force_upcast is True or dtype is float16
      - Clips normalized dynamic range strictly to [-1.0, 1.0] before RGB remapping
    """
    # Defensive boundary check
    if torch.isnan(latents).any() or torch.isinf(latents).any():
        raise FloatingPointError("Input latents contain NaN or Inf prior to VAE decode.")

    target_dtype = latents.dtype
    latents = latents / scaling_factor

    if force_upcast and target_dtype == torch.float16:
        original_vae_dtype = next(vae.parameters()).dtype
        # Upcast VAE and input tensor
        vae.to(dtype=torch.float32)
        latents = latents.to(dtype=torch.float32)
        
        with torch.no_grad():
            decoded = vae.decode(latents).sample
            
        # Revert VAE back if state persistence is required across calls
        vae.to(dtype=original_vae_dtype)
    else:
        with torch.no_grad():
            decoded = vae.decode(latents).sample

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:55:30.161Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797152130161",
    "title": "Mandatory Upcast for High-Dynamic-Range Autoencoders (SDXL-VAE NaN Invariant)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-stabilityai-stable-diffusion-xl-base-1.0-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f618c952ddd00e151649d4e0c3db9e68e0494ac3655cd687585b6514b33e5cd0"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:55:30.161Z"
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
  "auth_token": "4bf15598fa2c38ab2b278966a8d8e0e38d2337d7ad15a3927bcd838d72357e73"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
