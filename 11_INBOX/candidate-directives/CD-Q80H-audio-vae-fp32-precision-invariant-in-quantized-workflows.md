# Candidate Directive: [CD-Q80H] Audio VAE FP32 Precision Invariant in Quantized Workflows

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
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In quantized diffusion environments where the primary diffusion transformer and video VAE are executed in INT8, NVFP4, or FP8, the Audio Variational Autoencoder (VAE) decoder MUST maintain FP32 parameter representation and FP32 intermediate activation tensors. Model loaders MUST NOT downcast audio VAE weights to FP16 or BF16.

**WHY**:
Unlike visual latents, which are robust to minor truncation errors due to spatial filtering and human visual tolerance, audio latents decoded via neural vocoders or 1D/2D transposed convolutions represent acoustic waveforms or phase-sensitive mel-spectrograms. FP16/BF16 downcasting induces underflow in high-frequency band coefficients and catastrophic rounding error in reciprocal variance operations, generating audible metallic clipping, phase buzz, and complete vocoder collapse.

**WHEN TO APPLY**:
Any audio-video or audio-generation pipeline using neural vocoders or continuous VAE architectures (e.g., DAC, EnCodec, MiniMax Audio VAE, Stable Audio VAE).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import safetensors.torch

def load_audio_vae_safe(vae_path: str, device: torch.device) -> torch.nn.Module:
    """
    Enforces strict FP32 dtype invariance for audio autoencoder components.
    Rejects downcasting attempts.
    """
    # Load tensors strictly validating header metadata
    state_dict = safetensors.torch.load_file(vae_path, device=str(device))
    
    # Verify and enforce FP32 across all parameters
    for key, tensor in list(state_dict.items()):
        if tensor.dtype != torch.float32:
            # Explicit upcast if the checkpoint was stored in lower precision
            state_dict[key] = tensor.to(dtype=torch.float32)
            
    # Instantiate architecture (assumed MiniMaxAudioVAE defined in runtime)
    from ComfyUI.models.vae import MiniMaxAudioVAE  # type: ignore
    audio_vae = MiniMaxAudioVAE().to(device=device, dtype=torch.float32)
    audio_vae.load_state_dict(state_dict, strict=True)
    
    # Hook post-load verification: assert no BF16/FP16 buffers exist
    for name, param in audio_vae.named_parameters():
        assert param.dtype == torch.float32, f"Audio VAE param {name} violated FP32 invariant: {param.dtype}"
        
    return audio_vae
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Indiscriminate casting of all VAEs to FP16 to 'save VRAM'
def load_all_vaes_unsafe(video_vae_path, audio_vae_path, device):
    # DANGEROUS: Audio VAE in FP16 results in severe acoustic distortion and NaNs
    video_vae = load_vae(video_vae_path).half().to(device)
    audio_vae = load_vae(audio_vae_path).half().to(device) # CRASH / METALLIC HISS
    return video_vae, audio_vae
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T09:17:34.097Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797931054097",
    "title": "Audio VAE FP32 Precision Invariant in Quantized Workflows",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-fastvideo-fasth3-omni-comfy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1136202c72ee5726a797997345b76c558fbf1d73c282a2ee83f039b46c4b9a6d"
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
        "Harvested/verified timestamp recorded: 2026-12-22T09:17:34.097Z"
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
  "auth_token": "2506300ce60ca139eea41aab6f65b6c9948e4d7f2edf49eb24808782a7cad2d8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
