# Candidate Directive: [CD-J081] Tiled $128 \times 128$ Dynamic FP8 Quantization with Dual-Scale Clamping

<!-- PROVENANCE_START
{
  "source_repository": "hf-deepseek-ai-deepseek-r1-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T11:10:36.576Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-deepseek-ai-deepseek-r1-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-deepseek-ai-deepseek-r1-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T11:10:36.576Z`  
> **Learning ID**: `LEARN-EVO-hf-deepseek-ai-deepseek-r1-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When running low-bit FP8 (`e4m3fn`) inference on deep MoE architectures, matrix multiplications MUST partition 2D weight tensors into $128 \times 128$ 2D spatial blocks with individual FP32 scale factors per block. Runtimes MUST NOT apply single-tensor or per-channel scaling across heterogeneous expert weights.

**WHY**:
In 671B parameter models, activation and weight outliers are spatially concentrated across specific hidden dimensions and specific routed experts. Monolithic per-tensor scaling forces the quantization grid to accommodate extreme outliers, collapsing precision for normal-range weights to 0 or 1 quantization bin. Coarse per-channel scaling fails across the inner dot-product dimension during GEMM execution. Tiled $128 \times 128$ blocks limit outlier blast radiuses strictly to a single sub-matrix, preserving dynamic range across all 256 routed experts.

**WHEN TO APPLY**:
Universal for all FP8 matrix GEMM operations in Large Language Models with parameter count $> 70\text{B}$ where weight matrices exceed $[2048, 2048]$.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def block_quantize_fp8_e4m3(tensor: torch.Tensor, block_size: int = 128):
    """
    Tiled 2D block quantization invariant.
    Tensor shape: [M, N] where M, N are multiples of block_size (128).
    Returns quantized FP8 tensor and FP32 block-level scaling factors.
    """
    assert tensor.dim() == 2, "Tiled FP8 quantization requires 2D matrix"
    M, N = tensor.shape
    assert M % block_size == 0 and N % block_size == 0, (
        f"Dimensions ({M}, {N}) must be divisible by block_size {block_size}"
    )
    
    # Reshape into 2D blocks: [M // 128, 128, N // 128, 128] -> [M // 128, N // 128, 128, 128]
    blocks = tensor.view(M // block_size, block_size, N // block_size, block_size)
    blocks = blocks.permute(0, 2, 1, 3).contiguous()
    
    # FP8 e4m3 max representable value is 448.0
    FP8_MAX = 448.0
    EPSILON = 1e-12
    
    # Compute max absolute value per block: [M // 128, N // 128, 1, 1]
    block_max = torch.amax(torch.abs(blocks), dim=(-2, -1), keepdim=True)
    scales = torch.clamp(block_max / FP8_MAX, min=EPSILON).to(torch.float32)
    
    # Quantize blocks
    quantized_blocks = torch.clamp(blocks / scales, min=-FP8_MAX, max=FP8_MAX).to(torch.float8_e4m3fn)
    
    # Reassemble back to [M, N] quantized tensor
    quantized_tensor = quantized_blocks.permute(0, 2, 1, 3).contiguous().view(M, N)
    scales = scales.squeeze(-1).squeeze(-1) # Shape: [M // 128, N // 128]
    
    return quantized_tensor, scales

def block_dequantize_fp8_e4m3(quantized_tensor: torch.Tensor, scales: torch.Tensor, block_size: int = 128):
    M, N = quantized_tensor.shape
    blocks = quantized_tensor.to(torch.float32).view(M // block_size, block_size, N // block_size, block_size)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T11:10:36.769Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798283436769",
    "title": "Tiled $128 \\times 128$ Dynamic FP8 Quantization with Dual-Scale Clamping",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-deepseek-ai-deepseek-r1-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5283a74bba38779920c53320fe17104fbd7d2c2860d98d60c57d228439ceb478"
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
        "Harvested/verified timestamp recorded: 2026-12-26T11:10:36.769Z"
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
  "auth_token": "3e788a6073bac02d12f518abe145380ed2f64b58e8a463a97102a3b1a9151875"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
