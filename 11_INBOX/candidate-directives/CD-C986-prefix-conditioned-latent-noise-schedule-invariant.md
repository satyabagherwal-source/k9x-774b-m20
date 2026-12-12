# Candidate Directive: [CD-C986] Prefix-Conditioned Latent Noise Schedule Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-francisring-prism-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T13:57:55.884Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-francisring-prism-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-francisring-prism-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T13:57:55.884Z`  
> **Learning ID**: `LEARN-EVO-hf-francisring-prism-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When `random_prefix_frames: true` is active for Image-to-Video (I2V) conditioning, clean conditioning frames MUST NOT be passed directly into the diffusion backbone without adding a small, non-zero noise perturbation ($\sigma_{\text{min}} \ge 1e-4$) OR explicitly projecting them through an isolated conditioning encoder with separate timestep embeddings ($t=0$). The generative model MUST NEVER receive identical timestep representations $t$ across both the clean prefix latents and the noisy diffusion target latents.

**WHY**:
If prefix frames share the primary diffusion timestep $t_{\text{diff}}$ while being uncorrupted by noise, the attention layers learn a degenerate identity mapping shortcut: the model over-indexes attention weights exclusively on the prefix tokens and ignores text/audio cross-attention conditioning, causing temporal collapse and freezing motion in subsequent frames.

**WHEN TO APPLY**:
All video diffusion models supporting dynamic switching between Text-to-Video (T2V, 0 prefix frames) and Image-to-Video (I2V, $N \ge 1$ prefix frames).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def construct_prefix_conditioned_latents(
    clean_latents: torch.Tensor, # [B, T_total, C, H, W]
    timesteps: torch.Tensor,     # [B] - current diffusion timestep [0, 1000]
    num_prefix_frames: int,      # Sampled dynamically if random_prefix_frames=True
    scheduler_alphas_cumprod: torch.Tensor,
    noise_aug_strength: float = 0.05
) -> Tuple[torch.Tensor, torch.Tensor]:
    """
    Guarantees structural independence between prefix latents and generative targets.
    """
    B, T, C, H, W = clean_latents.shape
    noise = torch.randn_like(clean_latents)
    
    # 1. Diffuse generative target frames according to diffusion timestep
    alpha_t = scheduler_alphas_cumprod[timesteps].view(B, 1, 1, 1, 1)
    target_noisy = torch.sqrt(alpha_t) * clean_latents + torch.sqrt(1.0 - alpha_t) * noise
    
    if num_prefix_frames > 0:
        # 2. Add minimal perturbation / noise augmentation to prefix frames to prevent shortcutting
        prefix_noise = torch.randn_like(clean_latents[:, :num_prefix_frames])
        prefix_corrupted = clean_latents[:, :num_prefix_frames] + noise_aug_strength * prefix_noise
        
        # 3. Concatenate along temporal axis
        combined_latents = torch.cat(
            [prefix_corrupted, target_noisy[:, num_prefix_frames:]], 
            dim=1
        )
        
        # 4. Construct distinct timestep mask for positional embedding modulation
        # Target tokens get `timesteps`; prefix tokens get explicit 0 (or dedicated prefix embedding)
        frame_timesteps = torch.zeros((B, T), dtype=timesteps.dtype, device=timesteps.device)
        frame_timesteps[:, num_prefix_frames:] = timesteps.unsqueeze(1).repeat(1, T - num_prefix_frames)
    else:
        combined_latents = target_noisy
        frame_timesteps = timesteps.unsqueeze(1).repeat(1, T)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T13:57:56.022Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797083876022",
    "title": "Prefix-Conditioned Latent Noise Schedule Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-francisring-prism-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ec6caf2c931a1bb4e88095f067945adf24aac87d52947f66f1a962f680c44f28"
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
        "Harvested/verified timestamp recorded: 2026-12-12T13:57:56.022Z"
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
  "auth_token": "e0a8c1f198b99d985312d0c57075203f42cb04873847fec841f268fb23058b73"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
