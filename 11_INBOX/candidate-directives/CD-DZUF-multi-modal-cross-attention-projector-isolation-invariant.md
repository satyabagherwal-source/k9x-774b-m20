# Candidate Directive: [CD-DZUF] Multi-Modal Cross-Attention Projector Isolation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T10:09:41.377Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T10:09:41.377Z`  
> **Learning ID**: `LEARN-EVO-hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When exporting multimodal vision-language architectures to low-bit quantized model distributions, the multimodal spatial cross-attention projector (`mmproj` or vision encoder interface) **MUST** be decoupled from the primary linguistic transformer backbone and serialized as an unquantized (minimum 16-bit float: `BF16` or `FP16`) independent binary artifact.

**WHY**:
Vision projectors bridge continuous visual token representations from image encoders (e.g., SigLIP, CLIP, ViT) into the discrete token embedding space of the LLM. Projector weight layers are shallow (typically 2 to 4 MLP/cross-attention layers) and have non-Gaussian, outlier-dominated dynamic ranges. Quantizing these boundary layers to 3-bit, 4-bit, or 6-bit causes high spatial reconstruction error and irreversible feature drift, resulting in text hallucinations, bounding box degradation, and OCR corruption, while saving an inconsequential fraction of total VRAM (< 1.5% of total parameter budget in a 27B model).

**WHEN TO APPLY**:
All multimodal model packaging pipelines (GGUF, TensorRT, ONNX, MLC-LLM) involving vision-language models (e.g., Qwen-VL, LLaVA, InternVL, Phi-Vision).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import os
import torch
from typing import Dict, Tuple

def split_and_export_multimodal_weights(
    full_state_dict: Dict[str, torch.Tensor],
    export_dir: str
) -> Tuple[str, str]:
    """
    Decouples multimodal vision projector tensors from primary text weights,
    forcing the projector to strictly remain in BF16/FP16.
    """
    PROJECTOR_PREFIXES = (
        "visual",
        "vision_model",
        "model.mm_projector",
        "v_proj_linear",
        "vision_tower"
    )
    
    text_backbone: Dict[str, torch.Tensor] = {}
    vision_projector: Dict[str, torch.Tensor] = {}
    
    for key, weight in full_state_dict.items():
        if any(prefix in key for prefix in PROJECTOR_PREFIXES):
            # Enforce 16-bit precision retention for vision interface
            vision_projector[key] = weight.to(torch.bfloat16)
        else:
            text_backbone[key] = weight

    text_path = os.path.join(export_dir, "model-text-backbone.pt")
    mmproj_path = os.path.join(export_dir, "mmproj-BF16.pt")
    
    # Save decoupled artifacts
    torch.save(text_backbone, text_path)
    torch.save(vision_projector, mmproj_path)
    
    # Validation Invariant: No multimodal keys remain in the text backbone

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T10:09:41.554Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797502181554",
    "title": "Multi-Modal Cross-Attention Projector Isolation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f1ca43e3273c9fc4533d001ccad33a3d59c573c1d11596767549b7cc3f84de35"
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
        "Harvested/verified timestamp recorded: 2026-12-17T10:09:41.554Z"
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
  "auth_token": "49a2e9538c0c9a499b2160b0798b0f2ec9b161e1b0f7b858c904aca6dbd58781"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
