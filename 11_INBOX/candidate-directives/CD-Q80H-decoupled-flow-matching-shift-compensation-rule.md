# Candidate Directive: [CD-Q80H] Decoupled Flow-Matching Shift Compensation Rule

<!-- PROVENANCE_START
{
  "source_repository": "hf-fastvideo-fasth3-omni-comfy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T09:17:33.906Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-fastvideo-fasth3-omni-comfy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-fastvideo-fasth3-omni-comfy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T09:17:33.906Z`  
> **Learning ID**: `LEARN-EVO-hf-fastvideo-fasth3-omni-comfy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When running multimodal joint diffusion models where distinct continuous modalities (e.g., temporal visual frames vs. continuous audio spectrograms) share unified sampling step counters, the scheduler MUST calculate independent non-linear time-shift warps $\tau_{\text{modality}}(t)$ per modality stream prior to computing vector fields. Systems MUST NOT apply a unified isotropic timestep $t \in [0, 1]$ across mixed modal dimensions.

**WHY**:
Video latents exhibit severe spatial redundancy and low-frequency dominance, requiring high shift values ($\sigma_{\text{video}} = 12.0$) to allocate integration steps heavily toward fine-grained spatial and high-frequency structural resolution. Audio latents exhibit high temporal sensitivity and sparse harmonic distributions; applying $\sigma = 12.0$ squashes audio denoising into the earliest steps, generating complete high-frequency phase noise and muting signals. Audio requires a compressed shift schedule ($\sigma_{\text{audio}} = 3.0$). Forcing equal schedules breaks audio-visual synchronization and produces extreme acoustic artifacting.

**WHEN TO APPLY**:
Any flow-matching pipeline (Rectified Flow, Scaled Flow, ODE/SDE integration) synthesizing multi-stream multimodal latents (e.g., Audio+Video, Depth+RGB, Point Cloud+Voxel) within a shared transformer backbone.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def compute_multimodal_shifted_timesteps(
    steps: int,
    video_shift: float = 12.0,
    audio_shift: float = 3.0,
    device: torch.device = torch.device("cuda")
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    Computes decoupled flow-matching timestep trajectories for video and audio.
    Shift formula: t_shifted = (shift * t) / (1.0 + (shift - 1.0) * t)
    where t spans linearly from 1.0 (pure noise) down to 0.0 (clean latent).
    """
    if steps <= 0:
        raise ValueError(f"Step count must be positive, got {steps}")
    if video_shift <= 0.0 or audio_shift <= 0.0:
        raise ValueError("Shift factors must be strictly positive non-zero floats.")

    # Base normalized linear schedule: from 1.0 to 0.0
    linear_timesteps = torch.linspace(1.0, 0.0, steps + 1, device=device, dtype=torch.float32)

    def apply_shift(t: torch.Tensor, shift: float) -> torch.Tensor:
        # Clamped denominator guards against division by zero at t=0 boundaries
        denominator = 1.0 + (shift - 1.0) * t
        return (shift * t) / torch.clamp(denominator, min=1e-7)

    t_video = apply_shift(linear_timesteps, video_shift)
    t_audio = apply_shift(linear_timesteps, audio_shift)
    
    return t_video, t_audio

def integrate_multimodal_step(
    v_pred_video: torch.Tensor,
    v_pred_audio: torch.Tensor,
    x_video: torch.Tensor,
    x_audio: torch.Tensor,
    t_v_curr: float,
    t_v_next: float,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T09:17:34.093Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797931054093",
    "title": "Decoupled Flow-Matching Shift Compensation Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-fastvideo-fasth3-omni-comfy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f581cdd7b5a8f795e2508da01291246b462f77b7aba0749918ecf0d6c758b337"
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
        "Harvested/verified timestamp recorded: 2026-12-22T09:17:34.094Z"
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
  "auth_token": "5d6d34eeb75580746daf62ed9907c7a8434e0e67cdeea348e5948367b6568727"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
