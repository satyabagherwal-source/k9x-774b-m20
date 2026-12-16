# Candidate Directive: [CD-68I7] Heterogeneous Safetensors Layout Partitioning

<!-- PROVENANCE_START
{
  "source_repository": "hf-comfy-org-z-image-turbo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:52:00.098Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-comfy-org-z-image-turbo-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-comfy-org-z-image-turbo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:52:00.098Z`  
> **Learning ID**: `LEARN-EVO-hf-comfy-org-z-image-turbo-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
Model repositories supporting graph-based diffusion pipelines MUST partition text encoders, diffusion denoisers, autoencoders, and adaptation modules into distinct top-level storage partitions. They MUST NOT bundle text encoders or autoencoders into the primary diffusion transformer `safetensors` payload.

**WHY**:
Bundling text encoders (such as Qwen 3.4B) into the denoiser checkpoint forces downstream graph engines to deserialize the entire 10GB+ checkpoint to VRAM even if the user already has the encoder cached, wants to use an FP4/FP8 variant, or intends to offload text conditioning to CPU/system memory during denoising steps.

**WHEN TO APPLY**:
Any modular pipeline export for ComfyUI, Diffusers, or inference runners where individual node execution lifecycles have distinct VRAM lifetimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from pathlib import Path
from safetensors.torch import save_file
import torch

def export_partitioned_pipeline(
    output_root: Path,
    diffusion_model: dict[str, torch.Tensor],
    text_encoder: dict[str, torch.Tensor],
    vae: dict[str, torch.Tensor]
) -> None:
    """
    Enforces strict folder and file segregation to guarantee zero-copy
    selective loading and per-node VRAM life-cycle management.
    """
    diff_dir = output_root / "diffusion_models"
    te_dir = output_root / "text_encoders"
    vae_dir = output_root / "vae"

    for d in (diff_dir, te_dir, vae_dir):
        d.mkdir(parents=True, exist_ok=True)

    # Verify no key cross-contamination
    assert not any("text_model" in k or "encoder" in k for k in diffusion_model.keys()), \
        "Diffusion state dict contains text encoder weights!"
    assert not any("transformer" in k or "diffusion" in k for k in vae.keys()), \
        "VAE state dict contains diffusion weights!"

    save_file(diffusion_model, diff_dir / "z_image_turbo_bf16.safetensors")
    save_file(text_encoder, te_dir / "qwen_3_4b.safetensors")
    save_file(vae, vae_dir / "ae.safetensors")
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER export a unified monolithic checkpoint for a modular graph architecture
def bad_monolithic_export(output_path: Path, full_model: torch.nn.Module) -> None:
    # Catastrophic: Locks ComfyUI into loading everything into contiguous VRAM
    torch.save(full_model.state_dict(), output_path / "monolithic_checkpoint.pt")

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:52:00.270Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411120270",
    "title": "Heterogeneous Safetensors Layout Partitioning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-comfy-org-z-image-turbo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1b741f76b4f4046d0a42d403020051d5770bcb4834928ba8f4151d46c15df4ed"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:52:00.270Z"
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
  "auth_token": "7533a6562190b2c9e7195e6baccac51406e10b6627b098c52d5ebf1094b0ffef"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
