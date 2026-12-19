# Candidate Directive: [CD-EPWV] Spatial-Temporal Latent Tensor Dimension Non-Permutation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-minimaxai-minimax-h3-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T09:17:36.403Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-minimaxai-minimax-h3-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-minimaxai-minimax-h3-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T09:17:36.403Z`  
> **Learning ID**: `LEARN-EVO-hf-minimaxai-minimax-h3-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In 3D video-audio latent diffusion codebases, tensor layouts MUST explicitly declare and enforce memory formats via type wrappers or explicit dimension asserts at every module interface. Operations MUST NOT rely on implicit multi-dimensional reshaping or flattening (`x.view(B, -1)`) that assumes spatial or temporal continuity without explicit contiguous transposition.

**WHY**:
In 5D video latents $[B, C, T, H, W]$ and audio spectrogram latents $[B, C, F, T]$, flattening temporal vs spatial dimensions into sequence lengths for Transformer attention blocks requires permuting to $[B, T, H, W, C]$ before flattening to $[B, (T \cdot H \cdot W), C]$. If `contiguous()` is omitted or if dimensions are swapped incorrectly:
- PyTorch does not fail at runtime if the total element count matches.
- Frames silently blend spatial rows with temporal steps, generating video outputs that manifest as horizontal static noise, scrambled geometric textures, or scrambled high-frequency audio squeals that evade automated unit-testing pipelines without numerical shape assertions.

**WHEN TO APPLY**:
All tensor manipulation layers, VAE spatial-temporal encoders/decoders, and DiT patch embedding layers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def patchify_video_latents(
    latents: torch.Tensor,
    patch_size_t: int = 1,
    patch_size_h: int = 2,
    patch_size_w: int = 2
) -> tuple[torch.Tensor, tuple[int, int, int]]:
    """
    Packs a 5D video latent tensor [B, C, T, H, W] into a sequence of flattened patches
    [B, N_tokens, Patch_Dim] with explicit shape validation and memory contiguity.
    """
    assert latents.ndim == 5, f"Expected 5D tensor (B, C, T, H, W), got {latents.shape}"
    B, C, T, H, W = latents.shape
    
    assert T % patch_size_t == 0, f"Temporal dimension {T} not divisible by patch_size_t {patch_size_t}"
    assert H % patch_size_h == 0, f"Height {H} not divisible by patch_size_h {patch_size_h}"
    assert W % patch_size_w == 0, f"Width {W} not divisible by patch_size_w {patch_size_w}"

    num_patches_t = T // patch_size_t
    num_patches_h = H // patch_size_h
    num_patches_w = W // patch_size_w
    patch_dim = C * patch_size_t * patch_size_h * patch_size_w

    # Step-by-step unflattening with strictly named structural coordinates
    x = latents.view(
        B, C, 
        num_patches_t, patch_size_t, 
        num_patches_h, patch_size_h, 
        num_patches_w, patch_size_w
    )
    
    # Permute to isolate tokens: [B, num_patches_t, num_patches_h, num_patches_w, C, patch_t, patch_h, patch_w]
    x = x.permute(0, 2, 4, 6, 1, 3, 5, 7).contiguous()
    
    # Flatten sequence and patch dimensions separately

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:17:36.558Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797671856558",
    "title": "Spatial-Temporal Latent Tensor Dimension Non-Permutation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-minimaxai-minimax-h3-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "73dc03a7c67b28f1bd19c2e4fa00d381da91d945d6ec94a3d7135cbb43489162"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:17:36.559Z"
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
  "auth_token": "cd1a73156773a8a61e2857989f8127844cc9ff75cdba0bd12ecaa04495bba771"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
