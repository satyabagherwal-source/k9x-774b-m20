# Candidate Directive: [CD-3MAU] Two-Level Hierarchical Scaling Invariant for Sub-Byte Floating Point Quantization

<!-- PROVENANCE_START
{
  "source_repository": "hf-edge0-edge0-145b-nvfp4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T11:17:53.053Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-edge0-edge0-145b-nvfp4-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-edge0-edge0-145b-nvfp4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T11:17:53.053Z`  
> **Learning ID**: `LEARN-EVO-hf-edge0-edge0-145b-nvfp4-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing transformer weights or activations to sub-byte representations (FP4/E2M1 or FP4/E1M2), the system MUST implement a two-level hierarchical scaling mechanism (a high-precision tensor-level scale $S_{tensor} \in \text{FP32/FP16}$ paired with fine-grained block-level scales $S_{block} \in \text{FP8/E8M0/E4M3}$ for every 16 or 32 elements). Sub-byte values MUST NOT be quantized using a single global scale across dimensions exceeding 64 elements.

**WHY**:
The dynamic range of FP4 (E2M1: 1 sign bit, 2 exponent bits, 1 mantissa bit) covers only representable values $\pm\{0.0, 0.5, 1.0, 1.5, 2.0, 3.0, 4.0, 6.0\}$. Any outlier feature exceeding 3 standard deviations will crush all non-outlier values into zero if a single broad scale is used, destroying representation rank and causing catastrophic perplexity collapse in deep LLM layers.

**WHEN TO APPLY**:
Apply to all quantization pipelines targeting 4-bit floating point formats (NVFP4, MXFP4) across MoE expert feed-forward layers and dense projection matrices.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def quantize_nvfp4_block_scaled(
    x: torch.Tensor, 
    block_size: int = 16
) -> tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
    """
    Quantizes a floating-point tensor to NVFP4 (E2M1 simulated) using
    two-level hierarchical block scaling.
    
    Args:
        x: Input tensor [M, K], where K % block_size == 0
        block_size: Number of elements per fine-grained scale (typically 16 or 32)
        
    Returns:
        packed_fp4: uint8 tensor [M, K // 2] containing packed 4-bit nibbles
        block_scales: fp8/float tensor [M, K // block_size]
        global_scale: fp32 tensor scalar
    """
    assert x.dim() == 2, f"Input must be 2D matrix, got shape {x.shape}"
    M, K = x.shape
    assert K % block_size == 0, f"Dimension K={K} must be divisible by block_size={block_size}"
    
    # 1. Global Scale Factor (Tensor Level)
    abs_max_global = torch.amax(torch.abs(x)).clamp(min=1e-12)
    global_scale = abs_max_global / 6.0  # 6.0 is max representable in E2M1
    x_normalized = x / global_scale
    
    # 2. Reshape into fine-grained blocks [M, num_blocks, block_size]
    num_blocks = K // block_size
    x_blocks = x_normalized.view(M, num_blocks, block_size)
    
    # 3. Fine-grained block scale factor (Target range: [0, 1])
    abs_max_block = torch.amax(torch.abs(x_blocks), dim=-1, keepdim=True).clamp(min=1e-8)
    block_scale = abs_max_block / 6.0  # Scale per block
    
    # Normalized tensor per block
    x_quant_prep = x_blocks / block_scale

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T11:17:53.187Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796383073186",
    "title": "Two-Level Hierarchical Scaling Invariant for Sub-Byte Floating Point Quantization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-edge0-edge0-145b-nvfp4-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3477b55523a4f654c6874e25bc161bace27e90758f26c60d9689783619f6ac59"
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
        "Harvested/verified timestamp recorded: 2026-12-04T11:17:53.187Z"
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
  "auth_token": "e9837077b3653f48830dbbd2ae5cb2a3ba24ed8545e7824a1223ee72ab6779e8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
