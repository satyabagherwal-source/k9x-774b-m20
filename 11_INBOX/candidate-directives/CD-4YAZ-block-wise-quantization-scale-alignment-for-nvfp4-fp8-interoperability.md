# Candidate Directive: [CD-4YAZ] Block-Wise Quantization Scale Alignment for NVFP4/FP8 Interoperability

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
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When exporting tensors in ultra-low bit formats (`NVFP4` / `FP8`), the quantization pipeline MUST serialize scale factors (`weight_scale`, `weight_scale_inv`, or block scales) as contiguous, independent tensors using the identical tensor base name appended with the runtime's expected suffix (e.g., `tensor_name.weight_scale`), and MUST clamp scaling factors against zero ($\epsilon \ge 1e-12$) to prevent NaN propagation on hardware dequantization.

**WHY**:
In 4-bit floating point formats (E2M1), values lack dynamic range. Scaling factors govern blocks of 16, 32, or 64 elements. If scale factors are separated, truncated, or unaligned to hardware boundary constraints (e.g., 16-byte alignment on NVIDIA Ada Lovelace / Blackwell SMs), the runtime falls back to software emulation or crashes with memory alignment faults (`SIGBUS` / CUDA kernel illegal memory access).

**WHEN TO APPLY**:
Applies to any model deployment utilizing FP4 (`z_image_turbo_nvfp4.safetensors`), FP8 mixed models, or custom low-bit linear kernels in PyTorch / Triton.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def quantize_to_nvfp4_blockwise(
    weight: torch.Tensor,
    block_size: int = 16,
    eps: float = 1e-12
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    Quantizes a 2D weight tensor (out_features, in_features) to simulated NVFP4
    with block scaling factors aligned to hardware requirements.
    """
    assert weight.dim() == 2, f"Expected 2D tensor, got {weight.dim()}D"
    rows, cols = weight.shape
    assert cols % block_size == 0, f"Columns {cols} must be divisible by block_size {block_size}"

    # Reshape into contiguous hardware blocks
    reshaped = weight.reshape(rows, cols // block_size, block_size)
    
    # Calculate scale factor per block: max(abs(x)) / FP4_MAX (FP4 E2M1 max is 6.0)
    FP4_E2M1_MAX = 6.0
    abs_max = torch.amax(torch.abs(reshaped), dim=-1, keepdim=True)
    scales = torch.clamp(abs_max / FP4_E2M1_MAX, min=eps)

    # Normalize weights
    normalized = reshaped / scales
    
    # In real NVFP4, pack normalized 4-bit values into uint8 (2 values per byte)
    # Scales must be preserved as float8_e4m3fn or float16 for CUDA tensor cores
    scales_tensor = scales.squeeze(-1).to(torch.float16).contiguous()
    packed_weights = normalized.to(torch.int8).contiguous() # Proxy representation
    
    return packed_weights, scales_tensor
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER DO THIS: Quantizing elements without isolated scales, or allowing scale <= 0.0
def buggy_quantize(weight: torch.Tensor):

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
    "title": "Block-Wise Quantization Scale Alignment for NVFP4/FP8 Interoperability",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-comfy-org-z-image-turbo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0a887797e14ec08fe03109a23c4e2b02c6720c5e208e071c44c8e347b53814d1"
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
  "auth_token": "6cb15a703e61195237c4c2e683e519c441d58822f0eb6450aa144f1845eb6e8e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
