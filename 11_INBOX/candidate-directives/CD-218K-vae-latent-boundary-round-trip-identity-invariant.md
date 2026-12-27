# Candidate Directive: [CD-218K] VAE Latent Boundary Round-Trip Identity Invariant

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
Before passing an anchor image into an FL2VA conditioning pipeline, the image MUST undergo a cycle-consistency round trip through the VAE encoder/decoder ($\hat{I} = \mathcal{D}(\mathcal{E}(I))$). The reconstructed image $\hat{I}$ (or its direct latent encoding $\mathbf{z}$) MUST be used as the actual reference for both endpoints.

**WHY**:
VAEs used in video DiTs (e.g., MiniMax, Wan, SD3) are lossy compressors with high-frequency detail attenuation. If raw pixel tensor $I_{\text{raw}}$ is compared against reconstructed terminal video frames $V_{\text{out}}[-1] = \mathcal{D}(\mathbf{z}_N)$, a perceptible seam artifact appears at the loop splice point due to VAE reconstruction loss ($\mathcal{L}_{\text{VAE}} = ||I_{\text{raw}} - \mathcal{D}(\mathcal{E}(I_{\text{raw}}))|| > 0$). Using $\mathcal{D}(\mathcal{E}(I))$ as the reference eliminates boundary contrast/sharpness delta.

**WHEN TO APPLY**:
All video loop generation, seamless tile generation, and keyframe-conditioned video pipelines.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def prepare_loopable_latents(
    image_tensor: torch.Tensor, 
    vae_module: torch.nn.Module
) -> Tuple[torch.Tensor, torch.Tensor]:
    """
    Guarantees that boundary conditioning is latent-invariant and eliminates
    first-to-last frame VAE round-trip reconstruction mismatch seams.
    """
    with torch.no_grad():
        # Encode raw pixel tensor into latent space
        posterior = vae_module.encode(image_tensor)
        # Deterministic mode sampling (do not use random sampling for loop boundary)
        latents = posterior.mode() if hasattr(posterior, "mode") else posterior.sample()
        
        # Scaling factor application (architecture-dependent invariant)
        if hasattr(vae_module.config, "scaling_factor"):
            latents = latents * vae_module.config.scaling_factor

        # First and last frame latents must reference identical immutable cloned buffers
        z_first = latents.clone().detach()
        z_last = latents.clone().detach()

    return z_first, z_last
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Encoding image once, but modifying one copy or reading raw image at start
# and letting end frame be subject to drift without clamping to start latent.
def bad_prepare_latents(image, vae):
    z1 = vae.encode(image).sample() # Random sampling creates boundary drift!
    z2 = vae.encode(image).sample() # z1 != z2 due to reparameterization noise!
    return z1, z2 # Breaks seamless loop closure immediately!
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T08:25:07.268Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798359907268",
    "title": "VAE Latent Boundary Round-Trip Identity Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ee70c75f7b87e506ee96f6b427b76db5f59ec6af59bcdb8abdc6401d6ee39039"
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
        "Harvested/verified timestamp recorded: 2026-12-27T08:25:07.268Z"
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
  "auth_token": "e58f1b9ff6a5a354648953526202c1a6db65c85722441573b758d5125548a667"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
