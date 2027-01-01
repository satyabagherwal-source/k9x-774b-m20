# Candidate Directive: [CD-K10G] NVFP4 Micro-Group Scale Alignment and Layout Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T09:29:27.174Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xingchen-agi-xing4.1-preview-nvfp4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T09:29:27.174Z`  
> **Learning ID**: `LEARN-EVO-hf-xingchen-agi-xing4.1-preview-nvfp4-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing weight tensors and intermediate activations to 4-bit floating-point (NVFP4/FP4 E2M1) with micro-group scaling (`group_size = 16`), the tensor dimension being quantized MUST be strictly divisible by `group_size * 2` (32 elements) to satisfy both hardware warp-level memory transaction alignment (128-byte alignment) and byte-packed nibble storage. Furthermore, scale-factor tensors MUST be allocated in contiguous memory using channel-major or block-tiled strides matching the NVIDIA Tensor Core MMA (Matrix Multiply Accumulate) layout (`nvfp4_gemm` / CUTLASS 3.x).

**WHY**:
FP4 values are packed two per byte (8-bit unsigned char containing two 4-bit nibbles). If an inner linear dimension ($K$ in $M \times K \times N$) is not an exact multiple of 32, sub-byte packing causes unaligned boundary reads, resulting in CPU/GPU memory corruption, illegal memory access traps on Blackwell/Hopper tensor cores, or silent numerical clobbering where scale factors map to the wrong nibble group.

**WHEN TO APPLY**:
Apply to any quantization pipeline, runtime inference engine (vLLM, SGLang, TensorRT-LLM), or safetensors serialization layer targeting 4-bit float formats (`NVFP4`, `MXFP4`) with block scaling.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def pack_fp4_microgroup_weights(
    weight: torch.Tensor,
    group_size: int = 16
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    Quantizes a 2D weight matrix (Out_Features, In_Features) to NVFP4 (E2M1)
    with scale factors per micro-group of 16 elements.
    
    Invariants enforced:
    - In_Features % 32 == 0 (group_size 16 * 2 values per byte)
    - Scale factor tensor is contiguous float8_e4m3fn or float16
    - Bit-packing preserves little-endian nibble ordering (bits 0-3: val0, bits 4-7: val1)
    """
    assert weight.dim() == 2, f"Expected 2D weight tensor, got shape {weight.shape}"
    out_features, in_features = weight.shape
    
    # Boundary Invariant Check
    if in_features % (group_size * 2) != 0:
        pad_k = (group_size * 2) - (in_features % (group_size * 2))
        weight = torch.nn.functional.pad(weight, (0, pad_k), mode="constant", value=0.0)
        in_features += pad_k
        
    num_groups = in_features // group_size
    reshaped = weight.view(out_features, num_groups, group_size)
    
    # E2M1 max representable magnitude is 6.0 (sign: 1, exp: 2, mantissa: 1)
    FP4_MAX = 6.0
    
    # Calculate group-level scales (avoid division by zero)
    group_max = torch.amax(torch.abs(reshaped), dim=-1, keepdim=True)
    scales = torch.clamp(group_max / FP4_MAX, min=1e-8).to(torch.float16)
    
    # Quantize to [-6.0, 6.0] grid
    scaled_w = reshaped / scales
    clamped_w = torch.clamp(scaled_w, -FP4_MAX, FP4_MAX)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:29:27.324Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798795767324",
    "title": "NVFP4 Micro-Group Scale Alignment and Layout Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "189883258ba55cee62a62721c0d1b98c2c999b326a527c148c11fffbb882c2f2"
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:29:27.325Z"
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
  "auth_token": "cc068066013efee25f771adc8ecc406a8eb3a0c11029999c5e36a62bb378acfe"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
