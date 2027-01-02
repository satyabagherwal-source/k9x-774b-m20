# Candidate Directive: [CD-Y03J] Decoupled Vision-Backbone Safetensors Serialization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-comfy-org-direct3d-v3-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T09:27:59.505Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-comfy-org-direct3d-v3-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-comfy-org-direct3d-v3-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T09:27:59.505Z`  
> **Learning ID**: `LEARN-EVO-hf-comfy-org-direct3d-v3-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When repackaging multi-modal diffusion pipelines into modular graph-execution runtimes (such as ComfyUI), model conversion tools MUST isolate the vision conditioning encoder into a standalone `clip_vision` safetensors artifact with canonical key prefixes, and MUST strip all vision weights from the denoising transformer artifact. Checkpoints MUST NOT bundle vision encoder weights inside the diffusion state dictionary.

**WHY**:
Bundling vision backbones (like Meta’s DINOv3 ViT-H/16+, which consumes ~1.7 GB in `bf16`) inside the diffusion denoiser file:
1. Causes redundant VRAM allocation (up to 3.4 GB when multiple denoiser resolutions are loaded into a single execution graph).
2. Prevents ComfyUI's dynamic memory offloading engine (`model_management.py`) from purging vision encoder layers after the conditioning pass completes.
3. Breaks node caching: changing the diffusion checkpoint invalidates the cached image embeddings.

**WHEN TO APPLY**:
In any multi-modal diffusion pipeline (Image-to-3D, Image-to-Video, Image-to-Image) where a distinct visual or textual feature extractor conditions an iterative denoiser.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Conversion script splitting monolithic Direct3D state_dict into isolated ComfyUI artifacts
from typing import Dict, Tuple
import torch
from safetensors.torch import save_file

def split_and_sanitize_direct3d_state_dict(
    monolithic_state_dict: Dict[str, torch.Tensor]
) -> Tuple[Dict[str, torch.Tensor], Dict[str, torch.Tensor]]:
    diffusion_state_dict: Dict[str, torch.Tensor] = {}
    clip_vision_state_dict: Dict[str, torch.Tensor] = {}

    VISION_PREFIXES = ("vision_encoder.", "dinov3.", "image_encoder.", "clip_vision.")
    
    for key, tensor in monolithic_state_dict.items():
        # Enforce non-strided, contiguous memory layout before serialization
        tensor_contiguous = tensor.contiguous()

        if any(key.startswith(prefix) for prefix in VISION_PREFIXES):
            # Normalize to ComfyUI standard CLIP vision format
            cleaned_key = key
            for prefix in VISION_PREFIXES:
                if cleaned_key.startswith(prefix):
                    cleaned_key = cleaned_key[len(prefix):]
                    break
            
            # Map standard HuggingFace/Meta ViT naming to ComfyUI OpenCLIP/ViT conventions
            if not cleaned_key.startswith("model."):
                cleaned_key = f"model.{cleaned_key}"
            
            # ViT conditioning backbone strictly preserved in bfloat16 to avoid dynamic range clipping
            clip_vision_state_dict[cleaned_key] = tensor_contiguous.to(torch.bfloat16)
        else:
            # Denoising backbone weights
            diffusion_state_dict[key] = tensor_contiguous

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T09:27:59.738Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798882079738",
    "title": "Decoupled Vision-Backbone Safetensors Serialization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-comfy-org-direct3d-v3-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "83164d5548dc5a99bd0ea23bb81acd2f4114da91915836c57ae973dbc450eaf7"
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
        "Harvested/verified timestamp recorded: 2027-01-02T09:27:59.739Z"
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
  "auth_token": "7b98c4259a7b940fc03cf8990f3ab8b209aa9c9b65ed2c1ae00597ccca027c88"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
