# Candidate Directive: [CD-04PS] Robust Device, Batch, and Channel Invariant Preprocessing for Vision Inference

<!-- PROVENANCE_START
{
  "source_repository": "hf-prithivmlmods-gender-classifier-mini-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T11:17:14.616Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-prithivmlmods-gender-classifier-mini-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-prithivmlmods-gender-classifier-mini-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T11:17:14.616Z`  
> **Learning ID**: `LEARN-EVO-hf-prithivmlmods-gender-classifier-mini-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Vision inference pipelines MUST NOT assume raw input arrays are valid RGB tensors, single-item batches, or reside on the same execution device as the loaded model weights. Preprocessing MUST explicitly enforce channel conversion (`RGB`), explicit batch dimension validation ($[B, C, H, W]$), dynamic device placement synchronization (`.to(model.device)`), and explicit tensor dtype alignment matching model parameter precision (`model.dtype`).

**WHY**:
Failing to convert image inputs explicitly to RGB causes silent model degradation or crash when given 1-channel greyscale, 4-channel RGBA, or inverted BGR arrays (e.g., from OpenCV or raw web uploads). Omitting batch-dimension validation results in matrix dimension mismatches in `nn.Linear` layers. Direct `tensor.to("cuda")` calls fail when running on heterogeneous platforms (CPU, MPS, CUDA multi-GPU). Neglecting dtype casting results in runtime CUDA kernel exceptions when `float32` inputs strike a `bfloat16`/`float16` compiled model.

**WHEN TO APPLY**:
Apply to all Python/PyTorch vision serving services, Gradio/FastAPI endpoints, Hugging Face Transformers classification pipelines, and real-time edge computer vision inference loops.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Dict, Any, Union
import torch
import torch.nn.functional as F
from PIL import Image
import numpy as np
from transformers import AutoImageProcessor, PreTrainedModel

def execute_safe_vision_inference(
    raw_image: Union[np.ndarray, Image.Image, str],
    model: PreTrainedModel,
    processor: AutoImageProcessor,
    id2label: Dict[int, str]
) -> Dict[str, float]:
    """
    Executes defensive, dimension-safe, and device-aligned vision classification.
    """
    # Step 1: Invariant channel normalization
    if isinstance(raw_image, np.ndarray):
        # Guard against 2D grayscale, 4-channel BGRA/RGBA, or malformed arrays
        if raw_image.ndim == 2:
            pil_image = Image.fromarray(raw_image).convert("L").convert("RGB")
        elif raw_image.ndim == 3 and raw_image.shape[2] == 4:
            pil_image = Image.fromarray(raw_image).convert("RGBA").convert("RGB")
        elif raw_image.ndim == 3 and raw_image.shape[2] == 3:
            pil_image = Image.fromarray(raw_image).convert("RGB")
        else:
            raise ValueError(f"Malformed input array shape: {raw_image.shape}")
    elif isinstance(raw_image, Image.Image):
        pil_image = raw_image.convert("RGB")
    else:
        raise TypeError(f"Unsupported image input type: {type(raw_image)}")

    # Step 2: Processor tensor generation with explicit batch verification
    inputs = processor(images=pil_image, return_tensors="pt")
    
    # Step 3: Exact device and dtype binding derived directly from model metadata
    device = next(model.parameters()).device
    model_dtype = next(model.parameters()).dtype

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T11:17:14.846Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797938234846",
    "title": "Robust Device, Batch, and Channel Invariant Preprocessing for Vision Inference",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-prithivmlmods-gender-classifier-mini-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "34db90f653779965f51569ababb252cc066c73176e7fcc2ec6f5d4b7d8637d97"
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
        "Harvested/verified timestamp recorded: 2026-12-22T11:17:14.846Z"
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
  "auth_token": "f03e457a102c73c39aecb634c230eb681afc0476179d669a6e80a15b9cd1e1e5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
