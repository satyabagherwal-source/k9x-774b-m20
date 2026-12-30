# Candidate Directive: [CD-4YB0] Latent VAE Channel Scaling and Bias Invariant Enforcement

<!-- PROVENANCE_START
{
  "source_repository": "hf-comfy-org-z-image-turbo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T08:46:23.761Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-comfy-org-z-image-turbo-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-comfy-org-z-image-turbo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T08:46:23.761Z`  
> **Learning ID**: `LEARN-EVO-hf-comfy-org-z-image-turbo-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When packaging VAE modules (`ae.safetensors`) for diffusion pipelines, the autoencoder weights MUST maintain mathematical alignment with the latent distribution expected by the diffusion model: specifically, the `scaling_factor` (e.g., $0.13025$ or $0.3611$) and `shift_factor` MUST either be explicitly integrated into the VAE state dict or standardized in the workflow configuration to prevent black-screen (latent blowup) artifacts.

**WHY**:
Diffusion backbones denoise across a standardized standard normal distribution $\mathcal{N}(0, 1)$. VAE encoders produce latents with model-specific variances and means. If a decoupled VAE is loaded without matching latent scale/shift invariants, latent decoders receive inputs with orders-of-magnitude variance shifts, generating fully blown-out white/black pixels or infinite numerical overflow during the final Conv2D activation passes.

**WHEN TO APPLY**:
Every modular diffusion system deployment where the VAE is distributed as a decoupled standalone file (`models/vae/ae.safetensors`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

class VAEChannelNormalizer:
    def __init__(self, scaling_factor: float, shift_factor: float | None = None):
        if scaling_factor <= 0.0:
            raise ValueError(f"Invalid scaling factor: {scaling_factor}. Must be strictly positive.")
        self.scaling_factor = float(scaling_factor)
        self.shift_factor = float(shift_factor) if shift_factor is not None else 0.0

    def encode_latents(self, raw_latents: torch.Tensor) -> torch.Tensor:
        """Applies channel shift and scale prior to diffusion input."""
        return (raw_latents - self.shift_factor) * self.scaling_factor

    def decode_latents(self, normalized_latents: torch.Tensor) -> torch.Tensor:
        """Inverts shift and scale prior to VAE decode."""
        return (normalized_latents / self.scaling_factor) + self.shift_factor
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER DO THIS: Blind pass-through of VAE latents into diffusion process
def raw_vae_decode(vae, latents):
    # Missing latent de-normalization: outputs will be completely corrupted/oversaturated
    return vae.decode(latents).sample
```

**VERIFICATION METHOD**:
```python
def test_latent_invariants():
    normalizer = VAEChannelNormalizer(scaling_factor=0.3611, shift_factor=0.1159)
    x = torch.randn(1, 16, 64, 64)
    normalized = normalizer.encode_latents(x)
    recovered = normalizer.decode_latents(normalized)
    assert torch.allclose(x, recovered, atol=1e-5), "Latent transformation is non-invertible!"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T08:46:23.915Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798620383915",
    "title": "Latent VAE Channel Scaling and Bias Invariant Enforcement",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-comfy-org-z-image-turbo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d0c1ca36f8dc57a4a38256cdf315eccd97dd71f41ceba1fa2cd5e4c2b663a997"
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
        "Harvested/verified timestamp recorded: 2026-12-30T08:46:23.915Z"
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
  "auth_token": "a471991737c6e8d4a59eff921b215f96fcfcf75babce4efd52e25cde7e79bb0a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
